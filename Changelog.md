# Changelog

Version history and release notes for WCB firmware.

---

## Major Version 5.3 (Current)

**Release Date:** November 2025

### New Features
- PWM Passthrough


### Bug Fixes
- Fixed Baud Rates persistent storage
- Fixed Timers bug where timers were not working without debugging on

---
## Version 5.2

**Release Date:** July 2025

### New Features
- Timer-based command execution with `;T` syntax
- Enhanced Kyber support with Local and Remote modes
- Kyber Debug feature added (maestro debugging)

---

## Version 5.1

**Release Date:** July 2025

### New Features
- Timer-based command execution with `;T` syntax
- Enhanced Kyber support with Local and Remote modes
- Improved NeoPixel initialization for Version 3.1
- Command comments using `***` delimiter
- Stop command for timer sequences (`?STOP`)

### Improvements
- Better GPIO conflict resolution
- Enhanced debug output for timer commands
- More robust NVS storage handling
- Improved serial buffer management

### Bug Fixes
- Fixed Kyber GPIO pin conflicts
- Resolved NVS namespace length issues
- Fixed software serial stability at higher baud rates
- Corrected ESP-NOW broadcast loop prevention

---

## Version 5.0

**Release Date:** November 2024

### Major Changes
- **Command structure redesign** - New syntax for all commands
- Separated local functions (`?`) from routing commands (`;`)
- Introduced WCB-to-WCB routing syntax (`;W2;S1`)

### New Features
- Stored command system with NVS persistence
- Configurable command delimiter
- Configurable function identifiers
- Key-value stored command system
- List and erase stored commands

### Improvements
- FreeRTOS task-based architecture
- Asynchronous command queue processing
- Better memory management
- Enhanced error handling

### Breaking Changes
- **All command syntax changed** - Old firmware commands not compatible
- Must reconfigure all stored commands
- Stealth controller configs need updating

---

## Version 4.x

**Release Date:** 2024

### Features
- Kyber support (basic)
- Maestro serial control
- ESP-NOW unicast and broadcast
- 5 serial ports operational
- Basic stored commands (array-based)

### Improvements
- Stable ESP-NOW communication
- Reliable serial bridging
- Persistent baud rate storage

---

## Version 3.x

**Release Date:** 2023

### Features
- ESP-NOW wireless communication
- Serial port bridging
- Configurable baud rates
- Basic command routing
- Hardware version support (V1.0, V2.1)

### Improvements
- Added broadcast control per port
- MAC address customization
- ESP-NOW password protection

---

## Version 2.x

**Release Date:** 2023

### Features
- Serial-to-serial bridging
- Multiple hardware versions
- Basic configuration via commands

---

## Version 1.x (Initial Release)

**Release Date:** 2022

### Features
- Basic serial port routing
- ESP-NOW proof of concept
- Version 1.0 hardware support

---

## Hardware Version History

### Version 3.1 (2024)
- ESP32-S3 based
- DIY-friendly design
- External NeoPixel support
- Updated pin assignments

### Version 2.4 (2024)
- Minor pin revisions from V2.3
- Improved layout

### Version 2.3 (2024)
- Pin assignment updates
- Improved serial port routing

### Version 2.1 (2023)
- First custom PCB design
- Integrated ESP32-PICO-MINI-02
- Onboard NeoPixel
- 5V terminal block

### Version 1.0 (2022)
- LilyGo T7 V1.5 based
- Proof of concept
- Basic functionality

---

## Migration Guides

### 4.x to 5.x

**Required changes:**
1. Update all commands to new syntax:
   - Old: `W2S1:PP100` → New: `;W2;S1:PP100`
   - Old: `#C1` → New: `;C1` or `;Ckey`
2. Re-store all saved commands with new syntax
3. Update Stealth controller config.txt
4. Reconfigure WCB settings

**Process:**
```
?WCB_ERASE              # Clear old settings
?HW21^?WCB1^...         # Reconfigure
?CSwave,;M11^...        # Re-store commands
```

### 3.x to 4.x

**Changes:**
- Kyber support added
- Maestro control via WCB
- Enhanced stored commands

**No breaking changes** - commands compatible

---

## Known Issues

### Current (v5.1)

**Minor Issues:**
- Software serial (Serial3-5) unreliable above 57600 baud
- NeoPixel initialization on V3.1 occasionally requires multiple attempts
- Timer commands limited to 30 minutes max delay

**Workarounds:**
- Use hardware serial (Serial1-2) for >57600 baud
- V3.1 includes retry logic for NeoPixel
- Chain multiple timer groups for longer sequences

### Resolved in v5.1

- ✅ Kyber GPIO conflicts (fixed with priority system)
- ✅ NVS namespace length errors (fixed with shorter names)
- ✅ ESP-NOW broadcast loops (fixed with flag system)
- ✅ Serial buffer overflow (fixed with queue system)

---

## Upcoming Features

### Planned for v6.0

**Under consideration:**
- PWM passthrough functionality
- RC receiver integration
- Web-based configuration interface
- Bluetooth LE support
- Additional stored command slots
- Command macros with variables

**Not guaranteed - community feedback welcome**

---

## Compatibility Matrix

| Firmware | HW v1.0 | HW v2.1 | HW v2.3 | HW v2.4 | HW v3.1 |
|----------|---------|---------|---------|---------|---------|
| v5.1 | ✅ | ✅ | ✅ | ✅ | ✅ |
| v5.0 | ✅ | ✅ | ✅ | ✅ | ✅ |
| v4.x | ✅ | ✅ | ✅ | ✅ | ❌ |
| v3.x | ✅ | ✅ | ⚠️ | ❌ | ❌ |

✅ Fully supported | ⚠️ Limited support | ❌ Not supported

---

## Support Policy

**Current version:** v5.1
- Full support and updates
- Bug fixes and improvements
- New feature development

**Previous version:** v5.0
- Critical bug fixes only
- No new features

**Older versions:** v4.x and earlier
- No support
- Upgrade recommended

---

## Contributing

### Reporting Bugs

1. Enable debug mode: `?DON`
2. Capture serial output
3. Note firmware version: Check boot message
4. Post on Astromech.net forums with:
   - Hardware version
   - Firmware version
   - Debug output
   - Steps to reproduce

### Feature Requests

Post on Astromech.net forums with:
- Description of feature
- Use case
- Benefits

### Code Contributions

- Repository: GitHub - greghulette/Wireless_Communication_Board-WCB
- License: GPL-3.0
- Pull requests welcome

---

## Related Topics
- [Getting Started](Getting-Started)
- [Technical Specifications](Technical-Specifications)
- [FAQ](FAQ)

---

**Navigation:** [← Code Examples](Code-Examples) | [Home](Home)