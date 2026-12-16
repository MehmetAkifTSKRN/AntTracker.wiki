# Tracking and Prediction

## The problem
The original firmware moved the servos only when a new GPS packet arrived. Telemetry often arrives only 1-5 times per second, especially ELRS MAVLink. The antenna therefore stood still and then jumped, with steps of several degrees for a fast, close aircraft.

## What this version does
1. Each GPS fix is converted to local **east / north / up metres from home**.
2. An **alpha-beta filter** estimates position and velocity on each axis. When the telemetry reports velocity, it's blended in, weighted by "Trust telemetry velocity". Velocity sources:
   - MAVLink `GLOBAL_POSITION_INT` vx/vy/vz
   - CRSF ground speed + course, plus vario
   - NMEA speed + course
3. **50 times per second** the tracker computes `position + velocity × time since the last fix` and points the antenna there.
4. If no new fix arrives within **Max extrapolation** (1.5 s), the prediction stops and the antenna holds.
5. Servos are driven in **microseconds** (sub-degree steps), with a small deadband so they don't buzz.
6. **Flip hysteresis**: a 180°/180° servo pair only flips over to the rear once the aircraft is more than 5° past the flip line, so the antenna doesn't swing back and forth.

The status page shows the raw direction (blue) and the predicted direction (green) side by side.

## Simulation result
Aircraft circling 100-500 m away at about 20 m/s, 2 Hz telemetry, 1 m GPS noise:
| | Mean error | 95% error | Biggest step per update |
|---|---|---|---|
| Original (move on each packet) | 0.72° | 1.90° | 7.6° |
| Prediction with telemetry velocity | 0.14° | 0.44° | 1.3° |
| Prediction without velocity (LTM/FrSky) | 0.28° | 0.83° | 1.5° |

## Tuning
- **Antenna lags in turns:** raise alpha (0.7-0.8) or lower "Trust telemetry velocity".
- **Antenna wobbles while the aircraft is straight and level:** lower alpha (0.4-0.5) and beta (0.1).
- **Antenna overshoots when telemetry drops out:** lower Max extrapolation (e.g. 800 ms).
- **Servos buzz:** raise Deadband to 0.5°.
- **To compare with the old behaviour:** turn off *Predict between packets*.

## Setting home
This is unchanged. With heading source 2 (FC compass):
1. Place the aircraft next to the tracker, nose pointing the same way as the antenna at rest.
2. Wait for a GPS fix.
3. Press the Set button, or *Set Home* in the web UI.

The aircraft's position becomes home, and its heading becomes the antenna's rest direction.
