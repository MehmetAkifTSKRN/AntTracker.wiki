# Settings Reference

All settings are stored in the ESP32's flash (NVS) and edited in the [Web Interface](Web-Interface).
**R** = needs a reboot, **L** = applied live.

## Telemetry input
| Setting | Default | | Notes |
|---|---|---|---|
| Input medium | ELRS Backpack | R | `ELRS Backpack` = ESPNOW + WiFi UDP at once. Other options: ESPNOW only, WiFi UDP, UART, Bluetooth*, BLE* |
| Protocol | Auto | R | Auto works on every packet medium. On UART, choose one if auto fails: MAVLink, CRSF, S.Port, F.Port 1/2, LTM, NMEA |
| ELRS binding phrase | (empty) | R | Same phrase as your transmitter; the UID is calculated from it |
| ELRS UID | 0,0,0,0,0,0 | R | Used only if no phrase is entered. ESPNOW stays off while the UID is all zeros |
| UDP listen port | 14550 | R | Port the backpack sends MAVLink to |
| GCS relay | off | R | See [ELRS Backpack Setup](ELRS-Backpack-Setup) |
| GCS port | 14550 | R | Port QGC / Mission Planner listen on |
| Backpack MAVLink listen port | 14555 | R | GCS → aircraft direction |
| UART baud | 0 | R | 0 = protocol default (MAVLink 57600, CRSF 420000, S.Port 57600, F.Port 115200, LTM 2400, NMEA 9600) |
| UART invert | off | R | Turn on for FrSky S.Port |
| MAVLink min GPS fix | 3 | L | 3 = 3D fix |
| Request MAVLink data streams | off | L | Only if the FC doesn't stream on its own |
| Telemetry timeout | 12 s | L | |

\* Bluetooth/BLE only in the `esp32-devkit-v1-bt` build.

## Join ELRS backpack WiFi
For the [tracker-only ArduPilot setup](ELRS-Backpack-Setup#ardupilot-tracker-only-setup-recommended).
| Setting | Default | | Notes |
|---|---|---|---|
| Join the backpack's own WiFi | off | R | Needs input medium *ELRS Backpack* (or *WiFi UDP*). The tracker's own WiFi moves to 10.0.1.2 |
| Backpack WiFi name | (empty) | R | Empty = find "ExpressLRS TX Backpack …" automatically |
| Backpack WiFi password | expresslrs | R | Backpack default |
| Keep tracking while a GCS is connected | on | R | Passive decode of backpack → ground station packets |
| Tracker address on backpack WiFi | 10.0.0.250 | R | Empty = DHCP |

Can't be combined with *GCS relay* or *Also join another WiFi*.

## Home & heading
| Setting | Default | | Notes |
|---|---|---|---|
| Heading source | 2 - FC compass | R | **1** FC GPS: walk the aircraft ~10 m straight ahead, then press Set · **2** FC compass: point the aircraft nose the same way as the antenna, then press Set · **3** tracker compass · **4** tracker GPS + compass (moving home) |
| Set home when armed | off | L | |
| Restore home after power loss within | 60 s | L | Needs time from telemetry (MAVLink / NMEA) |
| Min distance to track | 4 m | L | |
| Damp elevation near home | on | L | GPS altitude is noisy close to home |
| Tracker compass | QMC5883L | R | or HMC5883L |
| Declination | 6.2° | L | |
| Compass alignment | 0 | L | 0-8 |
| Tracker GPS baud | 115200 | R | |

## Motors
| Setting | Default | | Notes |
|---|---|---|---|
| 360° azimuth servo | off | L | Off = 180°/180° pair that flips over to cover behind you |
| Reverse az / el | off | L | |
| Min/max azimuth, elevation | 0-180 | L | Degrees |
| PWM at 0° / max (az, el) | 500 / 2400 µs | L | Calibrate with the jog sliders |
| Azimuth mid-front | 90 | L | Servo angle that points straight ahead |
| Elevation at start | 0 | L | |
| Servo speed limit | 100 | L | 100 = as in the original firmware, 0 = no limit (MobaTools boards only) |
| Motor test at boot | on | L | |
| Stepper steps/rev, speed, accel | 3200 / 1000 / 2000 | R/L | Stepper builds only |

## Prediction / smoothing
See [Tracking and Prediction](Tracking-and-Prediction).
| Setting | Default |
|---|---|
| Predict between packets | on |
| Alpha (position gain) | 0.6 |
| Beta (velocity gain) | 0.2 |
| Trust telemetry velocity | 0.7 |
| Max extrapolation | 1500 ms |
| Motor update rate | 50 Hz |
| Deadband | 0.3° |
| Flip hysteresis | 5° |

## WiFi
| Setting | Default | | Notes |
|---|---|---|---|
| WiFi name | AAT-Tracker | R | The tracker is at **10.0.0.2** (10.0.1.2 in join-backpack mode) |
| Password | (empty = open) | R | 8+ characters if you set one |
| Channel | 1 | R | Keep 1 for ESPNOW with the backpack |
| Also join another WiFi (STA) | off | R | The tracker's WiFi then follows that network's channel, and ESPNOW may stop working |

## Pins
Every pin can be changed (-1 = unused). Defaults depend on the board; see `src/config.h`.

ESP32 DevKit / WROOM defaults:
| Function | GPIO |
|---|---|
| Azimuth servo | 23 |
| Elevation servo | 22 |
| Set button | 0 |
| LED | 2 |
| UART RX / TX | 16 / 17 |
| I2C SDA / SCL | 4 / 15 |
| Display button | 21 |
