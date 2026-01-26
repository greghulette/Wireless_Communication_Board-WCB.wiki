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
;S2HP0          # Always sent to Serial2, even if broadcasts disabled
```

**WCB targeting:**
```
;W2HP0          # Always sent to WCB2, not a broadcast
```

**Broadcast:**
```
HP0             # Sent to all enabled destinations
```

### ESP-NOW Broadcasting

ESP-NOW broadcasts always occur for broadcast commands (unless overridden by serial mappings), sending to all WCBs in the configured network. The system uses a special broadcast MAC address based on your configured octets:
```
FF:XX:YY:FF:FF:FF
```
Where `XX` is your configured 2nd octet and `YY` is your 3rd octet. This ensures you are not broadcasting to other WCB systems.

## Understanding Broadcast Types

There are two independent types of broadcast controls in the WCB system:
- **Broadcast Input (SBI)** - Controls whether incoming data on a port triggers broadcasts to other devices
- **Broadcast Output (SBO)** - Controls whether a port receives broadcast messages from other sources

### Broadcast Input Control (Source Filtering)

**Purpose:** Controls whether commands **received on a specific serial port** are allowed to trigger broadcasts to other devices.

**Command:** `?SBI<port><state>` where port is 1-5 and state is 1 (allow) or 0 (block)

**How it works:**
- Determines if incoming data on a port should be broadcast to the system
- When blocked (SBI=0), the port is "muted" - its incoming data won't trigger broadcasts
- **Important:** Targeted (unicast) commands still work normally - only broadcasts are affected

**Example:**
```
Serial4 receives: "test"

If Serial4 input broadcast ALLOWED (?SBI41):
  → Forwards to all other ports + ESP-NOW broadcast

If Serial4 input broadcast BLOCKED (?SBI40):
  → Blocked - message stays local, no broadcast occurs

Serial4 receives: ";S2test"  (targeted to Serial2)
  → Still sent to Serial2 (unicast commands always work)
```

**Use Case:** You have a noisy diagnostic device on Serial3 that constantly sends debug messages. Block Serial3's input broadcasts so those messages don't flood your network:
```
?SBI30        # Block broadcasts from Serial3
```

Now Serial3 can still send and receive targeted commands like `;S1data` or `;W2;S4data`, but general broadcasts are blocked.

### Broadcast Output Control (Destination Filtering)

**Purpose:** Controls whether a specific serial port **receives** broadcast messages from other sources.

**Command:** `?SBO<port><state>` where port is 1-5 and state is 0 (disable) or 1 (enable)

**How it works:**
- Determines if a port should receive commands when other ports broadcast
- When disabled (SBO=0), the port won't receive broadcasts from other sources
- **Important:** Targeted commands still work - port still receives `;Sxcommand` messages

**Example:**
```
Serial2 sends broadcast: "move_servo"

Serial1 output broadcast ENABLED (?SBO11)  → receives "move_servo"
Serial3 output broadcast DISABLED (?SBO30) → does NOT receive "move_servo"
Serial4 output broadcast ENABLED (?SBO41)  → receives "move_servo"

Someone sends: ";S3move_servo"  (targeted to Serial3)
  → Serial3 still receives it (targeted commands always work)
```

**Use Case:** Serial5 is connected to a display that only needs specific targeted commands. Disable Serial5's output broadcast:
```
?SBO50        # Disable Serial5 from receiving broadcasts
```

Now Serial5 won't get flooded with broadcast messages, but you can still send targeted commands with `;S5message`.

### How Input and Output Work Together

| Configuration | Input Broadcast (Source) | Output Broadcast (Destination) |
|--------------|--------------------------|--------------------------------|
| `?SBI31` + `?SBO31` | Serial3 **CAN** broadcast to others | Serial3 **WILL** receive broadcasts from others |
| `?SBI30` + `?SBO30` | Serial3 **CANNOT** broadcast to others | Serial3 **WILL NOT** receive broadcasts from others |
| `?SBI30` + `?SBO31` | Serial3 **CANNOT** broadcast to others | Serial3 **WILL** receive broadcasts from others |
| `?SBI31` + `?SBO30` | Serial3 **CAN** broadcast to others | Serial3 **WILL NOT** receive broadcasts from others |

**Visual Example:**
```
Configuration:
?SBO21       # Serial2 output enabled (receives broadcasts)
?SBO30       # Serial3 output disabled (won't receive broadcasts)
?SBI31       # Serial3 input allowed (can send broadcasts)
?SBI40       # Serial4 input blocked (can't send broadcasts)
```

## Serial Port Mapping (Advanced Routing)

### Overview

Serial port mapping provides precise control over where data goes, completely bypassing normal broadcast behavior. This is more powerful than simple broadcast enable/disable and is a way to get broadcast messages to go only where you want them to go. One caveat is the message that is incoming must end in a `\r` or `\n`. It does not process bit by bit incoming data. If your device does not transmit one of those characters at the end of its message, this will not work. This feature is used in conjunction with Broadcast Input Blocking to allow broadcast traffic to pass still, but only to the specified locations. When a serial mapping is configured, the input port is automatically placed in Input Blocking mode.

### When to Use Mappings vs Broadcasts

**Use Broadcasts when:**
- You want all devices to receive the same commands
- Simple enable/disable per port is sufficient

**Use Mappings when:**
- You need data from one port to go to specific destinations only
- You want to forward to remote WCB serial ports
- You need to mirror/monitor a port without affecting normal operation

### Creating Serial Mappings

**Syntax:** `?SM<input_port>,<dest1>,<dest2>,...`

**Destinations:**
- `S0` - Local USB serial
- `S1-S5` - Local serial ports
- `W<wcb>S<port>` - Remote WCB serial port

**Examples:**

**Map Serial4 to local USB and Serial2:**
```
?SM4,S0,S2
```

**Map Serial3 to multiple destinations including remote WCB:**
```
?SM3,S0,S2,W2S4
```
This sends Serial3 data to:
- Local USB (S0)
- Local Serial2 (S2)
- WCB2's Serial4 (W2S4)

**Map Serial5 to remote WCB only:**
```
?SM5,W3S1
```

### Mapping Behavior

When a serial mapping is active:
1. **Input broadcast is automatically blocked** for that port (equivalent to `?SBI<port>0`)
2. ESP-NOW broadcasts are **NOT** sent (unless explicitly mapped to remote WCB)
3. **Targeted commands still work** - mappings only affect broadcasts

**Example:**
```
?SM4,S0,S2        # Map Serial4 to USB and Serial2

Serial4 receives "test":
  ❌ Normal broadcast BYPASSED
  ✓ Sent ONLY to: USB (S0) and Serial2 (S2)
  ❌ NOT sent to: Serial1, Serial3, Serial5, or ESP-NOW

Serial4 receives ";S1data":
  ✓ Still sent to Serial1 (targeted commands always work)
```

### Managing Mappings

**List all mappings:**
```
?SMLIST
```

**Remove mapping from a port:**
```
?SMR4           # Remove Serial4 mapping
```

**Clear all mappings:**
```
?SMCLEAR
```

### Mapping Use Cases

**Use Case 1: Port Monitoring**
Mirror Serial3 to USB for debugging:
```
?SM3,S0
```
**Note:** S0 is used to identify the USB port

**Use Case 2: Data Forwarding**
Forward RC receiver data from Serial4 to multiple destinations:
```
?SM4,S1,W2S1,W3S1    # Forward to local Serial1 and remote WCB2 & WCB3
```

**Use Case 3: Isolated Communication**
Create a private channel between Serial5 and a remote WCB:
```
?SM5,W2S5       # Only send to WCB2's Serial5, nowhere else
```

## Special Cases & Overrides

### 1. Serial Mappings Take Priority

When a serial mapping is configured, it **completely overrides** normal broadcast behavior for that port. However, targeted commands still work normally.

### 2. Kyber Mode Restrictions

The broadcast system respects Kyber configuration to prevent conflicts:

**Kyber Local Configuration** (`?KYBER_LOCAL`)
- Serial1 (Maestro) and Serial2 (Kyber) excluded from broadcasts
- Commands are NOT broadcast to these ports

**Kyber Remote Configuration** (`?KYBER_REMOTE`)
- Serial1 (Maestro) excluded from broadcasts
- Serial2 available for normal operation

**No Kyber Configuration**
- All enabled serial ports participate in broadcasts

### 3. PWM Reserved Ports

Ports configured for PWM input or output are automatically excluded from serial broadcast processing.

## Managing Broadcast Settings

### View Current Settings

Use the `?CONFIG` command to see broadcast status for all ports:
```
?CONFIG
```

Output shows each port's broadcast settings and any active mappings:
```
Serial1 Baud Rate: 9600, Broadcast Input: Enabled, Broadcast Output: Enabled
Serial2 Baud Rate: 9600, Broadcast Input: Disabled, Broadcast Output: Enabled
Serial3 Baud Rate: 9600, Broadcast Input: Enabled, Broadcast Output: Disabled

--- Serial Mappings ---
Serial4 mapped to: Local USB, Local Serial2, WCB2 Serial3
--- End of Mappings ---
```

### Enable Broadcast Output on a Port

**Syntax:** `?SBO<port>1`

**Example - Enable Serial3:**
```
?SBO31
```

**Response:**
```
DEBUG: Saving Broadcast Setting:
Broadcast setting for Serial1 saved as 1
Broadcast setting for Serial2 saved as 1
Broadcast setting for Serial3 saved as 1
Broadcast setting for Serial4 saved as 1
Broadcast setting for Serial5 saved as 1
Serial3 broadcast output ENABLED
```

### Disable Broadcast Output on a Port

**Syntax:** `?SBO<port>0`

**Example - Disable Serial4:**
```
?SBO30
```

**Response:**
```
DEBUG: Saving Broadcast Setting:
Broadcast setting for Serial1 saved as 1
Broadcast setting for Serial2 saved as 1
Broadcast setting for Serial3 saved as 0
Broadcast setting for Serial4 saved as 1
Broadcast setting for Serial5 saved as 1
Serial3 broadcast output DISABLED
```

### Block Broadcast Input from a Port

**Syntax:** `?SBI<port>0`

**Example - Block broadcasts from Serial4:**
```
?SBI40
```

**Response:**
```
Serial4 broadcast input DISABLED
```

### Allow Broadcast Input from a Port

**Syntax:** `?SBI<port>1`

**Example - Allow broadcasts from Serial4:**
```
?SBI41
```

**Response:**
```
Serial4 broadcast input ENABLED
```

**Note:** Serial mappings automatically block input broadcasts - you typically don't need to use `?SBI` manually when using mappings.

### Legacy Commands (Deprecated)

The older `?S<port>0/1` commands still work but show a deprecation warning:
```
?S31        # Old command - still enables broadcast output
```

**Response:**
```
⚠️ WARNING: ?Sx0/1 is deprecated. Use ?SBOx0/1 for broadcast output control.
Serial3 broadcast output ENABLED (via deprecated command)
```

**Recommendation:** Update your configurations to use the new commands:
- Replace `?S<port>1` with `?SBO<port>1`
- Replace `?S<port>0` with `?SBO<port>0`

## Broadcast Loop Prevention

### ESP-NOW Loop Protection

The system includes automatic protection against infinite broadcast loops:

- When a command is received via ESP-NOW, a flag prevents it from being immediately broadcast back
- The flag is reset when processing commands from serial sources

**This prevents:**
- WCB1 broadcasts → WCB2 receives → WCB2 re-broadcasts → WCB1 receives (loop)

### Serial Loop Protection

Commands received from a specific serial port are not re-sent to that same port during broadcasting.

**Example:**
- Command received on Serial3
- Broadcast goes to Serial1, Serial2, Serial4, Serial5
- Serial3 is skipped (source port)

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
?SBO40
?SBO50
```

Now broadcast commands will only go to Serial1-3 and ESP-NOW.

You can still send targeted commands to them:
```
;S4HP0          # Still works even though broadcasts disabled
;S5:DP01        # Still works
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
Result: Sent ONLY to WCB3, not a broadcast on the local WCB but since a Serial port isn't identified, it will broadcast out all WCB3's serial ports.

### Example 4: Monitoring with Mapping

Monitor what an RC receiver on Serial4 is sending, while also forwarding to servos:
```
?SM4,S0,S1,S2
```

Now Serial4 data goes to:
- USB (for monitoring)
- Serial1 (servo controller)
- Serial2 (another servo controller)

But you can still send targeted commands:
```
;S4test         # Still sent directly to Serial4
```

### Example 5: Block Noisy Port

Serial3 has a chatty device sending lots of status messages:
```
?SBI30         # Block broadcasts from Serial3
```

Now Serial3's messages stay local, but you can still communicate with it:
```
;S3query        # Still works
```

### Example 6: Chain Broadcast with Delimiter

Send multiple commands in one broadcast:
```
:DP01^:DP02^:DP03
```

Each command (separated by `^`) is broadcast to all enabled devices.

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
Each device will respond with its status.

### Port Isolation
Create isolated communication channels using mappings:
```
?SM3,W2S3       # Serial3 only talks to WCB2's Serial3
?SM4,S1,S2      # Serial4 only talks to local Serial1 & Serial2
```

### Debug Monitoring
Monitor a port without disrupting its operation:
```
?SM5,S0,S5      # Mirror Serial5 to USB while keeping normal function
```

## Troubleshooting

### Commands Not Broadcasting

**Check:**
1. Verify broadcast output is enabled: `?CONFIG`
2. Check if input is blocked: `?CONFIG` (look for "Broadcast Input: Disabled")
3. Check if serial mapping is overriding broadcasts: `?SMLIST`
4. Check if Kyber configuration is restricting ports
5. Check if PWM is using the port: `?PLIST`
6. Confirm baud rates match on all devices
7. Verify ESP-NOW password matches across all WCBs

**Try:**
```
?SBO<port>1     # Enable broadcast output on port
?SBI<port>1     # Allow broadcast input from port
?SMR<port>      # Remove mapping if present
```

### Receiving Duplicate Commands

**Possible Causes:**
1. Multiple WCBs broadcasting the same command
2. Serial loop (device echoing commands back)
3. Serial mapping configured incorrectly

**Solutions:**
1. Use targeted commands (`;W`, `;S`) instead of broadcasts
2. Block input broadcasts on ports that echo: `?SBI<port>0`
3. Review mappings with `?SMLIST`
4. Check for proper termination on serial lines

### Some Ports Not Receiving

**Check:**
1. Port broadcast output enabled: `?SBO<port>1`
2. Serial mapping overriding: `?SMLIST`
3. Baud rate configuration matches device
4. Physical wiring and connections
5. Kyber configuration if using Serial1 or Serial2
6. PWM configuration: `?PLIST`

**Try targeted command to verify port works:**
```
;S<port>test    # If this works, it's a broadcast setting issue
```

### Mapping Not Working

**Check:**
1. Verify mapping is active: `?SMLIST`
2. Check destination port numbers (0=USB, 1-5=Serial ports)
3. For remote destinations, verify WCB number is correct
4. Ensure destination WCB is powered and connected to network
5. Check ESP-NOW password matches on remote WCB

**Note:** Mappings only affect broadcasts. Targeted commands bypass mappings.

### Targeted Commands Not Working

**This is rare** - targeted commands should always work. Check:
1. Physical connections
2. Baud rates match
3. Command syntax is correct: `;S<port>command` or `;W<wcb>command`
4. For remote targets, ESP-NOW is working: `?STATS`

## Command Reference

### Broadcast Control
| Command | Description |
|---------|-------------|
| `?SBO<port>1` | Enable broadcast output on Serial port (1-5) - port WILL receive broadcasts |
| `?SBO<port>0` | Disable broadcast output on Serial port (1-5) - port WON'T receive broadcasts |
| `?SBI<port>0` | Block broadcast input from Serial port (1-5) - port CAN'T send broadcasts |
| `?SBI<port>1` | Allow broadcast input from Serial port (1-5) - port CAN send broadcasts |
| `?CONFIG` | Display current broadcast settings for all ports |

### Legacy Commands (Deprecated)
| Command | Description | Modern Equivalent |
|---------|-------------|-------------------|
| `?S<port>1` | ⚠️ Enable broadcasts (deprecated) | `?SBO<port>1` |
| `?S<port>0` | ⚠️ Disable broadcasts (deprecated) | `?SBO<port>0` |

### Serial Mapping Control
| Command | Description |
|---------|-------------|
| `?SM<port>,<dest1>,<dest2>,...` | Create serial mapping from input port to destinations |
| `?SMR<port>` | Remove serial mapping from port |
| `?SMLIST` | List all active serial mappings |
| `?SMCLEAR` | Clear all serial mappings |

### Targeted (Unicast) Commands
| Command | Description |
|---------|-------------|
| `;S<port>command` | Send command to specific serial port (always works) |
| `;W<wcb>command` | Send command to specific WCB (always works, not broadcast) |

### Destination Formats for Mappings
| Format | Description | Example |
|--------|-------------|---------|
| `S0` | Local USB serial | `?SM3,S0` |
| `S1-S5` | Local serial ports | `?SM4,S1,S2` |
| `W<wcb>S<port>` | Remote WCB serial port | `?SM5,W2S3` |

## Advanced: Broadcast Priority

The system processes commands in this order:

1. **Check for targeted command** - If `;S` or `;W` prefix, send directly (bypass all broadcast logic)
2. **Check for serial mapping** - If active, mapping takes complete control
3. **Check broadcast input** - If input blocked (`?SBI<port>0`), stop here
4. **Serial ports** - Send to all ports with broadcast output enabled (`?SBO<port>1`, in order, skipping restricted/disabled)
5. **ESP-NOW** - Broadcast to all WCBs (unless blocked by mapping)

Commands are queued and processed asynchronously, so exact timing may vary slightly between destinations.

## Settings Persistence

All broadcast and mapping settings are stored in NVS (Non-Volatile Storage) and persist across reboots. Settings survive power cycles and firmware updates (unless you explicitly clear NVS with `?WCB_ERASE`).

## Related Commands

- `?CONFIG` - View all broadcast settings and mappings
- `?SBO<port>1/0` - Enable/disable broadcast output on port
- `?SBI<port>1/0` - Enable/disable broadcast input from port
- `?SM<port>,<dests>` - Create serial mapping
- `?SMLIST` - List all mappings
- `;W<wcb>command` - Targeted ESP-NOW (not broadcast)
- `;S<port>command` - Targeted serial (not broadcast)

## Related Topics

- [Serial Communication](Serial-Communication)
- [ESP-NOW Configuration](ESP-NOW-Communication)
- [Kyber Integration](Kyber-Support)
- [Command Reference](Command-Reference)
- [PWM Passthrough](PWM-Passthrough)

**Navigation:** [← ESP-NOW Wireless](ESP-NOW-Communication) | [Home](Home) | [Kyber Support →](Kyber-Support)

---

**Software Version:** 5.3+  
**Last Updated:** January 2026  
For more information, visit: https://github.com/greghulette/Wireless_Communication_Board-WCB