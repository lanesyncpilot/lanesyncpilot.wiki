Vehicle-to-Infrastructure (V2I) is one of the core features of LaneSync Pilot.

V2I allows your vehicle to receive information from connected roadway infrastructure, including traffic signals, speed advisories, construction alerts, and future smart-city systems.

LaneSync Pilot uses this information to improve driver awareness and enhance route planning.

---

# What is V2I?

Vehicle-to-Infrastructure communication allows vehicles to exchange information with roadway systems.

Examples include:

- Traffic lights
- Roadside Units (RSUs)
- Dynamic speed signs
- Construction systems
- School zone systems
- Emergency vehicle systems
- Smart city infrastructure

Instead of waiting for the vehicle camera to see an event, LaneSync Pilot can receive information before it becomes visible.

---

# How It Works

```text
Traffic Infrastructure
          │
          ▼
Roadside Unit (RSU)
          │
          ▼
Internet / Local Network
          │
          ▼
LaneSync Pilot
          │
          ▼
Planner + HUD
```

The system receives information and displays it to the driver while making it available to the LaneSync Pilot planner.

---

# Requirements

To use V2I features you need:

## Required

- LaneSync Pilot installed
- Active internet connection
- V2I enabled

## Recommended

- LTE connection
- Strong GPS signal
- Latest LaneSync Pilot version

---

# Enable V2I

## Device Settings

Navigate to:

```text
Settings
 └─ LaneSync Pilot
     └─ V2I
```

Enable:

```text
✓ Enable V2I
```

---

## Terminal Method

Connect to your device and run:

```bash
params set V2IEnabled 1
```

Verify:

```bash
params get V2IEnabled
```

Expected output:

```text
1
```

---

# Configure Connectivity

V2I services require network access.

Supported methods:

## Wi-Fi

Recommended for:

- Home testing
- Development
- Simulators

---

## LTE

Supported carriers:

- AT&T
- Verizon
- T-Mobile

Recommended for daily driving.

---

## Mobile Hotspot

Supported through:

- iPhone Hotspot
- Android Hotspot

---

# Testing V2I

LaneSync Pilot includes development tools for testing V2I features.

Navigate to:

```text
Settings
 └─ Developer
     └─ V2I Debug
```

Expected status:

```text
V2I Status

Connected: Yes
Messages Received: Yes
Signal Data: Active
```

---

# Traffic Signal Support

LaneSync Pilot can display signal information received from connected infrastructure.

Example:

```text
Intersection

Main St & Broad St

Signal:
GREEN

Time Remaining:
18 Seconds
```

---

# Speed Advisories

Infrastructure may provide recommended speeds.

Example:

```text
Current Speed:
45 MPH

Recommended:
42 MPH

Reason:
Green Wave
```

A Green Wave advisory helps drivers maintain a speed that allows them to pass through multiple green lights efficiently.

---

# Hazard Alerts

Supported alert types include:

- Disabled Vehicle
- Road Debris
- Construction Zone
- Lane Closure
- Flooding
- Ice Warning
- Accident Ahead
- Emergency Vehicle

Example:

```text
Hazard Alert

Construction Ahead

Distance:
0.8 Miles
```

---

# School Zones

Future infrastructure support may include:

```text
School Zone Active

Speed Limit:
20 MPH

Distance:
500 ft
```

---

# Emergency Vehicle Alerts

Future V2I systems may notify drivers of approaching emergency vehicles.

Example:

```text
Emergency Vehicle

Approaching From Rear

Distance:
0.5 Miles
```

---

# Supported Message Types

LaneSync Pilot is designed to support:

| Message Type | Description |
|-------------|-------------|
| SPaT | Signal Phase and Timing |
| MAP | Intersection Geometry |
| TIM | Traveler Information Messages |
| RSA | Roadside Alerts |
| Speed Advisory | Recommended Speeds |
| Hazard Messages | Incident Notifications |

---

# HUD Display

When V2I information is available, LaneSync Pilot displays it on the driving screen.

Example:

```text
┌─────────────────────┐
│ Traffic Signal      │
│                     │
│ GREEN               │
│                     │
│ 15 Seconds Left     │
└─────────────────────┘
```

---

# V2I Simulator

LaneSync Pilot includes testing tools for development.

Location:

```text
tools/v2i/
```

Included utilities:

```text
rsu_simulator.py
intersection_simulator.py
signal_generator.py
hazard_generator.py
```

---

# Running the Simulator

Example:

```bash
python3 tools/v2i/rsu_simulator.py
```

Expected output:

```text
RSU Simulator Started

Broadcasting:
Signal Phase Data
Speed Advisories
Hazard Alerts
```

---

# V2I Coverage

V2I coverage depends on local infrastructure deployment.

Current infrastructure availability varies by:

- State
- County
- Municipality
- Transportation Authority

As infrastructure expands, LaneSync Pilot can automatically take advantage of newly connected systems.

---

# Privacy

LaneSync Pilot V2I services are designed with privacy in mind.

The system:

- Does not sell driving data
- Does not share personal information
- Uses encrypted communications
- Allows users to disable V2I at any time

---

# Troubleshooting

## No V2I Data

Check:

- Internet connection
- V2I enabled
- GPS signal available

---

## Simulator Not Working

Verify:

```bash
python3 --version
```

Ensure all required dependencies are installed.

---

## No Signal Information

Possible causes:

- No local infrastructure available
- Poor connectivity
- Infrastructure maintenance

---

# Future Features

Planned V2I enhancements include:

- Green Wave Routing
- Smart City Integration
- Railroad Crossing Alerts
- Bridge Condition Monitoring
- Weather Hazard Alerts
- Dynamic Toll Information
- Smart Parking Systems
- Vehicle-to-Vehicle (V2V) Integration

---

# Next Steps

Continue to:

- Navigation Integration
- Connectivity
- Speed Intelligence
- Dashcam
- Mobile Applications
- Development Guide
- FAQ

LaneSync Pilot's V2I platform is designed to grow alongside future smart transportation infrastructure, bringing connected driving capabilities to every supported vehicle.