LaneSync Pilot includes a built-in navigation integration system that allows turn-by-turn directions from your mobile device to be displayed and used by the vehicle.

Unlike traditional navigation apps that only display directions on your phone, LaneSync Pilot can use route information to improve driving assistance by preparing for turns, exits, lane changes, and speed adjustments.

---

# Overview

The Navigation Bridge connects:

```text
Navigation App
       │
       ▼
LaneSync Connect
       │
       ▼
Navigation Bridge
       │
       ▼
LaneSync Pilot
       │
       ▼
Planner & HUD
```

Supported features include:

- Turn-by-turn directions
- Distance to maneuver
- Route awareness
- Lane guidance
- ETA display
- Navigation HUD
- Smart routing integration

---

# Supported Navigation Apps

## Apple Maps

Recommended for iPhone users.

Supported features:

- Turn instructions
- Distance remaining
- ETA
- Route synchronization
- Lane guidance

Example:

```text
Turn Right
0.4 mi

Main Street

ETA: 3:42 PM
```

---

## Google Maps

Supported features:

- Turn instructions
- Route data
- Distance remaining
- Traffic information

Example:

```text
Take Exit 27B
1.2 mi

I-24 East
```

---

## Waze

Supported features:

- Turn instructions
- Hazard reporting
- Traffic alerts
- Route synchronization

Example:

```text
Turn Left
500 ft

Signalized Intersection Ahead
```

---

## Organic Maps

Supported features:

- Offline navigation
- OpenStreetMap routes
- Turn guidance

Ideal for users without cellular connectivity.

---

# How Navigation Works

When a route is started on your phone:

1. Navigation app calculates route.
2. LaneSync Connect receives navigation data.
3. Navigation Bridge transmits instructions.
4. LaneSync Pilot processes the route.
5. Instructions appear on the HUD.
6. Planner receives route awareness information.

---

# Navigation HUD

The Navigation HUD displays upcoming maneuvers directly on the comma device.

Example:

```text
┌──────────────────────┐
│ Turn Right           │
│                      │
│ 0.5 mi               │
│                      │
│ Main Street          │
│                      │
│ ETA 3:42 PM          │
└──────────────────────┘
```

---

# Route Awareness

LaneSync Pilot can understand:

- Upcoming turns
- Highway exits
- Interchanges
- Roundabouts
- Merge lanes
- Destination routing

This allows smoother planning and better lane positioning.

---

# Lane Guidance

When available from the navigation source:

```text
Use Right 2 Lanes
for Exit 27B
```

LaneSync Pilot can display lane recommendations before a maneuver.

---

# ETA Synchronization

Supported information:

- Estimated arrival time
- Distance remaining
- Remaining travel time

Example:

```text
ETA: 5:15 PM

Distance:
12.4 mi

Time:
22 min
```

---

# Smart Routing

Future versions of LaneSync Pilot will support:

- Navigation-aware lane selection
- Route optimization
- Traffic signal coordination
- Dynamic rerouting
- Hazard avoidance

---

# Installing LaneSync Connect

LaneSync Connect is required for navigation integration.

## iPhone

Requirements:

- iOS 17+
- Wi-Fi enabled
- Local Network permission enabled

Installation:

1. Download LaneSync Connect.
2. Open the app.
3. Sign in.
4. Grant requested permissions.
5. Pair your comma device.

---

## Android

Status:

```text
Coming Soon
```

Android support is planned for a future release.

---

# Pairing Your Device

## Step 1

Connect both devices to the same network.

Examples:

- Phone Hotspot
- Vehicle Wi-Fi
- Home Wi-Fi

---

## Step 2

Open LaneSync Connect.

---

## Step 3

Tap:

```text
Pair Device
```

---

## Step 4

Select your comma device.

---

## Step 5

Confirm pairing.

Example:

```text
Device Found

LaneSync Pilot

Pair?
```

Select **Yes**.

---

# Testing Navigation

## Apple Maps

1. Open Apple Maps.
2. Start navigation.
3. Begin driving.

Verify that the HUD displays:

```text
Turn Right
0.8 mi
```

---

## Google Maps

1. Open Google Maps.
2. Start a route.
3. Verify route synchronization.

Expected:

```text
Navigation Connected
```

---

## Waze

1. Open Waze.
2. Start navigation.
3. Verify instructions appear on the comma display.

---

# Navigation Settings

Navigate to:

```text
Settings
 └─ LaneSync Pilot
     └─ Navigation
```

Available settings:

| Setting | Description |
|----------|-------------|
| Enable Navigation | Enables navigation integration |
| Navigation HUD | Shows turn-by-turn instructions |
| Route Awareness | Allows planner route awareness |
| Lane Guidance | Displays lane recommendations |
| ETA Display | Shows estimated arrival time |
| Debug Mode | Displays navigation diagnostics |

---

# Developer Settings

Advanced navigation diagnostics:

```text
Settings
 └─ Developer
     └─ Navigation Debug
```

Information displayed:

```text
Connected: Yes

Source:
Apple Maps

Route Active:
Yes

Next Turn:
Right

Distance:
0.6 mi
```

---

# Troubleshooting

## No Navigation Instructions

Check:

- LaneSync Connect installed
- Phone connected to Wi-Fi
- Navigation enabled
- Route currently active

---

## Phone Not Pairing

Verify:

- Same network
- Local Network permission enabled
- LaneSync Connect running

---

## Navigation Disconnects

Check:

- Weak Wi-Fi signal
- Hotspot disabled
- Device reboot required

---

## HUD Not Displaying Directions

Verify:

```text
Settings
 └─ Navigation HUD
     └─ Enabled
```

---

# Future Features

Planned navigation enhancements include:

- Android Auto integration
- CarPlay integration
- Offline route synchronization
- Traffic signal timing awareness
- Navigation-aware speed control
- Hazard-aware rerouting
- Cloud route synchronization
- Fleet route management

---

# Next Steps

Continue to:

- V2I Overview
- Connectivity
- Speed Intelligence
- Dashcam
- Mobile Applications
- Development Guide
- FAQ