This guide covers installing **LaneSync Pilot** on a compatible comma device.

---

# Requirements

Before installing LaneSync Pilot, ensure you have:

## Supported Hardware

- comma 4  (Recommended)
- comma 3X (Recommended)
- comma 3

## Supported Vehicle

Your vehicle must be supported by openpilot and compatible with LaneSync Pilot.

See the **Supported Vehicles** page for a complete compatibility list.

## Internet Connection

Required during installation:

- Wi-Fi
- Mobile Hotspot
- LTE Connection

## GitHub Access

You will need access to the LaneSync Pilot repository.

---

# Installation Methods

LaneSync Pilot can be installed using one of the following methods:

1. Device Setup Installation (Recommended)
2. Existing Device Installation
3. Developer Installation

---

# Method 1: Device Setup Installation

If your comma device is not yet configured:

## Step 1

Power on the device and complete the initial setup process.

## Step 2

Connect to Wi-Fi.

## Step 3

When prompted for a custom software URL, enter the LaneSync Pilot installer URL.

Example:

```text
https://github.com/lanesync-pilot/lanesync-pilot
```

## Step 4

Continue setup.

The device will automatically:

- Download LaneSync Pilot
- Install required dependencies
- Configure system services
- Reboot when complete

---

# Method 2: Install on Existing Device

If openpilot is already installed:

## Connect via SSH

```bash
ssh comma@<device-ip>
```

## Navigate to Data Directory

```bash
cd /data
```

## Backup Existing Installation

```bash
mv openpilot openpilot-backup
```

## Clone LaneSync Pilot

```bash
git clone https://github.com/lanesync-pilot/lanesync-pilot.git openpilot
```

## Enter Repository

```bash
cd openpilot
```

## Reboot

```bash
sudo reboot
```

---

# Method 3: Developer Installation

For developers who want to modify the source code.

## Clone Repository

```bash
git clone https://github.com/lanesync-pilot/lanesync-pilot.git
```

## Enter Repository

```bash
cd lanesync-pilot
```

## Install Dependencies

```bash
pip3 install -r requirements.txt
```

## Run Development Environment

```bash
./launch_openpilot.sh
```

---

# First Startup

After installation:

1. Start your vehicle.
2. Wait for LaneSync Pilot to launch.
3. Confirm the startup screen displays:

```text
LaneSync Pilot
Version 1.0.0
```

---

# Verify Installation

Open:

```text
Settings
 └─ About
```

Verify:

| Setting | Expected |
|----------|----------|
| Software | LaneSync Pilot |
| Version | 1.0.0 |
| Device Status | Ready |
| Connectivity | Connected |

---

# Initial Configuration

After installation, enable desired features.

## Enable V2I

```bash
params set V2IEnabled 1
```

## Enable Navigation Integration

```bash
params set PhoneNavEnabled 1
```

## Enable Speed Limit Following

```bash
params set SpeedLimitControl 1
```

---

# Configure Connectivity

LaneSync Pilot supports:

## Wi-Fi

Recommended for:

- Navigation Sync
- Updates
- Testing

## LTE

Supported carriers:

- AT&T
- T-Mobile
- Verizon

Carrier profiles can be found in:

```text
att/
tmobile/
verizon/
```

---

# Installing Carrier Profiles

## AT&T

```bash
cp att/* /data/carrier/
```

## T-Mobile

```bash
cp tmobile/* /data/carrier/
```

## Verizon

```bash
cp verizon/* /data/carrier/
```

Restart networking after installation.

---

# Installing LaneSync Connect

LaneSync Connect is required for navigation synchronization.

## iPhone

1. Install LaneSync Connect.
2. Enable Local Network Access.
3. Enable Background App Refresh.
4. Sign in to your LaneSync account.

## Android

Coming soon.

---

# Post-Installation Checklist

Verify the following:

- [ ] LaneSync Pilot boots successfully
- [ ] Vehicle connects normally
- [ ] Navigation integration enabled
- [ ] Phone connected
- [ ] Wi-Fi working
- [ ] LTE working (if equipped)
- [ ] V2I enabled
- [ ] Speed limit awareness enabled

---

# Updating LaneSync Pilot

To update:

```bash
cd /data/openpilot

git pull
```

Reboot after updating:

```bash
sudo reboot
```

---

# Uninstalling LaneSync Pilot

Restore a previous installation:

```bash
cd /data

rm -rf openpilot

mv openpilot-backup openpilot
```

Reboot:

```bash
sudo reboot
```

---

# Troubleshooting

## Installation Failed

Check:

- Internet connection
- GitHub accessibility
- Storage availability

---

## Device Won't Boot

Try:

```bash
git reset --hard
```

Or restore from backup.

---

## Navigation Not Working

Verify:

- Phone connected
- LaneSync Connect installed
- Navigation enabled

---

## V2I Not Working

Verify:

- V2I enabled
- Infrastructure simulator running
- Network connectivity available

---

# Next Steps

After installation, continue to:

- Getting Started
- Supported Vehicles
- V2I Setup
- Navigation Integration
- Connectivity
- Speed Intelligence
- Development Guide
- FAQ

Welcome to LaneSync Pilot.