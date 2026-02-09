# Serial Communication

The WCB provides 5 independent serial ports for connecting microcontrollers, controllers, and devices. Each port supports configurable baud rates, broadcast settings, port mapping, and raw binary mode for flexible system integration.

---

## Table of Contents
- [Overview](#overview)
- [Serial Port Configuration](#serial-port-configuration)
- [Broadcast Control](#broadcast-control)
- [Serial Port Mapping](#serial-port-mapping)
- [Raw Serial Mapping](#raw-serial-mapping)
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
- ✅ **Broadcast control** - Separate input/output control per port
- ✅ **Port mapping** - Route specific ports to specific destinations
- ✅ **Raw binary mode** - Support for binary protocol devices
- ✅ **Bidirectional** - Full-duplex communication
- ✅ **Persistent settings** - All settings saved to NVS
- ✅ **Mixed hardware/software** - Serial1-2 hardware, Serial3-5 software
- ✅ **Labels** - Easy-to-read names for debugging

### Port Priorities

When multiple features compete for ports, priority is:
1. **Kyber** (Serial1 & Serial2)
2. **PWM Input/Output**
3. **Serial Mapping** (replaces broadcast)
4. **Normal Serial Communication**

### Communication Modes

The WCB supports three serial communication modes:

1. **Broadcast Mode (Default)** - Commands sent to all enabled ports
2. **Mapped Mode** - Commands routed to specific destinations only
3. **Raw Mode** - Binary data forwarded byte-by-byte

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

**Notes:**
- Baud rates persist across reboots (stored in NVS)
- Must match connected device's baud rate exactly
- Higher baud rates require hardware serial (Serial1-2) for reliability

---

### Serial Labels

Serial labels provide human-readable port names for debugging and documentation.

**Set label:**
```
?SLSx,label
```

**Clear label:**
```
?SLSCx
```

Where:
- `x` = Serial port number (1-5)
- `label` = Descriptive name (max 30 characters)

**Examples:**
```
?SLS1,Maestro         // Label Serial1 for Maestro servo controller
?SLS2,Kyber           // Label Serial2 for Kyber RC system
?SLS3,MP3             // Label Serial3 for MP3 Trigger
?SLS4,Debug           // Label Serial4 for debug output
?SLSC3                // Clear Serial3 label
```

**Benefits:**
- Clearer debug messages showing port names instead of numbers
- Better documentation in configuration output
- Automatically applied when configuring Kyber modes

**Example Boot Message with Labels:**
```
--------------- Serial Settings ----------------------
Serial1 Baud Rate: 115200, Broadcast Input: Enabled, Broadcast Output: Enabled (Maestro)
Serial2 Baud Rate: 115200, Broadcast Input: Enabled, Broadcast Output: Enabled (Kyber)
Serial3 Baud Rate: 9600,   Broadcast Input: Enabled, Broadcast Output: Enabled (MP3)
Serial4 Baud Rate: 9600,   Broadcast Input: Enabled, Broadcast Output: Enabled (Debug)
Serial5 Baud Rate: 9600,   Broadcast Input: Enabled, Broadcast Output: Enabled
```

**Example Debug Output:**
```
Processing input from Serial3 (MP3): t^E
Sent to Serial5: t^E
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
Serial Baud Rates and Broadcast Settings:
 Serial1 Baud Rate: 115200, Broadcast Input: Enabled, Broadcast Output: Enabled (Maestro)
 Serial2 Baud Rate: 9600,   Broadcast Input: Enabled, Broadcast Output: Enabled
 Serial3 Baud Rate: 9600,   Broadcast Input: Disabled, Broadcast Output: Disabled (Debug)
 Serial4 Baud Rate: 19200,  Broadcast Input: Enabled, Broadcast Output: Enabled
 Serial5 Baud Rate: 9600,   Broadcast Input: Enabled, Broadcast Output: Enabled
```

---

## Broadcast Control

**New in v5.4:** Separate control over broadcast input and output for each port.

### Understanding Broadcasts

**Broadcast Input:** Controls whether data received on a port triggers broadcast to other ports
**Broadcast Output:** Controls whether a port receives broadcast messages from other sources

### Broadcast Commands

**Enable/Disable Broadcast Output:**
```
?SBOx1    // Enable - port receives broadcasts
?SBOx0    // Disable - port does NOT receive broadcasts
```

**Enable/Disable Broadcast Input:**
```
?SBIx1    // Enable - port's input triggers broadcasts (default)
?SBIx0    // Disable - port's input does NOT trigger broadcasts (isolated)
```

Where `x` = Serial port number (1-5)

### Broadcast Scenarios

**Scenario 1: Normal Broadcast (Default)**
```
?SBO11    // Serial1 receives broadcasts
?SBI11    // Serial1 input triggers broadcasts
```
**Result:** Port fully participates in broadcast system

**Scenario 2: Receive-Only Port**
```
?SBO21    // Serial2 receives broadcasts
?SBI20    // Serial2 input does NOT trigger broadcasts
```
**Result:** Serial2 sees all broadcasts but its input doesn't broadcast to others

**Scenario 3: Isolated Port**
```
?SBO30    // Serial3 does NOT receive broadcasts
?SBI30    // Serial3 input does NOT trigger broadcasts
```
**Result:** Serial3 completely isolated from broadcast system

**Scenario 4: Send-Only Port**
```
?SBO40    // Serial4 does NOT receive broadcasts
?SBI41    // Serial4 input triggers broadcasts
```
**Result:** Serial4 can broadcast but doesn't receive broadcasts

### Deprecated Command

**Legacy broadcast toggle (still works with warning):**
```
?Sx0 / ?Sx1
```
This now controls broadcast OUTPUT only and shows deprecation warning. Use `?SBOx0` / `?SBOx1` instead.

### Examples

**Isolate debug port from broadcasts:**
```
?SLS3,Debug           // Label it
?SBO30               // Disable receiving broadcasts
?SBI30               // Disable triggering broadcasts
```

**Create monitoring port:**
```
?SLS4,Monitor         // Label it
?SBO41               // Receives broadcasts
?SBI40               // Doesn't trigger broadcasts (passive monitoring)
```

**See Also:** [Broadcast Control Guide](Broadcast-Control) for advanced broadcast management

---

## Serial Port Mapping

**New in v5.4:** Route specific serial ports to specific destinations, replacing broadcast behavior.

### What is Serial Mapping?

Serial mapping creates dedicated communication pathways between ports, bypassing the normal broadcast system. When a mapping is active:
- Input from mapped port goes ONLY to specified destinations
- Other ports continue normal broadcast operation
- Broadcast settings automatically adjusted for mapped port

### Mapping Commands

**Create mapping:**
```
?SMSx,outputs
```

**Remove mapping:**
```
?SMRSx
```

**List all mappings:**
```
?SMLIST
```

**Clear all mappings:**
```
?SMCLEAR
```

Where:
- `x` = Input port number (1-5)
- `outputs` = Comma-separated list of destinations

### Destination Formats

**Local serial port:**
```
S0        // USB Serial (for debugging)
S1-S5     // Serial ports 1-5
```

**Remote WCB serial port:**
```
WxSy      // WCB x, Serial y
```

### Mapping Examples

**Example 1: Debug monitoring to USB**
```
?SMS3,S0              // Serial3 → USB only
```
**Result:** Everything received on Serial3 is mirrored to USB Serial Monitor

**Example 2: Multi-destination**
```
?SMS3,S0,S1           // Serial3 → USB + Serial1
```
**Result:** Serial3 data sent to both USB and Serial1

**Example 3: Remote forwarding**
```
?SMS4,W2S1            // Serial4 → WCB2 Serial1
```
**Result:** Serial4 data forwarded to WCB2's Serial1 via ESP-NOW

**Example 4: Multi-board broadcast**
```
?SMS5,W1S2,W2S2,W3S2  // Serial5 → Serial2 on WCB1, WCB2, and WCB3
```
**Result:** Serial5 data broadcast to Serial2 on three different WCBs

**Example 5: Local + Remote**
```
?SMS3,S1,W2S4,W3S5    // Serial3 → Local Serial1 + WCB2 Serial4 + WCB3 Serial5
```

### Automatic Broadcast Control

When you create a serial mapping:
- ✅ Broadcast INPUT automatically disabled (`?SBIx0`)
- ✅ Broadcast OUTPUT automatically disabled (`?SBOx0`)
- ✅ Port excluded from normal broadcast processing

When you remove a mapping:
- ✅ Broadcast INPUT re-enabled (`?SBIx1`)
- ✅ Broadcast OUTPUT re-enabled (`?SBOx1`)
- ✅ Port returns to normal broadcast operation

### Viewing Mappings

```
?SMLIST
```

**Output:**
```
--------------- Serial Mappings ---------------
Mapping 1: Serial3 -> S0, W2S4
Mapping 2: Serial5 -> W1S2, W2S2, W3S2
--------------- End Serial Mappings ---------------
```

### Use Cases

**Debug monitoring without interference:**
```
?SMS3,S0              // Mirror Serial3 to USB without affecting system
```

**Dedicated communication channels:**
```
?SMS4,W2S1            // Direct Serial4 → WCB2 Serial1 pathway
```

**Multi-point distribution:**
```
?SMS5,W1S3,W2S3,W3S3  // Broadcast Serial5 to Serial3 on all boards
```

**Isolated test equipment:**
```
?SMS2,S0              // Test port only visible on USB
?SBO20                // Already auto-disabled by mapping
```

---

## Raw Serial Mapping

**New in v5.5:** Support for binary protocol devices that don't use text terminators.

### What is Raw Mode?

Raw mode bypasses all text processing and forwards bytes immediately as received. This is essential for devices using binary protocols like MP3 Trigger, MIDI, DMX, and other binary communication systems.

### When to Use Raw Mode

**Use raw serial mapping when:**
- ✅ Device uses binary commands (MP3 Trigger, MIDI, DMX)
- ✅ Commands contain no text terminators
- ✅ Exact byte sequences required
- ✅ Low latency critical (<10ms)
- ✅ Protocol sensitive to extra characters (like `\r`)

**Don't use raw mode for:**
- ❌ Standard text-based devices
- ❌ Devices expecting `\r` terminators
- ❌ When command parsing needed
- ❌ Devices using string-based protocols

### Raw Mapping Commands

**Create raw mapping:**
```
?SMSxR,outputs
```

**Remove raw mapping:**
```
?SMRSx
```

Where:
- `x` = Input port number (1-5)
- `R` = Raw mode flag (ONLY on input port, never on outputs)
- `outputs` = Standard destination format (`Sy` or `WxSy`)

### Raw Mode Syntax

**Important:** The `R` flag appears ONLY on the input port, never on destinations.

**Correct syntax:**
```
?SMS3R,S5             // ✅ Correct
?SMS3R,W1S5           // ✅ Correct
?SMS2R,S4,W3S2        // ✅ Correct
```

**Incorrect syntax:**
```
?SMS3R,S5R            // ❌ Wrong - no R on destination
?SMS3,S5R             // ❌ Wrong - R only on input
?SMS3R,W1S5R          // ❌ Wrong - no R on destination
```

### Raw Mode Behavior

**Input Processing (with R):**
- Reads bytes immediately as they arrive
- No waiting for `\r` or `\n` terminators
- No string accumulation
- Dedicated FreeRTOS task for minimal latency (<10ms)

**Output Processing (all destinations):**
- Writes bytes exactly as received
- No `\r` appended
- Direct hardware write
- Immediate flush

**Automatic Configuration:**
- Broadcast input disabled (`?SBIx0`)
- Broadcast output disabled (`?SBOx0`)
- Port excluded from normal serial command processing
- Settings restored when mapping removed

### Example: MP3 Trigger Control

The SparkFun MP3 Trigger is a perfect example of why raw mode is needed.

**Problem:**
- MP3 Trigger expects binary commands like `'t' 0x05` (play track 5)
- Normal WCB mode appends `\r` to all output: `'t' 0x05 '\r'`
- The extra `\r` breaks the MP3 Trigger's binary protocol

**Setup:**
- MP3 Trigger connected to WCB1 Serial5 (9600 baud)
- Control device connected to WCB3 Serial2 (9600 baud)

**Configuration:**
```
WCB1: ?S59600              // Set Serial5 baud rate
WCB3: ?S29600              // Set Serial2 baud rate
WCB3: ?SMS2R,W1S5          // Map Serial2 → WCB1 Serial5 (RAW mode)
```

**Operation:**
```
1. Control device sends: 't' 0x05     (2 bytes, no terminator)
   ↓
2. WCB3 Serial2 reads immediately (raw mode - no waiting for terminator)
   ↓
3. Forwarded via ESP-NOW to WCB1 (Target ID 8 for raw serial)
   ↓
4. WCB1 Serial5 writes exact bytes
   ↓
5. MP3 Trigger receives: 't' 0x05     (correct binary command!)
```

**What happens without raw mode:**
```
1. Control device sends: 't' 0x05
   ↓
2. WCB waits for '\r' terminator (never comes for binary data)
   ↓
3. Timeout or buffer overflow
   ↓
4. MP3 Trigger gets nothing or corrupted data
```

### Raw Mapping Examples

**Local raw forwarding:**
```
?SMS3R,S5             // Serial3 raw → Serial5 (local)
```

**Remote raw forwarding:**
```
?SMS3R,W1S5           // Serial3 raw → WCB1 Serial5 (remote)
```

**Multiple destinations:**
```
?SMS2R,S4,W3S2        // Serial2 raw → Local Serial4 + Remote WCB3 Serial2
```

**Bidirectional setup:**
```
WCB1: ?SMS5R,W3S2     // WCB1 Serial5 → WCB3 Serial2
WCB3: ?SMS2R,W1S5     // WCB3 Serial2 → WCB1 Serial5
```

### Technical Details

**Latency Comparison:**
| Mode | Latency | Why |
|------|---------|-----|
| Normal Text | 5-50ms | Waits for terminator |
| Raw Binary | <10ms | Immediate forwarding |

**ESP-NOW Transport:**
- Target ID: 8 (raw serial mapping - different from Kyber's Target ID 9)
- Packet format: `[port][len_low][len_high][data...]`
- First byte: Target serial port (1-5)
- Next 2 bytes: Chunk length (little-endian)
- Remaining bytes: Raw data (up to 177 bytes)
- Automatic chunking for larger transfers

**Task Architecture:**
- Dedicated `RawSerialForwardingTask` on Core 1
- Task priority: 1 (same as normal serial command task)
- Delay when idle: 1ms
- Delay when processing: None (continuous loop for minimal latency)
- Uses `read()` instead of `readBytes()` to avoid timeout

**Buffer Management:**
- 64 bytes per read cycle
- Automatic looping for continuous data streams
- No accumulation - forwards immediately
- Processes all available bytes before yielding

### Viewing Raw Mappings

```
?SMLIST
```

**Output:**
```
--------------- Serial Mappings ---------------
Mapping 1: Serial3 (RAW) -> S5
Mapping 2: Serial2 (RAW) -> W1S5
Mapping 3: Serial4 -> S0, S1              (normal text mapping for comparison)
--------------- End Serial Mappings ---------------
```

The `(RAW)` indicator shows which mappings are in raw binary mode.

### Comparison: Normal vs Raw

| Feature | Normal Mapping | Raw Mapping |
|---------|---------------|-------------|
| **Command** | `?SMS3,S5` | `?SMS3R,S5` |
| **Input** | Wait for `\r` or `\n` | Read immediately |
| **Output** | Append `\r` | Write exact bytes |
| **Processing** | String accumulation | Byte-by-byte |
| **Queue** | Command queue | Direct forwarding |
| **Latency** | 5-50ms | <10ms |
| **Use Case** | Text commands | Binary protocols |
| **Example Device** | Arduino sending text | MP3 Trigger, MIDI |

### Common Binary Devices

**Devices that need raw mode:**
- SparkFun MP3 Trigger (audio playback via binary commands)
- MIDI devices (Musical Instrument Digital Interface)
- DMX lighting controllers (theatrical lighting protocol)
- Custom binary protocols
- Devices with proprietary binary command sets

**Devices that DON'T need raw mode:**
- Pololu Maestro (uses text commands with `\r`)
- Most Arduino projects (typically use Serial.println with `\r\n`)
- GPS modules (NMEA sentences end with `\r\n`)
- Most text-based sensors and controllers

---

## Command Syntax

### Sending to Specific Port

**Format:**
```
;Sxmessage
```

Where:
- `x` = Serial port number (0-5, where 0=USB)
- `message` = Data to send

**Examples:**
```
;S0Debug message      // Send to USB Serial Monitor
;S1:PP100             // Send ":PP100" to Serial1
;S2#SD0               // Send "#SD0" to Serial2
;S4Test               // Send "Test" to Serial4
;S5<SH1,M1>           // Send "<SH1,M1>" to Serial5
```

**Note:** All commands automatically have `\r` appended (except in raw mode)

---

### Broadcasting to All Ports

**Format:**
```
message
```

Just send the message without any prefix to broadcast to all enabled ports.

**Examples:**
```
:PP100               // Broadcast to all ports with output enabled
Test                 // Broadcast "Test"
HP0                  // Broadcast "HP0"
```

**Broadcast behavior:**
- Sent to all serial ports with broadcast OUTPUT enabled
- Sent to all WCBs via ESP-NOW
- Skips ports with broadcast OUTPUT disabled
- Skips ports with active serial mappings
- Skips ports reserved for Kyber or PWM

---

### Chaining Serial Commands

**Format:**
```
;Sxmsg1^;Symsg2^;Szmsg3
```

Use the delimiter character `^` (default, configurable) to chain multiple commands.

**Example:**
```
;S1:PS1^;S2:PS2^;S3:PS3
```

**Result:**
- Sends `:PS1\r` to Serial1
- Sends `:PS2\r` to Serial2
- Sends `:PS3\r` to Serial3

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

**Result:** Device receives `Hello\r`

---

### Example 2: Debug Monitoring

**Setup:**
- Production device on Serial3
- Want to monitor without affecting system

**Configuration:**
```
?SLS3,Debug           // Label the port
?SMS3,S0             // Map Serial3 → USB only
```

**Result:**
- Everything on Serial3 visible in USB Serial Monitor
- Serial3 not participating in broadcasts
- Other ports operate normally

---

### Example 3: MP3 Trigger Control (Binary Protocol)

**Setup:**
- MP3 Trigger on WCB1 Serial5 (9600 baud)
- Control buttons on WCB3 Serial2 (9600 baud)

**Configuration:**
```
WCB1: ?S59600
WCB1: ?SLS5,MP3
WCB3: ?S29600
WCB3: ?SLS2,Buttons
WCB3: ?SMS2R,W1S5    // Raw mode mapping
```

**Trigger track 5:**
```
Button device sends: 't' 0x05
```

**Result:** MP3 Trigger plays track 5

**Set volume to 20:**
```
Button device sends: 'v' 0x14
```

**Result:** Volume set to 20 (hex 0x14 = decimal 20)

---

### Example 4: Multi-Board Serial Routing

**Setup:**
- Control system on WCB1 Serial3
- Execute on WCB2 Serial4

**Configuration:**
```
?SMS3,W2S4           // WCB1: Map Serial3 → WCB2 Serial4
```

**Send command from WCB1:**
```
Device on WCB1 Serial3 sends: "START"
```

**Result:**
- WCB1 receives on Serial3
- Forwards via ESP-NOW to WCB2
- WCB2 outputs `START\r` on Serial4

---

### Example 5: Broadcast to Multiple Boards

**Setup:**
- Command center on WCB1 Serial5
- Want to control Serial2 on WCB1, WCB2, and WCB3 simultaneously

**Configuration:**
```
WCB1: ?SMS5,W1S2,W2S2,W3S2
```

**Send command:**
```
Device sends to WCB1 Serial5: "SYNC"
```

**Result:**
- WCB1 Serial2 receives `SYNC\r`
- WCB2 Serial2 receives `SYNC\r`
- WCB3 Serial2 receives `SYNC\r`

---

### Example 6: Isolated Test Equipment

**Setup:**
- Test device on Serial4
- Don't want it receiving broadcasts
- Don't want it triggering broadcasts

**Configuration:**
```
?SLS4,TestEquipment
?SBO40               // Disable receiving broadcasts
?SBI40               // Disable triggering broadcasts
```

**Alternative using mapping:**
```
?SLS4,TestEquipment
?SMS4,S0             // Map to USB only (auto-disables broadcasts)
```

---

### Example 7: Mixed Baud Rates

**Setup:**
- Serial1: Maestro servo controller (115200 baud)
- Serial2: Kyber RC system (115200 baud)
- Serial3: Legacy device (9600 baud)
- Serial4: Custom controller (57600 baud)
- Serial5: Sensors (19200 baud)

**Configuration:**
```
?S1115200^?S2115200^?S39600^?S457600^?S519200^?REBOOT
```

**Label them:**
```
?SLS1,Maestro^?SLS2,Kyber^?SLS3,Legacy^?SLS4,Custom^?SLS5,Sensors
```

---

### Example 8: Bidirectional Communication

**Setup:**
- Device A on WCB1 Serial3
- Device B on WCB2 Serial4
- Want bidirectional communication

**Configuration:**
```
WCB1: ?SMS3,W2S4     // Forward Serial3 → WCB2 Serial4
WCB2: ?SMS4,W1S3     // Forward Serial4 → WCB1 Serial3
```

**Result:** Device A and Device B can communicate through WCB network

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
- ✅ Higher baud rates supported (up to 256000)
- ✅ Better for Kyber/Maestro communication
- ✅ Less CPU overhead
- ✅ Recommended for raw mode and high-speed devices

**Software Serial (Serial3, Serial4, Serial5):**
- ⚠️ More CPU intensive
- ⚠️ Recommended max: 57600 baud
- ⚠️ May be unreliable above 57600
- ✅ Flexible pin assignment
- ✅ Good for standard devices (9600-19200)
- ✅ Works fine for raw mode at moderate speeds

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

**Normal mode:**
All serial commands are automatically terminated with carriage return (`\r`):
```cpp
writeSerialString(Serial1, "Test");
// Actually sends: "Test\r"
```

**Raw mode:**
Bytes sent exactly as received, no terminator added:
```cpp
// Raw mode sends: exact bytes, nothing added
```

### Buffer Management

**Receive buffers (normal mode):**
- Separate buffer per serial port
- Commands accumulated until `\r` or `\n`
- Trimmed of whitespace before processing
- Maximum command length: 200 characters

**Receive processing (raw mode):**
- No buffer accumulation
- Reads immediately as bytes arrive
- Forwards in 64-byte chunks
- No command length limit (chunked automatically)

**Transmit:**
- Immediate transmission
- Flushed after send for reliability
- No buffering delay

### Data Persistence

**Stored in NVS (survives reboot and firmware updates):**
- Baud rates (namespace: `serial_baud`)
- Broadcast output settings (namespace: `broadcast_settings`)
- Broadcast input blocking (namespace: `broadcast_blocks`)
- Serial labels (namespace: `serial_labels`)
- Serial mappings (namespace: `serial_map`)
- Raw mode flags (part of serial mappings)

**Loaded automatically on boot**

### Task Architecture

**Normal Serial Processing:**
- Task: `serialCommandTask`
- Core: 1
- Priority: 1
- Delay: 5ms
- Processes: String accumulation, command parsing, queue management

**Raw Serial Processing:**
- Task: `RawSerialForwardingTask`
- Core: 1
- Priority: 1
- Delay: 1ms when idle, none when processing
- Processes: Byte-by-byte forwarding, no parsing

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
?S1115200      // Use hardware serial
?S2115200      // Use hardware serial
```

**For binary devices:**
```
?S39600        // MP3 Trigger typical
?SMS3R,W1S5    // Use raw mode
```

**For custom applications:**
- Match device's baud rate exactly
- Higher is not always better (especially software serial)
- Consider wire length and noise
- Use hardware serial (Serial1-2) for rates above 57600

---

### Broadcast Management

**Full participation (default):**
```
?SBO11    // Receives broadcasts
?SBI11    // Triggers broadcasts
```

**Passive monitoring:**
```
?SBO21    // Receives broadcasts
?SBI20    // Doesn't trigger broadcasts
```

**Complete isolation:**
```
?SBO30    // Doesn't receive broadcasts
?SBI30    // Doesn't trigger broadcasts
```

**Or use mapping for isolation:**
```
?SMS3,S0  // Isolated to USB only
```

---

### Choosing Between Normal and Raw Mode

**Use Normal Mode When:**
- ✅ Device uses text-based commands
- ✅ Commands end with `\r`, `\n`, or `\r\n`
- ✅ Need command parsing or processing
- ✅ Using standard Arduino Serial.println()
- ✅ Device expects terminators

**Use Raw Mode When:**
- ✅ Device uses binary protocol
- ✅ Commands are exact byte sequences
- ✅ No text terminators used
- ✅ Extra characters break the protocol
- ✅ Low latency critical
- ✅ Examples: MP3 Trigger, MIDI, DMX

**When in doubt:** Try normal mode first. If device doesn't respond or behaves strangely, switch to raw mode.

---

### Wire Management

**Keep wires short:**
- <1m for 115200 baud
- <3m for 57600 baud
- <10m for 9600 baud

**Use proper cables:**
- Twisted pair for long runs
- Shielded if near motors or high power
- Solid connections (avoid breadboards for permanent installations)
- Consider cable capacitance at high baud rates

**Common ground:**
- All devices must share ground reference
- Ground loops can cause communication issues
- Star grounding for complex systems
- Isolators for electrically noisy environments

---

### Testing Procedure

**1. Test basic connectivity:**
```
?CONFIG              // Verify settings
;S1Test              // Test Serial1
;S2Test              // Test Serial2
```

**2. Test each port individually:**
```
;S1A
;S2B
;S3C
;S4D
;S5E
```

**3. Test bidirectional:**
- Send from device to WCB
- Verify WCB receives (use `?DON` for debug)
- Send from WCB to device
- Verify device receives and responds

**4. Test broadcast:**
```
TestBroadcast       // No prefix = broadcast
```

**5. Test mapping if used:**
```
?SMLIST             // Verify mapping active
```

**6. Test raw mode if used:**
```
?SMLIST             // Should show (RAW) indicator
```

---

## Troubleshooting

### No Response from Device

**Symptom:** Send command but device doesn't respond

**Solutions:**
- ✅ Verify baud rate matches device exactly: `?CONFIG`
- ✅ Check TX/RX connections (TX → RX, RX → TX)
- ✅ Verify device is powered and running
- ✅ Test with serial monitor connected directly to device
- ✅ Enable debug mode: `?DON`
- ✅ Try different serial port
- ✅ Verify command syntax matches device expectations
- ✅ Check if device needs raw mode (binary protocol)
- ✅ Verify ground connection between WCB and device

---

### Garbled Data

**Symptom:** Device receives corrupted or random characters

**Solutions:**
- ✅ Verify baud rates match exactly on both sides
- ✅ Check for loose or intermittent connections
- ✅ Reduce baud rate (try 9600)
- ✅ Shorten wire length
- ✅ Check ground connection quality
- ✅ Move wires away from motors and power lines
- ✅ Try different cable (could be damaged)
- ✅ Use hardware serial (Serial1-2) if using software serial
- ✅ Check for electrical noise sources
- ✅ Consider adding pull-up resistors on RX lines

---

### Command Not Received

**Symptom:** WCB shows command sent but device doesn't act on it

**Solutions:**
- ✅ Verify device is listening on correct port
- ✅ Check device's command syntax requirements
- ✅ Test with device's own serial monitor tool
- ✅ Verify command format (may need specific prefix/suffix)
- ✅ Check for command length limits on device
- ✅ Enable debug to see actual sent data: `?DON`
- ✅ Confirm carriage return (`\r`) is expected by device
- ✅ Try raw mode if device uses binary protocol
- ✅ Check if broadcast is interfering (disable if needed)
- ✅ Verify no serial mapping is redirecting output

---

### Device Receiving Unwanted Broadcasts

**Symptom:** Device responding to commands meant for other devices

**Solutions:**
- ✅ Disable broadcast output on that port: `?SBOx0`
- ✅ Or create dedicated mapping: `?SMSx,destination`
- ✅ Check mapping status: `?SMLIST`
- ✅ Verify broadcast settings: `?CONFIG`

---

### Software Serial Issues

**Symptom:** Serial3-5 unreliable or dropping characters

**Solutions:**
- ✅ Reduce baud rate to 9600 or 19200
- ✅ Hardware serial (Serial1-2) more reliable for critical devices
- ✅ Minimize other system load
- ✅ Check CPU isn't overloaded
- ✅ Consider moving critical devices to hardware serial
- ✅ Verify software serial buffer size adequate
- ✅ Reduce number of active software serial ports
- ✅ Try disabling debug mode to reduce CPU load

---

### Port Conflicts

**Symptom:** Port doesn't work after enabling feature

**Solutions:**
- ✅ Check if Kyber enabled (blocks Serial1 & Serial2)
- ✅ Check if PWM configured on port (blocks that port)
- ✅ View boot message for port assignments
- ✅ Check serial mapping conflicts: `?SMLIST`
- ✅ Clear conflicts: `?KYBER_CLEAR` or `?PCLEAR`
- ✅ Reboot after clearing: `?REBOOT`
- ✅ Remember priority: Kyber > PWM > Mapping > Normal Serial

---

### Raw Mode Not Working

**Symptom:** Device still receiving text terminators in raw mode

**Solutions:**
- ✅ Verify `R` suffix on INPUT port: `?SMS3R,S5` not `?SMS3,S5`
- ✅ Check there's NO `R` on output destination
- ✅ Verify mapping with `?SMLIST` - should show "(RAW)"
- ✅ Remove and recreate mapping if needed: `?SMRS3` then `?SMS3R,S5`
- ✅ Check both WCBs if using remote mapping

---

### Raw Mode Latency Issues

**Symptom:** Slow response time in raw mode (should be <10ms)

**Solutions:**
- ✅ Check ESP-NOW statistics: `?STATS`
- ✅ Verify using raw mode mapping, not normal mode
- ✅ Disable debug output (adds overhead): `?DOFF`
- ✅ Check for network congestion (multiple WCBs)
- ✅ Verify ESP-NOW password matches on all boards
- ✅ Check wireless signal strength

---

### Self-Targeting Errors

**Symptom:** ESP-NOW error 12393 when targeting same WCB

**Solutions:**
- ✅ This should be automatically handled (as of v5.5)
- ✅ If still occurring, update to latest firmware
- ✅ Verify mapping: `?SMLIST`
- ✅ System automatically detects self-targeting and processes locally

---

### Mapping Not Working

**Symptom:** Data not reaching mapped destination

**Solutions:**
- ✅ Verify mapping active: `?SMLIST`
- ✅ Check destination WCB is powered and connected
- ✅ Verify ESP-NOW password matches: `?CONFIG` on both WCBs
- ✅ Check baud rates on both ends
- ✅ Enable debug: `?DON`
- ✅ Test direct communication first: `;WxTest`
- ✅ Verify no PWM or Kyber conflicts on destination port

---

### Broadcasts Not Working

**Symptom:** Port not receiving broadcasts or receiving unwanted broadcasts

**Solutions:**
- ✅ Check broadcast enabled: `?CONFIG`
- ✅ Enable if needed: `?SBOx1` (for receiving)
- ✅ Disable if unwanted: `?SBOx0`
- ✅ Check for active mappings: `?SMLIST` (mappings disable broadcasts)
- ✅ Verify port not reserved for Kyber or PWM
- ✅ Check broadcast input not blocked: `?SBIx1`

---

## Related Topics

- **[Command Reference](Command-Reference)** - All serial commands
- **[Broadcast Control](Broadcast-Control)** - Advanced broadcast management
- **[Raw Serial Mapping Guide](Raw-Serial-Mapping-Guide)** - Complete raw mode guide
- **[Kyber Support](Kyber-Support)** - Serial port reservation for Kyber
- **[PWM Passthrough](PWM-Passthrough)** - PWM vs serial conflicts
- **[Pin Maps](Pin-Maps)** - Physical pin assignments by hardware version
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Wireless serial routing
- **[Stored Commands](Stored-Commands)** - Creating reusable command sequences

---

**Navigation:** [← Command Reference](Command-Reference) | [Home](Home) | [ESP-NOW Communication →](ESP-NOW-Communication)