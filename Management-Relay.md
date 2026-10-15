# Management Relay

**One USB cable, the whole droid.** A management relay is a spare ESP32 that acts as a transparent doorway between your computer and the WCB mesh. Plug it in once and you can configure, monitor, terminal into, and [OTA-update](OTA-Updates) *every* board — without opening the droid or reaching a single WCB.

It hosts nothing. No servos, no audio, no LEDs, no PWM. Its entire job is to be the door.

> **📌 New in 6.2.** The [Config Tool](Config-Tool) recognises a relay automatically and gives it its own card, separate from your numbered boards.

---

## Table of Contents
- [Why Use One](#why-use-one)
- [What You Need](#what-you-need)
- [Building the Relay](#building-the-relay)
- [Using It in the Config Tool](#using-it-in-the-config-tool)
- [The Remote Terminal](#the-remote-terminal)
- [Talking to It by Hand](#talking-to-it-by-hand)
- [Relaying Without a Dedicated Device](#relaying-without-a-dedicated-device)
- [Troubleshooting](#troubleshooting)
- [Related Topics](#related-topics)

---

## Why Use One

Once boards are installed in a droid, physically reaching them is the hard part. A relay removes that entirely:

| Task | Without a relay | With a relay |
|---|---|---|
| Change a board's config | Find it, unplug it, connect USB | Push from the tool |
| Read a board's serial output | Same | Terminal pane, live |
| Update firmware | Pull the board, hold BOOT, flash | Press ⬆ OTA |
| See what's on the mesh | Guess | WDP Mesh panel |
| Manage *all* boards | Repeat per board | One button |

Because it's just another ESP32 on the mesh, it also doesn't consume one of your real board numbers or disturb your droid's wiring.

---

## What You Need

- **Any spare ESP32** — a bare dev board is fine, no wiring at all
- **A USB cable** to your computer
- **Your network credentials** — the same four values every device on your mesh shares: MAC octets 2 and 3, the ESP-NOW password, and WCB quantity
- **The [WCB_Client](Third-Party-Integration) library**, installed through Arduino Library Manager

---

## Building the Relay

1. Install **WCB_Client** via **Sketch → Include Library → Manage Libraries…**
2. Open **File → Examples → WCB_Client → MgmtRelay**
3. Fill in the four credentials at the top to match your system:

```cpp
const uint8_t MAC_OCT2     = 0xAB;   // ?WCBM on any board
const uint8_t MAC_OCT3     = 0xCD;
const char*   PASSWORD     = "yourpassword";   // ?WCBP
const uint8_t WCB_QUANTITY = 5;                // ?WCBQ — your real board count
const uint8_t DEVICE_ID    = 19;               // a number NO real WCB uses
```

4. Flash it to the ESP32. That's it — no wiring.

> **⚠️ Give it an ID no real board uses.** A high number like the default **19** is the natural pick, since it won't collide with a real board's slot. It sits above your WCB quantity, so you'll see a harmless one-line warning at boot — that's expected.

> **💡 Set `WCB_QUANTITY` to your real board count.** The relay pre-registers boards `1..WCB_QUANTITY` so it can reach them immediately. Boards numbered above that are picked up automatically once it hears their [WDP](WDP-Discovery) adverts.

### It announces itself as temporary

The relay advertises itself over WDP with the **temporary** flag. Every WCB adopts it *live* so the mesh can reach it — but never writes it to their permanent peer list. It disappears from their rosters after about 50 seconds of silence and on reboot.

That's deliberate: a tool you plug in occasionally shouldn't permanently consume one of the ~20 ESP-NOW peer slots on every board in your droid.

---

## Using It in the Config Tool

Plug the relay into USB and connect to it like any board. The tool sees its `?RELAY,1` marker and renders a **📡 Management Relay** card instead of a numbered board section — it isn't a configurable board, so it doesn't seed your network settings, inflate the board grid, or claim a slot.

The card shows:

| Row | Meaning |
|---|---|
| **Status** | Connected (USB) / Offline |
| **Identity** | Its ID, hardware, firmware |
| **Relaying** | How many mesh boards it currently hears |
| *(board list)* | Every WCB it has heard, each with a **Manage via relay** button |

### Manage one board

Press **Manage via relay** next to a board. The tool arms that board for remote management and pulls its config immediately. From then on, push, pull, identify, network test, terminal, and OTA all route through the relay.

### Manage everything

Press **Manage all via relay**. Every heard board is armed at once, then their configs are pulled **one at a time**.

> **📝 The sequential pull is intentional.** The relay reassembles one config reply at a time — overlapping pulls would cross-assign configs to the wrong boards. A progress toast tells you how many succeeded.

Pressing it again only fills in the gaps: boards already pulled are skipped.

### Large configs come in parts

A board with a lot of stored sequences can have a config longer than one relayed reply can carry (2,912 characters). **From 7.0 such a config is pulled in parts** and reassembled by the tool, so it arrives whole.

This needs the relay to understand parts: a **MgmtRelay built with a current WCB_Client** (1.17.1 or later), or a **WCB relay on 7.0**. Through an older relay, the pull of a large config fails with `NOPARTS` — update the relay and pull again. A config too large even in parts (`TOOBIG`) can still be read with `?BACKUP` over USB.

> **📝 Directly-connected boards are never overridden.** If a board is on its own USB cable, the relay leaves it alone.

### The mesh view

The **🕸️ Mesh** button on the relay card jumps to the [WDP Mesh](WDP-Discovery#in-the-config-tool) panel — the full inventory of everything the relay can see.

---

## The Remote Terminal

Managing a board is only half of it; you also want to *see* what it's saying. The remote terminal streams a board's USB serial output over ESP-NOW to the relay, which prints it to your computer.

When a board is managed via the relay, the tool arms this for you automatically. Each managed board gets its own terminal pane.

**The commands, if you need them by hand:**

| Command | Effect |
|---|---|
| `?RTERM,START,<relayWCB>` | Start forwarding this board's serial output to `<relayWCB>` |
| `?RTERM,STOP` | Stop forwarding |

On the target board, everything normally printed to USB is *also* buffered and sent line by line to the relay. USB output on the target is unchanged — you're mirroring, not redirecting. The relay prints each line tagged with its source so the tool can route it to the right pane.

Serial ports S1–S5 are unaffected; only the USB/debug output is mirrored.

**Sessions end on their own (7.0).** A board stops mirroring **30 seconds after the last `?RTERM,START`** it received, and says so on its console:

```
[RTERM] (not re-armed for 30 s - the page that opened it is gone)
```

While a board is managed, the Config Tool re-sends `?RTERM,START` every 12 seconds to keep its session alive, so you won't notice this in normal use — but closing the page no longer leaves boards mirroring their consoles over the mesh until they reboot. **If you start a session by hand, re-send `?RTERM,START,<relayWCB>` at least every 30 seconds.** Re-sending it to the same relay just keeps the session going; it doesn't interrupt a line being mirrored.

If a relay receives mirrored lines faster than it can print them, it drops the excess and says how many:

```
[RTERM] 4 line(s) from WCB3 lost at this relay: its queue was full
```

> **💡 Re-arming after a reconnect.** If the relay drops and comes back, a board can still *accept* commands while its mirror session is stale — it just won't talk back. Pressing **Manage all via relay** re-arms every session (it's safe to repeat).

---

## Talking to It by Hand

The relay speaks the same serial protocol as a WCB's own port, so a plain Serial Monitor works:

| Input | Effect |
|---|---|
| `;w<id>,<command>` | Send `<command>` to WCB `<id>` over ESP-NOW |
| `;w<alias>,<command>` | Same, but address a board by its advertised WDP alias — e.g. `;wdome,:PP100` |
| *plain text, no `;`* | **Broadcast** to every board, exactly like typing into a WCB's serial port |

Anything a board sends back — replies, telemetry, broadcasts — is printed to USB verbatim.

> **⚠️ Two-digit IDs need the comma.** `;w20,{"type":"PING"}` — not `;w20{...}`.

> **📝 A bare JSON line (starting with `{`) is ignored.** This is deliberate: relaying raw JSON would let host tools mistake the relay for a directly-connected device and send large configs unfragmented, overflowing it.

The relay — and any USB-connected WCB — also takes the `?MGMT,…` management commands the Config Tool uses, such as `?MGMT,PULL,<n>,P` to pull WCB `<n>`'s config. See [Command Reference → Mesh Management](Command-Reference#mesh-management-mgmt).

### Addressing by alias

Because the relay decodes WDP adverts, it can resolve a board's friendly name to its number. `;wdome,<command>` works as soon as it has heard the board that calls itself `dome` — no lookup table to maintain.

---

## Relaying Without a Dedicated Device

You don't strictly need a MgmtRelay device. Two of the three relay capabilities work through **any USB-connected WCB**:

- **[OTA updates](OTA-Updates)** — a connected WCB will relay a firmware image to any target on the mesh
- **Remote terminal** — `?RTERM,START,<relayWCB>` can point at any board that's connected over USB

What the dedicated MgmtRelay adds is the **Management Relay card** and the one-button *manage everything* workflow, plus the fact that it isn't one of your real boards — so it doesn't occupy a slot, doesn't need to be dug out of the droid, and can be left plugged into your bench.

---

## Troubleshooting

### The relay shows up as a numbered board

Its backup isn't reporting `?RELAY,1`. Confirm you flashed the **MgmtRelay** example and not a different sketch, and that the library is current.

### "Relay id N is already a connected WCB"

Its `DEVICE_ID` collides with a real board that's currently connected. Give the relay a spare ID — a high number like 19 — and re-flash.

### No mesh boards heard

- ✅ Check credentials match exactly: MAC octets, password
- ✅ Confirm [ETM](ETM) is on across the mesh — [WDP](WDP-Discovery) adverts ride it
- ✅ Give it a minute, or run `?WDP,POLL` from a board to force everyone to advertise
- ✅ Confirm the boards run firmware 6.2 or later

### A board is managed but its terminal is silent

Its remote-terminal session went stale — usually after the relay reconnected, or after the page was closed for more than 30 seconds (sessions end on their own when nothing renews them). Press **Manage all via relay** to re-arm, or send `?RTERM,START,<relayWCB>` to that board directly.

> **📝 Using an older Config Tool with 7.0 boards?** It doesn't renew sessions, so each terminal goes quiet 30 seconds after it was armed. Use the 7.0 Config Tool (Intellex users: **Update tools**).

### Config pulls fail or land on the wrong board

- ✅ Don't run manual pulls while **Manage all via relay** is working — the relay reassembles one config at a time
- ✅ Retry; the button skips boards already pulled and only fills gaps
- ✅ `NOPARTS`: the board's config is over 2,912 characters and the relay is too old to pass it in parts — see [Large configs come in parts](#large-configs-come-in-parts)
- ✅ `NOMEM` or `CHANGED`: the board was short of memory, or its config changed mid-pull — pull again

### High-numbered boards aren't reachable

The relay pre-registers `1..WCB_QUANTITY` and auto-joins the rest from adverts. If a board above that range never appears, check that auto-join is on (`?WDP,AUTOJOIN,ON`) and that the board is advertising.

---

## Related Topics

- **[Config Tool](Config-Tool)** — the relay card and remote management UI
- **[WiFi](WiFi)** — the other way to reach the whole mesh without a cable
- **[OTA Updates](OTA-Updates)** — updating firmware through the relay
- **[WDP — Wireless Discovery](WDP-Discovery)** — how the relay learns what's out there, and temporary peers
- **[Third-Party Integration](Third-Party-Integration)** — the WCB_Client library the relay is built on
- **[ESP-NOW Communication](ESP-NOW-Communication)** — the mesh underneath
- **[Debug Mode](Debug-Mode)** — reading board output

---

**Navigation:** [← OTA Updates](OTA-Updates) | [Home](Home) | [Config Tool →](Config-Tool)
