# PWM Passthrough System

The WCB PWM passthrough system allows you to read PWM signals (like those from RC receivers) on serial port RX pins and output them on TX pins, either locally or remotely via ESP-NOW. This enables distributed PWM signal routing across your WCB mesh network.

---

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [Command Reference](#command-reference)
- [How It Works](#how-it-works)
- [Configuration Examples](#configuration-examples)
- [Technical Details](#technical-details)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Legacy Commands](#legacy-commands)

---

## Overview

### What is PWM Passthrough?

PWM (Pulse Width Modulation) passthrough reads PWM signals on one board and outputs them on the same or different boards. Perfect for:
- RC receiver signal distribution
- Servo control across multiple boards
- FrSky receiver integration
- Distributed actuation systems

### Key Features

- ✅ **Interrupt-based reading** - Microsecond-accurate PWM capture
- ✅ **Local output** - Each pulse clocked by hardware (RMT) with μs precision — other work can't stretch it (7.0)
- ✅ **Remote output** - ESP-NOW wireless distribution to other WCBs
- ✅ **Multiple outputs** - One input drives many outputs (local + remote)
- ✅ **Persistent config** - Settings saved to NVS, restored on boot
- ✅ **Auto-reboot management** - Boards reboot automatically when configured

### PWM Signal Specifications

| Parameter | Value |
|-----------|-------|
| Valid pulse width | 500-2500 μs |
| Typical RC range | 1000-2000 μs |
| Center position | 1500 μs |
| Signal type | Standard RC PWM (~50Hz) |
| Out-of-range handling | Automatically ignored |

---

## Quick Start

### Example 1: Simple Local Passthrough

**Read PWM from Serial5, output to Serial3:**
```
?PMS5,S3
```

**What happens:**
1. Serial5 RX pin reads PWM signal
2. Serial3 TX pin outputs same signal
3. Board reboots automatically (3 seconds)
4. Ready to use!

---

### Example 2: Local + Remote

**Read from Serial5, output locally to Serial3 AND remotely to WCB2 Serial3:**
```
?PMS5,S3,W2S3
```

**What happens:**
1. Local board reads Serial5 RX
2. Outputs to local Serial3 TX
3. Sends signal via ESP-NOW to WCB2
4. WCB2 outputs to its Serial3 TX
5. All boards reboot automatically

---

### Example 3: Multiple Remote Boards

**Distribute one signal to three boards:**
```
?PMS1,W1S3,W2S3,W3S3
```

**What happens:**
- WCB4 reads Serial1 RX
- WCB1, WCB2, and WCB3 all output on their Serial3 TX
- Synchronized servo control across 3 boards!

---

## Command Reference

### PWM Mapping Commands

| Command | Description | Example |
|---------|-------------|---------|
| `?PMSx,outputs...` | Map PWM input x to outputs | `?PMS5,S3,W2S3` |
| `?PMRSx` | Remove PWM mapping for input x | `?PMRS5` |
| `?PLIST` | List all active PWM mappings | `?PLIST` |
| `?PCLEAR` | Clear all PWM mappings | `?PCLEAR` |
| `?POx` | Manually set port x as PWM output | `?PO3` |

### Output Format

**Local output:**
```
Sx
```
Where x = serial port (1-5)

**Remote output:**
```
WxSy
```
Where x = WCB number (1-20), y = serial port (1-5)

### Command Examples

**One input, multiple local outputs:**
```
?PMS5,S2,S3,S4
```

**One input, multiple remote outputs:**
```
?PMS5,W1S3,W2S3,W3S3
```

**Mix local and remote:**
```
?PMS5,S2,W2S4,W3S5
```

**Multiple separate inputs:**
```
?PMS4,S2,W1S2
?PMS5,S3,W1S3
```

---

## How It Works

### Configuration Process

**When you create mapping (`?PMSx,outputs...`):**

1. **Local board:**
   - Configures input port RX pin for interrupt-based reading
   - Configures local output ports as GPIO outputs
   - Marks ports as PWM-enabled
   - Saves configuration to NVS

2. **Remote boards:**
   - Receive `?POx` command via ESP-NOW
   - Configure their output ports
   - Save configuration to NVS

3. **Auto-reboot:**
   - Remote boards: reboot in 2 seconds
   - Local board: reboots in 3 seconds
   - Clean state with proper GPIO configuration

**When you remove mapping (`?PMRSx`):**

1. Local board detaches interrupts
2. Clears local output configurations
3. All boards reboot to return to normal serial mode

### Runtime Operation

**PWM Reading (Interrupt-based):**
```
1. Hardware interrupt on RX pin edge change
2. Measure pulse width (rising → falling edge)
3. Validate signal (500-2500μs range)
4. Store valid PWM value
5. Ignore out-of-range signals
```

**Local Output (GPIO bit-banging):**
```
1. Read current PWM value
2. Set TX pin HIGH
3. Delay for pulse width (microseconds)
4. Set TX pin LOW
5. Repeat ~50Hz
```

**Remote Output (ESP-NOW):**
```
1. Detect PWM value change
2. Format ESP-NOW message: ;Px[pulsewidth]
3. Send to target WCB(s)
4. 50ms delay between messages (anti-spam)
5. Remote WCB outputs via GPIO
```

### Boot Configuration Display

After reboot, serial ports show their configuration:

```
-------------------------------------------------------
Serial1 Baud Rate: 9600, Broadcast: Enabled
Serial2: Used by Kyber (Local)
Serial3: Configured for PWM Output
Serial4 Baud Rate: 9600, Broadcast: Enabled
Serial5: Configured for PWM Input
-------------------------------------------------------
```

**Priority order:**
1. **Kyber** (if configured) - the Kyber's own port (S1 or S2) on Kyber LOCAL, or S1 on Maestro REMOTE
2. **PWM Input** - Reading PWM on RX pin
3. **PWM Output** - Outputting PWM on TX pin
4. **Normal Serial** - Standard UART communication

---

## Configuration Examples

### Scenario 1: RC Receiver to Local Servo

**Hardware:**
- FrSky receiver connected to Serial5 RX
- Servo connected to Serial3 TX

**Configuration:**
```
?PMS5,S3
```

**Result:**
- PWM from receiver passes through to servo
- 1500μs center, 1000-2000μs range typical

---

### Scenario 2: Distribute to Multiple Boards

**Hardware:**
- 1x RC receiver on WCB4 Serial1
- 3x servos on WCB1, WCB2, WCB3 Serial3

**Configuration (on WCB4):**
```
?PMS1,W1S3,W2S3,W3S3
```

**Result:**
- WCB4 reads receiver
- All 3 WCBs output same signal
- Synchronized servo movement

---

### Scenario 3: Local + Remote Mix

**Hardware:**
- Receiver on WCB1 Serial5
- Local servo on WCB1 Serial2
- Remote servo on WCB2 Serial4

**Configuration (on WCB1):**
```
?PMS5,S2,W2S4
```

**Result:**
- Both servos controlled from one receiver
- Local servo responds immediately
- Remote servo via ESP-NOW (~5-10ms latency)

---

### Scenario 4: Multiple Independent Channels

**Hardware:**
- 2-channel receiver
- Channel 1 → Serial4 RX
- Channel 2 → Serial5 RX
- Output both to WCB1

**Configuration:**
```
?PMS4,S2,W1S2
?PMS5,S3,W1S3
```

**Result:**
- Two independent PWM channels
- Each routed to different output
- No crosstalk between channels

---

### Scenario 5: Clearing and Reconfiguring

**Remove specific mapping:**
```
?PMRS5
```

**Clear everything:**
```
?PCLEAR
```

**Verify cleared:**
```
?PLIST
```

**Result:**
```
--- PWM Mappings ---
No PWM input mappings configured
--- End PWM Mappings ---
```

---

## Technical Details

### Interrupt-Based Reading

**How it works:**
```cpp
attachInterrupt(rxPin, ISR_function, CHANGE);
```

- Triggers on both rising and falling edges
- Measures time between edges with `micros()`
- Validates pulse width (500-2500μs)
- Non-blocking - runs in background
- No impact on other operations

**Advantages:**
- Microsecond accuracy
- No polling required
- CPU efficient
- Real-time response

### Output Methods

**Local output (hardware-timed):**

Since 7.0 each output pulse is clocked by one of the ESP32's RMT channels: the firmware hands over the pulse width and the peripheral times the pulse itself, so an interrupt or a busy moment elsewhere can no longer stretch it. If no RMT channel is free, that output falls back to timing the pulse in software.

- Direct hardware control
- Microsecond timing
- Immediate response
- No wireless latency

**Remote output (ESP-NOW):**
```cpp
;P3[pulsewidth]  // Example: ;P31500
```

- Message format: `;Px[value]`
- 50ms minimum between messages
- Typical latency: 5-10ms
- Automatic retry on failure

### Non-Volatile Storage

**PWM mappings namespace:**
```
pwm_mappings:
  key: "map0", "map1", ... "map9"
  value: "inputPort,output1,output2,..."
  example: "5,S3,W2S3"
```

**PWM outputs namespace:**
```
pwm_outputs:
  key: "port0", "port1", ... "port4"
  value: true/false (output enabled)
```

**Character limits:**
- Namespace name: 15 characters max
- Key name: 15 characters max
- Value: Up to 200 characters

### Auto-Reboot Behavior

**Why reboot?**
- GPIO pins need clean reconfiguration
- Ensures interrupts attach correctly
- Prevents serial/PWM conflicts
- Loads NVS settings properly

**Reboot sequence:**
| Event | Remote Boards | Local Board |
|-------|---------------|-------------|
| Create mapping | 2 seconds | 3 seconds |
| Remove mapping | 2 seconds | 3 seconds |
| Clear all | 2 seconds | 3 seconds |

**During reboot:**
- All boards save state to NVS first
- Reboot message displayed
- Boot messages show new config
- PWM operation resumes automatically

### Performance Characteristics

**Timing:**
- Local output latency: <1ms
- Remote output latency: 5-10ms typical
- ESP-NOW range: ~100m line of sight
- PWM read accuracy: ±1μs

**Limitations:**
- Max 10 mappings (10 inputs total)
- Max 5 outputs per input
- Serial ports 1-5 only
- Kyber takes priority over PWM (only on the Kyber's own port — see below)

---

## Best Practices

### Planning Your Setup

**1. Document your mappings:**
```
Input: Serial5 RX (FrSky receiver CH1)
Outputs:
  - Local Serial3 TX (dome servo)
  - W2S3 TX (body servo)
```

**2. Use consistent port numbering:**
- Serial5 for PWM inputs
- Serial3/4 for PWM outputs
- Avoid the Kyber's port (S1 or S2) if using Kyber LOCAL, and S1 on a Maestro REMOTE board

**3. Test locally first:**
```
?PMS5,S3       // Test local passthrough
?PLIST         // Verify configuration
(test servo movement)
?PMS5,S3,W2S3  // Add remote after local works
```

**4. One mapping at a time:**
- Configure one input
- Wait for reboot
- Test operation
- Add next mapping

### Avoiding Conflicts

**Port Priority (highest to lowest):**
1. Kyber configuration
2. PWM input
3. PWM output
4. Normal serial

**Don't put PWM on the Kyber's port:**
```
❌ ?KYBER,LOCAL + ?PMS2,S3  // Conflict! A new Kyber LOCAL board uses S2
✅ ?KYBER,LOCAL + ?PMS1,S3  // OK from 7.0 — the other hardware port is free
✅ ?PMS5,S3 alone           // OK
```

> **📝 7.0 refuses the conflict when you configure it:** `❌ Cannot use PWM on Serial2 - reserved for Kyber`. PWM is also refused on a port a device (Maestro, HCR, MP3 Trigger, DFPlayer, WLED) or a serial mapping is using.

**Check boot messages:**
```
Serial2: Used by Kyber (Local)        ← Kyber priority
Serial3: Configured for PWM Output    ← PWM OK
Serial5: Configured for PWM Input     ← PWM OK
```

### Performance Optimization

**1. Minimize remote outputs:**
- Each remote adds ESP-NOW latency
- Local outputs respond faster
- Use local when possible

**2. Limit total mappings:**
- Max 10 inputs, but 3-5 practical
- More mappings = more processing
- Start small, expand as needed

**3. Keep boards in range:**
- ESP-NOW: ~100m line of sight
- Reduce range in structures
- Test actual range in your environment

**4. Stable power supply:**
- ESP-NOW requires stable 5V
- Brownouts cause missed messages
- Use quality power supplies

### Maintenance Tips

**1. Regular verification:**
```
?CONFIG        // Check complete configuration
?PLIST         // Verify PWM mappings
```

**2. Document changes:**
- Keep notes on current mappings
- Record board-to-board connections
- Note which ports are in use

**3. Test after changes:**
- Physical test of all outputs
- Verify both local and remote
- Check for unexpected behavior

**4. Clean reconfiguration:**
```
?PCLEAR        // Clear all mappings
(wait for reboot)
?PMS5,S3       // Reconfigure from scratch
```

### Safety Practices

**1. Disconnect servos during testing:**
- Prevents unexpected movements
- Avoids damage from errors
- Add after configuration verified

**2. Test PWM ranges:**
- Verify 1000-2000μs range
- Check for signal stability
- Ensure no spikes or glitches

**3. Label physical connections:**
- Mark which port is input
- Label each output connection
- Note servo orientation

**4. Emergency disable:**
```
?PCLEAR        // Immediately disable all PWM
```

---

## Troubleshooting

### PWM Not Working

**Symptom:** No PWM output detected

**Solutions:**
- ✅ Check boot message shows port as "Configured for PWM Input/Output"
- ✅ Verify PWM signal is 500-2500μs range
- ✅ Enable debug: `?DON` to see PWM values
- ✅ Check physical connections to RX pins
- ✅ Ensure input is actual PWM, not serial data
- ✅ Test with `?PLIST` to verify mapping exists

### Remote Output Failed

**Symptom:** Local works, but remote board doesn't respond

**Solutions:**
- ✅ Verify ESP-NOW connection: Send `?CONFIG` to test
- ✅ Check remote boot message shows "Configured for PWM Output"
- ✅ Ensure same ESP-NOW password: `?CONFIG` to verify
- ✅ Check WCB numbers correct in mapping command
- ✅ Verify boards within ESP-NOW range (~100m)
- ✅ Check MAC address octets match (M2, M3)

### Ports Not Resetting

**Symptom:** Ports still show as PWM after clearing

**Solutions:**
- ✅ Use `?PCLEAR` to clear all mappings (cleanest)
- ✅ Verify all boards reboot after clearing
- ✅ Check boot message shows normal serial config
- ✅ If stuck, try `?WCB_ERASE` (factory reset)
- ✅ Manually remove specific mapping: `?PMRSx`

### Mapping Lost After Reboot

**Symptom:** Configuration doesn't persist

**Solutions:**
- ✅ Mappings should auto-persist in NVS
- ✅ Check if NVS corrupted: `?WCB_ERASE` and reconfigure
- ✅ Verify not at namespace limits (50 mappings max)
- ✅ Check for flash wear (unlikely, 100K+ writes)
- ✅ Ensure waiting for "Rebooting" message before power cycle

### Kyber/Serial Conflict

**Symptom:** Kyber or serial broken after PWM configuration

**Solutions:**
- ✅ Check port priority - Kyber always wins
- ✅ Don't map PWM to the Kyber's port (or S1 on a Maestro REMOTE board)
- ✅ Review boot message for actual assignments
- ✅ Use `?CONFIG` to verify Kyber settings
- ✅ Clear conflicting PWM: `?PMRSx` or `?PCLEAR`

### Erratic PWM Values

**Symptom:** PWM output unstable or jumpy

**Solutions:**
- ✅ Check input signal quality with oscilloscope
- ✅ Verify receiver is properly powered
- ✅ Check for electrical noise or interference
- ✅ Ensure input signal is within 500-2500μs
- ✅ Test with known-good PWM source
- ✅ Check ground connections between devices

### ESP-NOW Messages Lost

**Symptom:** Intermittent remote output

**Solutions:**
- ✅ Reduce distance between boards
- ✅ Check for WiFi interference
- ✅ Verify power supply is stable
- ✅ Reduce number of remote outputs
- ✅ Check ESP-NOW password matches
- ✅ Verify all boards running same firmware version

---

## Legacy Commands

The following older command formats are still supported but the `?MAP,PWM,...` formats shown above are preferred for new configurations.

| Legacy | Current Equivalent | Example |
|--------|-------------------|---------|
| `?PMSSx,dest` | `?MAP,PWM,Sx,dest` | `?PMSS5,S3` |
| `?POSx` | `?MAP,PWM,OUT,Sx` | `?POS3` |
| `?PRSx` | `?MAP,PWM,CLEAR,Sx` | `?PRS5` |
| `?PLIST` | `?MAP,PWM,LIST` | — |
| `?PCLEAR` | `?MAP,PWM,CLEAR,ALL` | — |

---

## Related Topics

- **[Command Reference](Command-Reference)** - All PWM commands
- **[Serial Communication](Serial-Communication)** - Understanding serial ports
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Wireless messaging
- **[Hardware Versions](Hardware-Versions)** - Pin assignments per version
- **[Pin Maps](Pin-Maps)** - Detailed pin information

---

**Navigation:** [← Maestro Control](Maestro-Control) | [Home](Home) | [Checksum →](Checksum)