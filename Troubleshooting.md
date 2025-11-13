# Troubleshooting Guide

Comprehensive troubleshooting guide for common WCB issues. Issues are organized by category with step-by-step solutions.

---

## Table of Contents
- [Quick Diagnostics](#quick-diagnostics)
- [Setup & Configuration](#setup--configuration)
- [Serial Communication](#serial-communication)
- [ESP-NOW Communication](#esp-now-communication)
- [PWM Issues](#pwm-issues)
- [Kyber & Maestro](#kyber--maestro)
- [Timer Commands](#timer-commands)
- [Stored Commands](#stored-commands)
- [Hardware Issues](#hardware-issues)
- [Advanced Diagnostics](#advanced-diagnostics)

---

## Quick Diagnostics

### First Steps for Any Issue

**1. Check basic functionality:**
```
?CONFIG
```

**2. Enable debug mode:**
```
?DON
```

**3. Verify power:**
- LED should be lit
- USB/5V properly connected
- No brownout messages

**4. Test serial monitor:**
- Baud rate: 115200
- Line ending: Both NL & CR
- Press Reset button

**5. Check hardware version:**
```
?HW24    // Must be set!
?REBOOT
```

---

## Setup & Configuration

### Can't Upload Firmware

**Symptom:** Upload fails with "Failed to connect"

**Solutions:**

**1. Hold BOOT button:**
- Press and hold BOOT
- Click Upload
- Release BOOT after "Connecting..." appears

**2. Check USB cable:**
- ✅ Must be data-capable (not charge-only)
- ✅ Try different cable
- ✅ Try different USB port

**3. Verify driver:**
- Windows: Check Device Manager for COM port
- Mac: `ls /dev/tty.*`
- Linux: `ls /dev/ttyUSB*`

**4. Check board selection:**
- Version 1.0/2.x: ESP32 Dev Module
- Version 3.1: ESP32S3 Dev Module

**5. Try different upload speed:**
- Change to 115200 if 921600 fails

---

### No Response in Serial Monitor

**Symptom:** Nothing appears after upload

**Solutions:**

**1. Set baud rate:**
- Must be 115200
- Check in bottom right of serial monitor

**2. Press Reset:**
- Physical button on board
- Should see boot messages

**3. Select correct port:**
- Tools → Port → Select your COM/tty port

**4. Check line ending:**
- Set to "Both NL & CR" or "Newline"

**5. Close other serial programs:**
- Only one program can access port at once

---

### Hardware Version Not Set

**Symptom:** "SET YOUR HARDWARE VERSION BEFORE PROCEEDING!!"

**Solution:**

**1. Set hardware version:**
```
?HW1     // Version 1.0
?HW21    // Version 2.1
?HW23    // Version 2.3
?HW24    // Version 2.4
?HW31    // Version 3.1
```

**2. Reboot:**
```
?REBOOT
```

**3. Verify:**
```
?CONFIG
```

> **⚠️ Critical:** NOTHING works without setting hardware version first!

---

### Settings Not Persisting

**Symptom:** Configuration lost after reboot

**Solutions:**

**1. Verify save confirmation:**
- Look for "Saved..." message
- If no message, command may have failed

**2. Don't power off immediately:**
- Wait for save operations to complete
- Look for confirmation before power cycling

**3. Check NVS health:**
```
?WCB_ERASE    // Factory reset
```
Then reconfigure from scratch

**4. Verify not erasing flash:**
- Tools → Erase All Flash Before Sketch Upload → Disabled

---

## Serial Communication

### Device Not Responding

**Symptom:** Send command but device doesn't respond

**Solutions:**

**1. Verify baud rate:**
```
?CONFIG    // Check Serial1-5 baud rates
```
Must match device exactly

**2. Check connections:**
- TX → RX (crossed)
- RX → TX (crossed)
- GND → GND (connected)

**3. Test with serial monitor:**
- Connect device directly to computer
- Verify it works
- Check command syntax

**4. Enable debug:**
```
?DON
```
Watch for data transmission

**5. Check broadcast setting:**
```
?Sx1    // Enable if disabled
```

**6. Try explicit send:**
```
;S1Test    // Instead of broadcast
```

---

### Garbled Data

**Symptom:** Device receives corrupted characters

**Solutions:**

**1. Match baud rates exactly:**
```
?S19600    // Must match device
```

**2. Reduce baud rate:**
```
?S19600    // Try lower speed
```

**3. Check wiring:**
- Loose connections cause errors
- Proper solder joints
- No cold solder

**4. Shorten wires:**
- < 1m for 115200
- < 3m for 57600
- < 10m for 9600

**5. Check ground:**
- All devices must share ground
- Check for ground loops

**6. Move away from noise:**
- Motors, servos, power supplies
- Use shielded cable if needed

---

### Broadcast Not Working

**Symptom:** Some ports receive, others don't

**Solutions:**

**1. Check broadcast setting:**
```
?CONFIG
```
Look for "Broadcast: Enabled/Disabled"

**2. Enable broadcast:**
```
?S11    // Enable Serial1
?S21    // Enable Serial2
// etc.
```

**3. Check port conflicts:**
- Kyber blocks Serial1 & Serial2
- PWM may block configured ports
- View boot message for assignments

**4. Test individual ports:**
```
;S1Test
;S2Test
;S3Test
```

---

## ESP-NOW Communication

### Messages Not Received

**Symptom:** ESP-NOW commands don't reach target

**Solutions:**

**1. Verify configuration matches:**
```
?CONFIG    // On ALL boards
```
Check:
- ✅ ESP-NOW password matches
- ✅ M2 octets match
- ✅ M3 octets match
- ✅ WCB numbers are different
- ✅ WCBQ matches total boards

**2. Test simple command:**
```
;W2A    // Simplest possible test
```

**3. Check range:**
- Move boards closer (<10m)
- Test in same room
- Remove obstacles

**4. Verify MAC addresses:**
Look at boot message:
```
ESP-NOW MAC Address: 02:XX:YY:00:00:ZZ
```
Should follow pattern

**5. Check WiFi initialized:**
Boot message should show:
```
ESP-NOW MAC Address: ...
Added ESP-NOW peer: ...
```

---

### Intermittent Communication

**Symptom:** Sometimes works, sometimes doesn't

**Solutions:**

**1. Check interference:**
- Other WiFi networks
- Bluetooth devices
- Microwave ovens
- Test in different location

**2. Improve placement:**
- Higher is better
- Clear line of sight
- Parallel board orientation

**3. Check power:**
- Stable 5V supply
- No brownouts
- Adequate current

**4. Reduce load:**
- Fewer simultaneous broadcasts
- Add delays between messages
- Don't spam commands

**5. Test range limits:**
- Gradually increase distance
- Find reliable range
- Stay within limits

---

### Wrong Board Responds

**Symptom:** Different WCB than intended receives message

**Solutions:**

**1. Verify WCB numbers:**
```
?CONFIG    // On each board
```
Should be unique: 1, 2, 3, etc.

**2. Check MAC addresses:**
Boot message shows MAC
- Last octet should equal WCB number

**3. Set correct WCB number:**
```
?WCB1    // On board 1
?WCB2    // On board 2
?REBOOT
```

**4. Test specific target:**
```
;W2Test    // To WCB2 only
```

---

## PWM Issues

### PWM Not Working

**Symptom:** No PWM output detected

**Solutions:**

**1. Check boot message:**
Should show:
```
Serial5: Configured for PWM Input
Serial3: Configured for PWM Output
```

**2. Verify mapping exists:**
```
?PLIST
```

**3. Check PWM signal:**
- 500-2500μs range
- ~50Hz typical
- Use oscilloscope if available

**4. Enable debug:**
```
?DON
```
Should show PWM values

**5. Test with known source:**
- RC receiver
- Servo tester
- Function generator

---

### Remote PWM Not Working

**Symptom:** Local works, remote doesn't

**Solutions:**

**1. Test ESP-NOW:**
```
;W2Test    // Test basic communication
```

**2. Check remote boot message:**
Should show:
```
Serial3: Configured for PWM Output
```

**3. Verify configuration:**
```
?PLIST    // On source board
```

**4. Check power on remote:**
- Remote board must be powered
- Stable power supply

**5. Test range:**
- Move boards closer
- Verify within ESP-NOW range

---

### Port Conflicts

**Symptom:** PWM or serial broken after enabling features

**Solutions:**

**1. Check port priority:**
- Kyber takes Serial1 & Serial2
- PWM blocks configured ports
- Can't mix PWM and Kyber on same ports

**2. View boot message:**
```
Serial1: Used by Kyber (Local)
Serial3: Configured for PWM Output
```

**3. Clear conflicts:**
```
?PCLEAR           // Clear PWM
?KYBER_CLEAR      // Clear Kyber
?REBOOT
```

**4. Reconfigure properly:**
- Don't use Serial1/2 for PWM if Kyber enabled
- Choose non-conflicting ports

---

## Kyber & Maestro

### Maestro Not Responding

**Symptom:** Send Maestro command but no servo movement

**Solutions:**

**1. Check baud rate:**
```
?CONFIG
```
Serial1 must match Maestro (57600 or 115200)

**2. Verify connections:**
- WCB TX → Maestro RX
- WCB RX → Maestro TX
- Ground connected

**3. Check Maestro config:**
- Device ID matches WCB number
- Serial mode: Pololu Protocol
- Script exists

**4. Test Maestro directly:**
- Connect to computer
- Use Maestro Control Center
- Verify script works

**5. Check command:**
```
;M11    // Maestro 1, sequence 1
```
Valid script number?

---

### Kyber Not Working

**Symptom:** Kyber commands not reaching Maestro

**Solutions:**

**1. Verify Kyber mode:**
```
?CONFIG
```
Should show: "Kyber is Local" or "Kyber is Remote"

**2. Check baud rates:**
- Serial1: 115200 (Maestro)
- Serial2: 115200 (Kyber)

**3. Verify connections:**
- Serial1: Maestro
- Serial2: Kyber Maestro port
- Serial3-5: Kyber MarcDuino port

**4. Test each component:**
- Kyber → WCB: Send MarcDuino command
- WCB → Maestro: `;M11`
- Check each link independently

**5. Check boot message:**
```
Kyber_Local Task Created
```
or
```
Kyber_Remote Task Created
```

---

## Timer Commands

### Sequence Not Starting

**Symptom:** Timer command has no effect

**Solutions:**

**1. Verify syntax:**
```
;T1000,;S1Test    // Correct
;T1000;S1Test     // Missing comma!
```

**2. Check for `;T` or `;t`:**
- Must have semicolon
- Case insensitive for 't'

**3. Enable debug:**
```
?DON
```
Should show:
```
[TimerGroup 1] Executing command: ...
```

**4. Test simple sequence:**
```
;T2000,;S1Hello
```

**5. Check if running:**
- Only one sequence at a time
- New sequence stops old one

---

### Wrong Timing

**Symptom:** Commands execute at wrong times

**Solutions:**

**1. Verify delay units:**
- Delays are in milliseconds
- 1000 = 1 second
- 60000 = 1 minute

**2. Remember delay placement:**
```
;S1:PS1^;T2000^;S1:PS2
```
Delay is AFTER current group

**3. Account for execution time:**
- Commands take time to execute
- ESP-NOW adds ~5-10ms
- Serial transmission takes time

**4. Test timing:**
```
?DON    // Enable debug
```
Watch execution times

---

### Sequence Stops Early

**Symptom:** Not all commands execute

**Solutions:**

**1. Check for `?STOP`:**
- Manually stopped?
- `?STOP` in command string?

**2. Verify syntax:**
```
?DON    // Debug shows parsing
```

**3. Check delimiter:**
- Commands separated by `^`?
- No missing delimiters?

**4. Test incrementally:**
```
;T1000,;S1A              // Test 1 delay
;T1000,;S1A^;T1000^;S1B  // Test 2 delays
```

**5. Check command length:**
- Max 200 characters per stored command

---

## Stored Commands

### Command Not Found

**Symptom:** "No command stored under key: 'xxx'"

**Solutions:**

**1. Check spelling:**
- Keys are case-sensitive
- `wave` ≠ `Wave`

**2. List all keys:**
```
?CONFIG
```

**3. Verify stored:**
- Look for "Stored: Key='...' ..." message
- If no message, storage failed

**4. Check key length:**
- Max 15 characters
- No spaces allowed

---

### Storage Failed

**Symptom:** Command not saving

**Solutions:**

**1. Check key length:**
- Must be ≤ 15 characters

**2. Check value length:**
- Must be ≤ 200 characters

**3. Verify syntax:**
```
?CSkey,value    // Comma required
```

**4. NVS may be full:**
```
?CCLEAR    // Clear old commands
```

**5. Try factory reset:**
```
?WCB_ERASE
```

---

## Hardware Issues

### Board Not Powering On

**Symptom:** No LED, no response

**Solutions:**

**1. Check power source:**
- 5V supply connected?
- USB cable plugged in?
- Power switch on (if present)?

**2. Check USB cable:**
- Data-capable (not charge-only)
- Try different cable
- Try different USB port

**3. Measure voltage:**
- Should be 4.75-5.25V at 5V pins
- Check with multimeter

**4. Check for shorts:**
- Visual inspection
- No bent pins touching
- No solder bridges

---

### LED Issues

**Symptom:** Status LED not working

**Solutions:**

**1. Set hardware version:**
```
?HW24    // Must be set correctly
?REBOOT
```

**2. Check LED connection:**
- Version 2.x/3.1: NeoPixel LED
- Version 1.0: Green LED

**3. NeoPixel issues:**
- May fail to initialize
- Try multiple reboots
- Check power supply stability

**4. Verify in boot:**
- LED should light during boot
- Red at startup
- Blue when idle

---

### Pin Not Working

**Symptom:** Specific serial port has no output

**Solutions:**

**1. Verify hardware version:**
```
?CONFIG
```
Must match physical board

**2. Check pin map:**
- Consult [Pin Maps](Pin-Maps)
- Verify physical connections

**3. Test with different port:**
- Try Serial1, 2, 3, 4, 5
- Isolate hardware vs software issue

**4. Check for conflicts:**
- Kyber using port?
- PWM configured on port?
- View boot message

---

## Advanced Diagnostics

### Enable Maximum Debug

**See everything:**
```
?DON    // Enable debug
```

**Watch for:**
- Command parsing
- ESP-NOW messages
- Timer execution
- PWM values
- Serial traffic

### Check All Settings

**Complete configuration dump:**
```
?CONFIG
```

**Review:**
- Hardware version
- Software version
- WCB number
- WCB quantity
- ESP-NOW password
- MAC address
- Serial baud rates
- Broadcast settings
- Stored commands
- Kyber status
- PWM mappings

### Test Individual Components

**Serial ports:**
```
;S1Test
;S2Test
;S3Test
;S4Test
;S5Test
```

**ESP-NOW:**
```
;W2Test
;W3Test
```

**Maestro:**
```
;M11
;M21
```

**PWM:**
```
?PLIST
```

**Stored commands:**
```
?CStest,Hello
;Ctest
```

### Factory Reset

**Complete wipe:**
```
?WCB_ERASE
```

**Then reconfigure:**
```
?HW24^?WCB1^?WCBQ1^?EPASStest^?M222^?M333^?REBOOT
```

---

## Getting Help

### Before Asking for Help

**1. Gather information:**
```
?DON     // Enable debug
?CONFIG  // Get configuration
```

**2. Document the issue:**
- What are you trying to do?
- What command did you send?
- What happened (or didn't happen)?
- What did you expect?
- Any error messages?

**3. Check documentation:**
- [Command Reference](Command-Reference)
- [Getting Started](Getting-Started)
- Feature-specific pages

**4. Test systematically:**
- Does it work on different board?
- Does simpler command work?
- Can you reproduce?

### Where to Get Help

**Community:**
- [Astromech.net Forum](https://astromech.net/forums/showthread.php?44271)

**GitHub:**
- [Issue Tracker](https://github.com/greghulette/Wireless_Communication_Board-WCB/issues)

**Documentation:**
- [Wiki Home](Home)
- [FAQ](FAQ)

### What to Include

**System info:**
- Hardware version
- Software version
- Number of WCBs
- Connected devices

**Configuration:**
- Output of `?CONFIG`
- Relevant settings

**Problem description:**
- Step-by-step what you did
- What happened
- What you expected
- Debug output if available

---

## Related Topics

- **[Getting Started](Getting-Started)** - Initial setup guide
- **[Command Reference](Command-Reference)** - All commands
- **[Debug Mode](Debug-Mode)** - Using debug features
- **[FAQ](FAQ)** - Frequently asked questions
- **[Factory Reset](Factory-Reset)** - Resetting to defaults

---

**Navigation:** [← ESP-NOW Communication](ESP-NOW-Communication) | [Home](Home)