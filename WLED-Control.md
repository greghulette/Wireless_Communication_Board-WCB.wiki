# WLED Control

The WCB can drive **stock [WLED](https://kno.wled.ge/) nodes** over wired serial ports using WLED's built‑in JSON API — fire presets, set power, brightness, color, effects, and palettes from WCB sequences, the controller (NaviCore/Kyber), or the config tool. **No custom WLED firmware required**, and no extra libraries on the WCB.

Author your looks interactively in WLED's web UI; the WCB just *picks between them*.

> **📌 Changed in 6.2:** WLED is now **ID‑addressed**, exactly like [Maestro](Maestro-Control). Every WLED node in your droid gets a unique ID (1–9) and is driven with `;L<id>,…` from *anywhere* on the mesh. A board can host several WLEDs, and [WDP](WDP-Discovery) auto‑learns the ones hosted by other boards. The old one‑WLED‑per‑board syntax still works — see [Legacy Syntax](#legacy-syntax).

---

## Table of Contents
- [Overview](#overview)
- [The Addressing Model](#the-addressing-model)
- [Hardware Setup](#hardware-setup)
- [Configuration](#configuration)
- [Command Syntax](#command-syntax)
- [Presets — the Primary Workflow](#presets--the-primary-workflow)
- [Raw JSON Escape Hatch](#raw-json-escape-hatch)
- [Driving Multiple WLEDs](#driving-multiple-wleds)
- [Usage Examples](#usage-examples)
- [Legacy Syntax](#legacy-syntax)
- [Technical Details](#technical-details)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Related Topics](#related-topics)

---

## Overview

### What is WLED?

[WLED](https://kno.wled.ge/) is a hugely popular open‑source ESP32/ESP8266 firmware for addressable LED strips. It runs its own web UI where you build **presets** (saved looks: a color, an effect, a palette, brightness, segment layout — anything). It's increasingly common in droids for body lighting, holoprojectors, eyes, and accent LEDs.

We are **not** modifying WLED. The WCB simply *talks to* a stock WLED board over a wire.

### WCB WLED Features

- ✅ **No custom firmware** — uses WLED's built‑in serial JSON API (no "enable serial" toggle needed)
- ✅ **No library required** — built into WCB firmware
- ✅ **ID‑addressed** — `;L3,PS,2` reaches WLED 3 wherever it lives on the mesh
- ✅ **Multiple WLEDs per board** — one per serial port, up to 9 tracked system‑wide
- ✅ **Auto‑discovered** — WDP teaches every board about the WLEDs the others host
- ✅ **Preset‑firing centric** — recall any preset you authored in WLED's web UI
- ✅ **Full control reachable** — color, effect, palette, plus a raw‑JSON escape hatch for *anything* WLED can do
- ✅ **Sequence‑friendly** — use `;L` inside stored sequences, timers, and `IF` conditionals
- ✅ **Persistent config** — IDs, ports and baud saved to NVS
- ✅ **Backup included** — `?BACKUP` captures every WLED slot
- ✅ **Conflict‑guarded** — a WLED port can't collide with HCR/MP3/Maestro/Kyber/PWM

### Limitations

> **📝 One physical node per ID.** A WLED ID is exactly one device — there is exactly one slot per ID. (This differs from Maestro, where one ID can fan out to several ports.)

> **📝 Fire‑and‑forget.** The WCB sends commands but does **not** read WLED back. There is no state shadowing — `?WLED,STATUS` reports the WCB's config, not WLED's live state.

> **⚠️ Use a hardware port for WLED's default speed.** WLED's serial default is 115200, and software serial ports (S3–S5) only receive reliably up to 57600 — so the firmware **blocks** WLED above 57600 on those ports (above 9600 before firmware 7.0). Use a **hardware UART (S1 or S2)**, or set the WLED's serial speed to 57600 to use S3–S5.

---

## The Addressing Model

This is the part worth understanding before you configure anything.

Every WLED node in your droid gets a **system‑wide unique ID from 1 to 9**. That ID — not a port, not a board number — is how you address it:

```
;L3,PS,2      // preset 2 on WLED 3, wherever WLED 3 physically is
```

Each board keeps a table of up to **9 WLED slots**, and a slot is one of two kinds:

| Slot kind | Means | Stored as |
|---|---|---|
| **Local** | The node is wired to *this* board's serial port | port 1–5, host = this board |
| **Remote proxy** | The node is wired to *another* board — this board knows who hosts it | port 0, host = that WCB |

When you send `;L3,…`:

- If **WLED 3 is local**, the board writes the JSON straight out that serial port.
- If **WLED 3 is a remote proxy**, the board forwards the whole `;L3,…` command to the host board over ESP‑NOW (ETM‑ACKed), and *that* board writes it out.

```
        WCB 1                            WCB 2
   ┌──────────────┐                 ┌──────────────┐
   │ WLED 3 →     │   ESP-NOW       │ WLED 3 →     │      ┌──────────┐
;L3│ proxy: WCB2  │ ──────────────► │ local: S1    │ ───► │ WLED node│
   └──────────────┘   ";L3,PS,2"    └──────────────┘  TX  └──────────┘
```

> **⚠️ One hop only.** A `;L` command that *arrived* over the mesh is never re‑forwarded. Proxies point at the host directly, so a second hop would only ever be a loop.

### You usually don't configure the proxies

[WDP](WDP-Discovery) advertises each board's hosted WLED IDs across the mesh, and every board **auto‑adds the remote proxies it hears** — persisted, idempotent, first‑host‑wins. In practice you configure each WLED *once, on the board it's plugged into*, and every other board learns to route to it on its own.

Manual proxy configuration (below) exists for when WDP is off or you want it pinned explicitly.

---

## Hardware Setup

### Wiring

Only **one wire of signal** is needed (plus ground) — the WCB transmits and never listens:

| WCB Pin | WLED Pin | Notes |
|---------|----------|-------|
| Serial TX | RX (UART0 = GPIO3) | **TX → RX** — this is the one that matters |
| GND | GND | Required — common ground |
| (Serial RX) | (TX) | Optional / unused — WCB is fire‑and‑forget |

> **⚠️ TX → RX:** The WCB's TX connects to WLED's RX. Because the WCB never reads back, the return wire is optional.

```
┌──────────────────────────┐          ┌──────────────────────┐
│           WCB            │          │      WLED node       │
│                          │          │                      │
│  Serial1 TX ───────────────────────►  RX (GPIO3, UART0)   │
│  GND        ───────────────────────►  GND                 │
│                          │          │  LED data → GPIO2/16 │
└──────────────────────────┘          └──────────────────────┘
```

### The UART0 pin gotcha (read this first)

WLED listens for serial JSON on **UART0** — **GPIO1 (TX) / GPIO3 (RX)** — at **115200 8N1**. That's the *same* UART many builds also use for LED output.

> **⚠️ If the WLED board's LED data pin is assigned to GPIO1 or GPIO3, serial breaks.** Use a WLED build whose LED output is on a different pin. **GPIO2 or GPIO16 is the known‑good config** (and what the WCB's R2/BB8 rigs use). Check this in WLED's *Config → LED Preferences* before wiring.

### WLED‑side setup

Essentially none. The serial JSON listener is built into stock WLED and always on — there's **no toggle to flip**. Just confirm:

1. A recent WLED build, LED data **not** on GPIO1/GPIO3.
2. Default serial **115200 8N1** (WLED's default).
3. Author the presets you want to fire in WLED's web UI.

---

## Configuration

Runtime `;L` commands only work after the WLED has been registered.

### Register a WLED

```
?WLED,<id>:W<wcb>S<port>:<baud>
```

**Parameters:**

| Field | Range | Meaning |
|---|---|---|
| `<id>` | 1–9 | System‑wide WLED identifier. **Must be unique across the whole network.** |
| `W<wcb>` | 1–20 | The WCB the node is physically wired to |
| `S<port>` | S1–S5 | That board's serial port — use **S1 or S2** |
| `<baud>` | 9600 / 19200 / 38400 / 57600 / 115200 | **WLED default is 115200** |

**On the board the node is wired to** (`W<wcb>` = itself) it becomes a **local** WLED — the port is reserved and configured. Anywhere else it becomes a **remote proxy** and no local port is touched.

**Examples:**
```
?WLED,1:W1S1:115200      // on WCB1: WLED 1 is local, on S1
?WLED,2:W1S2:115200      // on WCB1: a second WLED, local, on S2
?WLED,3:W2S1:115200      // WLED 3 lives on WCB2 S1
```

> **⚠️ Software serial blocked at high baud:** S3–S5 are software serial. The firmware refuses WLED above 57600 on those ports (9600 before firmware 7.0) and tells you to use S1/S2 or 57600. Since WLED defaults to 115200, **use a hardware port unless you change the WLED's serial speed.**

**What registering a *local* WLED does automatically:**
- Sets the port to the requested baud rate (applied live)
- **Disables broadcast input and output** on that port (the port is dedicated to WLED — mesh traffic isn't fed to it, and nothing WLED sends gets re‑broadcast)
- Labels the port `WLED <id>`
- Saves the configuration to NVS

Re‑registering an ID **reuses its slot** — moving a node to a different port, changing its baud, or converting a local WLED into a remote proxy all update in place. The old port is released automatically if no other local WLED still uses it.

### View Configuration

```
?WLED,LIST
```
```
---- WLED Configuration ----
  WLED 1 : local S1 @ 115200 baud
  WLED 2 : local S2 @ 115200 baud
  WLED 3 : remote on WCB2 @ 115200 baud
```

### Status (compact)

```
?WLED,STATUS
```
```
[WLED:cnt=3]
[WLED:id=1,port=1,baud=115200]
[WLED:id=2,port=2,baud=115200]
[WLED:id=3,wcb=2,baud=115200]
```

`port=` marks a local node; `wcb=` marks a remote proxy.

### Clear Configuration

```
?WLED,CLEAR          // clear ALL WLED slots on this board
?WLED,CLEAR,<id>     // clear just one
```

**Result:** the slot(s) are removed from NVS, and any local port no longer used by a WLED gets its broadcast input/output **re‑enabled**, its baud reset to 9600, and its `WLED` label cleared.

### Port Conflict Guard

A WLED can't claim a port that's already owned by another feature, and vice versa. The config is **blocked** if the port is in use by **PWM** (input or output), **MP3**, **HCR**, or **Kyber** (S1 if Kyber Local or a Maestro Remote is active; S2 if Kyber Local):

```
[WLED] S1 already in use by PWM/Kyber/MP3/HCR - config blocked
```

Re‑configuring a WLED on **its own** current port is fine.

### Backup & Restore

`?BACKUP` automatically includes every configured slot — locals with their real port, proxies with `S0` (the port is the host's business):

```
?WLED,1:W1S1:115200
?WLED,3:W2S0:115200
```

---

## Command Syntax

All runtime lighting actions use the `;L` prefix. Each one becomes a single line of WLED JSON.

**Addressing:**

| Form | Target |
|---|---|
| `;L<id>,VERB` | The WLED with that ID — local, or routed to its host board |
| `;L,VERB` | This board's own WLED (the **lowest‑numbered local** one) |

**Verbs:**

| WCB Command | Action | Sent to WLED |
|---|---|---|
| `;L<id>,ON` | Power on | `{"on":true}` |
| `;L<id>,OFF` | Power off | `{"on":false}` |
| `;L<id>,TOGGLE` | Toggle power | `{"on":"t"}` |
| `;L<id>,BRI,<0-255>` | Master brightness | `{"bri":128}` |
| `;L<id>,PS,<n>` | **Recall preset n** | `{"ps":3}` |
| `;L<id>,COL,<RRGGBB>` | Solid color (first segment) | `{"seg":[{"col":[[255,0,0]]}]}` |
| `;L<id>,COL,<RRGGBBWW>` | Solid color w/ white channel (RGBW) | `{"seg":[{"col":[[255,0,0,128]]}]}` |
| `;L<id>,FX,<n>` | Effect by index (first segment) | `{"seg":[{"fx":73}]}` |
| `;L<id>,FX,<n>,<speed>,<int>` | Effect + speed + intensity (0–255) | `{"seg":[{"fx":73,"sx":200,"ix":128}]}` |
| `;L<id>,PAL,<n>` | Palette by index (first segment) | `{"seg":[{"pal":11}]}` |
| `;L<id>,JSON,<{…}>` | Raw passthrough (verbatim) | *(your JSON, as‑is)* |

**Notes:**
- A leading `#` on the color hex is tolerated (`;L1,COL,#FF0000`).
- `COL`, `FX`, and `PAL` apply to the **first segment (segment 0)**. For multi‑segment control, use raw JSON.
- `BRI`, effect `speed`/`intensity` are clamped to `0–255`.
- If the ID isn't configured you get `[WLED] WLED <id> not configured`. Bare `;L` with no local WLED reports `[WLED] No local WLED`.

---

## Presets — the Primary Workflow

The intended way to use WLED with a droid is **author looks as presets in WLED's web UI, then fire them by number** from the WCB. This keeps cue logic simple and lets you redesign a look without touching any WCB sequence.

```
;L1,PS,1          // "idle" look
;L1,PS,2          // "alarm" look
;L1,PS,3          // "happy" look
;L1,OFF           // lights out
```

Drop them straight into stored sequences and shows:

```
?SEQ,SAVE,alarm,;L1,PS,2^;L3,PS,2^;A,PLAY,4^;M11    // two WLEDs + sound + servo, one cue
;SEQalarm
```

Because addressing is by ID, that sequence is **identical on every board** — no `;W` wrapping, no per‑board variants.

---

## Raw JSON Escape Hatch

`;L<id>,JSON,<payload>` sends the payload to WLED **verbatim** — everything after `JSON,` is passed through untouched (commas and braces included, so it is *not* field‑split). This reaches **anything WLED's JSON state API can do** that the compact verbs don't cover — multiple segments, playlists, nightlight, transitions, per‑pixel, etc.

```
;L1,JSON,{"on":true,"bri":200,"seg":[{"id":0,"fx":12},{"id":1,"fx":63}]}
;L1,JSON,{"nl":{"on":true,"dur":10}}                 // nightlight 10 min
;L2,JSON,{"ps":5,"transition":40}                    // preset 5 w/ slow fade
```

> **💡 Same philosophy as `;H,RAW` for HCR:** compact verbs for the common cues, raw passthrough for the long tail — so the WCB never has to chase WLED's full schema.

---

## Driving Multiple WLEDs

### Several nodes on one board

Give each its own ID and its own port:

```
?WLED,1:W1S1:115200      // dome lighting
?WLED,2:W1S2:115200      // body lighting
```

```
;L1,PS,4        // dome only
;L2,PS,7        // body only
```

### Nodes spread across boards

Configure each on the board it's wired to. Every other board learns the route from WDP automatically:

```
// on WCB1:
?WLED,1:W1S1:115200
// on WCB2:
?WLED,3:W2S1:115200

// then, from ANY board:
;L1,PS,2
;L3,PS,2
```

Check what a board has learned with `?WLED,LIST` or `?WDP,LIST`.

### Everything at once

A bare broadcast still fans out — each board runs the command against its own WLED table, so one line can drive the whole droid (or two droids in sync):

```
;L1,PS,2        // broadcast — reaches WLED 1 wherever it is
```

---

## Usage Examples

### Example 1: First‑Time Setup
```
?WLED,1:W1S1:115200       // on WCB1, node wired to S1
;L1,ON
;L1,BRI,150
;L1,COL,0000FF            // solid blue
;L1,OFF
```

### Example 2: Fire a Preset
```
;L1,PS,4                  // recall the look you built in WLED's web UI
```

### Example 3: Lighting Cue Inside a Show
```
?SEQ,SAVE,wake,;L1,PS,1^;T500,;A,PLAY,1^;M11
;SEQwake
// Lights to "wake" preset → 0.5s later play track 1 → run Maestro 1 sequence 1
```

### Example 4: A WLED on Another Board
```
// No ;W wrapper needed — the ID routes itself:
;L3,ON
;L3,PS,3
;L3,OFF
```

### Example 5: Two Zones, One Cue
```
?SEQ,SAVE,alert,;L1,PS,2^;L2,PS,2^;L3,PS,2
;SEQalert                 // dome, body and a remote node all go to "alarm"
```

### Example 6: Effect with Speed + Intensity
```
;L1,FX,73,220,160         // effect 73, fast (sx=220), high intensity (ix=160)
;L1,PAL,11                // switch palette
```

### Example 7: Raw JSON for Something Custom
```
;L1,JSON,{"on":true,"bri":255,"seg":[{"col":[[255,80,0]],"fx":66,"sx":40}]}
```

---

## Legacy Syntax

Configurations written before 6.2 keep working, and old NVS data is migrated automatically on first boot.

| Legacy form | Modern equivalent |
|---|---|
| `?WLED,PORT,S<port>:<baud>` | `?WLED,1:W<self>S<port>:<baud>` — becomes **WLED 1, local** |
| `?WLED,S1:115200` | *(no longer accepted — use the ID form or `PORT,`)* |
| `;L,VERB` | Still valid — targets this board's lowest‑numbered local WLED |

> **💡 Migrating:** if you have a single WLED per board and want to keep it simple, just give each board's node a distinct ID (`1`, `2`, `3`…) and switch your sequences from `;W2,;L,PS,3` to `;L2,PS,3`. The routing wrapper is no longer needed.

---

## Technical Details

### Serial Protocol

- **Transport:** WLED's JSON state API over UART0, **115200 8N1** default.
- **Framing:** one JSON object per line; the WCB appends `\n` after each command.
- **Direction:** WCB → WLED only (fire‑and‑forget). The WCB does not parse WLED responses.

### Verb → JSON Mapping

| Verb | JSON |
|------|------|
| `ON` / `OFF` | `{"on":true}` / `{"on":false}` |
| `TOGGLE` | `{"on":"t"}` |
| `BRI,n` | `{"bri":n}` |
| `PS,n` | `{"ps":n}` |
| `COL,RRGGBB[WW]` | `{"seg":[{"col":[[r,g,b(,w)]]}]}` |
| `FX,n[,sx,ix]` | `{"seg":[{"fx":n,"sx":sx,"ix":ix}]}` |
| `PAL,n` | `{"seg":[{"pal":n}]}` |
| `JSON,…` | passthrough, verbatim |

The verb→JSON translation lives in the shared **WcbCmd** library (`WcbWled::build`) — the same code NaviCore runs, so a `;L` command produces byte‑identical JSON no matter which device built it.

### Routing Rules

- `;L<id>` on the **host** board → written to the local port.
- `;L<id>` on **any other** board → forwarded to the host over ESP‑NOW as `;L<id>,<rest>`, ETM‑ACKed.
- A `;L` that **arrived over ESP‑NOW** is never forwarded again (one‑hop cap).
- Bare `;L` never routes — it's always local, always the lowest‑numbered local WLED.

### Port Exclusivity

A reserved WLED port is removed from broadcast processing in both directions (output disabled, input blocked) and labeled `WLED <id>`. No other feature (broadcast, Kyber, Maestro, MP3, HCR, PWM) can claim it while WLED owns it.

### Slot Limits

Up to **9 slots per board** — locals and remote proxies share the pool. Exactly **one slot per WLED ID**; re‑configuring an ID reuses its slot rather than creating a duplicate. If the pool is full you'll see `[WLED] No free slots (max 9)`.

### WDP Auto‑Add

A board that hears a WDP advert naming a WLED ID it doesn't know adds a **remote proxy** for it:

- **First‑host‑wins** — an existing slot is never re‑homed to a different host.
- **Never shadows a local** — a locally configured WLED always wins over an advert.
- **Idempotent** — repeat adverts only update the baud if it changed.
- **Persisted** — the learned proxy survives reboot.

### NVS Storage

Stored in the `wled_cfg` namespace, one key group per slot:

| Key | Value |
|-----|-------|
| `w<i>_id` | WLED ID (1–9) |
| `w<i>_port` | Local serial port (1–5), or `0` for a remote proxy |
| `w<i>_wcb` | Host WCB, or `0` for local |
| `w<i>_en` | Slot configured flag |
| `w<i>_baud` | Baud rate |

The pre‑6.2 singular keys (`port` / `baud` / `en`) are migrated into slot 0 as WLED 1 on first load, then purged.

---

## Best Practices

- **Assign IDs by function, not by board** — "1 = dome, 2 = body, 3 = holo" reads better in sequences than board numbers, and survives moving a node to a different WCB.
- **Keep IDs unique network‑wide.** Two nodes sharing an ID will fight over the same slot.
- **Build looks as presets** in WLED's web UI and fire them with `;L<id>,PS,n` — far cleaner in sequences than rebuilding colors/effects via JSON each time.
- **Configure each node once, on its own board** and let WDP distribute the routes. Only pin proxies by hand if WDP is disabled.
- **Use S1 or S2** so you get a reliable 115200 link.
- **Keep LED data off GPIO1/GPIO3** on the WLED board (GPIO2/16 is the safe choice) so the serial link survives.
- **Short, grounded wiring.** Keep the TX run short and the ground solid, especially near motor/servo power.
- **Reserve verbs for the common case, JSON for the rest.**

---

## Troubleshooting

### WLED Not Responding

**Symptom:** `;L` commands sent, but the lights don't react.

**Solutions:**
- ✅ Confirm `?WLED,LIST` shows the ID on the right board and port
- ✅ Check **TX → RX** wiring and a **common ground**
- ✅ Verify the WLED board's **LED data pin is not on GPIO1/GPIO3** (the #1 cause)
- ✅ Confirm WLED's serial is at **115200** (its default)
- ✅ Make sure you used a **hardware port (S1/S2)** — S3–S5 are blocked above 57600 (9600 before firmware 7.0)
- ✅ Enable `?DEBUG,ON` to see `[WLED-DBG] TX -> {…}` lines confirming what's sent

### "WLED n not configured"

**Symptom:** `[WLED] WLED 3 not configured`

**Solutions:**
- ✅ This board has no slot for that ID. Register it, or let WDP find it — check `?WDP,STATUS` shows WDP and ETM enabled
- ✅ Confirm the host board really has it: run `?WLED,LIST` *there*
- ✅ Force a discovery round with `?WDP,POLL`

### "No local WLED"

**Symptom:** `[WLED] No local WLED — use ?WLED,<id>:W<n>S<port>:115200`

**Solution:**
- ✅ You sent a bare `;L` on a board with no locally‑wired node. Use `;L<id>` to address one elsewhere, or register a local one.

### Commands Reach the Wrong Node

**Symptom:** `;L2,…` drives the node you expected to be WLED 3.

**Solutions:**
- ✅ Duplicate IDs on the network — run `?WLED,LIST` on each board and make every ID unique
- ✅ A stale proxy from before you re‑assigned IDs: `?WLED,CLEAR,<id>` on the boards holding the wrong route, then `?WDP,POLL`

### Config Blocked

**Symptom:** `[WLED] S1 already in use by PWM/Kyber/MP3/HCR - config blocked`

**Solutions:**
- ✅ The port is owned by another feature — pick a different port, or clear the other feature first
- ✅ Run `?CONFIG` to see what's assigned where

### "No free slots (max 9)"

**Solution:**
- ✅ The board is tracking 9 WLEDs (locals + learned proxies). Drop routes you don't need with `?WLED,CLEAR,<id>`.

### A Preset Doesn't Look Right

**Solutions:**
- ✅ Confirm the preset exists and is saved at that number in WLED's web UI
- ✅ Preset slots are WLED‑side — the WCB only sends the number

### Color/Effect Only Affects Part of the Strip

**Solution:**
- ✅ Those verbs target the **first segment**. For multi‑segment strips, use `;L<id>,JSON,` with explicit segment IDs.

---

## Related Topics

- **[Command Reference](Command-Reference)** — Full `;L` and `?WLED` command list
- **[WDP — Wireless Discovery](WDP-Discovery)** — How remote WLED proxies get learned automatically
- **[Maestro Control](Maestro-Control)** — The same ID‑addressing model, for servos
- **[Stored Commands](Stored-Commands)** — Building lighting cues into sequences
- **[Serial Communication](Serial-Communication)** — Serial port configuration
- **[HCR Vocalizer](HCR-Vocalizer)** / **[MP3 Trigger](MP3-Trigger)** — sibling serial device modules

---

**Navigation:** [← HCR Vocalizer](HCR-Vocalizer) | [Home](Home) | [PWM Passthrough →](PWM-Passthrough)
