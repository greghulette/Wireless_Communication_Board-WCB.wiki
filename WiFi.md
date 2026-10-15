# WiFi

**Reach a WCB without a USB cable.** A WCB can host its own WiFi access point, or join an existing network, and then offers a command console over that network. Anything you can type on its USB console you can send over WiFi — including `;W` commands for every other board on the mesh.

WiFi is **off by default**. While it is off, a board behaves exactly as it always has: ESP-NOW and USB are unchanged.

> **📌 New in 7.0.**

---

## Table of Contents
- [Why Use It](#why-use-it)
- [The Three Modes](#the-three-modes)
- [Commands](#commands)
- [The Channel Rule](#the-channel-rule)
- [The WebSocket Console](#the-websocket-console)
- [In the Config Tool](#in-the-config-tool)
- [Security](#security)
- [Boot Messages](#boot-messages)
- [Troubleshooting](#troubleshooting)
- [Related Topics](#related-topics)

---

## Why Use It

| Task | Over USB | Over WiFi |
|---|---|---|
| Configure a board | Reach the board, plug in a cable | Join its network |
| Use a phone or tablet | Not possible — phones can't open a serial port | Works |
| Reach the rest of the mesh | Through the board you're plugged into | Through the board you're joined to |

A WCB with WiFi on is a **doorway**: every board on the mesh is reachable through it, just as it would be through a USB-connected board.

---

## The Three Modes

| Mode | What it does | When to use it |
|---|---|---|
| **OFF** | ESP-NOW only — no WiFi at all | The default. Most droids never need anything else |
| **AP** | The board hosts its own access point | A droid in the field: self-contained, no router needed |
| **JOIN** | The board joins an existing network — a NaviCore's access point, typically | One network reaches everything — and on a network with internet access, your phone keeps it |

> **📝 JOIN never falls back to hosting.** If the network can't be found, the board keeps looking (every 5 seconds, for ever) and says so. It will not quietly turn itself into an access point.

---

## Commands

| Command | Description | Example |
|---------|-------------|---------|
| `?WIFI` | Show the WiFi status: mode, address, channel, clients | `?WIFI` |
| `?WIFI,OFF` | ESP-NOW only (the default) | `?WIFI,OFF` |
| `?WIFI,AP,<ssid>,<password>` | Host an access point | `?WIFI,AP,MyDroidAP,mypassword` |
| `?WIFI,JOIN,<ssid>,<password>` | Join an existing network | `?WIFI,JOIN,MyNetwork,mypassword` |

> **⚠️ Settings apply at the next reboot.** `?WIFI,…` saves the setting and prints `Reboot to apply.` — send `?REBOOT` when you're ready. This is deliberate: switching the radio while a config push is still arriving would cut the push off halfway.

**Rules the firmware enforces** (a refused command saves nothing):

- **The access point password is mandatory: 8 characters or more** (WPA2). The firmware will not start an open access point — see [Security](#security).
- **The network name (SSID) is at most 32 characters.** JOIN needs one.
- **Leave the AP's SSID empty to use a default name:** `?WIFI,AP,,mypassword` hosts `WCB-<alias>`, or `WCB-<number>` if the board has no alias (`?ALIAS,<name>`).
- **The password is everything after the SSID**, so it may contain commas and may end in `?`. A trailing space is trimmed off the line, so a password can't end in one.

**Example — host an access point:**
```
?WIFI,AP,MyDroidAP,mypassword
?REBOOT
?WIFI                          // after the reboot: check it came up
```

**Example — join a NaviCore's access point:**
```
?WIFI,JOIN,NaviCore-20,mypassword
?REBOOT
```

### Reading `?WIFI`

```
------ WiFi ------------------------------------------
Mode          : AP
AP SSID       : MyDroidAP
AP password   : set
Clients       : 1
Interface     : up
IP address    : 192.168.4.1
Radio channel : 1  (mesh channel 1)
WS endpoint   : ws://192.168.4.1/ws  (1 client(s) connected)
Free heap     : 17840 bytes (min since boot 11204)
------------------------------------------------------
```

| Line | What to look for |
|---|---|
| **AP password** | Only ever `set` or `NOT SET — AP will not start` — the password itself is never printed |
| **Association** *(JOIN)* | `connected` or `not connected`, with the number of attempts so far |
| **IP address** | An access point is always at `192.168.4.1`. A joined board shows the address its network gave it |
| **Radio channel** | Must equal the mesh channel. A mismatch reads `*** MISMATCH — OFF-MESH ***` — see [The Channel Rule](#the-channel-rule) |
| **WS endpoint** | The console's address and how many clients are on it. `NOT RUNNING` means WiFi isn't up yet — or the console failed to start, which the boot log explains |

---

## The Channel Rule

**WiFi always runs on the mesh channel, and you can't set it separately.** The ESP32 has one radio, so WiFi and ESP-NOW share a channel. A WiFi channel that disagreed with the mesh would be a silent blackout — every ESP-NOW packet dropped, and nothing on the other boards saying why — so it isn't offered as a choice.

- **AP mode:** the access point is hosted on the mesh channel. Nothing to do.
- **JOIN mode:** the network you join **must already be on the mesh channel**. A NaviCore hosts its access point on its own mesh channel, so joining one always matches. If the board finds the network on another channel, it hangs up rather than go deaf:
  ```
  [WIFI] joined "MyNetwork" but its AP is on channel 6, not 1 — that is OFF-MESH. Disconnecting.
  [WIFI] Move that AP to the mesh channel, or change ?WCBCH to match it.
  ```
  It stops trying until the next reboot, so fix one end, then reboot.

The mesh channel is set with `?WCBCH,<1-11>` (default **1**), and like WiFi it applies at the next reboot. **Every WCB and every client device on the mesh must use the same channel** — change them all, then reboot them together.

In AP mode the board also checks every 30 seconds that its radio is still on the mesh channel (a joined board checks its network's channel all the time), and prints a warning if it ever isn't:
```
[WIFI] WARNING: radio is on channel 6 but the mesh is on 1 — this board cannot reach the mesh.
```

---

## The WebSocket Console

Once WiFi is up, the board listens at:

```
ws://<board>/ws
```

`<board>` is the address `?WIFI` shows — `192.168.4.1` for a board hosting its own access point.

**It's the same console as USB.** Send one command per line (a line ends at a carriage return or a newline); each runs exactly as if you had typed it on the USB console, and the client sees everything the board prints. Use any WebSocket client, or **[Intellex](https://github.com/greghulette/Intellex/wiki/Connecting)**, which hosts the Config Tool on your computer and connects it over WiFi.

> **📝 The online Config Tool talks to boards over USB only.** Browsers don't let an `https://` page open a plain `ws://` connection, so the page on github.io can't reach a board's WebSocket. Intellex runs the same tool locally, where it can.

| Limit | Value | What happens past it |
|---|---|---|
| Clients at once | **2** | A third connection closes the least recently used one |
| Line length | 1,535 characters | The whole line is dropped — neither its start nor its end runs |
| Commands waiting to run | 6 | Further commands are dropped and counted |
| Devices on the access point | 4 | The access point refuses the next one |

**A slow or vanished client can't stall the board.** The board never waits for a client to take its output:

- A client that can't keep up **loses whole output lines**, and the board says so on its console:
  ```
  [WS] dropped 12 output line(s) — client too slow
  ```
- A client that **takes no output at all for 10 seconds** — a phone that walked out of range, a laptop that went to sleep — is closed, which frees its memory for the next one:
  ```
  [WS] closed 1 client(s) that took no output for 10 s
  ```
- Commands that arrive faster than the board can run them are dropped, not queued without limit:
  ```
  [WS] dropped 3 inbound command(s) — queue full or oversized
  ```

> **💡 Firmware updates work over the console too.** The `?OTALOCAL,*` lines fit inside the line limit, so a host tool can run an [OTA update](OTA-Updates) over WiFi exactly as it does over USB.

---

## In the Config Tool

Each board card has a **WiFi** section, shown in **Advanced** mode (see [Config Tool → Simple vs Advanced](Config-Tool#simple-vs-advanced-mode)).

| Setting | Description |
|---|---|
| **Mode** | **Off** (default), **Host AP**, or **Join** |
| **Network Name (SSID)** *(Host AP)* | Up to 32 characters. Leave blank for `WCB-<alias>` (or `WCB-<number>`) |
| **Password** *(Host AP)* | Required, 8 characters minimum |
| **Network to Join** / **Password** *(Join)* | The network the board joins |

A note under the fields names the mesh channel the WiFi will run on. There is no channel field — see [The Channel Rule](#the-channel-rule).

**Push Config** sends the setting as one `?WIFI,…` command, only when it has changed, and the board **reboots to apply it**. **Pull Config** reads it back.

---

## Security

**The WiFi console has no login of its own.** Anyone connected to it can send any command to any board on the mesh. That is why:

- **The access point always has a password.** Pick a good one; anyone who knows it can drive the droid.
- **`?BACKUP` and a config pull include the WiFi password** (and the ESP-NOW password), so a restore brings the access point back up. Treat a saved backup file like a password.
- **The access point doesn't offer itself as a router.** A computer joined to it gets an address but no default route through the droid, so a laptop with a second connection keeps its internet on that one.

A factory reset (`?ERASE,NVS`) erases the WiFi settings, passwords included, and turns WiFi off.

---

## Boot Messages

**AP mode:**
```
[WIFI] SoftAP "MyDroidAP" up on channel 1 — ws://192.168.4.1/ws
[WIFI] ESP-NOW shares this channel (WIFI_AP_STA).
[WS] command endpoint ready — ws://192.168.4.1/ws
```

**JOIN mode:**
```
[WIFI] will join "NaviCore-20" on channel 1 (retrying in the background)
[WIFI] still looking for "NaviCore-20" (attempt 1)
[WIFI] joined "NaviCore-20" on channel 1 after 2 attempt(s) — ws://192.168.4.2/ws
[WS] command endpoint ready — ws://192.168.4.2/ws
```

If the network goes away, the board says so and rejoins on its own when it comes back:
```
[WIFI] lost "NaviCore-20" — retrying every 5 s
```

**An access point whose saved password is under 8 characters** refuses to start rather than come up open:
```
[WIFI] REFUSED: AP password is 0 character(s); WPA2 needs 8.
```

---

## Troubleshooting

### My computer joined the access point but has no address

**Known issue in 7.0:** a computer joining a WCB's access point can wait **up to about 47 seconds** for an address. Give it a minute before giving up. If your computer shows a `169.254.x.x` address, it has given up waiting — disconnect and join again.

### `?WIFI` says `WS endpoint : NOT RUNNING`

WiFi didn't come up. In AP mode, check `AP password` reads `set`. In JOIN mode, check `Association` — the board may still be looking for the network.

### JOIN keeps saying "still looking"

- ✅ Check the network name — it's case-sensitive
- ✅ Check the network is on the mesh channel: `?WIFI` shows the mesh channel
- ✅ The network may simply be off — the board keeps trying, and the mesh keeps working meanwhile

### The mesh went quiet after turning WiFi on

Check `Radio channel` in `?WIFI`. If it doesn't match the mesh channel, the board is off the mesh — see [The Channel Rule](#the-channel-rule).

### I changed a setting and nothing happened

WiFi settings apply at the next reboot: `?REBOOT`.

---

## Related Topics

- **[Management Relay](Management-Relay)** — the other way to reach the whole mesh from one connection
- **[ESP-NOW Communication](ESP-NOW-Communication)** — the mesh WiFi shares its radio with
- **[Config Tool](Config-Tool)** — WiFi settings on the board card
- **[OTA Updates](OTA-Updates)** — firmware updates without a cable
- **[Command Reference](Command-Reference)** — every command, `?WIFI` included

---

**Navigation:** [← Management Relay](Management-Relay) | [Home](Home) | [Config Tool →](Config-Tool)
