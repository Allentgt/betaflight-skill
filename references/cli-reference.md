# CLI Reference Guide

## Essential Commands

### Information Commands
| Command | What It Shows |
|---------|--------------|
| `version` | Firmware version, target board, build date |
| `status` | FC status: gyro type, loop time, CPU load, arming flags, I2C errors |
| `tasks` | Task scheduler stats: CPU usage per task, late runs, max execution time |
| `get [name]` | Current value of a setting (partial name works: `get acc`) |
| `get` (no args) | ALL current settings |

### Configuration Commands
| Command | What It Does |
|---------|-------------|
| `set name=value` | Change a setting (must `save` afterward) |
| `save` | Write settings to flash and reboot |
| `save noreboot` | Write settings without rebooting (2025.12+) |
| `exit` | Exit without saving, reboot FC |
| `exit noreboot` | Exit without saving, no reboot |
| `defaults` | Reset to factory defaults and reboot |
| `defaults nosave` | Reset to defaults without rebooting |

### Diff and Dump
| Command | Output |
|---------|--------|
| `diff` | Non-default settings for current profile only |
| `diff all` | Non-default settings for ALL profiles (recommended for backup) |
| `diff bare` | Minimal diff without comments |
| `dump` | ALL settings including defaults for current profile |
| `dump all` | ALL settings including defaults for ALL profiles |
| `diff master` | Only master-level settings (not profile-specific) |
| `diff profile` | Only current profile settings |
| `diff rates` | Only rate profile settings |
| `diff hardware` | Only hardware-related settings |

### Feature Commands
| Command | What It Does |
|---------|-------------|
| `feature list` | Show all available features |
| `feature RX_SERIAL` | Enable serial receiver |
| `feature -RX_SERIAL` | Disable serial receiver |
| `feature GPS` | Enable GPS |
| `feature LED_STRIP` | Enable LED strip |
| `feature VBAT` | Enable battery voltage monitoring |
| `feature CURRENT_METER` | Enable current monitoring |

### Profile Management
| Command | What It Does |
|---------|-------------|
| `profile 0` | Switch to PID profile 0 |
| `profile 1` | Switch to PID profile 1 |
| `rateprofile 0` | Switch to rate profile 0 |
| `rateprofile 1` | Switch to rate profile 1 |

### Hardware Commands
| Command | What It Does |
|---------|-------------|
| `serial` | Show serial port configuration |
| `aux` | Show AUX channel mode assignments |
| `map` | Show/set RC channel order |
| `motor [index] [value]` | Test motor output (PROPS OFF!) |
| `dshot_telemetry_info` | Show DShot telemetry status |
| `vtx_info` | Show VTX configuration |
| `flash_info` | Show flash chip info (for blackbox storage) |
| `flash_scan` | Scan flash for errors |
| `bind_rx` | Initiate receiver binding |

## Backup Workflow

### Full Backup
```
# In CLI tab:
diff all

# Copy entire output → save to file named:
# quadname_bf4.5_YYYY-MM-DD.txt
```

### Restore Backup
```
# Paste saved diff all output into CLI
# Verify settings look correct
save
```

### Compare Configs
```
# To see what changed between two configs:
# 1. Run diff all → save as config1.txt
# 2. Make changes
# 3. Run diff all → save as config2.txt
# 4. Compare the two files
```

## Interpreting `status` Output

Example output:
```
Status: OK
MCU: STM32F7X2
Board: SPEEDYBEEF7
Version: 4.5.0
Gyro: ICM42688
CPU Clock: 216MHz
Gyro CPU: 216MHz
Loop time: 125us (8000Hz)
PID loop: 250us (4000Hz)
Arming: ARMED
Arming Disable Flags: NO GYRO CALIBRATING
```

Key things to check:
- **Gyro type** — confirms correct target flashed
- **Loop time** — should be 125us (8kHz) or 250us (4kHz) for most builds
- **PID loop** — should be 2x or 4x slower than gyro loop
- **Arming Disable Flags** — shows why quad won't arm (if any)

## Interpreting `tasks` Output

Example output:
```
Task list:
 0 - SYSTEM, priority= 0, freq= 1, max= 12us, avg= 2us, runtime= 1%, late= 0
 1 - GYRO, priority= 10, freq= 8000, max= 45us, avg= 22us, runtime= 18%, late= 0
 2 - PID, priority= 11, freq= 4000, max= 32us, avg= 15us, runtime= 6%, late= 0
 3 - SERIAL, priority= 5, freq= 0, max= 8us, avg= 3us, runtime= 0%, late= 0
```

Key things to check:
- **GYRO runtime** — should be under 30%
- **Late runs** — should be 0 for all tasks
- **Max execution** — should be well under loop time (125us for 8kHz)

## Common CLI Patterns

### Check All Settings Matching a Pattern
```
get gyro    # Shows all gyro-related settings
get pid     # Shows all PID-related settings
get failsafe # Shows all failsafe settings
```

### Batch Commands
```
batch start
set p_pitch = 50
set p_roll = 47
set d_min_pitch = 32
set d_min_roll = 29
batch end
save
```

### Simplified Tuning via CLI
```
# Apply simplified tuning values
simplified_tuning apply

# Clear simplified tuning
simplified_tuning disable
```

## CLI Safety Rules

1. **Always `save` after `set` commands** — changes are lost on reboot otherwise
2. **Never paste unknown CLI commands** — some can damage hardware
3. **Use `diff` before `dump`** — dump output is huge and hard to read
4. **Test `defaults nosave` first** — see what defaults look like before committing
5. **Backup before major changes** — run `diff all` and save before changing anything significant
