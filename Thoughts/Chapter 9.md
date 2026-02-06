# Chapter 9: Kyber Integration - Script

**Target Duration:** 8-10 minutes

---

## 9.1 Introduction

"Up to this point, we've been controlling the WCB system through the Serial Monitor - typing commands manually. That's great for testing and configuration, but the real power comes when you connect your RC controller.

For most droid builders, that means Kyber.

In this chapter, we'll learn how to:
- Understand what Kyber does and how it fits with the WCB
- Connect Kyber to the WCB
- Configure KYBER_LOCAL vs KYBER_REMOTE modes
- Route Kyber commands through the WCB network
- Set up dual functionality: Maestro protocol + WCB commands
- Troubleshoot Kyber integration issues

Kyber integration transforms your WCB from a configuration tool into a complete RC control system. Let's learn how to connect them."

---

## 9.2 Understanding Kyber and WCB

"Before we start wiring, let's understand what Kyber does and how it works with the WCB.

**What is Kyber?**

Kyber is an RC receiver expansion board created by Dan Kraus. It:
- Connects to your RC receiver (FrSky, Spektrum, etc.)
- Reads PWM signals from RC channels
- Converts joystick movements and button presses into commands
- Outputs two types of data:
  1. **Pololu Maestro protocol** - raw servo control data
  2. **Text commands** - readable commands like `;Cwave` or `TRACK1`

**How Kyber Works with WCB:**

Kyber has two output ports on most versions:
- **Maestro Port:** Outputs raw Maestro protocol (115200 baud for Kyber 2.x, 57600 for older versions)
- **Marcduino Port:** Outputs text commands (9600 baud)

The WCB can:
- Receive both Maestro protocol and text commands from Kyber
- Bridge the Maestro protocol wirelessly to remote WCBs
- Route text commands through the command system
- Expand Kyber's reach beyond a single board

**The Two Kyber Modes:**

The WCB has two Kyber integration modes:
1. **KYBER_LOCAL:** Kyber is physically connected to this WCB
2. **KYBER_REMOTE:** Kyber is on another WCB, this board receives bridged Maestro data

We'll explore both modes in detail."

---

## 9.3 Kyber Version and Baud Rates

"Before connecting Kyber, you need to know which version you have.

**Kyber Versions:**

**Kyber 1.x (Older):**
- Maestro port: 57600 baud
- Marcduino port: 9600 baud
- Common with older Shadow/Stealth controllers

**Kyber 2.x (Current):**
- Maestro port: 115200 baud
- Marcduino port: 9600 baud (typically, but configurable)
- Current standard for most builders

**Why This Matters:**

The WCB serial ports need to match Kyber's baud rates. If they don't match, you'll get garbled data or no communication.

**Check Your Kyber:**

Look at your Kyber documentation or controller setup to determine:
- Which version you have
- What baud rates it's using
- Which output ports are enabled

For this demonstration, I'm using Kyber 2.0 with:
- Maestro port: 115200 baud
- Marcduino port: 9600 baud"

---

## 9.4 Physical Connection - KYBER_LOCAL

"Let's connect Kyber to WCB1 in KYBER_LOCAL mode.

**What is KYBER_LOCAL?**

KYBER_LOCAL means:
- Kyber is physically plugged into THIS WCB
- This WCB receives Kyber's output directly
- This WCB bridges Maestro protocol wirelessly to other boards
- Text commands from Kyber are processed locally

**Our Setup - WCB1 with Kyber 2.0:**

**Kyber Maestro Port → WCB1 Serial2:**
- Kyber TX → WCB1 Serial2 RX
- Baud rate: 115200
- This carries raw Maestro protocol

**Kyber Marcduino Port → WCB1 Serial3:**
- Kyber TX → WCB1 Serial3 RX  
- Baud rate: 9600
- This carries text commands

**Physical Wiring:**
```
Kyber Maestro Port:
  TX → WCB1 Serial2 RX (pin 18 on v1.0 board)
  GND → WCB1 GND

Kyber Marcduino Port:
  TX → WCB1 Serial3 RX (pin 25 on v1.0 board)
  GND → WCB1 GND

Power:
  Kyber gets power from your receiver or separate supply
  WCB1 gets power from USB or separate supply
  Connect grounds between Kyber and WCB1
```

**Important:** These are the RX pins for receiving Kyber's output. We don't need to connect WCB TX pins to Kyber unless you're doing bidirectional communication (which we're not for basic RC control)."

---

## 9.5 Configuring KYBER_LOCAL Mode

"Now that Kyber is physically connected, we need to tell WCB1 it's in KYBER_LOCAL mode.

**Configure Serial Port Baud Rates:**

First, set the correct baud rates for Kyber 2.0:
```
?S2115200
?S39600
```

Verify with `?CONFIG`:
```
Serial2 Baud Rate: 115200
Serial3 Baud Rate: 9600
```

**Enable KYBER_LOCAL Mode:**

```
?KYBER_LOCAL
```

Response:
```
Kyber is Local
```

This tells WCB1:
- Serial1 is for the local Maestro
- Serial2 receives Kyber's Maestro protocol
- Serial3 receives Kyber's text commands (Marcduino port)
- Bridge Maestro protocol from Serial2 to other WCBs via ESP-NOW
- Forward Maestro data to Serial1 (local Maestro)

**Verify Configuration:**

```
?CONFIG
```

Look for:
```
Kyber is Local
Serial2 Baud Rate: 115200, Broadcast Input: Disabled, Broadcast Output: Disabled
Serial3 Baud Rate: 9600, Broadcast Input: Enabled, Broadcast Output: Enabled
```

Notice that Serial2 (Maestro protocol) has broadcasts DISABLED - we don't want raw Maestro protocol data being broadcast as text. It's being bridged separately.

**Reboot:**

```
?REBOOT
```

WCB1 is now configured for KYBER_LOCAL mode!"

---

## 9.6 How KYBER_LOCAL Works

"Let's understand what happens when you move a joystick on your RC transmitter.

**Signal Flow:**

1. **RC Transmitter** → Sends radio signal
2. **RC Receiver** → Receives signal, outputs PWM on channels
3. **Kyber** → Reads PWM, generates two outputs:
   - **Maestro Port:** Raw Maestro protocol bytes
   - **Marcduino Port:** Text commands

4. **WCB1 Serial2** → Receives Maestro protocol from Kyber
5. **WCB1 Serial1** → Forwards Maestro protocol to local Maestro ID1
6. **WCB1 ESP-NOW** → Bridges Maestro protocol wirelessly to other WCBs
7. **WCB3 Serial1** → Receives bridged Maestro protocol (if WCB3 is KYBER_REMOTE)

8. **WCB1 Serial3** → Receives text commands from Kyber
9. **WCB1 Command System** → Processes text commands normally
10. **All Serial Ports** → Text commands broadcast per normal rules

**Example - Joystick Movement:**

You move a joystick:
- Kyber Maestro port outputs: `0xAA 0x01 0x04 0x00 0x70 0x2E`
- WCB1 receives this on Serial2
- WCB1 forwards to Serial1 → Local Maestro moves servo
- WCB1 bridges via ESP-NOW → WCB3 receives it
- WCB3 in KYBER_REMOTE forwards to its Serial1 → Remote Maestro moves servo

Both Maestros respond to the same joystick!

**Example - Button Press:**

You press a button programmed to send `;Cwave`:
- Kyber Marcduino port outputs: `;Cwave`
- WCB1 receives this on Serial3
- WCB1 processes as normal command
- Stored command 'wave' executes
- Servos move, sounds play, whatever 'wave' does

This is the dual functionality of Kyber + WCB!"

---

## 9.7 Configuring KYBER_REMOTE Mode

"Now let's set up WCB3 to receive the bridged Maestro protocol from WCB1.

**What is KYBER_REMOTE?**

KYBER_REMOTE means:
- Kyber is NOT physically connected to this WCB
- This WCB receives bridged Maestro protocol via ESP-NOW from the KYBER_LOCAL board
- This WCB forwards received Maestro data to its local Maestro
- This allows remote Maestros to respond to the same RC joysticks

**Configure WCB3 for KYBER_REMOTE:**

Connect to WCB3 via USB.

**Set Correct Baud Rate for Maestro:**

Our WCB3 has Maestro ID3 at 57600 baud (different from WCB1 and WCB2):
```
?S157600
```

**Enable KYBER_REMOTE Mode:**

```
?KYBER_REMOTE
```

Response:
```
Kyber is Remote
```

This tells WCB3:
- Listen for bridged Maestro protocol via ESP-NOW
- Forward received Maestro data to Serial1 (local Maestro ID3)
- Serial1 broadcasts are disabled (no Maestro protocol as text)

**Verify Configuration:**

```
?CONFIG
```

Look for:
```
Kyber is Remote
Serial1 Baud Rate: 57600
```

**Reboot:**

```
?REBOOT
```

WCB3 is now configured to receive bridged Maestro protocol from WCB1!"

---

## 9.8 Testing Kyber Integration

"Let's test that everything is working.

**Test Setup:**
- WCB1: KYBER_LOCAL with Kyber connected
- WCB3: KYBER_REMOTE receiving bridged data
- WCB2: Not involved in Kyber (no Kyber mode set)

**Test 1: Joystick Control**

Move a joystick on your RC transmitter that's programmed for servo control.

**Expected Results:**
- Maestro ID1 on WCB1 responds (servo moves)
- Maestro ID3 on WCB3 responds (servo moves)
- Both servos move together!

If servos don't move:
- Check baud rates (115200 for WCB1 Serial2, 57600 for WCB3 Serial1)
- Check wiring (Kyber TX to WCB RX)
- Check Kyber configuration (is Maestro port enabled?)
- Enable debug: `?DON` to see data flow

**Test 2: Button Command**

Press a button on your RC transmitter programmed to send a text command (like `;Cwave`).

**Expected Results:**
- WCB1 receives command on Serial3
- Stored command 'wave' executes
- Servos move, sounds play per your stored command
- Command broadcasts to other WCBs per normal broadcast rules

If command doesn't execute:
- Check Serial3 baud rate (9600)
- Check Kyber Marcduino port configuration
- Verify stored command exists: `?CONFIG`
- Enable debug to see what's received

**Test 3: Multi-Board Command**

Press a button programmed to send `;Cdance` (assuming you stored a multi-board sequence).

**Expected Results:**
- Command executes on WCB1
- Commands route to WCB2 and WCB3 as programmed
- Entire choreography plays

This confirms the full integration is working!"

---

## 9.9 Kyber Priority and Serial Port Usage

"When Kyber is enabled, certain serial ports have special purposes.

**KYBER_LOCAL Mode (WCB1):**

**Reserved Ports:**
- Serial1: Local Maestro (receives bridged + forwarded Kyber data)
- Serial2: Kyber Maestro port input (115200 baud, Kyber 2.x)
- Serial3: Kyber Marcduino port input (9600 baud)

**Available Ports:**
- Serial4: Free for other devices
- Serial5: Free for other devices

**What You CAN'T Do:**
- Don't broadcast to Serial1 or Serial2 (Maestro protocol only)
- Don't send random text commands to Serial2 (it expects Maestro protocol)

**What You CAN Do:**
- Broadcast to Serial4 and Serial5
- Send unicast commands to Serial4 and Serial5
- Use Serial3 for Kyber text commands (it broadcasts normally)

**KYBER_REMOTE Mode (WCB3):**

**Reserved Ports:**
- Serial1: Local Maestro (receives bridged Kyber data from WCB1)

**Available Ports:**
- Serial2: Free
- Serial3: Free  
- Serial4: Free
- Serial5: Free

**What You CAN'T Do:**
- Don't broadcast to Serial1 (Maestro protocol only)

**What You CAN Do:**
- Use Serial2-5 normally for other devices
- Broadcast commands to Serial2-5
- Text commands work normally

**Non-Kyber Boards (WCB2):**

All serial ports function normally - no restrictions."

---

## 9.10 Kyber Command Types

"Kyber can send different types of commands through the Marcduino port.

**Direct Commands:**
Simple text commands that execute immediately:
```
;Cwave
;Cnod
TRACK1
:D308
```

These go out Serial3 on WCB1 and are processed normally by the WCB command system.

**Stored Command Triggers:**
Button presses that recall stored commands:
```
;Cscared
;Cdance
;Chappy
```

This is the most common way to use Kyber with WCB - store complex sequences, trigger with simple button presses.

**Chained Commands:**
Kyber can send chained commands:
```
;M115^;T1000,W3;S3TRACK1
```

But this is less common - usually you store these sequences and trigger with `;C` commands.

**Marcduino-Style Commands:**
If you're using Marcduino boards, Kyber sends Marcduino syntax:
```
$85
*RD00
$+
```

These pass through Serial3 and broadcast to Marcduino boards on other WCBs.

**The Key Point:**
Whatever Kyber sends out the Marcduino port, WCB1 receives on Serial3 and processes normally. Configure Kyber to send the commands your system needs!"

---

## 9.11 Expanding Beyond One Maestro with Kyber

"Here's the power of Kyber + WCB: Kyber can only directly control ONE Maestro with the Maestro protocol output. But with WCB bridging, you can control UP TO SEVEN Maestros.

**The Limitation:**
Kyber's Maestro port output goes to ONE Maestro. That Maestro can passthrough servo control to other Maestros (up to 7 total with proper daisy-chaining), but only for servo passthrough.

**The WCB Solution:**

With KYBER_LOCAL and KYBER_REMOTE:
- Kyber's Maestro protocol bridges wirelessly
- Multiple Maestros can receive the SAME joystick commands
- Each Maestro responds independently to the channels it's programmed for

**But There's More:**
You can use stored commands triggered by Kyber buttons to control additional Maestros:

Example - Button programmed to send `;Cdome`:
```
?CSdome,;M315^;M415^;M515
```

This triggers Maestro scripts on WCB3, WCB4, and WCB5 - Maestros that CAN'T receive the raw joystick passthrough, but CAN be triggered by WCB commands!

**The Full Picture:**
- Joystick → Raw Maestro protocol → Maestros 1-2 (via bridging)
- Buttons → WCB commands → ANY Maestro (via command system)

This gives you:
- Direct joystick control where you need it
- Scripted control everywhere else
- Best of both worlds!"

---

## 9.12 Troubleshooting Kyber Integration

"Common issues and solutions:

**Problem: Joystick moves local Maestro but not remote**

**Check:**
- Is WCB3 configured as KYBER_REMOTE?
- Is WCB3 Serial1 baud rate correct?
- Are both WCBs on the same network (MAC octets, password)?

**Solution:**
```
On WCB3:
?KYBER_REMOTE
?S157600  (or whatever your Maestro baud is)
?REBOOT
```

**Problem: Joystick doesn't move any Maestro**

**Check:**
- Is Kyber physically connected?
- Is WCB1 Serial2 baud rate correct (115200 for Kyber 2.x)?
- Is Kyber's Maestro output enabled?
- Is the Maestro device ID set correctly?

**Solution:**
- Check wiring (Kyber TX → WCB RX, common ground)
- Verify baud: `?S2115200`
- Check Kyber configuration
- Test with direct Kyber-to-Maestro connection first

**Problem: Button commands don't work**

**Check:**
- Is WCB1 Serial3 baud rate correct (9600)?
- Is Kyber's Marcduino output enabled?
- Does the stored command exist?

**Solution:**
- Verify baud: `?S39600`
- Check stored commands: `?CONFIG`
- Enable debug: `?DON` to see what WCB receives
- Test by typing command manually first

**Problem: Getting garbled data**

**Check:**
- Baud rate mismatch
- Incorrect Kyber version assumed

**Solution:**
- If you have Kyber 1.x, use: `?S257600` (not 115200)
- Check Kyber documentation for actual baud rates
- Try different baud rates to see what works

**Problem: Maestro responds but erratically**

**Check:**
- Electrical noise
- Ground connection
- Power supply issues

**Solution:**
- Ensure solid ground connection between Kyber and WCB
- Use quality power supplies
- Check for loose connections
- Keep wires short and away from motors"

---

## 9.13 Kyber Configuration Best Practices

"Here are recommendations for setting up Kyber with WCB:

**Baud Rate Configuration:**
- Always use Kyber 2.x if possible (115200 Maestro port)
- Match WCB baud rates exactly to Kyber
- Document which version you're using

**Port Assignment:**
- WCB1 always gets Kyber (it's your command hub)
- Serial1: Local Maestro
- Serial2: Kyber Maestro port
- Serial3: Kyber Marcduino port
- Serial4-5: Other devices

**Command Strategy:**
- Use joysticks for continuous control (servos, drive)
- Use buttons for discrete actions (stored commands)
- Keep stored commands simple and descriptive
- Test commands before programming into Kyber

**Network Configuration:**
- Set KYBER_LOCAL on the WCB with Kyber physically connected
- Set KYBER_REMOTE on WCBs that need joystick passthrough
- Leave other WCBs without Kyber mode (they still get button commands)

**Testing Workflow:**
1. Configure WCB first (baud rates, stored commands)
2. Test stored commands manually
3. Connect Kyber
4. Enable KYBER_LOCAL mode
5. Test joystick (direct Maestro)
6. Enable KYBER_REMOTE on other boards
7. Test bridged Maestro
8. Test button commands last

**Documentation:**
- Label which WCB has Kyber
- Document Kyber version and baud rates
- List which buttons trigger which stored commands
- Keep backup of stored command library"

---

## 9.14 What We've Accomplished

"Let's review what we've learned:

✓ Understanding Kyber and its role with WCB
✓ Kyber versions and baud rates (1.x vs 2.x)
✓ Physical connection to WCB
✓ Configuring KYBER_LOCAL mode
✓ How KYBER_LOCAL works (Maestro bridging + commands)
✓ Configuring KYBER_REMOTE mode
✓ Testing Kyber integration
✓ Understanding serial port priority with Kyber
✓ Different Kyber command types
✓ Expanding beyond one Maestro
✓ Troubleshooting common issues
✓ Best practices for Kyber configuration

**You can now:**
- Connect Kyber to the WCB system
- Configure boards for KYBER_LOCAL and KYBER_REMOTE
- Bridge Maestro protocol wirelessly
- Use joysticks for direct servo control
- Use buttons to trigger stored commands
- Control multiple Maestros from one Kyber
- Troubleshoot and optimize Kyber integration"

---

## 9.15 Chapter Wrap-Up

"Excellent work! You've learned how to integrate Kyber with the WCB system. This is the foundation of RC control - using your transmitter to control your droid wirelessly through the WCB network.

In the next chapter, we'll expand on this with PWM Passthrough and Mapping. We'll learn how to:
- Map individual RC channels to specific outputs
- Route PWM signals to remote boards
- Control servos on any WCB from your RC receiver
- Create custom channel mappings
- Combine PWM mapping with Kyber

PWM mapping gives you even more control - taking individual RC channels and routing them anywhere in your system. Let's learn how to use it."

---

## Transition to Chapter 10

[FADE TO CHAPTER 10 TITLE CARD: "PWM Passthrough & Mapping"]

---

## Notes for Recording

**Commands to Demonstrate:**
- `?S2115200` - Set Kyber Maestro port baud
- `?S39600` - Set Kyber Marcduino port baud
- `?KYBER_LOCAL` - Enable local mode
- `?KYBER_REMOTE` - Enable remote mode
- `?CONFIG` - Verify configuration
- `?DON` - Enable debug for testing

**Physical Demonstrations:**
- Show Kyber connected to WCB1
- Show wiring (Kyber TX to WCB RX)
- Demonstrate joystick control
- Demonstrate button press triggering stored command
- Show synchronized servo movement on WCB1 and WCB3

**Visual Aids:**
- Wiring diagram (Kyber to WCB1)
- Signal flow diagram (RC → Kyber → WCB → Maestros)
- KYBER_LOCAL vs KYBER_REMOTE comparison
- Network topology with Kyber

**Screen Recordings:**
- Configuration commands
- Debug output showing Maestro protocol bridging
- Serial monitor showing button commands received

**Key Points to Emphasize:**
- Kyber version matters (1.x vs 2.x baud rates)
- KYBER_LOCAL = Kyber physically connected here
- KYBER_REMOTE = receiving bridged Maestro from elsewhere
- Dual functionality: Maestro protocol + text commands
- WCB1 always gets Kyber (command hub)

**Timing Breakdown:**
- 9.1 Introduction: 45 seconds
- 9.2 Understanding: 2 minutes
- 9.3 Versions/Baud: 1.5 minutes
- 9.4 Physical Connection: 2 minutes
- 9.5 Configure LOCAL: 2 minutes
- 9.6 How LOCAL Works: 2 minutes
- 9.7 Configure REMOTE: 2 minutes
- 9.8 Testing: 2.5 minutes
- 9.9 Priority/Ports: 2 minutes
- 9.10 Command Types: 1.5 minutes
- 9.11 Expanding Maestros: 2 minutes
- 9.12 Troubleshooting: 2 minutes
- 9.13 Best Practices: 2 minutes
- 9.14 Accomplishments: 45 seconds
- 9.15 Wrap-up: 30 seconds

**Total: ~26 minutes** (can be condensed to 10-12 by faster demonstrations, combining similar sections, and shorter troubleshooting)