# Serial Communication

The WCB provides 5 independent serial ports for connecting microcontrollers, controllers, and devices. Each port supports configurable baud rates and broadcast settings for flexible system integration.

---

## Table of Contents
- [Overview](#overview)
- [Serial Port Configuration](#serial-port-configuration)
- [Command Syntax](#command-syntax)
- [Usage Examples](#usage-examples)
- [Port Assignments](#port-assignments)
- [Technical Details](#technical-details)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

### Serial Port Features

- ✅ **5 serial ports** - Serial1 through Serial5
- ✅ **Configurable baud rates** - 110 to 256000 baud
- ✅ **Broadcast control** - Enable/disable per port
- ✅ **Bidirectional** - Full-duplex communication
- ✅ **Persistent settings** - Baud rates saved to NVS
- ✅ **Mixed hardware/software** - Serial1-2 hardware, Serial3-5 software
- ✅ **Labels** - Allows easy to read names for debugging

### Port Priorities

When multiple features compete for ports, priority is:
1. **Kyber** (Serial1 & Serial2)
2. **PWM Input/Output**
3. **Normal Serial Communication**

### Broadcasting

Each serial port can be configured to receive broadcast commands. When a command is sent without a specific target prefix, it's automatically sent to all enabled serial ports and all WCBs in the network via ESP-NOW.

**For complete broadcast documentation, see [Broadcasts](Broadcasts)**

---

## Serial Port Configuration

### Baud Rate Commands

**Format:**
```
?SxBAUD
```

Where:
- `x` = Serial port number (1-5)
- `BAUD` = Baud rate

**Valid Baud Rates:**
- 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

**Examples:**
```
?S19600      // Set Serial1 to 9600 (default)
?S1115200    // Set Serial1 to 115200
?S257600     // Set Serial2 to 57600
?S39600      // Set Serial3 to 9600
```

---

### Broadcast Settings
There 2 types of broadcasts in the WCB.  An Output and Input.  An input broadcast is a command sent to the WCB that doesn't have the destination port identified.  The WCB listens to an incoming message and if it doesn't specify a local or remote serial port, it is considered a broadcast.  An outoing broadcast is a message that is received that is destined to be sent to all ports
**Enable broadcast:**
```
?Sx1
```

**Disable broadcast:**
```
?Sx0
```

Where `x` = Serial port number (1-5)

**Examples:**
```
?S11    // Enable Serial1 broadcast
?S30    // Disable Serial3 broadcast
?S51    // Enable Serial5 broadcast
```

**Default:** All ports have broadcast enabled

**Note:** See [Broadcasts](Broadcasts) for detailed information on broadcast behavior and management.

### Serial Labels

**Serial Label**
```
?SLx,label
```
- `x` = Serial port number (1-5)
- `label` = label to apply to serial port

Example: 
```
?SL1,Maestro    // Labels Serial 1 for Maestro
?SL2,Kyber      // Labels Serial 2 for Kyber
?SL3,HCR        // Labels Serial 3 for HCR
```

When configuring Kyber, either local or remote, label is applied automatically.  

Example Boot Message with Labels:

```
--------------- Serial Settings ----------------------
Serial Baud Rates and Broadcast Settings:
 Serial1 Baud Rate: 9600,  Broadcast: Enabled (Maestro)
 Serial2 Baud Rate: 9600,  Broadcast: Enabled (Kyber)
 Serial3 Baud Rate: 0,  Broadcast: Enabled (Rome a Dome)
 Serial4 Baud Rate: 9600,  Broadcast: Enabled (HCR)
 Serial5 Baud Rate: 9600,  Broadcast: Enabled (CBI Controller)
 ```

Example Debugging:
```
Debugging enabled
Processing input from Serial0 (USB): ;s3test_serial_3
Sent to Serial3 (Rome a Dome): test_serial_3
```
---

### Viewing Configuration

**Check all settings:**
```
?CONFIG
```

**Output shows:**
```
--------------- Serial Settings ----------------------
Serial1 Baud Rate: 115200,  Broadcast: Enabled
Serial2 Baud Rate: 9600,    Broadcast: Enabled
Serial3 Baud Rate: 9600,    Broadcast: Disabled
Serial4 Baud Rate: 19200,   Broadcast: Enabled
Serial5 Baud Rate: 9600,    Broadcast: Enabled
```

---

## Command Syntax

### Sending to Specific Port

**Format:**
```
;Sxmessage
```

Where:
- `x` = Serial port number (1-5)
- `message` = Data to send

**Examples:**
```
;S1:PP100        // Send ":PP100" to Serial1
;S2#SD0          // Send "#SD0" to Serial2
;S4Test          // Send "Test" to Serial4
;S5<SH1,M1>      // Send "<SH1,M1>" to Serial5
```

---

### Chaining Serial Commands

**Format:**
```
;Sxmsg1^;Symsg2^;Szmsg3
```

**Example:**
```
;S1:PS1^;S2:PS2^;S3:PS3
```

**Result:**
- Sends `:PS1` to Serial1
- Sends `:PS2` to Serial2
- Sends `:PS3` to Serial3

---

## Usage Examples

### Example 1: Basic Serial Communication

**Setup:**
- Device connected to Serial1
- Baud: 9600

**Configuration:**
```
?S19600
```

**Send command:**
```
;S1Hello
```

**Result:** Device receives "Hello\r"

---

### Example 2: Multiple Devices

**Setup:**
- Device A on Serial1 (9600 baud)
- Device B on Serial2 (115200 baud)
- Device C on Serial3 (19200 baud)

**Configuration:**
```
?S19600^?S2115200^?S319200^?REBOOT
```

**Send to Device A:**
```
;S1CommandA
```

**Send to Device B:**
```
;S2CommandB
```

**Send to Device C:**
```
;S3CommandC
```

---

### Example 3: Targeted vs Broadcast

**Send to specific port (Serial2 only):**
```
;S2HP0
```

**Result:** Sent ONLY to Serial2

**Broadcast to all enabled ports:**
```
HP0
```

**Result:** Sent to all enabled ports + ESP-NOW

**See [Broadcasts](Broadcasts) for more broadcast examples**

---

### Example 4: Different Baud Rates

**Setup:**
- Serial1: Maestro (115200)
- Serial2: Kyber (115200)
- Serial3: Stealth (9600)
- Serial4: HCR (9600)
- Serial5: Custom (57600)

**Configuration:**
```
?S1115200^?S2115200^?S39600^?S49600^?S557600^?REBOOT
```

---

### Example 5: Bidirectional Communication

**Device sends to WCB:**
```
(Device on Serial3 sends: "STATUS")
```

**WCB receives and processes:**
```
(WCB processes "STATUS" command)
```

**WCB responds back:**
```
;S3OK
```

**Result:** Device receives "OK\r"

---

### Example 6: Multi-Board Serial Routing

**Send from WCB1 Serial3 to WCB2 Serial4:**
```
;W2;S4Message
```

**Result:**
- WCB1 sends via ESP-NOW to WCB2
- WCB2 outputs "Message\r" on its Serial4

---

### Example 7: Chain Multiple Port Commands

**Send different commands to multiple ports:**
```
;S1:DP01^;S2#0P1500^;S3TestData^;S4Status
```

**Result:**
- Serial1 receives ":DP01\r"
- Serial2 receives "#0P1500\r"
- Serial3 receives "TestData\r"
- Serial4 receives "Status\r"

---

## Port Assignments

### By Hardware Version

**Version 1.0 (LilyGo T7 V1.5):**

| Port | TX Pin | RX Pin | Type |
|------|--------|--------|------|
| Serial1 | 5 | 32 | Hardware |
| Serial2 | 26 | 18 | Hardware |
| Serial3 | 27 | 25 | Software |
| Serial4 | 4 | 21 | Software |
| Serial5 | 22 | 23 | Software |

**Version 2.1:**

| Port | TX Pin | RX Pin | Type |
|------|--------|--------|------|
| Serial1 | 8 | 5 | Hardware |
| Serial2 | 20 | 7 | Hardware |
| Serial3 | 15 | 4 | Software |
| Serial4 | 14 | 27 | Software |
| Serial5 | 13 | 12 | Software |

**Version 2.3/2.4:**

| Port | TX Pin | RX Pin | Type |
|------|--------|--------|------|
| Serial1 | 8 | 21 | Hardware |
| Serial2 | 20 | 7 | Hardware |
| Serial3 | 25 | 4 | Software |
| Serial4 | 14 | 27 | Software |
| Serial5 | 13 | 26 | Software |

**Version 3.1:**

| Port | TX Pin | RX Pin | Type |
|------|--------|--------|------|
| Serial1 | 4 | 5 | Hardware |
| Serial2 | 6 | 7 | Hardware |
| Serial3 | 15 | 16 | Software |
| Serial4 | 17 | 18 | Software |
| Serial5 | 9 | 10 | Software |

---

### Hardware vs Software Serial

**Hardware Serial (Serial1 & Serial2):**
- ✅ Faster and more reliable
- ✅ Higher baud rates supported
- ✅ Better for Kyber/Maestro communication
- ✅ Less CPU overhead

**Software Serial (Serial3, Serial4, Serial5):**
- ⚠️ More CPU intensive
- ⚠️ Recommended max: 57600 baud
- ✅ Flexible pin assignment
- ✅ Good for standard devices (9600-19200)

---

## Technical Details

### Serial Configuration

**All ports configured as:**
- **Data bits:** 8
- **Parity:** None
- **Stop bits:** 1
- **Flow control:** None
- **Format:** 8N1

### Command Termination

All serial commands are automatically terminated with carriage return (`\r`):

```cpp
writeSerialString(Serial1, "Test");
// Actually sends: "Test\r"
```

### Buffer Management

**Receive buffers:**
- Separate buffer per serial port
- Commands accumulated until `\r` or `\n`
- Trimmed of whitespace before processing
- Maximum command length: 200 characters

**Transmit:**
- Immediate transmission
- Flushed after send for reliability
- No buffering delay

### Baud Rate Persistence

**Storage:**
- Saved to NVS namespace: `serial_baud`
- Keys: `Serial1`, `Serial2`, `Serial3`, `Serial4`, `Serial5`
- Loaded automatically on boot
- Survives firmware uploads (if not erasing flash)

**Broadcast settings:**
- Saved to NVS namespace: `broadcast_settings`
- Keys: `BroadcastSerial1`, `BroadcastSerial2`, etc.
- Loaded automatically on boot

---

## Best Practices

### Baud Rate Selection

**For standard devices (Arduino, controllers):**
```
?S19600
?S29600
```

**For high-speed devices (Maestro, Kyber):**
```
?S1115200
?S2115200
```

**For custom applications:**
- Match device's baud rate exactly
- Higher is not always better
- Consider wire length and noise

### Broadcast Management

**Enable for general communication:**
```
?S11    // Devices that need broadcast
```

**Disable for specific/dedicated devices:**
```
?S50    // Device that doesn't need broadcasts
```

**Reasons to disable broadcast:**
- Device doesn't understand broadcast commands
- Prevent command spam to dedicated devices
- Reserve port for specific function
- Reduce serial traffic

**See [Broadcasts](Broadcasts) for complete broadcast management guide**

### Wire Management

**Keep wires short:**
- <1m for 115200 baud
- <3m for 57600 baud
- <10m for 9600 baud

**Use proper cables:**
- Twisted pair for long runs
- Shielded if near motors
- Solid connections (avoid breadboards for permanent)

**Common ground:**
- All devices must share ground
- Ground loops can cause issues
- Star grounding for complex systems

### Testing Procedure

**1. Test each port individually:**
```
;S1Test
;S2Test
;S3Test
;S4Test
;S5Test
```

**2. Verify baud rates:**
```
?CONFIG
```

**3. Test bidirectional:**
- Send from device to WCB
- Verify WCB receives
- Send from WCB to device
- Verify device receives

---

## Troubleshooting

### No Response from Device

**Symptom:** Send command but device doesn't respond

**Solutions:**
- ✅ Verify baud rate matches device: `?CONFIG`
- ✅ Check TX/RX connections (TX → RX, RX → TX)
- ✅ Verify device is powered
- ✅ Test with serial monitor directly to device
- ✅ Enable debug: `?DON`
- ✅ Try different serial port
- ✅ Verify command syntax for target device

### Garbled Data

**Symptom:** Device receives corrupted data

**Solutions:**
- ✅ Verify baud rates match exactly
- ✅ Check for loose connections
- ✅ Reduce baud rate (try 9600)
- ✅ Shorten wire length
- ✅ Check ground connection
- ✅ Move wires away from motors/power
- ✅ Try different cable
- ✅ Use hardware serial (Serial1-2) if possible

### Command Not Received

**Symptom:** WCB shows command sent but device doesn't act

**Solutions:**
- ✅ Verify device is listening on correct port
- ✅ Check device's command syntax requirements
- ✅ Test with device's serial monitor
- ✅ Verify command format (may need specific prefix)
- ✅ Check for command length limits on device
- ✅ Enable debug to see actual sent data: `?DON`
- ✅ Confirm carriage return (`\r`) is expected by device

### Software Serial Issues

**Symptom:** Serial3-5 unreliable at high baud

**Solutions:**
- ✅ Reduce baud rate to 9600 or 19200
- ✅ Hardware serial (Serial1-2) more reliable for critical devices
- ✅ Minimize other system load
- ✅ Check CPU usage isn't maxed
- ✅ Consider using hardware serial if critical
- ✅ Verify software serial buffer size

### Port Conflicts

**Symptom:** Port doesn't work after enabling feature

**Solutions:**
- ✅ Check if Kyber enabled (blocks Serial1 & Serial2)
- ✅ Check if PWM configured on port
- ✅ View boot message for port assignments
- ✅ Clear conflicts: `?KYBER_CLEAR` or clear PWM config
- ✅ Reboot after clearing: `?REBOOT`
- ✅ Check priority: Kyber > PWM > Serial

### Broadcast Issues

**Symptom:** Port not receiving broadcasts or receiving unwanted broadcasts

**Solutions:**
- ✅ See [Broadcasts](Broadcasts) troubleshooting section
- ✅ Check broadcast enabled: `?CONFIG`
- ✅ Enable if needed: `?Sx1`
- ✅ Disable if unwanted: `?Sx0`

---

## Related Topics

- **[Broadcasts](Broadcasts)** - Complete broadcast documentation
- **[Command Reference](Command-Reference)** - All serial commands
- **[Command Syntax](Command-Syntax)** - Understanding command format
- **[Kyber Support](Kyber-Support)** - Serial port reservation
- **[PWM Passthrough](PWM-Passthrough)** - PWM vs serial conflicts
- **[Pin Maps](Pin-Maps)** - Physical pin assignments
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Wireless serial routing

---

**Navigation:** [← Timer Commands](Timer-Commands) | [Home](Home) | [ESP-NOW Communication →](ESP-NOW-Communication)