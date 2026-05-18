# Troubleshooting Guide

## Won't Arm

### Step 1: Check Arming Disable Flags
```
status
```
Look for "Arming disabled by:" section. Common flags:

| Flag | Meaning | Fix |
|------|---------|-----|
| `NO GYRO` | Gyroscope not detected | Check gyro hardware, reflash |
| `CALIBRATING` | Accelerometer calibrating | Wait 10 seconds, don't move FC |
| `NOT LEVEL` | Quad not level | Level quad or increase `small_angle` |
| `ARM SWITCH` | Arm switch not in correct position | Flip arm switch |
| `FAILSAFE` | Failsafe active | Check receiver connection |
| `RX LOSS` | No receiver signal | Check receiver wiring and protocol |
| `BAD RX RECOVERY` | RX signal unstable | Check RC link quality |
| `CRASH DETECTED` | Crash recovery active | Disarm, wait, or disable crash recovery |
| `THROTTLE HIGH` | Throttle not at minimum | Lower throttle stick |
| `MOTOR PROTOCOL` | Motor protocol mismatch | Check motor_pwm_protocol |
| `BATTERY` | Battery voltage too low | Charge battery, check vbat_min_cell_voltage |
| `GPS` | GPS Rescue requires fix | Wait for GPS fix |

### Step 2: Check Receiver
```
# In Receiver tab — verify stick movement shows correct channels
# If no channels: check serialrx_provider and UART assignment
```

### Step 3: Check Gyro
```
status
# Should show gyro type and loop time
# If "Gyro: NONE" — hardware issue or wrong target flashed
```

## Motors Spin Wrong Direction

1. **PROPS OFF**
2. Go to **Motors tab** → identify which motors are wrong
3. **Fix via ESC** (recommended): Use BLHeli Configurator to reverse motor direction
4. **Fix via CLI** (if ESC doesn't support reversal):
```
# Reverse specific motor (2025.12+)
set reverse_motor = 1,3    # Reverse motors 1 and 3
```

## No OSD

### Check VTX Connection
```
vtx_info
# Should show VTX type and power levels
```

### Check Displayport Device
```
get osd_displayport_device
# Should match your VTX type: MSP, SMARTAUDIO, TRAMP
```

### Check Video System
```
get vcd_video_system
# Should be: AUTO, NTSC, PAL, or HD
```

### HD OSD Not Working
```
set osd_displayport_device = MSP
set vcd_video_system = HD
save
```

## High CPU Load

### Check Task Stats
```
tasks
```

### Interpret Results
| Metric | Good | Bad |
|--------|------|-----|
| Gyro task % | < 30% | > 50% |
| Max execution time | < cycle time | > cycle time |
| Late runs | 0 | Any number > 0 |

### Reduce CPU Load
1. Reduce `dyn_notch_count` from 3 to 2
2. Use PT1 instead of BIQUAD for lowpass 2
3. Disable unused features (LED strip, telemetry)
4. Increase `pid_process_denom` (reduces PID loop frequency)
5. Check for I2C errors: `status` — I2C errors cause CPU spikes

## Yaw Spin on Hard Stops

### Likely Causes
1. Yaw P/D too low
2. `yaw_spin_recovery` disabled
3. Motor desync

### Fixes
```
# Increase yaw P and D
set p_yaw = 50       # Default ~45, increase by 5-10
set d_min_yaw = 35   # Default ~30, increase by 5-10

# Enable yaw spin recovery
set yaw_spin_recovery = ON
set yaw_spin_threshold = 360  # Default, usually fine
```

## Motor Desync

### Symptoms
- One motor stops spinning mid-flight
- Quad flips or drops suddenly
- More common on 4S with high KV motors

### Fixes
1. **Increase DShot idle:**
```
set dshot_idle_value = 700    # Default 550, increase to 700-900
```
2. **Enable bidirectional DShot** (if not already):
```
set dshot_bidir = ON
```
3. **Check motor timing** in BLHeli Configurator — set to Medium or Medium-High
4. **Reduce motor timing** if too aggressive
5. **Check propeller balance** — unbalanced props cause desync

## Failsafe Triggers Unexpectedly

### Check RX Link
```
# In Receiver tab — watch for channel dropouts
# If channels jump to mid-range: RX link issue
```

### Check Failsafe Settings
```
get failsafe
# Verify failsafe_delay is appropriate (10 = 1 second)
# If too sensitive, increase:
set failsafe_delay = 15    # 1.5 seconds
```

### Check RX Channel Ranges
```
rxrange
# Should show 1000-2000 for all channels
# If wrong, recalibrate in Receiver tab
```

## GPS Issues

### GPS Not Detected
```
status
# Look for "GPS: HW" — if "NONE", check UART assignment
```

### No GPS Fix
1. Check antenna orientation (patch antenna should face sky)
2. Move to open area (not indoors)
3. Wait 2-5 minutes for cold start
4. Enable Galileo: `set gps_ublox_use_galileo = ON`
5. Check baud rate (auto-configured in 4.4+, but verify with `serial`)

### GPS Rescue Not Working
1. Verify home point is set (OSD shows home icon)
2. Check `gps_rescue_min_sats` — need at least 8
3. Verify GPS Rescue AUX switch is set in Modes tab
4. Test close to home first

## Connection Issues (Configurator Won't Connect)

### USB Connection
1. Check USB cable (data cable, not charge-only)
2. Try different USB port
3. Install STM32 VCP drivers if needed
4. Check Device Manager for COM port

### DFU Mode (for flashing)
```
# Enter DFU from CLI:
bl
# Or hold boot button while plugging in USB
```

### Bluetooth/ELRS WiFi
- Ensure FC supports wireless connection
- Check network connectivity
- Native app required for wireless (web app doesn't support it)
