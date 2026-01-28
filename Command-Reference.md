# Command Reference

Complete reference for all WCB commands. Commands are organized into two categories: **Local Function Commands** (board configuration) and **Command Character Commands** (data transfer and execution).

---

## Table of Contents
- [Local Function Commands (?COMMANDS)](#local-function-commands)
- [Command Character Commands (;COMMANDS)](#command-character-commands)
- [Quick Reference](#quick-reference)
- [Common Combinations](#common-combinations)
- [Command Syntax Rules](#command-syntax-rules)

---

## Local Function Commands

These commands configure the WCB itself. They start with `?` (configurable).

### Configuration & Status

| Command | Description | Example |
|---------|-------------|---------|
| `?CONFIG` | Display all current settings | `?CONFIG` |
| `?REBOOT` | Reboot the WCB | `?REBOOT` |
| `?WCB_ERASE` | Factory reset - erase all settings | `?WCB_ERASE` |
| `?BACKUP` | Display Backup | `?BACKUP`|

### Debug & Monitoring

| Command | Description | Example |
|---------|-------------|---------|
| `?DON` | Enable debug mode | `?DON` |
| `?DOFF` | Disable debug mode | `?DOFF` |
| `?DKON` | Enable Kyber Maestro debug mode | `?DKON` |
| `?DKOFF` | Disable Kyber Maestro debug mode | `?DKOFF` |
| `?STATS` | Show ESP-NOW Transmission Statistics | `?STATS`|

### ESP-NOW Statistics
Displays ESP-NOW transmission success/failure statistics since last reboot.

**Syntax:** `?STATS` or `?stats`

**Output:**
- Total send attempts
- Successful sends
- Failed sends  
- Success rate (%)
- Failure rate (%)

**Example:**
  ```
  --- ESP-NOW Unicast Statistics (Since Last Reboot) ---
Command Messages Sent:
  Attempts: 1, Success: 1, Failed: 0
  Success Rate: 100.00%
  Delivered: 0 (Delivery Rate: 0.00%) [Unicast only]
--- End of ESP-NOW Statistics ---
   ```


**Note:** Statistics are not stored in NVS and reset on reboot.

### Board Identity

| Command | Description | Example |
|---------|-------------|---------|
| `?WCBx` | Set WCB number (1-8) | `?WCB2` |
| `?WCBQx` | Set total WCBs in system | `?WCBQ3` |
| `?HWx` | Set hardware version | `?HW24` |

**Valid HW Versions:** `1` (v1.0), `21` (v2.1), `23` (v2.3), `24` (v2.4), `32` (v3.2)

### Network Configuration

| Command | Description | Example |
|---------|-------------|---------|
| `?EPASSxxxx` | Set ESP-NOW password | `?EPASSsecure123` |
| `?M2xx` | Set 2nd MAC octet (hex) | `?M222` |
| `?M3xx` | Set 3rd MAC octet (hex) | `?M333` |

> **⚠️ Important:** All WCBs in the same network must have matching EPASS, M2, and M3 values!

### Serial Port Configuration

| Command | Description | Example |
|---------|-------------|---------|
| `?SxBAUD` | Set baud rate for Serial x | `?S1115200` |
| `?SBOx0` or `?SBOx1` | Disable/Enable broadcast OUTPUT for Serial x | `?SBO30` |
| `?SBIx0` or `?SBIx1` | Disable/Enable broadcast INPUT from Serial x | `?SBI31` |
| `?SLx,label` | Set label for Serial x | `?SL3,Stealth` |
| `?SLCx` | Clear label for Serial x | `?SLC3` |

**Broadcast Control:**
- **Output (SBO):** Controls whether Serial port sends broadcasts to other ports
- **Input (SBI):** Controls whether Serial port's received data triggers broadcasts
- When both are enabled (default), port fully participates in broadcast system
- Disable output to prevent a port from receiving broadcast data
- Disable input to prevent a port's data from being broadcast to others

**Deprecated Commands:**
- `?Sx0` / `?Sx1` - Still works but shows deprecation warning. Use `?SBOx0` / `?SBOx1` instead

**Valid Baud Rates:** 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

**Example Label from boot message:** 
```
Serial5 Baud Rate: 9600, Broadcast Input: Enabled, Broadcast Output: Enabled (Stealth)
```

**Examples:**
```
?S1115200              // Set Serial1 to 115200 baud
?SBO31                 // Enable Serial3 broadcast output
?SBI30                 // Disable Serial3 broadcast input (block from triggering broadcasts)
?SL3,Stealth           // Label Serial3 as "Stealth"
?SLC3                  // Clear Serial3 label
```
### Serial Port Monitoring & Mapping

| Command | Description | Example |
|---------|-------------|---------|
| `?SMSx,outputs` | Map Serial x input to specific outputs | `?SMS3,S1,W2S4` |
| `?SMSxR,outputs` | Map Serial x input in RAW mode | `?SMS3R,W1S5` |
| `?SMRSx` | Remove monitoring mapping for Serial x | `?SMRS3` |
| `?SMLIST` | List all serial monitoring mappings | `?SMLIST` |
| `?SMCLEAR` | Clear all monitoring mappings | `?SMCLEAR` |

**Serial Mapping Format:**
- `Sx` - Local serial port (0=USB, 1-5=Serial ports)
- `WxSy` - Remote WCB x, Serial y

**Behavior:**
- When a serial mapping is active, it REPLACES normal broadcast behavior
- Input blocking (`?SBIx0`) is automatically enabled for mapped ports
- Data from mapped port ONLY goes to specified destinations
- Other ports continue normal broadcast operation

**Examples:**
```
?SMS3,S0,S1             // Serial3 → Local USB + Serial1 only
?SMS3,S0,W2S4           // Serial3 → Local USB + WCB2 Serial4
?SMS4,W1S1,W2S1,W3S1    // Serial4 → Broadcast to Serial1 on WCB1,2,3
?SMLIST                // Show all mappings
?SMRS3                  // Remove Serial3 mapping, restore normal broadcast
```

**Use Cases:**
- Debug monitoring without interfering with normal operations
- Create dedicated communication channels between specific devices
- Mirror one serial port to multiple remote locations
- Isolate test equipment from production systems

**Raw Mode Format:**
- Add `R` suffix to input port: `SxR` = Read raw bytes (no string processing)
- Can mix modes: raw input with text output or vice versa (though rarely useful)

**Raw Mode Behavior:**
- **Input with R:** Reads bytes immediately (no terminator waiting)
- **All Outputs:** Write exact bytes received (no `\r` appended)
- Automatically disables broadcast input/output on mapped ports
- Uses dedicated FreeRTOS task for low-latency forwarding (<10ms)
- Bypasses normal string processing completely

**Use Cases:**
- Binary protocol devices (MP3 Trigger, MIDI, DMX)
- Devices requiring exact byte sequences
- High-speed binary data transfer
- Protocols sensitive to terminators

**Examples:**
```
?SMS3R,S5               // Serial3 raw → Serial5 (local)
?SMS3R,W1S5             // Serial3 raw → WCB1 Serial5 (remote)
?SMS2R,W3S2             // Serial2 raw → WCB3 Serial2
?SMS3R,S1,W2S4          // Serial3 raw → Serial1 + WCB2 Serial4 (both get raw)
?SMS3R,S5,W1S5,W2S5     // Serial3 raw → Multiple destinations (all raw)
?SMLIST                 // Show all mappings with raw indicator
?SMRS3                  // Remove Serial3 mapping
```
**Comparison: Normal vs Raw Mapping:**

| Mapping Type | Command | Input Processing | Output Processing |
|--------------|---------|------------------|-------------------|
| Normal | `?SMS3,S5` | Wait for `\r` or `\n` | Append `\r` to output |
| Raw | `?SMS3R,S5` | Read immediately | Write exact bytes (no `\r`) |

**Important Notes:**
- The `R` flag is ONLY on the input port (`SxR`)
- There is NO `R` flag on destination ports
- ALL outputs receive raw bytes when input is raw
- Cannot mix raw and text outputs in same mapping
- Broadcast input/output automatically disabled when mapping created
- Re-enabled when mapping removed


### Stored Commands

| Command | Description | Example |
|---------|-------------|---------|
| `?CSkey,value` | Store command with key | `?CSwave,;M11` |
| `?CEkey` | Erase stored command | `?CEwave` |
| `?CCLEAR` | Clear all stored commands | `?CCLEAR` |

### PWM Passthrough

| Command | Description | Example |
|---------|-------------|---------|
| `?PMSx,outputs` | Map PWM input to outputs | `?PMS5,S3,W2S3` |
| `?PMRx` | Remove PWM mapping | `?PMR5` |
| `?PLIST` | List all PWM mappings | `?PLIST` |
| `?PCLEAR` | Clear all PWM mappings | `?PCLEAR` |
| `?POx` | Manually set port as PWM output | `?PO3` |
| `?PXx` | Remove port from PWM output | `?PX3` |

### Kyber Integration

| Command | Description | Example |
|---------|-------------|---------|
| `?KYBER_LOCAL` | Enable Kyber connected locally | `?KYBER_LOCAL` |
| `?KYBER_REMOTE` | Enable Kyber on remote board | `?KYBER_REMOTE` |
| `?KYBER_CLEAR` | Clear Kyber settings | `?KYBER_CLEAR` |

### Maestro Support

| Command | Description | Example |
|---------|-------------|---------|
| `?MAESTRO_ENABLE` | Set Serial1 to 57600 for Maestro | `?MAESTRO_ENABLE` |
| `?MAESTRO_DISABLE` | Restore Serial1 baud rate | `?MAESTRO_DISABLE` |

### Command Character Customization

| Command | Description | Example |
|---------|-------------|---------|
| `?LFx` | Set Local Function character | `?LF!` |
| `?CCx` | Set Command Character | `?CC:` |
| `?Dx` | Set delimiter character | `?D&` |

---

## Command Character Commands

These commands execute actions and transfer data. They start with `;` (configurable).

### Serial Communication

| Command | Description | Example |
|---------|-------------|---------|
| `;Sxmessage` | Send to Serial port x (1-5) | `;S1:PP100` |
| `message` | Broadcast to all ports | `:PP100` |

**Examples:**
```
;S1Hello          → Send "Hello" to Serial1
;S4:PS1           → Send ":PS1" to Serial4
Test123           → Broadcast "Test123" to all ports
```

### WCB-to-WCB Communication

| Command | Description | Example |
|---------|-------------|---------|
| `;Wxmessage` | Send to WCB x (1-8) | `;W2;S1Hello` |
| `;Wx;Symessage` | Send to WCB x, Serial y | `;W3;S4:PP100` |

**Examples:**
```
;W2;S1Test        → Send "Test" to WCB2's Serial1
;W3;S4:PP100      → Send ":PP100" to WCB3's Serial4
```

### Stored Command Recall

| Command | Description | Example |
|---------|-------------|---------|
| `;Ckey` | Recall stored command | `;Cwave` |

### Timer Commands

| Command | Description | Example |
|---------|-------------|---------|
| `;Tdelay,cmd` | Execute after delay (ms) | `;T5000,;S1Test` |
| `?STOP` | Stop running timer sequence | `?STOP` |

**Examples:**
```
;T2000,;S1Hello              → Wait 2 sec, send "Hello"
;S1:PS1^;T1000^;S1:PS2       → Send :PS1, wait 1 sec, send :PS2
```

See **[Timer Commands](Timer-Commands)** for detailed information.

### Maestro Control

| Command | Description | Example |
|---------|-------------|---------|
| `;Mxyy` | Trigger Maestro x, sequence yy | `;M11` |

**Maestro ID Options:**
- `0` = Broadcast to all Maestros
- `1-8` = Specific Maestro (must match WCB number)
- `9` = Local Maestro only

**Examples:**
```
;M11              → Maestro 1, sequence 1
;M05              → All Maestros, sequence 5
;M91              → Local Maestro, sequence 1
```

## ?CHK - Checksum Verification

| Command | Description | Example |
|---------|-------------|---------|
| `?CHK[checksum]` | Validates the integrity of a command chain using CRC32 checksum. | `?D%^?LF?^?CC;^?CHK1A2B3C4D` |


**Description:**  
Validates the integrity of a command chain using CRC32 checksum. Calculates checksum of all commands before `?CHK` and compares with provided value. If checksum fails, remaining commands in chain are discarded.

**Parameters:**
- `[checksum]` - 8-character hexadecimal CRC32 value (case-insensitive)

**Usage Notes:**
- Automatically included in `?BACKUP` output
- Can be added to any command chain for integrity verification
- Commands after `?CHK` only execute if checksum passes

**See Also:**
- [Checksum Verification Guide](Checksum) - Detailed usage and calculation methods
- `?BACKUP` - Generate configuration with checksums


---

## Quick Reference

### First Time Setup
```
?HW24                  // Set hardware version
?WCB1                  // Set as WCB #1
?WCBQ3                 // 3 boards in system
?EPASSsecure123        // ESP-NOW password
?M222                  // MAC octet 2
?M333                  // MAC octet 3
?REBOOT                // Reboot to apply
```

### Common Tasks
```
?CONFIG                // View all settings
?DON                   // Enable debugging
;S1Test                // Test Serial1
;W2;S1Hello            // Test WCB2 Serial1
?CStest,;M11           // Store command
;Ctest                 // Recall command
?SM3,S0,S1             // Map Serial3 to USB + Serial1

```

### PWM Setup
```
?PMS5,S3               // Map PWM Serial5→Serial3
?PMS5,S3,W2S3          // Local + remote output
?PLIST                 // View mappings
?PMR5                  // Remove mapping
```

### Chained Commands
```
;S1:PS1^;S2:PS2^;S3:PS3                    // Multiple serial ports
;W1;S1:PH^;W2;S1:PH^;W3;S1:PH              // Multiple boards
;M11^;T2000^;M12^;T3000^;M13               // Timed sequence
```

---

## Common Combinations

### Test Communication
```
?CONFIG                // Check settings
;S1Test                // Test local serial
;W2Test                // Test remote board
```

### Setup New Board
```
?HW24^?WCB1^?WCBQ1^?EPASS test^?M222^?M333^?REBOOT
```

### Configure Serial Ports
```
?S1115200              // Set Serial1 to 115200
?SBO31                 // Enable Serial3 broadcast output
?SBO40                 // Disable Serial4 broadcast output
?SBI30                 // Block Serial3 from triggering broadcasts
?SL3,Debug             // Label Serial3 as "Debug"
?SMS3,S0                // Map Serial3 to USB only (debug monitor)
```

### Complex Animation
```
?CSanimation,;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3
;Canimation
```

---

## Command Syntax Rules

### General Rules

1. **Case Sensitivity:**
   - Local function identifier: Case insensitive (`?config` = `?CONFIG`)
   - Command values: Case sensitive (`?HW24` ≠ `?hw24`)

2. **No Spaces:**
   - Commands: `?WCB2` ✅  `?WCB 2` ❌
   - Messages can have spaces: `;S1Hello World` ✅

3. **Command Termination:**
   - All commands end with carriage return (`\r`)
   - Automatically added by serial terminal

4. **Chaining:**
   - Use `^` (default delimiter) between commands
   - Example: `;S1Test^;S2Test^;S3Test`

5. **Comments:**
   - Use `***` in stored commands only
   - Example: `?CStest,;M11^***Wave sequence^;S1:PS1`

### Character Limits

| Item | Limit | Notes |
|------|-------|-------|
| Single command | 200 chars | Including all syntax |
| Stored command value | 2000 chars | Per stored command |
| Key name | 15 chars | NVS limitation |
| ESP-NOW message | 200 chars | Wireless transmission |

### Valid Characters

**For identifiers (keys, names):**
- A-Z, a-z, 0-9
- No spaces or special characters

**For messages:**
- Any printable ASCII characters
- Including spaces and punctuation

---

## Examples by Category

### Configuration Examples
```
?HW24                  // Hardware version
?WCB2                  // Board number
?WCBQ4                 // Total boards
?EPASSmy_password      // ESP-NOW password
?M2AB                  // MAC octet 2
?M3CD                  // MAC octet 3
```
### Serial Broadcast Control Examples
```
?SBO31                 // Enable Serial3 output broadcasts
?SBO30                 // Disable Serial3 output broadcasts
?SBI31                 // Enable Serial3 input broadcasts
?SBI30                 // Block Serial3 from broadcasting (isolate input)
?SMS3,S0,S1             // Serial3 monitoring - send to USB + Serial1 only
?SMRS3                  // Remove Serial3 monitoring, restore broadcasts
?SMLIST                // Show all monitoring mappings
```

### Serial Labeling Examples
```
?SL1,Maestro           // Label Serial1 as "Maestro"
?SL3,Stealth           // Label Serial3 as "Stealth"
?SL5,RC                // Label Serial5 as "RC"
?SLC3                  // Clear Serial3 label
```

### Serial Examples
```
;S1Test                // Send to Serial1
;S4:PP100              // Servo command
;S2#SD0                // Sound command
```

### WCB Examples
```
;W2Hello               // Send to WCB2
;W3;S1Test             // WCB3 Serial1
;W1;S4:PP50            // WCB1 Serial4
```

### Chained Examples
```
;S1:PS1^;S2:PS2                    // Two serial ports
;W2:S1A^;W3:S1B                    // Two boards
;M11^;T2000^;M12                   // With timer
```

### Stored Command Examples
```
?CSwave,;M11                       // Simple command
?CSseq,;M11^;T2000^;S1:PS1         // With timer
?CStest,;S1:PS1^***Frame 1^;S1:PS2 // With comment
```

---

## Related Topics

- **[Stored Commands](Stored-Commands)** - Creating and managing stored commands
- **[Timer Commands](Timer-Commands)** - Time-based command execution
- **[Serial Communication](Serial-Communication)** - Using serial ports
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Wireless messaging
- **[Serial Monitoring](Serial-Monitoring)** - Advanced serial port routing and monitoring
- **[Broadcast Control](Broadcast-Control)** - Managing broadcast behavior
---

**Navigation:** [Configuratoin Guide](Configuration-Guide)|[Home](Home) | [Serial Communications →](Serial-Communication)