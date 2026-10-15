# Pin Maps

Complete GPIO pin assignments for all WCB hardware versions. Pin assignments vary by hardware version to accommodate different board layouts and component availability.

---

## Table of Contents
- [Overview](#overview)
- [Version 1.0 (LilyGo T7 V1.5)](#version-10-lilygo-t7-v15)
- [Version 2.1 (Custom Board)](#version-21-custom-board)
- [Version 2.3 (Custom Board)](#version-23-custom-board)
- [Version 2.4 (Custom Board)](#version-24-custom-board)
- [Version 3.2 (DIY Version)](#version-32-diy-version)
- [Pin Conflict Resolution](#pin-conflict-resolution)
- [Reserved Pins](#reserved-pins)

---

## Overview

### Hardware Version Selection

**Set your hardware version:**
```
?HW10    // Version 1.0
?HW21    // Version 2.1
?HW23    // Version 2.3
?HW24    // Version 2.4
?HW32    // Version 3.2
```

**Check current version:**
```
?CONFIG
```

**Important:** Setting the wrong hardware version will cause pin conflicts and communication failures. Always verify your board version before configuration.

### Pin Assignment Priority

When features compete for pins:
1. **Kyber Communication** (the Kyber's own port — Serial1 or Serial2)
2. **PWM Input/Output**
3. **Normal Serial Communication**
4. **LED indicators**

---

## Version 1.0 (LilyGo T7 V1.5)

### Serial Ports

| Port | TX Pin | RX Pin | Type | Notes |
|------|--------|--------|------|-------|
| Serial1 | GPIO 5 | GPIO 32 | Hardware | Primary port |
| Serial2 | GPIO 26 | GPIO 18 | Hardware | Secondary port |
| Serial3 | GPIO 27 | GPIO 25 | Software | Standard device |
| Serial4 | GPIO 4 | GPIO 21 | Software | Standard device |
| Serial5 | GPIO 22 | GPIO 23 | Software | Standard device |

### LED Indicators

| Function | Pin | Type | Notes |
|----------|-----|------|-------|
| Onboard LED | GPIO 19 | Standard LED | Green LED |
| Status LED | GPIO 12 | Standard/NeoPixel | Not typically used |

### Available for PWM

Software serial pins (Serial3-5) can be reconfigured for PWM when not needed for serial communication.

**Command to set version:**
```
?HW10
?REBOOT
```

---

## Version 2.1 (Custom Board)

### Serial Ports

| Port | TX Pin | RX Pin | Type | Notes |
|------|--------|--------|------|-------|
| Serial1 | GPIO 8 | GPIO 5 | Hardware | Kyber/Maestro |
| Serial2 | GPIO 20 | GPIO 7 | Hardware | Kyber/Maestro |
| Serial3 | GPIO 15 | GPIO 4 | Software | Standard device |
| Serial4 | GPIO 14 | GPIO 27 | Software | Standard device |
| Serial5 | GPIO 13 | GPIO 12 | Software | Standard device |

### LED Indicators

| Function | Pin | Type | Notes |
|----------|-----|------|-------|
| Onboard LED | GPIO 25 | Standard LED | Not typically used |
| Status LED | GPIO 19 | NeoPixel | RGB status indicator |

### PWM Capable Pins

When serial ports are not in use, these pins can be reconfigured for PWM:
- GPIO 4 (Serial3 RX)
- GPIO 12 (Serial5 RX)
- GPIO 13 (Serial5 TX)
- GPIO 14 (Serial4 TX)
- GPIO 15 (Serial3 TX)
- GPIO 27 (Serial4 RX)

**Command to set version:**
```
?HW21
?REBOOT
```

---

## Version 2.3 (Custom Board)

### Serial Ports

| Port | TX Pin | RX Pin | Type | Notes |
|------|--------|--------|------|-------|
| Serial1 | GPIO 8 | GPIO 21 | Hardware | Kyber/Maestro |
| Serial2 | GPIO 20 | GPIO 7 | Hardware | Kyber/Maestro |
| Serial3 | GPIO 25 | GPIO 4 | Software | Standard device |
| Serial4 | GPIO 14 | GPIO 27 | Software | Standard device |
| Serial5 | GPIO 13 | GPIO 26 | Software | Standard device |

### LED Indicators

| Function | Pin | Type | Notes |
|----------|-----|------|-------|
| Onboard LED | GPIO 32 | Standard LED | Not typically used |
| Status LED | GPIO 19 | NeoPixel | RGB status indicator |

### PWM Capable Pins

When serial ports are not in use:
- GPIO 4 (Serial3 RX)
- GPIO 13 (Serial5 TX)
- GPIO 14 (Serial4 TX)
- GPIO 21 (Serial1 RX)
- GPIO 25 (Serial3 TX)
- GPIO 26 (Serial5 RX)
- GPIO 27 (Serial4 RX)

### Differences from Version 2.1

- Serial1 RX: GPIO 5 → GPIO 21
- Serial3 TX: GPIO 15 → GPIO 25
- Serial5 RX: GPIO 12 → GPIO 26
- Onboard LED: GPIO 25 → GPIO 32

**Command to set version:**
```
?HW23
?REBOOT
```

---

## Version 2.4 (Custom Board)

### Serial Ports

| Port | TX Pin | RX Pin | Type | Notes |
|------|--------|--------|------|-------|
| Serial1 | GPIO 8 | GPIO 21 | Hardware | Kyber/Maestro |
| Serial2 | GPIO 20 | GPIO 7 | Hardware | Kyber/Maestro |
| Serial3 | GPIO 25 | GPIO 4 | Software | Standard device |
| Serial4 | GPIO 14 | GPIO 27 | Software | Standard device |
| Serial5 | GPIO 13 | GPIO 26 | Software | Standard device |

### LED Indicators

| Function | Pin | Type | Notes |
|----------|-----|------|-------|
| Onboard LED | GPIO 32 | Standard LED | Not typically used |
| Status LED | GPIO 19 | NeoPixel | RGB status indicator |

### PWM Capable Pins

Identical to Version 2.3:
- GPIO 4 (Serial3 RX)
- GPIO 13 (Serial5 TX)
- GPIO 14 (Serial4 TX)
- GPIO 21 (Serial1 RX)
- GPIO 25 (Serial3 TX)
- GPIO 26 (Serial5 RX)
- GPIO 27 (Serial4 RX)

### Notes

Version 2.4 has identical pin assignments to Version 2.3. Hardware differences may exist in board layout, connectors, or component selection.

**Command to set version:**
```
?HW24
?REBOOT
```

---

## Version 3.2 (DIY Version)

### Serial Ports

| Port | TX Pin | RX Pin | Type | Notes |
|------|--------|--------|------|-------|
| Serial1 | GPIO 4 | GPIO 5 | Hardware | Kyber/Maestro |
| Serial2 | GPIO 6 | GPIO 7 | Hardware | Kyber/Maestro |
| Serial3 | GPIO 15 | GPIO 16 | Software | Standard device |
| Serial4 | GPIO 17 | GPIO 18 | Software | Standard device |
| Serial5 | GPIO 9 | GPIO 10 | Software | Standard device |

### LED Indicators

| Function | Pin | Type | Notes |
|----------|-----|------|-------|
| Onboard LED | GPIO 32 | Standard LED | Not typically used |
| Status LED | GPIO 38 | NeoPixel | RGB status indicator |

### PWM Capable Pins

When serial ports are not in use:
- GPIO 4 (Serial1 TX)
- GPIO 5 (Serial1 RX)
- GPIO 9 (Serial5 TX)
- GPIO 10 (Serial5 RX)
- GPIO 15 (Serial3 TX)
- GPIO 16 (Serial3 RX)
- GPIO 17 (Serial4 TX)
- GPIO 18 (Serial4 RX)

### Design Considerations

Version 3.2 uses more commonly available GPIO pins suitable for DIY builds with generic ESP32 development boards.

**Command to set version:**
```
?HW32
?REBOOT
```

---

## Pin Conflict Resolution

### Automatic Priority System

The firmware automatically manages pin conflicts based on feature priority:

**Priority Order:**
1. Kyber (its own port, Serial1 or Serial2) - Highest
2. PWM Input/Output
3. Normal Serial Communication

### Kyber Configuration Impact

**Kyber Local (`?KYBER_LOCAL`):**
- Reserves the Kyber port's TX/RX — Serial1 or Serial2 (Serial2 unless you choose otherwise)
- The other hardware port and Serial3-5 are available for normal use, a Maestro or another device, or PWM (firmware 7.0+; earlier firmware reserved both Serial1 and Serial2)

**Kyber Remote (`?KYBER_REMOTE`):**
- Reserves Serial1 TX/RX
- Serial2-5 available for normal use or PWM

**No Kyber (`?KYBER_CLEAR`):**
- All serial ports available
- Any port can be used for PWM when not active

### PWM Configuration Impact

When PWM is configured on a port, that port's serial functionality is disabled. The system will warn you if attempting to configure PWM on a Kyber-reserved port.

**Example conflict:**
```
?KYBER_LOCAL          // Reserves the Kyber port (Serial2 by default)
?MAP,PWM,OUT,S2       // ERROR: ❌ Cannot use PWM on Serial2 - reserved for Kyber
```

**Resolution:**
```
?MAP,PWM,OUT,S1       // Use another port — Serial1 is free on a Kyber LOCAL board (7.0)
```
…or `?KYBER_CLEAR` to release the Kyber port.

### Checking for Conflicts

**View boot messages:**
```
(Monitor serial output during boot)
```

Boot sequence shows:
- Hardware version loaded
- Serial ports initialized
- Kyber configuration status
- PWM configuration (if any)

**View current configuration:**
```
?CONFIG
```

Shows all active settings and potential conflicts.

---

## Reserved Pins

### Always Reserved (All Versions)

These pins are used by the ESP32 for critical functions and should not be reassigned:

| Pin | Function | Notes |
|-----|----------|-------|
| GPIO 0 | Boot Mode | Pull LOW for programming |
| GPIO 1 | USB TX | Serial debug output |
| GPIO 3 | USB RX | Serial debug input |
| GPIO 6-11 | Flash | Internal flash memory (some ESP32s) |

### Strapping Pins

These pins affect boot behavior and should be used carefully:

| Pin | Function | Boot State |
|-----|----------|------------|
| GPIO 0 | Boot Mode | HIGH = Normal, LOW = Program |
| GPIO 2 | Boot Mode | Don't care for most configs |
| GPIO 12 | Flash Voltage | LOW = 3.3V (typical) |
| GPIO 15 | Boot Debug | LOW = Normal (typical) |

**Note:** Some versions use GPIO 12 and GPIO 15 for serial communication. This is acceptable as long as their state doesn't interfere with boot.

### Input-Only Pins (ESP32 Classic)

Some ESP32 variants have input-only pins:

| Pin | Capability | Usage |
|-----|------------|-------|
| GPIO 34 | Input Only | Sensors, PWM input |
| GPIO 35 | Input Only | Sensors, PWM input |
| GPIO 36 | Input Only | Sensors, PWM input |
| GPIO 39 | Input Only | Sensors, PWM input |

These are suitable for PWM input but cannot drive outputs.

---

## Quick Reference Tables

### Version Comparison

| Feature | V1.0 | V2.1 | V2.3 | V2.4 | V3.2 |
|---------|------|------|------|------|------|
| Board Type | LilyGo T7 | Custom | Custom | Custom | DIY |
| Serial1 TX | 5 | 8 | 8 | 8 | 4 |
| Serial1 RX | 32 | 5 | 21 | 21 | 5 |
| Status LED | 12/19 | 19 | 19 | 19 | 38 |
| LED Type | Standard | NeoPixel | NeoPixel | NeoPixel | NeoPixel |

### Serial Port Quick Reference

**Version 1.0:**
```
S1: TX5/RX32  S2: TX26/RX18  S3: TX27/RX25  S4: TX4/RX21  S5: TX22/RX23
```

**Version 2.1:**
```
S1: TX8/RX5  S2: TX20/RX7  S3: TX15/RX4  S4: TX14/RX27  S5: TX13/RX12
```

**Version 2.3/2.4:**
```
S1: TX8/RX21  S2: TX20/RX7  S3: TX25/RX4  S4: TX14/RX27  S5: TX13/RX26
```

**Version 3.2:**
```
S1: TX4/RX5  S2: TX6/RX7  S3: TX15/RX16  S4: TX17/RX18  S5: TX9/RX10
```

---

## Related Topics

- **[Serial Communication](Serial-Communication)** - Using serial ports
- **[PWM Passthrough](PWM-Passthrough)** - PWM configuration
- **[Kyber Support](Kyber-Support)** - Kyber pin reservation
- **[Hardware Setup](Getting-Started)** - Physical board setup
- **[Troubleshooting](Troubleshooting)** - Resolving conflicts

---

**Navigation:** [← Version 3.2 Build Guide](Version3.2_build) | [Home](Home) | [Power Requirements →](Power-Requirements)