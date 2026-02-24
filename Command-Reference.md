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
| `?BAUDSx,yyyyy` | Set baud rate for Serial x | `?BAUDS1,115200` |
| `?SBOSxON` / `?SBOSxOFF` | Enable/Disable broadcast OUTPUT for Serial x | `?SBOS3ON` |
| `?SBISxON` / `?SBISxOFF` | Enable/Disable broadcast INPUT from Serial x | `?SBIS3OFF` |
| `?SLSx,label` | Set label for Serial x | `?SLSS3,Stealth` |
| `?SLCSx` | Clear label for Serial x | `?SLCS3` |

**Broadcast Control:**
- **Output (SBOS):** Controls whether Serial port sends broadcasts to other ports
- **Input (SBIS):** Controls whether Serial port's received data triggers broadcasts
- When both are enabled (default), port fully participates in broadcast system
- Disable output to prevent a port from receiving broadcast data
- Disable input to prevent a port's data from being broadcast to others

**Valid Baud Rates:** 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

**Example Label from boot message:**
```
Serial5 Baud Rate: 9600, Broadcast Input: Enabled, Broadcast Output: Enabled (Stealth)
```

**Examples:**
```
?BAUDS1,115200         // Set Serial1 to 115200 baud
?SBOS3ON               // Enable Serial3 broadcast output
?SBIS3OFF              // Disable Serial3 broadcast input (block from triggering broadcasts)
?SLSS3,Stealth         // Label Serial3 as "Stealth"
?SLCS3                // Clear Serial3 label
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
- Input blocking is automatically enabled for mapped ports
- Data from mapped port ONLY goes to specified destinations
- Other ports continue normal broadcast operation

**Examples:**
```
?SMS3,S0,S1             // Serial3 → Local USB + Serial1 only
?SMS3,S0,W2S4           // Serial3 → Local USB + WCB2 Serial4
?SMS4,W1S1,W2S1,W3S1    // Serial4 → Broadcast to Serial1 on WCB1,2,3
?SMLIST                 // Show all mappings
?SMRS3                  // Remove Serial3 mapping, restore normal broadcast
```

**Raw Mode Format:**
- Add `R` suffix to input port: `SxR` = Read raw bytes (no string processing)

**Raw Mode Behavior:**
- **Input with R:** Reads bytes immediately (no terminator waiting)
- **All Outputs:** Write exact bytes received (no `\r` appended)
- Automatically disables broadcast input/output on mapped ports
- Uses dedicated FreeRTOS task for low-latency forwarding (<10ms)
- Bypasses normal string processing completely

**Examples:**
```
?SMS3R,S5               // Serial3 raw → Serial5 (local)
?SMS3R,W1S5             // Serial3 raw → WCB1 Serial5 (remote)
?SMS2R,W3S2             // Serial2 raw → WCB3 Serial2
?SMS3R,S1,W2S4          // Serial3 raw → Serial1 + WCB2 Serial4 (both get raw)
?SMLIST                 // Show all mappings with raw indicator
?SMRS3                  // Remove Serial3 mapping
```

**Comparison: Normal vs Raw Mapping:**

| Mapping Type | Command | Input Processing | Output Processing |
|--------------|---------|------------------|-------------------|
| Normal | `?SMS3,S5` | Wait for `\r` or `\n` | Append `\r` to output |
| Raw | `?SMS3R,S5` | Read immediately | Write exact bytes (no `\r`) |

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
| `?KYBER_LOCAL,Sx,Mx:WxSy:baud,...` | Configure Kyber Local mode with port and Maestro targets | `?KYBER_LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200` |
| `?KYBER_REMOTE` | Enable raw Pololu packet forwarding (Maestro ID 1 or 2 only) | `?KYBER_REMOTE` |
| `?KYBER_LIST` | Display current Kyber config and generate copy-paste setup commands | `?KYBER_LIST` |
| `?KYBER_CLEAR` | Clear all Kyber settings and restore affected ports | `?KYBER_CLEAR` |

**KYBER_LOCAL Parameters:**
- `Sx` = Serial port Kyber's Maestro output is connected to
- `Mx:WxSy:baud` = Maestro ID, target WCB, target serial port, baud rate
- Multiple Maestros defined with commas: `M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600`

**What KYBER_LOCAL does automatically:**
- Sets Kyber port to 115200 baud, disables broadcast
- Sets each Maestro port to specified baud, disables broadcast
- Prints copy-paste setup commands for all other WCBs
- Reboots

**KYBER_REMOTE notes:**
- Only needed on WCBs hosting Maestro ID 1 or 2
- Maestros with ID 3+ are controlled via `?M` commands only — no `?KYBER_REMOTE` needed
- Typically applied automatically from `?KYBER_LIST` generated commands

**Examples:**
```
?KYBER_LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600
?KYBER_REMOTE
?KYBER_LIST
?KYBER_CLEAR
```

### Maestro Support

| Command | Description | Example |
|---------|-------------|---------|
| `?MAESTRO,Mx:WxSy:baud,...` | Configure Maestro routing table | `?MAESTRO,M1:W2S1:115200,M2:W3S1:57600` |
| `?MAESTRO_LIST` | Display current Maestro configuration | `?MAESTRO_LIST` |
| `?MAESTRO_CLEAR,Mx` | Remove a single Maestro by ID | `?MAESTRO_CLEAR,M1` |
| `?MAESTRO_DEFAULT` | Clear all Maestro configuration | `?MAESTRO_DEFAULT` |
| `?MAESTRO_ENABLE` | Set Serial1 to 57600 for quick Maestro testing | `?MAESTRO_ENABLE` |
| `?MAESTRO_DISABLE` | Restore Serial1 baud rate | `?MAESTRO_DISABLE` |

**MAESTRO Parameters:**
- `Mx` = Maestro ID (1-9)
- `WxSy` = WCB number and serial port where Maestro is physically connected
- `baud` = Baud rate for that serial port

**What MAESTRO does automatically:**
- Sets each Maestro's serial port to the specified baud rate
- Disables broadcast input and output on all Maestro ports
- Saves configuration to NVS

**Important:** Run `?MAESTRO` on **every WCB** in the system so all boards know the full routing table.

**Examples:**
```
?MAESTRO,M1:W2S1:115200                           // Single Maestro
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200            // Two Maestros, same WCB
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600  // Three Maestros, two WCBs
?MAESTRO_LIST                                     // Show current config
?MAESTRO_CLEAR,M2                                 // Remove Maestro 2
?MAESTRO_DEFAULT                                  // Clear all
```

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
- `1-8` = Specific Maestro by ID
- `9` = Local Maestro only (this WCB)

**Examples:**
```
;M11              → Maestro 1, sequence 1
;M05              → All Maestros, sequence 5
;M91              → Local Maestro only, sequence 1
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
?SMS3,S0,S1            // Map Serial3 to USB + Serial1
```

### Maestro Setup
```
// Configure routing table on all WCBs:
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600

// Test individual Maestros:
;M11   // Maestro 1
;M21   // Maestro 2
;M00   // All home
```

### Kyber Setup
```
// On the Kyber board — run this first:
?KYBER_LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600

// Copy the generated commands to each other WCB
// Then verify:
?KYBER_LIST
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
?BAUDS1,115200         // Set Serial1 to 115200
?SBOS3ON               // Enable Serial3 broadcast output
?SBOS4OFF              // Disable Serial4 broadcast output
?SBIS3OFF              // Block Serial3 from triggering broadcasts
?SLSS3,Debug           // Label Serial3 as "Debug"
?SMS3,S0               // Map Serial3 to USB only (debug monitor)
```

### Multi-Maestro System
```
// All boards — same routing table:
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600

// WCB2 also needs:
// (baud and broadcast auto-configured by ?MAESTRO)

// Test:
;M11^;T500^;M21^;T500^;M31   // Cascade all Maestros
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

### Kyber Examples
```
?KYBER_LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600   // Full setup from Kyber board
?KYBER_REMOTE                                                   // On WCBs with Maestro ID 1 or 2
?KYBER_LIST                                                     // Show config + copy-paste commands
?KYBER_CLEAR                                                    // Remove all Kyber settings
```

### Maestro Examples
```
?MAESTRO,M1:W2S1:115200                                        // Single Maestro
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600          // Multi-Maestro
?MAESTRO_LIST                                                  // Show routing table
?MAESTRO_CLEAR,M2                                              // Remove Maestro 2
?MAESTRO_DEFAULT                                               // Clear all
```

### Serial Broadcast Control Examples
```
?SBOS3ON               // Enable Serial3 broadcast output
?SBOS3OFF              // Disable Serial3 broadcast output
?SBIS3ON               // Enable Serial3 broadcast input
?SBIS3OFF              // Block Serial3 from broadcasting (isolate input)
?SMS3,S0,S1            // Serial3 mapping - send to USB + Serial1 only
?SMRS3                 // Remove Serial3 mapping, restore broadcasts
?SMLIST                // Show all mappings
```

### Serial Labeling Examples
```
?SLSS1,Maestro         // Label Serial1 as "Maestro"
?SLSS3,Stealth         // Label Serial3 as "Stealth"
?SLSS5,RC              // Label Serial5 as "RC"
?SLCS3                // Clear Serial3 label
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
- **[Kyber Support](Kyber-Support)** - Kyber and multi-Maestro configuration
- **[Maestro Control](Maestro-Control)** - Direct Maestro control
- **[Serial Monitoring](Serial-Monitoring)** - Advanced serial port routing and monitoring
- **[Broadcast Control](Broadcast-Control)** - Managing broadcast behavior

---

**Navigation:** [Configuration Guide](Configuration-Guide) | [Home](Home) | [Serial Communications →](Serial-Communication)