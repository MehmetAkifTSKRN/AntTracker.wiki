# ELRS Backpack Setup

The tracker's default input, **ELRS Backpack**, listens to **ESPNOW and WiFi at the same time**. It also recognises **CRSF** and **MAVLink** packet by packet. So the tracker side stays the same whichever flight controller you fly.

Addresses:
- The tracker always uses **10.0.0.2**, on its own open WiFi "AAT-Tracker".
- The backpack keeps its own default **10.0.0.1** when it runs its own WiFi.

## Betaflight / iNav (CRSF)
1. Backpack (ELRS Lua → Backpack): **Telemetry = ESPNOW**
2. Tracker: *Settings → Telemetry input → ELRS binding phrase* = your phrase → *Save & reboot*
3. The Status page should show protocol **CRSF** and the ESPNOW counter rising.

## ArduPilot (MAVLink over the backpack's WiFi)
1. Backpack (ELRS Lua → Backpack): **Telemetry = WiFi**.
2. Connect to the backpack's WiFi ("ExpressLRS TX Backpack …", password `expresslrs`) and open **http://10.0.0.1**.
3. Set **Home network** to `AAT-Tracker`, with no password. Save.
4. The backpack joins the tracker's WiFi and gets 10.0.0.3 or higher. The tracker's Status page shows the backpack's IP and protocol **MAVLink**.

If the tracker is off, the backpack falls back to its own WiFi at 10.0.0.1 after about 30 s. Your old direct ground-station connection still works then.

## Ground station at the same time (GCS relay)
Once a ground station sends the backpack MAVLink, the backpack stops broadcasting and talks only to that ground station. The tracker would then lose the telemetry. The fix is to make the tracker the backpack's only partner, and let it relay to the ground station:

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
- **"Backpack IP" stays empty:** the backpack hasn't joined the tracker's WiFi. Check its Telemetry = WiFi and home network settings.
- **The tracker loses telemetry when a GCS connects:** set up the GCS relay as described above.
