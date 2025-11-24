# Broadcasts

## Overview

The WCB system supports broadcasting commands to multiple devices simultaneously through both serial ports and wireless ESP-NOW communication. This allows a single command to control multiple connected devices without explicitly targeting each one.

## How Broadcasts Work

### Automatic Broadcasting

When a command is sent without a specific target prefix (like `;S` for serial or `;W` for WCB), it is automatically broadcast to:

1. **All enabled serial ports** - except those restricted by Kyber configuration or the source port
2. **All WCBs in the network** - via ESP-NOW wireless communication

**Example:**
```
HP0
```
This command will be sent to all enabled serial ports AND broadcast wirelessly to all WCBs in your network.

### Serial Port Broadcasting

Each serial port (Serial1-5) has an individual broadcast enable/disable setting:

- **Enabled** - Port receives broadcast commands
- **Disabled** - Port is skipped during broadcasts

**Default Setting:** All ports are enabled for broadcasting

### ESP-NOW Broadcasting

ESP-NOW broadcasts always occur for broadcast commands, sending to all WCBs in the configured network. The system uses a special broadcast MAC address based on your configured octets:

```
FF:XX:YY:FF:FF:FF
```
Where `XX` is your configured 2nd octet and `YY` is your 3rd octet.

## Broadcast Behavior with Kyber

The broadcast system respects Kyber configuration to prevent conflicts:

### Kyber Local Configuration
When Kyber is connected locally (to this WCB):
- Serial1 and Serial2 are excluded from broadcasts
- Commands are NOT broadcast to these ports to avoid interference

### Kyber Remote Configuration  
When Kyber is connected to a remote WCB:
- Serial1 is excluded from broadcasts
- Serial2 receives broadcast commands normally

### No Kyber Configuration
When Kyber is not configured:
- All enabled serial ports receive broadcasts

## Managing Serial Broadcast Settings

### View Current Settings

Use the `?CONFIG` command to see broadcast status for all ports:

```
?CONFIG
```

Output shows each port's broadcast setting:
```
Serial1 Baud Rate: 9600,  Broadcast: Enabled
Serial2 Baud Rate: 9600,  Broadcast: Enabled
Serial3 Baud Rate: 9600,  Broadcast: Disabled
...
```

### Enable Broadcasting on a Port

**Syntax:** `?S<port>1`

**Example - Enable Serial3:**
```
?S31
```

**Response:**
```
Serial3 broadcast Enabled and stored in NVS
```

### Disable Broadcasting on a Port

**Syntax:** `?S<port>0`

**Example - Disable Serial4:**
```
?S40
```

**Response:**
```
Serial4 broadcast Disabled and stored in NVS
```

## Broadcast Loop Prevention

### ESP-NOW Loop Protection

The system includes automatic protection against infinite broadcast loops:

- When a command is received via ESP-NOW, the flag `lastReceivedViaESPNOW` is set to `true`
- This prevents the received command from being immediately broadcast back over ESP-NOW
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
- Sent to Serial1 (if enabled and not Kyber-restricted)
- Sent to Serial2 (if enabled and not Kyber-restricted)
- Sent to Serial3 (if broadcast enabled)
- Sent to Serial4 (if broadcast enabled)
- Sent to Serial5 (if broadcast enabled)
- Broadcast via ESP-NOW to all WCBs

### Example 2: Selective Broadcasting

Disable broadcasting on Serial4 and Serial5 (perhaps they connect to non-dome devices):

```
?S40
?S50
```

Now broadcast commands will only go to Serial1-3 and ESP-NOW.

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

### Example 4: Chain Broadcast with Delimiter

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

## Troubleshooting

### Commands Not Broadcasting

**Check:**
1. Verify serial port broadcast is enabled: `?CONFIG`
2. Check if Kyber configuration is restricting ports
3. Confirm baud rates match on all devices
4. Verify ESP-NOW password matches across all WCBs

### Receiving Duplicate Commands

**Possible Causes:**
1. Multiple WCBs broadcasting the same command
2. Serial loop (device echoing commands back)

**Solutions:**
1. Use targeted commands (`;W`, `;S`) instead of broadcasts
2. Disable broadcast on ports that echo commands
3. Check for proper termination on serial lines

### Some Ports Not Receiving

**Check:**
1. Port broadcast setting: `?S<port>1` to enable
2. Baud rate configuration matches device
3. Physical wiring and connections
4. Kyber configuration if using Serial1 or Serial2

## Advanced: Broadcast Priority

The system processes broadcasts in this order:

1. **Serial ports** (1-5, in order, skipping restricted/disabled)
2. **ESP-NOW** (broadcast to all WCBs)

Commands are queued and processed asynchronously, so exact timing may vary slightly between destinations.

## Related Commands

- `?CONFIG` - View all broadcast settings
- `?S<port>1` - Enable broadcast on port
- `?S<port>0` - Disable broadcast on port
- `;W<wcb>` - Targeted ESP-NOW (not broadcast)
- `;S<port>` - Targeted serial (not broadcast)

## Related Topics

- [Serial Communication](link-to-serial-page)
- [ESP-NOW Configuration](link-to-espnow-page)
- [Kyber Integration](link-to-kyber-page)
- [Command Syntax](link-to-command-syntax-page)

**Navigation:** [← ESP-NOW Wireless](ESP-NOW-Communication) | [Home](Home) | [Kyber Support →](Kyber-Support)