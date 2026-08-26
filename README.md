# esphome-sd-spi

SD card support over **SPI** for ESPHome — for the ESP32 variants that have no
SDMMC host controller.

## Why this exists

ESPHome has no built-in SD card support. The main community component,
[n-serrette/esphome_sd_card](https://github.com/n-serrette/esphome_sd_card), is
built on the **SDMMC host peripheral**, which only the original ESP32 and the
ESP32-S3 have.

The **ESP32-C3, C6, H2 and S2 have no SDMMC controller at all** and can only
reach an SD card over SPI. This component fills that gap using ESP-IDF's
`sdspi_host` driver. It also works on the ESP32 and S3.

## Status

| Chip | Tested |
|---|---|
| ESP32-C6 | ✅ working |
| ESP32-C3 | untested, should work |
| ESP32-H2 | untested, should work |
| ESP32-S2 | untested, should work |
| ESP32 / ESP32-S3 | untested (SDMMC is faster on these — consider the other component) |

Reports from other chips welcome.

## Usage

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/YOURNAME/esphome-sd-spi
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
| `total_space` / `used_space` / `free_space` | — | Optional sensors, updated every 60 s |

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

**`file_size()` is blocking.** It is the one API that touches the card from the
calling context. Do not call it on a short interval.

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

Cards over 32 GB may need exFAT, which needs additional sdkconfig options.
FAT32 is the reliable choice.

## Licence

MIT. Do what you like with it.
