# ESP-NOW Communication

ESP-NOW is the wireless communication protocol that enables WCB boards to communicate with each other without requiring a WiFi router. This creates a fast, reliable mesh network perfect for droid and robotics applications.

---

## Table of Contents
- [Overview](#overview)
- [How ESP-NOW Works](#how-esp-now-works)
- [Network Configuration](#network-configuration)
- [Command Syntax](#command-syntax)
- [Usage Examples](#usage-examples)
- [Technical Details](#technical-details)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

### What is ESP-NOW?

ESP-NOW is a connectionless communication protocol developed by Espressif that enables:
- **Fast communication** - Low latency (~5-10ms)
- **No router needed** - Direct device-to-device
- **Low power** - Efficient wireless transmission
- **Reliable** - Automatic retries and acknowledgment
- **Secure** - Password-protected networks

### Key Features

- ✅ **Up to 20 WCBs** - Fully meshed network
- ✅ **Unicast & broadcast** - Send to one or all boards
- ✅ **200-character messages** - Per transmission
- ✅ **~100m range** - Line of sight typical
- ✅ **2.4GHz WiFi** - Standard WiFi frequencies, on one mesh channel (`?WCBCH`, 1–11, default 1; 12–13 under a [region](Channel-Sync#region-channels-12-and-13) that allows them) that every board must share — [channel sync](Channel-Sync) keeps them together
- ✅ **Password protected** - Prevent unauthorized access
- ✅ **Group isolation** - Multiple WCB networks can coexist

> **📝 WiFi shares the radio (7.0).** A WCB can also host or join a [WiFi](WiFi) network. It always runs on the mesh channel, so ESP-NOW keeps working alongside it.

### Benefits for Droid Builders

**No slip ring needed:**
- Dome and body communicate wirelessly
- No physical connection required
- Eliminates slip ring maintenance

**Simplified wiring:**
- Reduce cables between sections
- Easier assembly/disassembly
- Cleaner installation

**Flexible placement:**
- Put boards anywhere within range
- No wire length constraints
- Easy to add new boards

---

## How ESP-NOW Works

### Network Architecture

WCBs form a fully meshed network:

```
        WCB1 ←→ WCB2
         ↕  ×  ↕
        WCB3 ←→ WCB4
```

Every board can communicate with every other board directly.

## MAC Address System

A MAC address is a unique hardware identifier used to distinguish devices on a network. It consists of 6 groups of two hexadecimal digits (0-9, A-F) called octets, separated by colons — for example `02:22:33:00:00:01`. Each WCB is assigned a MAC address that determines how it sends and receives ESP-NOW messages.

Each WCB has a unique MAC address:

**Format:**
```
02:XX:YY:00:00:ZZ
```

Where:
- `02` = Fixed (locally administered)
- `XX` = 2nd octet (user-configured)
- `YY` = 3rd octet (user-configured)
- `00:00` = Fixed
- `ZZ` = WCB number (1-20, hex)

**Example network:**
```
WCB1:  02:22:33:00:00:01
WCB2:  02:22:33:00:00:02
WCB3:  02:22:33:00:00:03
...
WCB10: 02:22:33:00:00:0A
WCB20: 02:22:33:00:00:14
```

### Broadcast MAC Address

```
FF:XX:YY:FF:FF:FF
```

Where `XX` and `YY` match the network's 2nd and 3rd octets.

**Example:**
```
Broadcast: FF:22:33:FF:FF:FF
```

### Group Isolation

Different WCB networks use different MAC octets:

**Network A:**
```
02:22:33:00:00:01-14  (WCB1–WCB20)
```

**Network B:**
```
02:44:55:00:00:01-14  (WCB1–WCB20)
```

Networks ignore each other's messages automatically.

---

## Network Configuration

### Required Settings

All WCBs in the same network must have matching:
1. ESP-NOW password
2. 2nd MAC octet (M2)
3. 3rd MAC octet (M3)

### Configuration Commands

**Set 2nd MAC octet:**
```
?MAC,2,XX
```

**Set 3rd MAC octet:**
```
?MAC,3,XX
```

Where `XX` is a one- or two-digit hex value (e.g. `22`, `AB`, `FF`).

**Set ESP-NOW password:**
```
?EPASS,yourpassword
```

**Set number of WCBs in network:**
```
?WCBQ,n
```

**Set this board's WCB number:**
```
?WCB,n
```

**Examples:**
```
?MAC,2,22            // Set 2nd octet to 0x22
?MAC,3,33            // Set 3rd octet to 0x33
?EPASS,my_r2d2_net    // Set network password
?WCBQ,3               // 3 WCBs in this network
?WCB,1                // This board is WCB1
?reboot               // Reboot to apply MAC changes
```

> **Note:** MAC address changes require a reboot to take effect.

> **📝 `?WCBQ` is a floor, not a ceiling.** It sets the peers registered at boot, but with [WDP](WDP-Discovery) auto-join (on by default) boards heard on the mesh join beyond it automatically and are remembered. You no longer have to update every board's quantity when you add one. See [Peer Management](#peer-management).

---

## Command Syntax

### Unicast (Send to Specific WCB)

**Format:**
```
;Wxmessage           (WCB 1–9, legacy — no comma)
;Wx,message          (WCB 1–20, comma format)
```

Where:
- `x` = Target WCB number (1-20)
- `message` = Command to send

> **📝 Note:** For WCBs 1–9, both `;W2Test` and `;W2,Test` work. For WCBs 10–20, the comma is **required**: `;W10,Test`, `;W13,;S4Test`.

**Examples:**
```
;W2Test              // Send "Test" to WCB2 (legacy format)
;W2,Test             // Same, using comma format
;W3,;S1Hello         // Send ";S1Hello" to WCB3
;W1,;M11             // Send ";M11" to WCB1
;W10,;S2:PP100       // Send to WCB10 (comma required)
;W13,;S4Test         // Send to WCB13, Serial4
```

### Broadcast (Send to All WCBs)

**Format:**
```
message
```

Just send the command without WCB prefix.

**Examples:**
```
:PP100               // Broadcast to all WCBs
;M00                 // All WCBs execute
Test123              // Broadcast "Test123"
```

### WCB-to-WCB Serial Forwarding

**Format:**
```
;Wx;Symessage        (WCB 1–9, legacy)
;Wx,;Symessage       (WCB 1–20, comma format)
```

Where:
- `x` = Target WCB number (1-20)
- `y` = Serial port on target WCB
- `message` = Data to send

**Examples:**
```
;W2;S1:PP100         // WCB2 Serial1 receives ":PP100" (legacy)
;W2,;S1:PP100        // Same, comma format
;W3,;S4Test          // WCB3 Serial4 receives "Test"
;W13,;S2#SD0         // WCB13 Serial2 receives "#SD0" (comma required)
```

---

## Usage Examples

### Example 1: Simple Board-to-Board

**Setup:**
- WCB1 in body
- WCB2 in dome

**From WCB1 (or connected device):**
```
;W2Hello
```

**Result:**
- WCB2 receives "Hello"
- Broadcasts to all of WCB2's serial ports

---

### Example 2: Synchronized Multi-Board

**Setup:**
- WCB1 (dome), WCB2 (body), WCB3 (base)
- All have Maestros

**From any WCB:**
```
;M01
```

**Result:**
- Broadcast to all WCBs
- All three Maestros execute sequence 1
- Synchronized movement!

---

### Example 3: Cascading Commands

**Setup:**
- WCB1, WCB2, WCB3

**Command:**
```
;W1;M11^;W2:PP100^;W3<SE01>
```

**Result:**
1. WCB1 Maestro sequence 1
2. WCB2 executes :PP100
3. WCB3 executes \<SE01\>

---

### Example 4: Remote Serial Communication

**Setup:**
- Device on WCB1 Serial3
- Device on WCB2 Serial4
- Devices need to talk to each other

**From WCB1 device (to WCB2):**
```
;W2;S4Message from WCB1
```

**From WCB2 device (to WCB1):**
```
;W1;S3Message from WCB2
```

**Result:** Bidirectional communication between remote devices

---

## Technical Details

### Message Structure

**ESP-NOW packet format:**
```cpp
struct espnow_struct_message {
  char structPassword[40];       // Network password
  char structSenderID[4];        // Sending WCB number
  char structTargetID[4];        // Target WCB number (or "0" for broadcast)
  uint8_t structCommandIncluded; // true if command present
  char structCommand[200];       // Command data
};
```

**Total packet size:** ~250 bytes

### Communication Process

**Sender (WCB1 sending to WCB2):**
1. Parse command: `;W2Test`
2. Create ESP-NOW packet
3. Set password, sender ID (1), target ID (2)
4. Add command: "Test"
5. Look up WCB2's MAC address
6. Transmit via ESP-NOW
7. Wait for acknowledgment

**Receiver (WCB2):**
1. Receive ESP-NOW packet
2. Verify password matches
3. Check MAC octets match network
4. Parse sender/target IDs
5. If for this board or broadcast:
   - Extract command
   - Enqueue for processing
   - Execute like any local command

### Performance Characteristics

| Metric | Value |
|--------|-------|
| Latency | 5-15ms typical |
| Range | ~100m line of sight |
| Through walls | ~20-50m (varies by construction) |
| Packet success rate | 99%+ with good signal |
| Max message size | 200 characters |
| Max boards | 20 in network |

### Range Factors

**Increases range:**
- ✅ Line of sight
- ✅ Higher placement
- ✅ Fewer obstacles
- ✅ Away from 2.4GHz sources

**Decreases range:**
- ❌ Walls (especially metal/concrete)
- ❌ Other WiFi networks
- ❌ Bluetooth devices
- ❌ Microwave ovens
- ❌ Metal enclosures

### Security

**Password protection:**
- 40-character password
- Checked on every message
- Wrong password = message ignored
- Use complex passwords for security

**MAC address filtering:**
- Only accepts messages from same network
- 2nd and 3rd octets must match
- Prevents cross-network interference

---

## ESP-NOW Statistics

The WCB firmware tracks ESP-NOW transmission statistics when ETM is enabled:

Statistics track all transmissions since the last reboot, helping you monitor network health and diagnose communication issues.

### Viewing Statistics

```
?STATS
```

Displays ESP-NOW statistics including transmission attempts, successes, failures, and success rates per category.

### Example Output
```
-- ESP-NOW Statistics (Since Last Reboot) ---
Unicast Command Messages:
  Transmission Attempts: 54, Delivered: 54, Failed: 0
  Delivery Success Rate: 100.00%

--------------- ETM Per-Board Statistics ---------------
WCB2: Sent: 27, ACKd: 27, Retries: 0, Failed: 0, Online (last seen 2s ago)
WCB3: Sent: 27, ACKd: 27, Retries: 0, Failed: 0, Online (last seen 6s ago)
--------------------------------------------------------
--- End of ESP-NOW Statistics ---
```

### Resetting Statistics

Statistics automatically reset on every board reboot or reset with ```?STATS,RESET``` command.

To reset statistics:
```
?STATS,RESET
or
?reboot
```

Or power cycle the board.

### Success Rate Interpretation

With proper configuration, you should see 100% success rates. If you see failures:

- **< 99.9% success** - Investigate immediately
- Check for wireless interference
- Verify boards are within ESP-NOW range (< 100m line-of-sight)
- Confirm MAC octets match across boards (`?config`)
- Verify ESP-NOW passwords match (`?config`)

---

## Best Practices

### Network Planning

**1. Choose unique MAC octets:**
```
?MAC,2,AB^?MAC,3,CD    // Use values unlikely to conflict
```

Avoid:
- `?MAC,2,00^?MAC,3,00` - Too common
- `?MAC,2,FF^?MAC,3,FF` - Reserved for broadcast

**2. Use unique passwords:**
```
?EPASS,my_r2d2_greghulette_2024   // Good
?EPASS,astromech                  // Bad - too obvious
```

**3. Document your network:**
```
Network: R2-D2
Password: my_r2d2_network_2024
MAC: 02:AB:CD:00:00:XX
WCB1: Body
WCB2: Dome
WCB3: Dome Plate
```

### Placement Optimization

**1. Central location:**
- Place boards to minimize max distance
- Consider all communication paths
- Test actual range in environment

**2. Avoid metal enclosures:**
- ESP32 antenna needs clear path
- Metal boxes severely reduce range
- Having all boards inside the metal R2 is fine since signals aren't passing through metal to reach each other
- Use plastic enclosures when possible

**3. Antenna orientation:**
- PCB antennas are directional
- Parallel boards = better signal
- Test different orientations

### Testing Procedure

**1. Test basic ESP-NOW:**
```
;W2Test    // From WCB1 to WCB2
```

**2. Test broadcast:**
```
Test       // Should reach all boards
```

**3. Test range:**
- Start close together
- Gradually increase distance
- Note where connection becomes unreliable
- Stay within reliable range

**4. Test with interference:**
- Turn on WiFi devices
- Test near other electronics
- Verify still reliable

**5. Enable debug if needed:**
```
?DEBUG,ON
```

---

## Troubleshooting

### Messages Not Received

**Symptom:** Send command but target board doesn't respond

**Solutions:**
- ✅ Verify ESP-NOW password matches: `?config`
- ✅ Check MAC octets (M2, M3) match on all boards
- ✅ Verify WCB numbers are different (1-20)
- ✅ Check `?WCBQ,n` matches total number of boards
- ✅ Boards within range (~100m line of sight)
- ✅ Test simple command: `;W2A`
- ✅ Enable debug: `?DEBUG,ON`
- ✅ Do not send a unicast message to the same board you are transmitting from

---

### Intermittent Communication

**Symptom:** Sometimes works, sometimes doesn't

**Solutions:**
- ✅ Check WiFi interference
- ✅ Move boards closer together
- ✅ Check for metal obstacles
- ✅ Verify stable power supply
- ✅ Test different antenna orientations
- ✅ Look for RF noise sources

---

### Wrong Board Responds

**Symptom:** Different board than intended receives message

**Solutions:**
- ✅ Verify WCB numbers are set correctly
- ✅ Check MAC addresses don't overlap
- ✅ Ensure no duplicate WCB numbers
- ✅ Test with `;Wx` commands (not broadcast)
- ✅ Review boot messages for MAC addresses

---

### Multiple Networks Interfering

**Symptom:** Boards from different projects responding

**Solutions:**
- ✅ Use different MAC octets for each network
- ✅ Use different passwords
- ✅ Verify M2/M3 values are unique per droid
- ✅ Check boot messages show correct MAC

---

### No ESP-NOW at All

**Symptom:** No wireless communication working

**Solutions:**
- ✅ Verify ESP32 board is functioning
- ✅ Test with two boards very close together
- ✅ Check antenna not damaged
- ✅ Try different ESP32 board

---

### Range Issues

**Symptom:** Short range, works only when very close

**Solutions:**
- ✅ Remove metal enclosures
- ✅ Reorient antennas
- ✅ Check for interference sources
- ✅ Test in different location
- ✅ Verify power supply is adequate
- ✅ Check antenna connections on board

---

## Advanced Topics

### Loopback Prevention

WCB automatically prevents message loops:
```cpp
if (lastReceivedViaESPNOW) {
    // Don't broadcast back via ESP-NOW
    return;
}
```

This prevents infinite loops when boards broadcast.

### Raw Data Bridging

For Kyber support, WCB bridges raw serial data:
```cpp
sendESPNowRaw(buffer, length);
```

This maintains protocol integrity for Maestro communication.

### Peer Management

A board's peer set is built from four sources:

```
active peers = {1..WCBQ}  ∪  {learned}  ∪  {temporary}  ∪  {controller}
                 the floor   auto-join     temporary flag   tracked separately
```

**At boot,** the WCB:
- Registers peers for all WCB numbers up to `?WCBQ,n` — **the floor**
- Restores every peer it previously learned (saved in NVS)
- Adds the broadcast peer
- Skips its own board number

**While running,** with [WDP](WDP-Discovery) auto-join enabled (the default):
- A board heard advertising **twice** is registered as a peer live and remembered across reboots
- A device advertising itself as **temporary** is registered live but never persisted — evicted after ~50 s of silence and gone on reboot
- A live `?WCBQ` change reconciles registrations **without a reboot**

> **⚠️ `?WCBQ` is a floor, not a ceiling.** It no longer limits which boards you can talk to — it just guarantees a set of peers exists before the first advert arrives. Boards beyond it join on their own.

> **📝 Learned peers are permanent.** They never age out, so a powered-down board stays a member and simply shows offline. Removal is deliberate: `?WDP,FORGET,<id>` or `?WDP,CLEAR`.

**Peer table limit:** ESP-NOW caps at roughly **20 peers**. Since learned peers accumulate permanently, prune with `?WDP,FORGET,<id>` on a mesh you rearrange often rather than letting the table fill.

Check what a board is actually meshed with:
```
?PEERSLIVE          // live membership count
?WDP,LIST           // who they are
```

**This works because MAC addresses are derived, not learned.** Every board forces its radio MAC to `02:<oct2>:<oct3>:00:00:<id>` — so knowing a board's number *is* knowing its address, and "add a peer" is a purely local operation with no handshake needed. An advert can never supply a MAC or redirect traffic.

---

## Related Topics

- **[Getting Started](Getting-Started)** - Initial ESP-NOW setup
- **[Command Reference](Command-Reference)** - ESP-NOW commands
- **[Network Design](Network-Design)** - Configuring multiple WCBs
- **[ETM](ETM)** - Ensured Transmission Mode for guaranteed delivery
- **[WDP — Wireless Discovery](WDP-Discovery)** - Auto-join, discovery, and the neighbor table
- **[Kyber Support](Kyber-Support)** - Wireless Kyber operation

---

**Navigation:** [← Serial Communication](Serial-Communication) | [Home](Home) | [Stored Commands →](Stored-Commands)