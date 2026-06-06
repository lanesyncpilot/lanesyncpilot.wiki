

Connectivity is a core component of LaneSync Pilot.

Many LaneSync Pilot features rely on an active internet connection to communicate with navigation services, cloud systems, Vehicle-to-Infrastructure (V2I) services, and future smart-city integrations.

This guide explains how to connect your device and configure supported connectivity options.

---

# Overview

LaneSync Pilot supports multiple connectivity methods:

| Connection Type | Supported | Recommended |
|---------------|-----------|-------------|
| Wi-Fi | ✓ | ✓ |
| Mobile Hotspot | ✓ | ✓ |
| LTE Modem | ✓ | ✓ |
| Ethernet (Development) | ✓ | Development Only |
| Bluetooth | Planned | Future Release |
| 5G Modems | Planned | Future Release |

---

# Features That Require Connectivity

Some LaneSync Pilot features work without internet access.

Others require a connection.

## Works Offline

- Lane Centering
- Adaptive Cruise Control
- Driver Monitoring
- Local Dashcam Recording
- Vehicle Controls

## Requires Connectivity

- Navigation Synchronization
- V2I Services
- Software Updates
- Cloud Dashcam
- Remote Diagnostics
- Fleet Services
- Future Smart City Features

---

# Connection Methods

## Wi-Fi

Wi-Fi is the simplest and most common way to connect LaneSync Pilot.

Recommended for:

- Home use
- Testing
- Development
- Navigation synchronization

### Connecting to Wi-Fi

Navigate to:

```text
Settings
 └─ Network
     └─ Wi-Fi
```

Select your network and enter the password.

Expected status:

```text
Connected

IP Address:
192.168.1.100
```

---

# Mobile Hotspot

LaneSync Pilot can connect directly to a mobile phone hotspot.

Supported:

- iPhone Personal Hotspot
- Android Hotspot

Recommended for daily driving.

### iPhone Setup

1. Open Settings
2. Tap Personal Hotspot
3. Enable:

```text
Allow Others to Join
```

4. Connect the comma device to the hotspot.

Expected:

```text
Connected

Source:
iPhone Hotspot
```

---

### Android Setup

1. Open Settings
2. Open Network & Internet
3. Open Hotspot & Tethering
4. Enable Hotspot

Connect the comma device to the hotspot network.

---

# LTE Connectivity

LaneSync Pilot supports LTE connectivity through supported hardware and carrier profiles.

Supported carriers include:

- AT&T
- Verizon
- T-Mobile

---

# Carrier Profiles

The repository includes carrier-specific configuration folders.

```text
att/
tmobile/
verizon/
```

Each profile contains settings and templates used for LTE connectivity.

---

## AT&T

Profile location:

```text
att/
```

Typical APN:

```text
broadband
```

---

## Verizon

Profile location:

```text
verizon/
```

Typical APN:

```text
vzwinternet
```

---

## T-Mobile

Profile location:

```text
tmobile/
```

Typical APN:

```text
fast.t-mobile.com
```

---

# LTE Status

View LTE information:

```text
Settings
 └─ Network
     └─ Cellular
```

Example:

```text
Carrier:
AT&T

Signal:
4 Bars

Network:
LTE

IP:
10.32.18.2
```

---

# Connectivity Status

LaneSync Pilot continuously monitors network health.

Status indicators include:

```text
Online
```

```text
Limited Connectivity
```

```text
Offline
```

```text
Connecting
```

---

# Automatic Reconnection

LaneSync Pilot automatically attempts to reconnect if connectivity is lost.

Supported recovery actions:

- Wi-Fi reconnect
- Hotspot reconnect
- LTE reconnect
- Network failover

---

# Navigation Connectivity

Navigation synchronization requires:

- Active network connection
- LaneSync Connect app
- Paired mobile device

Expected status:

```text
Navigation Bridge

Connected: Yes
Source: Apple Maps
```

---

# V2I Connectivity

V2I services require:

- GPS lock
- Internet access
- V2I enabled

Expected status:

```text
V2I

Connected
Infrastructure Available
```

---

# Cloud Connectivity

Future cloud services include:

- Dashcam Uploads
- Fleet Management
- Device Monitoring
- Remote Updates
- Cloud Storage

Status example:

```text
Cloud Services

Connected
```

---

# Connectivity Diagnostics

Navigate to:

```text
Settings
 └─ Developer
     └─ Connectivity Debug
```

Example:

```text
Wi-Fi:
Connected

Internet:
Reachable

Cloud:
Connected

Navigation:
Connected

V2I:
Connected
```

---

# Connectivity Priority

LaneSync Pilot uses the following priority order:

```text
1. LTE
2. Wi-Fi
3. Mobile Hotspot
```

Future versions may support automatic failover.

---

# Data Usage

Estimated monthly usage:

| Feature | Estimated Usage |
|----------|----------|
| Navigation Sync | < 1 GB |
| V2I Services | < 500 MB |
| Software Updates | 1-3 GB |
| Cloud Dashcam | Variable |
| Fleet Services | < 1 GB |

Actual usage depends on driving habits and enabled features.

---

# Security

All network communications use encrypted connections.

Supported security technologies:

- TLS 1.3
- Certificate Validation
- Secure Device Pairing
- API Authentication

---

# Troubleshooting

## No Internet Connection

Verify:

- Wi-Fi connected
- LTE active
- Hotspot enabled

---

## Navigation Not Syncing

Verify:

- LaneSync Connect installed
- Same network
- Phone paired

---

## LTE Not Connecting

Check:

- SIM card installed
- Carrier coverage available
- APN settings correct

---

## Frequent Disconnects

Possible causes:

- Weak cellular signal
- Hotspot sleep mode
- Wi-Fi interference

---

# Future Connectivity Features

Planned enhancements include:

- Native 5G Support
- Satellite Connectivity
- Multi-Carrier Failover
- Automatic Carrier Selection
- Vehicle Mesh Networking
- Smart City Networking
- Vehicle-to-Vehicle (V2V) Connectivity

---

# Next Steps

Continue to:

- Speed Intelligence
- Dashcam
- Mobile Applications
- Development Guide
- FAQ

A reliable internet connection helps unlock the full capabilities of LaneSync Pilot, enabling connected navigation, V2I communication, cloud services, and future smart transportation features.