# WLED Control

The WCB can drive a **stock [WLED](https://kno.wled.ge/) node** over a wired serial port using WLED's built‑in JSON API — fire presets, set power, brightness, color, effects, and palettes from WCB sequences, the controller (NaviCore/Kyber), or the config tool. **No custom WLED firmware required**, and no extra libraries on the WCB.

Author your looks interactively in WLED's web UI; the WCB just *picks between them*.

---

## Table of Contents
- [Overview](#overview)
- [How It Works](#how-it-works)
- [Hardware Setup](#hardware-setup)
- [Configuration](#configuration)
- [Command Syntax](#command-syntax)
- [Presets — the Primary Workflow](#presets--the-primary-workflow)
- [Raw JSON Escape Hatch](#raw-json-escape-hatch)
- [Driving Multiple WLEDs](#driving-multiple-wleds)
- [Usage Examples](#usage-examples)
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
- ✅ **Compact verbs** — `;L,ON`, `;L,PS,3`, `;L,BRI,128`, etc.
- ✅ **Preset‑firing centric** — recall any preset you authored in WLED's web UI
- ✅ **Full control reachable** — color, effect, palette, plus a raw‑JSON escape hatch for *anything* WLED can do
- ✅ **Routable** — drive a WLED on another board over the mesh: `;W3,;L,PS,2`
- ✅ **Sequence‑friendly** — use `;L` inside stored sequences, timers, and `IF` conditionals
- ✅ **Persistent config** — port and baud saved to NVS
- ✅ **Backup included** — `?BACKUP` captures the WLED configuration
- ✅ **Conflict‑guarded** — the WLED port can't collide with HCR/MP3/Maestro/Kyber/PWM

### Limitations

> **📝 One WLED per WCB.** Serial is point‑to‑point — one port drives exactly one WLED. To light multiple parts of a droid, put a WLED on each WCB and address them across the mesh (see [Driving Multiple WLEDs](#driving-multiple-wleds)).

> **📝 Fire‑and‑forget.** The WCB sends commands but does **not** read WLED back. There is no state shadowing — `?WLED,STATUS` reports the WCB's local config, not WLED's live state.

> **⚠️ Effectively hardware serial only.** WLED's serial default is 115200, and software serial ports (S3–S5) are unreliable above 9600 — so the firmware **blocks** WLED at 115200 on S3–S5. Use a **hardware UART (S1 or S2)**.

---

## How It Works

WLED's serial parser accepts the **exact same JSON** you'd `POST` to `http://wled/json/state` — the full control surface, over the UART, built into stock WLED. The WCB writes one JSON object per line (newline‑terminated) to the WLED board's RX pin.

The WCB gives you **compact verbs** (`;L,ON`, `;L,PS,3`, …) that translate to that JSON for the 90% you fire from sequences, plus a **raw passthrough** (`;L,JSON,{…}`) for everything else — so the WCB never has to model WLED's entire schema.

```
;L,PS,3   ──►  WCB builds  {"ps":3}\n  ──►  WLED RX  ──►  recalls preset 3
```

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

Runtime `;L` commands only work after you've reserved a port for WLED.

### Reserve a Port

```
?WLED,PORT,S<port>:<baud>
```

**Parameters:**
- `<port>` = Serial port — use **S1 or S2** (hardware UARTs that do 115200 reliably)
- `<baud>` = `9600` / `19200` / `38400` / `57600` / `115200` — **WLED default is 115200**

**Examples:**
```
?WLED,PORT,S1:115200      // WLED on Serial1 at 115200 (recommended)
?WLED,PORT,S2:115200      // WLED on Serial2
?WLED,S1:115200           // 'PORT,' is optional — same result
```

> **⚠️ Software serial blocked at high baud:** S3–S5 are software serial. The firmware refuses WLED above 9600 on those ports and tells you to use S1/S2. Since WLED wants 115200, **WLED is a hardware‑serial feature in practice.**

**What reserving a port does automatically:**
- Sets the port to the requested baud rate (applied live)
- **Disables broadcast input and output** on that port (the port is dedicated to WLED — mesh traffic isn't fed to it, and nothing WLED sends gets re‑broadcast)
- Labels the port `WLED`
- Saves the configuration to NVS

### View Configuration

```
?WLED,LIST
```
```
---- WLED Configuration ----
  Port:  S1
  Baud:  115200
  Link:  active
```

### Status (compact)

```
?WLED,STATUS
```
```
[WLED:cfg=1,port=1,baud=115200]      // or [WLED:cfg=0] when not configured
```

### Clear Configuration

```
?WLED,CLEAR
```

**Result:**
- Removes the WLED config from NVS
- **Re‑enables broadcast input and output** on the freed port
- Restores the port to 9600 baud and clears the `WLED` label

### Port Conflict Guard

WLED can't claim a port that's already owned by another feature, and vice versa. The config is **blocked** if the port is in use by **PWM** (input or output), **MP3**, **HCR**, or **Kyber** (S1 if Kyber Local or a Maestro Remote is active; S2 if Kyber Local):

```
[WLED] S1 already in use by PWM/Kyber/MP3/HCR - config blocked
```

Re‑configuring WLED on **its own** current port is fine (and moving it to a new port releases the old one cleanly).

### Backup & Restore

`?BACKUP` automatically includes the WLED configuration:

```
?WLED,PORT,S1:115200
```

---

## Command Syntax

All runtime lighting actions use the `;L` prefix. Each one becomes a single line of WLED JSON.

| WCB Command | Action | Sent to WLED |
|---|---|---|
| `;L,ON` | Power on | `{"on":true}` |
| `;L,OFF` | Power off | `{"on":false}` |
| `;L,TOGGLE` | Toggle power | `{"on":"t"}` |
| `;L,BRI,<0-255>` | Master brightness | `{"bri":128}` |
| `;L,PS,<n>` | **Recall preset n** | `{"ps":3}` |
| `;L,COL,<RRGGBB>` | Solid color (first segment) | `{"seg":[{"col":[[255,0,0]]}]}` |
| `;L,COL,<RRGGBBWW>` | Solid color w/ white channel (RGBW) | `{"seg":[{"col":[[255,0,0,128]]}]}` |
| `;L,FX,<n>` | Effect by index (first segment) | `{"seg":[{"fx":73}]}` |
| `;L,FX,<n>,<speed>,<int>` | Effect + speed + intensity (0–255) | `{"seg":[{"fx":73,"sx":200,"ix":128}]}` |
| `;L,PAL,<n>` | Palette by index (first segment) | `{"seg":[{"pal":11}]}` |
| `;L,JSON,<{…}>` | Raw passthrough (verbatim) | *(your JSON, as‑is)* |

**Notes:**
- A leading `#` on the color hex is tolerated (`;L,COL,#FF0000`).
- `COL`, `FX`, and `PAL` apply to the **first segment (segment 0)**. For multi‑segment control, use raw JSON.
- `BRI`, effect `speed`/`intensity` are clamped to `0–255`.
- If WLED isn't configured, the command is ignored with a reminder to run `?WLED,PORT,Sx:115200` first.

---

## Presets — the Primary Workflow

The intended way to use WLED with a droid is **author looks as presets in WLED's web UI, then fire them by number** from the WCB. This keeps cue logic simple and lets you redesign a look without touching any WCB sequence.

```
;L,PS,1          // "idle" look
;L,PS,2          // "alarm" look
;L,PS,3          // "happy" look
;L,OFF           // lights out
```

Drop them straight into stored sequences and shows:

```
?SEQ,SAVE,alarm,;L,PS,2^;A,PLAY,4^;M11      // lights + sound + servo, one cue
;SEQalarm
```

---

## Raw JSON Escape Hatch

`;L,JSON,<payload>` sends the payload to WLED **verbatim** — everything after `JSON,` is passed through untouched (commas and braces included, so it is *not* field‑split). This reaches **anything WLED's JSON state API can do** that the compact verbs don't cover — multiple segments, playlists, nightlight, transitions, per‑pixel, etc.

```
;L,JSON,{"on":true,"bri":200,"seg":[{"id":0,"fx":12},{"id":1,"fx":63}]}
;L,JSON,{"nl":{"on":true,"dur":10}}                 // nightlight 10 min
;L,JSON,{"ps":5,"transition":40}                    // preset 5 w/ slow fade
```

> **💡 Same philosophy as `;H,RAW` for HCR:** compact verbs for the common cues, raw passthrough for the long tail — so the WCB never has to chase WLED's full schema.

---

## Driving Multiple WLEDs

Serial is point‑to‑point, so addressing happens at the **mesh layer**, not the serial layer.

- **One WLED per WCB port** — the normal case.
- **Reach any WLED by targeting its WCB:**
  ```
  ;W3,;L,PS,2      // fire preset 2 on WCB 3's WLED, over the mesh
  ```
- **"Controlled together" (e.g. R2 + BB8 in sync)** — broadcast/multi‑target the same command so every WCB's WLED fires the same look in lockstep. This reuses the WCB's existing fan‑out; no special support needed.

---

## Usage Examples

### Example 1: Basic Control
```
?WLED,PORT,S1:115200      // one-time setup
;L,ON
;L,BRI,150
;L,COL,0000FF             // solid blue
;L,OFF
```

### Example 2: Fire a Preset
```
;L,PS,4                   // recall the look you built in WLED's web UI
```

### Example 3: Lighting Cue Inside a Show
```
?SEQ,SAVE,wake,;L,PS,1^;T500,;A,PLAY,1^;M11
;SEQwake
// Lights to "wake" preset → 0.5s later play track 1 → run Maestro 1 sequence 1
```

### Example 4: Remote WLED Over the Mesh
```
;W2,;L,ON
;W2,;L,PS,3
;W2,;L,OFF
```

### Example 5: Two Droids in Sync (broadcast)
```
// Both R2 and BB8 (each with their own WCB + WLED) hit "alarm" together:
;L,PS,2          // broadcast — every WCB's WLED fires preset 2
```

### Example 6: Effect with Speed + Intensity
```
;L,FX,73,220,160          // effect 73, fast (sx=220), high intensity (ix=160)
;L,PAL,11                 // switch palette
```

### Example 7: Raw JSON for Something Custom
```
;L,JSON,{"on":true,"bri":255,"seg":[{"col":[[255,80,0]],"fx":66,"sx":40}]}
```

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

### Port Exclusivity

A reserved WLED port is removed from broadcast processing in both directions (output disabled, input blocked) and labeled `WLED`. No other feature (broadcast, Kyber, Maestro, MP3, HCR, PWM) can claim it while WLED owns it.

### NVS Storage

Stored in the `wled_cfg` namespace:

| Key | Value |
|-----|-------|
| `port` | Serial port number (1–5) |
| `baud` | Baud rate |
| `en` | Configured flag |

---

## Best Practices

- **Build looks as presets** in WLED's web UI and fire them with `;L,PS,n` — far cleaner in sequences than rebuilding colors/effects via JSON each time.
- **Use S1 or S2** so you get a reliable 115200 link.
- **Keep LED data off GPIO1/GPIO3** on the WLED board (GPIO2/16 is the safe choice) so the serial link survives.
- **Short, grounded wiring.** Keep the TX run short and the ground solid, especially near motor/servo power.
- **Reserve verbs for the common case, JSON for the rest** — reach for `;L,JSON,` only when a verb doesn't exist for what you need.
- **Sync droids via broadcast** rather than per‑board addressing when you want them in lockstep.

---

## Troubleshooting

### WLED Not Responding

**Symptom:** `;L` commands sent, but the lights don't react.

**Solutions:**
- ✅ Confirm `?WLED,LIST` shows the right port and `Link: active`
- ✅ Check **TX → RX** wiring and a **common ground**
- ✅ Verify the WLED board's **LED data pin is not on GPIO1/GPIO3** (the #1 cause)
- ✅ Confirm WLED's serial is at **115200** (its default)
- ✅ Make sure you used a **hardware port (S1/S2)** — S3–S5 are blocked above 9600
- ✅ Enable `?DEBUG,ON` to see `[WLED-DBG] TX -> {…}` lines confirming what's sent

### "Not configured" message

**Symptom:** `[WLED] Not configured — use ?WLED,PORT,Sx:115200 first`

**Solution:**
- ✅ Reserve a port first: `?WLED,PORT,S1:115200`

### Config Blocked

**Symptom:** `[WLED] S1 already in use by PWM/Kyber/MP3/HCR - config blocked`

**Solutions:**
- ✅ The port is owned by another feature — pick a different port, or clear the other feature first
- ✅ Run `?CONFIG` to see what's assigned where

### A Preset Doesn't Look Right

**Symptom:** `;L,PS,n` fires but the look is wrong/empty.

**Solutions:**
- ✅ Confirm the preset exists and is saved at that number in WLED's web UI
- ✅ Preset slots are WLED‑side — the WCB only sends the number

### Color/Effect Only Affects Part of the Strip

**Symptom:** `;L,COL`/`;L,FX`/`;L,PAL` only changes one section.

**Solution:**
- ✅ Those verbs target the **first segment**. For multi‑segment strips, use `;L,JSON,` with explicit segment IDs.

---

## Related Topics

- **[Command Reference](Command-Reference)** — Full `;L` and `?WLED` command list
- **[Stored Commands](Stored-Commands)** — Building lighting cues into sequences
- **[Serial Communication](Serial-Communication)** — Serial port configuration
- **[HCR Vocalizer](HCR-Vocalizer)** / **[MP3 Trigger](MP3-Trigger)** — sibling serial device modules
- **[Configuration Guide](Configuration-Guide)** — Complete setup workflow

---

**Navigation:** [← HCR Vocalizer](HCR-Vocalizer) | [Home](Home) | [PWM Passthrough →](PWM-Passthrough)
