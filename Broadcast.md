# Broadcasts

## Overview

The WCB system supports broadcasting commands to multiple devices simultaneously through both serial ports and wireless ESP-NOW communication. This allows a single command to control multiple connected devices without explicitly targeting each one.

## How Broadcasts Work

### Automatic Broadcasting

When a command is sent **without** a specific target prefix (like `;S` for serial or `;W` for WCB), it is automatically broadcast to:

1. **All enabled serial ports** - except those restricted by Kyber configuration, PWM usage, or the source port
2. **All WCBs in the network** - via ESP-NOW wireless communication

**Example:**
```
HP0
```
This command will be sent to all enabled serial ports AND broadcast wirelessly to all WCBs in your network.

### Targeted (Unicast) Commands

Targeted commands **always work** regardless of broadcast settings:

**Serial targeting:**
```
;S2HP0          // Always sent to Serial2, even if broadcasts disabled
```

**WCB targeting:**
```
;W2HP0          // Always sent to WCB2, not a broadcast
```

**Broadcast:**
```
HP0             // Sent to all enabled destinations
```

### ESP-NOW Broadcasting

ESP-NOW broadcasts always occur for broadcast commands (unless overridden by serial mappings), sending to all WCBs in the configured network. The system uses a special broadcast MAC address based on your configured octets:
```
FF:XX:YY:FF:FF:FF
```
Where `XX` is your configured 2nd octet and `YY` is your 3rd octet. This ensures you are not broadcasting to other WCB systems.

## Understanding Broadcast Types

There are two independent types of broadcast controls in the WCB system:
- **Broadcast Input** - Controls whether incoming data on a port triggers broadcasts to other devices
- **Broadcast Output** - Controls whether a port receives broadcast messages from other sources

### Broadcast Input Control (Source Filtering)

**Purpose:** Controls whether commands **received on a specific serial port** are allowed to trigger broadcasts to other devices.

**Command:**
```
?BCAST,IN,Sx,ON     // Allow broadcasts from this port (default)
?BCAST,IN,Sx,OFF    // Block broadcasts from this port
```

**How it works:**
- Determines if incoming data on a port should be broadcast to the system
- When blocked, the port is "muted" - its incoming data won't trigger broadcasts
- **Important:** Targeted (unicast) commands still work normally - only broadcasts are affected

**Example:**
```
Serial4 receives: "test"

If Serial4 input broadcast ALLOWED (?BCAST,IN,S4,ON):
  -> Forwards to all other ports + ESP-NOW broadcast

If Serial4 input broadcast BLOCKED (?BCAST,IN,S4,OFF):
  -> Blocked - message stays local, no broadcast occurs

Serial4 receives: ";S2test"  (targeted to Serial2)
  -> Still sent to Serial2 (unicast commands always work)
```

**Use Case:** You have a noisy diagnostic device on Serial3 that constantly sends debug messages. Block Serial3's input broadcasts so those messages don't flood your network:
```
?BCAST,IN,S3,OFF
```

Now Serial3 can still send and receive targeted commands like `;S1data` or `;W2;S4data`, but general broadcasts are blocked.

### Broadcast Output Control (Destination Filtering)

**Purpose:** Controls whether a specific serial port **receives** broadcast messages from other sources.

**Command:**
```
?BCAST,OUT,Sx,ON    // Enable - port receives broadcasts (default)
?BCAST,OUT,Sx,OFF   // Disable - port does NOT receive broadcasts
```

**How it works:**
- Determines if a port should receive commands when other ports broadcast
- When disabled, the port won't receive broadcasts from other sources
- **Important:** Targeted commands still work - port still receives `;Sxcommand` messages

**Example:**
```
Serial2 sends broadcast: "move_servo"

Serial1 output broadcast ENABLED (?BCAST,OUT,S1,ON)  -> receives "move_servo"
Serial3 output broadcast DISABLED (?BCAST,OUT,S3,OFF) -> does NOT receive "move_servo"
Serial4 output broadcast ENABLED (?BCAST,OUT,S4,ON)  -> receives "move_servo"

Someone sends: ";S3move_servo"  (targeted to Serial3)
  -> Serial3 still receives it (targeted commands always work)
```

**Use Case:** Serial5 is connected to a display that only needs specific targeted commands. Disable Serial5's output broadcast:
```
?BCAST,OUT,S5,OFF
```

Now Serial5 won't get flooded with broadcast messages, but you can still send targeted commands with `;S5message`.

### How Input and Output Work Together

| Configuration | Input Broadcast (Source) | Output Broadcast (Destination) |
|--------------|--------------------------|--------------------------------|
| `?BCAST,IN,S3,ON` + `?BCAST,OUT,S3,ON` | Serial3 **CAN** broadcast to others | Serial3 **WILL** receive broadcasts from others |
| `?BCAST,IN,S3,OFF` + `?BCAST,OUT,S3,OFF` | Serial3 **CANNOT** broadcast to others | Serial3 **WILL NOT** receive broadcasts from others |
| `?BCAST,IN,S3,OFF` + `?BCAST,OUT,S3,ON` | Serial3 **CANNOT** broadcast to others | Serial3 **WILL** receive broadcasts from others |
| `?BCAST,IN,S3,ON` + `?BCAST,OUT,S3,OFF` | Serial3 **CAN** broadcast to others | Serial3 **WILL NOT** receive broadcasts from others |

**Visual Example:**
```
?BCAST,OUT,S2,ON    // Serial2 receives broadcasts
?BCAST,OUT,S3,OFF   // Serial3 won't receive broadcasts
?BCAST,IN,S3,ON     // Serial3 input can send broadcasts
?BCAST,IN,S4,OFF    // Serial4 input can't send broadcasts
```

**Reset all broadcast settings to defaults:**
```
?BCAST,RESET
```

---

## Serial Port Mapping (Advanced Routing)

### Overview

Serial port mapping provides precise control over where data goes, completely bypassing normal broadcast behavior. This is more powerful than simple broadcast enable/disable and is a way to get broadcast messages to go only where you want them to go.

One caveat: the incoming message must end in `\r` or `\n`. It does not process data byte-by-byte. If your device does not transmit one of those characters at the end of its message, use [Raw Serial Mapping](Serial-Communication#raw-serial-mapping) instead.

When a serial mapping is configured, the input port is automatically placed in input blocking mode.

### When to Use Mappings vs Broadcasts

**Use Broadcasts when:**
- You want all devices to receive the same commands
- Simple enable/disable per port is sufficient

**Use Mappings when:**
- You need data from one port to go to specific destinations only
- You want to forward to remote WCB serial ports
- You need to mirror/monitor a port without affecting normal operation

### Creating Serial Mappings

**Syntax:**
```
?MAP,SERIAL,Sx,dest1,dest2,...
```

**Raw mode (binary devices — no `\r`/`\n` terminator):**
```
?MAP,SERIAL,Sx,R,dest1,dest2,...
```

**Destinations:**
- `S1-S5` - Local serial ports
- `W<wcb>S<port>` - Remote WCB serial port

**Examples:**

**Map Serial4 to Serial2:**
```
?MAP,SERIAL,S4,S2
```

**Map Serial3 to multiple destinations including remote WCB:**
```
?MAP,SERIAL,S3,S2,W2S4
```
This sends Serial3 data to:
- Local Serial2 (S2)
- WCB2's Serial4 (W2S4)

**Map Serial5 to remote WCB only:**
```
?MAP,SERIAL,S5,W3S1
```

### Mapping Behavior

When a serial mapping is active:
1. **Input broadcast is automatically blocked** for that port
2. ESP-NOW broadcasts are **NOT** sent (unless explicitly mapped to a remote WCB)
3. **Targeted commands still work** - mappings only affect broadcasts

**Example:**
```
?MAP,SERIAL,S4,S2        // Map Serial4 to Serial2

Serial4 receives "test":
  X Normal broadcast BYPASSED
  -> Sent ONLY to: Serial2
  X NOT sent to: Serial1, Serial3, Serial5, or ESP-NOW

Serial4 receives ";S1data":
  -> Still sent to Serial1 (targeted commands always work)
```

### Managing Mappings

**List all mappings:**
```
?MAP,SERIAL,LIST
```

**Remove mapping from a port:**
```
?MAP,SERIAL,CLEAR,S4
```

**Clear all mappings:**
```
?MAP,SERIAL,CLEAR,ALL
```

### Mapping Use Cases

**Use Case 1: Port Monitoring**
Mirror Serial3 to Serial1 for debugging:
```
?MAP,SERIAL,S3,S1
```

**Use Case 2: Data Forwarding**
Forward RC receiver data from Serial4 to multiple destinations:
```
?MAP,SERIAL,S4,S1,W2S1,W3S1    // Forward to local Serial1 and remote WCB2 & WCB3
```

**Use Case 3: Isolated Communication**
Create a private channel between Serial5 and a remote WCB:
```
?MAP,SERIAL,S5,W2S5       // Only send to WCB2's Serial5, nowhere else
```

---

## Special Cases & Overrides

### 1. Serial Mappings Take Priority

When a serial mapping is configured, it **completely overrides** normal broadcast behavior for that port. However, targeted commands still work normally.

### 2. Kyber Mode Restrictions

The broadcast system respects Kyber configuration to prevent conflicts:

**Kyber Local Configuration** (`?KYBER,LOCAL`)
- Serial1 (Maestro) and Serial2 (Kyber) excluded from broadcasts
- Commands are NOT broadcast to these ports

**Kyber Remote Configuration** (`?KYBER,REMOTE`)
- Serial1 (Maestro) excluded from broadcasts
- Serial2 available for normal operation

**No Kyber Configuration**
- All enabled serial ports participate in broadcasts

### 3. PWM Reserved Ports

Ports configured for PWM input or output are automatically excluded from serial broadcast processing.

---

## Managing Broadcast Settings

### View Current Settings

```
?config
```

Output shows each port's broadcast settings and any active mappings:
```
Serial1 Baud Rate: 9600, Broadcast Input: Enabled, Broadcast Output: Enabled
Serial2 Baud Rate: 9600, Broadcast Input: Disabled, Broadcast Output: Enabled
Serial3 Baud Rate: 9600, Broadcast Input: Enabled, Broadcast Output: Disabled

--- Serial Mappings ---
Serial4 mapped to: Local Serial2, WCB2 Serial3
--- End of Mappings ---
```

### Enable Broadcast Output on a Port

```
?BCAST,OUT,S3,ON
```

### Disable Broadcast Output on a Port

```
?BCAST,OUT,S4,OFF
```

### Block Broadcast Input from a Port

```
?BCAST,IN,S4,OFF
```

### Allow Broadcast Input from a Port

```
?BCAST,IN,S4,ON
```

> **Note:** Serial mappings automatically block input broadcasts — you typically don't need to use `?BCAST,IN` manually when using mappings.

### Echo Broadcasts to USB (S0)

```
?BCAST,OUT,S0,ON
```

`S0` is the **USB serial console** — not one of the five hardware ports. Turning this on echoes broadcast traffic to USB so you can watch the mesh from a terminal without wiring anything up.

**It's off by default**, because broadcast traffic would otherwise clutter normal console output, boot messages, and command replies.

> **📝 It echoes broadcasts that arrived on S0 too.** There's no source suppression — type a broadcast into the console and you'll see it come back. That's intentional: it confirms the command was actually accepted and broadcast, rather than silently dropped.

The setting persists in NVS and is included in `?backup`.

**Turn it off again:**
```
?BCAST,OUT,S0,OFF
```

> **💡 Useful for:** confirming a controller's commands really are reaching the mesh, watching what a remote board broadcasts, and sanity-checking broadcast input filtering. Combine with [Debug Mode](Debug-Mode) for a fuller picture.

### Alternative Syntax

All broadcast commands have a short-form alternative syntax that also works:

| Preferred | Alternative |
|-----------|-------------|
| `?BCAST,OUT,Sx,ON` | `?SBOSxON` or `?SBOx1` |
| `?BCAST,OUT,Sx,OFF` | `?SBOSxOFF` or `?SBOx0` |
| `?BCAST,IN,Sx,ON` | `?SBISxON` or `?SBIx1` |
| `?BCAST,IN,Sx,OFF` | `?SBISxOFF` or `?SBIx0` |

---

## Broadcast Loop Prevention

### ESP-NOW Loop Protection

The system includes automatic protection against infinite broadcast loops:

- When a command is received via ESP-NOW, a flag prevents it from being immediately broadcast back
- The flag is reset when processing commands from serial sources

**This prevents:**
- WCB1 broadcasts -> WCB2 receives -> WCB2 re-broadcasts -> WCB1 receives (loop)

### Serial Loop Protection

Commands received from a specific serial port are not re-sent to that same port during broadcasting.

**Example:**
- Command received on Serial3
- Broadcast goes to Serial1, Serial2, Serial4, Serial5
- Serial3 is skipped (source port)

---

## Practical Examples

### Example 1: Broadcast a Dome Panel Command

Send a command to all connected dome panels:
```
:DP01
```

**Result:**
- Sent to all enabled serial ports (respecting Kyber/PWM restrictions)
- Broadcast via ESP-NOW to all WCBs

### Example 2: Selective Broadcasting

Disable broadcast output on Serial4 and Serial5 (perhaps they connect to non-dome devices):
```
?BCAST,OUT,S4,OFF
?BCAST,OUT,S5,OFF
```

Now broadcast commands will only go to Serial1-3 and ESP-NOW.

You can still send targeted commands to them:
```
;S4HP0          // Still works even though broadcasts disabled
;S5:DP01        // Still works
```

### Example 3: Targeted vs Broadcast

**Targeted to Serial2 only:**
```
;S2HP0
```
Result: Sent ONLY to Serial2, no broadcast

**Broadcast to all:**
```
HP0
```
Result: Sent to all enabled ports + ESP-NOW

**Targeted via ESP-NOW to WCB3:**
```
;W3HP0
```
Result: Sent ONLY to WCB3. Since a serial port isn't identified, WCB3 will broadcast out all of its own enabled serial ports.

### Example 4: Monitoring with Mapping

Monitor what an RC receiver on Serial4 is sending, while also forwarding to servos:
```
?MAP,SERIAL,S4,S1,S2
```

Now Serial4 data goes to:
- Serial1 (servo controller)
- Serial2 (another servo controller)

But you can still send targeted commands:
```
;S4test         // Still sent directly to Serial4
```

### Example 5: Block Noisy Port

Serial3 has a chatty device sending lots of status messages:
```
?BCAST,IN,S3,OFF    // Block broadcasts from Serial3
```

Now Serial3's messages stay local, but you can still communicate with it:
```
;S3query        // Still works
```

### Example 6: Chain Broadcast with Delimiter

Send multiple commands in one broadcast:
```
:DP01^:DP02^:DP03
```

Each command (separated by `^`) is broadcast to all enabled devices.

---

## Common Use Cases

### Synchronized Movement
Broadcast the same servo command to multiple Maestro controllers:
```
#0P1500
```
All Maestro boards receive the command simultaneously.

### Panel Sequences
Trigger the same panel sequence across multiple dome controllers:
```
:SE51
```

### Status Requests
Query all devices at once:
```
:ST
```

### Port Isolation
Create isolated communication channels using mappings:
```
?MAP,SERIAL,S3,W2S3       // Serial3 only talks to WCB2's Serial3
?MAP,SERIAL,S4,S1,S2      // Serial4 only talks to local Serial1 & Serial2
```

### Debug Monitoring
Monitor a port without disrupting its operation:
```
?MAP,SERIAL,S5,S4         // Mirror Serial5 to Serial4
```

---

## Troubleshooting

### Commands Not Broadcasting

**Check:**
1. Verify broadcast output is enabled: `?config`
2. Check if input is blocked: `?config` (look for "Broadcast Input: Disabled")
3. Check if serial mapping is overriding broadcasts: `?MAP,SERIAL,LIST`
4. Check if Kyber configuration is restricting ports
5. Check if PWM is using the port: `?MAP,PWM,LIST`
6. Confirm baud rates match on all devices
7. Verify ESP-NOW password matches across all WCBs

**Try:**
```
?BCAST,OUT,Sx,ON         // Enable broadcast output on port
?BCAST,IN,Sx,ON          // Allow broadcast input from port
?MAP,SERIAL,CLEAR,Sx     // Remove mapping if present
```

### Receiving Duplicate Commands

**Possible Causes:**
1. Multiple WCBs broadcasting the same command
2. Serial loop (device echoing commands back)
3. Serial mapping configured incorrectly

**Solutions:**
1. Use targeted commands (`;W`, `;S`) instead of broadcasts
2. Block input broadcasts on ports that echo: `?BCAST,IN,Sx,OFF`
3. Review mappings with `?MAP,SERIAL,LIST`
4. Check for proper termination on serial lines

### Some Ports Not Receiving

**Check:**
1. Port broadcast output enabled: `?BCAST,OUT,Sx,ON`
2. Serial mapping overriding: `?MAP,SERIAL,LIST`
3. Baud rate configuration matches device
4. Physical wiring and connections
5. Kyber configuration if using Serial1 or Serial2
6. PWM configuration: `?MAP,PWM,LIST`

**Try targeted command to verify port works:**
```
;Sxtest    // If this works, it's a broadcast setting issue
```

### Mapping Not Working

**Check:**
1. Verify mapping is active: `?MAP,SERIAL,LIST`
2. Check destination port numbers (1-5 for serial ports)
3. For remote destinations, verify WCB number is correct
4. Ensure destination WCB is powered and connected to network
5. Check ESP-NOW password matches on remote WCB

> **Note:** Mappings only affect broadcasts. Targeted commands bypass mappings.

### Targeted Commands Not Working

**This is rare** - targeted commands should always work. Check:
1. Physical connections
2. Baud rates match
3. Command syntax is correct: `;Sxcommand` or `;Wxcommand`
4. For remote targets, ESP-NOW is working: `?STATS`

---

## Command Reference

### Broadcast Control
| Command | Description |
|---------|-------------|
| `?BCAST,OUT,Sx,ON` | Enable broadcast output — port WILL receive broadcasts |
| `?BCAST,OUT,Sx,OFF` | Disable broadcast output — port WON'T receive broadcasts |
| `?BCAST,IN,Sx,ON` | Allow broadcast input — port CAN trigger broadcasts |
| `?BCAST,IN,Sx,OFF` | Block broadcast input — port CANNOT trigger broadcasts |
| `?BCAST,OUT,S0,ON` | Echo broadcasts to the USB console (opt-in, default OFF) |
| `?BCAST,OUT,S0,OFF` | Stop echoing broadcasts to USB |
| `?BCAST,RESET` | Reset all broadcast settings to defaults |
| `?config` | Display current broadcast settings for all ports |

### Alternative Syntax
| Preferred | Alternative |
|-----------|-------------|
| `?BCAST,OUT,Sx,ON` | `?SBOSxON` or `?SBOx1` |
| `?BCAST,OUT,Sx,OFF` | `?SBOSxOFF` or `?SBOx0` |
| `?BCAST,IN,Sx,ON` | `?SBISxON` or `?SBIx1` |
| `?BCAST,IN,Sx,OFF` | `?SBISxOFF` or `?SBIx0` |

### Serial Mapping Control
| Command | Description |
|---------|-------------|
| `?MAP,SERIAL,Sx,dest1,dest2,...` | Create serial mapping from input port to destinations |
| `?MAP,SERIAL,Sx,R,dest1,...` | Create raw serial mapping (binary devices) |
| `?MAP,SERIAL,CLEAR,Sx` | Remove serial mapping from port |
| `?MAP,SERIAL,LIST` | List all active serial mappings |
| `?MAP,SERIAL,CLEAR,ALL` | Clear all serial mappings |

### Targeted (Unicast) Commands
| Command | Description |
|---------|-------------|
| `;Sxcommand` | Send command to specific serial port (always works) |
| `;Wxcommand` | Send command to specific WCB (always works, not broadcast) |

### Destination Formats for Mappings
| Format | Description | Example |
|--------|-------------|---------|
| `S1-S5` | Local serial ports | `?MAP,SERIAL,S4,S1,S2` |
| `W<wcb>S<port>` | Remote WCB serial port | `?MAP,SERIAL,S5,W2S3` |

---

## Advanced: Broadcast Priority

The system processes commands in this order:

1. **Check for targeted command** - If `;S` or `;W` prefix, send directly (bypass all broadcast logic)
2. **Check for serial mapping** - If active, mapping takes complete control
3. **Check broadcast input** - If input blocked (`?BCAST,IN,Sx,OFF`), stop here
4. **Serial ports** - Send to all ports with broadcast output enabled, skipping restricted/disabled ports
5. **ESP-NOW** - Broadcast to all WCBs (unless blocked by mapping)

Commands are queued and processed asynchronously, so exact timing may vary slightly between destinations.

---

## Settings Persistence

All broadcast and mapping settings are stored in NVS (Non-Volatile Storage) and persist across reboots. Settings survive power cycles and firmware updates unless you explicitly clear NVS with `?ERASE,NVS`.

---

## Legacy Commands

The following older command formats are still supported but the comma-separated formats shown above are preferred for new configurations.

| Legacy | Current Equivalent | Example |
|--------|-------------------|---------|
| `?SBISxON` / `?SBISxOFF` | `?BCAST,IN,Sx,ON` / `?BCAST,IN,Sx,OFF` | `?SBIS3OFF` |
| `?SBOSxON` / `?SBOSxOFF` | `?BCAST,OUT,Sx,ON` / `?BCAST,OUT,Sx,OFF` | `?SBOS2OFF` |
| `?RESET_BROADCAST` | `?BCAST,RESET` | — |

---

## Related Topics

- [Serial Communication](Serial-Communication)
- [ESP-NOW Configuration](ESP-NOW-Communication)
- [Kyber Integration](Kyber-Support)
- [Command Reference](Command-Reference)
- [PWM Passthrough](PWM-Passthrough)

**Navigation:** [← ESP-NOW Wireless](ESP-NOW-Communication) | [Home](Home) | [Kyber Support →](Kyber-Support)