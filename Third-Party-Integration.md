# WCBClient Library — Third-Party Integration Guide

The WCBClient library lets any ESP32-based device join a WCB ESP-NOW network as a full peer. It can send commands to individual WCBs or broadcast to all of them, receive commands back from the network, and forward Pololu Maestro servo packets wirelessly using the companion WCBStream class.

---

## Table of Contents

- [Installation](#installation)
- [Dependencies](#dependencies)
- [Network Credentials](#network-credentials)
- [Device ID Assignment](#device-id-assignment)
- [Basic Setup](#basic-setup)
- [Sending Commands](#sending-commands)
- [Receiving Commands](#receiving-commands)
- [Board Online / Offline Status](#board-online--offline-status)
- [Discovery — Announcing Yourself (WDP)](#discovery--announcing-yourself-wdp)
- [Discovery — Learning the Mesh](#discovery--learning-the-mesh)
- [Auto-Join — Peers Without Planning](#auto-join--peers-without-planning)
- [Channel Sync — Following the Mesh](#channel-sync--following-the-mesh)
- [Raw Packets — Custom Protocols on the Mesh](#raw-packets--custom-protocols-on-the-mesh)
- [Maestro Servo Control (WCBStream)](#maestro-servo-control-wcbstream)
- [Checksum Setting](#checksum-setting)
- [Full Examples](#full-examples)
- [Quick Reference](#quick-reference)

---

## Installation

The library is published as **WCB_Client** and is available straight from the Arduino Library Manager:

1. In Arduino IDE: **Sketch → Include Library → Manage Libraries…**
2. Search for **`WCB_Client`**
3. Install the latest version

To install manually, or to track the development tree, clone the repository instead:

- **[https://github.com/greghulette/WCBClient](https://github.com/greghulette/WCBClient)**

then use **Sketch → Include Library → Add .ZIP Library**, or copy the folder into your Arduino `libraries/` directory and restart the IDE.

> **📝 Keep the library current.** Newer features — WDP identity/discovery, auto‑join, raw‑packet hooks — need recent versions. If a call in this guide doesn't compile, update through Library Manager first.

The library requires an ESP32 board target. It does not work on AVR, SAMD, or other architectures.

---

## Dependencies

**WCBClient itself has no external dependencies** — it uses only built-in ESP32 Arduino libraries (`WiFi.h`, `esp_now.h`).

**If you are using WCBStream for Maestro control**, you also need the Pololu Maestro library:

- Library: **PololuMaestro** by Pololu
- Install via **Sketch → Include Library → Manage Libraries...**, search for `PololuMaestro`
- Provides the `MiniMaestro` and `MicroMaestro` classes that WCBStream works with

---

## Network Credentials

Your device needs four values to join the WCB network. All of them must match the settings on every WCB in the system exactly. You can find them by querying any WCB over serial (`?WCBM`, `?WCBP`, `?WCBQ`) or using the WCB Config Tool.

| Parameter | What it is | How to find it |
|-----------|-----------|----------------|
| `mac_oct2` | 2nd octet of the shared WCB MAC scheme | `?WCBM` |
| `mac_oct3` | 3rd octet of the shared WCB MAC scheme | `?WCBM` |
| `password` | ESP-NOW network password | `?WCBP` |
| `wcb_quantity` | Total WCBs in the system | `?WCBQ` |

**Example:**
```cpp
const uint8_t MAC_OCT2     = 0x5C;
const uint8_t MAC_OCT3     = 0x57;
const char*   PASSWORD     = "MyNetworkPassword";
const uint8_t WCB_QUANTITY = 3;
```

---

## Device ID Assignment

Your device needs a unique ID on the network. This ID determines the MAC address the library sets on the ESP32's WiFi interface — WCBs derive every peer's MAC from the shared octets and ID, so your device must use the expected scheme to be recognised.

**Option A — Regular ID (1–WCB_QUANTITY):**
Use any number from 1 up to `WCB_QUANTITY`. This ID must not already be used by a real WCB. WCBs pre-register all IDs up to `wcb_quantity` automatically, so your device will be recognised without any additional configuration.

```cpp
const uint8_t DEVICE_ID = 3;  // Only valid if your system has fewer than 3 real WCBs,
                                // or one of those slots is reserved for this device
```

**Option B — Special slot (ID 20):**
ID 20 is an out-of-band slot for third-party devices that should not consume a WCB slot. Requires `?SPECIAL,ON` on the WCBs (this is the default). Your device still gets a proper MAC and full network participation — it just sits outside the normal WCB numbering.

```cpp
const uint8_t DEVICE_ID = 20;  // Recommended for custom devices
```

---

## Basic Setup

Declare a `WCBClient` at global scope, then call `begin()` once from `setup()` and `update()` every iteration of `loop()`.

```cpp
#include <WCBClient.h>

const uint8_t MAC_OCT2     = 0x5C;
const uint8_t MAC_OCT3     = 0x57;
const char*   PASSWORD     = "MyNetworkPassword";
const uint8_t WCB_QUANTITY = 3;
const uint8_t DEVICE_ID    = 20;

WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID);

void setup() {
    Serial.begin(115200);
    wcb.begin();
}

void loop() {
    wcb.update();   // Must be called every loop — drives heartbeats and offline detection
}
```

`begin()` sets the ESP32's WiFi MAC to the WCB network scheme, initialises ESP-NOW, registers all WCB peers, and arms the heartbeat timer. It prints status to Serial.

`update()` must run every loop iteration without blocking. It sends heartbeat broadcasts on a 10-second interval so other WCBs know this device is still alive, checks whether any WCB has stopped sending heartbeats (offline detection), and flushes any pending WCBStream buffers. If `loop()` blocks — long `delay()` calls, slow I/O — heartbeats will be missed and the network will mark this device as offline.

---

## Sending Commands

### Unicast — one WCB

```cpp
wcb.send(1, ":PP100");          // Send :PP100 to WCB1
wcb.send(2, ";M11");            // Send ;M11 to WCB2
```

`send()` returns `true` if ESP-NOW accepted the packet. `true` does not guarantee delivery — use `isOnline()` first if you need to confirm the target is reachable.

### Broadcast — all WCBs simultaneously

```cpp
wcb.broadcast(":PP100");        // Every WCB on the network receives :PP100
```

A broadcast sends one packet to the shared network broadcast MAC. All WCBs receive and process it in the same way they would a normal broadcast command from any other WCB.

### Checking before sending

```cpp
if (wcb.isOnline(1)) {
    wcb.send(1, "critical_command");
} else {
    Serial.println("WCB1 is offline — skipping");
}
```

---

## Receiving Commands

Register a callback and the library will call it automatically whenever a command arrives addressed to your device or broadcast to all devices.

```cpp
void onCommandReceived(uint8_t senderID, const char* command) {
    Serial.printf("Command from WCB%d: %s\n", senderID, command);

    // Act on the command
    if (strcmp(command, "TRIGGER") == 0) {
        // do something
    }
}
```

Pass the callback in the constructor:

```cpp
WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID,
               onCommandReceived);
```

Or register it after construction:

```cpp
void setup() {
    wcb.begin();
    wcb.onCommand(onCommandReceived);
}
```

The `command` string is already stripped of the checksum suffix — you receive the clean command exactly as the sender wrote it.

If your device only sends and never needs to receive, omit the callback entirely.

---

## Board Online / Offline Status

The library tracks each WCB's heartbeat and considers it offline if heartbeats stop arriving within the expected window (3 missed × 10-second interval = 30 seconds, matching WCB firmware defaults).

### Poll status at any time

```cpp
if (wcb.isOnline(2)) {
    // WCB2 is alive
}
```

### React to transitions with a callback

```cpp
void onStatusChanged(uint8_t wcbID, bool online) {
    if (online) {
        Serial.printf("WCB%d came online\n", wcbID);
    } else {
        Serial.printf("WCB%d went offline\n", wcbID);
    }
}

WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID,
               nullptr, onStatusChanged);
```

Or register it after construction:

```cpp
wcb.onStatusChange(onStatusChanged);
```

---

## Discovery — Announcing Yourself (WDP)

[WDP](WDP-Discovery) is the mesh's discovery layer — "CDP/LLDP for WCBs." Every WCB advertises who it is and what it can do, and your device can do the same. One call makes your device show up **by name** in `?WDP,LIST` and in the Config Tool's WDP Mesh panel, with its firmware version — no manual labeling anywhere.

```cpp
void setup() {
    wcb.setIdentity("Flthy HP Controller", "2.4.1", "revB", "hp.servo hp.led");
    wcb.begin();
}
```

| Argument | Required | Meaning |
|---|---|---|
| `type` | ✅ | Canonical device name from the shared WCB device vocabulary. **A null/empty type disables advertising.** |
| `fw` | ✅ | Your firmware version string |
| `hwRev` | — | Hardware revision (`"revB"`); `nullptr` to omit |
| `caps` | — | Space-separated capability tags (`"hp.servo hp.led"`); `nullptr` to omit |

Call it from `setup()`, before or after `begin()`. The advert goes out as a short boot burst then re-broadcasts about every 60 seconds from `update()` — so keep calling `update()` (you must anyway).

> **⚠️ Requires ETM enabled on the WCBs.** WDP rides the ETM broadcast layer. That's the WCB factory default, so this normally just works — but a mesh with `?ETM,OFF` carries no adverts.

### Temporary devices

A device that isn't a permanent fixture — a laptop-side management relay, a bench tool, anything occasional — should mark itself temporary:

```cpp
wcb.setTemporary(true);      // call before/with setIdentity()
wcb.setIdentity("MgmtRelay", "1.0.0");
```

Every WCB then adopts it **live but not permanently**: reachable while it keeps advertising, dropped after ~3 minutes of silence and on reboot, and never written to the WCB's persisted peer list. Without this, an occasional device permanently consumes a peer slot on every board that hears it.

---

## Discovery — Learning the Mesh

The same adverts flow the other way. Your device maintains a neighbor table of every WCB *and* every other client device on the mesh, whether or not you register a callback.

### React to adverts

```cpp
void onNeighborHeard(const WCBNeighbor* n) {
    Serial.printf("%s (WCB%d) fw=%s\n", n->name, n->wcbNumber, n->fw);
}

wcb.onNeighbor(onNeighborHeard);
```

### Poll the table

```cpp
const WCBNeighbor* n = wcb.getNeighbor(3);
if (n) {
    Serial.printf("WCB3 is '%s', %d Maestros, S1 labeled '%s'\n",
                  n->name, n->maestroCount, n->portLabels[0]);
}

uint8_t howMany = wcb.neighborCount();
```

> **⚠️ Don't retain the pointer** across `update()` calls — copy anything you need to keep.

**What a neighbor tells you:**

| Field | Contents |
|---|---|
| `isClient` | `true` for a WCB_Client device, `false` for a WCB board |
| `temporary` | The advertiser flagged itself as a temporary peer |
| `wcbNumber` | 1–20 |
| `name` | WCB alias, or the client's device type |
| `fw` / `hwVer` / `hwRev` | Firmware version, WCB hardware version, client hardware revision |
| `capFlags` / `capTags` | WCB capability bitmap / client capability tags |
| `ctrlId` | The controller (special peer) this board links to; `0` = none |
| `maestroIds[]` / `maestroCount` | Maestro IDs hosted locally by that board |
| `portLabels[5]` | That board's serial port labels |
| `lastSeenMs` | `millis()` of the last advert heard |

---

## Auto-Join — Peers Without Planning

**On by default.** When your device decodes a WDP advert from a node it isn't already peered with — a WCB *or* another client device — it registers that node as an ESP-NOW peer **live**. Anything on the mesh becomes discoverable and reachable via `send()` without setting `wcb_quantity` to cover it, and without pre-registering slots for boards that may not exist.

A node is only joined after it has been heard advertising **at least twice**. Your own device and the special peer are never auto-joined.

> **📝 A learned peer is permanent.** It's saved to NVS and restored on every `begin()`. Heartbeats drive its online/offline state, but membership never self-evicts — cleanup is your call. (Devices that advertise themselves as *temporary* are the exception; see above.)

```cpp
wcb.setAutoJoin(false);        // pin the peer set to exactly 1..wcb_quantity (+ special)
wcb.forgetPeer(14);            // drop one learned peer
wcb.clearLearnedPeers();       // drop all of them
bool learned = wcb.isLearnedPeer(14);
```

`forgetPeer()` and `clearLearnedPeers()` never touch floor peers (`1..wcb_quantity`) or the special peer.

> **💡 Watch the peer table size.** ESP-NOW caps at roughly 20 peers. On a busy mesh, prune with `forgetPeer()` rather than letting learned peers accumulate.

---

## Channel Sync — Following the Mesh

From **1.19.0** the library takes part in [channel sync](Channel-Sync): when the mesh moves to another channel your device moves with it, and if it leads its group it searches for a board it misses. That's on by default. Your sketch has three jobs:

```cpp
// setup(), before begin()
wcb.setRegion("01");                 // the region every WCB uses (?REGION); "01" = channels 1-11
wcb.setMeshChannel(savedChannel);    // start where the mesh last was
wcb.onChannelMove([](uint8_t ch) {   // runs from update(), once per move
    saveChannel(ch);                 // persist it, so the next boot starts there
    return false;                    // false: the library switches the radio live
});
```

1. **Start where the mesh last was.** The library doesn't remember a move across a reboot — save it in `onChannelMove()` and hand it back with `setMeshChannel()` before `begin()`.
2. **Save a move when it happens.** Return `false` and the library switches the radio itself. A sketch that hosts a SoftAP must instead save, return `true`, and restart from its own `loop()` — never from inside the callback — so the access point comes up on the new channel.
3. **Set the region** if the mesh uses channel 12 or 13 — the same one every WCB has.

| Call | Does |
|---|---|
| `setChanSyncRank(rank)` | Who leads: lower leads. Default `100 + device id`, so every WCB and NaviCore (rank 0) lead before your device. `255` never leads, but still follows |
| `setChanSyncEnabled(false)` | Don't take part: never move, search or answer a search |
| `chanSyncMove(ch, &why)` | Move the whole mesh, like `?CHSYNC,MOVE` |
| `chanSyncSearchNow()` | Search now, if this device leads its group, like `?CHSYNC,SEARCH` |
| `printChanSyncStatus(Serial)` | The same status as `?CHSYNC` |

Give the device an identity with `setIdentity()` — its channel facts travel in its WDP advert. Channel sync needs ETM on the WCBs, as WDP does.

---

## Raw Packets — Custom Protocols on the Mesh

If you need to move something that isn't a WCB command — an OTA image, a binary telemetry struct, your own control protocol — you can ride the same ESP-NOW mesh without forking the receive path.

```cpp
void onRaw(const uint8_t* mac, const uint8_t* data, int len) {
    // Runs in the WiFi receive task — enqueue, don't process here.
}

wcb.onRawPacket(onRaw);
wcb.sendRawPacket(2, buffer, sizeof(buffer));   // unicast to WCB2
```

`onRawPacket()` fires for any received packet whose size is **not** the standard 252-byte WCB packet, after it has passed the network MAC-namespace gate. `sendRawPacket()` unicasts an arbitrary buffer to a WCB's MAC, registering the peer on demand.

> **⚠️ The callback runs in the ESP-NOW receive (WiFi) task.** Keep it minimal and defer anything blocking — especially flash writes — to your main loop. This is exactly the rule the WCB's own [OTA](OTA-Updates) implementation follows.

---

## Maestro Servo Control (WCBStream)

WCBStream lets you use the Pololu Maestro library exactly as normal — calling `maestro.setTarget()`, `maestro.runScript()`, etc. — but instead of writing bytes to a serial port, the bytes travel wirelessly over ESP-NOW to one or more WCBs that then forward them to the physical Maestro controller.

### How it works

1. You create a `WCBStream` targeting either a specific WCB + serial port, or the broadcast address.
2. You pass the `WCBStream` to the Pololu `MiniMaestro` or `MicroMaestro` constructor instead of a `Serial` object.
3. The Pololu library writes binary Pololu protocol bytes to `WCBStream` exactly as it would to a UART.
4. `wcb.update()` detects the inter-frame gap after each command burst and flushes the buffer wirelessly.
5. The receiving WCB writes those raw bytes directly to its serial port, and the Maestro executes the command.

### Two modes: broadcast (recommended) and unicast

**Broadcast** — send to every WCB that has a Maestro configured:

```cpp
WCBStream stream(broadcast);   // → all WCBs with Kyber_Remote configured
```

One ESP-NOW packet reaches every WCB simultaneously. WCBs that have `?KYBER,REMOTE` configured forward the bytes to their Maestro; all others ignore the packet.

**Broadcast is the recommended approach for servo passthrough.** Because a single packet serves the entire network regardless of Maestro count, latency stays low and the ESP-NOW channel stays uncongested even at high update rates. Use broadcast when you need continuous position updates or high-rate servo streaming. Requires `?KYBER,REMOTE,S<port>` on each WCB that has a Maestro wired to it.

The `broadcast` constant (value `0`) is defined in `WCBStream.h`.

**Unicast** — send to one specific WCB and serial port:

```cpp
WCBStream stream(2, 1);   // → WCB2, serial port 1
```

The target WCB does not need `?KYBER,REMOTE` configured. The unicast path writes the raw bytes directly to whatever port number is in the packet — the Kyber Remote flag is only checked on the broadcast path and is completely ignored for unicast. Unicast is perfectly acceptable for low-frequency operations like triggering a `RestartScript` on a known target, but for continuous servo streaming broadcast will give noticeably better performance.

### WCB-side requirement

**Unicast mode:** No special configuration needed on the receiving WCB. It forwards incoming raw bytes to the requested serial port automatically.

**Broadcast mode:** Each WCB that has a Maestro physically wired to it must have `?KYBER,REMOTE` configured on the appropriate serial port:

```
?KYBER,REMOTE,S<port>
```

Verify with `?config` — the Maestro serial port should show as a Kyber Remote port.

### Required library

`#include <PololuMaestro.h>` — install via Library Manager (search `PololuMaestro`).

### WCBClient must be declared before WCBStream

`WCBStream` self-registers with `WCBClient` during construction using a singleton. Always declare your `WCBClient` instance **before** any `WCBStream` instances at global scope. `wcb.update()` then flushes all streams automatically — no extra calls needed in `loop()`.

### Minimal example — unicast to one Maestro

```cpp
#include <WCBClient.h>
#include <WCBStream.h>
#include <PololuMaestro.h>

const uint8_t MAC_OCT2     = 0x5C;
const uint8_t MAC_OCT3     = 0x57;
const char*   PASSWORD     = "MyNetworkPassword";
const uint8_t WCB_QUANTITY = 3;
const uint8_t DEVICE_ID    = 20;

WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID);

// Target WCB2, serial port 1 — Maestro must be physically wired to WCB2 S1
WCBStream stream1(2, 1);

// Pass WCBStream to the Pololu library instead of a serial port.
// Device number must match the Device Number in Maestro Control Center (Serial Settings).
MiniMaestro maestro1(stream1, Maestro::noResetPin, /*device_number=*/1);

void setup() {
    Serial.begin(115200);
    wcb.begin();
}

void loop() {
    wcb.update();   // Drives heartbeats AND flushes WCBStream automatically

    // Move servo channel 0 to centre position (6000 = 1500µs in quarter-microseconds)
    maestro1.setTarget(0, 6000);
}
```

### Minimal example — broadcast to all Maestros

```cpp
#include <WCBClient.h>
#include <WCBStream.h>
#include <PololuMaestro.h>

WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID);

// Broadcast — every WCB with ?KYBER,REMOTE configured will receive and execute this
WCBStream maestroStream(broadcast);
MiniMaestro maestro(maestroStream, Maestro::noResetPin, /*device_number=*/1);

void setup() {
    Serial.begin(115200);
    wcb.begin();
}

void loop() {
    wcb.update();

    maestro.setTarget(0, 6000);   // Reaches all configured Maestros simultaneously
}
```

### Multiple Maestros — unicast

Up to 4 `WCBStream` instances are supported simultaneously. Each targets a different WCB + port combination. They self-register with `WCBClient` during construction — `wcb.update()` flushes all of them without any extra calls.

```cpp
WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID);

// Maestro 1 — WCB2 Serial1
WCBStream stream1(2, 1);
MiniMaestro maestro1(stream1, Maestro::noResetPin, 1);

// Maestro 2 — WCB2 Serial2
WCBStream stream2(2, 2);
MiniMaestro maestro2(stream2, Maestro::noResetPin, 2);

// Maestro 3 — WCB3 Serial1
WCBStream stream3(3, 1);
MiniMaestro maestro3(stream3, Maestro::noResetPin, 3);

void setup() {
    Serial.begin(115200);
    wcb.begin();
}

void loop() {
    wcb.update();   // Flushes all three streams automatically

    maestro1.setTarget(0, 6000);
    maestro2.setTarget(0, 6000);
    maestro3.setTarget(0, 6000);
}
```

### Maestro device number

The device number in `MiniMaestro`'s constructor corresponds to the **Device Number** setting in Maestro Control Center under the **Serial Settings** tab. It enables the Pololu protocol so each packet includes the `0xAA` start byte and device address.

- If you have **one Maestro** and are not using device addressing, use `Maestro::deviceNumberDefault` (255) for compact protocol.
- If you have **multiple Maestros** or your show control software addresses them by number, set it to the number configured in Maestro Control Center (typically 1, 2, 3...).

```cpp
// Compact protocol — one Maestro, no device addressing
MiniMaestro maestro(stream, Maestro::noResetPin, Maestro::deviceNumberDefault);

// Pololu protocol — device number 1
MiniMaestro maestro(stream, Maestro::noResetPin, 1);
```

### Pololu library methods

The Pololu library works identically over WCBStream as it does over a physical serial port. The most commonly used methods:

```cpp
// Set servo channel 0 to 1500µs centre (6000 quarter-microseconds)
maestro.setTarget(0, 6000);

// Set servo speed (lower = slower, 0 = unlimited)
maestro.setSpeed(0, 40);

// Set servo acceleration (lower = smoother, 0 = unlimited)
maestro.setAcceleration(0, 10);

// Run a script subroutine stored on the Maestro (subroutine number 5)
maestro.runScriptSubroutine(5);

// Stop the currently running script
maestro.stopScript();
```

Quarter-microsecond values for common positions:

| µs | Quarter-µs | Position |
|----|-----------|----------|
| 1000 | 4000 | Full left / min |
| 1500 | 6000 | Centre |
| 2000 | 8000 | Full right / max |

---

## Checksum Setting

The WCBClient library appends a CRC32 checksum to every outgoing command and verifies checksums on incoming commands. **This must match the `?ETM,CHKSM` setting on all WCBs in the network.**

The default on both the library and WCB firmware is **ON**. You only need to change this if your WCB network has checksums disabled.

```cpp
wcb.setChecksum(false);   // Disable — only if ?ETM,CHKSM,OFF on all WCBs
wcb.setChecksum(true);    // Enable (default — matches WCB factory default)
```

When enabled, the checksum suffix is automatically appended to outgoing commands and stripped from received commands before they reach your callback. You never see or handle the suffix.

When enabled, the usable command length is reduced from 200 to approximately 188 characters.

---

## Full Examples

Four complete example sketches are included with the library:

### BasicUsage.ino

Joins the network, broadcasts a command every 5 seconds, sends a unicast every 5 seconds, and prints received commands. No Maestro or serial wiring required — everything is wireless.

Good starting point for verifying your network credentials and ESP-NOW connectivity before adding Maestro control.

### MaestroUnicast.ino

Demonstrates WCBStream in unicast mode with two Maestros on different WCB + port targets. The Pololu library controls both Maestros through WCBStream — no serial wires from this ESP32 to any Maestro. Use this when you know exactly which WCB and port each Maestro is wired to.

### MaestroBroadcast.ino

Demonstrates WCBStream in broadcast mode using the `broadcast` constant. One command reaches every WCB with `?KYBER,REMOTE` configured simultaneously. Use this when you have Maestros on multiple WCBs and want a single command to ripple out to all of them.

### CombinedUsage.ino

Both text command sending/receiving AND Maestro control running simultaneously. Shows how to use `isOnline()` before sending critical unicast commands, how to register callbacks either in the constructor or after `begin()`, and how multiple WCBStream instances self-flush through a single `wcb.update()` call.

### NeighborDiscovery.ino

WDP in both directions: `setIdentity()` so the device announces itself to the mesh, plus `onNeighbor()` / `getNeighbor()` to enumerate every WCB and client device it hears. Start here to see what the mesh actually contains.

### SpecialPeer.ino

Communicating with an out-of-band special peer (e.g. NaviCore) via `enableSpecialPeer()` / `sendToSpecialPeer()`.

### MgmtRelay.ino

A management-relay device: joins as a **temporary** peer (`setTemporary(true)`) so it never becomes a permanent fixture on every board's peer list. The pattern behind managing a whole mesh from one connection.

### ChannelSync.ino

[Channel sync](#channel-sync--following-the-mesh) on a client device: the channel saved on every move and restored at boot, the region, and serial keys for the status, a search and a move.

### AllFeatures.ino

Everything the library exposes, in one sketch — useful as a reference when you're not sure which call you need.

---

## Quick Reference

```cpp
// Include
#include <WCBClient.h>
#include <WCBStream.h>       // Only needed for Maestro control
#include <PololuMaestro.h>   // Only needed for Maestro control

// Construct (WCBClient must come before WCBStream at global scope)
WCBClient wcb(mac_oct2, mac_oct3, password, wcb_quantity, device_id);
WCBClient wcb(mac_oct2, mac_oct3, password, wcb_quantity, device_id,
               commandCb, statusCb);   // With optional callbacks

// Setup / loop
wcb.begin();     // Call once from setup()
wcb.update();    // Call every loop() — heartbeats + WCBStream flush

// Send text commands
wcb.send(target_wcb, "command");     // Unicast to one WCB
wcb.broadcast("command");            // Broadcast to all WCBs
wcb.isOnline(wcb_number);           // true if that WCB is sending heartbeats

// Receive text commands
wcb.onCommand(callback);             // void fn(uint8_t senderID, const char* command)
wcb.onStatusChange(callback);        // void fn(uint8_t wcbID, bool online)

// Maestro via WCBStream — unicast to one WCB:port
WCBStream stream(target_wcb, target_port);
MiniMaestro maestro(stream, Maestro::noResetPin, device_number);
maestro.setTarget(channel, position);

// Maestro via WCBStream — broadcast to all WCBs with Kyber_Remote
WCBStream stream(broadcast);
MiniMaestro maestro(stream, Maestro::noResetPin, device_number);
maestro.setTarget(channel, position);

// Raw bytes (advanced)
wcb.sendRaw(wcbID, port, data, len);   // Unicast raw bytes to WCB:port
wcb.sendKyber(data, len);              // Broadcast raw bytes to all Kyber_Remote WCBs

// Discovery — announce yourself (WDP)
wcb.setIdentity("DeviceType", "1.0.0", "revB", "cap.tag");  // type + fw required
wcb.setTemporary(true);                 // adopt live, never persist (occasional devices)

// Discovery — learn the mesh
wcb.onNeighbor(callback);               // void fn(const WCBNeighbor* n)
wcb.getNeighbor(wcb_number);            // const WCBNeighbor* — don't retain across update()
wcb.neighborCount();

// Auto-join (default ON)
wcb.setAutoJoin(false);                 // pin peers to 1..wcb_quantity (+ special)
wcb.forgetPeer(id);                     // drop one learned peer
wcb.clearLearnedPeers();                // drop all learned peers
wcb.isLearnedPeer(id);

// Channel sync (1.19.0+, default ON)
wcb.setRegion("01");                    // before begin(); the region every WCB uses
wcb.setMeshChannel(savedChannel);       // before begin(); where the mesh last was
wcb.onChannelMove(callback);            // bool fn(uint8_t ch): save it; false = switch live
wcb.setChanSyncRank(rank);              // default 100 + id; 255 = never lead
wcb.setChanSyncEnabled(false);          // opt out
wcb.chanSyncMove(ch, &why);             // operator move of the whole mesh
wcb.printChanSyncStatus(Serial);

// Custom protocols on the mesh
wcb.onRawPacket(callback);              // non-252-byte packets; runs in the WiFi task
wcb.sendRawPacket(target_wcb, data, len);

// Out-of-band special peer (e.g. NaviCore)
wcb.enableSpecialPeer();
wcb.isSpecialPeerOnline();
wcb.sendToSpecialPeer("command");

// Checksum (must match ?ETM,CHKSM on WCBs)
wcb.setChecksum(true);    // Default — matches WCB factory default
wcb.setChecksum(false);   // Only if WCBs have CHKSM OFF
```
