LaneSync Pilot is designed to support **all vehicles currently compatible with openpilot 0.11.1**.

Because LaneSync Pilot is built on top of openpilot, vehicle compatibility generally follows the same compatibility matrix as openpilot while adding additional connected features such as:

- Vehicle-to-Infrastructure (V2I)
- Navigation Integration
- Speed Intelligence
- LaneSync Connect
- Future Dashcam Services
- Smart Routing
- Traffic Signal Awareness

---

# Vehicle Compatibility

LaneSync Pilot supports vehicles from the following manufacturers that are currently supported by openpilot.

## Acura

Supported Acura vehicles compatible with openpilot.

Examples:

- Acura ILX
- Acura MDX
- Acura RDX
- Acura TLX

---

## Audi

Supported Audi vehicles compatible with openpilot.

Examples:

- Audi A3
- Audi Q3
- Audi Q5

---

## Chevrolet

Supported Chevrolet vehicles compatible with openpilot.

Examples:

- Chevrolet Bolt EUV
- Chevrolet Silverado
- Chevrolet Equinox

---

## Chrysler

Supported Chrysler vehicles compatible with openpilot.

Examples:

- Chrysler Pacifica

---

## Dodge

Supported Dodge vehicles compatible with openpilot.

Examples:

- Dodge Durango
- Dodge Ram (supported trims)

---

## Ford

Supported Ford vehicles compatible with openpilot.

Examples:

- Ford Escape
- Ford Explorer
- Ford F-150
- Ford Maverick
- Ford Mustang Mach-E

---

## Genesis

Supported Genesis vehicles compatible with openpilot.

Examples:

- Genesis G70
- Genesis G80
- Genesis G90
- Genesis GV60
- Genesis GV70
- Genesis GV80

---

## Honda

Supported Honda vehicles compatible with openpilot.

Examples:

- Honda Accord
- Honda Civic
- Honda CR-V
- Honda HR-V
- Honda Insight
- Honda Odyssey
- Honda Passport
- Honda Pilot
- Honda Ridgeline

---

## Hyundai

Supported Hyundai vehicles compatible with openpilot.

Examples:

- Hyundai Elantra
- Hyundai IONIQ
- Hyundai IONIQ 5
- Hyundai IONIQ 6
- Hyundai Kona
- Hyundai Palisade
- Hyundai Santa Fe
- Hyundai Sonata
- Hyundai Tucson
- Hyundai Veloster

---

## Kia

Supported Kia vehicles compatible with openpilot.

Examples:

- Kia EV6
- Kia K5
- Kia Niro
- Kia Optima
- Kia Seltos
- Kia Sorento
- Kia Soul
- Kia Sportage
- Kia Telluride

---

## Lexus

Supported Lexus vehicles compatible with openpilot.

Examples:

- Lexus ES
- Lexus IS
- Lexus NX
- Lexus RX
- Lexus UX

---

## Lincoln

Supported Lincoln vehicles compatible with openpilot.

Examples:

- Lincoln Aviator
- Lincoln Corsair
- Lincoln Nautilus

---

## Mazda

Supported Mazda vehicles compatible with openpilot.

Examples:

- Mazda CX-5
- Mazda CX-9
- Mazda CX-50
- Mazda Mazda3

---

## Nissan

Supported Nissan vehicles compatible with openpilot.

Examples:

- Nissan Altima
- Nissan Leaf
- Nissan Rogue

---

## Subaru

Supported Subaru vehicles compatible with openpilot.

Examples:

- Subaru Ascent
- Subaru Crosstrek
- Subaru Forester
- Subaru Legacy
- Subaru Outback

---

## Tesla

Supported Tesla vehicles through community integrations.

Examples:

- Tesla Model 3
- Tesla Model Y
- Tesla Model S
- Tesla Model X

---

## Toyota

Supported Toyota vehicles compatible with openpilot.

Examples:

- Toyota Avalon
- Toyota Camry
- Toyota Corolla
- Toyota Highlander
- Toyota Prius
- Toyota RAV4
- Toyota Sienna
- Toyota Tacoma
- Toyota Tundra

---

## Volkswagen

Supported Volkswagen vehicles compatible with openpilot.

Examples:

- Volkswagen Atlas
- Volkswagen Golf
- Volkswagen ID.4
- Volkswagen Jetta
- Volkswagen Passat
- Volkswagen Tiguan

---

# Feature Availability

Vehicle support varies by platform and model year.

## Core Support

Most supported vehicles include:

- Lane Centering
- Adaptive Cruise Control
- Steering Control
- Driver Monitoring
- Automatic Resume

---

## LaneSync Features

LaneSync Pilot adds:

| Feature | Availability |
|----------|----------|
| Navigation Integration | All Supported Vehicles |
| Speed Intelligence | All Supported Vehicles |
| LaneSync Connect | All Supported Vehicles |
| Cloud Services | Future Release |
| Dashcam Platform | Future Release |
| Smart Routing | Supported |
| OTA Updates | Supported |

---

## V2I Compatibility

V2I support is vehicle-independent.

Any LaneSync Pilot vehicle can use V2I features when:

- Infrastructure is available
- Internet connectivity is available
- V2I services are enabled

Supported V2I features include:

- Traffic Signal Timing
- Speed Advisories
- Construction Alerts
- School Zone Warnings
- Hazard Notifications
- Future Smart City Services

---

# Vehicle Detection

LaneSync Pilot automatically detects:

```text
Vehicle Information

Manufacturer
Model
Model Year
Supported Features
Firmware Version
```

Example:

```text
2026 Kia Sorento

Lane Centering: Enabled
Adaptive Cruise: Enabled
Navigation: Enabled
Speed Intelligence: Enabled
V2I Ready: Yes
```

---

# Compatibility Disclaimer

LaneSync Pilot follows openpilot vehicle compatibility.

Not all vehicles support every feature due to manufacturer limitations.

Features such as:

- Steering torque
- Auto resume
- Stop-and-go traffic
- Lane changes
- Navigation awareness

may vary by vehicle platform.

---

# Latest Compatibility List

Because new vehicles are added frequently, the most up-to-date compatibility information can always be found from the official openpilot supported vehicle database.

As new vehicles become compatible with openpilot, they are generally expected to become compatible with LaneSync Pilot as well.

---

# Next Steps

Continue to:

- Getting Started
- Installation
- Navigation Integration
- V2I Overview
- Connectivity
- Speed Intelligence
- Dashcam
- Development Guide
- FAQ