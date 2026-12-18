# Installation and Flashing

## Option A - prebuilt binary (ESP32 WROOM/DevKit or ESP32-S2 Mini)
Download the `*-factory.bin` for your board from the [Releases](https://github.com/MehmetAkifTSKRN/AntTracker/releases) page and flash it at address **0x0**:

```
esptool.py --chip esp32   write_flash 0x0 aat-web-v3.1.0-esp32-factory.bin
esptool.py --chip esp32s2 write_flash 0x0 aat-web-v3.1.0-esp32s2-mini-factory.bin
```
You can also use the [Espressif web flasher](https://espressif.github.io/esptool-js/) (offset `0x0`).

**ESP32-S2 Mini:** to enter download mode, hold **0**, tap **RST**, then release **0**. Tap **RST** again after flashing.

> The join-backpack-WiFi mode needs `v3.1.0-web` or newer. Boards already running v3.x can update over WiFi with the `*-ota.bin` (web UI > Firmware); settings are kept.

## Option B - build from source (PlatformIO)
```
git clone -b web-config https://github.com/MehmetAkifTSKRN/AntTracker.git
cd AntTracker/source/pio/Web/v3.0.0
pio run -e esp32-devkit-v1 -t upload
```

| PlatformIO env | Board | Display | Servo library |
|---|---|---|---|
| `esp32-devkit-v1` | ESP32 DevKit / WROOM | SSD1306 OLED (optional) | MobaTools |
| `nodemcu-32s` | NodeMCU-32S | SSD1306 | MobaTools |
| `lilygo-t-display` | TTGO T-Display | ST7789 | MobaTools |
| `esp32-s2-mini` | Lolin S2 Mini (native USB) | - | ESP32Servo |
| `esp32-s2-devkit` | S2 DevKit / Saola | - | ESP32Servo |
| `esp32-s3-devkitc-1` | ESP32-S3 DevKit | - | ESP32Servo |
| `esp32c3_supermini` | ESP32-C3 Supermini | - | ESP32Servo |
| `esp32-devkit-v1-bt` | ESP32 + Bluetooth/BLE input | SSD1306 | MobaTools (no OTA, larger app partition) |

Set `upload_port` in `platformio.ini` if auto-detect picks the wrong port.

## Build-time choices
Only these are fixed at build time, in `src/config.h`: **servos vs steppers**, the board variant (which sets the display type and default pins), and Bluetooth (build flags `-DAAT_BT` / `-DAAT_BLE`). Everything else is set in the web UI.

## Updating later
Open *Firmware* in the web UI and upload `firmware.bin` (or the release's `*-ota.bin`). Settings are kept.

## Factory reset
- Web UI: *Actions → Factory reset*
- Hold the **Set button** for 5 s right after power-up
- Serial monitor (115200 baud): type `cfg reset`
