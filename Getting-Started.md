# Getting Started

Welcome to **LaneSync Pilot**.

This guide will walk you through installing, configuring, and using LaneSync Pilot for the first time.

---

# What is LaneSync Pilot?

LaneSync Pilot is an open-source driving assistance platform based on openpilot that adds:

- Vehicle-to-Infrastructure (V2I) support
- Navigation integration
- Speed limit intelligence
- Connected mobile applications
- LTE connectivity support
- Future cloud dashcam services

LaneSync Pilot helps vehicles become more aware of their surroundings by combining sensor data, navigation information, and infrastructure communications.

---

# Before You Begin

## Requirements

### Compatible comma Device

Supported devices include:

- comma 3X
- comma 3

Older hardware may not support all features.

### Supported Vehicle

Your vehicle must already be compatible with openpilot.

Vehicle support information can be found in the Supported Vehicles section of this wiki.

### Internet Connection

Recommended:

- Wi-Fi hotspot
- LTE modem
- Mobile phone tethering

Some features such as V2I services and future cloud services may require connectivity.

### Mobile Device

For navigation integration:

- iPhone (recommended)
- Android (planned support)

---

# Installation

## Method 1: Install During Device Setup

During the comma device onboarding process:

1. Connect the device to Wi-Fi.
2. Continue through setup.
3. Enter the LaneSync Pilot installer URL when prompted.
4. Complete installation.
5. Allow the device to reboot.

## Method 2: Manual Installation

SSH into your comma device:

```bash
cd /data

git clone https://github.com/lanesync-pilot/lanesync-pilot.git openpilot

cd openpilot
```

Restart the device when installation completes.

---

# First Boot

After installation:

1. Start your vehicle.
2. Wait for LaneSync Pilot to load.
3. Verify that the home screen displays:

```text
LaneSync Pilot
Version 1.0.0
```

---

# Initial Configuration

Navigate to:

```text
Settings
 └─ LaneSync Pilot
```

## Enable V2I

To enable Vehicle-to-Infrastructure features:

```bash
params set V2IEnabled 1
```

Or use:

```text
Settings
 └─ LaneSync Pilot
     └─ V2I
         └─ Enable
```

## Enable Navigation

To enable navigation integration:

```bash
params set PhoneNavEnabled 1
```

Or:

```text
Settings
 └─ LaneSync Pilot
     └─ Navigation
         └─ Enable
```

## Enable Speed Limit Following

Optional feature:

```bash
params set SpeedLimitControl 1
```

This allows LaneSync Pilot to use:

- Camera-detected speed signs
- OpenStreetMap speed data
- Infrastructure advisories

to assist with maintaining speed limits.

---

# Connecting Your Phone

## iPhone Setup

1. Enable Personal Hotspot.
2. Connect the comma device to your hotspot.
3. Open the LaneSync Connect app.
4. Tap **Pair Device**.
5. Follow the on-screen instructions.

After pairing, navigation instructions can be transmitted to LaneSync Pilot.

---

# Testing Navigation

Start a route using:

- Apple Maps
- Google Maps
- Waze

The LaneSync Pilot HUD should display:

```text
Next Turn
0.5 mi

Right onto Main Street
```

If no instructions appear:

- Verify Wi-Fi connectivity.
- Verify phone pairing.
- Confirm Navigation Integration is enabled.

---

# Testing V2I

If a V2I-enabled simulator or infrastructure source is available:

Navigate to:

```text
Developer Settings
 └─ V2I Debug
```

Verify:

```text
RSU Connected
Signal Data Received
```

---

# Verifying Installation

Navigate to:

```text
Settings
 └─ About
```

Verify:

| Item | Expected |
|--------|--------|
| Software | LaneSync Pilot |
| Version | 1.0.0 |
| Navigation | Enabled |
| V2I | Enabled |
| Connectivity | Connected |

---

# Recommended Settings

| Setting | Recommended |
|-----------|-----------|
| Navigation Integration | Enabled |
| Speed Limit Awareness | Enabled |
| V2I Communication | Enabled |
| Wi-Fi Auto Connect | Enabled |
| Developer Mode | Disabled |

---

# Troubleshooting

## Navigation Not Working

Check:

- Phone connected to Wi-Fi
- LaneSync Connect installed
- Navigation enabled

## No V2I Data

Check:

- V2I enabled
- Network connectivity
- Simulator or infrastructure availability

## Speed Limits Missing

Check:

- GPS signal available
- OpenStreetMap data enabled
- Camera visibility unobstructed

---

# Next Steps

After installation, continue with:

- Supported Vehicles
- Navigation Integration
- Vehicle-to-Infrastructure (V2I)
- Connectivity Setup
- Speed Intelligence
- Development Guide

Welcome to LaneSync Pilot and thank you for helping build the future of connected driving.