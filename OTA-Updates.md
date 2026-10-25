# OTA Firmware Updates

**Update a WCB's firmware without touching it.** No BOOT button, no reset, no download mode, no unplugging boards buried in a droid — and, by construction, **no way to brick a board.**

Two transports, one button:

- **USB serial** — the board is plugged into your computer
- **ESP-NOW relay** — the board is anywhere on the mesh, reached *through* a board that is plugged in

> **📌 New in 6.2.** This replaces the old "unplug the board, hold BOOT, flash it, put it back" routine for firmware updates. Full first-time flashing still uses the [Setup Wizard](Setup-Wizard) flasher.

---

## Table of Contents
- [Requirements](#requirements)
- [Updating from the Config Tool](#updating-from-the-config-tool)
- [Why It Can't Brick](#why-it-cant-brick)
- [The Two Transports](#the-two-transports)
- [Command Reference](#command-reference)
- [The otadata Gotcha](#the-otadata-gotcha)
- [Failure Modes](#failure-modes)
- [Troubleshooting](#troubleshooting)
- [Related Topics](#related-topics)

---

## Requirements

| Requirement | Detail |
|---|---|
| **Partition scheme** | `min_spiffs` — the board needs **two app slots** plus an otadata sector |
| **Firmware** | 6.2 or later on the target board |
| **Browser** | Chrome or Edge 89+ (Web Serial) |
| **For wireless** | One board connected over USB to act as the relay, on the same mesh as the target |

> **⚠️ The partition scheme is not optional.** OTA writes to the *inactive* app slot. A board flashed with a single-app partition table has no inactive slot and will reject the update at `BEGIN`. WCB release firmware is built with `min_spiffs` — this only bites if you compiled your own with a different scheme.

**Slot layout** (`min_spiffs`):

| Partition | Offset | Size | Purpose |
|---|---|---|---|
| nvs | `0x9000` | 20 KB | saved config |
| otadata | `0xE000` | 8 KB | **boot selector** — which app slot boots |
| ota_0 (app0) | `0x10000` | ~1.9 MB | app slot A |
| ota_1 (app1) | `0x1F0000` | ~1.9 MB | app slot B |
| spiffs | `0x3D0000` | 128 KB | the stored-sequence store (firmware 7.0+) |

The `nvs` and `otadata` offsets match the stock Arduino `default` scheme, so **your config survives** switching schemes — as long as NVS isn't erased.

> **📝 Stored sequences (7.0+) live in the `spiffs` partition**, not in NVS, and an OTA update never touches it — your sequences survive every update. Other schemes put `spiffs` somewhere else, so take a `?BACKUP` before switching schemes.

---

## Updating from the Config Tool

Each board card in the [Config Tool](Config-Tool) has an **⬆ OTA** button.

1. Connect to a board over USB (or connect a [management relay](Management-Relay) to reach the whole mesh).
2. Press **⬆ OTA** on the board you want to update.
3. The tool picks the transport for you — USB serial if that board is directly connected, wireless over ESP-NOW via the relay otherwise.
4. Watch progress; the board reboots into the new firmware when the transfer verifies.

The tool also picks the right image for the target's chip (ESP32 vs ESP32-S3) from the hardware version you configured.

> **💡 After the reboot** the tool re-pulls the board's config and re-arms the terminal automatically, so you don't need to reconnect by hand.

---

## Why It Can't Brick

This is worth understanding, because it's what makes updating a board buried in a droid a reasonable thing to do.

1. **All writes go to the inactive slot.** The app that's currently running is never overwritten.
2. **The image is verified before the boot pointer moves.** Magic bytes and a SHA-256 check run at the end of the transfer; only then does the board switch which slot boots.
3. **Any failure reverts to nothing.** An error, a timeout, a closed browser tab, a yanked cable — the session aborts and the boot pointer is left exactly where it was. Next boot: the current app.
4. **Power loss mid-write corrupts only the inactive slot.** The board still boots the app it was running.

There is no window in which the board is "half flashed and unbootable." The worst realistic outcome is *the update didn't take — try again.*

**Additional guards:**
- **Chip-family check** — pushing an ESP32 image to an ESP32-S3 (or vice versa) is rejected at `BEGIN`.
- **30-second idle timeout** — a stranded session tears itself down rather than sitting half-open.

---

## The Two Transports

### USB serial — directly connected

```
Browser ──USB──> WCB
```

The image is sent as base64 text over the serial link, ACK-paced: the board acknowledges each chunk before the browser sends the next. That pacing isn't cosmetic — USB serial has no application-level backpressure, so without it the board's receive buffer overflows while a flash write is in progress.

**Transfer speed:** the normal 115200 terminal rate makes a full image take *minutes*. So after starting, the browser raises the link to **921600** for the duration of the transfer, dropping it to roughly **30 seconds**. The rate is restored automatically on completion, abort, or timeout.

> **📝 If your browser doesn't support live serial reconfiguration**, the transfer stays at 115200 and simply takes longer. It still works.

### ESP-NOW relay — anywhere on the mesh

```
Browser ──USB──> Relay WCB ──ESP-NOW──> Target WCB
Browser <──USB── Relay WCB <──ESP-NOW── Target WCB
```

The browser drives the whole transfer end to end; the relay board is a **stateless translator** between USB lines and ESP-NOW packets. The target runs exactly the same verify-then-switch core as the USB path.

**Reliability without retransmit timers:** the target always acknowledges its current contiguous write position, even for a duplicate or out-of-order fragment.

- **Lost fragment** → the position doesn't advance → the browser notices and resends from there.
- **Lost acknowledgement** → re-sent with the next fragment.
- A silently corrupted byte can't ship, because the whole image is verified before the boot switch.

**Speed:** firmware moves 192 bytes per packet, but the Config Tool keeps several packets in flight and lets the target's acknowledged position pull them along, so a full image takes **about 3 minutes a board** on a quiet mesh — whether the relay is plugged in over USB or reached over WiFi through [Intellex](https://github.com/greghulette/Intellex/wiki/Connecting). That's still slower than a 921600 USB transfer to the board itself; it's the trade for not having to reach the board. The speed comes from the Config Tool alone, so it works with the firmware already on your relay and target boards.

> **💡 Combined with a [management relay](Management-Relay), this means one USB cable can update every board in the droid.**

### Over WiFi

From 7.0 the same `?OTALOCAL,*` lines also work over a board's [WiFi](WiFi) console (`ws://<board>/ws`), for host tools that connect that way.

---

## Command Reference

These are the wire commands the browser drives. **You don't normally type them** — they're documented for troubleshooting and for anyone building their own host tool.

### USB serial (`?OTALOCAL,*`)

| Command | Action |
|---|---|
| `?OTALOCAL,STATUS` | Print partitions, running version, session state |
| `?OTALOCAL,BAUD,<baud>` | Raise/restore the serial rate (230400 / 460800 / 921600 / 1000000, or 115200 to restore) |
| `?OTALOCAL,BEGIN,<imageSize>,<family>` | Start a session (`family`: 0 = ESP32, 1 = ESP32-S3) |
| `?OTALOCAL,DATA,<offset>,<base64>` | One in-order chunk (≤1024 bytes decoded) |
| `?OTALOCAL,END` | Verify, switch the boot slot, reboot |
| `?OTALOCAL,ABORT` | Tear down; boot slot unchanged |

**Progress markers** the host parses:

```
[OTA:BEGIN,OK|ERR,<cursor>]
[OTA:ACK,<cursor>]            ← after every accepted chunk
[OTA:NAK,<cursor>]            ← chunk rejected (gap/dup); resend from <cursor>
[OTA:END,OK|ERR]
```

> **⚠️ `?OTALOCAL,STATUS` is the useful one by hand.** It tells you which slot is running, which is available, and whether a session is stuck — without starting anything.

### ESP-NOW relay (`?OTA,*`)

Issued **to the relay board**, which forwards to the target:

```
?OTA,<SUB>,<target>,<session>,…
```

Sub-commands mirror the serial path (`BEGIN` / `DATA` / `END` / `ABORT`). The relay prints the target's acknowledgements back to USB as:

```
[OTA:ACK,<src>,<session>,<offset>,<status>]
```

---

## The otadata Gotcha

Worth knowing if you mix OTA with other flashing methods.

The boot selector lives in the `otadata` sector at `0xE000`. After an OTA the selector points at whichever slot was just written — often `ota_1`, not `ota_0`.

| Flashing method | Behaviour |
|---|---|
| **Arduino IDE upload** | Writes `boot_app0.bin` to `0xE000` every time → selector reset to `ota_0` → always boots what you just uploaded ✅ |
| **WCB Setup Wizard flasher** | Erases `0xE000` on every flash ✅ |
| **OTA** | Sets the boot slot honestly ✅ |
| **A generic esptool GUI that writes the app only** | Doesn't touch `0xE000` → selector still says "boot app1" → the board **keeps booting the old app**, or reboot-loops if that slot is empty ❌ |

> **⚠️ If you flash with a third-party esptool GUI and the board keeps running old firmware after a successful flash, this is why.** Erase otadata (write `0xFF` to `0xE000`) as part of the flash. This is separate from erasing NVS — you don't need to lose your config to fix it.

**The general rule:** every path that writes an app must also set the boot selector to the slot it wrote.

---

## Failure Modes

All of these leave the board running its current firmware.

| Condition | Result |
|---|---|
| Chip-family mismatch (ESP32 image → S3, or vice versa) | Rejected at `BEGIN` — brick guard |
| No inactive OTA slot | Rejected at `BEGIN` — wrong partition table |
| Image larger than the inactive slot | Rejected at `BEGIN` — usually [the old partition layout](#the-old-partition-layout--begin-rejected-for-size) |
| Out-of-order or duplicate chunk | Ignored; the sender resends from the acknowledged position |
| Verification fails at `END` | Image rejected; current app intact |
| 30 s idle | Session aborted; current app intact |
| Power loss mid-write | Inactive slot corrupt; board still boots the current app |
| Browser tab closed mid-transfer | Session times out and aborts |

---

## Troubleshooting

### "No inactive OTA slot" / `BEGIN` rejected

The board isn't on a two-slot partition table. Re-flash it over USB with the [Setup Wizard](Setup-Wizard) (which uses `min_spiffs`), then OTA works from there on. Your NVS config survives; on 7.0, `?BACKUP` first so you can restore your stored sequences.

### "The old partition layout" — `BEGIN` rejected for size

A board keeps the partition table its last **USB** flash wrote; an OTA update never changes it. A board last flashed over USB with firmware older than 6.1.0 — or uploaded from the Arduino IDE on its *Default* scheme — has 1.25 MB firmware slots. It can update by OTA as far as 6.2.1, which just fits, but 7.x doesn't, so the board refuses the update at `BEGIN` and the Config Tool says why:

```
this board has the old partition layout: 1.25 MB firmware slots, too small for this 1.43 MB image. OTA cannot change a board's partition layout: update it once over USB with Update FW (its config is kept). OTA works again after that.
```

**The fix:** one **↑ Update FW** over USB in the [Config Tool](Config-Tool#firmware-update). It writes the current partition table and keeps the board's settings; OTA works from then on. The firmware version a board reports says nothing about its partition table, so a board on 6.2.1 can have either.

Through a relay the board can't say why it refused, so the tool names the old layout as the likely cause, and a wrong HW version (chip family) as the other.

### Update completes but the board runs the old firmware

See [The otadata Gotcha](#the-otadata-gotcha) — almost always a previous app-only esptool flash left the boot selector pointing at the wrong slot.

### Wireless transfer stalls partway

- ✅ Check the target is online: `?WDP,LIST` or `?STATS` on the relay
- ✅ Weak signal or heavy mesh traffic — quiet the mesh and retry; the transfer resumes from where it acknowledged
- ✅ Try USB directly if the board is reachable
- ✅ Confirm the relay and target share MAC octets and password

### Transfer is very slow over USB

The baud bump didn't take — your browser may lack live serial reconfiguration. It still completes, just at 115200. Chrome/Edge on desktop support it.

### Session seems stuck

```
?OTALOCAL,STATUS      // is a session open?
?OTALOCAL,ABORT       // tear it down
```

A stranded session also self-aborts after 30 seconds of silence.

### Board rebooted but the terminal is dead

Expected during the reboot window. The Config Tool re-pulls config and re-arms the terminal on its own; give it a few seconds, or press **Refresh** on the board card.

---

## Related Topics

- **[Config Tool](Config-Tool)** — where the ⬆ OTA button lives
- **[Management Relay](Management-Relay)** — one USB cable, the whole mesh
- **[Setup Wizard](Setup-Wizard)** — first-time flashing over USB
- **[Getting Started](Getting-Started)** — initial firmware installation
- **[WDP — Wireless Discovery](WDP-Discovery)** — confirming a target is reachable
- **[Factory Reset](Factory-Reset)** — when you want to clear config, not firmware

**Implementation detail:** [`docs/WCB_OTA_TECHNICAL.md`](https://github.com/greghulette/Wireless_Communication_Board-WCB/blob/main/docs/WCB_OTA_TECHNICAL.md) covers the packet formats, the brick-safe core, and the porting checklist for third-party devices.

---

**Navigation:** [← WDP Discovery](WDP-Discovery) | [Home](Home) | [Management Relay →](Management-Relay)
