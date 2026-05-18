# Hardware Configuration Guide

## Motors and ESC

### Motor Protocol
| Protocol | Max Speed | Bidirectional | Notes |
|----------|-----------|---------------|-------|
| DSHOT150 | 150kHz | Yes | Minimum for RPM filtering |
| DSHOT300 | 300kHz | Yes | Good balance of speed/CPU |
| DSHOT600 | 600kHz | Yes | Most common, recommended |
| DSHOT1200 | 1200kHz | Yes | High-end FCs only |
| PROSHOT1000 | 1000kHz | Yes | Alternative to DSHOT1200 |
| MULTISHOT | - | No | Legacy, avoid |
| ONESHOT125 | - | No | Legacy, avoid |

### Setup
```
# Set motor protocol (Configuration tab or CLI)
set motor_pwm_protocol = DSHOT600

# Enable bidirectional DShot (required for RPM filtering)
set dshot_bidir = ON

# Set motor pole count (check motor specs, usually 14)
set motor_poles = 14

# DShot idle value (default 550, raise for larger props)
set dshot_idle_value = 550

# Motor direction (if motors spin wrong direction)
# Use Motors tab in Configurator — PROPS OFF
# Or CLI: reverse motor direction via ESC configuration
```

### Motor Direction Test
1. **PROPS OFF**
2. Go to **Motors tab**
3. Enable "I understand the risks"
4. Spin each motor individually
5. Verify spin direction matches diagram on Setup tab
6. If wrong direction: configure via ESC (BLHeli Configurator) or use `reverse_motor` in CLI

## Receivers

### ELRS (ExpressLRS)
```
# Serial port: connect ELRS RX to a UART
# In Ports tab: set UART to "Serial RX" at 460800 baud (or 921600 for 1000Hz)

# In Configuration tab:
set serialrx_provider = CRSF    # ELRS uses CRSF protocol

# Bind ELRS (via WiFi or button on module)
# In CLI:
bind_rx    # Initiates binding for CRSF/SRXL2
```

### Crossfire (CRSF)
```
# Same as ELRS — CRSF protocol
set serialrx_provider = CRSF
# Port baud: 420000 (auto-negotiated by TBS)
```

### SBUS Receivers
```
set serialrx_provider = SBUS
set serialrx_inverted = ON    # Most SBUS receivers need inverted signal
```

### Spektrum
```
set serialrx_provider = SPEKTRUM1024    # or SPEKTRUM2048
# Bind: hold bind button on RX, then:
bind_rx
```

### RC Channel Mapping
```
# Check current mapping
map

# Default is AETR (Aileron, Elevator, Throttle, Rudder)
# If sticks are wrong, set correct order:
map AETR    # Most common
map TAER    # Some Spektrum radios
map RETA    # Some older radios
```

## GPS Modules

### Setup
```
# Connect GPS TX to UART RX, GPS RX to UART TX
# In Ports tab: set UART to "GPS" protocol

# In Configuration tab: enable GPS
feature GPS

# GPS baud rate (auto-configured in 4.4+, defaults to 57600)
# No manual baud setting needed in 4.4+

# Enable Galileo satellites (better accuracy)
set gps_ublox_use_galileo = ON

# GPS update rate (5Hz or 10Hz)
set gps_provider_UBLOX_rate = 10    # 10Hz for faster updates
```

### GPS Rescue
See `references/modes-failsafe.md` for GPS Rescue configuration.

## VTX (Video Transmitter)

### MSP DisplayPort (HD VTX)
```
# For DJI, Walksnail, HDZero
# In Ports tab: set UART to "VTX (MSP + Displayport)"

# Auto-detected in 4.4+ on first power-up
# If not auto-detected:
set osd_displayport_device = MSP
set vcd_video_system = HD
```

### Analog VTX (IRC Tramp)
```
# In Ports tab: set UART to "VTX (IRC Tramp)"
set vtx_type = TRAMP
set vtx_band = 1    # Band 1-5
set vtx_channel = 1 # Channel 1-8
set vtx_power = 1   # Power level
```

### Analog VTX (SmartAudio)
```
# In Ports tab: set UART to "VTX (SmartAudio)"
set vtx_type = SMARTAUDIO
# Configure band/channel via OSD or CLI
```

### VTX Table Setup
```
# Load VTX frequency table
vtxtable bands 5
vtxtable channels 8
vtxtable band 1 BOSCAM_B A FACTORY 5865 5845 5825 5805 5785 5765 5745 5725
vtxtable band 2 FATSHARK F FACTORY 5740 5760 5780 5800 5820 5840 5860 5880
vtxtable band 3 RACEBAND R FACTORY 5658 5695 5732 5769 5806 5843 5880 5917
vtxtable band 4 IMMERSIONRC E FACTORY 5733 5752 5771 5790 5809 5828 5847 5866
vtxtable band 5 LOWRACE L FACTORY 5362 5399 5436 5473 5510 5547 5584 5621
vtxtable powerlevels 3
vtxtable powervalues 0 1 2
vtxtable powerlabels 25 200 600
```

## OSD Configuration

### Essential OSD Elements
| Element | Why | Position |
|---------|-----|----------|
| Battery Voltage | Monitor cell voltage | Top center |
| RSSI / Link Quality | Signal strength | Top right |
| Flight Mode | Know current mode | Top left |
| Current (Amps) | Power monitoring | Bottom left |
| Capacity Used (mAh) | Battery management | Bottom left |
| Flight Time | Flight duration | Bottom right |
| Throttle % | Power awareness | Bottom center |
| Warnings | Critical alerts | Center (auto) |

### OSD Alarms
```
set osd_rssi_alarm = 20          # RSSI warning at 20%
set osd_cap_alarm = 2200         # Capacity warning at 2200mAh
set osd_alt_alarm = 100          # Altitude warning at 100m
set osd_link_quality_alarm = 70  # Link quality warning at 70%
```

## Battery Monitoring

### Voltage Monitoring
```
# Enable battery voltage monitoring
feature VBAT

# Cell voltage thresholds
set vbat_max_cell_voltage = 430    # 4.30V per cell (fully charged)
set vbat_min_cell_voltage = 350    # 3.50V per cell (landing recommended)
set vbat_warning_cell_voltage = 340 # 3.40V per cell (critical warning)

# Battery capacity (for mAh counter)
set bat_capacity = 1500            # 1500mAh battery
```

### Current Monitoring
```
# Enable current meter
set current_meter = ADC            # ADC for onboard current sensor
set battery_meter = ADC            # ADC for voltage

# Calibrate if readings are off
set ibata_scale = 400              # Adjust based on actual current draw
set ibata_offset = 0               # Zero offset
```

## Serial Port Configuration

### Common UART Assignments
| UART | Typical Use |
|------|-------------|
| UART1 | Receiver (ELRS/CRSF) |
| UART2 | GPS |
| UART3 | VTX (analog) |
| UART4 | GPS or VTX |
| UART5 | LED strip, peripherals |
| UART6 | Receiver (backup) |

### Check Current Assignments
```
serial
```

### Configure a Serial Port
```
# Format: serial <port_index> <function_mask> <baud>
# Function masks: 0=none, 1=MSP, 2=GPS, 4=Serial RX, 8=Blackbox, 16=VTX, 32=ESC, 64=FrSky

# Example: UART2 as GPS at 57600 baud
serial 1 2 57600

# Example: UART1 as Serial RX (ELRS) at 460800
serial 0 4 460800
```

## Common Hardware Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Receiver not detected | Wrong serialrx_provider or UART | Check port assignment and protocol |
| GPS shows no fix | Wrong baud or TX/RX swapped | Verify wiring, check `gps` in status |
| VTX not responding | Wrong VTX type or protocol | Set correct vtx_type and port |
| Motors don't spin | Wrong motor protocol or DShot idle | Check motor_pwm_protocol and dshot_idle_value |
| Battery voltage reads wrong | vbat_scale incorrect | Calibrate with multimeter |
| Current reading wrong | ibata_scale incorrect | Calibrate with known load |
