# Command Reference

Complete reference for all WCB commands. Commands are organized into two categories: **Local Function Commands** (board configuration) and **Command Character Commands** (data transfer and execution).

---

## Table of Contents
- [Local Function Commands (?COMMANDS)](#local-function-commands)
  - [Configuration & Status](#configuration--status)
  - [Debug & Monitoring](#debug--monitoring)
  - [Board Identity](#board-identity)
  - [Network Configuration](#network-configuration)
  - [Serial Port Configuration](#serial-port-configuration)
  - [Serial Port Mapping](#serial-port-mapping)
  - [PWM Passthrough](#pwm-passthrough)
  - [Stored Command Sequences](#stored-command-sequences)
  - [Variables (?VAR)](#variables-var)
  - [Kyber Integration](#kyber-integration)
  - [Maestro Support](#maestro-support)
  - [MP3 Trigger](#mp3-trigger)
  - [DFPlayer Mini](#dfplayer-mini)
  - [HCR Vocalizer (?HCR)](#hcr-vocalizer-hcr)
  - [WLED Lighting (?WLED)](#wled-lighting-wled)
  - [ETM — Ensured Transmission Mode](#etm--ensured-transmission-mode)
  - [WDP — Wireless Discovery (?WDP)](#wdp--wireless-discovery-wdp)
  - [Channel Sync (?CHSYNC / ?REGION)](#channel-sync-chsync--region)
  - [OTA Firmware Updates](#ota-firmware-updates)
  - [Remote Terminal (?RTERM)](#remote-terminal-rterm)
  - [Mesh Management (?MGMT)](#mesh-management-mgmt)
  - [WiFi (?WIFI)](#wifi-wifi)
  - [System Characters](#system-characters)
  - [Checksum Verification](#chk--checksum-verification)
- [Command Character Commands (;COMMANDS)](#command-character-commands)
  - [Serial Communication](#serial-communication)
  - [WCB-to-WCB Communication](#wcb-to-wcb-communication)
  - [Stored Command Recall](#stored-command-recall)
  - [Variables & Conditionals (;V / IF)](#variables--conditionals-v--if)
  - [Timer Commands](#timer-commands)
  - [Maestro Control](#maestro-control)
  - [MP3 Audio Commands](#mp3-audio-commands)
  - [DFPlayer Commands](#dfplayer-commands)
  - [HCR Vocalizer (;H)](#hcr-vocalizer-h)
  - [WLED Lighting (;L)](#wled-lighting-l)
- [Quick Reference](#quick-reference)
- [Common Combinations](#common-combinations)
- [Command Syntax Rules](#command-syntax-rules)
- [Legacy Commands](#legacy-commands)

> 💡 Looking for a specific command? Use your browser's **Find** (Ctrl+F / Cmd+F) to search this page.

---

## Local Function Commands

These commands configure the WCB itself. They start with `?` (configurable).

### Configuration & Status

| Command | Description | Example |
|---------|-------------|---------|
| `?CONFIG` | Display all current settings | `?CONFIG` |
| `?REBOOT` | Reboot the WCB | `?REBOOT` |
| `?ERASE,NVS` | Factory reset - erase all settings | `?ERASE,NVS` |
| `?BACKUP` | Display backup/restore command string | `?BACKUP` |
| `?NVS` | Show how full the settings storage (NVS) is, by namespace, and the sequence store's use (read-only, 7.0) | `?NVS` |
| `??` | Show help menu | `??` |
| `?COMMAND?` | Show detailed help for a specific command | `?BAUD?` |

### Debug & Monitoring

| Command | Description | Example |
|---------|-------------|---------|
| `?DEBUG,ON` | Enable debug output | `?DEBUG,ON` |
| `?DEBUG,OFF` | Disable debug output | `?DEBUG,OFF` |
| `?DEBUG,ETM,ON` | Enable ETM packet debug | `?DEBUG,ETM,ON` |
| `?DEBUG,ETM,OFF` | Disable ETM packet debug | `?DEBUG,ETM,OFF` |
| `?DEBUG,PWM,ON` | Enable PWM passthrough debug | `?DEBUG,PWM,ON` |
| `?DEBUG,PWM,OFF` | Disable PWM passthrough debug | `?DEBUG,PWM,OFF` |
| `?DEBUG,KYBER,ON` | Enable Kyber serial debug | `?DEBUG,KYBER,ON` |
| `?DEBUG,KYBER,OFF` | Disable Kyber serial debug | `?DEBUG,KYBER,OFF` |
| `?DEBUG,MAESTRO,ON` | Enable Maestro/Pololu serial debug (the same switch as `KYBER`) | `?DEBUG,MAESTRO,ON` |
| `?DEBUG,MAESTRO,OFF` | Disable Maestro serial debug | `?DEBUG,MAESTRO,OFF` |
| `?DEBUG,HCR,ON` | Enable HCR debug: status polls sent and every frame the HCR answers | `?DEBUG,HCR,ON` |
| `?DEBUG,HCR,OFF` | Disable HCR debug | `?DEBUG,HCR,OFF` |
| `?DEBUG,MGMT,ON` | Enable mesh management debug: config pulls/pushes, relays, statistics reports, remote-terminal renewals | `?DEBUG,MGMT,ON` |
| `?DEBUG,MGMT,OFF` | Disable mesh management debug | `?DEBUG,MGMT,OFF` |
| `?DEBUG,RAW,ON` | Enable raw serial byte debug | `?DEBUG,RAW,ON` |
| `?DEBUG,RAW,OFF` | Disable raw serial byte debug | `?DEBUG,RAW,OFF` |
| `?STATS` | Show ESP-NOW transmission statistics when ETM enabled, plus any rows other nodes have reported | `?STATS` |
| `?STATS,RESET` | Reset all statistics counters, including reported rows | `?STATS,RESET` |
| `?STATS,RPT,…` | Store a report of **another node's own** counters — sent by that node, not usually typed. Fields: `<from>,<sent>,<ackd>,<retries>,<failed>,<unguaranteed>,<bcast>,<recv>`. RAM-only; see [ETM](ETM.md#collecting-statistics-from-other-nodes) | `?STATS,RPT,20,412,408,11,3,0,96,530` |

> **📝 Debug settings are not saved to NVS** — they reset on reboot.

> **📝 Management chatter lives under `MGMT` (7.0).** Other boards' `?STATS,RPT` reports and the Config Tool's remote-terminal renewals print under `?DEBUG,MGMT,ON`, so `?DEBUG,ON` shows only the commands you're debugging. See [Debug Mode](Debug-Mode).

> **⚠️ `?DEBUG,FAULT,…`, `?DEBUG,PULLFAULT,…`, `?DEBUG,PULLPART,…`, `?DEBUG,RESULTPART,…`, `?DEBUG,ONEREPLY,…` and `?DEBUG,SEQNVS` are test switches** that force failure paths, or the way older firmware answers, for firmware testing. Leave them alone on a droid; `?DEBUG?` lists them.



### Board Identity

| Command | Description | Example |
|---------|-------------|---------|
| `?WCB,x` | Set WCB number (1-20) | `?WCB,2` |
| `?WCBQ,x` | Set total WCBs in system (1-20) | `?WCBQ,3` |
| `?HW,x` | Set hardware version | `?HW,24` |
| `?LED,PIN,<gpio>` | Override the NeoPixel status LED GPIO (0–48) | `?LED,PIN,38` |
| `?LED,PIN` | Report the current LED pin | `?LED,PIN` |

**Valid HW Versions:** `1` (v1.0), `21` (v2.1), `23` (v2.3), `24` (v2.4), `31` (v3.1), `32` (v3.2)

> **💡 `?LED,PIN`** is mainly for DIY ESP32-S3 boards (HW 3.1/3.2) whose onboard LED isn't on the default pin. The NeoPixel reinitializes immediately and the pin persists in NVS; the default otherwise follows `?HW,x`.

> **⚠️ `?LED,PIN` refuses a pin that would lock the board out (7.0)** — one wired to the flash or PSRAM, the USB console's UART, the ESP32-S3's USB pins (19/20), a pin the chip can't drive, or one a serial port or PWM output is using — with `GPIO<n> cannot carry the LED on this board: <why>. Nothing changed.` Bare `?LED,PIN` lists the pins it refuses on that board. A refused pin saved by older firmware is ignored at boot.

> **📝 `?WCBQ` is a floor, not a ceiling.** With [WDP](WDP-Discovery) auto-join enabled (the default), boards heard on the mesh join beyond this number automatically.

### Network Configuration

| Command | Description | Example |
|---------|-------------|---------|
| `?EPASS,password` | Set ESP-NOW password | `?EPASS,secure123` |
| `?MAC,2,xx` | Set 2nd MAC octet (hex) | `?MAC,2,22` |
| `?MAC,3,xx` | Set 3rd MAC octet (hex) | `?MAC,3,33` |
| `?WCBCH,x` | Set the ESP-NOW mesh channel (1–11, default 1; 12–13 under a `?REGION` that allows them). Applies at the next reboot; every board must match | `?WCBCH,6` |

> **⚠️ Important:** All WCBs in the same network must have matching EPASS, MAC,2, and MAC,3 values — and the same mesh channel (`?WCBCH`) and region (`?REGION`)!

> **💡 Moving a running mesh?** `?CHSYNC,MOVE,<ch>` on one board takes every board with [channel sync](Channel-Sync) along, no reboot needed. See [Channel Sync](#channel-sync-chsync--region).

> 💡 Not sure what a MAC address or octet is? See [ESP-NOW Communication → MAC Address System](ESP-NOW-Communication#mac-address-system) for a full explanation.

### Serial Port Configuration

| Command | Description | Example |
|---------|-------------|---------|
| `?BAUD,Sx,rate` | Set baud rate for Serial x | `?BAUD,S1,115200` |
| `?BCAST,OUT,Sx,ON/OFF` | Enable/disable broadcast output to Serial x | `?BCAST,OUT,S3,OFF` |
| `?BCAST,IN,Sx,ON/OFF` | Enable/disable broadcast input from Serial x | `?BCAST,IN,S3,OFF` |
| `?BCAST,OUT,S0,ON/OFF` | Echo broadcasts to **S0 / USB** (opt-in, default OFF) | `?BCAST,OUT,S0,ON` |
| `?BCAST,RESET` | Reset all broadcast settings to defaults | `?BCAST,RESET` |
| `?LABEL,Sx,text` | Set label for Serial x | `?LABEL,S3,Stealth` |
| `?LABEL,CLEAR,Sx` | Clear label for Serial x | `?LABEL,CLEAR,S3` |
| `?LABEL,CLEAR,ALL` | Clear all port labels | `?LABEL,CLEAR,ALL` |

> 💡 For a full explanation of how broadcast messaging works, see [Broadcast Communication](Broadcast).

**Broadcast Control:**
- **Output (BCAST,OUT):** Controls whether a port receives broadcast data from other ports
- **Input (BCAST,IN):** Controls whether a port's received data triggers broadcasts to others
- When both are enabled (default), port fully participates in the broadcast system
- Disable output to prevent a port from receiving broadcast data
- Disable input to prevent a port's data from being broadcast to others

**S0 / USB echo:** `S0` is the USB serial console, not one of the five hardware ports.
Turning it on echoes broadcast traffic to USB so you can watch it in a terminal —
**including broadcasts that arrived on S0 itself**, so you see your own typed broadcast
come back. It's **off by default** (it would otherwise clutter normal console output),
persists in NVS, and is included in `?backup`.

**Valid Baud Rates:** 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

> **📝 S3–S5 are software serial.** They receive exactly up to 57600. `?BAUD` accepts 115200 on them with a warning (output is fine, input isn't reliable) and refuses 128000 and 256000 (7.0).

**Example label from boot message:**
```
Serial5 Baud Rate: 9600, Broadcast Input: Enabled, Broadcast Output: Enabled (Stealth)
```

**Examples:**
```
?BAUD,S1,115200            // Set Serial1 to 115200 baud
?BCAST,OUT,S3,ON           // Enable Serial3 broadcast output
?BCAST,IN,S3,OFF           // Disable Serial3 broadcast input
?BCAST,RESET               // Reset all broadcast settings to defaults
?LABEL,S3,Stealth          // Label Serial3 as "Stealth"
?LABEL,CLEAR,S3            // Clear Serial3 label
?LABEL,CLEAR,ALL           // Clear all labels
```

### Serial Port Mapping

| Command | Description | Example |
|---------|-------------|---------|
| `?MAP,SERIAL,Sx,dest` | Map Serial x input to specific outputs (string mode) | `?MAP,SERIAL,S3,S1,W2S4` |
| `?MAP,SERIAL,Sx,R,dest` | Map Serial x input in raw/binary mode | `?MAP,SERIAL,S3,R,W1S5` |
| `?MAP,SERIAL,LIST` | List all serial mappings | `?MAP,SERIAL,LIST` |
| `?MAP,SERIAL,CLEAR,Sx` | Remove mapping for Serial x | `?MAP,SERIAL,CLEAR,S3` |
| `?MAP,SERIAL,CLEAR,ALL` | Remove all serial mappings | `?MAP,SERIAL,CLEAR,ALL` |
| `?MAP,CLEAR,ALL` | Remove ALL serial and PWM mappings | `?MAP,CLEAR,ALL` |

**Destination Format:**
- `Sx` — Local serial port (0=USB, 1-5=Serial ports)
- `WxSy` — Remote WCB x, Serial y

**Behavior:**
- When a serial mapping is active, it REPLACES normal broadcast behavior for that port
- Input blocking is automatically enabled for mapped ports
- Data from mapped port ONLY goes to specified destinations
- Other ports continue normal broadcast operation
- A mapping can't read a port an HCR, MP3 Trigger, DFPlayer or PWM is using, and those refuse a port a mapping reads — each refuses the other's port (7.0)

**Examples:**
```
?MAP,SERIAL,S3,S0,S1             // Serial3 → Local USB + Serial1 only
?MAP,SERIAL,S3,S0,W2S4           // Serial3 → Local USB + WCB2 Serial4
?MAP,SERIAL,S4,W1S1,W2S1,W3S1   // Serial4 → Serial1 on WCB1, WCB2, WCB3
?MAP,SERIAL,LIST                 // Show all mappings
?MAP,SERIAL,CLEAR,S3             // Remove Serial3 mapping
```

**Raw Mode Behavior:**
- Reads bytes immediately with no terminator waiting
- Writes exact bytes received with no `\r` appended
- Automatically disables broadcast input/output on mapped ports
- Uses dedicated FreeRTOS task for low-latency forwarding (<10ms)
- Bypasses normal string processing completely

**Examples:**
```
?MAP,SERIAL,S3,R,S5              // Serial3 raw → Serial5 (local)
?MAP,SERIAL,S3,R,W1S5            // Serial3 raw → WCB1 Serial5 (remote)
?MAP,SERIAL,S3,R,S1,W2S4        // Serial3 raw → Serial1 + WCB2 Serial4
```

**Comparison: Normal vs Raw Mapping:**

| Mapping Type | Command | Input Processing | Output Processing |
|--------------|---------|------------------|-------------------|
| Normal | `?MAP,SERIAL,S3,S5` | Wait for `\r` or `\n` | Append `\r` to output |
| Raw | `?MAP,SERIAL,S3,R,S5` | Read immediately | Write exact bytes (no `\r`) |

### PWM Passthrough

| Command | Description | Example |
|---------|-------------|---------|
| `?MAP,PWM,Sx,dest` | Map PWM input port x to outputs | `?MAP,PWM,S5,S3,W2S3` |
| `?MAP,PWM,OUT,Sx` | Designate port x as PWM output only | `?MAP,PWM,OUT,S3` |
| `?MAP,PWM,LIST` | List all PWM mappings | `?MAP,PWM,LIST` |
| `?MAP,PWM,CLEAR,Sx` | Remove PWM mapping for port x | `?MAP,PWM,CLEAR,S5` |
| `?MAP,PWM,CLEAR,ALL` | Remove all PWM mappings | `?MAP,PWM,CLEAR,ALL` |

> **📝 PWM can't use the Kyber's own port** (Kyber LOCAL) **or S1 on a Maestro REMOTE board**, nor a port a device or a serial mapping is using. The other hardware port of a Kyber LOCAL board is free for PWM (7.0).

**Examples:**
```
?MAP,PWM,S5,S3               // Map PWM Serial5 → Serial3
?MAP,PWM,S5,S3,W2S3          // Local + remote output
?MAP,PWM,OUT,S3              // Designate Serial3 as PWM output only
?MAP,PWM,LIST                // View mappings
?MAP,PWM,CLEAR,S5            // Remove mapping
```

### Stored Command Sequences

| Command | Description | Example |
|---------|-------------|---------|
| `?SEQ,SAVE,key,value` | Save a named command sequence | `?SEQ,SAVE,wave,;M11` |
| `?SEQ,LIST` | List all saved sequences and contents | `?SEQ,LIST` |
| `?SEQ,NAMES` | Every sequence's name on one line, for tools: `[MGMT:SEQ,<n>]<hash>,<count>,<name>,…` | `?SEQ,NAMES` |
| `?SEQ,GET,key` | One sequence on one line, for tools: `[MGMT:SEQVAL,<n>]<key>,OK,<value>` (or `NOTFOUND`) | `?SEQ,GET,wave` |
| `?SEQ,CLEAR,key` | Delete a stored sequence by name | `?SEQ,CLEAR,wave` |
| `?SEQ,CLEAR,ALL` | Delete all stored sequences | `?SEQ,CLEAR,ALL` |

**Examples:**
```
?SEQ,SAVE,wave,;M11                        // Simple stored command
?SEQ,SAVE,seq,;M11^;T2000^;S1:PS1         // With timer
?SEQ,SAVE,test,;S1:PS1^***Frame1^;S1:PS2  // With comment
?SEQ,LIST                                  // Show all stored sequences
?SEQ,CLEAR,wave                            // Delete "wave"
?SEQ,CLEAR,ALL                             // Delete everything
```

**Limits:** keys up to 15 characters, each sequence up to 3,999 characters, and 32 KB of sequences in all — 120 KB and up to 1,000 sequences on a board with the [8 MB store](Stored-Commands#the-8-mb-store) (7.2.1+). `?NVS` shows how full the store is, and `?VERSION` which store the board has. Sequences nest up to 8 deep and may call the same sub-sequence repeatedly, but a sequence that calls itself (directly or through others) is refused. See [Stored Commands](Stored-Commands).

> **💡 Build one on a timeline:** the Config Tool's **[Sequence Builder](Sequence-Builder)** writes the `;T` delays for you.

### Variables (?VAR)

Persistent named integer variables (firmware 6.1.0+). See
**[Variables & Conditional Execution](Variables-and-Conditionals)** for the full
guide, including the `;V` runtime command and the `IF` conditional.

| Command | Description | Example |
|---------|-------------|---------|
| `?VAR,LIST` | List all variables and values | `?VAR,LIST` |
| `?VAR,SET,name,value` | Create / update a variable (absolute) | `?VAR,SET,mode,2` |
| `?VAR,GET,name` | Show one variable | `?VAR,GET,mode` |
| `?VAR,CLEAR,name` | Delete one variable | `?VAR,CLEAR,mode` |
| `?VAR,CLEAR,ALL` | Delete all variables | `?VAR,CLEAR,ALL` |

Names are 1–15 chars (`A–Z a–z 0–9 _`, case-sensitive), up to 100 per board.
Variables persist in NVS and are included in `?backup`.

### Kyber Integration

| Command | Description | Example |
|---------|-------------|---------|
| `?KYBER,LOCAL,Sx,Mx:WxSy:baud,...` | Configure Kyber Local with port and Maestro targets | `?KYBER,LOCAL,S2,M1:W2S1:115200` |
| `?KYBER,REMOTE` | Enable raw Pololu packet forwarding | `?KYBER,REMOTE` |
| `?KYBER,LIST` | Display Kyber config and copy-paste setup commands | `?KYBER,LIST` |
| `?KYBER,CLEAR` | Clear all Kyber settings and restore affected ports | `?KYBER,CLEAR` |

**KYBER,LOCAL Parameters:**
- `Sx` = Serial port Kyber's Maestro output is connected to — **S1 or S2 only** (S3–S5 are software serial and can't receive the Kyber's 115200, so 7.0 refuses them)
- `Mx:WxSy:baud` = Maestro ID, target WCB, target serial port, baud rate
- Multiple Maestros defined with commas: `M1:W2S1:115200,M2:W2S2:115200`

**What KYBER,LOCAL does automatically:**
- Sets Kyber port to 115200 baud, disables broadcast
- Sets each Maestro port, if configured localy, to specified baud, disables broadcast
- Prints copy-paste setup commands for all other WCBs

**Port rules (7.0):**
- Kyber LOCAL takes **only its own port**. The other hardware port stays an ordinary port — usable for a Maestro, a device or PWM.
- `?KYBER,LOCAL` refuses a port a device, PWM or a local Maestro already uses, and the Kyber port can't also host a local Maestro.
- Moving the Kyber to the other port, `?MAESTRO,REMOTE` and `?KYBER,CLEAR` each give the old Kyber port back (9600 baud, broadcasts in and out on) — unless a Maestro or another device is configured there.


**KYBER,REMOTE notes:**
- Only needed on WCBs hosting Maestro ID 1 or 2
- Maestros with ID 3+ are controlled via `;M` commands only — no `?KYBER,REMOTE` needed

**Examples:**
```
?KYBER,LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600
?KYBER,REMOTE
?KYBER,LIST
?KYBER,CLEAR
```

### Maestro Support

| Command | Description | Example |
|---------|-------------|---------|
| `?MAESTRO,Sx,Mx:WxSy:baud,...` | Configure Maestro routing table | `?MAESTRO,LOCAL,S1,M1:W2S1:115200` |
| `?MAESTRO,LIST` | Display current Maestro configuration | `?MAESTRO,LIST` |
| `?MAESTRO,CLEAR,Mx` | Remove a single Maestro by ID | `?MAESTRO,CLEAR,M1` |
| `?MAESTRO,CLEAR,ALL` | Clear all Maestro configuration | `?MAESTRO,CLEAR,ALL` |
| `?MAESTRO,ENABLE` | Set Serial1 to 57600 for quick Maestro testing | `?MAESTRO,ENABLE` |
| `?MAESTRO,DISABLE` | Restore Serial1 baud rate | `?MAESTRO,DISABLE` |

**MAESTRO Parameters:**
- `Mx` = Maestro ID (1-9)
- `WxSy` = WCB number and serial port where Maestro is physically connected
- `baud` = Baud rate for that serial port

**What MAESTRO does automatically:**
- Sets each Maestro's serial port to the specified baud rate
- Disables broadcast input and output on all Maestro ports
- Saves configuration to NVS

**Important:** Run `?MAESTRO,...` on **every WCB** in the system so all boards know the full routing table.

**Examples:**
```
?MAESTRO,S1,M1:W2S1:115200                           // Single Maestro
?MAESTRO,S1,M1:W2S1:115200,M2:W2S2:115200            // Two Maestros, same WCB
?MAESTRO,S1,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600  // Three Maestros
?MAESTRO,LIST                                               // Show current config
?MAESTRO,CLEAR,M2                                            // Remove Maestro 2
?MAESTRO,CLEAR,ALL                                          // Clear all
```

### ETM — Ensured Transmission Mode

| Command | Description | Example |
|---------|-------------|---------|
| `?ETM,ON` | Enable ETM | `?ETM,ON` |
| `?ETM,OFF` | Disable ETM | `?ETM,OFF` |
| `?ETM,TIMEOUT,ms` | ACK wait time before retry (default: 500ms) | `?ETM,TIMEOUT,300` |
| `?ETM,HB,sec` | Heartbeat interval in seconds (default: 10) | `?ETM,HB,10` |
| `?ETM,MISS,count` | Missed heartbeats before board marked offline (default: 5) | `?ETM,MISS,5` |
| `?ETM,BOOT,sec` | Random boot heartbeat window in seconds (default: 2) | `?ETM,BOOT,2` |
| `?ETM,COUNT,n` | Characterization message count per phase (10-200, default: 20) | `?ETM,COUNT,50` |
| `?ETM,DELAY,ms` | Characterization inter-message delay (default: 100ms) | `?ETM,DELAY,50` |
| `?ETM,CHKSM,ON` | Enable CRC32 checksum on ETM packets (default: **ON**) | `?ETM,CHKSM,ON` |
| `?ETM,CHKSM,OFF` | Disable CRC32 checksum verification | `?ETM,CHKSM,OFF` |
| `?ETM,CHAR` | Run network characterization test | `?ETM,CHAR` |

> **⚠️ Note:** ETM must be enabled (`?ETM,ON`) before running `?ETM,CHAR`. All boards in the network must have matching ETM on/off settings.

> **⚠️ Note:** `?ETM,CHKSM` must match across all boards — a board with CHKSM ON will reject all packets from a board with CHKSM OFF. Enabling checksum reduces maximum command length from 199 to 187 characters.

> **ℹ️ Note:** ETM debug is automatically disabled during `?ETM,CHAR` for accurate timing measurements and restored when the test completes.

**Examples:**
```
?ETM,ON                    // Enable ETM
?ETM,TIMEOUT,300           // Set ACK timeout to 300ms
?ETM,HB,15                 // Heartbeat every 15 seconds
?ETM,MISS,5                // Mark offline after 5 missed heartbeats
?ETM,COUNT,50              // 50 messages per characterization phase
?ETM,CHAR                  // Run characterization test
?ETM,OFF                   // Disable ETM
?ETM,CHKSM,ON              // Enable packet checksum verification
```

### WDP — Wireless Discovery (?WDP)

Boards advertise who they are and what they host; every board builds a live picture
of the mesh. Drives auto-join, controller adoption, remote Maestro/WLED proxies, and
remote-PWM self-config. **Enabled by default. Requires ETM.**
Full guide: **[WDP — Wireless Discovery](WDP-Discovery)**.

| Command | Description | Example |
|---------|-------------|---------|
| `?WDP` / `?WDP,LIST` | Neighbor table — all boards + client devices | `?WDP,LIST` |
| `?WDP,<n>` | Detail for one neighbor (caps, ports, Maestros, and a WCB's capability `Tags`) | `?WDP,3` |
| `?WDP,STATUS` | One-line status: enabled, auto-join, neighbors, peers | `?WDP,STATUS` |
| `?WDP,DUMP` | Machine-readable dump (used by the Config Tool), each board's capability tags included | `?WDP,DUMP` |
| `?WDP,DA` | Serial-attached (`@WDP1`) devices per port | `?WDP,DA` |
| `?WDP,DA,FORGET,S<n>` | Forget every saved device on port `S<n>` | `?WDP,DA,FORGET,S3` |
| `?WDP,DA,FORGET,S<n>,<type>` | Forget one saved device (type as listed, any case) | `?WDP,DA,FORGET,S3,Flthy HP Controller` |
| `?WDP,DA,CLEAR` | Forget every saved device | `?WDP,DA,CLEAR` |
| `?WDP,POLL` | Advertise now + ask every board to re-advertise | `?WDP,POLL` |
| `?WDP,ON` / `?WDP,OFF` | Enable/disable WDP (persisted; default ON) | `?WDP,OFF` |
| `?WDP,AUTOJOIN` | Show auto-join state | `?WDP,AUTOJOIN` |
| `?WDP,AUTOJOIN,ON` / `,OFF` | Learn heard boards as peers (persisted; default ON) | `?WDP,AUTOJOIN,OFF` |
| `?WDP,ADD,<id>` | Manually add WCB `<id>` as a persisted peer | `?WDP,ADD,7` |
| `?WDP,FORGET,<id>` | Drop one learned peer (frees its slot + NVS) | `?WDP,FORGET,7` |
| `?WDP,CLEAR` | Drop **all** learned peers + wipe the neighbor table | `?WDP,CLEAR` |
| `?PEERSLIVE` | Read-only live membership count | `?PEERSLIVE` |

> **⚠️ `?WCBQ` is now a floor, not a ceiling.** With auto-join on, boards heard on the
> mesh join beyond it and are remembered across reboots. Learned peers are permanent —
> they never age out, so removal is deliberate (`?WDP,FORGET` / `?WDP,CLEAR`).

> **⚠️ WDP rides ETM.** With `?ETM,OFF` there are no adverts and no discovery.

### Channel Sync (?CHSYNC / ?REGION)

Keeps the whole mesh on one radio channel: the board that leads moves everyone with it,
and a leader that misses a board it knows searches the other channels and brings it back.
**On by default. Requires ETM and WDP.** Full guide: **[Channel Sync](Channel-Sync)**.

| Command | Description | Example |
|---------|-------------|---------|
| `?CHSYNC` | Status: channel and region, this board's rank, the leader, members heard and missing, the search schedule | `?CHSYNC` |
| `?CHSYNC,ON` / `?CHSYNC,OFF` | Take part or not (saved, takes effect at once; default ON) | `?CHSYNC,OFF` |
| `?CHSYNC,SEARCH` | Search the other channels once (only on the group's leader) | `?CHSYNC,SEARCH` |
| `?CHSYNC,MOVE,<ch>` | Move the whole mesh to channel `<ch>` | `?CHSYNC,MOVE,6` |
| `?REGION` | Show the WiFi region and the channels it allows | `?REGION` |
| `?REGION,<cc>` | Save a region (`01` = world-safe, channels 1–11, the default; or a country code). Applies at the next boot | `?REGION,DE` |

> **⚠️ Channels 12–13 need a region that allows them, on every board** — and whether they're
> legal is your call: legal in Europe and most of the world; WiFi devices in the US are
> limited to 1–11. See [Channel Sync → Region](Channel-Sync#region-channels-12-and-13).

> **📝 A board with WiFi up moves by restarting;** any other switches live. `?CHSYNC,MOVE` is
> refused while a board joined to a network is heard — move the network, and the mesh follows.

### OTA Firmware Updates

Update firmware over USB serial or wirelessly through a relay board — no BOOT button,
no reset, and brick-safe by construction. **These are driven by the [Config Tool](Config-Tool)'s
⬆ OTA button**; the raw commands are listed for troubleshooting and custom host tools.
Full guide: **[OTA Updates](OTA-Updates)**.

**Over USB serial (`?OTALOCAL,*`):**

| Command | Description | Example |
|---------|-------------|---------|
| `?OTALOCAL,STATUS` | Print partitions, running version, session state | `?OTALOCAL,STATUS` |
| `?OTALOCAL,BAUD,<baud>` | Raise/restore the transfer rate (230400/460800/921600/1000000, or 115200) | `?OTALOCAL,BAUD,921600` |
| `?OTALOCAL,BEGIN,<size>,<family>` | Start a session (`family`: 0 = ESP32, 1 = ESP32-S3) | `?OTALOCAL,BEGIN,1048576,1` |
| `?OTALOCAL,DATA,<offset>,<base64>` | One in-order chunk (≤1024 bytes decoded) | — |
| `?OTALOCAL,END` | Verify, switch boot slot, reboot | `?OTALOCAL,END` |
| `?OTALOCAL,ABORT` | Tear down; boot slot unchanged | `?OTALOCAL,ABORT` |

**Over the mesh (`?OTA,*`)** — issued to a USB-connected **relay** board, which forwards
to the target: `?OTA,<SUB>,<target>,<session>,…` with `SUB` = `BEGIN` / `DATA` / `END` / `ABORT`.

> **⚠️ Requires the `min_spiffs` partition scheme** (two app slots). A board on a
> single-app table has no inactive slot and rejects the update at `BEGIN`.

> **💡 `?OTALOCAL,STATUS` is the one worth typing by hand** — it reports which slot is
> running, which is available, and whether a session is stuck, without starting anything.

### Remote Terminal (?RTERM)

Mirror a board's USB serial output over ESP-NOW to a USB-connected relay board, so you
can read a buried board's output without reaching it. The [Config Tool](Config-Tool) arms
this automatically when you manage a board through a relay.
Full guide: **[Management Relay](Management-Relay)**.

| Command | Description | Example |
|---------|-------------|---------|
| `?RTERM,START,<relayWCB>` | Start forwarding this board's serial output to `<relayWCB>` | `?RTERM,START,1` |
| `?RTERM,STOP` | Stop forwarding | `?RTERM,STOP` |

USB output on the target is **unchanged** — this mirrors, it doesn't redirect. Serial
ports S1–S5 are unaffected. The relay prints each line tagged with its source board.

> **📝 A session ends on its own 30 seconds after its last `?RTERM,START` (7.0).** Send
> `?RTERM,START` to the same relay again to keep it going — the Config Tool does this every
> 12 seconds while a board is managed, so a closed page no longer leaves boards mirroring
> their consoles for ever.

### Mesh Management (?MGMT)

Relay a management request to another board over ESP-NOW. **This** board is the relay: the
target answers over the mesh and the reply prints here as one `[MGMT:<tag>,<n>]` line. The
[Config Tool](Config-Tool) drives these; they're listed for troubleshooting.
Full guide: **[Management Relay](Management-Relay)**.

| Command | Description | Example |
|---------|-------------|---------|
| `?MGMT,PULL,<n>` | WCB n's config, as `[MGMT:CONFIG,n]<config>` — up to 2,912 characters | `?MGMT,PULL,3` |
| `?MGMT,PULL,<n>,P` | The same, and a longer config comes back in parts: up to 64 `[MGMT:CFGPART,n]` lines of 2,880 characters | `?MGMT,PULL,3,P` |
| `?MGMT,STATS,<n>` | WCB n's `?STATS`, as `[MGMT:STATS,n]` | `?MGMT,STATS,3` |
| `?MGMT,SEQ,<n>` | WCB n's sequence names, as `[MGMT:SEQ,n]` | `?MGMT,SEQ,3` |
| `?MGMT,SEQGET,<n>,<key>` | One sequence from WCB n, as `[MGMT:SEQVAL,n]` | `?MGMT,SEQGET,3,wave` |
| `?MGMT,ETM,CHAR,<n>` | ETM characterization on WCB n, as `[MGMT:ETM,n]` | `?MGMT,ETM,CHAR,3` |

**A result too long for one reply** — a big mesh's `?STATS`, a long list of names, one long sequence —
comes in parts and prints here whole, as one reply would, when this board and WCB n are both on 7.1.
A pull of one that can't finish prints an untagged `[MGMT] …` line saying why. With older firmware at
either end it answers as before: `[ERROR] Result too large to relay (… chars, max 2912)…`.

A config pull that fails answers `[MGMT:CFGERR,n]<CODE>,…`: `NOMEM` (out of memory — try again),
`CHANGED` (the config changed while it was sent — try again), `NOPARTS` (over 2,912
characters and no request for parts arrived — ask again with `,P`) or `TOOBIG` (over the
parts the target sends: 64, more than any config reaches, or 16 on firmware before 7.1 —
update it, or use `?BACKUP` over USB).

### WiFi (?WIFI)

Host an access point or join a network, for a command console at `ws://<board>/ws`.
**Off by default; settings apply at the next reboot.** Full guide: **[WiFi](WiFi)**.

| Command | Description | Example |
|---------|-------------|---------|
| `?WIFI` | Show status: mode, address, channel, clients, token set or none | `?WIFI` |
| `?WIFI,OFF` | ESP-NOW only (the default) | `?WIFI,OFF` |
| `?WIFI,AP,<ssid>,<password>` | Host an access point (password 8+ characters; empty SSID = `WCB-<alias>`) | `?WIFI,AP,MyDroidAP,mypassword` |
| `?WIFI,JOIN,<ssid>,<password>` | Join an existing network (needs an access token) | `?WIFI,JOIN,NaviCore-20,mypassword` |
| `?WIFI,TOKEN,<token>` | Set the console's access token (8–32 characters, no spaces, none of `, ^ ; ? " \`). Applies at once, to new connections | `?WIFI,TOKEN,dome-lock-77` |
| `?WIFI,TOKEN,CLEAR` | Remove the access token | `?WIFI,TOKEN,CLEAR` |
| `?AUTH,<token>` | Sign a WiFi console connection in. Answered `[AUTH:OK]` or `[AUTH:FAIL]`; does nothing on USB or over the mesh | `?AUTH,dome-lock-77` |

> **⚠️ JOIN needs an access token.** A JOIN board with none keeps WiFi off at boot — which
> includes a board updated from 7.0.1 in JOIN mode. Fix: `?WIFI,TOKEN,<token>`, then `?REBOOT`.
> See [WiFi → The Access Token](WiFi#the-access-token).

> **⚠️ WiFi always runs on the mesh channel (`?WCBCH`)** — the radio is shared with ESP-NOW,
> so there is no separate WiFi channel. With [channel sync](Channel-Sync) on, a board that
> finds its network on another channel moves the whole mesh there; with it off, the network
> must already be on the mesh channel.

### System Characters

| Command | Description | Example |
|---------|-------------|---------|
| `?FUNCCHAR,x` | Set local function identifier (default: `?`) | `?FUNCCHAR,!` |
| `?CMDCHAR,x` | Set command character prefix (default: `;`) | `?CMDCHAR,:` |
| `?DELIM,x` | Set delimiter character (default: `^`) | `?DELIM,&` |

### MP3 Trigger

| Command | Description | Example |
|---------|-------------|---------|
| `?MP3,S<port>:<baud>:V<vol>` | Configure MP3 Trigger — port, baud rate, and default volume (required) | `?MP3,S2:9600:V0` |
| `?MP3,ONERR,key` | Set stored command to run on MP3 error (`E` response) | `?MP3,ONERR,errseq` |
| `?MP3,LIST` | Display current MP3 Trigger configuration | `?MP3,LIST` |
| `?MP3,CLEAR` | Remove MP3 Trigger configuration and restore port | `?MP3,CLEAR` |

**Parameters:**
- `<port>` = Serial port (1-5) the MP3 Trigger is connected to
- `<baud>` = 9600 or 38400 (either works on any port, S3–S5 included, since 7.0)
- `<vol>` = Default volume: 0 = loudest, 64 = inaudible ceiling

> **⚠️ Note:** The MP3 port is reserved exclusively — it will not participate in broadcast or normal serial processing.

> **📝 Note:** Volume is sent before every PLAY/PLAYFS command. If the MP3 Trigger reboots mid-session, volume is automatically re-applied on the next play.

**Examples:**
```
?MP3,S2:9600:V0           // MP3 Trigger on Serial2, 9600 baud, full volume
?MP3,S1:38400:V20         // MP3 Trigger on Serial1, 38400 baud, volume at 20
?MP3,ONERR,errhandler     // Run stored command 'errhandler' on error
?MP3,LIST                 // Show current config
?MP3,CLEAR                // Remove MP3 configuration
```

---

### DFPlayer Mini

The other sound board. A WCB can host a DFPlayer and an MP3 Trigger at the same time, on different ports. See [DFPlayer Mini](DFPlayer-Mini).

| Command | Description | Example |
|---------|-------------|---------|
| `?DFP,S<port>[:<baud>][:V<vol>]` | Configure DFPlayer — port, optional baud, optional default volume | `?DFP,S2` |
| `?DFP,REMOTE,W<n>` | Route `;D` to the DFPlayer hosted on WCB *n* | `?DFP,REMOTE,W3` |
| `?DFP,REMOTE,OFF` | Stop routing `;D` to a remote host | `?DFP,REMOTE,OFF` |
| `?DFP,ONERR,key` | Set stored command to run on a module error | `?DFP,ONERR,errseq` |
| `?DFP,LIST` | Display current DFPlayer configuration | `?DFP,LIST` |
| `?DFP,CLEAR` | Remove DFPlayer configuration and restore the port | `?DFP,CLEAR` |

**Parameters:**
- `<port>` = Serial port (1-5) the DFPlayer is connected to
- `<baud>` = optional, and **must be 9600** — the module supports nothing else
- `<vol>` = Default volume: **0 = silent, 30 = loudest**

> **⚠️ The volume scale is the inverse of the MP3 Trigger's.** A DFPlayer is `0` = silent … `30` = loudest; an MP3 Trigger is `0` = loudest … `64` = inaudible. Never copy a volume between the two.

> **⚠️ Note:** The DFPlayer port is reserved exclusively — it will not participate in broadcast or normal serial processing.

> **📝 Note:** Volume is **not** re-sent before each play — the module remembers it across tracks. A DFPlayer also ignores commands for ~1.5–3 s after power-on.

**Examples:**
```
?DFP,S2                   // DFPlayer on Serial2 (9600 baud, volume 20)
?DFP,S2:9600:V20          // Same, fully spelled out
?DFP,S3:V25               // Serial3, baud implied, volume 25
?DFP,LIST                 // Show current config
?DFP,CLEAR                // Remove DFPlayer configuration
```

---

### HCR Vocalizer (?HCR)

Configure and query a Human-Cyborg Relations Vocalizer on a reserved port.
Runtime actions use `;H` (below). Full guide:
**[HCR Vocalizer](HCR-Vocalizer)**.

| Command | Description | Example |
|---------|-------------|---------|
| `?HCR,PORT,Sx:baud` | Reserve & configure the HCR port | `?HCR,PORT,S1:9600` |
| `?HCR,POLL,<sec>` | Status poll interval (default 10; `OFF` to stop) | `?HCR,POLL,5` |
| `?HCR,CLEAR` | Release the HCR port | `?HCR,CLEAR` |
| `?HCR,LIST` | Show configuration and link status | `?HCR,LIST` |
| `?HCR,STATUS` | Show cached status `[HCR:…]` | `?HCR,STATUS` |
| `?HCR,REFRESH` | Poll the HCR immediately | `?HCR,REFRESH` |
| `?HCR,GET,field` | Query one cached value | `?HCR,GET,EMOTION,H` |
| `?HCR,GET,WAV,n` | Ask the HCR for entry `n` (0-based) of its WAV list; prints `number,durationMs,name` when it answers (vocalizer firmware v7+) | `?HCR,GET,WAV,0` |

`baud`: 9600 / 19200 / 38400 / 57600 / 115200 (S3–S5: up to 57600 since 7.0). The HCR port is
reserved — broadcast I/O is disabled on it, except for WAV-list replies. Status is poll-based. `GET` fields:
`EMOTION,H\|S\|M\|C`, `DURATION`, `OVERRIDE`, `MUSE`, `WAVCOUNT`,
`PLAYING,V\|A\|B`, `VOL,V\|A\|B`.

---

### WLED Lighting (?WLED)

Register & query stock WLED nodes. **ID‑addressed** — every node in the system gets
a unique ID (1–9) and is driven with `;L<id>` (below) from anywhere on the mesh.
Full guide: **[WLED Control](WLED-Control)**.

| Command | Description | Example |
|---------|-------------|---------|
| `?WLED,<id>:W<wcb>S<port>:<baud>` | Register WLED `<id>` on WCB `<wcb>` port `<port>` | `?WLED,1:W1S1:115200` |
| `?WLED,LIST` | Show all WLED slots (local + remote) | `?WLED,LIST` |
| `?WLED,STATUS` | Show compact status `[WLED:…]` | `?WLED,STATUS` |
| `?WLED,CLEAR` | Clear **all** WLED slots on this board | `?WLED,CLEAR` |
| `?WLED,CLEAR,<id>` | Clear one WLED by ID | `?WLED,CLEAR,3` |
| `?WLED,PORT,S<port>:<baud>` | *Legacy* — same as `?WLED,1:W<self>S<port>:<baud>` | `?WLED,PORT,S1:115200` |

If `W<wcb>` is **this** board the node is **local** (the port is reserved and
configured). Any other board number stores a **remote proxy** — `;L<id>` from here
forwards to that host over ESP‑NOW. Proxies are normally learned automatically from
[WDP](WDP-Discovery) adverts, so you usually only configure each node on the board
it's wired to.

`baud`: 9600 / 19200 / 38400 / 57600 / 115200 — **WLED default is 115200**. Software
serial (S3–S5) is blocked above 57600, so use a **hardware port (S1/S2)** or set the WLED to 57600. A local WLED
port is reserved — broadcast I/O is disabled on it, it's labeled `WLED <id>`, and it
can't collide with HCR/MP3/Maestro/Kyber/PWM. Up to **9 slots per board** (locals and
proxies share the pool), exactly one slot per ID. Config persists in NVS and is
included in `?backup`.

---

### ?CHK — Checksum Verification

| Command | Description | Example |
|---------|-------------|---------|
| `?CHK[checksum]` | Validate command integrity via CRC32 | `?CHK1A2B3C4D` |

Validates the integrity of a command using a CRC32 checksum. Calculates the checksum of all commands before `?CHK` and compares with the provided value. If the checksum fails, remaining commands in the chain are discarded.

**Parameters:**
- `[checksum]` — 8-character hexadecimal CRC32 value (case-insensitive)

**Usage Notes:**
- Automatically included in `?BACKUP` output
- Can be added to any command chain for integrity verification
- Commands after `?CHK` only execute if checksum passes

**See Also:**
- [Checksum Verification Guide](Checksum) — Detailed usage and calculation methods
- `?BACKUP` — Generate configuration with checksums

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
;W2;S1Test          → Send "Test" to WCB2's Serial1
;W3;S4:PP100        → Send ":PP100" to WCB3's Serial4
```

### WCB-to-WCB Communication

| Command | Description | Example |
|---------|-------------|---------|
| `;Wxmessage` | Send to WCB x (1-9), no comma needed | `;W2;S1Hello` |
| `;Wx,message` | Send to WCB x — comma format, works for 1-20 | `;W2,;S1Hello` |
| `;Wx,;Symessage` | Send to WCB x, Serial y — comma format | `;W13,;S4:PP100` |

> **📝 Note:** For WCBs 1–9, both `;Wxmessage` and `;Wx,message` work. For WCBs 10–20, the comma is **required**: `;W10,message`, `;W13,;S4Test`, etc.

**Examples:**
```
;W2;S1Test           → Send "Test" to WCB2's Serial1 (legacy format)
;W2,;S1Test          → Same, using comma format
;W13,;S4:PP100       → Send ":PP100" to WCB13's Serial4 (requires comma)
;W10,Test            → Broadcast "Test" on WCB10
```

### Stored Command Recall

| Command | Description | Example |
|---------|-------------|---------|
| `;SEQkey` | Recall stored command | `;SEQwave` |
| `;Ckey` | Legacy Recall stored command | `;Cwave` |
| `;Rkey,ms,max` | Repeat a stored sequence: now, then every `ms` (100 ms to 30 min), at most `max` runs (1–10,000) — 7.2.1+ | `;Rpoll,500,10` |
| `;Rkey,ms,max,UNTIL,cond` | The same, ending as soon as the condition holds (as in `IF`) | `;Rpoll,500,10,UNTIL,ready=1` |
| `;Rkey,STOP` | Stop repeating `key` | `;Rpoll,STOP` |
| `;R,STOP` | Stop every repeat on this board (`?STOP` does too) | `;R,STOP` |
| `;R` | List the repeats running | `;R` |

Each run of a repeat is a fresh run of the sequence, so its `IF`s see the variables as they are then. Up to 4 repeats
at a time, on the board that got the `;R`; not kept across a reboot. Full guide: **[Repeating Sequences](Repeating-Sequences)**.

### Variables & Conditionals (;V / IF)

Runtime variable set/mutate and conditional gating (firmware 6.1.0+). Full guide:
**[Variables & Conditional Execution](Variables-and-Conditionals)**.

| Command | Description | Example |
|---------|-------------|---------|
| `;V,name,int` | Set a variable (creates if new) | `;V,mode,2` |
| `;V,name,TRUE` / `FALSE` | Set to 1 / 0 | `;V,armed,TRUE` |
| `;V,name,TOGGLE` | Flip 0 ↔ 1 | `;V,domeanims,TOGGLE` |
| `;V,name,INC[,n]` | Increment by 1 (or n) | `;V,count,INC,5` |
| `;V,name,DEC[,n]` | Decrement by 1 (or n) | `;V,count,DEC` |
| `IF,cond^command` | Run command only if condition holds | `IF,mode=2^;M1,23` |

**IF** gates the **next** chained command; operators `= != < > <= >=`; combine
with `,AND,` / `,OR,`. The value is a whole number, or `true` / `false` (1 / 0); since 7.2.1 any other value
makes the condition false (before, it read as 0). A `;t` delay may sit between `IF` and its command. No
nested `IF` (use a compound condition). Examples:
```
;V,domeanims,TOGGLE                    // flip a flag
IF,domeanims=1^;M1,23                  // gate one command
IF,mode>2,AND,armed=1^;PP100           // compound condition
IF,domeanims=1^;t500^;M1,23            // if flag: wait 500 ms, then run
```

### Timer Commands

| Command | Description | Example |
|---------|-------------|---------|
| `;Tdelay,cmd` | Execute after delay (ms) | `;T5000,;S1,Test` |
| `?STOP` | Stop running timer sequence | `?STOP` |

**Examples:**
```
;T2000,;S1,Hello              → Wait 2 sec, send "Hello"
;S1,:PS1^;T1000^;S1,:PS2      → Send :PS1, wait 1 sec, send :PS2
```

> **📝 7.0 is stricter about timers.** The delay is a number straight after `;T` (`;T2000`, not `;T,2000`); a delay over 30 minutes is capped with a message; and a negative delay refuses the whole chain.

See **[Timer Commands](Timer-Commands)** for detailed information.

### Maestro Control

Two things live under `;M`: **subroutine triggers** (run a script you wrote in the
Maestro Control Center) and **native servo verbs** (drive channels directly). Full
guide: **[Maestro Control](Maestro-Control)**.

**Subroutine triggers:**

| Command | Description | Example |
|---------|-------------|---------|
| `;M<id><seq>` | Trigger Maestro `<id>`, subroutine `<seq>` — **no comma** | `;M11` |
| `;M<dev>,<n>` | Same trigger, comma spelling — `;M1,1` is identical to `;M11` | `;M1,1` |
| `;M<dev>,<n>,<param>` | Subroutine with a parameter pushed to the stack | `;M1,4,2000` |

**Native Pololu verbs** (`<dev>` 1–8; `0` = all, `9` = all local):

| Command | Description | Example |
|---------|-------------|---------|
| `;M<dev>,setTarget,<ch>,<val>` | Move channel `<ch>` to target (quarter-µs, 0–16383) | `;M2,setTarget,0,6000` |
| `;M<dev>,setSpeed,<ch>,<val>` | Channel speed limit (0–16383) | `;M2,setSpeed,3,10` |
| `;M<dev>,setAccel,<ch>,<val>` | Channel acceleration (0–255) | `;M2,setAccel,3,20` |
| `;M<dev>,goHome` | Send all channels to home | `;M2,goHome` |
| `;M<dev>,stopScript` | Stop the running Maestro script | `;M2,stopScript` |
| `;M<dev>,sub,<n>[,<param>]` | Run subroutine `<n>` (0–127), optional parameter | `;M2,sub,4,2000` |
| `;M<dev>,getPosition,<ch>` | Query position → RAM variable `m<dev>pos<ch>` | `;M2,getPosition,0` |
| `;M<dev>,getMovingState` | Query motion → RAM variable `m<dev>moving` (0/1) | `;M2,getMovingState` |
| `;M<dev>,getErrors` | Query errors → RAM variable `m<dev>err` (clears on read) | `;M2,getErrors` |

**Maestro ID Options:**
- `0` = Broadcast to all Maestros
- `1-8` = Specific Maestro by ID
- `9` = Local Maestro only (this WCB)

> **📝 After the comma, a number is a subroutine and a name is a verb.** A bad verb or
> argument is rejected outright — nothing is sent to the Maestro.

> **📝 Subroutines are 0–127 in every form (7.0)** — `;M1127`, `;M1,127` and `;M1,sub,127`. A higher number is never sent: in a Maestro frame it would read as a different command.

**Query results land in RAM variables** (not saved to NVS) that `IF` can read. Queries are
**asynchronous**, so the query and the `IF` must be **separate triggers** — `IF` evaluates
when its chain is invoked, so the reply (~5 ms) must already have arrived:

```
step 1:   ;M2,getMovingState
step 2:   IF,m2moving=0^;SEQnextmove        // triggered after step 1
```

> **⚠️ Don't `;w`-wrap a query.** Issue it from the **asking** board (`;M2,getMovingState`)
> — it auto-forwards to the host and the answer routes back to *this* board's RAM variable.
> Wrapping it in `;w` would leave the reply stranded on the target board.

**Examples:**
```
;M11                        → Maestro 1, subroutine 1
;M05                        → All Maestros, subroutine 5
;M91                        → Local Maestros only, subroutine 1
;M2,setTarget,0,6000        → Maestro 2, channel 0 to 6000
;M0,goHome                  → every Maestro home
```

---

### MP3 Audio Commands

Control a connected SparkFun MP3 Trigger. Requires `?MP3` configuration first.

**Format:** `;A,COMMAND[,args][,ONFIN,key]`

| Command | Description | Example |
|---------|-------------|---------|
| `;A,PLAY,n` | Play track n by file name order | `;A,PLAY,5` |
| `;A,PLAY,n,ONFIN,key` | Play track n, run stored command on finish (explicit) | `;A,PLAY,5,ONFIN,done` |
| `;A,PLAY,n,key` | Play track n, run stored command on finish (implicit) | `;A,PLAY,5,done` |
| `;A,PLAYFS,n` | Play track n by SD card file system order | `;A,PLAYFS,3` |
| `;A,PLAYFS,n,ONFIN,key` | Play by FS order with finish callback | `;A,PLAYFS,3,ONFIN,done` |
| `;A,PLAYFS,n,key` | Play by FS order with finish callback (implicit) | `;A,PLAYFS,3,done` |
| `;A,STOP` | Stop current playback | `;A,STOP` |
| `;A,NEXT` | Skip to next track | `;A,NEXT` |
| `;A,PREV` | Go to previous track | `;A,PREV` |
| `;A,VOLUP` | Increase volume (step = 5) | `;A,VOLUP` |
| `;A,VOLDN` | Decrease volume (step = 5) | `;A,VOLDN` |
| `;A,VOL,n` | Set volume to specific level | `;A,VOL,25` |

**Volume Range:**
- `0` = Maximum volume (loudest)
- `64` = Inaudible ceiling (do not exceed)
- VOLUP decreases the value (louder), floor = 0
- VOLDN increases the value (quieter), ceiling = 64

**Finish Callbacks (ONFIN):**
- Set per-play — not a global setting
- Fired when the MP3 Trigger sends the `X` (finished) response
- Cleared on `x` (cancelled) or `E` (error)
- Both explicit (`ONFIN,key`) and implicit (`key` as last argument) forms work identically

**Routing:** `;A` commands can be routed to a specific WCB the same as any other command:
```
;W2;A,PLAY,5          → Play track 5 on WCB2's MP3 Trigger
;W3;A,PLAY,1,ONFIN,done  → Play on WCB3 with callback
```

**Examples:**
```
;A,PLAY,5                     → Play track 5, no callback
;A,PLAY,5,ONFIN,nextseq       → Play track 5, run 'nextseq' when done
;A,PLAY,5,nextseq             → Same as above (implicit callback)
;A,PLAYFS,3                   → Play 3rd track by SD file order
;A,STOP                       → Stop playback
;A,VOL,20                     → Set volume to 20
;A,VOLUP                      → Increase volume by 5
;A,VOLDN                      → Decrease volume by 5
```

See **[MP3 Trigger](MP3-Trigger)** for full setup and configuration details.

---

### DFPlayer Commands

Control a connected DFPlayer Mini. Requires `?DFP` configuration first.

**Format:** `;D,COMMAND[,args][,ONFIN,key]`

| Command | Description | Example |
|---------|-------------|---------|
| `;D,PLAY,n` | Play track n by global index (1-2999) | `;D,PLAY,5` |
| `;D,PLAY,n,ONFIN,key` | Play track n, run stored command on finish | `;D,PLAY,5,ONFIN,done` |
| `;D,FOLDER,f,t` | Play `/<f>/<t>.mp3` — folder 1-99, track 1-255 | `;D,FOLDER,1,2` |
| `;D,MP3FOLDER,n` | Play track n from the reserved `/MP3` folder | `;D,MP3FOLDER,3` |
| `;D,STOP` | Stop playback | `;D,STOP` |
| `;D,NEXT` / `;D,PREV` | Skip forward / back | `;D,NEXT` |
| `;D,PAUSE` / `;D,RESUME` | Pause and resume | `;D,PAUSE` |
| `;D,RANDOM` | Play a random track | `;D,RANDOM` |
| `;D,VOL,n` | Set volume (0-30) | `;D,VOL,20` |
| `;D,VOLUP` / `;D,VOLDN` | Louder / quieter (step = 2) | `;D,VOLUP` |
| `;D,LOOP,n` | Repeat track n forever | `;D,LOOP,5` |
| `;D,LOOPALL,0\|1` | Loop the whole card off / on | `;D,LOOPALL,1` |
| `;D,LOOPFOLDER,f` | Loop folder f | `;D,LOOPFOLDER,1` |
| `;D,EQ,n` | 0 Normal · 1 Pop · 2 Rock · 3 Jazz · 4 Classic · 5 Bass | `;D,EQ,2` |
| `;D,DEVICE,n` | 1 USB · 2 SD · 3 AUX · 4 Sleep · 5 Flash | `;D,DEVICE,2` |
| `;D,RESET` | Reset the module | `;D,RESET` |
| `;D,STATUS` | Query play status (prints to USB) | `;D,STATUS` |

**Volume Range:**
- `0` = Silent
- `30` = Maximum volume (loudest)
- **This is the inverse of the MP3 Trigger's scale.** Do not copy a value between them.

**Organising the SD card.** Use `/01/001.mp3`, `/01/002.mp3`, … and address them with
`;D,FOLDER,1,2`. It is the only addressing mode that stays stable when you add files later —
`;D,PLAY,n` uses the card's internal write order, which reshuffles.

**Finish Callbacks (ONFIN):** set per-play, fired on the module's `0x3D` track-finished
frame, cleared by `STOP`, `RESET`, or an error — same semantics as `;A`.

**Routing:** `;D` auto-routes to whichever board advertises a DFPlayer, or you can address
one explicitly:
```
;W2;D,PLAY,5          → Play track 5 on WCB2's DFPlayer
```

See **[DFPlayer Mini](DFPlayer-Mini)** for full setup and configuration details.

---

### HCR Vocalizer (;H)

Runtime actions for a Human-Cyborg Relations Vocalizer. Requires `?HCR`
configuration first. Full guide: **[HCR Vocalizer](HCR-Vocalizer)**.

| Command | Description | Example |
|---------|-------------|---------|
| `;H,STIM,e,lvl` | Stimulate emotion `e` (`H`/`S`/`M`/`C`) at `MOD`/`STRONG` | `;H,STIM,H,STRONG` |
| `;H,TRIGGER,e,lvl` | Trigger (same payload as STIM) | `;H,TRIGGER,M,MOD` |
| `;H,SETEMOTION,e,0-100` | Set an emotion level directly | `;H,SETEMOTION,S,40` |
| `;H,OVERLOAD` | Overload vocalization | `;H,OVERLOAD` |
| `;H,STOPEMOTE[,NOW\|GRACEFUL]` | Stop the current emote — `NOW` (default) cuts it off, `GRACEFUL` lets the sound finish | `;H,STOPEMOTE,GRACEFUL` |
| `;H,RESETEMOTIONS` | Reset all emotions to 0 | `;H,RESETEMOTIONS` |
| `;H,OVERRIDE,0\|1` | Personality-chip emotion override | `;H,OVERRIDE,1` |
| `;H,MUSE` | Trigger one muse | `;H,MUSE` |
| `;H,MUSE,0\|1\|TOGGLE` | Disable / enable / toggle muse | `;H,MUSE,TOGGLE` |
| `;H,MUSE,GAP,min,max` | Set muse gap range (seconds) | `;H,MUSE,GAP,5,30` |
| `;H,PLAY,A\|B,0-9999` | Play a WAV on a channel | `;H,PLAY,A,42` |
| `;H,PLAY,A\|B,file,FADEIN,sec` | Play and fade in | `;H,PLAY,A,42,FADEIN,3` |
| `;H,STOPWAV,A\|B` | Stop a WAV channel | `;H,STOPWAV,A` |
| `;H,VOL,V\|A\|B,0-100` | Set channel volume | `;H,VOL,V,80` |
| `;H,VOLUP\|VOLDN,V\|A\|B[,step]` | Step volume (default 5) | `;H,VOLUP,A` |
| `;H,FADEIN\|FADEOUT,A\|B,sec` | Fade a channel in / out | `;H,FADEOUT,A,2` |
| `;H,STOP[,NOW\|GRACEFUL]` | Stop all audio and emotes (`GRACEFUL` applies to the vocalizer only) | `;H,STOP` |
| `;H,FN,fn,chan,track` | Numeric dispatch (RC fn/chan/track) | `;H,FN,2,1,5` |
| `;H,WAVLIST,n` | Ask for WAV-list entry `n` (0-based); the reply `<QL,n,number,durationMs,name>` is broadcast (vocalizer firmware v7+) | `;H,WAVLIST,0` |
| `;H,RAW,string` | Send a literal HCR string verbatim | `;H,RAW,<MM,QM>` |

`;H` commands route like any other — `;W2,;H,STIM,M,STRONG` drives WCB2's HCR,
and they work inside stored sequences and `IF` conditionals.

See **[HCR Vocalizer](HCR-Vocalizer)** for the full guide.

---

### WLED Lighting (;L)

Runtime control of a stock WLED node over serial. Requires `?WLED` configuration
first. Each verb becomes one line of WLED JSON. Full guide:
**[WLED Control](WLED-Control)**.

**Addressing:** `;L<id>,VERB` targets the WLED with that ID **wherever it lives** —
local, or routed to its host board over ESP‑NOW. Bare `;L,VERB` targets this board's
own (lowest‑numbered local) WLED.

| Command | Description | Example |
|---------|-------------|---------|
| `;L<id>,ON` / `;L<id>,OFF` | Power on / off | `;L1,ON` |
| `;L<id>,TOGGLE` | Toggle power | `;L1,TOGGLE` |
| `;L<id>,BRI,0-255` | Master brightness | `;L1,BRI,128` |
| `;L<id>,PS,n` | Recall preset n (primary workflow) | `;L1,PS,3` |
| `;L<id>,COL,RRGGBB[WW]` | Solid color on segment 0 (`#` optional, RGBW ok) | `;L1,COL,FF0000` |
| `;L<id>,FX,n[,speed,int]` | Effect by index (+ optional sx/ix 0–255) | `;L1,FX,73,200,128` |
| `;L<id>,PAL,n` | Palette by index | `;L1,PAL,11` |
| `;L<id>,JSON,{…}` | Raw `/json/state` passthrough (escape hatch) | `;L1,JSON,{"nl":{"on":true}}` |
| `;L,VERB` | Same verbs against this board's own WLED | `;L,PS,3` |

Because the ID carries the routing, **no `;W` wrapper is needed** — `;L3,PS,2` reaches
WLED 3 from any board, and the same sequence works identically everywhere. A `;L` that
arrived over the mesh is never re‑forwarded (one‑hop cap). `;L` works inside stored
sequences and `IF` conditionals. `COL`/`FX`/`PAL` affect the first segment; use
`;L<id>,JSON,` for multi‑segment control.

See **[WLED Control](WLED-Control)** for the full guide.

---

## Quick Reference

### First Time Setup
```
?HW,24                 // Set hardware version
?WCB,1                 // Set as WCB #1
?WCBQ,3                // 3 boards in system
?EPASS,secure123       // ESP-NOW password
?MAC,2,22              // MAC octet 2
?MAC,3,33              // MAC octet 3
?REBOOT                // Reboot to apply
```

### Common Tasks
```
?CONFIG                // View all settings
?DEBUG,ON              // Enable debugging
;S1Test               // Test Serial1
;W2;S1Hello          // Test WCB2 Serial1
?SEQ,SAVE,test,;M11   // Store command
;SEQtest                 // Recall command
?MAP,SERIAL,S3,S0,S1   // Map Serial3 to USB + Serial1
```

### Maestro Setup
```
// Configure routing table on all WCBs:
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600

// Test individual Maestros:
;M11   // Maestro 1
;M21   // Maestro 2
;M02   // All Maestros
```

### MP3 Trigger Setup
```
?MP3,S2:9600:V0            // Configure MP3 Trigger on Serial2
?MP3,ONERR,errhandler      // Optional: error callback
?MP3,LIST                  // Verify configuration

// Play commands:
;A,PLAY,1                  // Play track 1
;A,PLAY,1,ONFIN,nextseq    // Play track 1, run 'nextseq' on finish
;A,VOL,20                  // Set volume
;A,STOP                    // Stop playback
```

### Kyber Setup
```
// On the Kyber board — run this first:
?KYBER,LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600

// Copy the generated commands to each other WCB
// Then verify:
?KYBER,LIST
```

### PWM Setup
```
?MAP,PWM,S5,S3              // Map PWM Serial5 → Serial3
?MAP,PWM,S5,S3,W2S3         // Local + remote output
?MAP,PWM,LIST               // View mappings
?MAP,PWM,CLEAR,S5           // Remove mapping
```

### ETM Setup
```
?ETM,ON                     // Enable on all boards
?ETM,TIMEOUT,300            // Tune ACK timeout
?ETM,CHAR                   // Run characterization test
```

### Chained Commands
```
;S1:PS1^;S2:PS2^;S3:PS3                    // Multiple serial ports
;W1;S1,:PH^;W2;S1:PH^;W3;S1:PH          // Multiple boards
;M11^;T2000^;M12^;T3000^;M13              // Timed sequence
```

---

## Common Combinations

### Test Communication
```
?CONFIG                // Check settings
;S1Test               // Test local serial
;W2Test               // Test remote board
```

### Setup New Board
```
?HW,24^?WCB,1^?WCBQ,1^?EPASS,test^?MAC,2,22^?MAC,3,33^?REBOOT
```

### Configure Serial Ports
```
?BAUD,S1,115200             // Set Serial1 to 115200
?BCAST,OUT,S3,ON            // Enable Serial3 broadcast output
?BCAST,OUT,S4,OFF           // Disable Serial4 broadcast output
?BCAST,IN,S3,OFF            // Block Serial3 from triggering broadcasts
?LABEL,S3,Debug             // Label Serial3 as "Debug"
?MAP,SERIAL,S3,S0           // Map Serial3 to USB only (debug monitor)
```

### Multi-Maestro System
```
// All boards — same routing table:
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600

// Test:
;M11^;T500^;M21^;T500^;M31   // Cascade all Maestros
```

### Complex Animation
```
?SEQ,SAVE,animation,;S1:PS1^;T1000^;S1,:PS2^;T1000^;S1,:PS3
;Canimation
```

---

## Command Syntax Rules

### General Rules

1. **Case Sensitivity:**
   - Local function identifier: Case insensitive (`?config` = `?CONFIG`)
   - Command values: Case sensitive (`?HW,24` ≠ `?hw,24`)

2. **No Spaces:**
   - Commands: `?WCB,2` ✅  `?WCB, 2` ❌
   - Messages can have spaces: `;S1Hello World` ✅

3. **Command Termination:**
   - All commands end with carriage return (`\r`)
   - Automatically added by serial terminal

4. **Chaining:**
   - Use `^` (default delimiter) between commands
   - Example: `;S1Test^;S2Test^;S3Test`

5. **Comments:**
   - Use `***` in stored commands only
   - Example: `?SEQ,SAVE,test,;M11^***Wave sequence^;S1:PS1`

### Character Limits

| Item | Limit | Notes |
|------|-------|-------|
| Single command | 200 chars | Including all syntax |
| Stored command value | 3,999 chars | Per stored command (7.0) |
| All stored commands | 32 KB; 120 KB and 1,000 sequences on the [8 MB store](Stored-Commands#the-8-mb-store) | The whole sequence store (7.0; the 8 MB store 7.2.1) |
| Key name | 15 chars | |
| ESP-NOW message | 199 chars | Wireless transmission — 187 with the ETM checksum, which is on by default |
| One line on USB | 32,768 chars | A longer line is dropped whole (7.0) |
| One line on S1–S5 | 4,096 chars | A longer line is dropped whole (7.0) |
| One line on the WiFi console | 1,535 chars | A longer line is dropped whole |

> **📝 A line is never cut short (7.0).** A line over the limit — or too long for the free memory — is dropped whole with a message such as `[SERIAL] S3: line longer than 4096 characters - dropped`, rather than running its first part.

### Valid Characters

**For identifiers (keys, names):**
- A-Z, a-z, 0-9
- No spaces or special characters

**For messages:**
- Any printable ASCII characters
- Including spaces and punctuation

---

## Legacy Commands

These commands still work but the new comma-separated format above is preferred going forward. Use the new format for any new configurations.

| Legacy | New Format | Notes |
|--------|-----------|-------|
| `?DON` / `?DOFF` | `?DEBUG,ON` / `?DEBUG,OFF` | |
| `?DKON` / `?DKOFF` | `?DEBUG,KYBER,ON` / `?DEBUG,KYBER,OFF` | Also `?DMON` / `?DMOFF` |
| `?DPWMON` / `?DPWMOFF` | `?DEBUG,PWM,ON` / `?DEBUG,PWM,OFF` | |
| `?DETMON` / `?DETMOFF` | `?DEBUG,ETM,ON` / `?DEBUG,ETM,OFF` | |
| `?HWx` | `?HW,x` | e.g. `?HW31` |
| `?WCBx` | `?WCB,x` | e.g. `?WCB2` |
| `?WCBQx` | `?WCBQ,x` | e.g. `?WCBQ2` |
| `?M2xx` / `?M3xx` | `?MAC,2,xx` / `?MAC,3,xx` | e.g. `?M2AB` |
| `?EPASSpassword` | `?EPASS,password` | |
| `?Dx` | `?DELIM,x` | e.g. `?D^` |
| `?LFx` | `?FUNCCHAR,x` | |
| `?CCx` | `?CMDCHAR,x` | |
| `?BAUDSx,rate` | `?BAUD,Sx,rate` | e.g. `?BAUDS1,57600` |
| `?SLSx,label` | `?LABEL,Sx,label` | e.g. `?SLS1,Marcduino` |
| `?SLCSx` | `?LABEL,CLEAR,Sx` | |
| `?SBISxON/OFF` | `?BCAST,IN,Sx,ON/OFF` | e.g. `?SBIS3OFF` |
| `?SBOSxON/OFF` | `?BCAST,OUT,Sx,ON/OFF` | e.g. `?SBOS2OFF` |
| `?RESET_BROADCAST` | `?BCAST,RESET` | |
| `?SMSx,dest` | `?MAP,SERIAL,Sx,dest` | String mode |
| `?SMSxR,dest` | `?MAP,SERIAL,Sx,R,dest` | Raw mode |
| `?SMRSx` | `?MAP,SERIAL,CLEAR,Sx` | |
| `?SMLIST` | `?MAP,SERIAL,LIST` | |
| `?SMCLEAR` | `?MAP,SERIAL,CLEAR,ALL` | |
| `?PMSx,dest` | `?MAP,PWM,Sx,dest` | e.g. `?PMS5,S3` |
| `?POSx` | `?MAP,PWM,OUT,Sx` | |
| `?PRSx` | `?MAP,PWM,CLEAR,Sx` | |
| `?PLIST` | `?MAP,PWM,LIST` | |
| `?PCLEAR` | `?MAP,PWM,CLEAR,ALL` | |
| `?KYBER_LOCAL` | `?KYBER,LOCAL,...` | |
| `?KYBER_REMOTE` | `?KYBER,REMOTE` | |
| `?KYBER_CLEAR` | `?KYBER,CLEAR` | |
| `?KYBER_LIST` | `?KYBER,LIST` | |
| `?MAESTRO_ENABLE` | `?MAESTRO,ENABLE` | |
| `?MAESTRO_DISABLE` | `?MAESTRO,DISABLE` | |
| `?MAESTRO_LIST` | `?MAESTRO,LIST` | |
| `?MAESTRO_CLEAR,x` | `?MAESTRO,CLEAR,x` | |
| `?MAESTRO_DEFAULT` | `?MAESTRO,CLEAR,ALL` | |
| `?ETMON` / `?ETMOFF` | `?ETM,ON` / `?ETM,OFF` | |
| `?ETMTIMEOUTms` | `?ETM,TIMEOUT,ms` | e.g. `?ETMTIMEOUT300` |
| `?ETMHBsec` | `?ETM,HB,sec` | e.g. `?ETMHB10` |
| `?ETMMISScount` | `?ETM,MISS,count` | e.g. `?ETMMISS3` |
| `?ETMBOOTsec` | `?ETM,BOOT,sec` | e.g. `?ETMBOOT2` |
| `?ETMCHARCOUNTn` | `?ETM,COUNT,n` | e.g. `?ETMCHARCOUNT20` |
| `?ETMCHARDELAYms` | `?ETM,DELAY,ms` | e.g. `?ETMCHARDELAY100` |
| `?ETMCHAR` | `?ETM,CHAR` | |
| `?STATSRESET` | `?STATS,RESET` | |
| `?CSkey,value` | `?SEQ,SAVE,key,value` | e.g. `?CSwave,CMD1^CMD2` |
| `?CEkey` | `?SEQ,CLEAR,key` | e.g. `?CEwave` |
| `?CCLEAR` | `?SEQ,CLEAR,ALL` | |
| `?WCB_ERASE` | `?ERASE,NVS` | |

---

## Related Topics

- **[Stored Commands](Stored-Commands)** — Creating and managing stored commands
- **[Timer Commands](Timer-Commands)** — Time-based command execution
- **[Serial Communication](Serial-Communication)** — Using serial ports
- **[ESP-NOW Communication](ESP-NOW-Communication)** — Wireless messaging
- **[Kyber Support](Kyber-Support)** — Kyber and multi-Maestro configuration
- **[Maestro Control](Maestro-Control)** — Direct Maestro control
- **[MP3 Trigger](MP3-Trigger)** — Native MP3 Trigger control
- **[Broadcast](Broadcast)** — Managing broadcast behavior
- **[ETM — Ensured Transmission Mode](ETM)** — Reliable delivery with ACK and heartbeat
- **[WiFi](WiFi)** — Access point, network join, the WebSocket console and its access token
- **[Channel Sync](Channel-Sync)** — Keeping the whole mesh on one radio channel

---

**Navigation:** [Configuration Guide](Configuration-Guide) | [Home](Home) | [Serial Communications →](Serial-Communication)