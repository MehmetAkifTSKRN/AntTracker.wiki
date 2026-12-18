# AntTracker Web Edition

This fork adds a **web-configurable ESP32 version** of [ZS6BUJ's AntTracker](https://github.com/zs6buj/AntTracker). The code is on the [`web-config`](https://github.com/MehmetAkifTSKRN/AntTracker/tree/web-config/source/pio/Web/v3.0.0) branch in `source/pio/Web/v3.0.0`. The `master` branch is unchanged from the original.

## What it adds
1. **Web interface** at **http://10.0.0.2** on the open WiFi **AAT-Tracker**. Every setting can be changed without reflashing. → [Web Interface](Web-Interface), [Settings Reference](Settings-Reference)
2. **ELRS Backpack support for Betaflight, iNav and ArduPilot at the same time**: ESPNOW and WiFi, with CRSF and MAVLink detected automatically. For ArduPilot the tracker can join the backpack's own WiFi and keep tracking while your ground station talks to the backpack directly: **only the tracker is configured**. Betaflight/iNav CRSF works over the backpack's WiFi as well. → [ELRS Backpack Setup](ELRS-Backpack-Setup)
3. **Smooth tracking**: the aircraft's position is predicted between telemetry packets. → [Tracking and Prediction](Tracking-and-Prediction)

## Quick start
1. Flash the firmware → [Installation and Flashing](Installation-and-Flashing)
2. Join the WiFi **AAT-Tracker** (no password) and open **http://10.0.0.2**
3. *Settings → Telemetry input*: enter your **ELRS binding phrase**, then click *Save & reboot*
4. Place the aircraft next to the tracker with its nose pointing the same way as the antenna at rest, wait for a GPS fix, then press the **Set button** (or *Actions → Set Home*)
5. Fly

For ArduPilot with your ground station connected to the backpack as usual, also tick *Settings → Join ELRS backpack WiFi → Join the backpack's own WiFi*. See [ELRS Backpack Setup](ELRS-Backpack-Setup).

## Pages
- [Installation and Flashing](Installation-and-Flashing)
- [Web Interface](Web-Interface)
- [Settings Reference](Settings-Reference)
- [ELRS Backpack Setup](ELRS-Backpack-Setup)
- [Tracking and Prediction](Tracking-and-Prediction)
- [Desk Testing](Desk-Testing)

> Status: pre-release. Builds for all ESP32 targets. Field-tested with ArduPilot (MAVLink) and iNav (CRSF) through an ELRS backpack in the tracker-only WiFi setup.
