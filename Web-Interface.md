# Web Interface

Join the WiFi **AAT-Tracker** (open, no password). Then open **http://10.0.0.2**. Most phones open it automatically as a captive portal. The display also shows `10.0.0.2 AAT-Tracker open`.

## Status
Updates twice per second.
- **Link:** input medium, protocol seen (CRSF / MAVLink / …) and where it came from (ESPNOW, WiFi UDP or *WiFi decoded*), packet counters, backpack IP, GCS relay counters, WiFi channel and number of clients.
  In join-backpack mode also: **Backpack WiFi** (searching / connected, network name, tracker address, signal) and **GCS decode** (keys captured, packets decoded, and warnings such as *reconnect its WiFi* or *wrong password?*).
- **Tracking:** home set or not, distance, **raw** azimuth/elevation from the last packet, **predicted** azimuth/elevation actually sent to the servos, estimated velocity, age of the last fix, servo angles. The compass dial shows raw (blue) and predicted (green) bearings. The dashed line is the antenna's rest direction.
- **Aircraft:** GPS, satellites, position, altitude above home, heading, speed, climb, battery, armed state, RSSI/LQ.

## Settings
Grouped forms; see [Settings Reference](Settings-Reference). Fields marked **R** take effect after a reboot (*Save & reboot*). Everything else applies immediately, e.g. servo limits, reverse and prediction gains, so you can tune while watching the antenna.

## Actions
- **Set Home**: same as the physical Set button. **Restore last home** / **Clear home**.
- **Run motor test**: sweeps the servos through their range.
- **Jog sliders**: move the servos directly (raw servo angles). Tracking pauses for 15 s. Use them to find the PWM values for exactly 0° and 180°.
- **ELRS Backpack**: setup help, plus a link to the backpack's own web page.
- **Export / Import settings** as JSON, e.g. to copy settings between boards.
- **Reboot**, **Factory reset**.

## Firmware
Upload a `firmware.bin` to update over WiFi.

## API
For scripts. All responses are JSON.
| Method | Path | |
|---|---|---|
| GET | `/api/status` | live status |
| GET | `/api/settings` | all settings |
| POST | `/api/settings` | JSON body with any subset of settings |
| POST | `/api/action?do=sethome\|clearhome\|restorehome\|testmotors\|reboot\|factory` | |
| POST | `/api/action?do=jog&az=90&el=10` | |
| GET | `/backpack` | redirects to the backpack's web page |
| POST | `/update` | firmware upload (multipart) |
