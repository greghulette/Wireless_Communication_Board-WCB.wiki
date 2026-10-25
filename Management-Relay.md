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

A board with a lot of stored sequences can have a config longer than one relayed reply can carry (2,912 characters). Such a config is **pulled in parts** — up to 64 of them, about 184,000 characters — and reassembled by the tool, so it arrives whole. No board's config comes near that, even with its 32 KB sequence store full of the shortest sequences: **whatever a board can store, its config comes through.**

The more there is, the longer it takes. A board whose store is full of short sequences — nearly 3,000 of them — pulls in about 30 seconds, and the tool gives a pull as long as its parts take.

What it needs:

- **A relay that understands parts:** a **WCB relay on 7.0 or later**, or a **MgmtRelay built with WCB_Client 1.17.1 or later**. Through an older relay a large config never arrives, and the tool gives up (`config pull gave up — no complete reply`). Update the relay and pull again.
- **More than 16 parts** (over about 46,000 characters — a store of a few thousand short sequences) needs **the board on 7.1**. Older firmware stops at 16 parts and answers `TOOBIG`; update the board, or read its config with `?BACKUP` over USB.
- **The current Config Tool.** Intellex users: **Update tools**.

### Stats and network tests of any size

On a big mesh, a managed board's **ESP-NOW Stats** and **Network Test** can be longer than one relayed reply — a 20-board `?STATS` runs to several thousand characters. They come **in parts**, and the relay prints them as the one reply they make, so the tool shows them whole.

Both ends need it: **the board on 7.1**, and **a relay on 7.1** — or a MgmtRelay or NaviCore built with **WCB_Client 1.20.0**. With older firmware at either end, a result that doesn't fit one reply comes back as it always has:

```
[ERROR] Result too large to relay (4548 chars, max 2912). Reduce stored variables/sequences or query this board directly.
```

**The same goes for the sequence lists other tools read over the mesh** — NaviCore's config tool, for one. A board's list of sequence names comes a page at a time once it's past about 180 names, and one long sequence comes in parts; each arrives whole. That needs the board on 7.1, and NaviCore built with WCB_Client 1.19.0 (the names) or 1.20.0 (one long sequence). A requester too old to page still gets the `[ERROR] Result too large to relay` text for a list that doesn't fit one reply — and WCB_Client 1.18.1 and earlier read that as an **empty** list, so an older NaviCore shows no sequences for such a board.

### Pushes of any size

A push longer than one relay session (2,864 bytes) goes as **several sessions**, each of whole commands. The commands after which the board restarts, or can't be reached until it does — the MAC octets, the ESP-NOW password, PWM mappings and the reboot — go in the last one. Between sessions the tool waits for the board to run what it got. This is the Config Tool's doing alone, so it works through any relay and with any board firmware.

**One command longer than a session** — a stored sequence of more than about 2,830 characters — goes as **one long session** of up to 24 chunks, enough for the longest sequence a board stores (3,999 characters). It needs **the board on 7.1**, and **a WCB relay on 7.1** (a MgmtRelay forwards it too). The tool knows from their WDP [capability tags](WDP-Discovery#capability-tags), which it reads from the mesh every 12 seconds and on **↻ Refresh** in the WDP Mesh panel. Until it has seen them it sends one session at most, and refuses a longer command before sending anything:

```
WCB 3: this push cannot go via a relay — one command is 3120 bytes, more than one relay session carries (2864 bytes). Push it over USB.
```

**SAVE/UPDATE** on a single sequence row follows the same rule. Through a WCB relay it is also checked: the tool asks the board for the sequence (`?MGMT,SEQGET`) and sends the save again if the board doesn't hold it, up to three tries.

### Changing a board's number

Change **WCB Number** on a managed board's card and push, as you would over USB. A push that fits one relay session sets the new number and restarts the board in one go. **A longer push goes in two steps:**

1. The tool sends the new number and a restart to the board, under its old number.
2. It watches the relay's view of the mesh until it hears the board under its new number — up to 45 seconds — then sends the rest of the push there.

If the board isn't heard in time, the push stops and says the rest wasn't sent. Pull the board — the tool asks for it under the new number — to see which number it answers to, then push again.

Afterwards the board shows once, under its new number: its settings, relay route and terminal pane move with it.

> **⚠️ A number another board already has** is asked about, not refused — see [Config Tool → Changing a board's number](Config-Tool#changing-a-boards-number). **Cancel** is the default.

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

The relay — and any USB-connected WCB — also takes the `?MGMT,…` management commands the Config Tool uses, such as `?MGMT,PULL,<n>,P` to pull WCB `<n>`'s config or `?MGMT,STATS,<n>` for its `?STATS`. A result too long for one reply prints whole, as one reply would. See [Command Reference → Mesh Management](Command-Reference#mesh-management-mgmt).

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
- ✅ `config pull gave up — no complete reply`: through a relay older than 7.0 (or a MgmtRelay before WCB_Client 1.17.1) a config over 2,912 characters never arrives — update the relay. See [Large configs come in parts](#large-configs-come-in-parts)
- ✅ `TOOBIG`: the config is over 16 parts and the board's firmware predates 7.1 — update the board, or read it with `?BACKUP` over USB
- ✅ `NOPARTS`: the request for parts was lost, or an older tool pulled without asking for parts — pull again (the Config Tool retries on its own)
- ✅ `NOMEM` or `CHANGED`: the board was short of memory, or its config changed mid-pull — pull again

### `[ERROR] Result too large to relay`

A stats report, network test or sequence list longer than one relayed reply, where the board or the relay predates 7.1 (or a MgmtRelay or NaviCore predates WCB_Client 1.20.0). Update both ends — see [Stats and network tests of any size](#stats-and-network-tests-of-any-size). Over USB, the board answers whole.

### A push is refused: "one command is … bytes, more than one relay session carries"

One stored sequence is longer than one relay session (2,864 bytes), and the tool hasn't seen that the board and the relay take a long session. Check that both are on 7.1, press **↻ Refresh** in the WDP Mesh panel so the tool reads their capability tags, and push again — or push over USB. See [Pushes of any size](#pushes-of-any-size).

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
