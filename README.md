# esphome-sd-spi

[![CI](https://github.com/vinodhalaharvi/esphome-sd-spi/actions/workflows/ci.yaml/badge.svg)](https://github.com/vinodhalaharvi/esphome-sd-spi/actions/workflows/ci.yaml)

SD card support over **SPI** for ESPHome — for the ESP32 variants that have no
SDMMC host controller.

**Requires ESPHome 2026.8.0 or later**, and the `esp-idf` framework (not
`arduino`). Developed against 2026.8.1.

## Why this exists

ESPHome has no built-in SD card support. The main community component,
[n-serrette/esphome_sd_card](https://github.com/n-serrette/esphome_sd_card), is
built on the **SDMMC host peripheral**, which only the original ESP32 and the
ESP32-S3 have.

The **ESP32-C3, C6, H2 and S2 have no SDMMC *host* peripheral** and can only
reach an SD card over SPI. This component fills that gap using ESP-IDF's
`sdspi_host` driver. It also works on the ESP32 and S3.

Espressif's docs state this per chip:
[C3](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-reference/storage/sdmmc.html) ·
[C6](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/storage/sdmmc.html) ·
[H2](https://docs.espressif.com/projects/esp-idf/en/stable/esp32h2/api-reference/storage/sdmmc.html) ·
[S2](https://docs.espressif.com/projects/esp-idf/en/release-v5.5/esp32s2/api-reference/storage/sdmmc.html)

### SDMMC Host is not SDIO Slave

Worth being precise, because the datasheets list both. The C6 *does* have an
**SDIO Slave** controller — that lets an external host talk to the C6 as a
device. It does not let the C6 act as an SD card host. Different peripheral,
opposite direction.

```
ESP32 / ESP32-S3              C3 / C6 / H2 / S2
      │                              │
  SDMMC HOST                        SPI
      │                              │
CLK CMD D0 D1 D2 D3          SCLK MOSI MISO CS
      │                              │
      ▼                              ▼
   SD card                        SD card
 native 4-bit mode              SPI mode
```

### eMMC will not work on these chips

A consequence worth knowing before you design a board around it:

| | Native SDMMC | SPI |
|---|---|---|
| SD card | ✅ | ✅ |
| eMMC | ✅ | ❌ |

eMMC has no SPI mode at all. So on the C3, C6, H2 and S2 you can use ordinary
microSD cards through this component, but eMMC is simply not reachable — no
component can fix that. If you need eMMC, you need an ESP32 or S3.

## Status

| Chip | Tested |
|---|---|
| ESP32-C6 | ✅ working |
| ESP32-C3 | compiles in CI, untested on hardware |
| ESP32-H2 | untested |
| ESP32-S2 | untested |
| ESP32-S3 | compiles in CI, untested on hardware (SDMMC is faster on this chip — consider the SDMMC component instead) |
| ESP32 | untested (SDMMC is faster — consider the SDMMC component instead) |

Reports from other chips welcome.

## Usage

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/vinodhalaharvi/esphome-sd-spi
      ref: v0.1.1          # omit to track main
    components: [sd_spi_card]

esp32:
  board: esp32-c6-devkitc-1
  framework:
    type: esp-idf
    advanced:
      # FATFS is excluded from ESPHome builds by default
      include_builtin_idf_components: ["fatfs"]
      # ESPHome disables parts of VFS to save flash; file I/O needs them
      disable_vfs_support_termios: false
      disable_vfs_support_select: false
      disable_vfs_support_dir: false
    sdkconfig_options:
      CONFIG_FATFS_LFN_HEAP: "y"
      CONFIG_FATFS_MAX_LFN: "255"

sd_spi_card:
  id: sd
  clk_pin: GPIO19
  mosi_pin: GPIO18
  miso_pin: GPIO20
  cs_pin: GPIO21
  mount_point: "/sdcard"
  format_if_mount_failed: false
  frequency_khz: 10000
  queue_depth: 16
  total_space:
    name: "SD Total Space"
  used_space:
    name: "SD Used Space"
  free_space:
    name: "SD Free Space"
```

### Configuration

| Option | Default | Notes |
|---|---|---|
| `clk_pin` / `mosi_pin` / `miso_pin` / `cs_pin` | required | Any usable GPIO |
| `mount_point` | `/sdcard` | VFS path |
| `format_if_mount_failed` | `false` | **Destroys data.** Set once to format a blank card. |
| `max_files` | `5` | Concurrent open files |
| `frequency_khz` | `10000` | Max 20000. Card *init* always runs at 400 kHz regardless. |
| `queue_depth` | `16` | Pending writes before new ones are dropped |
| `spi_host` | `SPI2_HOST` | `SPI2_HOST` or `SPI3_HOST`. SPI3 only exists on the ESP32, S2 and S3. Use this to avoid colliding with ESPHome's own `spi:` component. |
| `update_interval` | `60s` | How often `total_space`/`used_space`/`free_space` are refreshed. They share this one poll cycle rather than each being its own `PollingComponent`. |
| `total_space` / `used_space` / `free_space` | — | Optional sensors |

### Actions

```yaml
- sd_spi_card.append_file:
    id: sd
    path: "log.csv"
    data: "hello\n"

- sd_spi_card.write_file:     # truncates
    id: sd
    path: "state.txt"
    data: !lambda 'return to_string(millis());'

- sd_spi_card.delete_file:
    id: sd
    path: "old.txt"

- sd_spi_card.unmount:        # drains queue, then unmounts
    id: sd
```

### Lambda API

```cpp
id(sd)->append_file("log.csv", "line\n");   // enqueues, returns bool
id(sd)->is_mounted();                       // bool
id(sd)->get_dropped_writes();               // uint32_t
id(sd)->file_size("log.csv");               // BLOCKING — see below
id(sd)->unmount();
```

## Design notes

**Writes are queued, not blocking.** SD writes take tens to hundreds of
milliseconds; ESPHome warns above 50 ms in `loop()`. `append_file()` copies into
a fixed-size struct, pushes it onto a FreeRTOS queue with **zero timeout**, and
returns. A dedicated `sd_writer` task does the actual card I/O. A slow or absent
card can never stall the main loop — the failure mode is a dropped write and an
incremented counter.

**Fixed-size queue entries, no heap.** 64-byte paths, 192-byte payloads.
Bounded and fragmentation-free, which matters on a device meant to run for
months. Longer paths or payloads are rejected with a warning.

**A missing card does not fail the device.** `setup()` logs the error and
continues. Everything else on the node keeps working and enqueues return
`false`.

**It owns its own SPI bus.** ESP-IDF's `sdspi_host` calls
`spi_bus_initialize()` itself, which conflicts with ESPHome's `spi:` component.
Sharing a bus with other SPI devices is possible in IDF but adds locking
requirements — deliberately out of scope for now. Open an issue if you need it.

**Card access is mutex-protected, and the main loop never blocks on it.**
ESP-IDF's SDMMC protocol layer does no locking of its own — the docs say so
explicitly and expect the layer above to provide it. Every card access here
takes a mutex, with deliberately different timeouts:

| Caller | Timeout | On contention |
|---|---|---|
| `sd_writer` task | 5 s | Drops the write, increments the counter |
| `file_size()` | 1 s | Returns 0 and logs a warning |
| space sensors (main loop) | **0** | Skips silently, retries next `update_interval` |

The zero timeout on the space sensors is the important one: they run in
`loop()`, and blocking `loop()` on a slow card is exactly what the writer task
exists to prevent.

**`file_size()` still touches the card synchronously.** It is bounded by the
1-second lock timeout, but do not call it on a short interval.

## Wiring

```
SD adapter        ESP32-C6 DevKitC-1
----------        ------------------
VCC        ---->  5V  if the adapter has a regulator + level shifter
                  3V3 if it is a bare 6-pin adapter
GND        ---->  GND      (mandatory — without it nothing works)
SCK        ---->  GPIO19
MOSI (DI)  ---->  GPIO18
MISO (DO)  ---->  GPIO20
CS         ---->  GPIO21
```

## Troubleshooting

| Symptom | Cause |
|---|---|
| `ESP_ERR_TIMEOUT` (0x107) | Nothing responding. Check GND, card seated, power. |
| `ESP_ERR_INVALID_RESPONSE` (0x108) | Card responds but garbled. Wrong VCC (3V3 vs 5V), bad MISO, wires too long. |
| `ESP_FAIL` on mount | Card is not FAT-formatted. Format as FAT32, or set `format_if_mount_failed: true`. |
| Mounts, but writes dropped | Queue full — the card cannot keep up. Raise `queue_depth` or write less often. |
| Flaky after mounting | Lower `frequency_khz` to 4000. |
| Total space far smaller than the card | Multi-partition card — the sensors report the mounted FAT volume, not the physical card. `dump_config` prints the real card size separately. Common with SBC boot cards, where FAT is just the small boot partition. |
| `nan` in your CSV output | An ESPHome sensor with no state yet reads as NaN. Guard with `std::isnan()` before formatting — see `example.yaml`. |

Cards over 32 GB may need exFAT, which needs additional sdkconfig options.
FAT32 is the reliable choice.

## Example

[`example.yaml`](example.yaml) is a complete working datalogger: one CSV file
per day, timestamped rows of chip temperature and WiFi RSSI, with buttons to
write a test file and to unmount safely.

```csv
2026-08-26T13:40:01,33.10,-39
2026-08-26T13:40:11,32.10,-37
2026-08-26T13:40:21,32.10,-39
```

## Development

`tests/` holds per-chip configs that exercise every option and every action.
CI validates all three on each push and compiles the C6 build.

```bash
esphome config tests/test-c6.yaml
esphome compile tests/test-c6.yaml
```

Pull requests welcome — especially test reports from chips marked untested
above.

## Licence

MIT. Do what you like with it.
