# Changelog

Version history and release notes for WCB firmware.

---
# Version 5.5 (January 28, 2026) (Current)

**Release Date:** January 26, 2026  
**Version String:** `5.5_281025RJAN2026`

### New Features
- **Raw Serial Mapping** - Binary device support for protocols without text terminators
  - New command syntax: `?SMSxR,outputs` (R flag only on input)
  - Reads bytes immediately, writes exact bytes (no `\r` terminator)
  - Dedicated FreeRTOS task for <10ms latency
  - ESP-NOW Target ID 8 for raw serial transport
  - Automatic broadcast disabling on mapped ports
  - Support for devices like MP3 Trigger, MIDI, DMX controllers
  - Examples: `?SMS3R,S5` or `?SMS3R,W1S5`
  - See [Raw Serial Mapping Guide](Raw-Serial-Mapping-Guide) for details

  ### Bug Fixes
  **Local WCB Identfier now ignores Local ID** - Previously if you sent a command with Wx and x was the local ID, then it would fail.  This update will now ignore the local ID and process the command.  

## Version 5.4 

**Release Date:** January 26, 2026  
**Version String:** `5.4_261550RJAN2026`

### New Features
- **Serial Mapping System Enhancement**: Updated serial mapping commands to use consistent `Sx` notation for both source and destination ports
  - Format: `?SMSS3,S1,S5` (was `?SM3,S1,S5`)
  - Removal format: `?SMRS3` (was `?SMR3`)

- **Broadcast Control Refinement**: Separated broadcast input and output control for granular filtering
  - `?SBIx1` / `?SBIx0` - Enable/disable broadcast INPUT from a port (prevents port from triggering broadcasts)
  - `?SBOx1` / `?SBOx0` - Enable/disable broadcast OUTPUT to a port (prevents port from receiving broadcasts)
  - Independent control allows one-way broadcast blocking
  - Serial mappings automatically enable input blocking to prevent broadcast loops
  - Deprecation notice: `?Sx0/1` still works but will be removed in future versions (use `?SBOx0/1` instead)


### Bug Fixes
- **Fixed `?WCB_ERASE` command**: Now properly clears the `stored_cmds` namespace
  - Previously missed clearing user-defined stored commands
  - All NVS namespaces now correctly erased on full reset

### Migration Notes
**To update broadcast control:**
1. Replace `?S31` with `?SBO31` (broadcast output enable for Serial3)
2. Replace `?S30` with `?SBO30` (broadcast output disable for Serial3)
3. Use `?SBI31` to allow Serial3 to trigger broadcasts (input enable)
4. Use `?SBI30` to block Serial3 from triggering broadcasts (input disable)

### Examples
**Broadcast filtering scenarios:**
```
?SBI30^?SBO31    # Serial3: Block INPUT, Allow OUTPUT (receive only, doesn't trigger broadcasts)
?SBI31^?SBO30    # Serial3: Allow INPUT, Block OUTPUT (can trigger broadcasts, doesn't receive them)
?SBI30^?SBO30    # Serial3: Complete isolation (no broadcast interaction)
?SBI31^?SBO31    # Serial3: Full broadcast participation (default)
```

### Deprecation Notice
- `?Sx0` and `?Sx1` commands are deprecated in favor of `?SBOx0` and `?SBOx1`
  - Old commands still functional but will be removed in v6.0
  - Update your configurations to use new broadcast output control syntax

## Major Version 5.3 

**Release Date:** November 2025

### New Features
- PWM Passthrough
- Added ESP-NOW statistics back into the code.  This is only for Unicast messages.  There is no reliable method to track broadcast messages withought adding code that would slow down the proccessing of the messages.
- Added Serial Labeling for ease of user interaction.
- Added a backup method that prints all user configurable data to the screen for the user to copy in into a text document.  All data can be captured in a single chained command and pasted as a single action.
- Added an option for checksum to ensure data/command integrity

### Bug Fixes
- Fixed Baud Rates persistent storage
- Fixed Timers bug where timers were not working without debugging on
- Fixed LED initialization bug

---
## Version 5.2

**Release Date:** July 2025

### New Features
- Timer-based command execution with `;T` syntax
- Enhanced Kyber support with Local and Remote modes
- Kyber Debug feature added (maestro debugging)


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

### 2.x to 3.x and higher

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
- Timer commands limited to 30 minutes max delay

**Workarounds:**
- Use hardware serial (Serial1-2) for >57600 baud
- Chain multiple timer groups for longer sequences

### Resolved in v5.1

- ✅ Kyber GPIO conflicts (fixed with priority system)
- ✅ NVS namespace length errors (fixed with shorter names)
- ✅ ESP-NOW broadcast loops (fixed with flag system)
- ✅ Serial buffer overflow (fixed with queue system)

---

## Upcoming Features

**Not guaranteed - community feedback welcome**

---

## Compatibility Matrix

| Firmware | HW v1.0 | HW v2.1 | HW v2.3 | HW v2.4 | HW v3.1 |HW v3.2 |
|----------|---------|---------|---------|---------|---------|---------|
| v5.1 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v5.0 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v4.x | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v3.x | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

✅ Fully supported | ⚠️ Limited support | ❌ Not supported

---

## Support Policy

**Current version:** v5.3
- Full support and updates
- Bug fixes and improvements
- New feature development

**Previous version:** v5.0
- Full support
- No new features

**Older versions:** v4.x and earlier
- Full support
- Upgrade recommended

---

## Contributing

### Reporting Bugs

1. Enable debug mode: `?DON`
2. Capture serial output
3. Note firmware version: Check boot message
4. Capture backup with `?backup`
5. Post on Astromech.net forums with:
   - Hardware version
   - Firmware version
   - Debug output
   - Steps to reproduce

### Feature Requests

Post on Astromech.net forums or Discord with:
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

**Navigation:** [← Technical Specs](Technical-Specifications) | [Home](Home) | [Ordering →](Ordering)