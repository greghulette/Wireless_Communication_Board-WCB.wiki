# Configuration Guide

Complete guide to configuring your Wireless Communication Board system. This page covers all settings, from basic setup to advanced features.

---

## Table of Contents
- [Configuration Overview](#configuration-overview)
- [Initial Setup](#initial-setup)
- [Network Configuration](#network-configuration)
- [Serial Port Configuration](#serial-port-configuration)
- [Feature Configuration](#feature-configuration)
- [Advanced Settings](#advanced-settings)
- [Configuration Examples](#configuration-examples)
- [Backup & Restore](#backup--restore)
- [Best Practices](#best-practices)

---

## Configuration Overview

### What Gets Configured?

**Essential (Required):**
- Hardware version
- WCB number
- Total WCBs in system
- ESP-NOW password
- MAC address octets

**Optional (Customize as needed):**
- Serial baud rates
- Broadcast settings
- Serial port labels
- Kyber mode
- Maestro routing
- MP3 Trigger
- PWM mappings
- Serial mappings
- ETM settings
- Stored command sequences
- Command delimiters
- [WiFi](WiFi) (firmware 7.0+, off by default)

### Configuration Persistence

All settings are stored in NVS (Non-Volatile Storage) — except stored sequences, which firmware 7.0 keeps in a sequence store of their own (see [Stored Commands](Stored-Commands#storage-architecture)):
- ✅ Survives reboots
- ✅ Survives firmware updates (if not erasing flash)
- ✅ Can be backed up via `?backup`
- ✅ Can be reset with `?ERASE,NVS` (stored sequences included)

### When to Configure

**Initial setup:**
- Set hardware version (REQUIRED!)
- Set WCB identity (REQUIRED!)
- Configure network settings (REQUIRED!)

**After configuration:**
- Reboot to apply changes
- Verify with `?config`

**When needed:**
- Adjust baud rates for new devices
- Enable features (Kyber, PWM, ETM)
- Update stored commands

---

## Initial Setup

### Step 1: Hardware Version (CRITICAL!  SERIAL PORTS OR STATUS LED WILL NOT WORK UNTIL CONFIGURED)

**This MUST be done first!**

Issue one of these commands. Use the command that matches the HW version you have.

```
?HW,1     // Version 1.0 (LilyGo T7)
?HW,21    // Version 2.1
?HW,23    // Version 2.3
?HW,24    // Version 2.4
?HW,31    // Version 3.1
?HW,32    // Version 3.2
```

**Verify:**
```
?config
```

Should show:
```
HW Version: 2.4
```

> **⚠️ CRITICAL:** Nothing will work correctly until hardware version is set!

---

### Step 2: Board Number

**Set WCB number (unique per board):**
```
?WCB,1    // First board
?WCB,2    // Second board
?WCB,3    // Third board
```
Must reboot to take effect

**Set total WCBs in system (same on all boards):**
```
?WCBQ,3   // If you have 3 boards total
```
Must reboot to take effect

**Verify:**
```
?config
```

Should show:
```
Hostname: Wireless Communication Board 1 (W1)
Number of WCBs in the system: 3
```

---

### Step 3: Reboot if not done already

```
?reboot
```

Or press physical reset button.

**Why reboot?**
- Hardware version determines pin assignments
- Board identity affects ESP-NOW setup
- Many settings only apply at boot

---

## Network Configuration

### ESP-NOW Password

**Set same password on all boards:**
```
?EPASS,your_password_here
```

**Requirements:**
- 1-39 characters
- No spaces
- Case sensitive
- Must match on all boards in network

**Examples:**
```
?EPASS,r2d2network
?EPASS,my_secure_pass_2024
?EPASS,123
```

**Security tips:**
- Use complex passwords
- Different passwords for different projects
- Document your password securely

---

### MAC Address Octets

**Set 2nd and 3rd octets (same on all boards in network):**
```
?MAC,2,XX    // 2nd octet (hex: 00-FE)
?MAC,3,YY    // 3rd octet (hex: 00-FE)
```

**Valid values:**
- Hexadecimal: 00-FE (case insensitive)
- Avoid FF (reserved for broadcast)
> 💡 Not sure what a MAC address or octet is? See [ESP-NOW Communication → MAC Address System](ESP-NOW-Communication#mac-address-system) for a full explanation.

**Examples:**
```
?MAC,2,22
?MAC,3,33
?MAC,2,AB
?MAC,3,CD
```

**Why this matters:**
- Isolates your network from other WCB systems at conventions
- Prevents cross-talk between different builders' boards
- MAC format: `02:XX:YY:00:00:ZZ` (XX = 2nd octet, YY = 3rd octet, ZZ = WCB number)

**View your MAC:**
```
?config
```

Shows:
```
ESP-NOW MAC Address: 02:22:33:00:00:01
```

---

### Complete Network Configuration (Chained)

**Single command — change WCB number for each board:**
```
?WCB,1^?WCBQ,3^?EPASS,r2d2network^?MAC,2,22^?MAC,3,33^?reboot
```

The benefit of chaining is you can copy the same line to every serial terminal and only change the WCB number. This ensures passwords and MAC octets are entered identically on every board.

**Verify all boards:**
```
?config
```

**Test communication (from WCB1 to WCB2):**
```
;W2Test
```

If you enable debugging (`?DEBUG,ON`) you will see this being received on WCB2 and sent out all enabled serial ports.

---

## Serial Port Configuration

### Baud Rate Configuration

**Set baud rate for a specific port:**
```
?BAUD,S1,115200    // Serial1
?BAUD,S2,9600      // Serial2
?BAUD,S3,57600     // Serial3
?BAUD,S4,19200     // Serial4
?BAUD,S5,9600      // Serial5
```

**Common baud rates by device:**
```
?BAUD,S1,57600     // Maestro (Pololu protocol)
?BAUD,S1,115200    // Maestro or Kyber (high speed)
?BAUD,S3,9600     // Stealth / HCR controllers
?BAUD,S4,9600      // Standard Arduino devices
```

**Valid baud rates:**
- 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

> **⚠️ Note:** Serial ports 3, 4, and 5 are software serial. Do not exceed 57600 baud on these ports — from 7.0, `?BAUD` refuses 128000 and 256000 there and warns at 115200.

---

### Serial Port Labels

Assign human-readable labels to ports for easier identification in debug output and config listings.

```
?LABEL,S1,Marcduino      // Label S1
?LABEL,S2,MP3 Trigger    // Label S2
?LABEL,S3,Periscope      // Label S3
?LABEL,CLEAR,S1          // Remove S1 label
?LABEL,CLEAR,ALL         // Remove all labels
```

---

### Broadcast Settings

Control which ports participate in broadcast messaging.

> 💡 For a full explanation of how broadcast messaging works, see [Broadcast Communication](Broadcast).

**Broadcast output — commands sent OUT to this port:**
```
?BCAST,OUT,S1,ON     // Enable broadcast output on S1
?BCAST,OUT,S1,OFF    // Disable broadcast output on S1
```

**Broadcast input — commands received FROM this port are rebroadcast:**
```
?BCAST,IN,S3,ON      // Rebroadcast commands received on S3
?BCAST,IN,S3,OFF     // Do not rebroadcast commands from S3
```

**Reset all broadcast settings to defaults:**
```
?BCAST,RESET
```

**When to disable output:**
- Port is dedicated to Maestro or Kyber (set automatically by those commands)
- Device doesn't understand broadcast commands
- Reduce serial traffic/spam

**When to disable input:**
- Port connected to a sensor sending continuous data
- Device output should not be forwarded to the network

**Default:** All ports have broadcast input and output enabled.

---

### Serial Mapping

Route serial input from a specific port to a specific destination instead of broadcasting everywhere.

**Map to local port (string/text mode):**
```
?MAP,SERIAL,S3,S4
```

**Map to local port (raw/binary mode — for binary protocols):**
```
?MAP,SERIAL,S3,R,S4
```

**Map to remote WCB port:**
```
?MAP,SERIAL,S3,W2S1
```

**List all active serial mappings:**
```
?MAP,SERIAL,LIST
```

**Remove a mapping:**
```
?MAP,SERIAL,CLEAR,S3
```

**Clear all serial mappings:**
```
?MAP,SERIAL,CLEAR,ALL
```

---

### View Serial Configuration

```
?config
```

Shows:
```
Serial1 Baud Rate: 115200,  Broadcast: Disabled  [Marcduino]
Serial2 Baud Rate: 9600,    Broadcast: Enabled
Serial3 Baud Rate: 9600,    Broadcast: Enabled   [Periscope]
```

---

## Feature Configuration

### Kyber Configuration

The simplest approach is to configure Kyber and all Maestros in a single command. This also automatically generates copy-paste setup commands for every other WCB in your system.

**Configure Kyber + all Maestros in one command:**
```
?KYBER,LOCAL,S1,M1:W1S2:115200,M2:W2S1:57600,M3:W3S1:57600
```

Where:
- `LOCAL` = Kyber physically connected to this board
- `S1` = the serial port Kyber is connected to on this board
- `Mx:WxSx:baud` = Maestro ID, target WCB and port, baud rate

**Kyber-only commands:**
```
?KYBER,LOCAL      // Kyber connected to this board
?KYBER,REMOTE     // Maestro local, Kyber on another board
?KYBER,CLEAR      // Disable Kyber integration
?KYBER,LIST       // Show current Kyber configuration
```

**Requirements:**
- Reboot required after configuration
- Serial ports used by Kyber are automatically excluded from broadcast

See [Kyber Support](Kyber-Support) for full explanation of LOCAL vs REMOTE modes.

---

### Maestro Configuration

**Configure a single Maestro:**
```
?MAESTRO,M1:W1S1:57600
```

**Configure multiple Maestros in one command:**
```
?MAESTRO,M1:W1S1:57600,M2:W2S1:57600,M3:W3S1:57600
```

Format: `Mx:WxSx:baud` where:
- `Mx` = Maestro ID (1-9)
- `Wx` = WCB number the Maestro is connected to
- `Sx` = Serial port on that WCB
- `baud` = baud rate

**List all configured Maestros:**
```
?MAESTRO,LIST
```

**Clear a specific Maestro by ID:**
```
?MAESTRO,CLEAR,M1
```

**Clear all Maestro configurations:**
```
?MAESTRO,CLEAR,ALL
```

> **Recommended:** If using Kyber, use `?KYBER,LOCAL,Sx,...` to configure Kyber and all Maestros
> together — it automatically generates setup commands for all other WCBs.

See [Maestro Control](Maestro-Control) for detailed setup.

---

### MP3 Trigger Configuration

Connect a SparkFun MP3 Trigger to any available serial port and configure it with a single command. All three parameters are required.

**Configure MP3 Trigger:**
```
?MP3,S<port>:<baud>:V<vol>
```

Where:
- `S<port>` = Serial port the MP3 Trigger is connected to (S1-S5)
- `<baud>` = 9600 or 38400 (either works on any port, S3-S5 included, from firmware 7.0)
- `V<vol>` = Default volume (0 = loudest, 64 = inaudible ceiling)

**Examples:**
```
?MP3,S2:9600:V0           // Serial2, 9600 baud, full volume
?MP3,S1:38400:V15         // Serial1 (hardware), 38400 baud, slightly quieter
```

**Optional — error callback:**
```
?MP3,ONERR,errhandler     // Run stored command on MP3 error
```

**Verify and manage:**
```
?MP3,LIST                 // Show current configuration
?MP3,CLEAR                // Remove configuration and restore port
```

**Notes:**
- The MP3 port is reserved exclusively — it will not participate in broadcast
- Volume is sent before every play command (handles MP3 Trigger boot timing)
- Software serial (S3-S5) takes either rate from firmware 7.0 (earlier firmware limited it to 9600)

See [MP3 Trigger](MP3-Trigger) for full hardware setup, commands, and callback details.

---

### PWM Passthrough Configuration

Distribute RC receiver or Maestro's PWM signals to servo controllers on any WCB Port in the system.

**Map PWM input port to output destinations:**
```
?MAP,PWM,S5,S3              // S5 input → S3 local output
?MAP,PWM,S5,S3,W2S3         // S5 input → local S3 + WCB2 S3
?MAP,PWM,S5,S3,W2S3,W3S3    // S5 input → local + multiple remote outputs
```

**Designate a port as PWM output only (no input):**
```
?MAP,PWM,OUT,S3
```

**List all active PWM mappings:**
```
?MAP,PWM,LIST
```

**Remove a specific mapping:**
```
?MAP,PWM,CLEAR,S5
```

**Clear all PWM mappings:**
```
?MAP,PWM,CLEAR,ALL
```

**Notes:**
- Cannot use Serial1 or Serial2 if Kyber is enabled
- Remote boards are automatically configured when you set up the input mapping

See [PWM Passthrough](PWM-Passthrough) for detailed setup.

---

### Ensured Transmission Mode (ETM)

ETM adds acknowledgment, retry, and heartbeat monitoring to all ESP-NOW communications. When enabled, every command is confirmed as delivered and automatically retried if lost.

> **Important:** All boards must have ETM set to the same state (all ON or all OFF).

**Basic on/off:**
```
?ETM,ON     // Enable ETM (all boards must match)
?ETM,OFF    // Disable ETM
```

**Tuning settings:**
```
?ETM,TIMEOUT,300    // ACK wait time in ms before retry (default: 500)
?ETM,HB,10          // Heartbeat interval in seconds (default: 10)
?ETM,MISS,3         // Missed heartbeats before board marked offline (default: 3)
?ETM,BOOT,2         // Random boot window in seconds (default: 2).  Used to converge faster after bootup.
```

**Packet checksum verification:**
```
?ETM,CHKSM,ON       // Append CRC32 checksum to every ETM packet (default)
?ETM,CHKSM,OFF      // Disable checksum verification
```
> **Important:** All boards must have CHKSM set the same way. A board with CHKSM ON will reject all packets from a board with CHKSM OFF and vice versa. Checksum is ON by default — so is `WCB_Client::setChecksum()` on any third-party device — which means turning it off is a change you make on every board in the network at once. Checksum reduces the maximum command length from 200 to 188 characters.

**Network characterization (run this first!):**
```
?ETM,CHAR           // Measures your network and recommends a timeout value
```
> **Note:** ETM debug is automatically disabled during the characterization test for accurate timing measurements and restored to its previous state when the test completes.

**Recommended setup sequence:**
```
?ETM,ON             // Enable on all boards
?ETM,CHAR           // Run first — note the recommended timeout from output
?ETM,TIMEOUT,xxx    // Set the recommended value
```

See [ETM](ETM) for full details on how ACK/retry and heartbeat monitoring work.

---

## Advanced Settings

### Command Characters

**Change Local Function Identifier** (default: `?`):

If `?` conflicts with commands you send to connected devices, change it.
```
?FUNCCHAR,!    // Change to !
!config        // Now uses ! instead of ?
```

**Change Command Character** (default: `;`):

If `;` conflicts with commands you send to connected devices, change it.
```
?CMDCHAR,+     // Change to +
+S1,Test       // Now uses + instead of ;
```

Try not to use any character that another controller in your droid uses.

---

### Command Delimiter

**Change delimiter** (default: `^`):
```
?DELIM,&                    // Change to &
;S1,A&;S2,B&;S3,C           // Now uses & to chain commands
```

**Valid delimiters:**
- Most printable characters work
- Tested: `& * . - /`
- Avoid `,` — conflicts with stored commands and Maestro config syntax
- Do not use any character that another controller in your droid uses

---

### Debug Mode

**Main debug on/off:**
```
?DEBUG,ON     // Enable all debug output
?DEBUG,OFF    // Disable all debug output
```

**Per-subsystem debug:**
```
?DEBUG,ETM,ON       // ETM packet/ACK/retry detail
?DEBUG,ETM,OFF
?DEBUG,PWM,ON       // PWM passthrough values and routing
?DEBUG,PWM,OFF
?DEBUG,KYBER,ON     // Kyber serial forwarding detail
?DEBUG,KYBER,OFF
```

**What debug shows:**
- Command parsing and routing decisions
- ESP-NOW send/receive with source and target
- ETM ACK, retry, and heartbeat events
- PWM channel values and destinations
- Kyber data forwarding
- Serial traffic and error messages

---

## Configuration Examples

### Example 1: Single Board Setup

**Scenario:** One WCB, Stealth controller on S3

```
?HW,24^?WCB,1^?WCBQ,1^?BAUD,S3,57600^?reboot
```

**Verify:**
```
?config
```

---

### Example 2: Two-Board Network

**Board 1 (Body):**
```
?HW,24^?WCB,1^?WCBQ,2^?EPASS,r2d2network^?MAC,2,22^?MAC,3,33^?reboot
```

**Board 2 (Dome):**
```
?HW,21^?WCB,2^?WCBQ,2^?EPASS,r2d2network^?MAC,2,22^?MAC,3,33^?reboot
```

**Test from WCB1:**
```
;W2,Test
```

---

### Example 3: Kyber Local with Multiple Maestros

**WCB1 — Kyber + all Maestros configured in one command:**
```
?HW,24^?WCB,1^?WCBQ,3^?EPASS,r2d2^?MAC,2,22^?MAC,3,33^?KYBER,LOCAL,S2,M1:W1S1:115200,M2:W2S1:115200,M3:W3S1:57600^?reboot
```

The `?KYBER,LOCAL,S2,...` command will output ready-to-run setup commands for WCB2 and WCB3.

---

### Example 4: PWM Distribution

**Board 1 — RC receiver's PWM Signal plugged into on S5 Rx Pin, distributes to local S3 and WCB2 S3:**
```
?HW,24^?WCB,1^?WCBQ,2^?EPASS,r2d2^?MAC,2,22^?MAC,3,33^?MAP,PWM,S5,S3,W2S3
```

**Board 2 — receives PWM mapping automatically from Board 1's command. if already connected, but since this is setup, it won't be so manually type the MAP,PWM,OUT command**
Only needs basic network config:
```
?HW,21^?WCB,2^?WCBQ,2^?EPASS,r2d2^?MAC,2,22^?MAC,3,33^?MAP,PWM,OUT,S3?reboot
```

---

### Example 5: Multi-Board with ETM

**All three boards — configure network then enable ETM:**

Board 1:
```
?HW,24^?WCB,1^?WCBQ,3^?EPASS,r2d2^?MAC,2,22^?MAC,3,33^?ETM,ON^?reboot
```
Board 2:
```
?HW,21^?WCB,2^?WCBQ,3^?EPASS,r2d2^?MAC,2,22^?MAC,3,33^?ETM,ON^?reboot
```
Board 3:
```
?HW,23^?WCB,3^?WCBQ,3^?EPASS,r2d2^?MAC,2,22^?MAC,3,33^?ETM,ON^?reboot
```

**Then on each board, characterize and enable ETM:**
```
?ETM,CHAR
```
Note the recommended timeout from the output, then:
```
?ETM,TIMEOUT,xxx
```

---

## Backup & Restore

### Creating a Backup

```
?backup
```

This generates a complete restore string with ALL current settings including:
- Hardware version, WCB identity, network settings
- Baud rates and broadcast settings
- Serial and PWM mappings
- Maestro configurations with actual saved baud rates
- ETM settings
- Stored command sequences
- WiFi settings, passwords included (firmware 7.0+) — keep backups private
- CRC32 checksum for integrity verification

Two versions are output:
- **Current delimiter version** — for use on already-configured boards
- **Default `^` delimiter version** — for use on factory reset boards

Copy both and save them somewhere safe with the date and WCB number.

### Restoring Configuration

Paste the backup string directly into the serial monitor. The board processes all commands in sequence. The board reboots automatically at the end.

### Factory Reset

```
?ERASE,NVS
```

Erases ALL NVS settings — and, from firmware 7.0, the stored sequences and WiFi settings — and reboots. Always run `?backup` before doing this.

---

## Best Practices

### Configuration Workflow

**1. Plan first:**
- Assign WCB numbers before you start
- Decide MAC octets (pick something unique)
- List what baud rates each device needs
- Map out which Maestros are on which board

**2. Configure systematically:**
1. Hardware version FIRST — `?HW,x`
2. Reboot — `?reboot`
3. Identity — `?WCB,x` and `?WCBQ,x`
4. Network — `?EPASS,...` and `?MAC,...`
5. Serial ports — `?BAUD,...` and `?LABEL,...`
6. Features — Kyber, Maestro, PWM, ETM
7. Final reboot — `?reboot`
8. Verify — `?config`

**3. Test incrementally:**
- Verify `?config` output before testing
- Test ESP-NOW between boards
- Test serial ports with connected devices
- Test features (Maestro scripts, PWM, Kyber)
- Full system test with all boards

---

### Documentation

Keep a record for each board:
```
Network: R2-D2 Main System
Password: r2d2_secure_2024
MAC Octets: 0x22, 0x33
Total WCBs: 3

WCB1 (Dome):       HW: 2.4   S1: 57600 Maestro   S2: 115200 Kyber   S3: 9600 Stealth
WCB2 (Body):       HW: 2.1   S1: 57600 Maestro   S4: 9600 HCR
WCB3 (Dome Plate): HW: 2.3   S1: 57600 Maestro
```

Run `?backup` on each board and save the output with the documentation.

---

### Troubleshooting Configuration Issues

**Settings not persisting after reboot:**
- Wait for "Saved..." confirmation before rebooting
- Don't power off during a save operation

**Can't communicate between boards:**
- Verify ESP-NOW password matches: `?config` on both boards
- Check MAC octets match on both boards
- Verify WCB numbers are different
- Check that total WCB count (`?WCBQ`) is correct
- Make sure boards are within wireless range

**Features not working:**
- Verify hardware version is set: `?config`
- Check for port conflicts (Kyber/PWM claim specific ports)
- Enable debug: `?DEBUG,ON`
- Check boot messages for errors

**ETM issues:**
- Verify all boards have same ETM state (all ON or all OFF)
- Run `?ETM,CHAR` to check network quality
- Increase timeout if getting retries: `?ETM,TIMEOUT,500`

**Need a fresh start:**
```
?ERASE,NVS
```
Then reconfigure from scratch using your saved backup string.

---

## Quick Reference

### Essential Commands

```
?config                  // View all settings
?backup                  // Generate backup/restore string
?HW,x                    // Set hardware version
?WCB,x                   // Set board number
?WCBQ,x                  // Set total boards
?EPASS,xxx               // Set ESP-NOW password
?MAC,2,xx                // Set MAC octet 2
?MAC,3,xx                // Set MAC octet 3
?BAUD,Sx,rate            // Set serial baud rate
?LABEL,Sx,text           // Set port label
?BCAST,OUT,Sx,ON/OFF     // Enable/disable broadcast output
?BCAST,IN,Sx,ON/OFF      // Enable/disable broadcast input
?DEBUG,ON/OFF            // Enable/disable debug
?ETM,ON/OFF              // Enable/disable ETM
?reboot                  // Reboot board
?ERASE,NVS               // Factory reset (irreversible!)
??                       // Built-in help menu
?COMMAND?                // Help for a specific command
```

### Configuration Order

1. ✅ `?HW,x`              — Hardware version (REQUIRED FIRST!)
2. ✅ `?reboot`             — Reboot to apply pin map
3. ✅ `?WCB,x`              — Board number (unique per board)
4. ✅ `?WCBQ,x`             — Total boards in system (same on all)
5. ✅ `?EPASS,xxx`          — ESP-NOW password (same on all)
6. ✅ `?MAC,2,xx`           — MAC octet 2 (same on all)
7. ✅ `?MAC,3,xx`           — MAC octet 3 (same on all)
8. ⬜ `?BAUD,Sx,rate`       — Baud rates for connected devices
9. ⬜ `?LABEL,Sx,text`      — Human-readable port labels
10. ⬜ `?KYBER,...`          — Kyber + Maestro config (if used)
11. ⬜ `?MP3,S<port>:<baud>:V<vol>` — MP3 Trigger config (if used)
12. ⬜ `?MAP,PWM,...`        — PWM passthrough (if used)
13. ⬜ `?MAP,SERIAL,...`     — Serial routing (if used)
14. ⬜ `?ETM,CHAR` + `?ETM,ON` — ETM (if used)
15. ✅ `?reboot`             — Final reboot
16. ✅ `?config`             — Verify everything looks correct

---

## Legacy Commands

The following older command formats are still supported but the comma-separated formats shown above are preferred for new configurations.

| Legacy | Current Equivalent | Example |
|--------|-------------------|---------|
| `?HWx` | `?HW,x` | `?HW31` |
| `?WCBx` | `?WCB,x` | `?WCB2` |
| `?WCBQx` | `?WCBQ,x` | `?WCBQ3` |
| `?M2xx` | `?MAC,2,xx` | `?M2AB` |
| `?M3xx` | `?MAC,3,xx` | `?M3CD` |
| `?EPASSpassword` | `?EPASS,password` | `?EPASSr2d2network` |
| `?Dx` | `?DELIM,x` | `?D^` |
| `?LFx` | `?FUNCCHAR,x` | `?LF!` |
| `?CCx` | `?CMDCHAR,x` | `?CC+` |
| `?BAUDSx,rate` | `?BAUD,Sx,rate` | `?BAUDS1,57600` |
| `?SLSx,label` | `?LABEL,Sx,label` | `?SLS1,Marcduino` |
| `?SLCx` | `?LABEL,CLEAR,Sx` | `?SLC3` |
| `?STATSRESET` | `?STATS,RESET` | — |
| `?WCB_ERASE` | `?ERASE,NVS` | — |

---

## Related Topics

- **[Getting Started](Getting-Started)** - Initial setup guide
- **[Command Reference](Command-Reference)** - All commands
- **[Serial Communication](Serial-Communication)** - Serial port details
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Network setup
- **[ETM](ETM)** - Ensured Transmission Mode
- **[Kyber Support](Kyber-Support)** - Kyber configuration
- **[PWM Passthrough](PWM-Passthrough)** - PWM setup
- **[Maestro Control](Maestro-Control)** - Maestro configuration
- **[WDP — Wireless Discovery](WDP-Discovery)** - Auto-join and self-configuring boards
- **[Config Tool](Config-Tool#import--export)** - Configuration backup, export and restore
- **[Troubleshooting](Troubleshooting)** - Fixing issues

---

**Navigation:** [← Getting Started](Getting-Started) | [Home](Home) | [Command Reference →](Command-Reference)