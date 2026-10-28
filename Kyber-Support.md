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
- [Legacy Commands](#legacy-commands)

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
- ✅ **Maestro communication forwarding** - Bridges Kyber's Maestro port to one or more physical Maestro controllers
- ✅ **Low-latency serial forwarding** - Dedicated FreeRTOS task for minimal delay
- ✅ **Flexible port assignment** - Kyber port and all Maestro ports are user-configurable
- ✅ **Multi-Maestro support** - Up to 9 Maestros across your WCB network, all managed from a single Kyber command
- ✅ **Automatic port configuration** - Baud rates and broadcast settings applied automatically
- ✅ **Transparent bridging** - Raw data forwarding maintains protocol integrity
- ✅ **Wireless Maestro control** - ESP-NOW enables remote Maestro operation

### Important Notes

> **⚠️ ESP-NOW Required:** Kyber support requires ESP-NOW to be enabled. It does not work in serial-only mode.

> **📝 Port Reservation:** The Kyber port and all configured Maestro ports are reserved automatically and cannot be used for PWM or normal serial communication.

> **⚠️ The Kyber port must be Serial1 or Serial2 (7.0).** S3–S5 are software serial and can't receive the Kyber's 115200, so `?KYBER,LOCAL` refuses them.

---

## Kyber Modes

The WCB handles Kyber serial strings by default — no configuration is required for MarcDuino-style commands. If you want to utilize the Maestro capability of the Kyber through the WCB, proceed with the configuration below.

### Kyber Local Mode

**Use when:** The Kyber Control System is physically connected to this WCB, and you want to forward Maestro commands to one or more Maestros (on this WCB or remote WCBs).

**Configuration format:**
```
?KYBER,LOCAL,Sx,Mx:WxSy:baud,...
```

**Parameters:**
- `Sx` = Serial port the Kyber Maestro output is connected to on this WCB — `S1` or `S2`
- `Mx` = Maestro ID (1-9)
- `WxSy` = Target WCB number and serial port for that Maestro
- `baud` = Baud rate for that Maestro's serial port

**Example — Kyber on S2, two Maestros on WCB2, one on WCB3:**
```
?KYBER,LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600
```

**What this does automatically:**
- Sets the Kyber port (S2) to 115200 baud and disables broadcast input/output
- Sets each Maestro's serial port to the specified baud and disables broadcast input/output
- Generates copy-paste setup commands for all other WCBs in the system
- Reboots to apply

**Port rules (7.0):**
- Kyber LOCAL takes **only its own port**. The other hardware port is an ordinary port — use it for a Maestro, another device or PWM.
- `?KYBER,LOCAL` refuses a port that a device (HCR, MP3 Trigger, DFPlayer, WLED), PWM or a local Maestro already uses — and `?MAESTRO` refuses the Kyber port — so the Kyber and a Maestro can never share one port.
- `?KYBER,LOCAL` with no port keeps a local Kyber where it is (S2 for a board that isn't Kyber local yet).

**The target list (7.1.2):**
- The Maestros you list are the Kyber's targets. A Maestro added afterwards gets its own target; that's true whether you type it with `?MAESTRO`, on this board or another, or the board learns it from another board's WDP announcement. `?MAESTRO,CLEAR` removes it again.
- A Maestro your list leaves out stays out. Before 7.1.2, learning one Maestro over WDP could add every other Maestro in the board's table.

**Boot message:**
```
Kyber is Local
Kyber targeting mode: Enabled
Kyber_Local Task Created
```

---

### Kyber Remote Mode

**Use when:** This WCB has a Maestro physically connected to it, and that Maestro has ID 1 or 2. These Maestros receive raw Pololu binary packets forwarded from the Kyber board via ESP-NOW.

> **📝 Note:** Only Maestros with ID 1 or 2 require `?KYBER,REMOTE`. Maestros with ID 3 or higher are controlled via standard `;M` commands — they do not need `?KYBER,REMOTE` set.

**Configuration:**
```
?KYBER,REMOTE
```

This is typically applied automatically by the copy-paste commands generated when you run `?KYBER,LOCAL` or `?KYBER,LIST` on the Kyber board.

**Boot message:**
```
Kyber is Remote
Kyber_Remote Task Created
```

---

### Viewing Kyber Configuration

Use `?KYBER,LIST` to display the current Kyber configuration and generate copy-paste setup commands for all WCBs in the system.

**Command:**
```
?KYBER,LIST
```

**Example output:**
```
--- Kyber Configuration ---
Kyber is Local
Targeting mode: Enabled

Kyber Targets:
  Maestro 1 -> WCB2 S1
  Maestro 2 -> WCB2 S2
  Maestro 3 -> WCB3 S1

──────────────────────────────────────────────────────
COPY-PASTE SETUP COMMANDS:
──────────────────────────────────────────────────────

WCB1 (this board):
?KYBER,LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600

WCB2:
?KYBER,REMOTE^?MAESTRO,S1,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600^?reboot

WCB3:
?MAESTRO,S1,M3:W3S1:57600,M1:W2S1:115200,M2:W2S2:115200^?reboot
──────────────────────────────────────────────────────
```

> **📝 Note:** WCB3 does not get `?KYBER,REMOTE` in this example because it only hosts Maestro ID 3. Only WCBs hosting Maestro ID 1 or 2 need `?KYBER,REMOTE`.

---

### Clearing Kyber Configuration

**Remove Kyber settings:**
```
?KYBER,CLEAR
```

**Result:**
- Removes Kyber mode and target settings from NVS
- Gives the Kyber port back — 9600 baud, broadcast input and output on — unless a Maestro or another device is configured there, in which case it keeps its settings
- Leaves Maestro configurations in place; clear those with `?MAESTRO,CLEAR,ALL`
- Requires reboot to take effect

Moving the Kyber to the other port, or switching the board to `?MAESTRO,REMOTE`, gives the old Kyber port back the same way.

---

## Hardware Setup

### Kyber Local Setup

**Complete System Architecture:**

```
+-------------------------------------+
|      RC Transmitter (in hand)       |
|          FrSky/sBus capable         |
+----------------+--------------------+
                 | sBus signal
                 v
+-------------------------------------+
|     Kyber Control System Board      |
|   (RC Expansion - Button Mapper)    |
|                                     |
|  Maestro Port -> WCB Serial2        |
|  MarcDuino Port -> WCB Serial3-5   |
+-------------------------------------+
                 |
                 v
+-------------------------------------+    +----------------------+
|           WCB1 (Kyber Board)        |    |       WCB2           |
|    (Communication Hub)              |    |                      |
|                                     |    |  Serial1 <-> Maestro 1|
|  Serial2 <-> Kyber Maestro Port     |    |  Serial2 <-> Maestro 2|
|  Serial3-5 <-> Kyber MarcDuino      |    |                      |
+-------------------------------------+    +----------------------+
```

**Physical connections:**

| From | To | Notes |
|------|-----|-------|
| RC Receiver sBus | Kyber sBus input | FrSky or compatible |
| Kyber Maestro TX | WCB Serial2 RX | Baud: 115200 |
| Kyber Maestro RX | WCB Serial2 TX | Baud: 115200 |
| WCB2 Serial1 TX | Maestro 1 RX | Baud: 115200 |
| WCB2 Serial2 TX | Maestro 2 RX | Baud: 115200 |
| Kyber MarcDuino | WCB Serial3-5 | Baud: 9600 typical |

> **⚠️ TX -> RX, RX -> TX:** Remember TX from one device connects to RX of the other!

---

### Kyber Remote Setup

**System diagram:**

```
+------------------+  ESP-NOW  +----------------------+
|  WCB1 (Kyber)    |<--------->|  WCB2 (Maestro 1+2)  |
|                  |           |                      |
|  S2 <- Kyber     |           |  S1 <-> Maestro 1    |
|  S3-5 <- MarcDuino|          |  S2 <-> Maestro 2    |
+------------------+           +----------------------+
                                         ^
                                    ESP-NOW (;M commands)
                                         v
                               +----------------------+
                               |  WCB3 (Maestro 3)    |
                               |                      |
                               |  S1 <-> Maestro 3    |
                               +----------------------+
```

**WCB1 (Kyber board):** Runs `?KYBER,LOCAL` — has Kyber physically connected

**WCB2 (Maestro IDs 1 & 2):** Runs `?KYBER,REMOTE` — receives raw Pololu packets from Kyber

**WCB3 (Maestro ID 3+):** Runs `?MAESTRO,LOCAL` only — receives standard `;M` commands, no raw packets needed

---

## Configuration

### Step-by-Step Setup

The simplest approach is to configure everything from the Kyber board in a single command.

**Step 1: Run the KYBER,LOCAL command on WCB1**
```
?KYBER,LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600
```

This will:
- Configure WCB1
- Print copy-paste commands for WCB2 and WCB3
- Reboot WCB1

**Step 2: Copy and paste the generated commands to each remaining WCB**

The output will look like:
```
WCB2:
?KYBER,REMOTE^?MAESTRO,S1,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600^?reboot

WCB3:
?MAESTRO,S1,M3:W3S1:57600,M1:W2S1:115200,M2:W2S2:115200^?reboot
```

**Step 3: Verify on each board**
```
?config
```

---

### Manual Step-by-Step Setup

If you prefer to configure each board manually:

**WCB1 (Kyber board):**
```
?KYBER,LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600
```

**WCB2 (hosts Maestro ID 1 and 2 — needs KYBER,REMOTE):**
```
?KYBER,REMOTE^?MAESTRO,S1,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600^?reboot
```

**WCB3 (hosts Maestro ID 3 only — no KYBER,REMOTE needed):**
```
?MAESTRO,S1,M3:W3S1:57600,M1:W2S1:115200,M2:W2S2:115200^?reboot
```

> **📝 Note:** All WCBs need the full Maestro routing table so they know where to forward any `;M` command they receive.

---

### Baud Rate Notes

> **📝 Note:** The Kyber port baud rate is automatically set to 115200 when you run `?KYBER,LOCAL`. Each Maestro port baud rate is set to whatever you specify in the command. Match the baud rate to your Maestro's configured baud rate.

**Recommended baud rates:**

| Port | Device | Recommended Baud |
|------|--------|-----------------|
| Kyber port (S1 or S2) | Kyber Maestro output | 115200 |
| Maestro port (e.g. S1) | Pololu Maestro | 115200 (newer) or 57600 (older) |
| MarcDuino port (S3-5) | Kyber MarcDuino output | 9600 |

Check your Maestro's configured baud rate in Maestro Control Center under Serial Settings.

---

## How It Works

### FreeRTOS Task Architecture

When Kyber Local mode is enabled, WCB creates a dedicated FreeRTOS task for low-latency data forwarding between the Kyber port and the local Maestro port(s).

**Kyber Local Task:**
```cpp
void KyberLocalTask(void *pvParameters) {
    while (true) {
        forwardMaestroDataToLocalKyber();  // Local Maestro port -> Kyber port
        forwardDataFromKyber();             // Kyber port -> Local Maestro port(s)
        vTaskDelay(pdMS_TO_TICKS(5));
    }
}
```

**Kyber Remote Task** (on WCBs with Maestro ID 1 or 2):
```cpp
void KyberRemoteTask(void *pvParameters) {
    while (true) {
        forwardMaestroDataToRemoteKyber();  // Local Maestro port -> ESP-NOW
        vTaskDelay(pdMS_TO_TICKS(5));
    }
}
```

### Data Flow

**Local Maestros (same WCB as Kyber):**
```
Kyber Maestro port -> WCB Kyber port -> Local Maestro serial port -> Maestro
Maestro -> Local Maestro serial port -> WCB Kyber port -> Kyber
```

**Remote Maestros with ID 1 or 2 (raw Pololu packet forwarding):**
```
Kyber -> WCB Kyber port -> ESP-NOW raw packet -> Remote WCB Maestro port -> Maestro
Maestro -> Remote WCB Maestro port -> ESP-NOW raw packet -> Kyber port
```

**Remote Maestros with ID 3+ (standard command routing):**
```
;Mx command received -> WCB looks up Maestro routing table -> sends ESP-NOW to target WCB -> target executes on local Maestro port
```

### Buffer Management

- **Buffer size:** 64 bytes per transfer
- **Update rate:** Every 5ms (200Hz)
- **Protocol:** Raw byte forwarding for IDs 1-2, command-based for IDs 3+
- **Latency:** <1ms local, ~5-10ms remote

---

## Usage Examples

### Example 1: Single WCB with Local Maestro

**Hardware:**
- WCB1 with Kyber on S2 and Maestro on S1

**Configuration:**
```
?KYBER,LOCAL,S2,M1:W1S1:115200
```

**Result:** Kyber on S2 forwards Maestro traffic to S1 on the same board.

---

### Example 2: Kyber in Body, Maestros in Dome and Body

**Hardware:**
- WCB1: Kyber on S2
- WCB2: Maestro 1 on S1 (dome), Maestro 2 on S2 (body panels)
- WCB3: Maestro 3 on S1 (utility arms)

**Run on WCB1:**
```
?KYBER,LOCAL,S2,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600
```

**Copy generated commands to WCB2:**
```
?KYBER,REMOTE^?MAESTRO,S1,M1:W2S1:115200,M2:W2S2:115200,M3:W3S1:57600^?reboot
```

**Copy generated commands to WCB3:**
```
?MAESTRO,S1,M3:W3S1:57600,M1:W2S1:115200,M2:W2S2:115200^?reboot
```

**Trigger Maestro 1 sequence 1 from any WCB:**
```
;M11
```

---

### Example 3: Checking Current Setup

```
?KYBER,LIST
```

This shows your current Kyber configuration and regenerates the copy-paste commands for all WCBs — useful if you need to reconfigure a replacement board.

---

### Example 4: Stored Kyber Commands

**Store a complex sequence:**
```
?SEQ,SAVE,dome_wave,:SE05^:PH^;T1000,:PS3^;T2000,:PS0
```

**Recall:**
```
;SEQdome_wave
```

---

## Technical Details

### Port Priority System

Kyber ports take highest priority. At boot, configured Kyber and Maestro ports are reserved before anything else:

```
Serial2: Reserved for Kyber (broadcast disabled)
Serial1: Reserved for Maestro (broadcast disabled)
```

**Priority order:**
1. Kyber ports (Kyber port + all Maestro ports)
2. PWM passthrough
3. Normal serial communication

> **📝 From 7.0, conflicts are refused when you configure them**, rather than settled by priority at boot: the Kyber, Maestros, other devices and PWM each refuse a port another one already holds, and the message names the owner. PWM is refused only on the Kyber's own port (Kyber LOCAL) or S1 (Maestro REMOTE).

### NVS Storage

Kyber settings are stored in the `kyber_settings` NVS namespace:
- `K_Location` — local / remote / (empty)
- `K_Port` — Kyber serial port number
- `K_Targets` — JSON-style list of Maestro targets

### Performance Characteristics

**Local mode (same WCB):**
- Latency: <1ms typical
- Throughput: Limited only by serial baud rate

**Remote mode (Maestro ID 1-2, raw packets):**
- Latency: 5-15ms typical
- ESP-NOW transmission overhead

**Remote mode (Maestro ID 3+, command routing):**
- Latency: 5-15ms typical
- Identical to normal ESP-NOW command delivery

---

## Troubleshooting

### No Maestro Response

**Symptom:** Kyber commands sent but Maestro doesn't respond

**Solutions:**
- ✅ Run `?KYBER,LIST` to verify configuration
- ✅ Check baud rate matches Maestro (57600 or 115200)
- ✅ Verify TX/RX connections (TX -> RX)
- ✅ Test Maestro directly (bypass WCB)
- ✅ Enable debug: `?DEBUG,ON`

### Wrong Maestro Responds

**Symptom:** Different Maestro than intended moves

**Solutions:**
- ✅ Verify Maestro device IDs in Maestro Control Center match IDs in your `?KYBER,LOCAL` command
- ✅ Run `?KYBER,LIST` to review routing table
- ✅ Test individual Maestros: `;M11`, `;M21`, etc.

### Remote Mode Not Forwarding

**Symptom:** Local Kyber works but remote Maestro doesn't respond

**Solutions:**
- ✅ Verify WCBs with Maestro ID 1 or 2 have `?KYBER,REMOTE` set: `?config`
- ✅ Verify all WCBs have the Maestro routing table set: `?MAESTRO,LIST`
- ✅ Check ESP-NOW configuration (password, MAC octets) matches on all boards
- ✅ Test basic ESP-NOW: `;W2Test`
- ✅ Check remote board shows "Kyber_Remote Task Created" at boot

### Port Conflicts

**Symptom:** PWM or other features interfere with Kyber

**Solutions:**
- ✅ Kyber ports take priority — don't configure PWM on Kyber or Maestro ports (7.0 refuses it with a message naming the owner)
- ✅ Clear PWM mappings if conflict: `?MAP,PWM,CLEAR,ALL`
- ✅ Check boot message shows ports reserved correctly

### Intermittent Operation

**Solutions:**
- ✅ Check power supply stability and ground connections
- ✅ Verify ESP-NOW signal strength (remote mode)
- ✅ Check for loose connectors on Kyber and Maestro serial connections

---

## Legacy Commands

The following older command formats are still supported but the comma-separated formats shown above are preferred for new configurations.

| Legacy | Current Equivalent |
|--------|--------------------|
| `?KYBER_LOCAL` | `?KYBER,LOCAL` |
| `?KYBER_REMOTE` | `?KYBER,REMOTE` |
| `?KYBER_CLEAR` | `?KYBER,CLEAR` |
| `?KYBER_LIST` | `?KYBER,LIST` |

---

## Related Topics

- **[Maestro Control](Maestro-Control)** - Maestro without Kyber
- **[Serial Communication](Serial-Communication)** - Serial port configuration
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Wireless messaging
- **[Command Reference](Command-Reference)** - Full command reference

---

**Navigation:** [← ESP-NOW Communication](ESP-NOW-Communication) | [Home](Home) | [Maestro Control →](Maestro-Control)