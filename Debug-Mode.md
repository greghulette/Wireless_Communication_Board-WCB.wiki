# Debug Mode

Using debug mode to diagnose WCB issues and monitor system activity.

---

## Quick Reference

### General Debug
- [Enabling Debug Mode](#enabling-debug-mode)
- [What Debug Mode Shows](#what-debug-mode-shows)
- [Debug Output Examples](#debug-output-examples)
- [Common Debug Patterns](#common-debug-patterns)
- [Using Debug for Troubleshooting](#using-debug-for-troubleshooting)
- [Debug Best Practices](#debug-best-practices)
- [Capturing Debug Output](#capturing-debug-output)
- [Advanced Debug Techniques](#advanced-debug-techniques)

### Kyber Debug
- [Kyber Debug Mode](#kyber-debug-mode)
- [Understanding Kyber Output](#understanding-the-output)
- [Pololu Maestro Protocol](#pololu-maestro-protocol)
- [Kyber Use Cases](#use-cases)
- [Kyber Tips](#tips)
- [Kyber Common Issues](#common-issues)

### Quick Commands

| Command | Action |
|---------|--------|
| `?DEBUG,ON` | Enable general debug |
| `?DEBUG,OFF` | Disable general debug |
| `?DEBUG,KYBER,ON` | Enable Kyber serial debug |
| `?DEBUG,KYBER,OFF` | Disable Kyber serial debug |
| `?DEBUG,ETM,ON` | Enable ETM packet debug |
| `?DEBUG,ETM,OFF` | Disable ETM packet debug |
| `?DEBUG,PWM,ON` | Enable PWM passthrough debug |
| `?DEBUG,PWM,OFF` | Disable PWM passthrough debug |

---

## Enabling Debug Mode

**Enable all debug output:**
```
?DEBUG,ON
```

**Disable all debug output:**
```
?DEBUG,OFF
```

**Enable per-subsystem debug (without enabling all debug):**
```
?DEBUG,KYBER,ON     // Kyber serial forwarding detail
?DEBUG,ETM,ON       // ETM ACK/retry/heartbeat detail
?DEBUG,PWM,ON       // PWM channel values and routing
```

> **📝 Note:** Per-subsystem debug is independent from main debug. You can enable `?DEBUG,KYBER,ON` without turning on all debug output, and vice versa.

---

## What Debug Mode Shows

### Command Reception
```
Processing input from Serial3: ;W2;S1:PP100
Received ESP-NOW Message from WCB1
```

### Command Parsing
```
Processing command from Serial0: ;W3;S4:PP100
Broadcasting command: HP0
```

### ESP-NOW Activity
```
Sending Unicast ESP-NOW message to WCB2: ;S1:PP100
ESP-NOW message sent successfully!
Received Command: ;S2#SD0
Sender ID: WCB1, Target ID: WCB2
```

### Serial Port Activity
```
Sent to Serial1: :PP100
Sent to Serial2: #SD0
Broadcasting to all enabled ports
```

### Timer Commands
```
[TimerGroup 1] Executing command: ;M11
[TimerGroup 2] Executing command: ;S2#SD0
Timer command sequence complete
```

---

## Debug Output Examples

### Normal Command Flow
```
Processing input from Serial0: ;W2;S1test
Sending Unicast ESP-NOW message to WCB2: ;S1test
ESP-NOW message sent successfully!
```

### Broadcast Command
```
Broadcasting command: :DP01
Sent to Serial1: :DP01
Sent to Serial2: :DP01
Sent to Serial3: :DP01
Sent to Serial4: :DP01
Sent to Serial5: :DP01
ESP-NOW message sent successfully!
Broadcasted via ESP-NOW: :DP01
```

### Stored Command Execution
```
Recalling command for key 'wave': ;M11^;S5<SH1,M1>
Processing command: ;M11
Processing command: ;S5<SH1,M1>
```

### Timer Command Sequence
```
Processing command: ;M11^;T2500,;S2#SD0^;T500,;S1:PP100
[TimerGroup 1] Executing command: ;M11
[TimerGroup 2] Executing command: ;S2#SD0
[TimerGroup 3] Executing command: ;S1:PP100
✅ Timer command sequence complete
```

---

## Common Debug Patterns

### Command Not Received
**Debug shows nothing:**
- Serial connection issue
- Wrong baud rate
- Wiring problem

**Debug shows garbled text:**
- Baud rate mismatch
- Electrical noise
- Bad connection

### Command Received But Not Sent
**Debug shows received but no "Sent to":**
- Wrong serial port number
- Broadcast disabled on that port
- Port conflict (Kyber, Maestro, or MP3 Trigger enabled on that port)

### ESP-NOW Issues
**"ESP-NOW send failed":**
- Target WCB not configured properly
- MAC octets don't match
- Password mismatch
- Target WCB offline

**No ESP-NOW messages received:**
- Password mismatch
- MAC octets different
- WiFi interference
- Distance too far

---

## Using Debug for Troubleshooting

### Test Serial Communication
```
?DEBUG,ON
;S1test
```

**Expected output:**
```
Processing input from Serial0: ;S1test
Sent to Serial1: test
```

### Test ESP-NOW Communication
```
?DEBUG,ON
;W2hello
```

**Expected output:**
```
Processing input from Serial0: ;W2hello
Sending Unicast ESP-NOW message to WCB2: hello
ESP-NOW message sent successfully!
```

### Test Stored Commands
```
?DEBUG,ON
;SEQwave
```

**Expected output:**
```
Recalling command for key 'wave': ;M11
Processing command: ;M11
Sending Maestro Triggered
```

### Test Broadcasts
```
?DEBUG,ON
:DP01
```

**Expected output:**
```
Broadcasting command: :DP01
Sent to Serial1: :DP01
Sent to Serial2: :DP01
...
ESP-NOW message sent successfully!
```

---

## Debug Best Practices

### When to Use Debug

**Always use debug when:**
- Setting up new WCB
- Troubleshooting communication issues
- Testing new command sequences
- Diagnosing ESP-NOW problems
- Verifying configuration

**Turn off debug when:**
- System is working correctly
- Want cleaner serial output
- Connecting to a device that doesn't tolerate extra output

### Reading Debug Output

**Key indicators:**
- "Processing input from SerialX" = Command received
- "Sent to SerialX" = Command sent to serial port
- "ESP-NOW message sent successfully" = Wireless send OK
- "Received ESP-NOW Message" = Wireless receive OK
- "Broadcasting" = Sent to all enabled ports

**Error indicators:**
- "ESP-NOW send failed" = Wireless communication problem
- "Invalid serial port" = Wrong port number
- "Invalid baud rate" = Unsupported baud rate
- No output = Command not received

---

## Capturing Debug Output

### Using Arduino IDE Serial Monitor

1. Connect WCB via USB
2. Open **Tools → Serial Monitor**
3. Set baud to **115200**
4. Enable debug: `?DEBUG,ON`
5. Execute problematic command
6. Copy output for analysis

### Using External Serial Monitor

**PuTTY (Windows):**
1. Select Serial connection
2. Set COM port
3. Set baud to 115200
4. Open connection

**Screen (Mac/Linux):**
```bash
screen /dev/ttyUSB0 115200
```

---

## Advanced Debug Techniques

### Timestamps

Debug output includes timestamps when using timer commands:
```
14:36:09.530 -> [TimerGroup 1] Executing command: ;M11
14:36:12.030 -> [TimerGroup 2] Executing command: ;S2#SD0
```

### Following Command Path

Track a command through the system:
```
1. Processing input from Serial0: ;W2;S1test
2. Sending Unicast ESP-NOW message to WCB2: ;S1test
3. ESP-NOW message sent successfully!

(On WCB2:)
4. Received ESP-NOW Message from WCB1
5. Received Command: ;S1test
6. Sent to Serial1: test
```

---

# Kyber Debug Mode

## Overview

The WCB includes a specialized debug mode for troubleshooting Kyber RC expansion communication. When enabled, this mode displays the raw hexadecimal data being exchanged between the Maestro servo controller and the Kyber unit, allowing you to verify proper communication and diagnose issues.

## Commands

| Command | Description |
|---------|-------------|
| `?DEBUG,KYBER,ON` | Enable Kyber debug mode (shows hex values) |
| `?DEBUG,KYBER,OFF` | Disable Kyber debug mode |

## Understanding the Output

When Kyber debug mode is enabled, you'll see output similar to this:
```
[Kyber Kyber->Maestro] Length: 4 bytes | Hex: AA 0C 27 05
[Kyber Maestro->Kyber] Length: 6 bytes | Hex: AA 0C 01 50 7F 00
[Kyber ESP-NOW->Local] Length: 4 bytes | Hex: AA 0C 27 03
```

### Output Format

Each debug line shows:
- **Direction**: Which way the data is flowing
  - `Kyber->Maestro`: Data from Kyber (Kyber port) to Maestro (Maestro port)
  - `Maestro->Kyber`: Data from Maestro back to Kyber
  - `Maestro->Remote`: Data being sent to remote WCB via ESP-NOW
  - `ESP-NOW->Local`: Data received from remote WCB for local Kyber
- **Length**: Number of bytes in the message
- **Hex**: The actual data bytes in hexadecimal format

## Pololu Maestro Protocol

The hex values follow the [Pololu Maestro Servo Controller protocol](https://www.pololu.com/docs/0J40/5.e). Here are common patterns you'll see:

### Start Subroutine Command
```
AA <device_id> 27 <script_number>
```
Example: `AA 01 27 05` triggers script #5 on device ID 01 (0x01)

### Set Target Command
```
AA <device_id> 04 <channel> <target_low> <target_high>
```
Example: `AA 01 04 00 70 5E` sets channel 0 to position 6000 (0x5E70 × 0.25µs)

This is expected output when using RC Passthrough and moving a joystick on your transmitter.

### Get Position Command
```
AA <device_id> 10 <channel>
```
The response will be 2 bytes representing the current position.

## Use Cases

### Verifying Communication Setup

Enable debug mode immediately after configuring Kyber to verify data flow:
```
?KYBER,LOCAL,S2,M1:W2S1:115200
?DEBUG,KYBER,ON
```
Issue commands to trigger Maestro from the Kyberpad on your transmitter.

You should see:
```
[Kyber Maestro->Kyber] Length: 4 bytes | Hex: AA 0C 27 05
```

### Troubleshooting Remote Kyber

When using a remote Kyber configuration, debug mode helps verify ESP-NOW bridging:
```
?KYBER,REMOTE
?DEBUG,KYBER,ON
```

Expected output on the WCB with the Maestro:
```
[Kyber Maestro->Remote] Length: 4 bytes | Hex: AA 01 27 05
```

Expected output on the WCB with the Kyber:
```
[Kyber ESP-NOW->Local] Length: 4 bytes | Hex: AA 01 27 05
[Kyber Kyber->Maestro] Length: 4 bytes | Hex: AA 01 27 05
```

### Diagnosing Stuck Commands

If servos aren't responding, enable debug to see if commands are reaching the Maestro:
```
?DEBUG,KYBER,ON
<send your RC input or command>
```

If you see no hex output, the problem is before the WCB. If you see commands being sent but no response, check your Maestro configuration and wiring.

## Tips

- **Leave disabled during normal operation**: Debug mode adds serial output overhead that can slow down high-frequency servo updates
- **Works with both Kyber configurations**: Useful for both `?KYBER,LOCAL` and `?KYBER,REMOTE` setups
- **Independent from main debug**: You can enable Kyber debug without enabling general debug
- **Check your Device ID**: The second byte in most commands is the Maestro device ID — verify it matches your Maestro configuration in Maestro Control Center

## Common Issues

### No Hex Output When Sending Commands

**Problem**: You send commands but see no debug output.

**Solution**:
- Verify Kyber debug is enabled: `?DEBUG,KYBER,ON`
- Check that Kyber location is configured (`?KYBER,LOCAL,...` or `?KYBER,REMOTE`)
- Confirm the Kyber and Maestro serial port baud rates are set correctly

### Seeing Garbled or Repeated Hex Values

**Problem**: Hex values don't match Pololu protocol format.

**Solution**:
- Verify baud rate matches between Maestro and WCB
- Check physical connections — loose wiring can cause data corruption
- Ensure proper ground connection between all devices

### Commands Sent But No Response from Maestro

**Problem**: You see `Kyber->Maestro` hex but servos don't move.

**Solution**:
- Verify the Device ID in the hex matches your Maestro configuration
- Check that the Maestro is powered and initialized properly
- Confirm channel numbers and script numbers exist in your Maestro configuration

---

## Legacy Commands

These commands from earlier firmware versions still work but the new format above is preferred going forward.

| Legacy | New Format |
|--------|-----------|
| `?DON` | `?DEBUG,ON` |
| `?DOFF` | `?DEBUG,OFF` |
| `?DKON` | `?DEBUG,KYBER,ON` |
| `?DKOFF` | `?DEBUG,KYBER,OFF` |
| `?DPWMON` | `?DEBUG,PWM,ON` |
| `?DPWMOFF` | `?DEBUG,PWM,OFF` |
| `?DETMON` | `?DEBUG,ETM,ON` |
| `?DETMOFF` | `?DEBUG,ETM,OFF` |

---

## Related Topics
- [Troubleshooting](Troubleshooting)
- [Command Reference](Command-Reference)
- [Kyber Support](Kyber-Support)
- [ETM](ETM)

---

**Navigation:** [← Troubleshooting](Troubleshooting) | [Home](Home) | [FAQ →](FAQ)
