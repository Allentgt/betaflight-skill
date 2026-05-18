# Betaflight Setup Guide

## Firmware Flashing

### Cloud Build (Betaflight 4.4+)
1. Open Betaflight Configurator → Firmware Flasher tab
2. Select your FC board target from the dropdown
3. Choose release version (latest stable 4.4.x, 4.5.x, or 2025.12.x)
4. **Load Firmware [Online]** — this downloads the pre-built firmware
5. For custom features, enable "Expert Mode" (top right) and use:
   - **Custom Defines** box: add build options like `RACE_PRO`, `USE_GPS`, `USE_LED_STRIP`
   - **Other Options** dropdown: select features (HD OSD, Acro Trainer, etc.)
6. Check **"Full Chip Erase"** — mandatory for clean flash
7. Click **"Flash Firmware"**
8. Wait for flash to complete, FC will reboot

### Key Build Options
| Option | When to Use |
|--------|-------------|
| `RACE_PRO` | Spec racing — includes RPM Limiter, Quick OSD, RC Stats, Pre-arm page |
| `USE_GPS` | GPS module connected (GPS Rescue, lap timer) |
| `USE_LED_STRIP` | Addressable LED strip |
| `USE_MAG` | Magnetometer/compass for GPS heading |
| `USE_OSD_HD` | HD goggle system (DJI, Walksnail, HDZero) |

## First-Time Configuration

### After Flashing — Start Fresh
1. Connect to Configurator
2. Go to **CLI tab**
3. Run `defaults` to ensure clean state (even after full chip erase)
4. Run `save` to reboot

### Configuration Order (follow this sequence)
1. **Ports tab** — Configure serial ports for receiver, GPS, VTX
2. **Configuration tab** — Motor protocol, receiver type, board alignment, failsafe
3. **Power & Battery tab** — Battery monitor, current meter, voltage thresholds
4. **Failsafe tab** — Configure failsafe procedure (stage 1, stage 2)
5. **Receiver tab** — Verify stick movement, channel mapping
6. **Modes tab** — Set up AUX channels for arm, flight modes, beeper
7. **Motors tab** — Verify motor direction and order (PROPS OFF)
8. **OSD tab** — Configure on-screen display elements
9. **PID Tuning tab** — Set PID gains, rates, filters

## Backup and Restore

### Backup Current Config
```
# In CLI tab — this shows only non-default settings (compact)
diff all

# Copy the entire output and save to a .txt file
# For full backup including defaults:
dump all
```

### Restore Config
```
# Paste the saved diff all output into CLI
# Then save
save
```

### ⚠️ Warning: Cross-Version Restores
- **4.4 → 4.5:** Most parameters compatible, but Angle/Horizon/GPS Rescue defaults changed. Do NOT use old values for these modes.
- **4.3 or earlier → 4.4+:** Do NOT import. Defaults changed too significantly. Configure from scratch.
- **Always test carefully** after restoring any config.

## Configurator Tabs Overview

| Tab | Purpose |
|-----|---------|
| Welcome | Connection info, firmware version |
| Setup | Board visualization, calibration (accelerometer) |
| Ports | Serial port configuration (UART assignment) |
| Configuration | Core settings: receiver, motor protocol, failsafe, GPS |
| Power & Battery | Voltage/current monitoring, battery alerts |
| Failsafe | Failsafe stages, RX loss behavior, GPS Rescue |
| Receiver | Live RC input visualization, channel mapping |
| Modes | AUX channel assignments for flight modes and features |
| Adjustment Ranges | In-flight PID/rate adjustment via AUX switches |
| Motors | Motor direction test, ESC protocol, motor output test |
| OSD | On-screen display element placement |
| LED Strip | Addressable LED configuration (if enabled) |
| Sensors | Live sensor graphing (gyro, accelerometer, etc.) |
| PID Tuning | PID gains, rates, filters, simplified tuning |
| Receiver (advanced) | RSSI, link quality, protocol-specific settings |
| CLI | Command line interface for all settings |
| Presets | Community-maintained configuration presets |
| Firmware Flasher | Flash firmware, cloud build options |
