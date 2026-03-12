# Chapter 4: Hardware Version and Board Configuration - Script

**Target Duration:** 8-10 minutes

---

## 4.1 Introduction

"Now that we have the firmware uploaded, it's time to configure your WCB boards. Right now, each board is in factory-default state - it doesn't know what hardware version it is, it doesn't have a board number, and it can't communicate wirelessly yet.

In this chapter, we'll configure the essential settings that every WCB needs:
- Hardware version - so the board knows which pins to use
- Board number - each WCB needs a unique identifier
- MAC addresses - for ESP-NOW networking
- ESP-NOW password - to secure your wireless network

These four settings are the foundation. Once these are configured, your boards will be ready for wireless communication."

---

## 4.2 Understanding the Configuration System

"Before we start typing commands, let me explain how WCB configuration works.

**Serial Command Interface:**
All configuration is done through serial commands. You type commands in the Serial Monitor, and the WCB responds. No recompiling code, no editing files - just text commands.

**Non-Volatile Storage:**
When you configure a setting, it's stored in the ESP32's NVS - Non-Volatile Storage. This means your settings survive power cycles and reboots. Set it once, and it stays set.

**Configuration Commands vs Operational Commands:**
There are two types of commands:
- **Local Function Identifier commands** start with `?` - these configure the WCB itself
- **Command Character commands** start with `;` - these control devices and send messages

Today we're focusing on configuration commands - the ones that start with `?`."

---

## 4.3 Checking Current Configuration

"Let's start by seeing what the current configuration looks like.

**Step 1: Open Serial Monitor**

Make sure your WCB is connected via USB and the Serial Monitor is open at 115200 baud.

**Step 2: View Configuration**

Type this command and press Enter:
```
?CONFIG
```

[SHOW SERIAL MONITOR WITH COMMAND]

You'll see a complete dump of the current configuration. On a fresh board, it looks something like this:

```
----------- Configuration Info ------------

Hostname: Wireless Communication Board 1 (W1)
HW Version: SET YOUR HARDWARE VERSION BEFORE PROCEEDING!!
Software Version 5.5_XXXXXX
--------------- Serial Settings ----------------------
Serial1 Baud Rate: 9600,  Broadcast: Enabled
Serial2 Baud Rate: 9600,  Broadcast: Enabled
Serial3 Baud Rate: 9600,  Broadcast: Enabled
Serial4 Baud Rate: 9600,  Broadcast: Enabled
Serial5 Baud Rate: 9600,  Broadcast: Enabled
--------------- ESPNOW Settings ----------------------
ESP-NOW Password: change_me_or_risk_takeover
ESP-NOW (STA) MAC Address: XX:XX:XX:XX:XX:XX
--------------- ESP Command Settings ----------------------
Delimiter Character: ^
Local Function Identifier: ?
Command Character: ;
--- End of Configuration Info ---
```

[SHOW OUTPUT]

Notice several things:
- Hardware Version says to set it before proceeding
- All serial pins are set to 5 (placeholder values)
- Default password is still set
- Everything else has default values

Let's fix this."

---

## 4.4 Setting Hardware Version

"The first thing we must configure is the hardware version. This tells the WCB which pins to use for serial ports and the status LED.

**Step 1: Determine Your Hardware Version**

Check your board:
- **Version 1.0:** LilyGo T7 V1.5 ESP32 board
- **Version 2.1:** Custom PCB, first revision (has bootstrap pin issue on Serial 5)
- **Version 2.3:** Custom PCB, second revision (has GND to 5V short issue)
- **Version 2.4:** Custom PCB, current production version
- **Version 3.2:** DIY-friendly design

For this demonstration:
- WCB1 is version 1.0
- WCB2 is version 2.4
- WCB3 is version 3.2

**Step 2: Set the Hardware Version**

The command format is: `?HW` followed by the version code:
- Version 1.0: `?HW1`
- Version 2.1: `?HW21`
- Version 2.3: `?HW23`
- Version 2.4: `?HW24`
- Version 3.2: `?HW32`

For WCB1 (version 1.0), I'll type:
```
?HW1
```

[SHOW SERIAL MONITOR]

The board responds:
```
Saved HW Ver: 1.0 to NVS.  Reboot to take effect!
```

**Step 3: Reboot the Board**

The hardware version change requires a reboot. You can:
- Press the physical RESET button on the board
- Unplug and replug USB
- Use the reboot command: `?REBOOT`

I'll use the command:
```
?REBOOT
```

The board responds:
```
Rebooting in 2 seconds
```

Then you'll see the boot messages again, and now the hardware version is correct.

**Step 4: Verify the Change**

After reboot, type `?CONFIG` again and look at the output:

```
HW Version: 1.0
...

[SHOW CORRECTED OUTPUT]

Perfect! Now the pins are correct for a version 1.0 board. The pin numbers will be different for version 2.x and 3.x boards, but the firmware handles that automatically."

---

## 4.5 Setting Board Number

"Each WCB in your system needs a unique board number from 1 to 7. This is how you address specific boards for unicast communication.

**Step 1: Decide Your Numbering Scheme**

For this project:
- WCB1 = Board Number 1 (Body board)
- WCB2 = Board Number 2 (Dome Plate board)
- WCB3 = Board Number 3 (Dome board)

Your numbering can be whatever makes sense for your project. WCB1 should always be connected to your main controller (i.e. Stealth, Kyber, Shadow, ).  It's not really a requirement for any of the systems except Kyber.  The Kyber does need to be plugged into WCB.  BUt I'll touch more on that later.  

**Step 2: Set the Board Number**

The command format is: `?WCB` followed by the number (1-7)

For WCB1:
```
?WCB1
```

[SHOW SERIAL MONITOR]

The board responds:
```
Changed WCB Number to: 1
Please reboot to take effect
```

**Step 3: Reboot**

```
?REBOOT
```

**Step 4: Verify**

After reboot, type `?CONFIG`:

```
Hostname: Wireless Communication Board 1 (W1)
```

Good! The board now identifies itself as WCB1.

```

Its hardware version and board number are configured."

---

## 4.6 Understanding MAC Addresses and ESP-NOW

"Before we configure the MAC addresses, let me explain how ESP-NOW networking works on the WCB.

**MAC Address Structure:**

Every network device has a MAC address - a unique identifier. The WCB uses custom MAC addresses for ESP-NOW that follow this pattern:

```
02 : XX : YY : 00 : 00 : ZZ
```

- **02:** Always fixed (locally administered address)
- **XX:** Second octet - same for all boards in your network 
- **YY:** Third octet - same for all boards in your network
- **00:00:** Always fixed
- **ZZ:** Board number (01, 02, 03, etc.)

**Example:**
If you set octets to `02:AA:BB:00:00:XX`, then:
- WCB1 = `02:AA:BB:00:00:01`
- WCB2 = `02:AA:BB:00:00:02`
- WCB3 = `02:AA:BB:00:00:03`

**Broadcast Address:**

For broadcast messages, the WCB uses:
```
FF : XX : YY : FF : FF : FF
```
Where XX and YY match your configured octets.

**Why This Matters:**

The second and third octets define your network. Only boards with matching octets can communicate. This creates isolated networks - perfect if you're at a convention with multiple droids, or if you want multiple independent WCB networks.

**Default Values:**

The firmware defaults are:
- Second octet: 0x00
- Third octet: 0x00

This means default MAC addresses are:
- WCB1 = `02:00:00:00:00:01`
- WCB2 = `02:00:00:00:00:02`
- etc.

For a WCB system that will never be near another droid you can leave these at default. But I recommend changing them to make your network unique if you want to be around other droids, which most of us do."

---

## 4.7 Configuring MAC Address Octets

"Let's set custom MAC address octets for our network.  The valid characters for each digit range from 0-9 and A-F.  So A2 is a valid octect.  Please do not use FF since this has a special deisgnation.  

**Step 1: Choose Your Octets**

Pick two hex values (00-FF) that will be unique to your system. For this demo, I'll use:
- Second octet: `0xAA`
- Third octet: `0xBB`

You can pick anything. Some people use their initials converted to hex, or random values, or sequential values like `0x01` and `0x02`.

**Step 2: Set Second Octet**

The command format is: `?M2` followed by the two-digit hex value (without 0x)

```
?M2AA
```

[SHOW SERIAL MONITOR]

Response:
```
Updated the 2nd Octet to 0xAA
```

**Step 3: Set Third Octet**

```
?M3BB
```

Response:
```
Updated the 3rd Octet to 0xBB
```

**Step 4: Reboot**

```
?REBOOT
```

**Step 5: Verify**

After reboot, check `?CONFIG`:

```
ESP-NOW (STA) MAC Address: 02:AA:BB:00:00:01
```

Perfect! This board now has MAC address `02:AA:BB:00:00:01`.

**Important:** You must use the same octets (AA and BB in this example) on ALL boards in your network. If the octets don't match, the boards can't communicate.


---

## 4.8 Setting ESP-NOW Password

"The final critical configuration is the ESP-NOW password. This password encrypts the message headers to prevent unauthorized boards from joining your network.

**Step 1: Understand the Password**

The default password is: `change_me_or_risk_takeover`

This default is obvious and insecure. Anyone could add a board to your network with this password. You should change it to something unique.

**Password Requirements:**
- 1-39 characters long
- Case sensitive
- Can include numbers and some special characters

**Step 2: Choose Your Password**

For this demo, I'll use: `mydroid2024network`

Pick something unique to your project. Some ideas:
- Your droid's name + year
- A phrase related to your project
- Random characters (but make sure you can remember/type it!)
- Your Astromech Username

**Step 3: Set the Password**

The command format is: `?EPASS` followed by your password

```
?EPASSmydroid2024network
```

[SHOW SERIAL MONITOR]

Response:
```
ESP-NOW Password updated to: mydroid2024network
```

No reboot needed for this one - it takes effect immediately.

**Step 4: Verify**

```
?CONFIG
```

Output shows:
```
ESP-NOW Password: mydroid2024network
```

---

## 4.9 Setting System Quantity

"There's one more setting that's needed to be configure: the WCB quantity. This tells each board how many boards are in your complete system.

**Step 1: Determine Total Quantity**

Count all WCB boards in your system:
- Our demo system: 3 boards

**Step 2: Set the Quantity**

The command format is: `?WCBQ` followed by the number (1-7)

```
?WCBQ3
```

[SHOW SERIAL MONITOR]

Response:
```
Saved new WCB Quantities to: 3.  Please reboot to take effect
```

**Step 3: Reboot**

```
?REBOOT
```

**Step 4: Verify**

After reboot, `?CONFIG` shows:
```
Number of WCBs in the system: 3
```

**Why This Matters:**

The quantity setting affects how the boards set up their peer tables for ESP-NOW. It's critical for functionality as you can not send a message to WCB3 if you only have 2 set as your quantity.



---

Let's configure WCB 2 and WCB3.  

Instead of typing all the commands out each time, it's easier to chain them together and copy and paste one line.

For all the commands we entered above, we could have put them on line whth each command separated by the carrot "^" character in between them like this:

?HW1^?WCB1^?WCBQ3^?M2AA^?M3BB^?EPASSmydroid2024network^?REBOOT

If we did it this way, we can copy that line into WCB2s serial monitor, change the HW version and WCB ID and now we have configured the WCB2 with a single press of the enter key.  Lets go through and do this for WCB2 and 3.  

This is called Chaining commands.  We will talk more about this later.  

## 4.10 Verification - Complete Configuration Check

"Now let's verify all three boards are configured correctly.

**For each board, connect via USB and type `?CONFIG`**

**WCB1 Should Show:**
```
Hostname: Wireless Communication Board 1 (W1)
HW Version: 1.0
Software Version 5.5_XXXXXX
Number of WCBs in the system: 3
[... other pins specific to v1.0 ...]
ESP-NOW Password: mydroid2024network
ESP-NOW (STA) MAC Address: 02:AA:BB:00:00:01
```

**WCB2 Should Show:**
```
Hostname: Wireless Communication Board 2 (W2)
HW Version: 2.4
Number of WCBs in the system: 3
ESP-NOW Password: mydroid2024network
ESP-NOW (STA) MAC Address: 02:AA:BB:00:00:02
```

**WCB3 Should Show:**
```
Hostname: Wireless Communication Board 3 (W3)
HW Version: 3.2
Number of WCBs in the system: 3
ESP-NOW Password: mydroid2024network
ESP-NOW (STA) MAC Address: 02:AA:BB:00:00:03
```

[SHOW ALL THREE OUTPUTS]

Critical things to verify:
- ✓ Each board has correct hardware version
- ✓ Each board has unique board number (1, 2, 3)
- ✓ All boards have matching MAC octets (AA:BB)
- ✓ All boards have matching passwords
- ✓ All boards show quantity = 3

If everything matches, you're ready to test wireless communication!"

---

## 4.11 Testing Wireless Communication

"Let's test that the boards can communicate wirelessly.

**Setup:**
- Open up the serial monitor on each WCB and issue the command

?DON

This enables basic debugging on the WCB


**Test 1: Broadcast Message**

On WCB1, type:
```
hello from WCB1
```

[SHOW SERIAL MONITOR]

This is a broadcast message (no routing prefix). You should see on WCB1:
```
Broadcasted via ESP-NOW: hello from WCB1
ESP-NOW message sent successfully!
```

**What Just Happened:**

WCB1 sent your message wirelessly to WCB2 and WCB3. 

**Test 2: Check LED Indicators**

Watch the status LEDs on all boards:
- Version 2.4 and 3.2 boards: NeoPixel will briefly flash green when receiving ESP-NOW
- Version 1.0 boards: Green LED will flash

Send another message from WCB1 and watch the LEDs on the other boards flash.

**Test 3: Unicast to Specific Board**

On WCB1, type:
```
;W2test message to WCB2
```

This sends a unicast message directly to WCB2. The syntax is:
- `;W` = unicast command
- `2` = target board number
- `test message to WCB2` = the message

You should see:
```
Sending Unicast ESP-NOW message to WCB2: test message to WCB2
ESP-NOW message sent successfully!
```

Only WCB2 received this message. WCB3 did not. ON WCB2, the message 'test' was sent out all the serial ports because a serial port was not identified.  

**Test 4: Verify Round-Trip**

To really verify bidirectional communication, we need to send a command from WCB2:

From WCB2, type:
```
;W1hello from WCB2
```

This sends a message to WCB1.

**Success Criteria:**

✓ Messages sent from WCB1 show "message sent successfully"
✓ LEDs flash on receiving boards
✓ No error messages about failed sends
✓ You can send to specific boards with unicast
✓ Broadcast reaches all boards

If all these work, your wireless network is operational!"

---

## 4.12 Troubleshooting Configuration Issues

"If things aren't working, here are common issues:

**Problem: Can't send messages wirelessly / "ESP-NOW send failed"**

Check:
- Do all boards have matching MAC octets? (Check `?CONFIG` on each)
- Do all boards have matching passwords? (Check `?CONFIG` on each)
- Are all boards powered on?
- Are boards too far apart? (ESP-NOW works up to ~100 feet indoors)

Fix:
- Verify MAC octets with `?CONFIG` on each board
- Reenter MAC octets if needed: `?M2XX`, `?M3YY`, `?REBOOT`
- Verify password matches on all boards
- Move boards closer together

**Problem: Wrong pins / devices not responding on serial ports**

Check:
- Is hardware version correct? (`?CONFIG` shows HW Version)

Fix:
- Set correct hardware version: `?HW1` or `?HW24` or `?HW32`
- Reboot: `?REBOOT`

**Problem: Configuration doesn't save / returns to defaults**

Check:
- Are you rebooting after configuration changes?
- Is NVS corrupted?

Fix:
- Always reboot after major config changes
- If NVS is corrupted, do a factory reset: `?WCB_ERASE` (WARNING: erases ALL settings)

**Problem: Boards respond but with long delays**

Check:
- Are you at a convention or area with lots of WiFi/Bluetooth interference?

Fix:
- ESP-NOW is resilient but can be affected by extreme interference
- Try changing MAC octets to a different network
- Move away from WiFi routers if possible"

---

## 4.13 What We've Accomplished

"Let's review what we've configured in this chapter:

**For each board:**
✓ Set hardware version (1.0, 2.4, or 3.2)
✓ Assigned unique board number (1, 2, 3)
✓ Configured MAC address octets (AA:BB)
✓ Set ESP-NOW password (mydroid2024network)
✓ Set system quantity (3 boards)
✓ Verified configuration with `?CONFIG`
✓ Tested wireless communication

**Your boards can now:**
- Communicate wirelessly with each other
- Send unicast messages to specific boards
- Send broadcast messages to all boards
- Maintain their configuration through power cycles

This is the foundation. Everything else we do builds on these core settings."

---

## 4.14 Chapter Wrap-Up

"Excellent work! You now have three WCB boards that are configured and communicating wirelessly. This is the hardest part - getting the foundation right.

In the next chapter, we'll configure the serial ports. We'll set the correct baud rates for each device, configure broadcast filtering, and test serial communication. This is where your boards start talking to your Maestros, MP3 Triggers, and other devices.

Let's continue with serial port configuration."

---

## Transition to Chapter 5

[FADE TO CHAPTER 5 TITLE CARD: "Serial Port Configuration"]

---

## Notes for Recording

**Commands to Demonstrate:**
- `?CONFIG` (multiple times)
- `?HW1`, `?HW24`, `?HW32`
- `?REBOOT`
- `?WCB1`, `?WCB2`, `?WCB3`
- `?M2AA`, `?M3BB`
- `?EPASSmydroid2024network`
- `?WCBQ3`
- Broadcast test: `hello from WCB1`
- Unicast test: `;W2test message`

**Multiple Serial Monitors:**
- Consider using multiple computers or multiple serial monitor instances to show messages being received
- Or use LED flashing as visual confirmation

**Visual Aids:**
- MAC address structure diagram
- Network topology showing the three boards
- Before/After configuration comparison

**Things to Emphasize:**
- ALL boards must have matching MAC octets
- ALL boards must have matching passwords
- Board numbers must be unique (1-7)
- Always reboot after major configuration changes

**Timing Breakdown:**
- 4.1 Introduction: 45 seconds
- 4.2 Configuration System: 1 minute
- 4.3 Current Config Check: 1 minute
- 4.4 Hardware Version: 2 minutes
- 4.5 Board Number: 1.5 minutes
- 4.6 MAC Address Explanation: 2 minutes
- 4.7 MAC Configuration: 2 minutes
- 4.8 Password: 1.5 minutes
- 4.9 Quantity: 1 minute
- 4.10 Verification: 1.5 minutes
- 4.11 Testing: 2 minutes
- 4.12 Troubleshooting: 1.5 minutes
- 4.13 Accomplishments: 30 seconds
- 4.14 Wrap-up: 30 seconds

**Total: ~18 minutes** (can be condensed to 10-12 by doing three boards faster, showing one in detail and others in fast-forward)