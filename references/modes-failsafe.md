# Flight Modes, Failsafe, and GPS Rescue

## Flight Modes

### Acro (Rate Mode)
- No self-leveling. Pilot controls angle and rate directly.
- Required for freestyle, racing, and most flying.
- **Always set up an AUX switch for Arm in Acro mode first.**

### Angle (Self-Level)
- Quad levels itself when sticks are centered.
- Maximum lean angle set by `max_angle_inclination` (default 55°).
- Good for beginners and emergency recovery.
- **4.5 note:** Angle mode defaults changed. Do NOT use pre-4.5 values.

### Horizon
- Self-leveling when sticks centered, acro when sticks at full deflection.
- Good transition mode for learning acro.
- Maximum angle still limited by `max_angle_inclination`.

## AUX Channel Setup

### Setting Up Modes via CLI
```
# Format: aux <index> <mode> <aux_channel> <start> <end> <logic>
# Mode numbers: 0=ARM, 1=ANGLE, 2=HORIZON, 3=HEADFREE, etc.
# AUX channels: 1=AUX1, 2=AUX2, 3=AUX3, 4=AUX4
# Range: 900-2100 (900-1300 = low, 1700-2100 = high, 1300-1700 = mid)

# Example: Arm on AUX1 high
aux 0 0 1 1700 2100 0

# Example: Angle mode on AUX2 high
aux 1 1 2 1700 2100 0

# Example: Acro on AUX3 low, Horizon on AUX3 high
aux 2 0 3 900 1300 0    # ARM always
aux 3 1 3 1700 2100 0   # Angle on high
aux 4 2 3 900 1300 0    # Horizon on low
```

### Recommended Mode Setup
| AUX Channel | Low Position | High Position |
|-------------|-------------|---------------|
| AUX1 | Disarmed | **ARM** |
| AUX2 | Acro | Angle |
| AUX3 | Beeper | GPS Rescue |
| AUX4 | (unused) | (unused) |

## Failsafe Configuration

### Failsafe Procedure
Betaflight has a multi-stage failsafe:

1. **Stage 1 (Landing):** When RX signal lost, quad lands gently
2. **Stage 2 (Kill):** After landing delay, motors stop

### Essential Failsafe Settings
```
# Failsafe delay before triggering (seconds of signal loss)
set failsafe_delay = 10          # 1.0 second (value is in 0.1s units)

# Throttle level during failsafe landing
set failsafe_throttle = 1350     # Gentle descent

# Time after landing before motors kill
set failsafe_off_delay = 0       # 0 = kill immediately after landing

# Failsafe procedure type
set failsafe_procedure = DROP    # DROP = land immediately
# Alternative: set failsafe_procedure = GPS-RESCUE (requires GPS module)
```

### RX Loss Failsafe via Modes Tab
In Configurator → Failsafe tab:
1. Set **"Min channel values"** for your receiver
2. Configure **"Stage 2 settings"** — what happens after signal loss
3. Enable **"Kill switch"** if you want a manual disarm switch

## GPS Rescue

### Requirements
- GPS module connected and configured
- At least 8 satellites for 3D fix (`gps_rescue_min_sats = 8`)
- Home point set (requires GPS fix before arming)

### Essential GPS Rescue Settings
```
# Minimum satellites required
set gps_rescue_min_sats = 8

# Initial climb altitude on rescue activation (meters)
set gps_rescue_initial_alt = 50

# Maximum angle during rescue
set gps_rescue_angle = 45

# Return speed (m/s)
set gps_rescue_ground_speed = 15

# Hover throttle (adjust for your quad's weight)
set gps_rescue_throttle_hover = 1280

# Min/max throttle during rescue
set gps_rescue_throttle_min = 1350
set gps_rescue_throttle_max = 1700

# Sanity checks
set gps_rescue_sanity_checks = RESCUE_SANITY_ON

# Descent distance from home before landing
set gps_rescue_descent_dist = 200

# Auto-disarm on landing
set gps_rescue_allow_auto_disarm = ON
```

### GPS Rescue Setup Steps
1. Configure GPS module on **Ports tab** (UART with GPS protocol)
2. Enable GPS on **Configuration tab**
3. Set GPS Rescue parameters above
4. Set up AUX switch for GPS Rescue in **Modes tab**
5. **Test close to home first** — 50m range, 20m altitude
6. Verify home point is set (OSD shows "Home" icon) before flying far

### ⚠️ GPS Rescue Safety
- Always test GPS Rescue in open area, close to home
- Verify home point is set before flying beyond visual range
- Set `gps_rescue_min_sats` to at least 8 — lower values risk poor control
- Heavy quads may need higher `gps_rescue_throttle_hover`
- In high wind, increase `gps_rescue_throttle_max`

## Common Mode/Failsafe Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Won't arm with GPS Rescue enabled | No GPS fix yet | Wait for 3D fix, check `gps_rescue_min_sats` |
| Failsafe triggers immediately | RX channel range wrong | Calibrate min/max in Receiver tab |
| GPS Rescue flies wrong direction | Compass not calibrated or home point wrong | Check GPS module orientation, verify home point |
| Angle mode feels weird in 4.5 | Old config imported | Reset Angle mode to 4.5 defaults |
| Beeper doesn't work on AUX | Beeper mode not assigned | Add beeper mode in Modes tab |
