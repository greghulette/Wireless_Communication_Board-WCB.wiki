# Maestro Control

The WCB can directly control Pololu Maestro servo controllers without requiring Kyber or the Pololu Maestro library. This provides simple, efficient servo sequence triggering across single or multiple boards.

---

## Table of Contents
- [Overview](#overview)
- [Hardware Setup](#hardware-setup)
- [Command Syntax](#command-syntax)
- [Configuration](#configuration)
- [Usage Examples](#usage-examples)
- [Technical Details](#technical-details)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

### What is Maestro Support?

Direct Maestro control allows WCB to trigger servo sequences on Pololu Maestro controllers using simple commands, without requiring additional libraries or Kyber integration.

### Key Features

- ✅ **No library required** - Built-in protocol implementation
- ✅ **Simple command syntax** - `;Mxyy` format
- ✅ **Multi-board support** - Up to 8 Maestros across your WCB network
- ✅ **Broadcast capable** - Trigger all Maestros simultaneously
- ✅ **ESP-NOW enabled** - Remote Maestro control via wireless
- ✅ **Sequence triggering only** - Restart Script command supported

### Limitations

> **📝 Note:** Only the **Restart Script** command is supported. Advanced features like servo pass-through, position feedback, and status queries are not currently available.

> **⚠️ ESP-NOW Required:** Maestro control requires ESP-NOW to be enabled. It does not work in serial-only mode.

---

## Hardware Setup

### Physical Connections

**Required:**
- Maestro must be connected to **Serial1**
- One Maestro per WCB board
- Maestro ID must match WCB number

**Connection diagram:**

```
┌─────────────────────────────────────┐
│           WCB #1                     │
│                                      │
│  Serial1 TX ──────────────> Maestro │
│  Serial1 RX <────────────── Maestro │
│              (ID: 1)                 │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│           WCB #2                     │
│                                      │
│  Serial1 TX ──────────────> Maestro │
│  Serial1 RX <────────────── Maestro │
│              (ID: 2)                 │
└─────────────────────────────────────┘
```

### Wiring Details

| From | To | Notes |
|------|-----|-------|
| WCB Serial1 TX | Maestro RX | |
| WCB Serial1 RX | Maestro TX | Optional for future features |
| WCB GND | Maestro GND | Required |
| WCB 5V | Maestro 5V | Optional - can power separately |

> **⚠️ Important:** TX from WCB goes to RX on Maestro, and vice versa!

### Maestro Configuration

**Set Maestro device ID:**
1. Connect Maestro to computer via USB
2. Open Maestro Control Center
3. Go to Serial Settings
4. Set "Device Number" to match WCB number
   - Maestro on WCB1 → Device Number: 1
   - Maestro on WCB2 → Device Number: 2
   - etc.
5. Click "Apply Settings"

**Set serial mode:**
- Serial Mode: **Pololu Protocol**
- Baud Rate: **57600** or **115200** (must match WCB)

---

## Command Syntax

### Basic Format

```
;Mxyy
```

**Parameters:**
- `x` = Maestro ID (0-8)
- `yy` = Script number (0-99)

### Maestro ID Options

| ID | Target | Description |
|----|--------|-------------|
| `0` | Broadcast | All Maestros execute sequence |
| `1-8` | Specific | Only Maestro with matching ID |
| `9` | Local | Local Maestro only (no broadcast) |

### Script Numbers

- **Range:** 0-99
- **00:** Typically used as "neutral" or "home" position
- **01-99:** Your custom sequences

### Command Examples

**Trigger Maestro 1, sequence 1:**
```
;M11
```

**Trigger Maestro 2, sequence 5:**
```
;M25
```

**Trigger all Maestros, sequence 0 (home position):**
```
;M00
```

**Trigger local Maestro only, sequence 3:**
```
;M93
```

---

## Configuration

### Step 1: Set Serial1 Baud Rate

**If using 115200 (recommended):**
```
?S1115200
```

**If using 57600:**
```
?S157600
```

Match this with your Maestro's configured baud rate.

### Step 2: Enable Maestro Communication (Optional)

**Quick baud rate change:**
```
?MAESTRO_ENABLE
```

This command:
- Saves current Serial1 baud rate
- Changes Serial1 to 57600 (Maestro default)
- Useful for quick testing

**Restore original baud rate:**
```
?MAESTRO_DISABLE
```

### Step 3: Verify Configuration

```
?CONFIG
```

Check Serial1 baud rate:
```
Serial1 Baud Rate: 115200, Broadcast: Enabled
```

### Complete Setup Example

**Single Maestro:**
```
?HW24^?WCB1^?WCBQ1^?S1115200^?REBOOT
```

**Multiple Maestros (configure each board):**

WCB1:
```
?HW24^?WCB1^?WCBQ3^?S1115200^?REBOOT
```

WCB2:
```
?HW24^?WCB2^?WCBQ3^?S1115200^?REBOOT
```

WCB3:
```
?HW24^?WCB3^?WCBQ3^?S1115200^?REBOOT
```

---

## Usage Examples

### Example 1: Single Maestro Control

**Hardware:**
- WCB1 with Maestro (ID: 1)
- Maestro sequence 1: Wave animation

**Command:**
```
;M11
```

**Result:**
- WCB1 sends command to local Maestro
- Maestro executes sequence 1 (wave)

---

### Example 2: Multi-Maestro Broadcast

**Hardware:**
- WCB1 with Maestro (ID: 1) - Dome panels
- WCB2 with Maestro (ID: 2) - Body panels
- WCB3 with Maestro (ID: 3) - Utility arms

**Command:**
```
;M05
```

**Result:**
- All three Maestros execute sequence 5 simultaneously
- Synchronized movement across entire droid

---

### Example 3: Specific Maestro Control

**Hardware:**
- Multiple WCBs with Maestros
- Want to trigger only dome (WCB1)

**Command:**
```
;M12
```

**Result:**
- Only Maestro on WCB1 executes sequence 2
- Other Maestros ignore command

---

### Example 4: Return to Home Position

**Command:**
```
;M00
```

**Result:**
- All Maestros execute sequence 0
- Typically configured as home/neutral position
- Useful for reset or shutdown

---

### Example 5: Chained Maestro Commands

**Command:**
```
;M11^;T2000^;M12^;T3000^;M10
```

**Result:**
1. Maestro 1 executes sequence 1
2. Wait 2 seconds
3. Maestro 1 executes sequence 2
4. Wait 3 seconds
5. Maestro 1 returns to neutral (sequence 0)

---

### Example 6: Remote Maestro Control

**Setup:**
- Controller connected to WCB1 (no Maestro)
- Maestro connected to WCB2 (ID: 2)

**Command (sent to WCB1):**
```
;W2;M21
```

**Result:**
- WCB1 forwards command via ESP-NOW to WCB2
- WCB2's Maestro executes sequence 1
- Wireless servo control!

---

### Example 7: Stored Maestro Sequences

**Store complex sequence:**
```
?CSdome_wave,;M11^;T2000^;M12^;T1000^;M10
```

**Recall:**
```
;Cdome_wave
```

**Result:**
- Maestro 1 wave sequence 1
- Wait 2 seconds
- Maestro 1 wave sequence 2
- Wait 1 second
- Return to neutral

---

### Example 8: Multi-Board Choreography

**Command:**
```
;M11^;T500^;M21^;T500^;M31^;T2000^;M00
```

**Result:**
1. WCB1 Maestro sequence 1 (dome opens)
2. Wait 0.5 seconds
3. WCB2 Maestro sequence 1 (body panels open)
4. Wait 0.5 seconds
5. WCB3 Maestro sequence 1 (arms deploy)
6. Wait 2 seconds
7. All Maestros return to neutral

---

## Technical Details

### Maestro Protocol

WCB uses the **Pololu Protocol** to communicate with Maestros:

**Command format:**
```
0xAA, <device_id>, 0x27, <script_number>
```

**Example (Maestro ID 1, Script 5):**
```
0xAA, 0x01, 0x27, 0x05
```

### Command Processing

**Local Maestro (ID matches WCB number or ID 9):**
```cpp
uint8_t command[] = {0xAA, WCB_Number, 0x27, scriptNumber};
Serial1.write(command, sizeof(command));
```

**Remote Maestro (ID 1-8):**
```cpp
String espnowMessage = ";M" + String(maestroID) + String(scriptNumber);
sendESPNowMessage(maestroID, espnowMessage.c_str());
```

**Broadcast (ID 0):**
```cpp
// Send to local Maestro
Serial1.write(command, sizeof(command));
// Send via ESP-NOW to all boards
sendESPNowMessage(0, ";M9" + String(scriptNumber));
```

### Baud Rate Considerations

**115200 (Recommended):**
- Faster communication
- Modern standard
- Better for multiple commands

**57600 (Default):**
- Maestro's default setting
- More reliable over long distances
- May work better with electrical noise

**Changing Maestro baud rate:**
1. Open Maestro Control Center
2. Serial Settings tab
3. Set "Baud Rate"
4. Click "Apply Settings"

### Script Number Limitations

- **Range:** 0-99 (but Maestro supports 0-127)
- **WCB limitation:** Command parsing limited to 2 digits
- **Workaround:** Use Maestro Control Center to trigger scripts >99

### ESP-NOW Integration

When Maestro command targets remote board:
1. Command parsed on local WCB
2. Formatted as ESP-NOW message
3. Transmitted to target WCB
4. Target WCB executes on local Maestro
5. Total latency: ~5-15ms

---

## Best Practices

### Maestro Configuration

**1. Use Pololu Protocol:**
- Most compatible with WCB
- Supports device addressing
- Simple command structure

**2. Match baud rates:**
- Maestro and WCB must match exactly
- 115200 recommended for modern setups
- 57600 for compatibility

**3. Set device IDs correctly:**
- Maestro ID must equal WCB number
- Test each Maestro individually first
- Use broadcast only after individual testing

**4. Create sequence 0:**
- Always define sequence 0 as home position
- Use for startup and shutdown
- Makes troubleshooting easier

### Command Best Practices

**1. Test individual Maestros first:**
```
;M11  // Test Maestro 1
;M21  // Test Maestro 2
;M31  // Test Maestro 3
```

**2. Then test broadcast:**
```
;M00  // All to home
;M01  // All sequence 1
```

**3. Use stored commands for complex sequences:**
```
?CSshow,;M11^;T2000^;M21^;T2000^;M31^;T3000^;M00
```

**4. Add timing for choreography:**
```
;M11^;T1000^;M21^;T1000^;M31  // Cascading effect
```

### System Design

**1. Plan your Maestro IDs:**
```
WCB1 (Dome)  → Maestro ID: 1
WCB2 (Body)  → Maestro ID: 2
WCB3 (Base)  → Maestro ID: 3
```

**2. Document your sequences:**
```
Script 0: Home position
Script 1: Wave
Script 2: Scream
Script 3: Panel open
Script 4: Panel close
...
```

**3. Use consistent numbering:**
- Same script numbers across Maestros
- Easier to remember
- Simplifies broadcast commands

**4. Test communication:**
```
?CONFIG  // Verify settings
;M11     // Test local
;W2Test  // Test ESP-NOW
;M21     // Test remote
```

---

## Troubleshooting

### Maestro Not Responding

**Symptom:** Command sent but no servo movement

**Solutions:**
- ✅ Verify Serial1 baud rate matches Maestro
- ✅ Check physical TX/RX connections (TX → RX)
- ✅ Verify Maestro device ID matches WCB number
- ✅ Test Maestro with Maestro Control Center
- ✅ Check Maestro is set to Pololu Protocol
- ✅ Verify Maestro is powered (6V typical)
- ✅ Check script number exists in Maestro
- ✅ Enable debug: `?DON` to see commands

### Wrong Maestro Responds

**Symptom:** Different Maestro than intended moves

**Solutions:**
- ✅ Verify Maestro device IDs are correct
- ✅ Check WCB numbers are set correctly
- ✅ Ensure no duplicate Maestro IDs
- ✅ Test each Maestro individually
- ✅ Use `;M9x` to test local only

### Broadcast Not Working

**Symptom:** Some Maestros respond, others don't

**Solutions:**
- ✅ Test each Maestro individually first
- ✅ Verify ESP-NOW configuration on all WCBs
- ✅ Check all WCBs have same password/MAC octets
- ✅ Ensure all WCBs within range
- ✅ Verify all Maestros have same sequence programmed
- ✅ Check all Serial1 ports at same baud rate

### Intermittent Operation

**Symptom:** Sometimes works, sometimes doesn't

**Solutions:**
- ✅ Check power supply stability
- ✅ Verify ground connections
- ✅ Test with shorter wire runs
- ✅ Check for loose connections
- ✅ Look for electrical interference
- ✅ Test with lower baud rate (57600)

### Sequence Not Executing

**Symptom:** Maestro receives command but doesn't move

**Solutions:**
- ✅ Verify script exists in Maestro
- ✅ Test script in Maestro Control Center
- ✅ Check servos are properly connected
- ✅ Verify servo power supply (6V typical)
- ✅ Look for script errors in Maestro
- ✅ Check servo channel configuration

### Garbled Communication

**Symptom:** Random servo movements or no response

**Solutions:**
- ✅ Verify baud rates match exactly
- ✅ Check for ground loops
- ✅ Ensure proper TX/RX connection
- ✅ Test different serial cable
- ✅ Move cables away from motors
- ✅ Add ferrite beads if needed

---

## Advanced Techniques

### Multi-Stage Sequences

**Cascading panel opening:**
```
;M11^;T200^;M21^;T200^;M31^;T200^;M41
```

**Wave effect:**
```
;M11^;T500^;M21^;T500^;M31^;T500^;M41^;T1000^;M00
```

### Synchronized Actions

**All panels open together:**
```
;M03
```
All Maestros execute their "open" sequence simultaneously.

**Choreographed routine:**
```
?CSroutine,;M11^;M21^;T2000^;M12^;M22^;T1000^;M00
```

### Error Recovery

**Return all to safe state:**
```
;M00
```

**Emergency stop (stored command):**
```
?CSemergency,;M00^?STOP
```

### Testing Sequences

**Create test sequence:**
```
?CStest,;M91^;T1000^;M92^;T1000^;M93^;T1000^;M90
```

**Run test:**
```
;Ctest
```

---

## Related Topics

- **[Kyber Support](Kyber-Support)** - Maestro with Kyber integration
- **[Command Reference](Command-Reference)** - All Maestro commands
- **[Timer Commands](Timer-Commands)** - Timed Maestro sequences
- **[Stored Commands](Stored-Commands)** - Saving Maestro routines
- **[Serial Communication](Serial-Communication)** - Serial port configuration

---

**Navigation:** [← Kyber Support](Kyber-Support) | [Home](Home) | [Stored Commands →](Stored-Commands)