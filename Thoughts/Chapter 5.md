# Chapter 5: Serial Port Configuration - Script

**Target Duration:** 8-10 minutes

---

## 5.1 Introduction

"Now that our boards are configured and communicating wirelessly, it's time to set up the serial ports. This is where your WCB boards connect to the real world - your Maestro servo controllers, MP3 Triggers, Marcduino boards, and other devices.

In this chapter, we'll configure:
- Baud rates for each serial port to match your connected devices
- Broadcast filtering to control which ports listen to network commands
- Testing to verify your devices are responding correctly

Each WCB has five independent serial ports, and each one can be configured separately. Let's get them set up."

---

## 5.2 Understanding Serial Port Configuration

"Before we start configuring, let me explain how serial ports work on the WCB.

**Five Independent Ports:**
- Serial1 - Hardware UART (TX/RX pins)
- Serial2 - Hardware UART (TX/RX pins)
- Serial3 - Software serial (TX/RX pins)
- Serial4 - Software serial (TX/RX pins)
- Serial5 - Software serial (TX/RX pins)

**Baud Rate:**
The baud rate is the speed of serial communication. Your device and the WCB must use the same baud rate or they can't communicate. Common baud rates:
- 9600 - Most common, works with MP3 Triggers, Marcduino, many devices
- 57600 - Older Kyber systems, some Maestros
- 115200 - Kyber 2.0, some Maestros, faster communication

**Broadcast Settings:**
Each serial port has two broadcast settings:
- **Broadcast Input (On/Off):** If ON, commands received on this port get broadcast to other WCBs
- **Broadcast Output (On/Off):** If ON, commands received from other WCBs get sent out this port

By default, all ports have broadcast input and output ENABLED. We'll learn when to disable them.

**Current Defaults:**
Fresh boards have all ports set to 9600 baud with broadcast enabled. We need to match our actual devices."

---

## 5.3 Our Serial Port Configuration Plan

"Let me show you what we're configuring for our three-board test bed:

**WCB1 (Body Board):**
- Serial1: Maestro ID1 - 115200 baud (Kyber 2.0)
- Serial2: Kyber Marcduino Port - 9600 baud
- Serial3: MP3 Trigger - 9600 baud
- Serial4: Control Board (demo) - 9600 baud
- Serial5: Not used

**WCB2 (Dome Plate Board):**
- Serial1: Maestro ID2 - 115200 baud
- Serial2: Maestro ID2 Channel 1 output - 115200 baud (passthrough)
- Serial3: Uppity Spinner/Periscope - 9600 baud
- Serial4: Custom Servo Controller - 9600 baud
- Serial5: Not used

**WCB3 (Dome Board):**
- Serial1: Maestro ID3 - 57600 baud (different from ID1 and ID2)
- Serial2: Marcduino Clone - 9600 baud
- Serial3: MP3 Trigger - 9600 baud
- Serial5: Servo (through Maestro) - 57600 baud
- Serial4: Not used

Notice that not all Maestros use the same baud rate. The WCB handles this because each port is independent."

---

## 5.4 Setting Baud Rates - WCB1

"Let's start by configuring WCB1's serial ports.

**Connect to WCB1 via USB and open Serial Monitor at 115200 baud.**

**Command Format:**
To set a baud rate: `?S[port][baud]`
- `?S` = Serial configuration command
- `[port]` = Port number (1-5)
- `[baud]` = Baud rate value

**Valid Baud Rates:**
The WCB supports: 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

**Configuring WCB1:**

Serial1 - Maestro ID1 at 115200 baud:
```
?S1115200
```

Response:
```
Baud rate for Serial1 updated to 115200
```

Serial2 - Kyber Marcduino Port at 9600 baud:
```
?S29600
```

Response:
```
Baud rate for Serial2 updated to 9600
```

Serial3 - MP3 Trigger at 9600 baud:
```
?S39600
```

Serial4 - Control Board at 9600 baud:
```
?S49600
```

Serial5 - Not used, leave at 9600 (default):
```
No command needed - already at 9600
```

**Verify Configuration:**

Type `?CONFIG` and check the Serial Settings section:
```
Serial1 Baud Rate: 115200,  Broadcast: Enabled
Serial2 Baud Rate: 9600,  Broadcast: Enabled
Serial3 Baud Rate: 9600,  Broadcast: Enabled
Serial4 Baud Rate: 9600,  Broadcast: Enabled
Serial5 Baud Rate: 9600,  Broadcast: Enabled
```

Perfect! WCB1 is configured.

**Using Command Chaining:**

Instead of typing each command separately, we can chain them:
```
?S1115200^?S29600^?S39600^?S49600
```

All four baud rates set with one command!"

---

## 5.5 Setting Baud Rates - WCB2 and WCB3

"Now let's configure the other boards using command chaining.

**WCB2 Configuration:**

Connect to WCB2 via USB, then type:
```
?S1115200^?S2115200^?S39600^?S49600
```

This sets:
- Serial1: 115200 (Maestro ID2)
- Serial2: 115200 (Maestro passthrough)
- Serial3: 9600 (Uppity Spinner)
- Serial4: 9600 (Servo Controller)

Verify with `?CONFIG`.

**WCB3 Configuration:**

Connect to WCB3 via USB, then type:
```
?S157600^?S29600^?S39600^?S557600
```

This sets:
- Serial1: 57600 (Maestro ID3)
- Serial2: 9600 (Marcduino Clone)
- Serial3: 9600 (MP3 Trigger)
- Serial5: 57600 (Servo through Maestro)

Notice Serial1 and Serial5 are at 57600 - different from WCB1 and WCB2. This is fine because each board is independent.

Verify with `?CONFIG` on each board."

---

## 5.6 Understanding Broadcast Filtering

"Now let's talk about broadcast filtering - one of the most powerful features of the WCB.

**The Problem:**
Imagine you send a broadcast command from WCB1. By default:
1. WCB2 receives it and sends it out ALL serial ports
2. WCB3 receives it and sends it out ALL serial ports
3. Every device on every board sees every broadcast

Sometimes this is what you want. But sometimes you want specific devices to ignore broadcasts.

**Use Cases for Disabling Broadcast:**

**Scenario 1 - Read-Only Devices:**
Your MP3 Trigger should play sounds when commanded, but it shouldn't broadcast its status messages to the network. Disable broadcast INPUT on the MP3 Trigger port.

**Scenario 2 - Isolated Devices:**
Your Control Board is for local testing only. You don't want it responding to network commands. Disable broadcast OUTPUT on that port.

**Scenario 3 - Kyber Bridging:**
When using Kyber with KYBER_LOCAL and KYBER_REMOTE, you don't want the Maestro commands being broadcast as text. The raw Maestro protocol is already being bridged. Disable broadcast on Kyber ports.

**Broadcast Commands:**

To disable broadcast INPUT on a port: `?S[port]0`
To enable broadcast INPUT on a port: `?S[port]1`

Wait - that's the same as baud rate commands! Here's how it works:
- If you type a short number (0 or 1), it toggles broadcast
- If you type a long number (9600, 115200), it sets baud rate

Examples:
- `?S10` = Disable broadcast INPUT on Serial1
- `?S11` = Enable broadcast INPUT on Serial1
- `?S19600` = Set Serial1 to 9600 baud"

---

## 5.7 Configuring Broadcast Filtering

"Let's configure broadcast filtering for our test bed. We'll use the Control Board on WCB1 to demonstrate.

**Scenario: Control Board Demo**

The Control Board on WCB1 Serial4 is for local testing. We want:
- Commands sent directly to WCB1 Serial4 to reach the Control Board
- Broadcast commands from other boards to NOT reach the Control Board

This demonstrates selective filtering.

**Disable Broadcast Output on WCB1 Serial4:**

On WCB1, type:
```
?S40
```

Response:
```
Serial4 broadcast Disabled and stored in NVS
```

Verify with `?CONFIG`:
```
Serial4 Baud Rate: 9600,  Broadcast: Disabled
```

**Test the Filtering:**

With WCB1, WCB2, and WCB3 all powered and connected:

**Test 1 - Direct Command to Serial4:**
On WCB1, type:
```
;S4test to control board
```

This sends directly to Serial4. The Control Board receives it because we're addressing the port directly, not broadcasting.

**Test 2 - Broadcast Command:**
On WCB1, type:
```
broadcast test message
```

This broadcasts to all WCBs. Because Serial4 broadcast OUTPUT is disabled:
- WCB1: Message goes to Serial1, 2, 3, 5 (NOT Serial4)
- WCB2: Message goes to all serial ports
- WCB3: Message goes to all serial ports

The Control Board does NOT see the broadcast message.

**Test 3 - Broadcast from Another Board:**
On WCB2, type:
```
message from WCB2
```

This broadcast reaches WCB1, but because Serial4 broadcast is disabled, the Control Board doesn't see it.

This is broadcast filtering in action!"

---

## 5.8 Testing Serial Communication with Devices

"Now let's verify our devices are actually responding at the configured baud rates.

**Method 1 - Visual Feedback:**

If your device has visible feedback (LEDs, servos, sounds), send test commands:

**Maestro Test:**
```
;S1test maestro
```
If the Maestro is working, you might see servos twitch or LEDs blink.

**MP3 Trigger Test:**
Send a track trigger command (format depends on your MP3 Trigger setup).

**Method 2 - Serial Monitor Responses:**

Some devices echo back responses. With debug mode enabled (`?DON`), you can see serial traffic.

**Method 3 - Wrong Baud Rate Test:**

To confirm baud rate matters, try setting the wrong rate:

Current: Serial1 at 115200 (Maestro working)

Change to wrong baud:
```
?S19600
```

Try communicating with Maestro:
```
;S1test
```

The Maestro won't respond - wrong baud rate.

Change back to correct baud:
```
?S1115200
```

Now it works again.

**Method 4 - Loopback Test:**

If you don't have devices connected yet, you can test the ports themselves:
- Connect TX to RX on a serial port (loopback)
- Send a command to that port
- With debug enabled, you'll see the message loop back

This verifies the port is working, even without a real device."

---

## 5.9 Common Serial Configuration Issues

"Here are common problems and solutions:

**Problem: Device not responding**

Check:
- Is baud rate correct? (`?CONFIG` to verify)
- Is device powered?
- Are TX/RX wired correctly? (TX of device to RX of WCB, RX of device to TX of WCB)
- Is ground connected between device and WCB?

Fix:
- Verify device baud rate in its documentation
- Set correct baud: `?S[port][baud]`
- Check wiring - swap TX/RX if needed
- Ensure common ground

**Problem: Device responds but output is garbled**

Check:
- Baud rate mismatch
- Wiring issue

Fix:
- Try different common baud rates: 9600, 57600, 115200
- Check for loose connections

**Problem: Broadcasts going to wrong devices**

Check:
- Broadcast filtering configuration

Fix:
- Disable broadcast on ports that shouldn't see broadcasts: `?S[port]0`
- Verify with `?CONFIG`

**Problem: Software serial ports dropping characters**

Check:
- Are you using high baud rates on Serial3, 4, or 5?
- Are multiple software serial ports active simultaneously?

Fix:
- Software serial (Serial3/4/5) works best at ≤57600 baud
- Use hardware serial (Serial1/2) for high-speed devices
- Consider if you really need all five ports active"

---

## 5.10 Advanced: Enabling Maestro Mode

"If you're using Pololu Maestro servo controllers with the WCB, there's a special configuration mode.

**What is Maestro Mode?**

Maestro Mode changes Serial1's baud rate to 57600 specifically for Maestro protocol compatibility. This is useful for older Kyber systems or specific Maestro setups.

**Enable Maestro Mode:**
```
?MAESTRO_ENABLE
```

Response:
```
Saved original baud rate of 9600 for Serial 1
Updating to 57600 to support Maestro
Baud rate for Serial1 updated to 57600
```

The WCB saves your original baud rate and switches to 57600.

**Disable Maestro Mode:**
```
?MAESTRO_DISABLE
```

This restores your original Serial1 baud rate.

**When to Use This:**
- If you're using Maestro protocol at 57600 baud
- If you're integrating with older Kyber systems
- Most new setups won't need this - you can set the baud rate directly with `?S157600` or `?S1115200` for Kyber 2.0

**Note:** This command only affects Serial1. For Maestros on other ports, just set the baud rate directly."

---

## 5.11 Summary of Configured Serial Ports

"Let's review what we've configured:

**WCB1 (Body Board):**
- Serial1: 115200 baud, Broadcast Enabled (Maestro ID1)
- Serial2: 9600 baud, Broadcast Enabled (Kyber Marcduino)
- Serial3: 9600 baud, Broadcast Enabled (MP3 Trigger)
- Serial4: 9600 baud, Broadcast DISABLED (Control Board)
- Serial5: 9600 baud, Broadcast Enabled (unused)

**WCB2 (Dome Plate Board):**
- Serial1: 115200 baud, Broadcast Enabled (Maestro ID2)
- Serial2: 115200 baud, Broadcast Enabled (Maestro passthrough)
- Serial3: 9600 baud, Broadcast Enabled (Uppity Spinner)
- Serial4: 9600 baud, Broadcast Enabled (Servo Controller)
- Serial5: 9600 baud, Broadcast Enabled (unused)

**WCB3 (Dome Board):**
- Serial1: 57600 baud, Broadcast Enabled (Maestro ID3)
- Serial2: 9600 baud, Broadcast Enabled (Marcduino Clone)
- Serial3: 9600 baud, Broadcast Enabled (MP3 Trigger)
- Serial4: 9600 baud, Broadcast Enabled (unused)
- Serial5: 57600 baud, Broadcast Enabled (Servo)

**All Settings Saved:**
All these settings are stored in NVS and will survive reboots and power cycles. Your serial ports are now configured and ready to communicate with your devices."

---

## 5.12 What We've Accomplished

"Let's review what we've done in this chapter:

✓ Configured baud rates for all serial ports on all three boards
✓ Learned how to use command chaining for efficient configuration
✓ Understood broadcast filtering and when to use it
✓ Configured broadcast filtering on the Control Board demo
✓ Tested serial communication with connected devices
✓ Learned troubleshooting techniques for serial issues
✓ Explored Maestro Mode for special cases

**Your WCBs can now:**
- Communicate with devices at the correct baud rates
- Filter broadcasts selectively by port
- Handle different baud rates on different ports
- Maintain configuration through power cycles

The serial ports are configured. Your boards can talk to your devices."

---

## 5.13 Chapter Wrap-Up

"Great work! Your WCB boards now have their serial ports properly configured for your connected devices. You understand baud rates, broadcast filtering, and how to test communication.

In the next chapter, we'll explore command syntax and routing. We'll learn how to:
- Send commands to specific serial ports
- Send commands to specific boards
- Chain multiple commands together
- Use different delimiters
- Route complex command sequences

This is where the WCB's power really shines - flexible command routing across your entire system.

Let's continue with command syntax and routing."

---

## Transition to Chapter 6

[FADE TO CHAPTER 6 TITLE CARD: "Command Syntax & Routing"]

---

## Notes for Recording

**Commands to Demonstrate:**
- `?CONFIG` (to verify settings)
- `?S1115200`, `?S29600`, etc. (baud rate setting)
- `?S40` (disable broadcast)
- `?S41` (enable broadcast)
- Command chaining: `?S1115200^?S29600^?S39600`
- `?DON` (enable debug)
- `?MAESTRO_ENABLE` / `?MAESTRO_DISABLE`
- Direct port commands: `;S4test`
- Broadcast tests

**Visual Aids:**
- Table showing all three boards' serial configurations
- Diagram showing broadcast filtering (port with broadcast disabled)
- Flowchart: "Does this port see broadcast messages?"

**Demonstrations Needed:**
- Show baud rate change taking effect
- Show broadcast filtering preventing message delivery
- Show correct vs incorrect baud rate (garbled vs clean)
- LED indicators flashing during communication

**Timing Breakdown:**
- 5.1 Introduction: 45 seconds
- 5.2 Understanding Serial: 1.5 minutes
- 5.3 Configuration Plan: 1 minute
- 5.4 WCB1 Baud Rates: 2 minutes
- 5.5 WCB2/3 Baud Rates: 1.5 minutes
- 5.6 Broadcast Filtering Explained: 2 minutes
- 5.7 Configuring Filtering: 2 minutes
- 5.8 Testing Communication: 2 minutes
- 5.9 Troubleshooting: 1.5 minutes
- 5.10 Maestro Mode: 1.5 minutes
- 5.11 Summary: 1 minute
- 5.12 Accomplishments: 45 seconds
- 5.13 Wrap-up: 30 seconds

**Total: ~18 minutes** (can be condensed to 10-12 by combining WCB2/3 configuration into fast montage and shortening troubleshooting)