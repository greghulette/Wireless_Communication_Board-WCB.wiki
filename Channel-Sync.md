# Channel Sync

**The whole mesh on one radio channel, and stray boards brought home.** The ESP32 has one radio, so every WCB, every client device and any WiFi network a board hosts or joins share a single channel. A board on another channel hears nothing, nobody hears it, and nothing says so. Channel sync keeps everyone together.

Channel sync is **on by default**. It needs [ETM](ETM) and [WDP](WDP-Discovery), which are on by default too.

---

## Table of Contents
- [What It Does](#what-it-does)
- [Who Leads](#who-leads)
- [When Boards Are Off](#when-boards-are-off)
- [Searching](#searching)
- [Moving the Mesh by Hand](#moving-the-mesh-by-hand)
- [Region: Channels 12 and 13](#region-channels-12-and-13)
- [Commands](#commands)
- [Reading `?CHSYNC`](#reading-chsync)
- [In the Config Tool](#in-the-config-tool)
- [NaviCore and Client Devices](#navicore-and-client-devices)
- [Limits](#limits)
- [Troubleshooting](#troubleshooting)
- [Related Topics](#related-topics)

---

## What It Does

| Situation | Without channel sync | With channel sync |
|---|---|---|
| A board in [WiFi](WiFi) JOIN mode finds its network on another channel | It hangs up rather than go deaf | It moves the whole mesh to that channel, then joins |
| The router changes channel | The joined board loses its network until you move one or the other | The board finds the network again and takes the mesh with it |
| A board was off when the mesh moved | It wakes on the old channel, alone | Its group's leader searches and brings the groups together |
| You want the droid on another channel | `?WCBCH` on every board, then reboot them all | `?CHSYNC,MOVE,<ch>` on one board |

Two things make that work:

- **Moves.** The board that leads announces "the mesh moves to channel N" and every board switches at the same moment.
- **Searches.** A group's leader that misses a board it knows visits the other channels, asks who is there, and either takes its group across or pulls the other group home.

**How a board moves:**

- A board with **no WiFi** switches its radio live — no reboot — and saves the new channel.
- A board **hosting an access point, or joined to a network**, saves the new channel and **restarts**, so its WiFi comes up there.
- A board in the middle of an OTA update or a config pull waits for it to finish, for at most 30 seconds.

> **📝 Commands sent during the switch are lost,** the same as across a reboot. ETM retries recover the ones it guarantees.

---

## Who Leads

Every board follows the best leader it hears, and the mesh's channel is the leader's channel. Best first:

| Leads | Why |
|---|---|
| **A board joined to a WiFi network** (JOIN mode, connected) | Its channel belongs to the router, and nothing on the mesh can move a router — so the mesh goes to it |
| **NaviCore** | The droid's conductor, when it is on the mesh |
| **The lowest-numbered WCB** | WCB 1 before WCB 2, and so on |
| **Other client devices** | By device ID, after every WCB |

**Never leads:** temporary peers and management relays (they still follow), a board with `?CHSYNC,OFF`, and firmware without channel sync.

**Example:** NaviCore is on the mesh and WCB 3 joins a router on channel 6. The mesh goes to channel 6, NaviCore included.

> **📝 Two boards joined to two networks on two channels can't both keep them.** The lower-numbered one keeps its network; the other stays with the mesh and says so.

---

## When Boards Are Off

**Losing the leader moves nothing.** If NaviCore is switched off, WCB 1 leads — on the channel everyone is already on. The mesh only ever moves toward a better leader that is on, on another channel.

**A board that was off when the mesh moved comes back by itself.** Say the dome boards were off when the mesh moved. They wake on the old channel, hear each other, and are content — except their leader misses the body boards it knows. It searches, finds them, and takes the dome group across.

**A board that is simply switched off costs very little.** Its leader searches seven times, briefly, then stops until the next boot.

---

## Searching

**Who searches:** only a group's leader — a board that hears nobody who outranks it, and that misses a board it knows. "Knows" means one of its configured boards (`?WCBQ`), a learned peer, or the controller. "Misses" means [ETM](ETM) has marked it offline (55 seconds of silence with the default settings). Followers never search; their leader does it for the group.

**When:**

- Not in the first 40 seconds after boot, and only once a board has been missing for 10 seconds
- Then seven attempts: at once, then 1, 2, 4, 8, 16 and 32 minutes after the one before
- After the seventh it stops until the next boot or `?CHSYNC,SEARCH`

**How:** the leader visits every other channel its [region](#region-channels-12-and-13) allows, asks who is there, and comes home — about **1.5 seconds off the mesh** in all. A command typed on it meanwhile waits and runs when the radio is home, about 1.5 seconds late; commands other boards send it meanwhile are missed, and [ETM](ETM)'s retries resend the ones it guarantees. Then:

- A **better leader** somewhere → it takes its group there
- A group with a **worse leader** → it visits and pulls that group home
- Nobody → nothing changes

**It waits for a quiet moment.** A search doesn't start while commands are running or waiting to run, while ETM is waiting for an acknowledgement, during an OTA update, a config pull, a pending restart or an [ETM characterization](ETM#network-characterization), or within 5 seconds of [PWM passthrough](PWM-Passthrough), Kyber or raw-serial traffic. When the radio comes home, PWM passthrough sends every input once more.

**It can't search while:**

- a phone or laptop is connected to its access point — the channel can't change under them
- it is joined to a network, or still connecting to one

`?CHSYNC` shows when the next attempt is due, and what is holding one up.

---

## Moving the Mesh by Hand

```
?CHSYNC,MOVE,6
```

Run it on **any** board: every board with channel sync on moves to channel 6 with it, whoever leads.

**It's refused when:**

- channel sync is off on this board, or ETM or WDP is off
- the channel is outside the board's [region](#region-channels-12-and-13), or the mesh is already there
- a search or a move is already running
- this board is joined to a network, or hears a board that is:
  ```
  [CHSYNC] refused: WCB3 is joined to an access point on this channel and would stay. Move that access point instead - the mesh follows it.
  ```

> **💡 To move a mesh that has a board joined to a network, move the network.** Change the router's (or NaviCore's access point's) channel; the joined board finds it there and takes the mesh along.

The old way still works, and is the only way for boards on older firmware: `?WCBCH,<ch>` on every board, then reboot them together.

---

## Region: Channels 12 and 13

The default region, **`01`**, is world-safe mode: **channels 1–11**. Channels 12 and 13 need a region that allows them, set on **every** board and every client device.

```
?REGION,DE        // saved; applies at the next boot
?WCBCH,12         // accepted: the next boot applies DE and checks 12 there
?REBOOT
?REGION           // Region: DE, channels 1-13
```

**Regions:** `01` (the default) `AT` `AU` `BE` `BG` `BR` `CA` `CH` `CN` `CY` `CZ` `DE` `DK` `EE` `ES` `FI` `FR` `GB` `GR` `HK` `HR` `HU` `IE` `IN` `IS` `IT` `JP` `KR` `LI` `LT` `LU` `LV` `MT` `MX` `NL` `NO` `NZ` `PL` `PT` `RO` `SE` `SI` `SK` `TW` `US`

> **⚠️ Whether channels 12–13 are legal is your call.** They're legal in Europe and most of the world. **WiFi devices in the US are limited to 1–11.**

- **A region applies at the next boot.** `?REGION` shows the region running and, when you have saved another, the one the next boot uses.
- **Every board needs the same region.** A board whose region doesn't allow a channel refuses a move there — and is left behind.
- **`?WCBCH` and every move are checked against the region.** Channel 14 is never used.
- **`?REGION,01`** returns a board to the default.
- `?BACKUP` and a config pull carry the region, so a restore puts it back.

**A saved channel the region doesn't allow** — the region was changed back, or a backup from a droid in another region was restored — runs on channel 1 for that boot, and says so:

```
[REGION] *** saved mesh channel 12 is outside region 01 (channels 1-11): running on channel 1 this boot. The saved value is kept - ?REGION,<cc> that allows it, or ?WCBCH,<1-11>, then reboot. ***
```

The saved channel is kept, so fixing the region alone brings it back at the next boot.

---

## Commands

| Command | Description | Example |
|---------|-------------|---------|
| `?CHSYNC` | Status: channel and region, this board's rank, the leader, members heard and missing, state, the search schedule | `?CHSYNC` |
| `?CHSYNC,ON` / `?CHSYNC,OFF` | Take part or not. Saved, and takes effect at once (default **ON**) | `?CHSYNC,OFF` |
| `?CHSYNC,SEARCH` | Search the other channels once, as soon as the board is quiet. Only on a group's leader — a follower names the board to run it on | `?CHSYNC,SEARCH` |
| `?CHSYNC,MOVE,<ch>` | Move the whole mesh to channel `<ch>` | `?CHSYNC,MOVE,6` |
| `?REGION` | Show the region and its channels | `?REGION` |
| `?REGION,<cc>` | Save a region; it applies at the next boot | `?REGION,DE` |

With `?CHSYNC,OFF` a board never moves, never searches and never answers a search — exactly as before channel sync. Set it the same on every board.

---

## Reading `?CHSYNC`

```
------ Channel sync ------------------------------------
Channel sync  : ON
Channel       : 6  (region 01, channels 1-11)
This board    : WCB1, rank 1
Leader        : WCB1, rank 1 (this board)
Members       : 3 heard, 1 missing (WCB4)
State         : idle
Search        : attempt 3 of 7 in 214 s
[CHSYNC:EN=1,CH=6,MAXCH=11,CC=01,RANK=1,PIN=0,LEAD=1,LRANK=1,LPIN=0,STATE=idle]
--------------------------------------------------------
```

| Line | What it tells you |
|---|---|
| **Channel sync** | `ON` or `OFF`. `INACTIVE` means ETM or WDP is off |
| **This board** | Its rank — its WCB number. `PINNED` means it is joined to a network |
| **Leader** | Who this board follows. NaviCore shows as `WCB20, rank 0` |
| **Members** | Boards it hears, and the ones it knows but can't hear |
| **Search** | When the next attempt is due, or what is holding a due one |

The last line is for tools; the Config Tool reads it.

---

## In the Config Tool

**General Settings** (Advanced mode) has three fields side by side:

| Setting | Description |
|---|---|
| **Mesh Channel** | The channel the mesh starts on. 12 and 13 are offered only when the region allows them |
| **Region** | `01 — world-safe (1–11)`, or a country with the channels it opens. Applies at each board's next reboot, so a push that changes it reboots the board |
| **Channel Sync** | **On** (default) or **Off**. Takes effect at once, no reboot |

The **🕸️ WDP Mesh** panel gains a **Channel** column: each device's channel, region and rank, tagged **leader**, **pinned** (joined to a network), **sync off** or **never leads**. A device on older firmware is tagged **older firmware: won't follow a channel move** — update it before you move the mesh. Press **↻ Refresh** to see who leads.

See [Config Tool](Config-Tool) for the rest.

---

## NaviCore and Client Devices

**NaviCore** leads the mesh whenever it is on, unless a board is joined to a network. It saves every move; with its WiFi on, it restarts to bring its access point up on the new channel, and phones and laptops find it there. While a phone or laptop is connected to its access point it can't search — that would move the network under them — but it still follows a move. Its Region and Channel Sync settings are in the NaviCore config tool (**Config → WCB Network**).

**Your own devices** take part with **WCB_Client 1.19.0** or later — see [Third-Party Integration](Third-Party-Integration#channel-sync--following-the-mesh).

---

## Limits

- **Older firmware doesn't take part.** It ignores moves, doesn't answer searches, and is left behind when the mesh moves. Update every board — the WDP Mesh panel shows which ones need it.
- **ETM and WDP must be on**, on every board.
- **A search only looks for boards a leader knows.** A brand-new board learns the others from their adverts on its own channel, so put a new board on the mesh channel (`?WCBCH`) when you add it.
- **A board that is never coming back costs searches.** A learned peer removed from the droid, or a `?WCBQ` set above the boards that exist, is missing for good: its leader searches seven times after every boot, about 1.5 seconds off the mesh each. Remove it with `?WDP,FORGET,<id>`, or set `?WCBQ` right.
- **A router that changes channel moves the droid each time.** Routers on "auto" do; give the router a fixed channel.
- **Same trust as every other mesh packet.** A device that knows your ESP-NOW password and MAC octets can move the mesh.

---

## Troubleshooting

### A board didn't come with the mesh

- ✅ **Older firmware?** `?CHSYNC` answers `Unknown command`. Update it, or put it on the mesh channel by hand: `?WCBCH,<ch>`, then `?REBOOT`.
- ✅ **Region?** It refuses with `not following WCB1's move to channel 12: the channel is outside this board's region`. Set the same `?REGION` on every board.
- ✅ **Channel sync off on it?** `?CHSYNC` says `OFF`.
- ✅ **Leader gave up?** After seven attempts it waits for the next boot. Run `?CHSYNC,SEARCH` on the leader.

### `not following WCB2's move ... a board it hears outranks the sender`

Working as intended: the board that sent the move isn't this board's leader, so it doesn't get to move it.

### The droid keeps changing channel

A board in JOIN mode follows its router, and the router keeps changing channel. Set the router to a fixed channel — or turn channel sync off on every board.

### `[WIFI] found "MyNetwork" on channel 12, outside this board's region`

The network is on a channel your region doesn't allow. Set a region that allows it on every board (`?REGION,<cc>`, then reboot), or move the network to channel 1–11.

### `?CHSYNC,MOVE` is refused

Read the reason it prints — see [Moving the Mesh by Hand](#moving-the-mesh-by-hand).

---

## Related Topics

- **[WiFi](WiFi)** — hosting or joining a network, which shares the radio with the mesh
- **[ESP-NOW Communication](ESP-NOW-Communication)** — the mesh itself
- **[ETM — Ensured Transmission](ETM)** — the heartbeats that say a board is missing
- **[WDP — Discovery](WDP-Discovery)** — how boards know who leads
- **[Config Tool](Config-Tool)** — Region, Channel Sync and the WDP Mesh panel
- **[Command Reference](Command-Reference)** — every command

**Protocol detail:** [`docs/CHANNEL_SYNC.md`](https://github.com/greghulette/Wireless_Communication_Board-WCB/blob/main/docs/CHANNEL_SYNC.md) documents the design as built.

---

**Navigation:** [← WDP Discovery](WDP-Discovery) | [Home](Home) | [OTA Updates →](OTA-Updates)
