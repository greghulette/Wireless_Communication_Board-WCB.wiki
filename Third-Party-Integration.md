# Third-Party Integration with WCBs

This page is for builders who want a device — their own ESP32, a custom controller, or any other ESP-NOW-capable board — to communicate **natively** on a WCB network as a full peer, rather than through a serial port.

---

## Table of Contents
- [Two Ways to Integrate](#two-ways-to-integrate)
- [Option 1: Serial Integration](#option-1-serial-integration-recommended)
- [Option 2: ESP-NOW Native Integration](#option-2-esp-now-native-integration)
  - [What Your Device Needs to Know](#what-your-device-needs-to-know)
  - [The MAC Address Scheme](#the-mac-address-scheme)
  - [The Password](#the-password)
  - [The Packet Structure](#the-packet-structure)
  - [Sending a Message](#sending-a-message)
  - [Receiving a Message](#receiving-a-message)
- [Should You Build a Library?](#should-you-build-a-library)
- [Recommended Approach](#recommended-approach)

---

## Two Ways to Integrate

There are two fundamentally different ways a third-party device can work with WCBs:

| Approach | How It Works | Who It's For |
|----------|-------------|--------------|
| **Serial** | Your device plugs into a WCB serial port and exchanges plain-text commands | Most builders — controllers, audio boards, Marcduino, etc. |
| **ESP-NOW Native** | Your device joins the WCB wireless network directly and sends/receives packets | Custom ESP32 builders who want true peer-to-peer wireless integration |

If you're connecting an off-the-shelf controller (Kyber, Marcduino, Stealth, etc.), stop here — you want **Option 1**. The serial path is simpler, more reliable, and requires nothing special on your end.

If you're building a custom ESP32 device and want it to participate as a true wireless peer on the WCB network — receiving broadcasts, sending commands, or even acting as a lightweight WCB substitute — then **Option 2** is for you.

---

## Option 1: Serial Integration *(Recommended)*

Connect your device to any available serial port on a WCB. Your device sends and receives plain-text command strings. The WCB handles everything else — routing, broadcasting, forwarding over ESP-NOW to other boards.

This is the right path for almost everyone. Your device doesn't need to know anything about ESP-NOW, MAC addresses, or network topology. It just sends a string and the WCB takes care of where it goes.

See [Serial Communication](Serial-Communication) for how to set up baud rates, broadcast settings, and port behavior, and [Command Reference](Command-Reference) for the command syntax your device should use.

---

## Option 2: ESP-NOW Native Integration

This path lets your ESP32-based device join the WCB network as a wireless peer. It can send commands to any WCB — or broadcast to all of them — without being physically connected by a wire. It can also *receive* messages that WCBs broadcast, which serial-connected devices cannot do.

This is more involved to implement but gives you the most flexibility. A device that does this is essentially a lightweight WCB — it participates in the same network with the same rules.

---

### What Your Device Needs to Know

To join a WCB ESP-NOW network, your device needs four pieces of information:

1. **The 2nd MAC octet** — set by the WCB network owner (e.g. `22`)
2. **The 3rd MAC octet** — set by the WCB network owner (e.g. `33`)
3. **The ESP-NOW password** — the shared passphrase for the network (up to 40 characters)
4. **Your device's ID** — what "number" your device is on the network (optional, but useful for targeted replies)

The MAC octets and password are the same on every WCB in the network. The WCB owner configures these during setup and they're visible with `?CONFIG` on any board.

---

### The MAC Address Scheme

Every WCB has a structured MAC address derived from the network's two configurable octets and the board's number:

```
02 : [Octet 2] : [Octet 3] : 00 : 00 : [WCB number in hex]
```

**Example with octets `22` and `33`:**

| Board | MAC Address |
|-------|-------------|
| WCB1 | `02:22:33:00:00:01` |
| WCB2 | `02:22:33:00:00:02` |
| WCB10 | `02:22:33:00:00:0A` |
| WCB20 | `02:22:33:00:00:14` |

The broadcast MAC — used to reach *all* WCBs at once — follows a different pattern:

```
FF : [Octet 2] : [Octet 3] : FF : FF : FF
```

So for the same network: `FF:22:33:FF:FF:FF`

Your device needs to know the broadcast MAC and the individual MACs of any WCBs it wants to send to directly. You calculate them from the two octets the owner tells you — you don't need to read them off the boards.

---

### The Password

The password is embedded in every packet your device sends. If the password in a received packet doesn't match what a WCB expects, the WCB silently discards the message.

This means your device must use the exact same password string, including capitalization and any special characters. The password can be up to 40 characters.

---

### The Packet Structure

Every ESP-NOW message on a WCB network uses the same fixed layout. It contains four logical fields:

| Field | Size | Purpose |
|-------|------|---------|
| **Password** | 40 characters | Must match the network password exactly |
| **Sender ID** | 4 characters | The number of the sending device ("1"–"20", or "0" for anonymous) |
| **Target ID** | 4 characters | "0" = broadcast to all, "1"–"20" = a specific WCB |
| **Command** | 200 characters | The actual command string to execute |

The total packet is approximately 250 bytes, which fits within ESP-NOW's built-in payload limit.

This structure is fixed — it does not change based on the content of the command. Every packet, regardless of what command it carries, uses this same format. WCBs will reject any packet that doesn't fit this structure.

---

### Sending a Message

To send a command from your device to the WCB network, you:

1. Build a packet with the four fields above
2. Set the password to match the network
3. Set your sender ID (or "0" if you don't have a permanent ID on the network)
4. Set the target — "0" to broadcast, or a WCB number to target one board
5. Set the command string — any valid WCB command
6. Transmit it via ESP-NOW to the appropriate MAC address
   - If broadcasting: use the broadcast MAC (`FF:XX:YY:FF:FF:FF`)
   - If targeting a specific board: use that board's MAC (`02:XX:YY:00:00:ZZ`)

The WCB receives the packet, verifies the password, and executes the command exactly as if it had arrived on a serial port.
NEW SKETCH
164165166167168169170171172173174175176177178179180181182183184185186187188
  uint8_t mainLoopDelayVar = 5;


///////////////////////////////////////////////////////////////////////
  ///*****                Status Variables                     *****///
  /////////////////////////////////////////////////////////////////////

  unsigned long keepAliveMillisDuration = 15000;
  unsigned long blkeepAliveAge;
  unsigned long blkeepaliveAgeMillis;



---

### Receiving a Message

Your device can also *receive* ESP-NOW packets from WCBs — either broadcasts or messages addressed to your device's MAC.

To receive broadcasts, you need to register the WCB broadcast MAC as a peer and listen for incoming packets. When a WCB broadcasts a command (for example, all boards broadcasting `:PP100`), your device will receive that packet and can act on the command field.

To receive targeted messages addressed to your device, WCBs in the network need to know your MAC address and your ID — just like they know each other's. This is the main constraint: WCBs currently build their peer list from the configured `?WCBQ` quantity. A custom device that sits outside that numbering scheme won't automatically receive targeted unicast messages unless the MAC is registered on the WCBs.

For most integration scenarios, **receiving broadcasts is sufficient** and requires no changes to the WCB configuration.

---

## Should You Build a Library?

This is a fair question. A library would let other builders add `#include <WCBClient.h>` to their sketch and call something like `wcb.broadcast(":PP100")` without thinking about packet structs or MAC math.

**Arguments for building a library:**
- Hides the packet format details — callers don't need to know the struct layout
- MAC address calculation is a formula that's easy to get wrong; a library gets it right once
- Peer registration and init boilerplate is identical every time
- If the packet format ever changes, library users get the fix automatically
- A library is easier to document, version, and point people to

**Arguments against (or for a reference sketch instead):**
- The integration surface is genuinely small — it's one struct, a MAC formula, and a send call. Most ESP32 builders can implement that from a clear explanation in a few minutes.
- A formal Arduino library adds publishing, versioning, and maintenance overhead for what is a community hobby project
- Builders who understand what's actually happening can debug problems themselves; those relying on a library abstraction often can't
- A reference sketch posted in the wiki is lower friction to share and update than a library in the Arduino Library Manager

**The honest answer:** The packet format is stable and the struct is simple enough that a well-documented reference sketch is probably the right starting point. If demand grows — multiple people building ESP-NOW-native WCB clients — then wrapping it into a library becomes worth the effort.

---

## Recommended Approach

For most custom integrations, the recommended path is:

1. **Start with serial.** If your device has a UART, connect it to a WCB serial port. You'll be up and running in minutes with zero ESP-NOW implementation work.

2. **Go native ESP-NOW only if you have a specific reason.** Good reasons: you need wireless receive capability (not just transmit), you're building a device with no UART, or you're building something that genuinely needs to act as a full WCB peer.

3. **If you go native, implement it directly from this page.** The protocol is small. Understand the MAC scheme, copy the struct layout exactly, embed the password, and send. Test by broadcasting — if nearby WCBs respond, you're on the network.

4. **Document your device's MAC and ID for the WCB owner.** If your device needs WCBs to send *to* it (not just broadcast), the WCB owner will need to know your device's MAC so they can manage peer registration.

---

## Related Topics

- **[ESP-NOW Communication](ESP-NOW-Communication)** — Full protocol details, addressing, and network isolation
- **[Serial Communication](Serial-Communication)** — Serial port setup and command routing
- **[Command Reference](Command-Reference)** — All commands your device can send
- **[Network Design](Network-Design)** — Planning a multi-WCB system
- **[ETM](ETM)** — Ensured Transmission Mode (ACK/retry/heartbeat) — ETM is WCB-to-WCB only; third-party devices do not need to implement ETM

---

**Navigation:** [← ESP-NOW Communication](ESP-NOW-Communication) | [Home](Home)
