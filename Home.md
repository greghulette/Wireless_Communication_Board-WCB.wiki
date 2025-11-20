# Wireless Communication Board (WCB) Wiki

<img src="./Images/r2logo.png" width="100">


![Version](https://img.shields.io/github/v/release/greghulette/Wireless_Communication_Board-WCB?label=Latest%20Version&style=for-the-badge)


Welcome to the Wireless Communication Board documentation! The WCB is an ESP32-based system that enables seamless wireless and wired communication between multiple microcontrollers in your droid or robotics project.

---

## 🚀 Quick Start

New to WCB? Start here:
1. **[Overview of the WCB's](Overview)** - Theory and concepts behind the WCBs.
2. **[Hardware Versions](Hardware-Versions)** - Hardware Versions
3. **[Getting Started](Getting-Started)** - Hardware setup and first configuration
4. **[Configuration Guide](Configuration-Guide.md)** - Setting up your WCB system
5. **[Command Reference](Command-Reference.md)** - Complete command list


---

## 📋 Core Features

### Communication Systems
- **[Serial Communication](Serial-Communication.md)** - Unicast and broadcast messaging across 5 serial ports
- **[ESP-NOW Communication](ESP-NOW-Communication.md)** - Wireless mesh networking between WCB boards
- **[Stored Commands](Stored-Commands.md.md)** - Save and recall command sequences

### Advanced Features
- **[Timer Commands](Timer-Commands.md)** - Schedule commands with millisecond precision
- **[PWM Passthrough](PWM-Passthrough.md)** - Distribute RC PWM signals across multiple boards
- **[Kyber Support](Kyber-Support.md)** - Integration with Kyber controller
- **[Maestro Control](Maestro-Control.md)** - Control Pololu Maestro servo controllers

---

## 🔧 Hardware & Setup

- **[Hardware Versions](Hardware-Versions.md)** - Version 1.0, 2.x, and 3.1 specifications
- **[Pin Maps](Pin-Maps.md)** - Complete pin assignments for each version
- **[Power Requirements](Power-Requirements.md)** - How to properly power your WCB
- **[Firmware Installation](Firmware-Installation.md)** - Loading software onto your board

---

## 🎯 Integration Guides

- **[Stealth Controller](Stealth-Integration.md)** - Configure WCB with Stealth controller
- **[Multi-Board Setup](Multi-Board-Setup.md)** - Networking multiple WCBs
- **[Network Design](Network-Design.md)** - Planning your WCB system architecture

---

## 🛠️ Troubleshooting & Support

- **[Troubleshooting Guide](Troubleshooting.md)** - Common issues and solutions
- **[Debug Mode](Debug-Mode.md)** - Using debug features
- **[FAQ](FAQ.md)** - Frequently asked questions
- **[Factory Reset](Factory-Reset.md)** - Resetting WCB to defaults

---

## 📚 Reference

- **[Command Syntax](Command-Syntax.md)** - Detailed syntax rules
- **[Technical Specifications](Technical-Specifications.md)** - Complete technical details
- **[Code Examples](Code-Examples.md)** - Ready-to-use examples
- **[Changelog](Changelog.md)** - Version history and updates

---

## 🌐 Community & Support

- **[Astromech.net Forum](https://astromech.net/forums/showthread.php?44271.md)** - Order boards and get support
- **[GitHub Repository](https://github.com/greghulette/Wireless_Communication_Board-WCB)** - Source code and issues
- **[Discord](https://discord.gg/nF2vXW5G9C)** - Discord for support

- **[Ordering Information](Ordering.md)** - How to purchase WCB boards

---

## 🎯 Popular Topics

**Getting Started:**
- [First Time Setup](Getting-Started#first-time-setup)
- [Basic Commands](Command-Reference#basic-commands)
- [Testing Communication](Getting-Started#testing-communication)

**Common Tasks:**
- [Chaining Commands](Command-Syntax#chaining-commands)
- [Creating Stored Commands](Stored-Commands#creating-commands)
- [Changing Baud Rates](Serial-Communication#baud-rates)

**Advanced:**
- [PWM Signal Distribution](PWM-Passthrough#multiple-outputs)
- [Timer-Based Sequences](Timer-Commands#complex-sequences)
- [Multi-Board Choreography](Multi-Board-Setup#synchronized-actions)

---

**Created by:** Greg Hulette  
**License:** Open Source  
**Version:** 5.3_122034RNOV2025