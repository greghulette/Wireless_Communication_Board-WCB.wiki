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

- ✅ **Up to 8 WCBs** - Fully meshed network
- ✅ **Unicast & broadcast** - Send to one or all boards
- ✅ **200-character messages** - Per transmission
- ✅ **~100m range** - Line of sight typical
- ✅ **2.4GHz WiFi** - Standard WiFi frequencies
- ✅ **Password protected** - Prevent unauthorized access
- ✅ **Group isolation** - Multiple WCB networks can coexist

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

### MAC Address System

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
- `ZZ` = WCB number (1-8)

**Example network:**
```
WCB1: 02:22:33:00:00:01
WCB2: 02:22:33:00:00:02
WCB3: 02:22:33:00:00:03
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
02:22:33:00:00:01-08
```

**Network B:**
```
02:44:55:00:00:01-08
```

Networks ignore each other's messages automatically.

---

## Network Configuration

### Required Settings

All WCBs in the same network must have matching:
1. ESP-NOW password
2. 2nd MAC octet (M2)
3. 3rd MAC octet (M3)

### Step-by-Step Configuration

**Step 1: Set WCB number (unique per board):**
```
?WCB1    // On first board
?WCB2    // On second board
?WCB3    // On third board
```

**Step 2: Set total WCBs in system (same on all):**
```
?WCBQ3   // If you have 3 boards total
```

**Step 3: Set ESP-NOW password (same on all):**
```
?EPASSyour_password
```

**Step 4: Set MAC octets (same on all):**
```
?M222    // 2nd octet = 0x22
?M333    // 3rd octet = 0x33
```

**Step 5: Reboot:**
```
?REBOOT
```

### Quick Configuration

**Single command (change WCB number for each board):**
```
?HW24^?WCB1^?WCBQ3^?EPASSsecure123^?M222^?M333^?REBOOT
```

---

## Command Syntax

### Unicast (Send to Specific WCB)

**Format:**
```
;Wxmessage
```

Where:
- `x` = Target WCB number (1-8)
- `message` = Command to send

**Examples:**
```
;W2Test              // Send "Test" to WCB2
;W3;S1Hello          // Send ";S1Hello" to WCB3
;W1;M11              // Send ";M11" to WCB1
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
;Wx;Symessage
```

Where:
- `x` = Target WCB number
- `y` = Serial port on target WCB
- `message` = Data to send

**Examples:**
```
;W2;S1:PP100         // WCB2 Serial1 receives ":PP100"
;W3;S4Test           // WCB3 Serial4 receives "Test"
;W1;S2#SD0           // WCB1 Serial2 receives "#SD0"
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
- Broadcasts to WCB2's serial ports

---

### Example 2: Remote Servo Control

**Setup:**
- WCB1 in body with controller
- WCB2 in dome with Maestro on Serial1

**From controller on WCB1:**
```
;W2;M11
```

**Result:**
- WCB1 sends via ESP-NOW to WCB2
- WCB2 executes Maestro command
- Dome servo moves!

---

### Example 3: Synchronized Multi-Board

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

### Example 4: Cascading Commands

**Setup:**
- WCB1, WCB2, WCB3

**Command:**
```
;W1;M11^;T500^;W2;M11^;T500^;W3;M11
```

**Result:**
1. WCB1 Maestro sequence 1
2. Wait 0.5 seconds
3. WCB2 Maestro sequence 1
4. Wait 0.5 seconds
5. WCB3 Maestro sequence 1

---

### Example 5: Remote Serial Communication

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

### Example 6: Kyber Remote Mode

**Setup:**
- WCB1 with Kyber (no Maestro)
- WCB2 with Maestro (no Kyber)

**Configuration:**
```
// Both boards:
?KYBER_REMOTE^?REBOOT
```

**Usage:**
```
(Send Kyber commands to WCB1)
```

**Result:**
- Kyber on WCB1 processes commands
- Maestro data forwarded via ESP-NOW to WCB2
- Dome Maestro operates wirelessly!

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
| Max boards | 8 in network |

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

## Best Practices

### Network Planning

**1. Choose unique MAC octets:**
```
?M2AB^?M3CD    // Use values unlikely to conflict
```

Avoid:
- `?M200^?M300` - Too common
- `?M2FF^?M3FF` - Reserved for broadcast

**2. Use strong passwords:**
```
?EPASSmy_r2d2_network_2024   // Good
```

Avoid:
- `?EPASS123` - Too simple
- `?EPASSwcb` - Too obvious

**3. Document your network:**
```
Network: R2-D2
Password: my_r2d2_network_2024
MAC: 02:AB:CD:00:00:XX
WCB1: Dome
WCB2: Body
WCB3: Base
```

### Placement Optimization

**1. Central location:**
- Place boards to minimize max distance
- Consider all communication paths
- Test actual range in environment

**2. Avoid metal enclosures:**
- ESP32 antenna needs clear path
- Metal boxes severely reduce range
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

### Troubleshooting Process

**If messages not received:**

1. **Verify configuration:**
   ```
   ?CONFIG
   ```
   Check password and MAC octets match

2. **Test MAC addresses:**
   Look at boot message, verify correct format

3. **Check range:**
   Move boards closer together

4. **Test simple command:**
   ```
   ;W2A
   ```
   Simplest possible test

5. **Enable debug:**
   ```
   ?DON
   ```
   Watch for ESP-NOW messages

---

## Troubleshooting

### Messages Not Received

**Symptom:** Send command but target board doesn't respond

**Solutions:**
- ✅ Verify ESP-NOW password matches: `?CONFIG`
- ✅ Check MAC octets (M2, M3) match on all boards
- ✅ Verify WCB numbers are different (1-8)
- ✅ Check WCBQ matches total boards
- ✅ Boards within range (~100m line of sight)
- ✅ Test simple command: `;W2A`
- ✅ Enable debug: `?DON`

### Intermittent Communication

**Symptom:** Sometimes works, sometimes doesn't

**Solutions:**
- ✅ Check WiFi interference
- ✅ Move boards closer together
- ✅ Check for metal obstacles
- ✅ Verify stable power supply
- ✅ Test different antenna orientations
- ✅ Look for RF noise sources

### Wrong Board Responds

**Symptom:** Different board than intended receives message

**Solutions:**
- ✅ Verify WCB numbers are set correctly
- ✅ Check MAC addresses don't overlap
- ✅ Ensure no duplicate WCB numbers
- ✅ Test with `;Wx` commands (not broadcast)
- ✅ Review boot messages for MAC addresses

### Multiple Networks Interfering

**Symptom:** Boards from different projects responding

**Solutions:**
- ✅ Use different MAC octets for each network
- ✅ Use different passwords
- ✅ Verify M2/M3 values are unique per network
- ✅ Check boot messages show correct MAC

### No ESP-NOW at All

**Symptom:** No wireless communication working

**Solutions:**
- ✅ Verify ESP-NOW configured (not just serial mode)
- ✅ Check WiFi is initialized (boot message)
- ✅ Verify ESP32 board is functioning
- ✅ Test with two boards very close together
- ✅ Check antenna not damaged
- ✅ Try different ESP32 board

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

WCB automatically:
- Adds peers for all WCB numbers (1-8)
- Adds broadcast peer
- Removes source board from peer list
- Manages peer table dynamically

---

## Related Topics

- **[Getting Started](Getting-Started)** - Initial ESP-NOW setup
- **[Command Reference](Command-Reference)** - ESP-NOW commands
- **[Multi-Board Setup](Multi-Board-Setup)** - Configuring multiple WCBs
- **[Network Design](Network-Design)** - Planning your network
- **[Kyber Support](Kyber-Support)** - Wireless Kyber operation

---

**Navigation:** [← Serial Communication](Serial-Communication) | [Home](Home) | [Troubleshooting →](Troubleshooting)