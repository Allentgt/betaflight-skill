# Betaflight Configuration Skill

Expert Betaflight 4.4+ configuration, tuning, troubleshooting, and setup assistant for FPV drone pilots.

## Features

- **Setup & Flashing** — Cloud build, firmware flashing, first-time configuration, backup/restore
- **PID Tuning** — Simplified sliders, manual P/D/I/Feedforward tuning, TPA, blackbox-based tuning
- **Filter Tuning** — Dynamic notch, RPM filtering, bidirectional DShot, static lowpass optimization
- **Rates & RC Smoothing** — Craft-type presets, expo, RC smoothing, rate profiles
- **Flight Modes & Failsafe** — Acro/Angle/Horizon, AUX setup, failsafe, GPS Rescue
- **Hardware Configuration** — Motors/ESC, receivers (ELRS/CRSF/SBUS), GPS, VTX, OSD, serial ports, battery monitoring
- **Troubleshooting** — Diagnostic decision trees for arming issues, motor problems, connection failures, high CPU, yaw spin, desync, failsafe triggers
- **Config Analysis** — Paste your `diff all` output and get a systematic review with critical/warning/info findings and exact CLI fix commands
- **CLI Reference** — Essential commands, diff/dump patterns, backup workflows, status/tasks interpretation

## Installation

### Option 1: Install via `npx skills` (Recommended)

```bash
# Install globally (available in all projects)
npx skills add Allentgt/betaflight-skill -g -a opencode -y

# Install to current project only
npx skills add Allentgt/betaflight-skill -a opencode -y

# List available skills before installing
npx skills add Allentgt/betaflight-skill --list
```

### Option 2: Manual Install (Global)

```bash
# Clone the repo
git clone https://github.com/Allentgt/betaflight-skill.git

# Copy SKILL.md and references to global OpenCode skills directory
mkdir -p ~/.config/opencode/skills/betaflight-configurator
cp betaflight-skill/SKILL.md ~/.config/opencode/skills/betaflight-configurator/
cp -r betaflight-skill/references/* ~/.config/opencode/skills/betaflight-configurator/references/
```

### Option 3: Manual Install (Project-Local)

```bash
# Clone the repo
git clone https://github.com/Allentgt/betaflight-skill.git

# Copy to project skills directory
mkdir -p .opencode/skills/betaflight-configurator
cp betaflight-skill/SKILL.md .opencode/skills/betaflight-configurator/
cp -r betaflight-skill/references/* .opencode/skills/betaflight-configurator/references/
```

## Usage

Once installed, the skill auto-discovers in OpenCode. Simply ask questions like:

```
# Setup
"I just got a new flight controller, how do I set up Betaflight?"

# Config Analysis
"Here's my diff all, can you check if anything is wrong?"
[paste diff all output]

# Troubleshooting
"My quad won't arm, what should I check?"

# Tuning
"How do I tune PID on my 5-inch freestyle quad?"

# Hardware
"How do I set up an ELRS receiver on Betaflight 4.5?"

# Rates
"What rates should I use for cinematic flying?"

# Failsafe
"How do I configure failsafe with GPS Rescue?"
```

## Config Analysis

The skill includes a built-in config review system. Paste your `diff all` output and it will check for:

| Severity | Checks |
|----------|--------|
| **Critical** | Failsafe not configured, GPS Rescue without min satellites, battery warnings missing, serial port conflicts, motor protocol mismatches |
| **Warning** | PID process denom too high, filters misconfigured, RC smoothing off, RPM filtering without bidir DShot, imported pre-4.4 config |
| **Info** | Non-optimal rates for craft type, unused features consuming CPU, missing OSD elements |

## Supported Versions

- Betaflight 4.4.x
- Betaflight 4.5.x
- Betaflight 2025.12.x

## Project Structure

```
├── SKILL.md                          # Orchestrator: intent detection, routing, config analysis
├── references/
│   ├── setup.md                      # Flashing, cloud build, first-time config
│   ├── pid-tuning.md                 # PID theory, simplified/manual tuning, TPA
│   ├── filters.md                    # Dynamic notch, RPM filtering, lowpass
│   ├── rates.md                      # Rate profiles, expo, RC smoothing
│   ├── modes-failsafe.md             # Flight modes, AUX, failsafe, GPS Rescue
│   ├── hardware.md                   # Motors, ESC, receivers, GPS, VTX, OSD
│   ├── troubleshooting.md            # Diagnostic decision trees
│   └── cli-reference.md              # Essential CLI commands and patterns
└── evals/
    └── evals.json                    # Test cases for validation
```

## Safety

This skill follows safety-first principles:

- Always warns about props-off before motor tests
- Never suggests disabling safety features (runaway takeoff prevention, crash recovery, failsafe)
- Recommends full chip erase on firmware flash
- Warns about cross-version config imports
- Advises controlled environment testing for GPS Rescue
