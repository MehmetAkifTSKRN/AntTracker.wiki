# Desk Testing

`tools/telemetry_sim.py` simulates an aircraft flying a circle, sending the same UDP packets the ELRS backpack sends in WiFi mode. No aircraft or radio is needed.

```
pip install pymavlink        # only needed for --selftest
python tools/telemetry_sim.py --selftest
python tools/telemetry_sim.py --proto mavlink --rate 2
python tools/telemetry_sim.py --proto crsf --rate 4 --radius 150 --alt 40
```

1. Join the PC to **AAT-Tracker**. The simulator broadcasts to 10.0.0.255:14550 by default.
2. Start the simulator. The Status page should show MAVLink or CRSF packets arriving.
3. Press **Set Home** (Actions) right after starting. The simulated aircraft starts at home with its nose pointing north.
4. Watch the servos follow the circle. Turn prediction off and on in Settings to see the difference.

Options:
| Option | |
|---|---|
| `--rate` | Position packets per second |
| `--radius` | Circle radius in metres |
| `--alt` | Altitude above home in metres |
| `--period` | Seconds per circle |
| `--home LAT LON` | Start position |
| `--ip` / `--port` | Destination |
