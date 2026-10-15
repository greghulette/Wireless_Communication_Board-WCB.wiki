# MP3 Trigger

The WCB provides native support for the SparkFun MP3 Trigger v2.x, allowing you to trigger audio playback, control volume, and run stored command callbacks when tracks finish — all without any additional libraries or external microcontrollers.

---

## Table of Contents
- [Overview](#overview)
- [Hardware Setup](#hardware-setup)
- [Configuration](#configuration)
- [Command Syntax](#command-syntax)
- [Volume Control](#volume-control)
- [Finish Callbacks (ONFIN)](#finish-callbacks-onfin)
- [Error Handling](#error-handling)
- [Usage Examples](#usage-examples)
- [Technical Details](#technical-details)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

### What is the SparkFun MP3 Trigger?

The [SparkFun MP3 Trigger v2.x](https://www.sparkfun.com/products/13720) is a standalone audio playback board that plays MP3 files from a microSD card. Tracks are triggered via serial commands or hardware trigger pins.

### WCB MP3 Trigger Features

- ✅ **No library required** — Built-in protocol implementation
- ✅ **Simple command syntax** — `;A,PLAY,n` format
- ✅ **Volume management** — WCB tracks and applies volume every play
- ✅ **Per-play callbacks** — Run a stored command when a track finishes
- ✅ **Error handling** — Global stored command on error
- ✅ **Routable** — Send `;A` commands to a remote WCB via `;W2;A,PLAY,5`
- ✅ **Persistent config** — Port, baud, volume, and error callback saved to NVS
- ✅ **Backup included** — `?BACKUP` captures MP3 configuration

### Limitations

> **📝 Note:** One MP3 Trigger per WCB. If you need audio on multiple WCBs, configure each one separately.

> **📝 Note:** The MP3 port is reserved exclusively — it does not participate in broadcast or normal serial processing.

> **📝 Any port, either rate (firmware 7.0+):** 9600 and 38400 both work on every port, Serial3-5 included. Earlier firmware limited the software-serial ports (Serial3-5) to 9600, so 38400 needed Serial1 or Serial2.

---

## Hardware Setup

### Wiring

Connect the MP3 Trigger to any available WCB serial port:

| WCB Pin | MP3 Trigger Pin | Notes |
|---------|-----------------|-------|
| Serial TX | RX (MIDI In) | TX → RX |
| Serial RX | TX (MIDI Out) | RX ← TX |
| GND | GND | Required |
| 5V | 5V (optional) | Can power from WCB |

> **⚠️ TX → RX:** Remember TX from the WCB connects to RX on the MP3 Trigger, and vice versa!

### Example Wiring Diagram

```
┌─────────────────────────────────┐
│              WCB                │
│                                 │
│  Serial2 TX ────────> MP3 RX   │
│  Serial2 RX <──────── MP3 TX   │
│  GND        ────────> GND      │
│  5V         ────────> 5V       │
└─────────────────────────────────┘
```

### SD Card Setup

1. Format the microSD card as FAT32
2. Name your MP3 files for use with PLAY (by name order) or PLAYFS (by file system order):
   - **PLAY (by name order):** Files are ordered alphabetically by filename. Track 1 = first alphabetically.
   - **PLAYFS (by FS order):** Tracks play in the order they were written to the SD card. Use a utility like `sync` to control this order.
3. Insert the SD card into the MP3 Trigger before powering on

### MP3TRIGR.INI (SD Card Config)

The MP3 Trigger supports a config file on the SD card (`MP3TRIGR.INI`). Supported settings:

```
#BAUD 38400     // Baud rate: 9600 (default) or 38400
#RAND           // Enable random playback
#TRIG n         // Hardware trigger settings
```

> **📝 Note:** The SD card config does **not** support a volume setting. The MP3 Trigger always boots at full volume (0). The WCB handles volume by sending it before every play command — no special setup needed.

---

## Configuration

### Required Setup

Configure the MP3 Trigger with a single command — port, baud rate, and default volume are all required:

```
?MP3,S<port>:<baud>:V<vol>
```

**Parameters:**
- `<port>` = Serial port (1-5)
- `<baud>` = 9600 or 38400
- `<vol>` = Default volume (0 = loudest, 64 = inaudible)

**Examples:**
```
?MP3,S2:9600:V0           // Serial2, 9600 baud, maximum volume
?MP3,S1:38400:V15         // Serial1, 38400 baud, slightly reduced volume
?MP3,S3:9600:V0           // Serial3 (software), 9600 baud only
```

> **⚠️ Important:** All three fields (`S<port>`, `<baud>`, `V<vol>`) are required. The command will be rejected if any are missing.

**What this does automatically:**
- Sets the serial port to the specified baud rate
- Disables broadcast input and output on the MP3 port
- Saves configuration to NVS
- Applies volume before every subsequent PLAY or PLAYFS command

---

### Optional: Error Callback

Configure a stored command to run whenever the MP3 Trigger reports an error:

```
?MP3,ONERR,key
```

**Example:**
```
?MP3,ONERR,errhandler     // Run stored command 'errhandler' on error
```

This is a global setting — it applies to all playback until changed. Stored in NVS.

---

### Viewing Configuration

```
?MP3,LIST
```

**Example output:**
```
--- MP3 Trigger Configuration ---
Port:     Serial2
Baud:     9600
Volume:   0 (current), 0 (default)
OnError:  errhandler
--- End MP3 Configuration ---
```

---

### Clearing Configuration

```
?MP3,CLEAR
```

**Result:**
- Removes MP3 configuration from NVS
- Re-enables broadcast input and output on the MP3 port
- Restores port to 9600 baud

---

### Backup & Restore

`?BACKUP` automatically includes the MP3 Trigger configuration:

```
?MP3,S2:9600:V0^?MP3,ONERR,errhandler
```

Volume is saved both as the current runtime value and the configured default.

---

## Command Syntax

All audio commands use the `;A` prefix.

### Play Track by Name Order

```
;A,PLAY,n
```

Plays track number `n` where tracks are ordered alphabetically by filename.

```
;A,PLAY,1        // Play first track (alphabetically)
;A,PLAY,5        // Play fifth track
```

### Play Track by File System Order

```
;A,PLAYFS,n
```

Plays track number `n` by the order files were written to the SD card.

```
;A,PLAYFS,1      // Play first track (SD write order)
;A,PLAYFS,5      // Play fifth track
```

> **📝 PLAY vs PLAYFS:** PLAY is more predictable for most setups since alphabetical order is easy to control by naming files. PLAYFS order depends on when files were copied to the card.

### Stop Playback

```
;A,STOP
```

### Next / Previous Track

```
;A,NEXT          // Skip to next track
;A,PREV          // Go to previous track
```

---

## Volume Control

The WCB tracks the MP3 Trigger's volume in firmware. Volume is automatically sent before every PLAY and PLAYFS command, ensuring the correct level is always applied regardless of the MP3 Trigger's boot state.

**Volume range:** 0 (loudest) to 64 (inaudible ceiling)

### Set Volume Directly

```
;A,VOL,n         // Set volume to n (0-64)
```

```
;A,VOL,0         // Maximum volume
;A,VOL,20        // Reduced volume
;A,VOL,64        // Inaudible (muted)
```

### Step Volume Up (Louder)

```
;A,VOLUP         // Decrease value by 5 (step toward 0/louder), floor = 0
```

### Step Volume Down (Quieter)

```
;A,VOLDN         // Increase value by 5 (step toward 64/quieter), ceiling = 64
```

### Volume Notes

- The volume setting persists in RAM during runtime and is re-applied on every play
- If you `?MP3,CLEAR` and re-configure, volume resets to the configured default
- `?BACKUP` saves both the current runtime volume and the configured default

---

## Finish Callbacks (ONFIN)

You can run a stored command automatically when a track finishes playing. This is set per-play — not as a global setting.

### Explicit Syntax

```
;A,PLAY,5,ONFIN,key
;A,PLAYFS,3,ONFIN,key
```

### Implicit Syntax

If the last argument is not a recognized keyword and the command already has a track number, it is treated as a callback key:

```
;A,PLAY,5,key
;A,PLAYFS,3,key
```

Both forms work identically.

### How Callbacks Work

| MP3 Response | Meaning | Callback |
|---|---|---|
| `X` | Track finished normally | ✅ Callback fires |
| `x` | Playback cancelled | ❌ Callback cleared |
| `E` | Error during playback | ❌ Callback cleared, ONERR fires |

**Examples:**
```
;A,PLAY,5,ONFIN,nextseq       // When track 5 finishes, run 'nextseq'
;A,PLAY,1,intro_done          // Implicit: run 'intro_done' when done
;A,PLAY,3                     // No callback — play and forget
```

**Chaining sequences:**
```
?SEQ,SAVE,seq2,;M12^;A,PLAY,2,seq3
?SEQ,SAVE,seq3,;M13^;A,PLAY,3
?SEQ,SAVE,intro,;M11^;A,PLAY,1,seq2

// Run:
;SEQintro
```

Result: Each track plays and triggers the next servo sequence + audio when done.

---

## Error Handling

The global ONERR callback fires when the MP3 Trigger responds with `E` (error):

```
?MP3,ONERR,key
```

**When an error occurs:**
1. Any pending ONFIN callback is cleared
2. The stored command at `key` is executed
3. Future plays proceed normally

**Common error causes:**
- SD card not present or unformatted
- File not found (track number out of range)
- Corrupted audio file

---

## Usage Examples

### Example 1: Basic Playback

**Setup:**
```
?MP3,S2:9600:V0
```

**Play:**
```
;A,PLAY,1        // Play first track
;A,STOP          // Stop
;A,PLAY,2        // Play second track
```

---

### Example 2: Audio with Servo Sequence

**Play track 5 and trigger Maestro sequence when done:**
```
;A,PLAY,5,ONFIN,wave
```

Where `wave` is a stored command:
```
?SEQ,SAVE,wave,;M11^;T3000,;M10
```

**Result:** Track 5 plays, then when it finishes, Maestro 1 executes sequence 1 and returns home after 3 seconds.

---

### Example 3: Chained Audio + Servo Sequence

**Store a full coordinated routine:**
```
?SEQ,SAVE,act2,;M12^;A,PLAY,2
?SEQ,SAVE,act1,;M11^;A,PLAY,1,act2
```

**Run:**
```
;SEQact1
```

**Timeline:**
1. Maestro 1 sequence 1 + Track 1 plays
2. When track 1 finishes → Maestro 1 sequence 2 + Track 2 plays

---

### Example 4: Remote WCB Audio

**WCB2 has the MP3 Trigger. Send from WCB1:**
```
;W2;A,PLAY,3
;W2;A,VOL,20
;W2;A,STOP
```

---

### Example 5: Volume Control for a Show

```
;A,VOL,0         // Full volume for opening
;A,PLAY,1
;A,VOLUP         // Slightly quieter (vol = 5)
;A,VOLUP         // (vol = 10)
```

---

### Example 6: Error Handling Setup

```
?SEQ,SAVE,errhandler,;S1:ERR^;A,STOP
?MP3,ONERR,errhandler
```

If the MP3 Trigger sends an error, the WCB sends `:ERR` to Serial1 and stops playback.

---

## Technical Details

### SparkFun MP3 Trigger Serial Protocol

The MP3 Trigger v2.x uses a simple 1-2 byte serial protocol:

**Commands (WCB → MP3 Trigger):**

| Byte(s) | Command |
|---------|---------|
| `'t'` + byte | Play track n (by name order) |
| `'p'` + byte | Play track n (by file system order) |
| `'O'` | Stop playback |
| `'F'` | Next track |
| `'R'` | Previous track |
| `'v'` + byte | Set volume (0=loudest, 64=inaudible) |
| `'S'` + `'0'` | Query version string |
| `'S'` + `'1'` | Query track count |

**Responses (MP3 Trigger → WCB):**

| Byte | Meaning |
|------|---------|
| `X` | Track finished (triggers ONFIN callback) |
| `x` | Playback cancelled (clears ONFIN callback) |
| `E` | Error (clears ONFIN, fires ONERR callback) |
| `=` + string + CR | Status string response |
| `M` + 3 bytes | Quiet trigger input report |

### Volume Handling

The WCB sends `'v' + volume` immediately before every `'t'` (PLAY) and `'p'` (PLAYFS) command. This ensures the MP3 Trigger's volume is always correct:

- MP3 Trigger always boots at full volume (0)
- WCB tracks volume in RAM; sends it before every play
- No need to set volume in the SD card config or re-init on boot

### Port Exclusivity

The MP3 serial port is excluded from all broadcast processing:

- `processIncomingSerial()` skips the MP3 port entirely
- `processMP3Responses()` runs in `loop()` and exclusively owns those bytes
- No other feature (broadcast, Kyber, PWM) can claim the MP3 port

### NVS Storage

MP3 settings are stored in the `mp3_settings` NVS namespace:

| Key | Value |
|-----|-------|
| `port` | Serial port number (1-5) |
| `baud` | Baud rate |
| `configured` | true/false |
| `vol` | Current runtime volume |
| `defvol` | Configured default volume |
| `onErr` | Error callback key |

---

## Best Practices

### SD Card Naming

**For PLAY (alphabetical order):**
```
001_intro.mp3
002_theme.mp3
003_r2_beep.mp3
004_whistle.mp3
```

Use a numeric prefix to control order precisely.

**For PLAYFS (SD write order):**
- Copy files to the card in the exact order you want them numbered
- Avoid renaming files after copying — it may not change write order

### Baud Rate

**9600 baud (recommended for most setups):**
- Works on any port (hardware or software serial)
- Reliable over longer cable runs
- More than fast enough for 1-2 byte commands

**38400 baud:**
- Works on any port from firmware 7.0 (earlier firmware: Serial1 or Serial2 only)
- Required if set in `MP3TRIGR.INI` on the SD card
- Slightly faster response for high-frequency play commands

### Cable Length

- Keep cables short (< 1m for 38400, < 3m for 9600)
- Use shielded cable near motors or servo power lines
- Ensure solid ground connection

### Multi-WCB Audio

If you have MP3 Triggers on multiple WCBs:

```
// WCB1 MP3:
?MP3,S2:9600:V0

// WCB2 MP3:
?MP3,S3:9600:V0

// Trigger from anywhere:
;W1;A,PLAY,1       // WCB1's MP3 Trigger
;W2;A,PLAY,1       // WCB2's MP3 Trigger
```

---

## Troubleshooting

### MP3 Trigger Not Responding

**Symptom:** Play command sent but no audio

**Solutions:**
- ✅ Verify `?MP3,LIST` shows correct port and baud
- ✅ Check TX/RX wiring (TX → RX)
- ✅ Confirm MP3 Trigger is powered
- ✅ Verify SD card is inserted and formatted FAT32
- ✅ Check baud rate matches `MP3TRIGR.INI` on SD card (if present)
- ✅ Enable debug: `?DEBUG,ON` — look for MP3 response bytes
- ✅ Track number must be within range (1 to total tracks on card)

### Wrong Track Plays

**Symptom:** Different track than expected

**Solutions:**
- ✅ PLAY orders tracks alphabetically by filename — check your file names
- ✅ PLAYFS orders by SD write order — may differ from alphabetical
- ✅ Try both `PLAY` and `PLAYFS` and see which matches expectations
- ✅ Use numeric filename prefixes (001_, 002_, etc.) for reliable PLAY ordering

### Volume Not Changing

**Symptom:** Volume stays the same despite VOL commands

**Solutions:**
- ✅ Verify MP3 Trigger is receiving bytes (check with `?DEBUG,ON`)
- ✅ Volume is 0-64 — confirm value is within range
- ✅ The MP3 Trigger hardware volume knob (if present) sets a hardware ceiling — WCB volume adjusts below that ceiling

### ONFIN Callback Not Firing

**Symptom:** Track finishes but stored command doesn't run

**Solutions:**
- ✅ Verify the key name is spelled correctly and exists: `?SEQ,LIST`
- ✅ Check the MP3 Trigger is sending `X` on completion (enable `?DEBUG,ON`)
- ✅ Confirm playback completed normally — `x` (cancelled) and `E` (error) do NOT fire ONFIN
- ✅ Only one ONFIN can be pending at a time — a new PLAY replaces the previous pending callback

### Port Conflicts

**Symptom:** MP3 port not working after other configuration

**Solutions:**
- ✅ MP3 port cannot be used by Kyber, Maestro, or PWM simultaneously
- ✅ Run `?CONFIG` to check for port assignments
- ✅ Clear conflicting config and re-run `?MP3,...`

---

## Related Topics

- **[Command Reference](Command-Reference)** — Full `;A` and `?MP3` command reference
- **[Stored Commands](Stored-Commands)** — Creating ONFIN callback sequences
- **[Serial Communication](Serial-Communication)** — Serial port configuration
- **[Configuration Guide](Configuration-Guide)** — Complete setup workflow

---

**Navigation:** [← Maestro Control](Maestro-Control) | [Home](Home) | [PWM Passthrough →](PWM-Passthrough)
