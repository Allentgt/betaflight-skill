# Filter Tuning Guide

## Filter Chain Overview

Betaflight processes gyro data through this chain:
```
Raw Gyro → Dynamic Notch → Static Lowpass → Static Lowpass 2 → PID Controller
```

Each stage removes specific types of noise.

## Dynamic Notch Filters

Dynamic notch filters track motor noise frequencies in real-time and remove them. This is the most important filter in modern Betaflight.

| Parameter | Default (4.4+) | Description |
|-----------|---------------|-------------|
| `dyn_notch_count` | 3 | Number of dynamic notch filters (more = more CPU) |
| `dyn_notch_q` | 300 | Q factor — width of each notch (higher = narrower) |
| `dyn_notch_min_hz` | 250 | Minimum frequency to track |
| `dyn_notch_max_hz` | 500 | Maximum frequency to track |

### When to Adjust
- **Motor noise visible in blackbox** → increase `dyn_notch_count` to 4
- **High CPU load** → reduce `dyn_notch_count` to 2
- **Very high RPM motors** (2800+ KV on 4S) → raise `dyn_notch_max_hz` to 600-800

## RPM Filtering (Highly Recommended)

RPM filtering uses bidirectional DShot telemetry to know exact motor RPM and filter those frequencies precisely.

### Requirements
1. ESCs must support bidirectional DShot (BLHeli_32, Bluejay, or AM32)
2. `dshot_bidir = ON` must be set
3. `motor_poles` must be set correctly (usually 14 for most motors)

### Setup
```
# Enable bidirectional DShot
set dshot_bidir = ON

# Set motor pole count (check motor specs, usually 14)
set motor_poles = 14

# Enable RPM filtering (usually on by default when dshot_bidir is ON)
# Verify with:
get rpm_filter
```

### Benefits
- Allows reducing dynamic notch count (saves CPU)
- Cleaner gyro signal → better PID performance
- Can run lower static lowpass cutoffs

## Static Lowpass Filters

Static lowpass filters remove high-frequency noise above a set cutoff.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `gyro_lpf1_dyn_min_hz` | 250 | Dynamic lowpass 1 minimum cutoff |
| `gyro_lpf1_dyn_max_hz` | 500 | Dynamic lowpass 1 maximum cutoff |
| `gyro_lpf2_dyn_min_hz` | 150 | Dynamic lowpass 2 minimum cutoff |
| `gyro_lpf2_dyn_max_hz` | 300 | Dynamic lowpass 2 maximum cutoff |

### Filter Types
- **PT1** — Smooth, single-pole. Default for lowpass 1.
- **BIQUAD** — Sharper cutoff but more CPU. Use for lowpass 2 if needed.

### When to Adjust
- **Noisy blackbox after dynamic notch** → lower lowpass cutoffs by 20-30 Hz
- **Sluggish feel, delayed response** → raise lowpass cutoffs (too much filtering)
- **Smooth build with RPM filtering** → can lower cutoffs for extra noise rejection

## Filter Tuning Workflow

1. **Start with defaults** — BF 4.4+ defaults work well for most builds
2. **Enable RPM filtering** if your ESCs support it (biggest single improvement)
3. **Check blackbox** — look at raw gyro vs filtered gyro
4. **If noise remains:**
   - Increase `dyn_notch_count` (up to 4)
   - Lower `gyro_lpf1_dyn_max_hz` by 20-30 Hz
5. **If response feels delayed:**
   - Raise `gyro_lpf1_dyn_min_hz` by 20-30 Hz
   - Reduce `dyn_notch_count` if CPU is high
6. **Test fly** after each change

## CPU Load Considerations

Filters consume CPU. Check your load:
```
# In CLI
tasks
```

Look at:
- **Gyro task** — should be under 30% of cycle time
- **Max execution time** — should be well under cycle time
- **Late runs** — should be 0

If CPU is too high:
1. Reduce `dyn_notch_count` from 3 to 2
2. Use PT1 instead of BIQUAD for lowpass 2
3. Increase `pid_process_denom` (but this reduces PID loop speed)

## Common Filter Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| RPM filtering ON but `dshot_bidir = OFF` | Filter does nothing | Enable bidir DShot or disable RPM filter |
| `motor_poles` wrong | RPM filtering targets wrong frequency | Set correct pole count (usually 14) |
| All filters disabled | Noisy signal, oscillations | Re-enable at least dynamic notch |
| Filters too aggressive | Delayed response, mushy feel | Raise cutoffs, reduce notch count |
| Using pre-4.4 filter defaults | Incompatible with 4.4+ filter architecture | Use 4.4+ defaults |
