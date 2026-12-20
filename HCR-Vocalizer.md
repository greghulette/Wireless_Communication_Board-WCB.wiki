# HCR Vocalizer

WCB firmware **6.1.0+** has **native support for the Human-Cyborg Relations
(HCR) Vocalizer** — the droid sound/emotion system that produces vocalizations
from an emotional-state model and plays WAV audio on two channels. The WCB owns
a dedicated serial link to one HCR, sends it commands, and continuously parses
its status, so you can drive the HCR from any WCB command source: the serial
ports, stored sequences, ESP-NOW from another WCB, or an RC controller.

This mirrors the WCB's [Maestro](Maestro-Control) and [MP3 Trigger](MP3-Trigger)
integrations:

| Prefix | Identifier | Purpose | Persisted |
|---|---|---|---|
| `?HCR,…` | `?` (Local Function) | configure & query | yes (NVS) |
| `;H,…` | `;` (Command Character) | runtime actions (routable / broadcastable) | no |

---

## Table of Contents
- [Overview](#overview)
- [Hardware Setup](#hardware-setup)
- [Configuration (?HCR)](#configuration-hcr)
- [Status & Queries](#status--queries)
- [Runtime Actions (;H)](#runtime-actions-h)
  - [Emotions](#emotions)
  - [Muse (idle sounds)](#muse-idle-sounds)
  - [WAV playback (channels A / B)](#wav-playback-channels-a--b)
  - [Volume & fades](#volume--fades)
  - [Numeric dispatch & raw](#numeric-dispatch--raw)
- [The WAV list](#the-wav-list)
- [Driving a remote HCR](#driving-a-remote-hcr)
- [Backup & Restore](#backup--restore)
- [Debugging](#debugging)
- [Notes & Limitations](#notes--limitations)
- [Command Summary](#command-summary)

---

## Overview

- **One HCR per WCB**, on a reserved local UART (Serial 1–5).
- The HCR library **owns both directions** on that port: it writes commands and
  parses everything the HCR sends back. Nothing else on the WCB may read or write
  it, which is why the port is dedicated.
- On the **software-serial ports S3–S5 the port cannot receive while it is
  transmitting**. The WCB therefore asks for status in a *single* frame and stays
  quiet while the answers come back. This is invisible in normal use, but it is
  why `?HCR,STATUS` never puts anything on the wire, and why a burst of `;H`
  commands can delay a poll rather than interleave with it.
- Because the port is dedicated, normal **broadcast input/output is disabled**
  on it. The one exception is the HCR's answers about its WAV list, which the WCB
  broadcasts for whoever asked (firmware from the `storage-8mb` test branch; see
  [The WAV list](#the-wav-list)).
- HCR **status is poll-based**: the WCB sends one status request on an interval
  (default 10 s) and `?HCR,STATUS` / `?HCR,GET` report the values from the last
  answer. `?HCR,REFRESH` requests one immediately. A volume you set with `;H`
  shows straight away; the next poll replaces it with the HCR's own report.
- The emotional model uses four emotions — **H**appy, **S**ad, **M**ad,
  s**C**ared — each 0–100, plus two WAV channels **A** / **B** and the
  vocalizer channel **V**.

---

## Hardware Setup

Connect the HCR to one of the WCB's serial ports (TX → HCR RX, RX → HCR TX, and
common ground). Then reserve that port for the HCR in firmware.

- Hardware UART ports (S1, S2) support the full baud range.
- Software-serial ports (S3–S5) take up to **57600 baud** (firmware 7.0+; earlier firmware allowed 9600 only). 115200 needs S1 or S2.
- The HCR's serial baud must match what you configure here.

---

## Configuration (?HCR)

| Command | Description | Example |
|---|---|---|
| `?HCR,PORT,Sx:baud` | Reserve & configure the HCR port | `?HCR,PORT,S1:9600` |
| `?HCR,POLL,<sec>` | Auto-poll interval (default 10; `OFF` to stop) | `?HCR,POLL,5` |
| `?HCR,CLEAR` | Release the HCR port | `?HCR,CLEAR` |
| `?HCR,LIST` | Show HCR configuration and link status | `?HCR,LIST` |

`baud`: 9600 / 19200 / 38400 / 57600 / 115200 (S3–S5: up to 57600 from firmware 7.0).

```
?HCR,PORT,S1:9600     // HCR on Serial1 at 9600
?HCR,POLL,5           // poll status every 5 seconds
?HCR,LIST             // show config + link
?HCR,CLEAR            // free the port again
```

Configuration is saved to NVS and restored on boot.

## Status & Queries

| Command | Description |
|---|---|
| `?HCR,STATUS` | Show cached HCR status as `[HCR:…]` |
| `?HCR,REFRESH` | Poll the HCR immediately (don't wait for the interval) |
| `?HCR,GET,<field>` | Show one cached value |

`?HCR,GET` fields:

| Field | Returns |
|---|---|
| `EMOTION,H` / `S` / `M` / `C` | Emotion level 0–100 (Happy / Sad / Mad / sCared) |
| `DURATION` | Current emote duration |
| `OVERRIDE` | Personality-chip override state |
| `MUSE` | Muse enabled state |
| `WAVCOUNT` | Number of WAV files reported |
| `PLAYING,V` / `A` / `B` | Whether a channel is playing |
| `VOL,V` / `A` / `B` | Channel volume 0–100. This one also *asks* the HCR, so the
  answer appears on the next `?HCR,GET,VOL` or `?HCR,STATUS` |
| `WAV,<n>` | *`storage-8mb` test branch.* Entry `n` of the HCR's WAV list. Not cached: it asks the HCR and prints the answer when it arrives. See [The WAV list](#the-wav-list) |

Three fields in `[HCR:…]` tell you whether what you are reading is real:

| Field | Meaning |
|---|---|
| `age` | Seconds since the HCR last answered anything. **`-1` = it has never answered** since the port was configured — check wiring and baud |
| `rx` | Replies parsed since the port was configured. Stuck at 0 alongside `age=-1` means nothing is coming back |
| `vage` | Seconds since the HCR last confirmed *all three* volumes. `-1` = not yet. A volume you just set reads back immediately but stays unconfirmed until a poll answers |

---

## Runtime Actions (;H)

`;H` commands are runtime actions — they can be sent live, stored in a sequence,
or routed to another board (see [Driving a remote HCR](#driving-a-remote-hcr)).

### Emotions

| Command | Description |
|---|---|
| `;H,STIM,e,lvl` | Stimulate emotion `e` (`H`/`S`/`M`/`C`) at `lvl` (`MOD`/`STRONG`) |
| `;H,TRIGGER,e,lvl` | Trigger (same payload as STIM) |
| `;H,OVERLOAD` | Overload vocalization |
| `;H,SETEMOTION,e,0-100` | Set an emotion level directly |
| `;H,RESETEMOTIONS` | Reset all emotions to 0 |
| `;H,OVERRIDE,0\|1` | Personality-chip emotion override off/on |
| `;H,STOPEMOTE[,NOW\|GRACEFUL]` | Stop the current emote. `NOW` (the default) cuts it off; `GRACEFUL` lets the vocalizer finish the sound it is making |

```
;H,STIM,H,STRONG        // strong happy
;H,STIM,M,MOD           // moderate mad
;H,SETEMOTION,S,40      // sad = 40
;H,RESETEMOTIONS
```

### Muse (idle sounds)

| Command | Description |
|---|---|
| `;H,MUSE` | Trigger one muse |
| `;H,MUSE,0\|1\|TOGGLE` | Disable / enable / toggle automatic muse |
| `;H,MUSE,GAP,min,max` | Set the muse gap range (seconds) |

### WAV playback (channels A / B)

| Command | Description |
|---|---|
| `;H,PLAY,A\|B,0-9999` | Play a WAV by number on channel A or B |
| `;H,PLAY,A\|B,file,FADEIN,sec` | Play and ramp 0 → current volume over `sec` |
| `;H,STOPWAV,A\|B` | Stop the WAV on a channel |

### Volume & fades

Volume and fades are **synthesized by the WCB** (non-blocking) per channel —
`V` = vocalizer, `A` / `B` = WAV channels.

| Command | Description |
|---|---|
| `;H,VOL,V\|A\|B,0-100` | Set volume directly |
| `;H,VOLUP,V\|A\|B[,step]` | Volume up (step default 5) |
| `;H,VOLDN,V\|A\|B[,step]` | Volume down (step default 5) |
| `;H,FADEIN,A\|B,sec` | Ramp 0 → current volume |
| `;H,FADEOUT,A\|B,sec` | Ramp → 0, stop the WAV, then restore the volume |
| `;H,STOP[,NOW\|GRACEFUL]` | Stop all audio and emotes. `GRACEFUL` applies to the vocalizer only — WAV channels always stop at once (use `;H,FADEOUT` to ramp one down first) |

```
;H,VOL,V,80                       // vocalizer volume 80
;H,PLAY,A,42,FADEIN,3             // fade WAV 42 in on A over 3 s
;H,FADEOUT,A,2                    // fade A out over 2 s, then stop
```

**Crossfade** two channels by fading one out while fading the other in:
```
;H,FADEOUT,A,2^;H,PLAY,B,17,FADEIN,2
```

> Fades capture/restore volume from a WCB-side **volume shadow** rather than the
> polled status (which can be a few seconds stale), so a fade always returns to
> the volume you set even between polls.

### Numeric dispatch & raw

| Command | Description |
|---|---|
| `;H,FN,fn,chan,track` | Numeric dispatch (maps an RC controller's fn / channel / track) |
| `;H,RAW,<string>` | Send a literal HCR string verbatim |

Two `fn` codes have no single-purpose verb of their own:

| `fn` | Equivalent |
|---|---|
| `20` | `;H,STOPEMOTE,GRACEFUL` |
| `21` | `;H,STOP,GRACEFUL` |

> **`;H,RAW` is verbatim, which matters for queries.** The HCR starts answering
> while the WCB is still sending, so on S3–S5 a query sent on its own often loses
> its reply. Put a throwaway query first and the real one is answered reliably:
> `;H,RAW,<QM,QVV>` rather than `;H,RAW,<QVV>`. The commands the firmware sends
> itself already do this — this only applies to raw strings you send by hand.

```
;H,RAW,<MM,QM>          // send a literal HCR string
```

---

## The WAV list

> **Firmware:** the WAV list is in the firmware built from the **`storage-8mb`** test branch. It is not in a
> release yet; on released firmware `;H,WAVLIST` answers `[HCR] Unknown ;H command: WAVLIST` and
> `?HCR,GET,WAV` prints the GET usage line. Only the board the HCR is wired to needs it. Flash the test branch
> from its Config Tool: <https://greghulette.github.io/Wireless_Communication_Board-WCB/dev/storage-8mb/Wizard/>

HCR vocalizer firmware v7 can list the WAV files on its SD card, one entry at a
time. The WCB has two ways to ask, depending on who wants the answer.

| Command | Who gets the answer |
|---|---|
| `?HCR,GET,WAV,<n>` | This board's console (USB, or a relayed console in the Config Tool). Nothing is broadcast |
| `;H,WAVLIST,<n>` | Everyone: the reply is broadcast like a line read from a serial port |

`n` is the entry's index, counting from 0 (0–9999). Find how many files there
are with `?HCR,GET,WAVCOUNT`.

**On the console**, the answer looks like this:

```
?HCR,GET,WAV,0
[HCR] WAV 0 = 0,3249,0000Leia.wav      // file number, duration in ms, file name

?HCR,GET,WAV,57
[HCR] WAV 57 = none (past the end of the list)
```

A duration of `-1` means the vocalizer found the file but won't play it. Check
its format: WAV files must be 16-bit, 44.1 kHz. If the HCR doesn't answer within 1.5 s the WCB prints
`[HCR] WAV n: no reply (the WAV list needs vocalizer firmware v7 or later)`.

**Broadcast**, for a controller or another board: `;H,WAVLIST,<n>` sends the
request, and the HCR's reply goes out exactly as the vocalizer sent it, `<` and
`>` included:

```
<QL,0,0,3249,0000Leia.wav>       // index, file number, duration in ms, name
<QL,57,-1,-1,>                   // past the end of the list
```

It goes to every serial port on the HCR's board with broadcast output on, to USB
if `?BCAST,S0` is on, and across the mesh to every other board's broadcast
ports. A controller that already talks to an HCR directly can read it with the
same code. `;H,WAVLIST` routes like any `;H` command, so a controller wired to
any board can ask (`;W2,;H,WAVLIST,0` asks WCB2's HCR).

- A reply to `;H,RAW,<QL0>` is broadcast too. On S3–S5, though, a bare query
  often loses its reply (see the note above); `;H,WAVLIST` sends `<QM,QL0>`,
  which doesn't.
- Ask for one entry at a time and wait for its reply. The WCB holds its own
  status poll for up to 1.5 s while a WAV-list reply is on its way, so the poll
  can't cut it short.
- A file name of up to about 160 characters comes through whole. A longer one
  is dropped and that entry gets no answer (one mesh packet carries 187
  characters, the reply's brackets and numbers included).
- A `^` in a file name is a problem: boards that receive the reply over the mesh
  split the line there, as they would a command chain. Rename such files.

---

## Driving a remote HCR

Because `;H` is a normal Command-Character action, you can route it to the HCR on
**another** WCB with `;W` (see [WCB-to-WCB Communication](Command-Reference#wcb-to-wcb-communication)):

```
;W2,;H,STIM,M,STRONG     // stimulate WCB2's HCR (strong mad)
```

…and you can put any `;H` action inside a [stored sequence](Stored-Commands) or
gate it with an [IF conditional](Variables-and-Conditionals):

```
?SEQ,SAVE,angry,;H,STIM,M,STRONG^;t300^;H,PLAY,A,5
IF,mood=1^;H,STIM,H,STRONG
```

---

## Backup & Restore

HCR configuration is included in `?backup` / the Config Tool's *Pull Config* as
`?HCR,PORT,…` and `?HCR,POLL,…` lines, so it restores with the rest of the
board's config and transfers to a replacement board.

---

## Debugging

```
?DEBUG,HCR,ON     // (or: dhcron)  log commands sent + periodic received status
?DEBUG,HCR,OFF    // (or: dhcroff)
```

See [Debug Mode](Debug-Mode).

---

## Notes & Limitations

- **One HCR per WCB.** For multiple HCRs, put one on each board and route with
  `;W`.
- **Status is the last poll.** `?HCR,STATUS` / `?HCR,GET` reflect the most recent
  answer; use `?HCR,REFRESH` to ask again now. Check `age` and `rx` in `[HCR:…]`
  to confirm the HCR is actually replying.
- **Volume readback needs HCR firmware v5 or later** — earlier firmware does not
  answer volume queries. Without it, `;H,VOLUP` / `;H,VOLDN` and fades step from a
  default of 50 rather than the HCR's real volume.
- The HCR port is **dedicated** — broadcast input/output is disabled on it.
  WAV-list replies are the one exception, on the `storage-8mb` test branch
  ([The WAV list](#the-wav-list)).
- **The WAV list needs HCR firmware v7 or later**, and WCB firmware from the
  `storage-8mb` test branch. Older HCR firmware doesn't answer `?HCR,GET,WAV` or
  `;H,WAVLIST`.
- `;H,RAW` is an escape hatch for any HCR string the verbs don't cover.

---

## Command Summary

| Command | Type | Purpose |
|---|---|---|
| `?HCR,PORT,Sx:baud` | config | reserve & configure the HCR port |
| `?HCR,POLL,sec\|OFF` | config | status poll interval |
| `?HCR,CLEAR` | config | release the port |
| `?HCR,LIST` | query | configuration + link status |
| `?HCR,STATUS` | query | cached status `[HCR:…]` |
| `?HCR,REFRESH` | query | poll now |
| `?HCR,GET,field` | query | one cached value |
| `?HCR,GET,WAV,n` | query | WAV-list entry n, printed here (`storage-8mb` test branch) |
| `;H,STIM\|TRIGGER,e,lvl` | runtime | stimulate an emotion |
| `;H,SETEMOTION,e,0-100` | runtime | set an emotion level |
| `;H,OVERLOAD` / `STOPEMOTE[,NOW\|GRACEFUL]` / `RESETEMOTIONS` | runtime | emote control |
| `;H,OVERRIDE,0\|1` | runtime | personality-chip override |
| `;H,MUSE[,0\|1\|TOGGLE\|GAP,min,max]` | runtime | idle sounds |
| `;H,PLAY,A\|B,file[,FADEIN,sec]` | runtime | play a WAV |
| `;H,STOPWAV,A\|B` | runtime | stop a WAV |
| `;H,VOL\|VOLUP\|VOLDN,V\|A\|B[,n]` | runtime | volume |
| `;H,FADEIN\|FADEOUT,A\|B,sec` | runtime | fades |
| `;H,STOP[,NOW\|GRACEFUL]` | runtime | stop all audio + emotes |
| `;H,FN,fn,chan,track` | runtime | numeric dispatch |
| `;H,WAVLIST,n` | runtime | WAV-list entry n, broadcast (`storage-8mb` test branch) |
| `;H,RAW,string` | runtime | literal HCR string |

See also: [Command Reference](Command-Reference) · [Maestro Control](Maestro-Control) ·
[MP3 Trigger](MP3-Trigger) · [Stored Commands](Stored-Commands).
