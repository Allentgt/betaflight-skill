# Rates and RC Smoothing Guide

## Rate Profiles

Betaflight supports up to 6 rate profiles (0-5). Switch via Modes tab or CLI:
```
rateprofile 0    # Switch to rate profile 0
```

## Rate Parameters

### RC Rate
Controls overall sensitivity. Higher = faster rotation for same stick input.
- **Default:** 1.00
- **Range:** 0.01 - 2.55

### Super Rate
Controls how aggressively rates increase at full stick deflection.
- **Default:** 0.70
- **Range:** 0.00 - 1.00
- Higher = faster rotation at full stick, slower near center

### Super Rate Expo
Controls the curve shape — how quickly super rate kicks in.
- **Default:** 0.30
- **Range:** 0.00 - 1.00
- Higher = super rate kicks in more gradually (smoother feel)

### RC Expo
Controls center stick sensitivity.
- **Default:** 0.30
- **Range:** 0.00 - 1.00
- Higher = less sensitive near center (smoother, more precise)
- Lower = more linear response

### Max Angle (Angle/Horizon modes only)
Maximum lean angle in stabilized modes.
- **Default:** 55 degrees
- **Range:** 10 - 90 degrees

## Recommended Starting Rates by Craft Type

### 5" Freestyle
```
RC Rate: 1.00
Super Rate: 0.70
Super Expo: 0.30
RC Expo: 0.30
Max Angle: 55
```

### 5" Race
```
RC Rate: 1.10
Super Rate: 0.80
Super Expo: 0.25
RC Expo: 0.20
Max Angle: 55
```

### Cinematic / Long-Range
```
RC Rate: 0.80
Super Rate: 0.55
Super Expo: 0.40
RC Expo: 0.45
Max Angle: 45
```

### 3" Toothpick
```
RC Rate: 0.90
Super Rate: 0.65
Super Expo: 0.35
RC Expo: 0.35
Max Angle: 55
```

### Whoop (75mm-85mm)
```
RC Rate: 1.00
Super Rate: 0.75
Super Expo: 0.30
RC Expo: 0.30
Max Angle: 50
```

## RC Smoothing

RC smoothing reduces jitter from the RC link, especially important for ELRS and long-range setups.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `rc_smoothing_mode` | ON | Enable/disable smoothing |
| `rc_smoothing_type` | INTERPOLATION | INTERPOLATION or FILTER |
| `rc_smoothing_input_cutoff` | Auto (0) | Auto-calculated based on RC link speed |
| `rc_smoothing_derivative_cutoff` | Auto (0) | Auto-calculated |

### When to Adjust
- **ELRS 500Hz/1000Hz:** Smoothing usually not needed, can reduce cutoff
- **Crossfire/CRSF 150Hz:** Keep smoothing ON with default cutoff
- **Long-range with packet loss:** Increase smoothing to mask dropped packets
- **Feeling delayed/laggy response:** Check if smoothing cutoff is too low

### Check Smoothing Status
```
rc_smoothing_info
```

## Rate Builder Tools

For custom rates, use online rate calculators:
- **betaflight-rates.com** — Visual rate calculator
- **rotorflight.github.io/rates** — Alternative calculator

These show the rate curve graphically so you can see how stick input maps to rotation speed.

## Common Rate Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Super Rate too high for skill level | Uncontrollable at full stick | Reduce to 0.60-0.70 |
| RC Expo too high | Feels unresponsive near center | Reduce to 0.25-0.35 |
| RC Expo too low | Twitchy near center | Increase to 0.30-0.40 |
| Different rates across profiles without labeling | Confusing mid-flight | Label profiles in Modes tab |
| Copying pro racer rates on cinematic build | Too aggressive for smooth flying | Use cinematic starting rates above |
