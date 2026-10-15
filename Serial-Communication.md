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
- [Legacy Commands](#legacy-commands)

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


### Communication Modes

The WCB supports three serial communication modes:

1. **Broadcast Mode (Default)** - Commands sent to all enabled ports
2. **Unicast Mode** - Commands sent to a specific destination
3. **Mapped Mode (Serial/PWM)** - Commands routed to specific destinations only
4. **Raw Mode** - Binary data forwarded byte-by-byte

### Port Priorities

When multiple features compete for ports, priority is:
1. **Kyber** (Kyber port + all configured Maestro ports)
2. **MP3 Trigger** (port claimed exclusively by `?MP3` command)
3. **PWM Input/Output**
4. **Serial Mapping** (replaces broadcast)
5. **Normal Serial Communication**

> **📝 One port, one owner (7.0).** Features no longer quietly share a port. A device (Maestro, MP3 Trigger, DFPlayer, HCR, WLED), PWM or the Kyber is refused a port another of them already uses, and a serial mapping and an HCR, MP3 Trigger, DFPlayer or PWM refuse each other's ports — the refusal names the owner. Kyber LOCAL takes only its own port (S1 or S2); the other hardware port stays free.

---

## Serial Port Configuration

### Baud Rate Commands

**Format:**
```
?BAUD,Sx,rate
```

Where:
- `Sx` = Serial port (S1-S5)
- `rate` = Baud rate

**Valid Baud Rates:**
- 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

**Examples:**
```
?BAUD,S1,9600       // Set Serial1 to 9600 (default)
?BAUD,S1,115200     // Set Serial1 to 115200
?BAUD,S2,57600      // Set Serial2 to 57600
?BAUD,S3,9600       // Set Serial3 to 9600
```

**Notes:**
- Baud rates persist across reboots (stored in NVS)
- Must match connected device's baud rate exactly
- Baud rates higher than 57600 require hardware serial (Serial1-2) for reliability
- On Serial3-5, `?BAUD` refuses 128000 and 256000, and accepts 115200 with a warning — output is fine, but input isn't received reliably (7.0)

---

### Serial Labels

Serial labels provide human-readable port names for debugging and documentation.

**Set label:**
```
?LABEL,Sx,label
```

**Clear label:**
```
?LABEL,CLEAR,Sx
?LABEL,CLEAR,ALL
```

Where:
- `Sx` = Serial port (S1-S5)
- `label` = Descriptive name (max 30 characters)

**Examples:**
```
?LABEL,S1,Maestro        // Label Serial1 for Maestro servo controller
?LABEL,S2,Kyber          // Label Serial2 for Kyber RC system
?LABEL,S3,MP3            // Label Serial3 for MP3 Trigger
?LABEL,S4,Debug          // Label Serial4 for debug output
?LABEL,CLEAR,S3          // Clear Serial3 label
?LABEL,CLEAR,ALL         // Clear all labels
```

**Benefits:**
- Clearer debug messages showing port names instead of numbers
- Better documentation in configuration output
- Automatically applied when configuring Kyber & Maestro modes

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
?config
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

Separate control over broadcast input and output for each port.

### Understanding Broadcasts

**Broadcast Input:** Controls whether data received on a port triggers broadcast to other ports
**Broadcast Output:** Controls whether a port receives broadcast messages from other sources

### Broadcast Commands

**Enable/Disable Broadcast Output:**
```
?BCAST,OUT,Sx,ON    // Enable - port receives broadcasts
?BCAST,OUT,Sx,OFF   // Disable - port does NOT receive broadcasts
```

**Enable/Disable Broadcast Input:**
```
?BCAST,IN,Sx,ON     // Enable - port's input triggers broadcasts (default)
?BCAST,IN,Sx,OFF    // Disable - port's input does NOT trigger broadcasts (isolated)
```

**Reset all broadcast settings to defaults:**
```
?BCAST,RESET
```

Where `Sx` = Serial port (S1-S5)

### Broadcast Scenarios

**Scenario 1: Normal Broadcast (Default)**
```
?BCAST,OUT,S1,ON    // Serial1 receives broadcasts
?BCAST,IN,S1,ON     // Serial1 input triggers broadcasts
```
**Result:** Port fully participates in broadcast system

**Scenario 2: Receive-Only Port**
```
?BCAST,OUT,S2,ON    // Serial2 receives broadcasts
?BCAST,IN,S2,OFF    // Serial2 input does NOT trigger broadcasts
```
**Result:** Serial2 sees all broadcasts but its input doesn't broadcast to others

**Scenario 3: Isolated Port**
```
?BCAST,OUT,S3,OFF   // Serial3 does NOT receive broadcasts
?BCAST,IN,S3,OFF    // Serial3 input does NOT trigger broadcasts
```
**Result:** Serial3 completely isolated from broadcast system

**Scenario 4: Send-Only Port**
```
?BCAST,OUT,S4,OFF   // Serial4 does NOT receive broadcasts
?BCAST,IN,S4,ON     // Serial4 input triggers broadcasts
```
**Result:** Serial4 can broadcast but doesn't receive broadcasts

**See Also:** [Broadcast Control Guide](Broadcast) for advanced broadcast management

---

## Serial Port Mapping

Route specific serial ports to specific destinations, replacing broadcast behavior.

### What is Serial Mapping?

Serial mapping creates dedicated communication pathways between ports, bypassing the normal broadcast system. When a mapping is active:
- Data from mapped port goes ONLY to specified destinations
- Other ports continue normal broadcast operation
- Broadcast settings automatically adjusted for mapped port

### Mapping Commands

**Create mapping:**
```
?MAP,SERIAL,Sx,dest
```

**Create raw mapping:**
```
?MAP,SERIAL,Sx,R,dest
```

**Remove mapping:**
```
?MAP,SERIAL,CLEAR,Sx
```

**List all mappings:**
```
?MAP,SERIAL,LIST
```

**Clear all mappings:**
```
?MAP,SERIAL,CLEAR,ALL
```

Where:
- `Sx` = Input port (S1-S5)
- `dest` = Comma-separated list of destinations

### Destination Formats

**Local serial port:**
```
S1-S5     // Serial ports 1-5
```

**Remote WCB serial port:**
```
WxSy      // WCB x, Serial y
```

### Mapping Examples

**Example 1: Local forwarding**
```
?MAP,SERIAL,S3,S4             // Serial3 → Serial4
```

**Example 2: Multi-destination**
```
?MAP,SERIAL,S3,S4,S5          // Serial3 → Serial4 + Serial5
```

**Example 3: Remote forwarding**
```
?MAP,SERIAL,S4,W2S1           // Serial4 → WCB2 Serial1
```

**Example 4: Multi-board**
```
?MAP,SERIAL,S5,W1S2,W2S2,W3S2  // Serial5 → Serial2 on WCB1, WCB2, and WCB3
```

**Example 5: Local + Remote**
```
?MAP,SERIAL,S3,S1,W2S4,W3S5    // Serial3 → Local Serial1 + WCB2 Serial4 + WCB3 Serial5
```

### Automatic Broadcast Control

When you create a serial mapping:
- ✅ Broadcast INPUT automatically disabled
- ✅ Broadcast OUTPUT automatically disabled
- ✅ Port excluded from normal broadcast processing

When you remove a mapping:
- ✅ Broadcast INPUT re-enabled
- ✅ Broadcast OUTPUT re-enabled
- ✅ Port returns to normal broadcast operation

### Viewing Mappings

```
?MAP,SERIAL,LIST
```

**Output:**
```
--------------- Serial Mappings ---------------
Mapping 1: Serial3 -> S4, W2S4
Mapping 2: Serial5 -> W1S2, W2S2, W3S2
--------------- End Serial Mappings ---------------
```

### Use Cases

**Debug monitoring without interference:**
```
?MAP,SERIAL,S3,S4             // Mirror Serial3 to Serial4
```

**Dedicated communication channels:**
```
?MAP,SERIAL,S4,W2S1           // Direct Serial4 → WCB2 Serial1 pathway
```

**Multi-point distribution:**
```
?MAP,SERIAL,S5,W1S3,W2S3,W3S3  // Broadcast Serial5 to Serial3 on all boards
```

---

## Raw Serial Mapping

Support for binary protocol devices that don't use text terminators.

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
?MAP,SERIAL,Sx,R,dest
```

**Remove raw mapping:**
```
?MAP,SERIAL,CLEAR,Sx
```

Where:
- `Sx` = Input port (S1-S5)
- `R` = Raw mode flag (appears after port, before destinations)
- `dest` = Standard destination format (`Sy` or `WxSy`)

### Raw Mode Syntax

**Important:** The `R` flag appears after the input port, before destinations. Never on destination ports.

**Correct syntax:**
```
?MAP,SERIAL,S3,R,S5           // ✅ Correct
?MAP,SERIAL,S3,R,W1S5         // ✅ Correct
?MAP,SERIAL,S2,R,S4,W3S2      // ✅ Correct
```

**Incorrect syntax:**
```
?MAP,SERIAL,S3,S5,R           // ❌ Wrong - R must come before destinations
?MAP,SERIAL,S3,S5R            // ❌ Wrong - R is a separate token
?MAP,SERIAL,S3,R,W1S5R        // ❌ Wrong - no R on destination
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
- Broadcast input disabled
- Broadcast output disabled
- Port excluded from normal serial command processing
- Settings restored when mapping removed

### Example: MP3 Trigger Control

> **💡 Tip:** If you're using a SparkFun MP3 Trigger, the native `?MP3` command handles all the setup automatically — port claiming, baud rate, volume, and audio commands — without needing to manually configure raw serial mapping. See [MP3 Trigger](MP3-Trigger) for details. Use raw serial mapping only if you need to bridge MP3 Trigger control over ESP-NOW from a separate device.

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
WCB1: ?BAUD,S5,9600
WCB1: ?LABEL,S5,MP3
WCB3: ?BAUD,S2,9600
WCB3: ?LABEL,S2,Buttons
WCB3: ?MAP,SERIAL,S2,R,W1S5      // Raw mode mapping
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
?MAP,SERIAL,S3,R,S5           // Serial3 raw → Serial5 (local)
```

**Remote raw forwarding:**
```
?MAP,SERIAL,S3,R,W1S5         // Serial3 raw → WCB1 Serial5 (remote)
```

**Multiple destinations:**
```
?MAP,SERIAL,S2,R,S4,W3S2      // Serial2 raw → Local Serial4 + Remote WCB3 Serial2
```

**Bidirectional setup:**
```
WCB1: ?MAP,SERIAL,S5,R,W3S2   // WCB1 Serial5 → WCB3 Serial2
WCB3: ?MAP,SERIAL,S2,R,W1S5   // WCB3 Serial2 → WCB1 Serial5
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
?MAP,SERIAL,LIST
```

**Output:**
```
--------------- Serial Mappings ---------------
Mapping 1: Serial3 (RAW) -> S5
Mapping 2: Serial2 (RAW) -> W1S5
Mapping 3: Serial4 -> S1              (normal text mapping for comparison)
--------------- End Serial Mappings ---------------
```

The `(RAW)` indicator shows which mappings are in raw binary mode.

### Comparison: Normal vs Raw

| Feature | Normal Mapping | Raw Mapping |
|---------|---------------|-------------|
| **Command** | `?MAP,SERIAL,S3,S5` | `?MAP,SERIAL,S3,R,S5` |
| **Input** | Wait for `\r` or `\n` | Read immediately |
| **Output** | Append `\r` | Write exact bytes |
| **Processing** | String accumulation | Byte-by-byte |
| **Queue** | Command queue | Direct forwarding |
| **Latency** | 5-50ms | <10ms |
| **Use Case** | Text commands | Binary protocols |
| **Example Device** | Arduino sending text | MP3 Trigger, MIDI |

### Common Binary Devices

**Devices that need raw mode:**
- SparkFun MP3 Trigger (audio playback via binary commands — or use native `?MP3` command instead)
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
- `x` = Serial port number (1-5)
- `message` = Data to send (no comma, no space between port number and message)

**Examples:**
```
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
- Skips ports reserved for Kyber or PWM or Maestros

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

### Timed Command Sequences

**Format:**
```
;Tdelay,command
```

Where:
- `delay` = milliseconds to wait before executing command
- `command` = command to execute after delay (no comma between `;T` and delay)

**Examples:**
```
;T500,;S1Hello                    // Wait 500ms then send "Hello" to Serial1
;T1000,;S2Test^;T2000,;S3Go       // Wait 1s send to S2, wait 2s send to S3
```

**Notes:**
- Timer commands are non-blocking — other commands continue processing
- Used in chained sequences with the delimiter character
- Maximum delay: 1,800,000ms (30 minutes)

---

## Usage Examples

### Example 1: Basic Serial Communication

**Setup:**
- Device connected to Serial1
- Baud: 9600

**Configuration:**
```
?BAUD,S1,9600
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
?LABEL,S3,Debug
?MAP,SERIAL,S3,S4             // Map Serial3 → Serial4
```

**Result:**
- Everything on Serial3 forwarded to Serial4
- Serial3 not participating in broadcasts
- Other ports operate normally

---

### Example 3: MP3 Trigger Control (Binary Protocol)

**Setup:**
- MP3 Trigger on WCB1 Serial5 (9600 baud)
- Control buttons on WCB3 Serial2 (9600 baud)

**Configuration:**
```
WCB1: ?BAUD,S5,9600
WCB1: ?LABEL,S5,MP3
WCB3: ?BAUD,S2,9600
WCB3: ?LABEL,S2,Marcduino
WCB3: ?MAP,SERIAL,S2,R,W1S5      // Raw mode mapping
```

**Trigger track 5:**
```
Marcduino device sends: 't' 0x05
```

**Result:** MP3 Trigger plays track 5

---

### Example 4: Multi-Board Serial Routing

**Setup:**
- Control system on WCB1 Serial3
- Execute on WCB2 Serial4

**Configuration:**
```
WCB1: ?MAP,SERIAL,S3,W2S4         // Map Serial3 → WCB2 Serial4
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
WCB1: ?MAP,SERIAL,S5,W1S2,W2S2,W3S2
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
?LABEL,S4,TestEquipment
?BCAST,OUT,S4,OFF             // Disable receiving broadcasts
?BCAST,IN,S4,OFF              // Disable triggering broadcasts
```

**Alternative using mapping:**
```
?LABEL,S4,TestEquipment
?MAP,SERIAL,S4,S5             // Map to S5 only (auto-disables broadcasts)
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
?BAUD,S1,115200^?BAUD,S2,115200^?BAUD,S3,9600^?BAUD,S4,57600^?BAUD,S5,19200
```

**Label them:**
```
?LABEL,S1,Maestro^?LABEL,S2,Kyber^?LABEL,S3,Legacy^?LABEL,S4,Custom^?LABEL,S5,Sensors
```

---

### Example 8: Bidirectional Communication

**Setup:**
- Device A on WCB1 Serial3
- Device B on WCB2 Serial4
- Want bidirectional communication

**Configuration:**
```
WCB1: ?MAP,SERIAL,S3,W2S4     // Forward Serial3 → WCB2 Serial4
WCB2: ?MAP,SERIAL,S4,W1S3     // Forward Serial4 → WCB1 Serial3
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

**Version 3.1/3.2:**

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
- ⚠️ More CPU intensive (receive is done in software)
- ⚠️ Recommended max: 57600 baud — 7.0 receives exactly up to 57600
- ⚠️ Input unreliable above 57600; 128000 and 256000 are refused (7.0)
- ✅ Transmit is clocked by hardware since 7.0, so other work can't stretch a byte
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
All serial commands are automatically terminated with carriage return (`\r`).

**Raw mode:**
Bytes sent exactly as received, no terminator added.

### Buffer Management

**Receive buffers (normal mode):**
- Separate buffer per serial port
- Commands accumulated until `\r` or `\n`
- Up to 4,096 characters per line on Serial1-5 (32,768 on USB); a longer line is dropped whole, with a message, rather than cut short (7.0)
- Trimmed of whitespace before processing
- ESP-NOW transmitted commands limited to 200 characters per transmission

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
?BAUD,S1,9600
?BAUD,S2,9600
```

**For high-speed devices (Maestro, Kyber):**
```
?BAUD,S1,115200     // Use hardware serial
?BAUD,S2,115200     // Use hardware serial
```

**For binary devices:**
```
?BAUD,S3,9600              // MP3 Trigger typical
?MAP,SERIAL,S3,R,W1S5      // Use raw mode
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
?BCAST,OUT,S1,ON    // Receives broadcasts
?BCAST,IN,S1,ON     // Triggers broadcasts
```

**Passive monitoring:**
```
?BCAST,OUT,S2,ON    // Receives broadcasts
?BCAST,IN,S2,OFF    // Doesn't trigger broadcasts
```

**Complete isolation:**
```
?BCAST,OUT,S3,OFF   // Doesn't receive broadcasts
?BCAST,IN,S3,OFF    // Doesn't trigger broadcasts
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
?config              // Verify settings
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
- Verify WCB receives (use `?DEBUG,ON` for debug)
- Send from WCB to device
- Verify device receives and responds

**4. Test broadcast:**
```
TestBroadcast       // No prefix = broadcast
```

**5. Test mapping if used:**
```
?MAP,SERIAL,LIST    // Verify mapping active
```

**6. Test raw mode if used:**
```
?MAP,SERIAL,LIST    // Should show (RAW) indicator
```

---

## Troubleshooting

### No Response from Device

**Symptom:** Send command but device doesn't respond

**Solutions:**
- ✅ Verify baud rate matches device exactly: `?config`
- ✅ Check TX/RX connections (TX → RX, RX → TX)
- ✅ Verify device is powered and running
- ✅ Test with serial monitor connected directly to device
- ✅ Enable debug mode: `?DEBUG,ON`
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
- ✅ Enable debug to see actual sent data: `?DEBUG,ON`
- ✅ Confirm carriage return (`\r`) is expected by device
- ✅ Try raw mode if device uses binary protocol
- ✅ Check if broadcast is interfering (disable if needed)
- ✅ Verify no serial mapping is redirecting output

---

### Device Receiving Unwanted Broadcasts

**Symptom:** Device responding to commands meant for other devices

**Solutions:**
- ✅ Disable broadcast output on that port: `?BCAST,OUT,Sx,OFF`
- ✅ Or create dedicated mapping: `?MAP,SERIAL,Sx,destination`
- ✅ Check mapping status: `?MAP,SERIAL,LIST`
- ✅ Verify broadcast settings: `?config`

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
- ✅ Try disabling debug mode to reduce CPU load: `?DEBUG,OFF`

---

### Port Conflicts

**Symptom:** Port doesn't work after enabling feature

**Solutions:**
- ✅ Check if Kyber enabled (blocks its own port — S1 or S2 — on a Kyber LOCAL board, and S1 on a Maestro REMOTE board)
- ✅ Check if PWM configured on port (blocks that port)
- ✅ View boot message for port assignments
- ✅ Check serial mapping conflicts: `?MAP,SERIAL,LIST`
- ✅ Clear conflicts: `?KYBER,CLEAR` or `?MAP,PWM,CLEAR,ALL`
- ✅ Reboot after clearing: `?reboot`
- ✅ Remember priority: Kyber > PWM > Mapping > Normal Serial

---

### Raw Mode Not Working

**Symptom:** Device still receiving text terminators in raw mode

**Solutions:**
- ✅ Verify `R` comes before destinations: `?MAP,SERIAL,S3,R,S5` not `?MAP,SERIAL,S3,S5`
- ✅ Check there's NO `R` on output destination
- ✅ Verify mapping with `?MAP,SERIAL,LIST` - should show "(RAW)"
- ✅ Remove and recreate mapping if needed: `?MAP,SERIAL,CLEAR,S3` then `?MAP,SERIAL,S3,R,S5`
- ✅ Check both WCBs if using remote mapping

---

### Raw Mode Latency Issues

**Symptom:** Slow response time in raw mode (should be <10ms)

**Solutions:**
- ✅ Check ESP-NOW statistics: `?STATS`
- ✅ Verify using raw mode mapping, not normal mode
- ✅ Disable debug output (adds overhead): `?DEBUG,OFF`
- ✅ Check for network congestion (multiple WCBs)
- ✅ Verify ESP-NOW password matches on all boards
- ✅ Check wireless signal strength

---

### Mapping Not Working

**Symptom:** Data not reaching mapped destination

**Solutions:**
- ✅ Verify mapping active: `?MAP,SERIAL,LIST`
- ✅ Check destination WCB is powered and connected
- ✅ Verify ESP-NOW password matches: `?config` on both WCBs
- ✅ Check baud rates on both ends
- ✅ Enable debug: `?DEBUG,ON`
- ✅ Test direct communication first: `;WxTest`
- ✅ Verify no PWM or Kyber conflicts on destination port

---

### Broadcasts Not Working

**Symptom:** Port not receiving broadcasts or receiving unwanted broadcasts

**Solutions:**
- ✅ Check broadcast enabled: `?config`
- ✅ Enable if needed: `?BCAST,OUT,Sx,ON` (for receiving)
- ✅ Disable if unwanted: `?BCAST,OUT,Sx,OFF`
- ✅ Check for active mappings: `?MAP,SERIAL,LIST` (mappings disable broadcasts)
- ✅ Verify port not reserved for Kyber or PWM
- ✅ Check broadcast input not blocked: `?BCAST,IN,Sx,ON`

---

## Legacy Commands

The following older command formats are still supported but the comma-separated formats shown above are preferred for new configurations.

| Legacy | Current Equivalent | Example |
|--------|-------------------|---------|
| `?BAUDSx,rate` | `?BAUD,Sx,rate` | `?BAUDS1,57600` |
| `?SLSx,label` | `?LABEL,Sx,label` | `?SLS1,Marcduino` |
| `?SLCx` | `?LABEL,CLEAR,Sx` | `?SLC3` |
| `?SBISxON` / `?SBISxOFF` | `?BCAST,IN,Sx,ON` / `?BCAST,IN,Sx,OFF` | `?SBIS3OFF` |
| `?SBOSxON` / `?SBOSxOFF` | `?BCAST,OUT,Sx,ON` / `?BCAST,OUT,Sx,OFF` | `?SBOS2OFF` |
| `?RESET_BROADCAST` | `?BCAST,RESET` | — |
| `?SMSx,dest` | `?MAP,SERIAL,Sx,dest` | `?SMS3,S4` |
| `?SMSxR,dest` | `?MAP,SERIAL,Sx,R,dest` | `?SMS3R,W1S5` |
| `?SMRSx` | `?MAP,SERIAL,CLEAR,Sx` | `?SMRS3` |
| `?SMLIST` | `?MAP,SERIAL,LIST` | — |
| `?SMCLEAR` | `?MAP,SERIAL,CLEAR,ALL` | — |

---

## Related Topics

- **[Command Reference](Command-Reference)** - All serial commands
- **[MP3 Trigger](MP3-Trigger)** - Native SparkFun MP3 Trigger integration
- **[Kyber Support](Kyber-Support)** - Serial port reservation for Kyber
- **[PWM Passthrough](PWM-Passthrough)** - PWM vs serial conflicts
- **[Pin Maps](Pin-Maps)** - Physical pin assignments by hardware version
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Wireless serial routing
- **[Stored Commands](Stored-Commands)** - Creating reusable command sequences

---

**Navigation:** [← Command Reference](Command-Reference) | [Home](Home) | [ESP-NOW Communication →](ESP-NOW-Communication)