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
4. **[Setup Wizard](Setup-Wizard)** - Browser-based guided setup: flash firmware + configure in one session
5. **[Config Tool](Config-Tool)** - Browser-based tool for targeted changes, imports, and managing a running system
6. **[Configuration Guide](Configuration-Guide)** - Setting up your WCB system
7. **[Command Reference](Command-Reference)** - Complete command list


---

## 📋 Core Features

### Communication Systems
- **[Serial Communication](Serial-Communication)** - Unicast and broadcast messaging across 5 serial ports
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Wireless mesh networking between WCB boards
- **[Ensured Transmission Mode (ETM)](ETM)** - Guaranteed delivery with ACK, retry, and heartbeat monitoring
- **[WDP — Wireless Discovery](WDP-Discovery)** - Boards find each other and configure themselves automatically
- **[Channel Sync](Channel-Sync)** - The whole mesh on one radio channel, and stray boards brought home
- **[Stored Commands](Stored-Commands)** - Save and recall command sequences
- **[Sequence Builder](Sequence-Builder)** - Lay a stored sequence out on a timeline in the Config Tool, from a library of droid devices

### Advanced Features
- **[Timer Commands](Timer-Commands)** - Schedule commands with millisecond precision
- **[PWM Passthrough](PWM-Passthrough)** - Distribute RC PWM signals across multiple boards
- **[Kyber Support](Kyber-Support)** - Integration with Kyber controller
- **[Maestro Control](Maestro-Control)** - Control Pololu Maestro servo controllers
- **[MP3 Trigger](MP3-Trigger)** - Native SparkFun MP3 Trigger audio control
- **[DFPlayer Mini](DFPlayer-Mini)** - DFPlayer Mini audio control (the alternate sound board)
- **[HCR Vocalizer](HCR-Vocalizer)** - Native Human-Cyborg Relations Vocalizer control
- **[WLED Control](WLED-Control)** - Drive a stock WLED node over serial (presets, color, effects)
- **[Checksum](Checksum)** - Data/command integrity check
- **[Serial & PWM Mapping](Serial-Communication#serial-port-mapping)** - Route serial data and PWM signals between ports and boards

---

## 🔧 Hardware & Setup

- **[Hardware Versions](Hardware-Versions)** - Version 1.0, 2.x, 3.1, and 3.2 specifications
- **[Pin Maps](Pin-Maps)** - Complete pin assignments for each version
- **[Power Requirements](Power-Requirements)** - How to properly power your WCB
- **[Getting Started](Getting-Started)** - Firmware installation and first configuration

---

## 🛰️ Remote Management

- **[OTA Firmware Updates](OTA-Updates)** - Update a board's firmware without touching it — over USB or wirelessly
- **[Management Relay](Management-Relay)** - One USB cable to configure, monitor, and update the whole droid
- **[WiFi](WiFi)** - Host or join a WiFi network and reach a board's console without a cable (7.0+)

---

## 🎯 Integration Guides

- **[Stealth Controller](Stealth-Integration)** - Configure WCB with Stealth controller
- **[Network Design](Network-Design)** - Planning and networking multiple WCBs
- **[Third-Party Integration](Third-Party-Integration)** - Connect custom ESP32 devices natively to the WCB ESP-NOW network

---

## 🛠️ Troubleshooting & Support

- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[Debug Mode](Debug-Mode)** - Using debug features
- **[FAQ](FAQ)** - Frequently asked questions
- **[Factory Reset](Factory-Reset)** - Resetting WCB to defaults

---

## 📚 Reference

- **[Command Reference](Command-Reference)** - Complete command list with syntax rules
- **[Technical Specifications](Technical-Specifications)** - Complete technical details
- **[Changelog](Changelog)** - Version history and updates

---

## 🌐 Community & Support

- **[Astromech.net Forum](https://astromech.net/forums/showthread.php?44271)** - Order boards and get support
- **[GitHub Repository](https://github.com/greghulette/Wireless_Communication_Board-WCB)** - Source code and issues
- **[Discord](https://discord.gg/nF2vXW5G9C)** - Discord for support

- **[Ordering Information](Ordering)** - How to purchase WCB boards

---

## 🎯 Popular Topics

**Getting Started:**
- [First Time Setup](Getting-Started)
- [Basic Commands](Command-Reference)
- [Testing Communication](Getting-Started)

**Common Tasks:**
- [Chaining Commands](Command-Reference#chaining-commands)
- [Creating Stored Commands](Stored-Commands#creating-commands)
- [Changing Baud Rates](Serial-Communication#baud-rates)

**Advanced:**
- [PWM Signal Distribution](PWM-Passthrough#multiple-outputs)
- [Timer-Based Sequences](Timer-Commands#complex-sequences)
- [Multi-Board Choreography](Network-Design)
- [MP3 Audio Playback](MP3-Trigger)
- [DFPlayer Audio Playback](DFPlayer-Mini)

---

**Created by:** Greg Hulette  
**License:** Open Source  
