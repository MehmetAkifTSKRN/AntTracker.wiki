# ELRS Backpack Setup

The tracker's default input, **ELRS Backpack**, listens to **ESPNOW and WiFi at the same time**. It also recognises **CRSF** and **MAVLink** packet by packet, so the tracker side stays the same whichever flight controller you fly.

| Aircraft | Backpack Telemetry | What to set |
|---|---|---|
| Betaflight / iNav | ESPNOW | Binding phrase on the tracker. See [Betaflight / iNav](#betaflight--inav-crsf) |
| ArduPilot, ground station as usual | WiFi | **Only the tracker.** See [Tracker-only setup](#ardupilot-tracker-only-setup-recommended) |
| ArduPilot, alternatives | WiFi | One backpack setting. See [Other ArduPilot setups](#other-ardupilot-setups) |

## Betaflight / iNav (CRSF)
1. Backpack (ELRS Lua → Backpack): **Telemetry = ESPNOW**
2. Tracker: *Settings → Telemetry input → ELRS binding phrase* = your phrase → *Save & reboot*
3. The Status page should show protocol **CRSF** and the ESPNOW counter rising.

## ArduPilot: tracker-only setup (recommended)
Nothing changes on the backpack or the ground station. Your phone/PC keeps connecting to the backpack's WiFi (10.0.0.1) exactly as before.

1. Backpack: **Telemetry = WiFi**, as you'd use it with a ground station anyway.
2. Tracker: *Settings → Join ELRS backpack WiFi* → tick **Join the backpack's own WiFi** → *Save & reboot*. Keep the password at `expresslrs` unless you changed it on the backpack.
3. The tracker finds "ExpressLRS TX Backpack …" by itself and joins it as **10.0.0.250**. Its own WiFi "AAT-Tracker" moves to **10.0.1.2**. Both addresses are shown on the display.
4. **Switch the tracker on before your phone/PC connects to the backpack.**
5. Check the Status page: *Backpack WiFi* says *connected*, and with the ground station connected, *GCS decode* shows a key and a rising packet count.

To change tracker settings in this mode, open **http://10.0.0.250** from a phone on the backpack's WiFi, or join "AAT-Tracker" and open **http://10.0.1.2**.

### How it works
- Before a ground station connects, the backpack broadcasts MAVLink to everyone on its WiFi, and the tracker simply receives it.
- Once a ground station talks to the backpack, the backpack sends MAVLink **only to that ground station**, encrypted with WPA2. An ordinary WiFi client can't read that.
- The tracker never transmits to the backpack, so the ground station stays the backpack's only partner. It listens passively, captures the ground station's WiFi handshake, and with the known backpack password decodes the backpack → ground station packets. This is what Wireshark does with a known WPA2 password.
- The decryption (PBKDF2, PRF, CCMP) is checked against the IEEE 802.11 test vectors.

### Limits
- **Experimental:** not yet confirmed with a real backpack.
- The tracker must **see the phone/PC connect**. If the phone connected first, the Status page shows *"GCS connected before tracker: reconnect its WiFi"*. Turn the phone's WiFi off and on once.
- Needs WPA2 with AES (CCMP), which the backpack uses. *"handshake check failed – wrong password?"* means the backpack password differs from the tracker setting.
- Some ESP32-based backpacks may bundle packets in a way the tracker's listening mode can't see. If *GCS decode* stays at 0 packets while the ground station shows telemetry, use the relay method below.
- Betaflight/iNav over ESPNOW still works in this mode. The tracker doesn't search for the backpack's WiFi while ESPNOW data is arriving.
- Can't be combined with *GCS relay* or *Also join another WiFi*.

## Other ArduPilot setups
These need one change on the backpack's web page, but don't rely on the experimental decode.

### Backpack joins the tracker's WiFi
1. Backpack (ELRS Lua → Backpack): **Telemetry = WiFi**.
2. Connect to the backpack's WiFi ("ExpressLRS TX Backpack …", password `expresslrs`) and open **http://10.0.0.1**.
3. Set **Home network** to `AAT-Tracker`, with no password. Save.
4. The backpack joins the tracker's WiFi and gets 10.0.0.3 or higher. The tracker's Status page shows the backpack's IP and protocol **MAVLink**.

If the tracker is off, the backpack falls back to its own WiFi at 10.0.0.1 after about 30 s.

Without the relay below, the tracker stops receiving MAVLink as soon as a ground station on the tracker's WiFi talks to the backpack.

### Ground station through the tracker (GCS relay)
Makes the tracker the backpack's only partner and passes the telemetry on to the ground station:

| Where | Setting | Value |
|---|---|---|
| Backpack web page | MAVLink send port | **14560** |
| Backpack web page | MAVLink listen port | **14555** |
| Tracker | UDP listen port | **14560** |
| Tracker | GCS relay | **on** |
| Tracker | GCS port | **14550** |
| Tracker | Backpack MAVLink listen port | **14555** |

Then join your phone or laptop to **AAT-Tracker**. QGroundControl and Mission Planner auto-connect on UDP 14550. Telemetry reaches them through the tracker, and their commands are forwarded to the aircraft. On the Status page, the "GCS relay" counters should rise in both directions.

*The backpack's menu names may differ between backpack firmware versions.*

## Troubleshooting
- **ESPNOW counter stays at 0:** check the binding phrase. Keep the tracker's WiFi channel at 1, and leave "Also join another WiFi" off.
- **Backpack WiFi stays "searching":** the backpack isn't in WiFi telemetry mode, or ESPNOW data is arriving (the tracker pauses its search then). Check *Backpack WiFi name* if you renamed the backpack's network.
- **GCS decode shows "reconnect its WiFi":** turn the phone/PC's WiFi off and on once while the tracker is running.
- **The tracker loses telemetry when a GCS connects:** use the tracker-only setup, or the GCS relay.
