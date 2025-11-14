# Kyber Support

The WCB provides comprehensive support for Kyber integration, enabling both MarcDuino-style serial commands and direct Maestro communication through low-latency serial forwarding.

---

## Table of Contents
- [Overview](#overview)
- [Kyber Modes](#kyber-modes)
- [Hardware Setup](#hardware-setup)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [Usage Examples](#usage-examples)
- [Technical Details](#technical-details)
- [Troubleshooting](#troubleshooting)

---

## Overview

### What is Kyber?

The Kyber Control System is an RC control expansion board designed specifically for droid builders. It adds multiple programmable buttons to any sBus-capable RC receiver (like FrSky transmitters), allowing builders to trigger sounds, animations, and servo sequences directly from their RC controller.

**Key capabilities:**
- Expands standard RC receivers with additional button inputs
- Integrates with Pololu Maestro servo controllers
- Works with MarcDuino animatronic controllers
- Provides serial communication interfaces for droid hardware

### WCB Kyber Support Features

The WCB acts as a communication hub for Kyber-based systems:

- ✅ **MarcDuino serial commands** - Routes commands from Kyber's MarcDuino port
- ✅ **Maestro communication forwarding** - Bridges Kyber's Maestro port to physical Maestro controller
- ✅ **Low-latency serial forwarding** - Dedicated FreeRTOS task for minimal delay
- ✅ **Two modes** - Local (Kyber + Maestro on same WCB) or Remote (Maestro on different WCB)
- ✅ **Automatic port reservation** - Serial1 and Serial2 protected from conflicts
- ✅ **Transparent bridging** - Raw data forwarding maintains protocol integrity
- ✅ **Wireless Maestro control** - ESP-NOW enables remote Maestro operation

### Important Notes

> **⚠️ ESP-NOW Required:** Kyber support requires ESP-NOW to be enabled. It does not work in serial-only mode.

> **📝 Port Reservation:** When Kyber Local is enabled, Serial1 and Serial2 are reserved and cannot be used for PWM or normal serial communication.  When Kyber Remote is enabled, Serial1 is reserved and cannot be used for PWM or normal serial communication.

---

## Kyber Modes
The WCB can handle the Kyber Serial strings by default and no further configuration is necessary.  If you want to utilize the Maestro capability of the Kyber through the WCB, please proceed.

### Kyber Local Mode

**Use when:** Kyber Control System and Maestro are both connected to the same WCB

**How it works:**
- Kyber Control System reads RC receiver via sBus
- Kyber processes button presses and generates commands
- Kyber outputs MarcDuino commands via its MarcDuino serial port 
- Kyber outputs Maestro commands via its Maestro serial port
- WCB forwards data between Kyber's Maestro port (WCB's Serial2) and physical Maestro (WCB's Serial1)
- WCB also handles MarcDuino commands from Kyber on Serial3-5 (Handled by default WCB setup)

**Configuration:**
```
?KYBER_LOCAL
```

**Connections:**
- **Kyber Maestro port** → WCB Serial2
- **Physical Maestro controller** → WCB Serial1  
- **Kyber MarcDuino port** → WCB Serial3-5 (your choice)
- **RC Receiver sBus** → Kyber sBus input

**Data flow:**
- RC Buttons → Kyber → Serial2 → WCB → Serial1 → Maestro (servo control)
- Maestro responses → Serial1 → WCB → Serial2 → Kyber
- RC Buttons → Kyber MarcDuino port → WCB Serial3-5 → Other devices

**Boot message:**
```
Kyber is Local
Kyber_Local Task Created
```

---

### Kyber Remote Mode

**Use when:** Kyber Control System on one WCB, Maestro on a different WCB (e.g., Kyber in body, Maestro in dome)

**How it works:**
- Kyber Control System reads RC receiver via sBus
- Kyber processes button presses and generates commands
- WCB with Kyber forwards Maestro commands via ESP-NOW to remote WCB
- Remote WCB outputs commands to physical Maestro
- Enables wireless servo control without physical connection between sections

**Configuration:**
```
?KYBER_REMOTE
```

**Connections:**

**Remote WCB with Maestro:**
- Physical Maestro → WCB Serial1

**Data flow:**
```
RC Buttons → Kyber → WCB Serial2 → ESP-NOW → Remote WCB Serial1 → Maestro
```

**Boot message (on Remote WCB):**
```
Kyber is Remote
Kyber_Remote Task Created
```

---

### Clearing Kyber Configuration

**Remove Kyber settings:**
```
?KYBER_CLEAR
```

**Result:**
- Removes Kyber mode settings from NVS
- Serial1 and Serial2 return to normal operation
- Requires reboot to take effect

---

## Hardware Setup

### Kyber Local Setup

**Complete System Architecture:**

```
┌─────────────────────────────────────┐
│      RC Transmitter (in hand)       │
│          FrSky/sBus capable         │
└──────────────┬──────────────────────┘
               │ sBus signal
               ↓
┌─────────────────────────────────────┐
│     Kyber Control System Board      │
│   (RC Expansion - Button Mapper)    │
│                                      │
│  Maestro Port → WCB Serial2          │
│  MarcDuino Port → WCB Serial3-5      │
└─────────────────────────────────────┘
               ↓
┌─────────────────────────────────────┐
│           WCB Board                  │
│    (Communication Hub)               │
│                                      │
│  Serial1 ↔ Maestro Controller       │
│  Serial2 ↔ Kyber Maestro Port       │
│  Serial3-5 ↔ Kyber MarcDuino/Other  │
└─────────────────────────────────────┘
               ↓
┌─────────────────────────────────────┐
│     Pololu Maestro Controller       │
│       (Servo Controller)             │
│                                      │
│  Controls servos for panels, etc.   │
└─────────────────────────────────────┘
```

**Physical connections:**

| From | To | Notes |
|------|-----|-------|
| RC Receiver sBus | Kyber sBus input | FrSky or compatible |
| Kyber Maestro TX | WCB Serial2 RX | Baud: 115200 or 57600 |
| Kyber Maestro RX | WCB Serial2 TX | Baud: 115200 or 57600 |
| WCB Serial1 TX | Maestro RX | Baud: 115200 or 57600 |
| WCB Serial1 RX | Maestro TX | For future bidirectional |
| Kyber MarcDuino | WCB Serial3-5 | Baud: 9600 typical |

> **⚠️ TX → RX, RX → TX:** Remember TX from one device connects to RX of the other!

---

### Kyber Remote Setup

**System diagram:**

```
┌──────────────────┐         ┌──────────────────┐
│  WCB #1 (Kyber)  │ ESP-NOW │  WCB #2 (Maestro)│
│                  │◄───────►│                  │
│  Serial2 ←→ Kyber│         │ Serial1 ←→Maestro│
│  Serial3-5 ←→ MD │         │                  │
└──────────────────┘         └──────────────────┘
```

**WCB #1 (with Kyber):**
- Serial2: Connected to Kyber Maestro port
- Serial3-5: Connected to Kyber MarcDuino port
- Configuration: `?KYBER_REMOTE`

**WCB #2 (with Maestro):**
- Serial1: Connected to Maestro
- Configuration: `?KYBER_REMOTE` (same on both!)

---

## Configuration

### Step-by-Step Setup

**Step 1: Configure Serial Baud Rates**

For Serial1 (Maestro):
```
?S1115200
```

For Serial2 (Kyber Maestro port):
```
?S2115200
```

> **📝 Note:** Maestro can use 57600 or 115200. Check your Maestro configuration.  Traditionally, it has used 57600, but newwer versions coming out in the future will use 115200, so please ensure you are setting the correct value.

**Step 2: Enable Kyber Mode**

For local setup:
```
?KYBER_LOCAL
```

For remote setup (on BOTH boards):
```
?KYBER_REMOTE
```

**Step 3: Reboot**
```
?REBOOT
```

Or press physical reset button.

**Step 4: Verify**
```
?CONFIG
```

Look for:
```
Kyber is Local
```
or
```
Kyber is Remote
```

Also check serial port configuration:
```
Serial1: Used by Kyber (Local)
Serial2: Used by Kyber (Local)
```

---

### Complete Configuration Example

**Local Kyber (single board):**
```
?HW24^?WCB1^?WCBQ1^?S1115200^?S2115200^?KYBER_LOCAL^?REBOOT
```

**Remote Kyber (two boards):**

On Kyber board:
```
?HW24^?WCB1^?WCBQ2^?S2115200^?KYBER_REMOTE^?REBOOT
```

On Maestro board:
```
?HW24^?WCB2^?WCBQ2^?S1115200^?KYBER_REMOTE^?REBOOT
```

---

## How It Works

### FreeRTOS Task Architecture

When Kyber mode is enabled, WCB creates dedicated FreeRTOS tasks for low-latency data forwarding.

**Kyber Local Task:**
```cpp
void KyberLocalTask(void *pvParameters) {
    while (true) {
        forwardMaestroDataToLocalKyber();  // Serial1 → Serial2
        forwardDataFromKyber();             // Serial2 → Serial1
        vTaskDelay(pdMS_TO_TICKS(5));       // 5ms delay
    }
}
```

**Kyber Remote Task:**
```cpp
void KyberRemoteTask(void *pvParameters) {
    while (true) {
        forwardMaestroDataToRemoteKyber();  // Serial1 → ESP-NOW
        vTaskDelay(pdMS_TO_TICKS(5));
    }
}
```

### Data Flow

**Local Mode:**
```
Kyber → Serial2 → Serial1 → Maestro
Maestro → Serial1 → Serial2 → Kyber
```

**Remote Mode:**
```
Kyber → Serial2 → ESP-NOW → Remote Serial1 → Maestro
Maestro → Serial1 → ESP-NOW → Kyber Serial2
```

### Buffer Management

- **Buffer size:** 64 bytes per transfer
- **Update rate:** Every 5ms (200Hz)
- **Protocol:** Raw byte forwarding (no parsing)
- **Latency:** <1ms local, ~5-10ms remote

### Why Dedicated Tasks?

- **Priority handling:** Kyber/Maestro communication takes priority
- **Non-blocking:** Doesn't interfere with command processing
- **Low latency:** Immediate forwarding without queue delays
- **Reliability:** Dedicated resources prevent data loss

---

## Usage Examples

### Example 1: Local Kyber with MarcDuino Commands

**Setup:**
- Kyber connected to WCB Serial2 (Maestro port)
- Maestro connected to WCB Serial1
- Controller connected to WCB Serial3

**Configuration:**
```
?S1115200
?S2115200
?S3115200
?KYBER_LOCAL
?REBOOT
```

**Send MarcDuino command from controller:**
```
:SE00
```

**Result:**
- Command received on Serial3
- Forwarded to Kyber MarcDuino port
- Kyber processes and sends to Maestro
- Maestro executes servo sequence

---

### Example 2: Remote Kyber for Dome Control

**Setup:**
- WCB1 in body with Kyber
- WCB2 in dome with Maestro
- Controller in body connected to WCB1

**WCB1 Configuration:**
```
?WCB1^?WCBQ2^?S2115200^?KYBER_REMOTE^?REBOOT
```

**WCB2 Configuration:**
```
?WCB2^?WCBQ2^?S1115200^?KYBER_REMOTE^?REBOOT
```

**Usage:**
- Send commands to WCB1
- Kyber processes commands
- Maestro control data sent via ESP-NOW to WCB2
- Dome Maestro executes sequences
- No physical connection between body and dome needed!

---

### Example 3: Multiple Kyber Commands

**Chain MarcDuino commands:**
```
:SE01^:PH^:PS1
```

**Result:**
- Sound effect 1
- Open panel
- Panel sequence 1
- All executed in sequence

---

### Example 4: Stored Kyber Commands

**Store complex sequence:**
```
?CSdome_wave,:SE05^:PH^;T1000^:PS3^;T2000^:PS0
```

**Recall:**
```
;Cdome_wave
```

**Result:**
- Play sound effect 5
- Open panel
- Wait 1 second
- Panel sequence 3
- Wait 2 seconds
- Return panel to neutral

---

## Technical Details

### Serial Port Baud Rates

**Recommended settings:**

| Port | Device | Baud Rate |
|------|--------|-----------|
| Serial1 | Maestro | 57600 or 115200 |
| Serial2 | Kyber Maestro | 115200 |
| Serial3-5 | Kyber MarcDuino | 9600 |

> **📝 Note:** Check your Maestro configuration. Some use 57600, others use 115200.

### Task Priority

Kyber tasks run at priority 1:
```cpp
xTaskCreatePinnedToCore(KyberLocalTask, "Kyber Local Task", 4096, NULL, 1, NULL, 1);
```

This ensures consistent performance without blocking other operations.

### Memory Usage

- **Stack size:** 4096 bytes per task
- **Buffer overhead:** Minimal (64-byte buffers)
- **NVS storage:** 1 key ("K_Location")

### Performance Characteristics

**Local mode:**
- Latency: <1ms typical
- Throughput: Limited only by serial baud rate
- Reliability: Direct hardware connection

**Remote mode:**
- Latency: 5-15ms typical
- Additional overhead: ESP-NOW transmission time
- Range: ~100m line of sight
- Reliability: 99%+ with good signal

### Port Priority System

When Kyber is enabled, boot messages show:

```
Serial1: Used by Kyber (Local)
Serial2: Used by Kyber (Local)
Serial3 Baud Rate: 9600, Broadcast: Enabled
```

**Priority order:**
1. Kyber (Serial1 & Serial2)
2. PWM passthrough
3. Normal serial communication

This prevents conflicts and ensures Kyber always has access to its required ports.

---

## Best Practices

### Configuration

**1. Set baud rates first:**
```
?S1115200^?S2115200^?KYBER_LOCAL^?REBOOT
```

**2. Verify after reboot:**
```
?CONFIG
```

**3. Test MarcDuino commands:**
```
:SE00  // Test sound
:PH    // Test panel
```

**4. Test Maestro forwarding:**
- Verify servo responses
- Check timing
- Confirm bidirectional communication

### Physical Setup

**1. Use quality connections:**
- Solid wire or proper connectors
- Avoid loose breadboard connections
- Keep wires short where possible

**2. Common ground:**
- Ensure all devices share common ground
- Ground loops can cause communication issues
- Use star grounding if possible

**3. Power supply:**
- Stable 5V for all devices
- Separate power for servos if high current
- Capacitors near devices for noise reduction

### Troubleshooting Workflow

**If Kyber not working:**

1. **Check configuration:**
   ```
   ?CONFIG
   ```
   Verify Kyber mode is set

2. **Check serial settings:**
   - Baud rates match devices
   - TX/RX not swapped
   - Physical connections secure

3. **Test each connection:**
   - Kyber → WCB Serial2
   - WCB Serial1 → Maestro
   - Controller → WCB Serial3-5

4. **Enable debug:**
   ```
   ?DON
   ```
   Watch for data flow messages

5. **Verify ESP-NOW (remote mode):**
   ```
   ;W2Test  // Test WCB communication
   ```

---

## Troubleshooting

### No Maestro Response

**Symptom:** Kyber commands sent but Maestro doesn't respond

**Solutions:**
- ✅ Verify Kyber mode enabled: `?CONFIG`
- ✅ Check Serial1 baud matches Maestro (57600 or 115200)
- ✅ Verify Serial2 baud is 115200
- ✅ Check physical TX/RX connections (TX → RX)
- ✅ Test Maestro directly (bypass WCB)
- ✅ Verify Maestro is powered and functional
- ✅ Check for Maestro configuration issues

### MarcDuino Commands Not Working

**Symptom:** Commands sent but no response from Kyber

**Solutions:**
- ✅ Verify MarcDuino port baud rate (typically 9600)
- ✅ Check which serial port Kyber MarcDuino is connected to
- ✅ Test with direct serial monitor to Kyber
- ✅ Verify Kyber is powered and functional
- ✅ Check command syntax (should start with `:`)
- ✅ Enable debug to see if WCB receives commands

### Remote Mode Not Forwarding

**Symptom:** Local Kyber works but remote Maestro doesn't respond

**Solutions:**
- ✅ Verify both boards have `?KYBER_REMOTE` set
- ✅ Check ESP-NOW configuration (password, MAC octets)
- ✅ Test basic ESP-NOW: `;W2Test`
- ✅ Verify boards are in range (~100m)
- ✅ Check remote board shows "Kyber_Remote Task Created"
- ✅ Verify Serial1 on remote board is 115200
- ✅ Test with known-good ESP-NOW command first

### Port Conflicts

**Symptom:** PWM or other features interfere with Kyber

**Solutions:**
- ✅ Kyber always takes priority over Serial1/2
- ✅ Don't configure PWM on Serial1 or Serial2
- ✅ Clear PWM mappings if conflict: `?PCLEAR`
- ✅ Check boot message shows ports reserved for Kyber
- ✅ Use Serial3-5 for PWM or other features

### Intermittent Operation

**Symptom:** Sometimes works, sometimes doesn't

**Solutions:**
- ✅ Check power supply stability
- ✅ Verify all ground connections
- ✅ Look for loose wires or connectors
- ✅ Check for electrical noise/interference
- ✅ Test with shorter wire runs
- ✅ Add decoupling capacitors if needed
- ✅ Verify ESP-NOW signal strength (remote mode)

### Data Corruption

**Symptom:** Garbled commands or random servo movements

**Solutions:**
- ✅ Verify baud rates match exactly
- ✅ Check for ground loops
- ✅ Ensure cables are not running near motors/power
- ✅ Test with different USB cable
- ✅ Check for poor connections
- ✅ Verify power supply noise is low
- ✅ Try different serial port on WCB

---

## Related Topics

- **[Maestro Control](Maestro-Control)** - Maestro without Kyber
- **[Serial Communication](Serial-Communication)** - Serial port configuration
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Wireless messaging
- **[Command Reference](Command-Reference)** - MarcDuino command syntax
- **[Getting Started](Getting-Started)** - Initial setup

---

**Navigation:** [← PWM Passthrough](PWM-Passthrough) | [Home](Home) | [Maestro Control →](Maestro-Control)