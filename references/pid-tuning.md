# PID Tuning Guide

## PID Components

| Component | What It Does | Too High | Too Low |
|-----------|-------------|----------|---------|
| **P (Proportional)** | Immediate response to error | Oscillations, motor heating | Sluggish response, feels loose |
| **I (Integral)** | Corrects persistent error | Slow oscillations, wind-up | Drift, can't hold attitude |
| **D (Derivative/D_Min)** | Dampens P overshoot | Noise amplification, jittery | Bouncy, overshoot on direction changes |
| **Feedforward** | Predictive response to stick input | Sharp, snappy, can overshoot | Delayed stick response, feels mushy |

## Simplified Tuning (Recommended for Beginners)

Betaflight 4.4+ has built-in PID sliders in the PID Tuning tab:

1. Go to **PID Tuning tab** → **Simplified PID Tuning** section
2. Select craft type: **Cinematic**, **Freestyle**, **Race**, or **X-Class**
3. Adjust the **Master Multiplier** slider up/down
4. Click **"Apply to PID"** to write values
5. Test fly, observe behavior, adjust again

### Slider Behavior
- **Slide up** if quad feels sluggish, loose, or can't hold attitude
- **Slide down** if quad oscillates, motors get hot, or feels twitchy
- Make small changes (5-10% at a time)
- Test fly after each change

## Manual PID Tuning Workflow

### Step 1: Start with Defaults
Betaflight 4.4+ defaults are well-tuned for most builds. Only adjust if you notice issues.

### Step 2: Tune P Gains
1. Increase `p_pitch` and `p_roll` together until you see fast oscillations
2. Back off by 20-30%
3. `p_yaw` can usually stay at default (yaw is less critical)

### Step 3: Tune D_Min
1. Increase `d_min_pitch` and `d_min_roll` until motors get hot or you hear high-frequency noise
2. Back off by 20-30%
3. D should be roughly 60-70% of P value as a starting point

### Step 4: Tune I Gains
1. Increase `i_pitch` and `i_roll` until you see slow oscillations (1-2 second period)
2. Back off by 20-30%
3. `i_yaw` can be higher than roll/pitch (yaw has more inertia)

### Step 5: Tune Feedforward
- `feedforward_smooth_factor`: Lower = smoother (45 is default). Reduce if sticks feel too sharp.
- `feedforward_averaging`: Number of samples to average (3 is default). Increase for smoother response.
- `feedforward_jitter_factor`: Reduces FF at low throttle (6 is default). Good for smooth cinematic.

## TPA (Throttle PID Attenuation)

TPA reduces PID gains at high throttle to prevent oscillations when motors are under load.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `tpa_rate` | 65 | Throttle percentage where TPA starts (65% = 1300 on 1000-2000 range) |
| `tpa_breakpoint` | 1500 | Throttle where TPA reaches full effect |
| `tpa_mode` | D | Which PID component TPA affects (D is recommended) |

**When to adjust TPA:**
- Oscillations only at high throttle → lower `tpa_rate` (start TPA earlier)
- Loss of authority at high throttle → raise `tpa_rate` or reduce TPA amount

## Blackbox-Based Tuning

1. Enable blackbox logging: `set blackbox_mode = ARM` (logs while armed)
2. Fly a test pattern: sharp rolls, pitches, yaws, full throttle punches
3. Open log in **Blackbox Explorer**
4. Look at:
   - **Gyro traces** — should be smooth, not noisy
   - **PID traces** — should follow gyro closely without overshooting
   - **Motor output** — should not be hitting limits (100% or 0%)
5. Adjust based on what you see:
   - Noisy gyro → fix filters first (see `references/filters.md`)
   - PID overshooting → reduce P or increase D
   - PID lagging behind gyro → increase P or feedforward

## Common PID Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Fast oscillations (buzzing) | P too high | Reduce P by 10-20% |
| Slow oscillations (wobble) | I too high | Reduce I by 10-20% |
| Bouncy direction changes | D too low | Increase D_Min by 5-10 |
| Motors hot after flight | D too high or P way too high | Reduce D, then P |
| Sluggish response | P too low or feedforward too low | Increase P or feedforward |
| Yaw spin on hard stops | Yaw P/D too low or yaw_spin_recovery OFF | Increase yaw P/D, enable yaw_spin_recovery |
| Oscillations only at high throttle | TPA not aggressive enough | Lower tpa_rate |

## Profile Management

Betaflight supports up to 6 PID profiles (0-5):
```
profile 0    # Switch to profile 0
profile 1    # Switch to profile 1
```

Use different profiles for different flying styles:
- Profile 0: Freestyle (default tune)
- Profile 1: Race (higher P, more aggressive)
- Profile 2: Cinematic (lower P, smoother)

Switch between profiles via AUX channel in Modes tab.
