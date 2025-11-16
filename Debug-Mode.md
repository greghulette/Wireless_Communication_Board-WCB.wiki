# Debug Mode

Using debug mode to diagnose WCB issues and monitor system activity.

---

## Enabling Debug Mode

**Enable:**
```
?DON
```

**Disable:**
```
?DOFF
```

**Check status:**
```
?CONFIG
```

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
- Port conflict (Kyber enabled)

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
?DON
;S1test
```

**Expected output:**
```
Processing input from Serial0: ;S1test
Sent to Serial1: test
```

### Test ESP-NOW Communication
```
?DON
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
?DON
;Cwave
```

**Expected output:**
```
Recalling command for key 'wave': ;M11
Processing command: ;M11
Sending Maestro Triggered
```

### Test Broadcasts
```
?DON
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
- Connecting to device that doesn't like extra output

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
2. Open Tools → Serial Monitor
3. Set baud to 115200
4. Enable debug: `?DON`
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

### Debugging Kyber

With Kyber enabled, debug shows bridging activity:
```
Bridging chunk of 64 bytes received from WCB2
Kyber_Local Task Created
Forwarding data from Kyber to Maestro
```

---

## Related Topics
- [Troubleshooting](Troubleshooting)
- [Command Reference](Command-Reference)
- [Getting Started](Getting-Started)

---

**Navigation:** [← Troubleshooting](Troubleshooting) | [Home](Home) | [FAQ →](FAQ)