# WiFi

**Reach a WCB without a USB cable.** A WCB can host its own WiFi access point, or join an existing network, and then offers a command console over that network. Anything you can type on its USB console you can send over WiFi — including `;W` commands for every other board on the mesh.

WiFi is **off by default**. While it is off, a board behaves exactly as it always has: ESP-NOW and USB are unchanged.

> **📌 New in 7.0.**

> **⚠️ Updating a board that is in JOIN mode from 7.0.1?** It keeps WiFi **off** until it has an access token. Set one and reboot — `?WIFI,TOKEN,<token>`, then `?REBOOT`. See [The Access Token](#the-access-token).

---

## Table of Contents
- [Why Use It](#why-use-it)
- [The Three Modes](#the-three-modes)
- [Commands](#commands)
- [The Access Token](#the-access-token)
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
| **JOIN** | The board joins an existing network — a NaviCore's access point, typically | One network reaches everything — and on a network with internet access, your phone keeps it. **Needs an [access token](#the-access-token)** |

> **📝 JOIN never falls back to hosting.** If the network can't be found, the board keeps looking (every 5 seconds, for ever) and says so. It will not quietly turn itself into an access point.

---

## Commands

| Command | Description | Example |
|---------|-------------|---------|
| `?WIFI` | Show the WiFi status: mode, address, channel, clients, whether a token is set | `?WIFI` |
| `?WIFI,OFF` | ESP-NOW only (the default) | `?WIFI,OFF` |
| `?WIFI,AP,<ssid>,<password>` | Host an access point | `?WIFI,AP,MyDroidAP,mypassword` |
| `?WIFI,JOIN,<ssid>,<password>` | Join an existing network (needs an [access token](#the-access-token)) | `?WIFI,JOIN,MyNetwork,mypassword` |
| `?WIFI,TOKEN,<token>` | Set the [access token](#the-access-token): 8–32 characters, no spaces, none of `,` `^` `;` `?` `"` `\` | `?WIFI,TOKEN,dome-lock-77` |
| `?WIFI,TOKEN,CLEAR` | Remove the access token | `?WIFI,TOKEN,CLEAR` |

> **⚠️ Settings apply at the next reboot.** `?WIFI,…` saves the setting and prints `Reboot to apply.` — send `?REBOOT` when you're ready. This is deliberate: switching the radio while a config push is still arriving would cut the push off halfway. **The access token is the exception:** it applies at once, to connections opened after it.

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
?WIFI,TOKEN,dome-lock-77       // JOIN needs an access token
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
Token         : set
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
| **Token** | `set` or `none` — the token itself is never printed. In JOIN mode, `none - JOIN will not start` means the board is waiting for one |

---

## The Access Token

**The access token is the WiFi console's login.** With one set, a client that connects to `ws://<board>/ws` is sent nothing, and nothing it sends runs, until it signs in with the token. **[Intellex](https://github.com/greghulette/Intellex/wiki/Connecting)** asks you for it once and signs in for you from then on.

| Mode | Access token |
|---|---|
| **AP** | Optional. The access point's password already decides who can reach the console; a token, when set, is required as well |
| **JOIN** | **Required.** On someone else's network — a NaviCore's, a home router, a convention's WiFi — every device on that network can reach the console. **A JOIN board with no token keeps WiFi off** |

```
?WIFI,TOKEN,dome-lock-77
```

- **8–32 characters:** letters, digits and punctuation, with **no spaces** and **none of** `,` `^` `;` `?` `"` `\`. A token that breaks the rule is refused and nothing changes.
- **Applies at once,** to connections opened after it. A client already signed in stays signed in — including the one that sent the command.
- **Never printed.** `?WIFI` shows only `set` or `none`.
- **Travels with the config.** `?BACKUP` and a config pull carry it, like the ESP-NOW password, so a restore puts it back. A backup from a board with no token leaves the target's token as it is.
- **`?WIFI,TOKEN,CLEAR`** removes it. A factory reset (`?ERASE,NVS`) erases it with the other WiFi settings.
- **USB never needs it.** The token guards WiFi connections only.

> **⚠️ A board updated from 7.0.1 in JOIN mode does not start WiFi until it has a token.** 7.0.1 joined without one; current firmware refuses, and says so at every boot:
> ```
> [WIFI] JOIN REFUSED: no WebSocket token is set, so WiFi stays OFF.
> [WIFI] Fix:  ?WIFI,TOKEN,<token>   then reboot
> ```
> **The fix** — over USB, or through another board from the [Config Tool](#in-the-config-tool):
> ```
> ?WIFI,TOKEN,<token>
> ?REBOOT
> ```
> ESP-NOW keeps working the whole time, so the board stays reachable through the mesh.

### Signing in

What a client does. **Intellex does all of this for you.**

| The board sends | When |
|---|---|
| `[AUTH:REQUIRED]` | As a client connects, and for each line it sends before signing in — that line is dropped, never run |
| `[AUTH:OK]` | `?AUTH,<token>` matched: signed in until the client disconnects |
| `[AUTH:FAIL]` | Wrong token. The board then closes the connection |

- **For 1 second after any failed `?AUTH`, every `?AUTH` fails**, on every connection — wait a moment before trying again.
- **A client that hasn't signed in within 15 seconds is disconnected.**
- **With no token set, nothing changes.** Nothing is sent on connect, and `?AUTH,<anything>` answers `[AUTH:OK]`, so a client can always send it.
- **`?AUTH` typed on USB or sent over the mesh does nothing.**

NaviCore's WiFi console and a management relay's use the same sign-in.

---

## The Channel Rule

**WiFi always runs on the mesh channel, and you can't set it separately.** The ESP32 has one radio, so WiFi and ESP-NOW share a channel. A WiFi channel that disagreed with the mesh would be a silent blackout — every ESP-NOW packet dropped, and nothing on the other boards saying why — so it isn't offered as a choice.

- **AP mode:** the access point is hosted on the mesh channel. Nothing to do.
- **JOIN mode, with [channel sync](Channel-Sync) on** (the default): if the network is on another channel, the board **moves the whole mesh there**, then joins:
  ```
  [WIFI] "MyNetwork" is not on channel 1 - looking on every channel
  [WIFI] found "MyNetwork" on channel 6 - the mesh moves there, then this board joins it
  ```
  It looks on every channel at once, then 1, 2, 4, 8, 16 and 30 minutes after the network went missing, then every 30 minutes — about 1.5 seconds off the mesh each time. When the router changes channel, the board finds it again and the mesh follows. Boards on older firmware don't follow, and are left behind.
- **JOIN mode, with channel sync off:** the network **must already be on the mesh channel**. A NaviCore hosts its access point on its own mesh channel, so joining one always matches. If the board lands on another channel, it hangs up rather than go deaf:
  ```
  [WIFI] joined "MyNetwork" but its AP is on channel 6, not 1 — that is OFF-MESH. Disconnecting.
  [WIFI] Move that AP to the mesh channel, or change ?WCBCH to match it.
  ```
  It stops trying until the next reboot, so fix one end, then reboot.

The mesh channel is set with `?WCBCH,<1-11>` (default **1**; 12 and 13 need a [region](Channel-Sync#region-channels-12-and-13) that allows them), and like WiFi it applies at the next reboot. **Every WCB and every client device on the mesh must use the same channel** — change them all, then reboot them together, or move the running mesh with `?CHSYNC,MOVE,<ch>`.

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

**It's the same console as USB.** Send one command per line (a line ends at a carriage return or a newline); each runs exactly as if you had typed it on the USB console, and the client sees everything the board prints. Use any WebSocket client, or **[Intellex](https://github.com/greghulette/Intellex/wiki/Connecting)**, which hosts the Config Tool on your computer and connects it over WiFi. With an [access token](#the-access-token) set, a client signs in first.

> **📝 The online Config Tool talks to boards over USB only.** Browsers don't let an `https://` page open a plain `ws://` connection, so the page on github.io can't reach a board's WebSocket. Intellex runs the same tool locally, where it can.

| Limit | Value | What happens past it |
|---|---|---|
| Clients at once | **2** | A third connection closes the least recently used one |
| Line length | 1,535 characters | The whole line is dropped — neither its start nor its end runs |
| Commands waiting to run | 6 | Further commands are dropped and counted |
| Devices on the access point | 4 | The access point refuses the next one |
| Time to sign in (token set) | 15 seconds | The connection is closed |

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
| **Access Token** | The console's login — see [The Access Token](#the-access-token). **Required for Join.** Masked; **Show** reveals it. Blank = no token |

A note under the fields names the mesh channel the WiFi will run on, and in Join mode says whether the board still needs an access token. There is no channel field — see [The Channel Rule](#the-channel-rule). An access token the firmware would refuse turns the field red and says why, and is not pushed.

**Push Config** sends the mode as one `?WIFI,…` command, only when it has changed, and the board **reboots to apply it**. A changed token goes as `?WIFI,TOKEN,<token>` (or `?WIFI,TOKEN,CLEAR` when you blank the field); it applies at once, so on its own it doesn't reboot the board. **Pull Config** reads both back.

**Fixing a 7.0.1 JOIN board in the Config Tool:** connect to it (over USB, or through another board), **Pull Config**, type an **Access Token**, **Push Config**, then reboot it — `?REBOOT` in its terminal.

---

## Security

**Without an access token, the WiFi console has no login of its own.** Anyone connected to it can send any command to any board on the mesh. That is why:

- **The access point always has a password.** Pick a good one; anyone who knows it can drive the droid.
- **JOIN needs an [access token](#the-access-token).** Everyone on the network you join can reach the console, so the token is its lock.
- **`?BACKUP` and a config pull include the WiFi password and the access token** (and the ESP-NOW password), so a restore brings the access point back up. Treat a saved backup file like a password.
- **The access point doesn't offer itself as a router.** A computer joined to it gets an address but no default route through the droid, so a laptop with a second connection keeps its internet on that one.

> **📝 A token stops commands and output, not connections.** The console takes two clients at once, so anyone who can reach the board can still bump a signed-in client off by connecting. They get nothing once connected.

A factory reset (`?ERASE,NVS`) erases the WiFi settings, passwords and token included, and turns WiFi off.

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

**JOIN mode with no access token** keeps WiFi off, and says so at every boot:
```
[WIFI] ****************************************************************
[WIFI] JOIN REFUSED: no WebSocket token is set, so WiFi stays OFF.
[WIFI] Joining a network opens this board's command channel to every
[WIFI] device on it. 7.0.1 joined without a token; this firmware will not.
[WIFI] Fix:  ?WIFI,TOKEN,<token>   then reboot
[WIFI]       (8-32 characters, none of: space , ^ ; ? " \)
[WIFI] Clients then sign in with ?AUTH,<token> (Intellex asks for it).
[WIFI] ****************************************************************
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

WiFi didn't come up. In AP mode, check `AP password` reads `set`. In JOIN mode, check `Token` reads `set`, then `Association` — the board may still be looking for the network.

### WiFi stopped working after updating a JOIN board

The board came from 7.0.1, which joined without an access token. It now keeps WiFi off until it has one — the boot log says `JOIN REFUSED`. Set a token and reboot:
```
?WIFI,TOKEN,<token>
?REBOOT
```
Then enter the same token in Intellex when it asks. See [The Access Token](#the-access-token).

### A client gets `[AUTH:REQUIRED]` and nothing else

The board has an access token. Sign in with `?AUTH,<token>` first — Intellex asks for the token and does this for you. `[AUTH:FAIL]` followed by a closed connection means the token was wrong, or came within a second of a failed one. Forgotten the token? Set a new one over USB: `?WIFI,TOKEN,<token>`.

### JOIN keeps saying "still looking"

- ✅ Check the network name — it's case-sensitive
- ✅ With [channel sync](Channel-Sync) off, check the network is on the mesh channel: `?WIFI` shows the mesh channel. With it on, the board looks on every channel by itself
- ✅ The network may simply be off — the board keeps trying, and the mesh keeps working meanwhile

### The mesh went quiet after turning WiFi on

Check `Radio channel` in `?WIFI`. If it doesn't match the mesh channel, the board is off the mesh — see [The Channel Rule](#the-channel-rule).

### I changed a setting and nothing happened

WiFi settings apply at the next reboot: `?REBOOT`. (The access token applies at once.)

---

## Related Topics

- **[Channel Sync](Channel-Sync)** — keeping the mesh on the channel of the network a board joins
- **[Management Relay](Management-Relay)** — the other way to reach the whole mesh from one connection
- **[ESP-NOW Communication](ESP-NOW-Communication)** — the mesh WiFi shares its radio with
- **[Config Tool](Config-Tool)** — WiFi settings on the board card
- **[OTA Updates](OTA-Updates)** — firmware updates without a cable
- **[Command Reference](Command-Reference)** — every command, `?WIFI` included

---

**Navigation:** [← Management Relay](Management-Relay) | [Home](Home) | [Config Tool →](Config-Tool)
