# WDP — Wireless Discovery Protocol

**WDP is how your WCBs learn about each other.** Every board periodically broadcasts a short "here's who I am and what I've got" message; every other board listens and builds a live picture of the whole droid — which boards exist, what they're called, what's plugged into them, and which Maestros, WLEDs and controllers they host.

It's the same idea as network switches discovering their neighbours — **CDP/LLDP, but for WCBs.** You don't wire up a map by hand; the network learns itself.

> **📌 New in 6.2.** WDP is **on by default**. The most visible consequence: **WCB Quantity is now a floor, not a ceiling** — boards heard on the mesh join automatically, so adding a board no longer means editing every other board's settings.

---

## Table of Contents
- [What You Get](#what-you-get)
- [How It Works](#how-it-works)
- [Viewing the Mesh](#viewing-the-mesh)
- [Peer Membership & Auto-Join](#peer-membership--auto-join)
- [Auto-Configuration](#auto-configuration)
- [Serial-Attached Devices (WDP-DA)](#serial-attached-devices-wdp-da)
- [Client Devices on the Mesh](#client-devices-on-the-mesh)
- [Command Reference](#command-reference)
- [In the Config Tool](#in-the-config-tool)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Related Topics](#related-topics)

---

## What You Get

| Before WDP | With WDP |
|---|---|
| Set `?WCBQ` on **every** board when you add one | New board is heard and joined automatically |
| Hand-type what's on each serial port | Smart devices announce themselves by name + firmware |
| Configure remote Maestro/WLED routes on every board | Routes learned from adverts, persisted |
| Configure a remote PWM output on the receiving board | The receiving board self-configures when it hears the mapping |
| Plug in a controller, then configure it | A NaviCore/Sabé is adopted on first sight |
| No way to see the droid as a whole | `?WDP,LIST` and the **WDP Mesh** panel show everything |
| No way to tell who would follow a channel change | Every board advertises its channel, region and [channel sync](Channel-Sync) rank, so the mesh knows who leads |

- ✅ **Zero-config awareness** — boards learn the mesh without hand-entered cross-board maps
- ✅ **Cheap** — a couple of 252-byte broadcasts per minute per board
- ✅ **Backward compatible** — pre-WDP firmware ignores the packets harmlessly
- ✅ **Authoritative-by-owner** — a board only ever advertises *its own* facts
- ✅ **Extensible** — new advertised facts never break older firmware

### What WDP is *not*

> **📝 Not config sync.** WDP is *discovery*. Each board's own saved config stays the source of truth for itself. It won't push your settings around.

> **📝 Not a reliability layer.** Adverts are best-effort broadcasts — the model is eventual consistency. A missed advert is corrected by the next one.

**Relationship to [ETM](ETM):** ETM answers *"is WCB 3 alive?"* (heartbeats). WDP answers *"who is WCB 3 and what can it do?"* (adverts). Same carrier, parallel jobs.

> **⚠️ WDP requires ETM enabled.** Adverts ride the ETM layer. ETM is on by factory default — but a mesh running `?ETM,OFF` carries no adverts and no discovery.

---

## How It Works

Each board broadcasts an advert describing itself. Every other board decodes it and stores a record in its **neighbor table**.

**When adverts go out:**

| Trigger | Detail |
|---|---|
| **Boot burst** | 3× starting ~1.6 s after boot — fast initial population |
| **Periodic backstop** | Every 60 s, staggered per board so co-booted boards don't collide |
| **Solicited** | On hearing a "poll" request (`?WDP,POLL`), jittered so a fleet doesn't reply in lockstep |

Facts go **stale** after 180 s (about 3 missed adverts). Staleness is a display state — the record stays until it's overwritten or you run `?WDP,CLEAR`.

An advert **replaces the sender's record wholesale**, because the board is the sole authority on its own facts. Remove a Maestro from WCB 4 and it disappears from everyone's view on WCB 4's next advert — no cleanup needed.

The descriptive table is **not** saved to flash (it re-learns within one advert cycle). What *is* saved is peer **membership** — see below.

---

## Viewing the Mesh

### The neighbor list

```
?WDP
?WDP,LIST
```

Shows every board and client device the mesh has discovered — alias, firmware, hardware, capabilities, and membership.

### One neighbor in detail

```
?WDP,3
```

Full detail for WCB 3: capabilities, port labels, hosted Maestro IDs, controller link — and its [capability tags](#capability-tags).

### Capability tags

A WCB on 7.1 also advertises what its firmware can take, as capability tags. `?WDP,<n>` shows a WCB neighbor's on a `Tags` line, and a board's own are in its row of `?WDP,DUMP`:

```
  Tags        : mgmt.rx24
```

**`mgmt.rx24`** means the board takes a [Config Tool](Config-Tool) push session of 24 chunks through a relay — enough for one 3,999-character stored sequence in a single session — and forwards one as a relay. Every board on 7.1 says so, ESP32 and ESP32-S3 alike. The Config Tool reads the tags to decide whether a long sequence can go through a relay in one session (see [Management Relay → Pushes of any size](Management-Relay#pushes-of-any-size)); a board on older firmware advertises none, and gets one session at most.

### Quick status

```
?WDP,STATUS
```
```
[WDP:en=1,autojoin=1,proto=1,neighbors=5,peers=6]
```

### Force a refresh

```
?WDP,POLL
```

Advertises immediately **and** asks every other board to do the same — convergence in a second or two instead of waiting out the 60 s backstop. Use it after renaming a board, adding hardware, or whenever the mesh view looks stale.

### Live peer count

```
?PEERSLIVE
```

Read-only count of boards this one is actually meshed with right now (floor + learned + temporary). Also emitted during a config pull, which is what feeds the Config Tool's **mesh: N live peers** badge.

---

## Peer Membership & Auto-Join

Historically the peer set was the contiguous range `1..WCBQ`, and adding a board meant touching every board's quantity. Now each board maintains an explicit membership set:

```
active peers = {1..WCBQ}  ∪  {learned}  ∪  {temporary}  ∪  {controller}
                 the floor   auto-join     TEMPORARY flag   tracked separately
```

### Auto-join

**On by default.** When a board hears a device advertise **twice**, it registers that device as an ESP-NOW peer **live** and adds it to membership. Both WCBs and [client devices](#client-devices-on-the-mesh) auto-join.

```
?WDP,AUTOJOIN          // show current state
?WDP,AUTOJOIN,ON       // default
?WDP,AUTOJOIN,OFF      // pin membership to exactly 1..WCBQ (+ controller)
```

> **📝 Learned peers are permanent.** Membership is saved to NVS and restored on every boot. Heartbeats still drive online/offline, but membership never self-evicts — a powered-down board stays a member and simply shows offline until it comes back. Cleanup is deliberately your call.

```
?WDP,ADD,<id>          // manually add a peer (same effect as hearing it)
?WDP,FORGET,<id>       // drop one learned peer (RAM + ESP-NOW + NVS)
?WDP,CLEAR             // drop ALL learned peers + wipe the neighbor table
```

> **⚠️ Changing your mesh MAC octets discards saved membership.** The stored fingerprint no longer matches, so the board relearns from scratch. Expected — not a fault.

### Temporary peers

A device can advertise itself as **temporary** — *"adopt me, but don't keep me."* It registers live so the mesh can reach it, but is **never persisted**, is **gone on reboot**, and is **evicted after about 50 s of silence** to keep the 20-slot ESP-NOW peer table lean.

Use it for occasional devices — a [management relay](Management-Relay) you connect now and then — that shouldn't become a permanent fixture on every board. A device that was a permanent learned peer and then starts advertising the flag is **downgraded** to temporary.

Temporary peers show as `PEER=4` in `?WDP,DUMP` and are labelled in the Config Tool's mesh panel.

### WCBQ is the floor, not the ceiling

`?WCBQ` still pre-registers `1..WCBQ` at boot, which is useful so a fresh board isn't peerless before the first advert arrives. A live `?WCBQ` change now reconciles registrations **without a reboot**.

> **💡 Want a purely learned mesh?** Set `?WCBQ,1` and let auto-join build the rest.

### Limits

ESP-NOW caps the peer table at about **20 peers**. Learned peers accumulate permanently, so on a busy or frequently-rearranged mesh, prune with `?WDP,FORGET,<id>` rather than letting the table fill.

---

## Auto-Configuration

WDP doesn't just display — several things configure themselves from what's heard. All of these are live (no reboot) and persisted.

### Controller adoption

On **first learn** of a client device whose type is a controller (`NaviCore`, `Sabé`):

1. If no controller peer is configured, it's enabled pointed at that device — the same effect as `?CONTROLLER,ON,<id>`.
2. If this board has a physically attached Maestro (and isn't the Kyber-local host), **Maestro-remote** is flipped on so the controller can drive it over the mesh.

> **📝 A manually pinned controller is never overridden.**

### Remote Maestro & WLED proxies

A board advertises the Maestro and WLED IDs it hosts, with their baud rates. Every other board **auto-adds a remote proxy** for IDs it doesn't have — so `;M3,…` or `;L3,…` routes correctly from anywhere with no configuration.

Rules: **first-host-wins** (an existing slot is never re-homed), **never shadows a local** device, idempotent, and persisted.

### Remote PWM output self-config

This one is receiver-side, which makes it robust. When a board's advert names *this* board as the target of a remote PWM output, this board **configures that output port itself** — pin set, persisted, no reboot.

- A board that was **powered off** when you created the mapping still self-configures the moment it hears the advert.
- **Self-healing:** the auto-configured port is tagged with its driving board. When that board's fresh advert stops naming the port — you deleted the mapping — the receiver **clears its own stale config**, dropping the port and re-enabling its broadcasts. A deletion made while the receiver was offline no longer strands a port forever.
- Only WDP-tagged ports self-heal. A **manually configured** PWM output is never auto-removed.
- As with a manual clear, the pin fully returns to plain serial on the next reboot. The self-heal deliberately does *not* force one — a board shouldn't reboot itself because a *peer* dropped a mapping.

See [PWM Passthrough](PWM-Passthrough) for the mapping side.

---

## Serial-Attached Devices (WDP-DA)

A device wired to a WCB serial port can announce itself too — **one line of text every 25–30 seconds**, no WCB-side configuration at all:

```
@WDP1 {"type":"Flthy HP Controller","fw":"2.3.0"}
```

The WCB folds the detected type into its own adverts — so a device plugged into WCB 4 shows up **mesh-wide, by name, with its firmware version**, with nobody typing anything.

**Saved until you forget it (firmware 7.0+).** A device is saved on its **second** announce (so one garbled line can't create a record), remembered across reboots, and kept even after it goes quiet — `?WDP,DA` then shows when it was last heard, or `not heard since boot`. Each port keeps up to **4** devices, one per type, so boards chained on one port (a front and a rear PSI, say) each get their own record. Every board shares its saved list with the rest of the mesh: a device shows under `?WDP,<n>` for the board it's wired to, on any board, and in the Config Tool's WDP Mesh panel.

> **📝 Earlier firmware** kept one record per port and dropped it 90 seconds after the device's last announce.

```
?WDP,DA                              // show what each serial port has announced
?WDP,DA,FORGET,S3                    // forget every saved device on S3
?WDP,DA,FORGET,S3,Flthy HP Controller  // forget one device (type as listed, any case)
?WDP,DA,CLEAR                        // forget every saved device on this board
```

Forget a device when you remove or replace it — a device that is still announcing comes back within about 30 seconds.

**Fields:** `type` and `fw` are required; `hw` (hardware revision) and `caps` (capability tags) are optional — tags in the `mgmt.` domain are the WCB's own, so don't use it for your device. Keep the whole line ≤200 characters. Anything the WCB doesn't recognise as a `@WDP` line is ignored, so announcing is always safe.

> **📝 Announce only what your device is the authority on** — what it is, its firmware, its hardware. Don't send an instance name like "Front HP"; your device can't know whether it's the front or rear one. That's assigned by the person setting up the droid.

Unlabeled ports fall back to the WDP-DA detected type, so an announcing device names its own port automatically. A label you set by hand with `?LABEL` takes precedence.

**Building a device?** The full spec — including the shared device-name vocabulary and a copy-paste Arduino example — is in [`docs/WDP_DEVICE_ANNOUNCE.md`](https://github.com/greghulette/Wireless_Communication_Board-WCB/blob/main/docs/WDP_DEVICE_ANNOUNCE.md).

---

## Client Devices on the Mesh

Any ESP32 running the **WCB_Client** library can be a full WDP participant — announcing itself, decoding adverts, and auto-joining boards it hears. A NaviCore, MaestroSim, or your own custom board appears in `?WDP,LIST` as a named device with its firmware version, marked as a client rather than a WCB.

```cpp
wcb.setIdentity("Flthy HP Controller", "2.4.1", "revB", "hp.servo hp.led");
```

See **[Third-Party Integration](Third-Party-Integration)** for the client-side API — `setIdentity()`, `onNeighbor()`, `getNeighbor()`, `setAutoJoin()`, and `setTemporary()`.

---

## Command Reference

| Command | Effect |
|---|---|
| `?WDP` / `?WDP,LIST` | Human-readable neighbor list (boards + client devices) |
| `?WDP,<n>` | Detail for one neighbor — caps, ports, Maestros |
| `?WDP,STATUS` | One-line status: enabled, auto-join, neighbors, peers |
| `?WDP,DUMP` | Machine-readable dump (used by the Config Tool) |
| `?WDP,DA` | Serial-attached (`@WDP1`) devices per port |
| `?WDP,DA,FORGET,S<n>[,<type>]` | Forget the saved devices on port `S<n>`, or just the one of that type |
| `?WDP,DA,CLEAR` | Forget every saved serial-attached device on this board |
| `?WDP,POLL` | Advertise now + ask everyone else to — fast convergence |
| `?WDP,ON` / `?WDP,OFF` | Enable/disable WDP (persisted; default **ON**) |
| `?WDP,AUTOJOIN` | Show auto-join state |
| `?WDP,AUTOJOIN,ON` / `,OFF` | Learn heard devices as peers (persisted; default **ON**) |
| `?WDP,ADD,<id>` | Manually add a persisted peer |
| `?WDP,FORGET,<id>` | Drop one learned peer |
| `?WDP,CLEAR` | Drop **all** learned peers + wipe the neighbor table |
| `?PEERSLIVE` | Read-only live membership count |

Append `,?` for built-in help: `?WDP,?`

---

## In the Config Tool

The **🕸️ WDP Mesh** panel renders the whole discovered droid: every neighbor with its kind, platform, firmware, capabilities, hosted Maestros (with baud), remote WLED routes, remote-PWM wiring, port devices, and membership status.

It also gives you:
- An **auto-join** toggle
- Per-row **Forget** for learned peers
- **Clear learned**
- **Forget** for a saved serial-attached device, on whichever board it's wired to (firmware 7.0+)
- A read-only **mesh: N live peers** badge next to WCB Quantity in General Settings
- A **Channel** column — each device's channel, region and [channel sync](Channel-Sync) rank, who leads, and which devices are on firmware too old to follow a channel move

Click **↻ Refresh** to re-read it from a connected board.

See **[Config Tool](Config-Tool)** for the rest of the interface.

---

## Security

WDP sits behind the existing ESP-NOW gates — it isn't a new boundary. In order, an inbound packet must pass:

1. **MAC-group check** — the sender's MAC octets must match your installation
2. **Password** — the packet's network password must match
3. **Sender validity** — ID in range, not this board
4. **Sender-MAC binding** — the claimed sender ID must match the source MAC's last octet

That last one matters: because all WCB MACs are *derived* (`02:<oct2>:<oct3>:00:00:<id>`), a rogue in-group node can't claim another board's ID to fake an ACK, flip online state, spoof a controller advert, or trigger auto-join.

Auto-join additionally requires **two** adverts before acting, so a single stray packet can't inject a peer. A learned peer only carries *membership* — an advert can never supply a MAC or redirect traffic, because addresses are always derived locally.

> **📝 Like CDP, adverts are cleartext identity broadcasts** to anyone already inside your MAC group and password. Appropriate for a hobby mesh; noted for completeness.

---

## Troubleshooting

### Nothing shows up in `?WDP,LIST`

- ✅ Check WDP is on: `?WDP,STATUS` should show `en=1`
- ✅ **Check ETM is on** — `?ETM,ON`. WDP rides ETM; with ETM off there are no adverts at all
- ✅ Confirm the other boards run 6.2 or later — older firmware doesn't advertise
- ✅ Verify MAC octets and password match across boards
- ✅ Run `?WDP,POLL` rather than waiting 60 s

### A board shows but says stale

Facts go stale after 180 s of silence. Either that board stopped advertising (powered off, WDP off, ETM off) or it's out of radio range. `?WDP,POLL` forces the question.

### A board won't auto-join

- ✅ Auto-join must be on: `?WDP,AUTOJOIN,ON`
- ✅ It takes **two** adverts — wait a cycle, or `?WDP,POLL`
- ✅ The peer table may be full (~20). Prune with `?WDP,FORGET,<id>`
- ✅ Add it by hand to confirm the rest works: `?WDP,ADD,<id>`

### A device I removed is still listed as a peer

Learned peers are **permanent by design** — they don't age out, so a powered-down board still shows as a member. Remove it deliberately:

```
?WDP,FORGET,<id>
```

### Peers disappear after a config change

Changing the mesh MAC octets invalidates the saved membership fingerprint, so learned peers are discarded and relearned. Expected.

### A PWM output port configured itself / cleared itself

That's the [remote PWM self-config](#remote-pwm-output-self-config) working. If you want a port to stay put regardless of adverts, configure it **manually** — manually configured PWM outputs are never auto-removed.

### `;M<id>` or `;L<id>` routes to the wrong board

A stale auto-learned proxy, usually after re-assigning IDs. Proxies are first-host-wins, so they don't re-home themselves:

```
?MAESTRO,CLEAR,<id>     // or ?WLED,CLEAR,<id>
?WDP,POLL
```

Then confirm every ID is unique across the network.

---

## Related Topics

- **[ETM — Ensured Transmission](ETM)** — the layer WDP rides on
- **[ESP-NOW Communication](ESP-NOW-Communication)** — peers, MACs, and the mesh underneath
- **[Third-Party Integration](Third-Party-Integration)** — making your own device a WDP participant
- **[Management Relay](Management-Relay)** — managing the whole mesh through one board
- **[Maestro Control](Maestro-Control)** / **[WLED Control](WLED-Control)** — the auto-added remote proxies
- **[PWM Passthrough](PWM-Passthrough)** — remote PWM outputs and receiver-side self-config
- **[Config Tool](Config-Tool)** — the WDP Mesh panel
- **[Channel Sync](Channel-Sync)** — keeping the whole mesh on one radio channel, which needs WDP on

**Protocol detail:** [`docs/WDP_DESIGN.md`](https://github.com/greghulette/Wireless_Communication_Board-WCB/blob/main/docs/WDP_DESIGN.md) documents the wire format, TLV registry, and dump syntax as built.

---

**Navigation:** [← ETM](ETM) | [Home](Home) | [OTA Updates →](OTA-Updates)
