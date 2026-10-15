# Maestro Control

The WCB can directly control Pololu Maestro servo controllers without requiring Kyber or the Pololu Maestro library. This provides simple, efficient servo sequence triggering across single or multiple boards.

---

## Table of Contents
- [Overview](#overview)
- [Hardware Setup](#hardware-setup)
- [Command Syntax](#command-syntax)
- [Native Servo Verbs](#native-servo-verbs)
- [Configuration](#configuration)
- [Usage Examples](#usage-examples)
- [Technical Details](#technical-details)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

### What is Maestro Support?

Direct Maestro control allows WCB to trigger servo sequences on Pololu Maestro controllers using simple commands, without requiring additional libraries or Kyber integration.

### Key Features

- ✅ **No library required** - Built-in protocol implementation
- ✅ **Simple command syntax** - `;Mxyy` format
- ✅ **Multi-Maestro support** - Up to 9 Maestros across your WCB network, on any serial port
- ✅ **Flexible port assignment** - Maestros no longer required on Serial1; any port can be used
- ✅ **Broadcast capable** - Trigger all Maestros simultaneously with `;M0xx`
- ✅ **ESP-NOW enabled** - Remote Maestro control via wireless
- ✅ **Automatic port configuration** - Baud rates and broadcast settings applied automatically
- ✅ **Native servo verbs** - Drive channels directly: target, speed, acceleration, home
- ✅ **Position & status queries** - Read a servo back into a variable for `IF` logic
- ✅ **Auto-discovered** - [WDP](WDP-Discovery) teaches every board which Maestros the others host

### Limitations

> **⚠️ ESP-NOW Required:** Maestro control requires ESP-NOW to be enabled. It does not work in serial-only mode.

> **📝 Queries are asynchronous.** A `get*` verb's reply lands in a RAM variable a few milliseconds later — so the query and any `IF` that reads it must be separate triggers. See [Reading Values Back](#reading-values-back).

---

## Hardware Setup

### Physical Connections

Maestros can be connected to **any serial port (S1-S5)** on any WCB. The port assignment is defined in the `?MAESTRO` configuration command.

> **📝 From 7.0, `?MAESTRO` refuses a port something else already uses** — the Kyber port, or an HCR, MP3 Trigger, DFPlayer, WLED or PWM port — and names the owner: `❌ Maestro 1: S2 is the Kyber port - use another port, or move the Kyber first.` (As before, it also refuses rates above 57600 on S3–S5.)

**Example — Two Maestros on WCB2:**

```
┌──────────────────────────────────────┐
│           WCB2                       │
│                                      │
│  Serial1 TX ──────────> Maestro 1 RX │
│  Serial1 RX <────────── Maestro 1 TX │
│                                      │
│  Serial2 TX ──────────> Maestro 2 RX │
│  Serial2 RX <────────── Maestro 2 TX │
└──────────────────────────────────────┘
```

### Wiring Details

| From | To | Notes |
|------|-----|-------|
| WCB Serial TX | Maestro RX | TX → RX |
| WCB Serial RX | Maestro TX | RX ← TX |
| WCB GND | Maestro GND | Required |
| WCB 5V | Maestro 5V | Optional — can power separately |

> **⚠️ Important:** TX from WCB goes to RX on Maestro, and vice versa!

### Maestro Configuration

**Set Maestro device ID in Maestro Control Center:**
1. Connect Maestro to computer via USB
2. Open Maestro Control Center
3. Go to Serial Settings
4. Set "Device Number" to the Maestro ID you'll use in WCB commands
5. Click "Apply Settings"

**Set serial mode:**
- Serial Mode: **Pololu Protocol**
- Baud Rate: **115200** (recommended) or **57600**

> **📝 Note:** The Maestro device number does NOT need to match the WCB number anymore. Maestro IDs are assigned independently in the `?MAESTRO` command.

---

## Command Syntax

There are two things you can do with `;M`: **trigger a subroutine** you wrote in the Maestro Control Center, or **drive servos directly** with native verbs.

### Triggering Subroutines

```
;Mxyy
```

**Parameters:**
- `x` = Maestro ID (0-9)
- `yy` = Subroutine number (0-127)

### Maestro ID Options

| ID | Target | Description |
|----|--------|-------------|
| `0` | Broadcast | All Maestros execute sequence |
| `1-8` | Specific | Only the Maestro with this ID |
| `9` | Local only | Maestros on this WCB only |

### Subroutine Numbers

- **Range:** 0-127 (the Maestro's own limit; from 7.0 a higher number is never sent)
- **0:** Typically used as "neutral" or "home" position
- **1-127:** Your custom sequences

### The comma spelling

`;M<dev>,<n>` means exactly the same thing as `;M<dev><n>` — `;M1,1` is identical to `;M11`. The comma form exists because it also accepts a parameter:

```
;M1,4,2000        // subroutine 4, with 2000 pushed onto the Maestro's stack
```

> **📝 After the comma, a number is a subroutine and a name is a verb.** That's the whole rule.

### Command Examples

**Trigger Maestro 1, sequence 1:**
```
;M11
```

**Trigger Maestro 2, sequence 5:**
```
;M25
```

**Trigger all Maestros, sequence 4:**
```
;M04
```

**Trigger local Maestros only, sequence 2:**
```
;M92
```

---

## Native Servo Verbs

Beyond triggering scripts, the WCB speaks the Pololu servo protocol directly — so you can position channels, set motion limits, and read state without writing a Maestro script at all.

```
;M<dev>,<verb>[,args]
```

`<dev>` is a Maestro ID **1–8**, or `0` for all, or `9` for all local.

### Motion

| Verb | Description | Range |
|---|---|---|
| `setTarget,<ch>,<val>` | Move channel `<ch>` to a target position | `<val>` 0–16383 (quarter-microseconds) |
| `setSpeed,<ch>,<val>` | Speed limit for that channel | 0–16383 (0 = unlimited) |
| `setAccel,<ch>,<val>` | Acceleration limit for that channel | 0–255 (0 = unlimited) |
| `goHome` | Send all channels to their home positions | — |
| `stopScript` | Stop the Maestro script that's running | — |
| `sub,<n>[,<param>]` | Run subroutine `<n>`, optional parameter | `<n>` 0–127, `<param>` 0–16383 |

```
;M2,setTarget,0,6000      // Maestro 2, channel 0 → 6000 (≈1500 µs, centre)
;M2,setSpeed,3,10         // slow channel 3 right down
;M2,setAccel,3,20         // and ease it in and out
;M2,goHome                // everything back to home
;M0,goHome                // every Maestro in the system, home
```

> **💡 Position units are quarter-microseconds.** A typical servo centre of 1500 µs is `6000`. A usual range is roughly `4000`–`8000` (1000–2000 µs) — check your servo before driving to the extremes.

> **⚠️ A bad verb or argument is rejected outright** — nothing is sent to the Maestro. This is deliberate: a malformed servo packet is worse than no packet.

### Reading Values Back

Three verbs ask the Maestro a question. The answer arrives a few milliseconds later and is stored in a **RAM variable** (not saved to NVS) that [`IF`](Variables-and-Conditionals) can read.

| Verb | Result variable | Contents |
|---|---|---|
| `getPosition,<ch>` | `m<dev>pos<ch>` | Channel position, 0–16383 |
| `getMovingState` | `m<dev>moving` | `0` = settled, `1` = still moving |
| `getErrors` | `m<dev>err` | Error flags — **cleared on read** |

Queries are **asynchronous**, so the query and the `IF` that reads it must be **separate triggers**. `IF` evaluates the moment its chain is invoked, so the reply has to have already arrived:

```
step 1:   ;M2,getMovingState
step 2:   IF,m2moving=0^;SEQnextmove
```

Trigger step 2 after step 1 — from your controller, a timer, or the next cue. Roughly 5 ms is enough.

> **⚠️ Never `;w`-wrap a query.** Issue it from the board that wants the answer:
>
> ```
> ;M2,getMovingState        ✅ auto-forwards to the host; the answer comes back HERE
> ;W3,;M2,getMovingState    ❌ the reply lands on WCB 3 and is stranded there
> ```
>
> Cross-board queries route themselves. The `;w` wrapper is for *commands*, not questions.

**Query IDs are 1–8 only** — `0` (all) and `9` (all local) can't be queried, because several Maestros would answer into the same variable.

### A worked example

Wait for a dome to finish moving before firing the next cue:

```
?SEQ,SAVE,domecheck,;M2,getMovingState
?SEQ,SAVE,domenext,IF,m2moving=0^;SEQopenpanels

;SEQdomecheck
;T50,;SEQdomenext          // 50 ms later, act on the answer
```

---

## Configuration

### Setting Up the Maestro Routing Table

All WCBs in the system need to know where each Maestro is located. This is done with the `?MAESTRO` command.

**Format:**
```
?MAESTRO,Mx:WxSy:baud,...
```

**Parameters:**
- `Mx` = Maestro ID (1-9)
- `WxSy` = WCB number and serial port where this Maestro is physically connected
- `baud` = Baud rate for that serial port

**Example — Three Maestros across two WCBs:**
```
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600
```

This tells the WCB:
- Maestro 1 is on WCB2, Serial1, at 115200 baud
- Maestro 2 is on WCB2, Serial2, at 115200 baud
- Maestro 3 is on WCB3, Serial1, at 57600 baud

**What this does automatically:**
- Sets each Maestro's serial port to the specified baud rate
- Disables broadcast input and output on all Maestro ports
- Saves configuration to NVS

> **📝 Note:** Run this command on **every WCB** in the system so they all know the full routing table.

---

### Viewing Maestro Configuration

```
?MAESTRO,LIST
```

**Example output:**
```
--- Maestro Configuration ---
Maestro 1: WCB2 S1 at 115200 baud
Maestro 2: WCB2 S2 at 115200 baud
Maestro 3: WCB3 S1 at 57600 baud
--- End of Maestro Configuration ---
```

---

### Clearing Maestro Configuration

**Remove a single Maestro:**
```
?MAESTRO,CLEAR,M1
```

**Remove all Maestros:**
```
?MAESTRO,CLEAR,ALL
```

Clearing a Maestro re-enables broadcast on its serial port and restores the baud rate to 9600.

---

### Legacy Commands (Still Supported)

These commands from earlier firmware versions still work but are less flexible than `?MAESTRO`:

| Legacy | Current Equivalent | Description |
|--------|--------------------|-------------|
| `?MAESTRO_ENABLE` | `?MAESTRO,ENABLE` | Sets Serial1 to 57600 baud for quick Maestro testing |
| `?MAESTRO_DISABLE` | `?MAESTRO,DISABLE` | Restores Serial1 to its previously saved baud rate |
| `?MAESTRO_LIST` | `?MAESTRO,LIST` | List all configured Maestro mappings |
| `?MAESTRO_CLEAR,x` | `?MAESTRO,CLEAR,x` | Clear Maestro configuration by ID |
| `?MAESTRO_DEFAULT` | `?MAESTRO,CLEAR,ALL` | Clear all Maestro configurations |

---

### Complete Setup Example

**Three-board system with three Maestros:**

WCB1 (no Maestro, controller board):
```
?HW24^?WCB1^?WCBQ3^?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600^?REBOOT
```

WCB2 (Maestro 1 on S1, Maestro 2 on S2):
```
?HW24^?WCB2^?WCBQ3^?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600^?REBOOT
```

WCB3 (Maestro 3 on S1):
```
?HW24^?WCB3^?WCBQ3^?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600^?REBOOT
```

> **📝 Note:** All boards get the same `?MAESTRO` routing table. The WCB uses it to know where to send any `?M` command it receives.

---

## Usage Examples

### Example 1: Single Maestro Control

**Hardware:** WCB2 with Maestro 1 on S1

**Configuration (all boards):**
```
?MAESTRO,M1:W2S1:115200
```

**Command:**
```
;M11
```

**Result:** Maestro 1 on WCB2 executes sequence 1.

---

### Example 2: Multi-Maestro Broadcast

**Hardware:**
- WCB2: Maestro 1 on S1 (dome panels)
- WCB2: Maestro 2 on S2 (body panels)
- WCB3: Maestro 3 on S1 (utility arms)

**Configuration (all boards):**
```
?MAESTRO,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600
```

**Command:**
```
;M05
```

**Result:** All three Maestros execute sequence 5 simultaneously.

---

### Example 3: Specific Maestro Control

**Command:**
```
;M12
```

**Result:** Only Maestro 1 executes sequence 2. WCB2 receives the command via ESP-NOW and executes it on Serial1.

---

### Example 4: Return to Home Position

**Command:**
```
;M00
```

**Result:** All Maestros execute sequence 0 (home position).

---

### Example 5: Chained Timed Sequence

**Command:**
```
;M11^;T2000^;M12^;T3000^;M10
```

**Result:**
1. Maestro 1 executes sequence 1
2. Wait 2 seconds
3. Maestro 1 executes sequence 2
4. Wait 3 seconds
5. Maestro 1 returns to neutral

---

### Example 6: Multi-Board Choreography

**Command:**
```
;M11^;T500^;M21^;T500^;M31^;T2000^;M00
```

**Result:**
1. Maestro 1 sequence 1 (dome opens)
2. Wait 0.5 seconds
3. Maestro 2 sequence 1 (body panels open)
4. Wait 0.5 seconds
5. Maestro 3 sequence 1 (arms deploy)
6. Wait 2 seconds
7. All Maestros return to neutral

---

### Example 7: Stored Maestro Sequences

**Store complex sequence:**
```
?SEQ,SAVE,dome_wave,;M11^;T2000^;M12^;T1000^;M10
```

**Recall:**
```
;SEQdome_wave
```

---

## Technical Details

### Maestro Protocol

WCB uses the **Pololu Protocol** to communicate with Maestros:

**Command format:**
```
0xAA, <device_id>, 0x27, <script_number>
```

**Example (Maestro ID 1, Script 5):**
```
0xAA, 0x01, 0x27, 0x05
```

The `device_id` in the protocol matches the Maestro ID configured in Maestro Control Center.

### Baud Rate Considerations

**115200 (Recommended):**
- Faster communication
- Modern standard
- Requires hardware serial (Serial1-2) for reliability at this speed

**57600:**
- Maestro's traditional default setting
- More reliable over longer cable runs
- Works on software serial (Serial3-5)

**Changing Maestro baud rate:**
1. Open Maestro Control Center
2. Serial Settings tab
3. Set "Baud Rate"
4. Click "Apply Settings"
5. Update your `?MAESTRO` command to match

### ESP-NOW Integration

When a Maestro command targets a remote WCB:
1. Command parsed on receiving WCB
2. WCB looks up Maestro ID in routing table
3. If target WCB is remote, formatted as ESP-NOW message
4. Target WCB receives and executes on its local serial port
5. Total latency: ~5-15ms

### Script Number Limitations

- **Range:** 0-127 in every form — `;M1127`, `;M1,127` and `;M1,sub,127`
- A subroutine above 127 is not sent: in a Maestro frame it would read as a different command (7.0)

---

## Best Practices

### Planning Your Maestro Setup

**1. Assign Maestro IDs logically:**
```
Maestro 1: Dome (Kyber raw packets — must be ID 1 or 2 if using Kyber)
Maestro 2: Body panels (Kyber raw packets — must be ID 1 or 2 if using Kyber)
Maestro 3: Utility arms (command-only — any ID 3+ works)
```

**2. Match baud rates carefully:**
- Set baud rate in both Maestro Control Center AND the `?MAESTRO` command
- Use 115200 on hardware serial ports (S1-S2) for best performance
- 57600 is safer for software serial ports (S3-S5) or long cables

**3. Always define sequence 0 as home position** for easy reset and troubleshooting.

**4. Run `?MAESTRO` on every WCB** — all boards need the full routing table.

### Command Best Practices

**Test individual Maestros before broadcast:**
```
;M11  // Test Maestro 1
;M21  // Test Maestro 2
;M31  // Test Maestro 3
;M00  // All home
;M01  // Test broadcast
```

**Use stored commands for complex sequences:**
```
?SEQ,SAVE,show,;M11^;T2000^;M21^;T2000^;M31^;T3000^;M00
```

**Cascading effect with timing:**
```
;M11^;T1000^;M21^;T1000^;M31
```

---

## Troubleshooting

### Maestro Not Responding

**Symptom:** Command sent but no servo movement

**Solutions:**
- ✅ Run `?MAESTRO,LIST` to verify routing table
- ✅ Verify serial port baud rate matches Maestro: `?config`
- ✅ Check physical TX/RX connections (TX → RX)
- ✅ Verify Maestro device ID matches ID in `?MAESTRO` command
- ✅ Test Maestro with Maestro Control Center
- ✅ Check Maestro is set to Pololu Protocol
- ✅ Verify Maestro is powered (6V typical for servos)
- ✅ Enable debug: `?DEBUG,ON`

### Wrong Maestro Responds

**Solutions:**
- ✅ Check Maestro device IDs in Maestro Control Center
- ✅ Run `?MAESTRO,LIST` to review routing table
- ✅ Check for duplicate IDs across Maestros

### Broadcast Not Working

**Symptom:** Some Maestros respond, others don't

**Solutions:**
- ✅ Test each Maestro individually first
- ✅ Verify `?MAESTRO` routing table is set on ALL WCBs: `?config`
- ✅ Check all WCBs have same ESP-NOW password and MAC octets
- ✅ Ensure all WCBs are powered and within range

### Sequence Not Executing

**Solutions:**
- ✅ Verify script number exists in the Maestro
- ✅ Test script in Maestro Control Center
- ✅ Check servo power supply (6V typical)
- ✅ Look for script errors in Maestro

### Garbled Communication

**Solutions:**
- ✅ Verify baud rates match exactly on both sides
- ✅ Check ground connection between WCB and Maestro
- ✅ Use hardware serial (S1-S2) for 115200 baud
- ✅ Move cables away from servo power lines

---

## Related Topics

- **[Kyber Support](Kyber-Support)** - Maestro with Kyber integration
- **[Command Reference](Command-Reference)** - All Maestro commands
- **[Timer Commands](Timer-Commands)** - Timed Maestro sequences
- **[Stored Commands](Stored-Commands)** - Saving Maestro routines
- **[Serial Communication](Serial-Communication)** - Serial port configuration

---

**Navigation:** [← Kyber Support](Kyber-Support) | [Home](Home) | [PWM Passthrough →](PWM-Passthrough)