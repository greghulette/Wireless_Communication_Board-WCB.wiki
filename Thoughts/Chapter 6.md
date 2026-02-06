# Chapter 6: Command Syntax & Routing - Script

**Target Duration:** 7-9 minutes

---

## 6.1 Introduction

"Now that your boards are configured and your serial ports are set up, it's time to learn the WCB command language. This is where the real power comes in - the ability to route commands exactly where you need them to go.

In this chapter, we'll cover:
- Command structure and syntax
- Routing prefixes - how to target specific ports and boards
- Command chaining - multiple commands in one line
- Delimiters and special characters
- Real-world command examples

By the end of this chapter, you'll be able to send commands anywhere in your system - local ports, remote boards, specific devices, or broadcast to everything."

---

## 6.2 Command Structure Overview

"Every command you send to the WCB has three parts:

**1. Prefix (Optional) - WHERE should this go?**
- No prefix = Broadcast to all ports on all boards
- `;S[port]` = Specific local serial port
- `;W[board]` = Specific remote board (unicast)
- `;M[id]` = Maestro controller with specific ID
- `?` = Local configuration command

**2. Command - WHAT should happen?**
- The actual message or action
- Examples: `T10`, `:D308`, `play_sound_1`

**3. Delimiter (Optional) - Chain multiple commands**
- `^` = Default delimiter (caret/hat character)
- Separates multiple commands in one line

**Examples:**
```
hello                    // Broadcast to all ports, all boards
;S1test                  // Send to WCB1 Serial1 only
;W2hello WCB2            // Send to WCB2 (all ports on WCB2)
;W2;S1test               // Send to WCB2, Serial1 only
?CONFIG                  // Local configuration command
```

Let's break down each part in detail."

---

## 6.3 Broadcast Commands (No Prefix)

"The simplest command is a broadcast - no prefix at all.

**Syntax:** Just type your command
```
hello world
```

**What happens:**
1. The command goes out all local serial ports (that have broadcast output enabled)
2. The command is sent via ESP-NOW to all other WCBs
3. Those WCBs send it out their serial ports (if broadcast output enabled)
4. Every device in the system sees the message

**When to use broadcast:**
- Synchronized actions across all devices
- Emergency stops or alerts
- Status messages that everyone should see
- Sound effects that should play everywhere

**Example:**
Type on WCB1:
```
T10
```

If this is a valid command for your devices (like an MP3 Trigger track number), every device on every board receives it.

**Remember:** Broadcast filtering affects this. Ports with broadcast output disabled won't receive broadcast commands."

---

## 6.4 Serial Port Routing (;S)

"To send a command to a specific serial port on the LOCAL board:

**Syntax:** `;S[port][command]`
- `;S` = Serial port routing prefix
- `[port]` = Port number (1-5)
- `[command]` = Your command

**Examples:**
```
;S1test                  // Send "test" to Serial1
;S2T10                   // Send "T10" to Serial2
;S5:D308                 // Send ":D308" to Serial5
```

**What happens:**
- Command goes ONLY to the specified serial port
- Does NOT broadcast to other ports
- Does NOT broadcast to other WCBs
- Only the device on that specific port sees it

**When to use:**
- Testing individual devices
- Sending device-specific commands
- Isolating communication to one device
- Debugging serial communication

**Example:**
On WCB1, type:
```
;S3T01
```

This sends "T01" to Serial3 (MP3 Trigger). Only the MP3 Trigger sees it. The Maestro, Kyber, Control Board - none of them see this command."

---

## 6.5 Unicast to Remote Board (;W)

"To send a command to a SPECIFIC remote board:

**Syntax:** `;W[board][command]`
- `;W` = Wireless/WCB routing prefix
- `[board]` = Target board number (1-7)
- `[command]` = Your command

**Examples:**
```
;W2hello                 // Send "hello" to WCB2
;W3test                  // Send "test" to WCB3
```

**What happens:**
- Command is sent via ESP-NOW ONLY to the specified board
- Other boards do NOT receive it
- The target board broadcasts it to all its serial ports (if broadcast output enabled)

**When to use:**
- Commands for devices on a specific board
- Reducing unnecessary traffic on other boards
- Board-specific sequences

**Example:**
On WCB1, type:
```
;W2T05
```

This sends "T05" to WCB2 only. WCB2 receives it and broadcasts it to its serial ports. WCB3 never sees this message."

---

## 6.6 Combining Routing - Board and Port

"You can combine board routing and port routing to target a SPECIFIC port on a REMOTE board.

**Syntax:** `;W[board];S[port][command]`
- `;W[board]` = Target board
- `;S[port]` = Target port on that board
- `[command]` = Your command

**Examples:**
```
;W2;S1test               // WCB2, Serial1 only
;W3;S4:D308              // WCB3, Serial4 only
```

**What happens:**
- Command goes via ESP-NOW to specified board
- That board routes it to the specified serial port ONLY
- No broadcast on receiving board

**When to use:**
- Precise targeting of remote devices
- Testing remote ports
- Device-specific commands on remote boards

**Example:**
On WCB1, type:
```
;W2;S5:D308
```

This sends ":D308" to WCB2's Serial5 (custom servo controller). Only that one device on that one board sees it. This is the most precise routing possible."

---
## 6.7 Advanced Routing - Cascading Through Multiple Boards

"Now that you understand the basics of routing, let me show you an advanced technique: routing through multiple boards.

**Cascading Commands:**

Remember from section 6.2 how each WCB strips off its part of the command and forwards the rest? You can use this to route through the network:
```
;W3;W2;S5:D308
```

**What happens:**
1. WCB1 sees `;W3` and sends `;W2;S5:D308` to WCB3 via ESP-NOW
2. WCB3 receives `;W2;S5:D308`, sees `;W2`, and sends `;S5:D308` to WCB2 via ESP-NOW
3. WCB2 receives `;S5:D308` and sends `:D308` to Serial5

**When would you use this?**
- Extending range beyond direct ESP-NOW reach
- Creating specific routing paths in larger networks
- Testing network topology

**Important Limitation - Broadcast Does NOT Cascade:**

This cascading only works with unicast (`;W`) commands. You CANNOT extend a broadcast message through intermediate boards.
```
;W2hello         // This does NOT rebroadcast from WCB2 to other boards
```

When WCB2 receives this, it broadcasts to its own serial ports, but it does NOT forward the broadcast to WCB3 or back to WCB1. Broadcasts are one-hop only.

**Why This Limitation Exists:**
- Prevents infinite broadcast loops
- Reduces network congestion
- Ensures predictable behavior
- Avoids message multiplication across the network

**If you need multi-board coordination:**
Use explicit unicast to each board, or use Maestro broadcast commands (`;M0[script]`) which have built-in intelligence for handling multiple Maestros."

## 6.7 Maestro Commands (;M)

"The WCB has built-in support for Pololu Maestro servo controllers.

**Syntax:** `;M[id][script]`
- `;M` = Maestro command prefix
- `[id]` = Maestro ID number (0-9)
- `[script]` = Script number to trigger (0-255)

**Special ID Numbers:**
- ID 0 = Broadcast to ALL Maestros in the system
- ID 9 = Local board's Maestro only
- ID 1-8 = Specific Maestro by board number

**Examples:**
```
;M05                     // Trigger script 5 on ALL Maestros
;M95                     // Trigger script 5 on local Maestro only
;M15                     // Trigger script 5 on WCB1's Maestro
;M212                    // Trigger script 12 on WCB2's Maestro
```
**ONE NOTE IS TO NOT SPECIFY THE ;Wx when using the MAESTRO Command**
**What happens:**
The WCB sends the proper Pololu protocol bytes to the Maestro:
```
0xAA [device_id] 0x27 [script_number]
```

**When to use:**
- Triggering Maestro servo scripts
- Synchronized servo movements
- Choreographed sequences

**Example:**
On WCB1, type:
```
;M110
```

This triggers script 10 on WCB1's Maestro (ID1). The Maestro executes that script, which might move servos, play sequences, etc.

**Another Example:**
```
;M05
```

This broadcasts to ALL Maestros - ID1, ID2, and ID3 all trigger script 5 simultaneously. Great for synchronized movements!"

---

## 6.8 Local Configuration Commands (?)

"Commands starting with `?` are for configuring the WCB itself.

**Syntax:** `?[command][parameters]`
- `?` = Local function identifier
- `[command]` = Configuration command
- `[parameters]` = Settings or values

**We've already used many of these:**
```
?CONFIG                  // View configuration
?HW24                    // Set hardware version
?WCB2                    // Set board number
?S1115200                // Set baud rate
?SBI40                   // Disable broadcast input
?M2AA                    // Set MAC octet
?REBOOT                  // Reboot board
```

**These commands:**
- Only affect the LOCAL board
- Are NOT broadcast to other boards
- Usually save to NVS (non-volatile storage)
- Often require a reboot to take effect

**When to use:**
- Initial configuration
- Changing settings
- Testing and debugging
- Maintenance

We covered most of these in Chapters 4 and 5, but it's important to understand they're part of the command syntax system."

---

## 6.9 Command Chaining with Delimiters

"The real power of the WCB comes from chaining multiple commands together.

**Default Delimiter:** `^` (caret/hat character)

**Syntax:** `command1^command2^command3`

**Examples:**
```
;S1test^;S2test^;S3test                    // Test three ports sequentially
;M15^;M210^;M315                            // Trigger scripts on three Maestros
;W2hello^;W3goodbye                         // Send to WCB2 and WCB3
?S1115200^?S29600^?REBOOT                  // Configure and reboot
```

**What happens:**
- Commands are processed in order, left to right
- Each command executes as if typed separately
- Very fast - typically milliseconds between commands
- Great for complex sequences

**Practical Example:**
You want to trigger a sound on WCB1, move servos on WCB2, and activate LEDs on WCB3, all with one command:
```
;S5T01^;W2;M210^;W3;S2activate_leds
```

This chains three commands:
1. `;S5T01` - Play sound on local MP3 Trigger
2. `;W2;M210` - Trigger Maestro script 10 on WCB2
3. `;W3;S2activate_leds` - Send LED command to WCB3

One line, three boards, perfectly coordinated.

**Another Example - Configuration:**
Instead of typing multiple commands:
```
?S1115200
?S29600
?S39600
?REBOOT
```

Chain them:
```
?S1115200^?S29600^?S39600^?REBOOT
```

Much faster!"

---

## 6.10 Changing the Delimiter

"Don't like the `^` character? You can change it.

**View Current Delimiter:**
```
?CONFIG
```
Look for: `Delimiter Character: ^`

**Change Delimiter:**
```
?D[new_character]
```

**Example - Change to Pipe:**
```
?D|
```

Now you can chain with `|` instead:
```
;S1test|;S2test|;S3test
```

**Example - Change to Semicolon:**
```
?D;
```

Wait - but `;` is used for routing! You'd need to be careful with this choice.

**Recommended Delimiters:**
- `^` (default, safe, easy to type)
- `|` (pipe, clear visual separator)
- `~` (tilde, unused in most systems)
- `&` (ampersand, common in scripting)

**Avoid:**
- `;` (conflicts with routing)
- `?` (conflicts with config commands)
- `:` (used in some device protocols)
- `,` (used in parameters)

**Change Takes Effect Immediately:**
No reboot needed. The new delimiter works right away and is saved to NVS.

**Important:** If you change the delimiter, ALL your stored commands need to use the new delimiter!"

---

## 6.11 Comments in Command Chains

"You can add comments to command chains using `***` (three asterisks).

**Syntax:** `***comment text`

**Example:**
```
;M15^***wait for servo^;S5T01^***play sound^;M210
```

**What happens:**
- Any command starting with `***` is ignored
- Comments don't execute
- Great for documentation in stored commands
- Helps you remember what complex sequences do

**When to use:**
- Documenting stored commands
- Marking timing points
- Explaining complex sequences
- Debugging (comment out parts of a sequence)

**Example in Stored Command:**
```
?CSmove_sequence,***start sequence^;M15^***wait^;M210^***finish
```

Later when you recall this command, the `***` parts are skipped, but they help you understand what's happening."

---

## 6.12 Real-World Command Examples

"Let's look at practical command examples you might use:

**Example 1 - Emergency Stop:**
```
;M00^;S1STOP^;W2;M00^;W3;M00
```
- Trigger Maestro script 0 (stop) on local Maestro
- Send STOP to Serial1
- Trigger script 0 on WCB2's Maestro
- Trigger script 0 on WCB3's Maestro

**Example 2 - Sound and Servo Sequence:**
```
;S5T01^;M110
```
- Play track 1 on MP3 Trigger (Serial5)
- Trigger Maestro script 10 (servo movement)

**Example 3 - Dome Rotation with Sound:**
```
;S5T05^;W3;M315^;W3;S2dome_lights_on
```
- Play sound locally
- Trigger dome rotation script on WCB3
- Activate dome lights on WCB3

**Example 4 - Multi-Board Choreography:**
```
;S5T10^;M15^;W2;M210^;W3;M315^;W3;S2lights
```
- Play sound track 10 locally
- Trigger body servo script 5
- Trigger dome plate servo script 10 on WCB2
- Trigger dome servo script 15 on WCB3  
- Activate lights on WCB3

**Example 5 - Testing All Boards:**
```
;S1test1^;W2;S1test2^;W3;S1test3
```
- Send "test1" to local Serial1
- Send "test2" to WCB2 Serial1
- Send "test3" to WCB3 Serial1

These examples show how you can coordinate complex actions across your entire system with a single command line."

---

## 6.13 Command Priority and Execution

"Understanding how commands are processed helps you write better sequences.

**Processing Order:**
1. Commands are parsed left to right in a chain
2. Each command executes as quickly as possible
3. Serial commands write to buffers (fast)
4. ESP-NOW sends are asynchronous (fast)
5. No built-in delays between commands

**This means:**
```
;M15^;M210^;M315
```
These three Maestro scripts trigger almost simultaneously - possibly within milliseconds of each other.

**If you need delays between actions:**
That's what Timer Commands are for - we'll cover those in the next chapter.

**Command Length Limits:**
- Maximum command length: ~200 characters
- Longer commands may be truncated
- If you need very long sequences, use stored commands

**Broadcast vs Unicast Priority:**
- Local commands execute first
- Broadcasts are sent to ESP-NOW after local processing
- Remote boards receive and process asynchronously
- Multiple boards executing simultaneously is normal"

---

## 6.14 Common Command Syntax Mistakes

"Here are mistakes people make and how to avoid them:

**Mistake 1: Wrong Delimiter**
```
;S1test;S2test       // WRONG - semicolon is NOT the delimiter
;S1test^;S2test      // CORRECT - caret is the delimiter
```

**Mistake 2: Spaces in Routing Prefix**
```
; S1 test            // WRONG - spaces break parsing
;S1test              // CORRECT - no spaces
```

**Mistake 3: Missing Port Number**
```
;Stest               // WRONG - which port?
;S1test              // CORRECT - port specified
```

**Mistake 4: Wrong Board Number**
```
;W0test              // WRONG - no WCB0 (boards are 1-7)
;W1test              // CORRECT - valid board number
```

**Mistake 5: Chaining Config with Routing**
```
?CONFIG^;S1test      // WRONG - mixing ? and ; commands
;S1test^;S2test      // CORRECT - similar command types
```

**Mistake 6: Forgetting Maestro ID**
```
;M5                  // Is this Maestro ID or script number?
;M15                 // CORRECT - ID=1, Script=5
```

**Best Practices:**
- Test commands individually before chaining
- Use debug mode (`?DON`) to see what's happening
- Keep routing prefixes consistent
- Document complex command chains
- Use stored commands for frequently used sequences"

---

## 6.15 What We've Accomplished

"Let's review what we've learned in this chapter:

✓ Command structure: Prefix + Command + Delimiter
✓ Broadcast commands (no prefix)
✓ Serial port routing (`;S[port]`)
✓ Board unicast (`;W[board]`)
✓ Combined routing (`;W[board];S[port]`)
✓ Maestro commands (`;M[id][script]`)
✓ Configuration commands (`?`)
✓ Command chaining with delimiters
✓ Custom delimiter configuration
✓ Comments in command chains
✓ Real-world examples
✓ Command execution order
✓ Common mistakes to avoid

**You can now:**
- Route commands to any device on any board
- Chain multiple commands together
- Coordinate actions across your entire system
- Configure the command syntax to your preferences
- Build complex sequences with precise control"

---

## 6.16 Chapter Wrap-Up

"Excellent work! You now understand the complete WCB command language. You can send commands anywhere in your system with precision and flexibility.

In the next chapter, we'll take command chaining to the next level with Stored Commands. We'll learn how to:
- Save complex command sequences with custom names
- Recall sequences with simple keywords
- Organize your command library
- Update and manage stored commands
- Use stored commands in your RC controller

Stored commands let you turn complex multi-board choreography into single-word triggers. Let's learn how to use them."

---

## Transition to Chapter 7

[FADE TO CHAPTER 7 TITLE CARD: "Stored Commands"]

---

## Notes for Recording

**Commands to Demonstrate:**
- Broadcast: `hello world`
- Serial routing: `;S1test`, `;S3T01`
- Unicast: `;W2hello`, `;W3test`
- Combined: `;W2;S1test`
- Maestro: `;M15`, `;M210`, `;M05`
- Configuration: `?CONFIG`
- Chaining: `;S1test^;S2test^;S3test`
- Delimiter change: `?D|`
- Comments: `***this is ignored`

**Visual Aids:**
- Command syntax diagram showing prefix + command + delimiter
- Routing flowchart (where does this command go?)
- Chaining visualization showing sequential execution
- Table of all routing prefixes

**Demonstrations Needed:**
- Send same command via broadcast vs unicast (show difference)
- Chain multiple commands and watch them execute
- Show wrong syntax and error messages
- Demonstrate Maestro commands triggering scripts

**Screen Recording:**
- Multiple serial monitors showing commands received on different boards
- Debug output showing command parsing
- LED flashing as commands execute

**Timing Breakdown:**
- 6.1 Introduction: 45 seconds
- 6.2 Structure Overview: 1 minute
- 6.3 Broadcast: 1.5 minutes
- 6.4 Serial Routing: 1.5 minutes
- 6.5 Unicast: 1.5 minutes
- 6.6 Combined Routing: 1.5 minutes
- 6.7 Maestro Commands: 2 minutes
- 6.8 Config Commands: 1 minute
- 6.9 Chaining: 2 minutes
- 6.10 Delimiter: 1.5 minutes
- 6.11 Comments: 1 minute
- 6.12 Examples: 2 minutes
- 6.13 Priority: 1.5 minutes
- 6.14 Mistakes: 2 minutes
- 6.15 Accomplishments: 45 seconds
- 6.16 Wrap-up: 30 seconds

**Total: ~21 minutes** (can be condensed to 9-11 by combining examples, shortening mistake section, and faster demonstrations)