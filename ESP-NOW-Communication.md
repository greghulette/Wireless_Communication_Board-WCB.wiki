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

### Example 2: Cascading Commands

**Setup:**
- WCB1, WCB2, WCB3

**Command:**
```
;W1;M11^;T500^;W2;:PP100^;T500^;W3<SE01>
```

**Result:**
1. WCB1 Maestro sequence 1
2. Wait 0.5 seconds
3. WCB2 :PP100
4. Wait 0.5 seconds
5. WCB3 <SE01>

---

### Example 3: Remote Serial Communication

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

**2. Use unique passwords:**
```
?EPASSmy_r2d2_greghulette_2024   // Good
?EPASSastromech                  // Bad
```

Avoid:
- `?EPASS123` - Too simple
- `?EPASSastromech ` - Too obvious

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
- Metal boxes severely reduce range (Having all inside the metal R2 is fine since it's not passing through the metal to get to other WCBs)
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
6. ## ESP-NOW Statistics Overview

    The WCB firmware tracks ESP-NOW transmission statistics across three categories:

    - **Command Messages** - Standard WCB commands sent between boards (`;Sx`, `;Wx`, `;Mx`, broadcasts)
    - **PWM Passthrough** - PWM servo control transmissions (`;P` commands)
    - **Raw Data (Kyber)** - Binary protocol forwarding for Maestro/Kyber communication

    Statistics track all transmissions since the last reboot, helping you monitor network health and diagnose communication issues.

    ---

    ## Viewing Statistics

    ### Stats Command
    ```
    ?STATS
    ```

    Displays ESP-NOW statistics including:
    - Transmission attempts and successes per category
    - Success rates as percentages
    - Combined totals when multiple categories are active

    ### Example Output

    **Basic usage (commands only):**
    ```
    --- ESP-NOW Statistics (Since Last Reboot) ---
    Command Messages:
    Attempts: 1,234, Success: 1,234, Failed: 0
    Success Rate: 100.00%
    --- End of ESP-NOW Statistics ---
    ```

    **With PWM active:**
    ```
    --- ESP-NOW Statistics (Since Last Reboot) ---
    Command Messages:
    Attempts: 1,234, Success: 1,234, Failed: 0
    Success Rate: 100.00%

    PWM Passthrough:
    Attempts: 5,678, Success: 5,678, Failed: 0
    Success Rate: 100.00%

    Combined Total:
    Attempts: 6,912, Success: 6,912, Success Rate: 100.00%
    --- End of ESP-NOW Statistics ---
    ```

    **With Kyber bridging active:**
    ```
    --- ESP-NOW Statistics (Since Last Reboot) ---
    Command Messages:
    Attempts: 987, Success: 987, Failed: 0
    Success Rate: 100.00%

    Raw Data (Kyber):
    Attempts: 2,456, Success: 2,456, Failed: 0
    Success Rate: 100.00%

    Combined Total:
    Attempts: 3,443, Success: 3,443, Success Rate: 100.00%
    --- End of ESP-NOW Statistics ---
    ```

    ---

    ## Understanding the Statistics

    ### Category Display Logic

    The stats display adapts based on your configuration:

    - **Command Messages** - Always displayed (core functionality)
    - **PWM Passthrough** - Only shown if PWM mappings are active and transmissions have occurred
    - **Raw Data (Kyber)** - Only shown if `?KYBER_LOCAL` or `?KYBER_REMOTE` is configured, or if bridging transmissions have occurred
    - **Combined Total** - Only shown when multiple categories are active

    ### Interpreting Activity Levels

    **Command Messages:**
    - Low activity (< 100 attempts) - Manual control or infrequent automation
    - Moderate activity (100-1,000) - Active stored command sequences
    - High activity (> 1,000) - Continuous automation with frequent serial communication

    **PWM Passthrough:**
    - Frequency depends on `PWM_MIN_TRANSMIT_INTERVAL` setting (default: 15ms)
    - Default yields ~66 transmissions per second per channel when servo is moving
    - 5-10 minutes of testing = thousands of attempts is normal

    **Raw Data (Kyber):**
    - Varies based on Maestro script complexity
    - Continuous servo movements = sustained high traffic
    - Intermittent scripts = burst patterns with quiet periods

    ---

    ## Resetting Statistics

    Statistics automatically reset on every board reboot. There is no command to clear stats during operation.

    To reset statistics:
    ```
    ?REBOOT
    ```

    Or power cycle the board.

    **Use Case:** To measure performance over a specific test period:
    1. Reboot the board
    2. Run your test scenario
    3. Check statistics with `?STATS`

    ---

    ## Monitoring Network Health

    ### Establishing Performance Baselines

    To understand your system's normal behavior:

    1. Power on/reboot: `?REBOOT`
    2. Operate normally for 5-10 minutes
    3. Check statistics: `?STATS`
    4. Document typical transmission counts and success rates

    ### Success Rate Interpretation

    With proper configuration, you should see 100% success rates. If you see failures:

    - **< 99.9% success** - Investigate immediately
    - Check for wireless interference
    - Verify boards are within ESP-NOW range (< 100m line-of-sight)
    - Confirm MAC octets match across boards (`?CONFIG`)
    - Verify ESP-NOW passwords match (`?CONFIG`)

    ### Activity Pattern Analysis

    **Steady Command Activity:**
    - Indicates active serial communication or automation
    - Normal during demonstrations or testing

    **Burst PWM Activity:**
    - PWM only transmits when values change beyond threshold
    - Servos at rest = low/zero PWM attempts
    - Active movement = high PWM transmission rates

    **Continuous Kyber Activity:**
    - Normal during complex Maestro script sequences
    - Bidirectional communication between Maestro and Kyber generates sustained traffic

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
- ✅ Ensure you are not sending a WCB message to the board you are transmitting from (i.e. don't send a message to WCB 1 from WCB1)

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
- ✅ Verify M2/M3 values are unique per droid
- ✅ Check boot messages show correct MAC

### No ESP-NOW at All

**Symptom:** No wireless communication working

**Solutions:**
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

**Navigation:** [← Serial Communication](Serial-Communication) | [Home](Home) | [Stored Commands →](Broadcast)