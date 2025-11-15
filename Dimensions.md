# Dimensions

Physical specifications and mechanical dimensions for all WCB hardware versions. Use this information for enclosure design, mounting, and installation planning.

---

## Table of Contents
- [Overview](#overview)
- [Version 1.0 (LilyGo T7 V1.5)](#version-10-lilygo-t7-v15)
- [Version 2.1 (Custom Board)](#version-21-custom-board)
- [Version 2.3 (Custom Board)](#version-23-custom-board)
- [Version 2.4 (Custom Board)](#version-24-custom-board)
- [Version 3.2 (DIY Version)](#version-31-diy-version)
- [Connector Specifications](#connector-specifications)
- [Mounting Guidelines](#mounting-guidelines)
- [Enclosure Recommendations](#enclosure-recommendations)

---

## Overview

### Key Measurements

Each WCB version has different physical characteristics based on the base board and component layout:

- **Board dimensions** - Length × Width × Height
- **Mounting holes** - Diameter and spacing
- **Connector locations** - Position and clearance requirements
- **Component clearances** - Minimum spacing for enclosures

### Measurement Notes

- All dimensions in millimeters (mm)
- Measurements from board edge to board edge (PCB only)
- Add connector and component height for total clearance
- Account for wire bend radius in enclosure design

---

## Version 1.0 (LilyGo T7 V1.5)

### Board Dimensions

**Based on LilyGo T7 V1.5 ESP32 Development Board**

![Version 1.0 Dimensions](./Images/DimensionsV1.0.png)

| Measurement | Value |
|-------------|-------|
| Length | 51.0 mm |
| Width | 25.4 mm |
| PCB Thickness | 1.6 mm |
| Height (with components) | ~10 mm |
| Weight | ~8 g |

### Mounting Holes

**Pattern:**
- 4 mounting holes
- M2.5 or M3 compatible
- Hole diameter: 3.0 mm
- Pattern: Standard LilyGo T7 layout

**Spacing:**
- Length spacing: 45.7 mm
- Width spacing: 20.3 mm

### Connector Locations

**USB-C Connector:**
- Position: Short edge (end)
- Clearance needed: 10 mm from edge
- Height above PCB: 3.2 mm

**Serial Connectors:**
- Type: Header pins (2.54mm pitch)
- Positions: Both long edges
- Typical: 2-pin or 3-pin headers per port

**Status LED:**
- Position: GPIO 19
- Type: Surface mount or through-hole
- Clearance: 5 mm diameter

### Component Clearances

**Minimum Enclosure Dimensions:**
- Interior Length: 55 mm
- Interior Width: 30 mm  
- Interior Height: 15 mm (allows wire clearance)

**Recommended Enclosure:**
- 60 × 35 × 20 mm (external)

---

## Version 2.1 (Custom Board)

### Board Dimensions

**Custom WCB PCB Design**

![Version 2.1 Dimensions](./Images/DimensionsV2.1.png)

| Measurement | Value |
|-------------|-------|
| Length | TBD mm |
| Width | TBD mm |
| PCB Thickness | 1.6 mm |
| Height (with components) | TBD mm |
| Weight | TBD g |

### Mounting Holes

**Pattern:**
- Number of holes: TBD
- Hole diameter: TBD mm
- Mounting hardware: M2.5 or M3

**Spacing:**
- Length spacing: TBD mm
- Width spacing: TBD mm

### Connector Locations

**USB Connector:**
- Position: TBD
- Type: USB-C or Micro USB
- Clearance needed: 10 mm

**Serial Port Connectors:**
- Type: TBD (JST-XH, terminal blocks, headers)
- Pitch: 2.54 mm or custom
- Positions: TBD

**Status LED:**
- Position: GPIO 19
- Type: WS2812B NeoPixel (5050 package)
- Clearance: 8 mm diameter

**Power Connector:**
- Position: TBD
- Type: TBD
- Voltage: See [Power](Power) page

### Component Clearances

**Minimum Enclosure Dimensions:**
- Interior Length: TBD mm
- Interior Width: TBD mm
- Interior Height: TBD mm

---

## Version 2.3 (Custom Board)

### Board Dimensions

**Custom WCB PCB Design**

| Measurement | Value |
|-------------|-------|
| Length | TBD mm |
| Width | TBD mm |
| PCB Thickness | 1.6 mm |
| Height (with components) | TBD mm |
| Weight | TBD g |

### Mounting Holes

**Pattern:**
- Number of holes: TBD
- Hole diameter: TBD mm
- Mounting hardware: M2.5 or M3

**Spacing:**
- Length spacing: TBD mm
- Width spacing: TBD mm

### Connector Locations

**USB Connector:**
- Position: TBD
- Type: USB-C or Micro USB
- Clearance needed: 10 mm

**Serial Port Connectors:**
- Type: TBD
- Pitch: 2.54 mm or custom
- Positions: TBD

**Status LED:**
- Position: GPIO 19
- Type: WS2812B NeoPixel
- Clearance: 8 mm diameter

### Differences from Version 2.1

Pin assignments differ (see [Pin Maps](Pin-Maps)), but physical dimensions may be similar or identical.

### Component Clearances

**Minimum Enclosure Dimensions:**
- Interior Length: TBD mm
- Interior Width: TBD mm
- Interior Height: TBD mm

---

## Version 2.4 (Custom Board)

### Board Dimensions

**Custom WCB PCB Design**

| Measurement | Value |
|-------------|-------|
| Length | TBD mm |
| Width | TBD mm |
| PCB Thickness | 1.6 mm |
| Height (with components) | TBD mm |
| Weight | TBD g |

### Mounting Holes

**Pattern:**
- Number of holes: TBD
- Hole diameter: TBD mm
- Mounting hardware: M2.5 or M3

**Spacing:**
- Length spacing: TBD mm
- Width spacing: TBD mm

### Connector Locations

**USB Connector:**
- Position: TBD
- Type: USB-C or Micro USB
- Clearance needed: 10 mm

**Serial Port Connectors:**
- Type: TBD
- Pitch: 2.54 mm or custom
- Positions: TBD

**Status LED:**
- Position: GPIO 19
- Type: WS2812B NeoPixel
- Clearance: 8 mm diameter

### Component Clearances

**Minimum Enclosure Dimensions:**
- Interior Length: TBD mm
- Interior Width: TBD mm
- Interior Height: TBD mm

---

## Version 3.2 (DIY Version)

### Board Dimensions

**Generic ESP32 Development Board**

![Version 3.2 Dimensions](./Images/DimensionsV3.2.png)

| Measurement | Value |
|-------------|-------|
| Length | Varies by board |
| Width | Varies by board |
| PCB Thickness | 1.6 mm (typical) |
| Height (with components) | 10-15 mm (typical) |
| Weight | 8-15 g (typical) |

### Common ESP32 Board Dimensions

**ESP32 DevKit V1:**
- Length: 48.5 mm
- Width: 25.4 mm
- Mounting: Breadboard or headers

**ESP32 WROOM-32:**
- Length: 51.0 mm
- Width: 28.0 mm
- Mounting: Surface mount or headers

**NodeMCU-32S:**
- Length: 58.0 mm
- Width: 31.0 mm
- Mounting: Breadboard compatible

### External Components

Version 3.2 typically requires external components:

**NeoPixel LED:**
- Package: 5050 (5×5 mm)
- Wire length: Keep <300 mm
- Mounting: Adhesive or PCB mount

**Serial Connectors:**
- Type: Your choice (screw terminals, headers, JST)
- Spacing: 2.54 mm pitch recommended
- Location: Per your wiring design

### Component Clearances

**Minimum Enclosure Dimensions:**
- Depends on chosen ESP32 board
- Add 10 mm to all dimensions for wire clearance
- Account for connector types

**Example for DevKit V1:**
- Interior: 60 × 35 × 20 mm (minimum)

---

## Connector Specifications

### Serial Port Connectors

**Recommended Types:**

**JST-XH (Polarized):**
- Pitch: 2.5 mm
- Pins: 2-pin (TX/RX) or 3-pin (TX/RX/GND)
- Benefits: Polarized, secure, compact
- Availability: Common, inexpensive

**Screw Terminals:**
- Pitch: 2.54 mm or 3.5 mm
- Pins: 2-position minimum
- Benefits: Toolless field wiring
- Drawbacks: Larger footprint

**Header Pins:**
- Pitch: 2.54 mm (0.1")
- Type: Male or female
- Benefits: Breadboard compatible
- Drawbacks: Not polarized

### Power Connectors

**Recommended:**
- JST-XH 2-pin
- Screw terminal 2-position
- Barrel jack (2.1 mm or 2.5 mm)
- USB connector (if USB powered)

See [Power](Power) page for electrical specifications.

### USB Programming

**Version 1.0:**
- USB-C connector
- Onboard USB-to-Serial (CP2104 or CH340)

**Versions 2.1-3.2:**
- Depends on board design
- May require external USB-to-Serial adapter
- Common: CP2102, CH340G, FTDI

---

## Mounting Guidelines

### Standoff Recommendations

**Material:**
- Nylon (non-conductive)
- Brass (if grounding needed)
- Plastic (lightweight applications)

**Height:**
- 5 mm minimum (prevent shorts)
- 8-10 mm typical (wire clearance)
- 15 mm+ (tall components underneath)

**Thread:**
- M2.5 common for small boards
- M3 common for custom boards

### Mounting Methods

**Standoffs + Screws:**
- Most secure
- Vibration resistant
- Allows stacking
- Recommended for permanent installation

**Adhesive Mounts:**
- Quick installation
- Good for prototyping
- Use dual-lock Velcro for removability
- Not recommended for high-vibration

**DIN Rail Mounting:**
- Industrial applications
- Requires DIN rail adapter
- Good cable management
- Removable/serviceable

### Vibration Considerations

**Low Vibration (stationary installations):**
- Adhesive acceptable
- Light standoffs OK

**Medium Vibration (mobile robotics):**
- Use standoffs with lock washers
- Secure all connectors
- Strain relief on wires

**High Vibration (vehicles, drones):**
- Threadlocker on all screws
- Vibration-damping mounts
- Conformal coating on PCB
- Secure connectors (JST, locking)

---

## Enclosure Recommendations

### Material Selection

**3D Printed (PLA/PETG):**
- ✅ Custom fit for your design
- ✅ Rapid prototyping
- ✅ Mounting features built-in
- ⚠️ Lower strength than injection molded

**3D Printed (ABS/ASA):**
- ✅ Better temperature resistance
- ✅ Stronger than PLA
- ✅ UV resistant (ASA)
- ⚠️ Requires heated enclosure for printing

**Injection Molded Plastic:**
- ✅ Professional appearance
- ✅ High strength
- ✅ Standard sizes available
- ⚠️ Limited customization
- ⚠️ More expensive

**Aluminum:**
- ✅ Excellent heat dissipation
- ✅ EMI shielding
- ✅ Very durable
- ⚠️ Ensure PCB isolation (standoffs)
- ⚠️ Heavier

### Ventilation

**Heat Dissipation:**
- ESP32 generates minimal heat
- Voltage regulator may heat under load
- Consider small vent holes or slots

**Moisture Protection:**
- Use sealed enclosure for outdoor
- IP65+ for weather exposure
- Conformal coating recommended

### Cable Management

**Strain Relief:**
- Cable glands at enclosure entry
- Zip tie anchors inside enclosure
- Prevent stress on connectors

**Wire Routing:**
- Plan wire paths before assembly
- Keep power and signal separated
- Label wires for serviceability

**Connector Accessibility:**
- USB connector accessible for programming
- Consider using panel-mount USB extension

### Example Enclosures

**Hammond 1593K (Small):**
- 66 × 66 × 28 mm
- Good for Version 1.0
- Available in multiple colors

**Hammond 1551 Series:**
- Various sizes
- Flanged lid
- Mounting ears option

**Custom 3D Printed:**
- Design to exact specifications
- Integrate mounting features
- Add labels and indicators

---

## Installation Tips

### Before Installation

1. **Test functionality** on bench first
2. **Verify hardware version** setting
3. **Check all connections** with multimeter
4. **Program and configure** before mounting

### During Installation

1. **Use anti-static precautions**
2. **Install standoffs** first
3. **Route wires** before securing board
4. **Leave service access** to USB port
5. **Label all connections**

### After Installation

1. **Verify LED indicators** function
2. **Test serial communication** on all ports
3. **Check ESP-NOW** communication (if multi-board)
4. **Document configuration** for future reference
5. **Take photos** of wiring for troubleshooting

---

## Dimensional Drawings

### Creating Custom Enclosures

**Tools:**
- FreeCAD (free, open source)
- Fusion 360 (free for hobbyists)
- OnShape (free, web-based)
- TinkerCAD (simple, web-based)

**Process:**
1. Measure actual board carefully
2. Add 2-5 mm clearance on all sides
3. Account for connector protrusion
4. Design mounting features
5. Add wire access holes
6. Test fit with prototype (cardboard or 3D print)

### CAD Models

**Community Resources:**
Check the GitHub repository for:
- PCB layout files (if available)
- Example enclosure designs
- Mounting bracket templates
- Cable management solutions

---

## Related Topics

- **[Pin Maps](Pin-Maps)** - GPIO assignments
- **[Power](Power)** - Electrical specifications
- **[Hardware Setup](Hardware-Setup)** - Assembly instructions
- **[Getting Started](Getting-Started)** - Initial configuration
- **[Troubleshooting](Troubleshooting)** - Common issues

---

**Navigation:** [← Pin Maps](Pin-Maps) | [Home](Home) | [Power →](Power)