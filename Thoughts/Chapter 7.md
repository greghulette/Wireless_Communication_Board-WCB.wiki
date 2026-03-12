# Chapter 7: Stored Commands - Script (REVISED)

**Target Duration:** 8-10 minutes

---

## 7.1 Introduction

"We've learned how to chain commands together to create complex sequences. But what if you have a sequence you use all the time? Typing `;W3;S3TRACK01^;M115^;M210^;M315` every single time gets old fast.

That's where Stored Commands come in.

In this chapter, we'll learn how to:
- Save command sequences with custom names
- Recall sequences with simple keywords
- List and view all your stored commands
- Update and delete stored commands
- Organize your command library
- Use stored commands from your RC controller

Stored commands turn complex multi-board choreography into single-word triggers. Let's learn how to use them."

---

## 7.2 Understanding Stored Commands

"Stored commands are like bookmarks for command sequences.

**What They Are:**
A stored command is a name-value pair saved in the WCB's NVS (non-volatile storage):
- **Name:** A simple keyword you choose (like 'wave' or 'scream')
- **Value:** The full command sequence to execute

**Why Use Them:**
Instead of typing:
```
;W3;S3TRACK10^;M115^;M210^;M315
```

You store it as 'dance' and just type:
```
;Cdance
```

**Key Benefits:**
- Shorter commands
- Easier to remember
- Consistent execution
- Can be updated without changing your RC controller programming
- Perfect for RC integration

**Storage Limits:**
- Commands are stored in NVS on each board
- Each board maintains its own library of stored commands
- Maximum storage depends on command length and complexity
- Typical systems can store dozens of commands per board

**Important:** Stored commands are LOCAL to each board. If you want WCB2 to have a stored command, you need to program it on WCB2."

---

## 7.3 Storing Your First Command

"Let's create a simple stored command on WCB1.

**Command Format:**
```
?CS[name],[command_sequence]
```
- `?CS` = Command Store
- `[name]` = Your keyword (no spaces)
- `,` = Comma separator
- `[command_sequence]` = The full command to store

**Example 1 - Simple Servo Command:**

Let's store a command to trigger our servo controller on WCB2:
```
?CSservo,;W2;S5:D308
``` 

Response:
```
Stored: Key='servo', Value=';W2;S5:D308'
```

Now, to trigger that servo, just type:
```
;Cservo
```

The WCB looks up 'servo', finds `;W2;S5:D308`, and executes it.

**Example 2 - Multi-Board Sequence:**

Let's store a complex sequence that triggers sound via Marcduino and moves servos on three boards:
```
?CSdance,;W3;S3TRACK10^;M115^;M210^;M315
```

Response:
```
Stored: Key='dance', Value=';W3;S3TRACK10^;M115^;M210^;M315'
```

Now execute it:
```
;Cdance
```

All four commands execute:
- Sound command sent to WCB3's Marcduino (Serial3)
- Maestro script 15 triggers on WCB1
- Maestro script 10 triggers on WCB2
- Maestro script 15 triggers on WCB3

**Naming Best Practices:**
- Use descriptive names: 'wave', 'scream', 'happy'
- Keep names short for RC use: 'w1', 's1', 'd1'
- No spaces in names
- Case sensitive (but I recommend lowercase for consistency)
- Avoid special characters"

---

## 7.4 Recalling Stored Commands

"There are two ways to recall a stored command:

**Method 1 - Direct Recall (Most Common):**
```
;C[name]
```

Example:
```
;Cservo
```

This looks up 'servo' and executes the stored command.

**Method 2 - As Part of a Chain:**

You can use stored commands inside command chains:
```
;Cdance^;S1test^;Cwave
```

This executes:
1. The stored 'dance' command
2. `;S1test` directly
3. The stored 'wave' command

**Recall from Any Source:**

Stored commands can be recalled from:
- USB Serial Monitor (what we're doing now)
- Serial ports (from your devices)
- ESP-NOW messages from other WCBs
- RC controllers (through Kyber or other interfaces)

**Example from Another Board:**

On WCB2, type:
```
;W1;Cdance
```

This tells WCB1 to execute its stored 'dance' command. WCB2 doesn't need to know what 'dance' does - it's stored on WCB1."

---

## 7.5 Listing Stored Commands

"To see all your stored commands:

**Command:**
```
?CONFIG
```

Scroll down to the stored commands section, or use the dedicated list command if you have many commands.

The output shows:
```
--- Stored Commands ---
Key: 'servo' -> Value: ';W2;S5:D308'
Key: 'dance' -> Value: ';W3;S3TRACK10^;M115^;M210^;M315'
Key: 'wave' -> Value: ';M120'
--- End of Stored Commands ---
```

**Why List Commands:**
- Remember what you've stored
- Verify command syntax
- Document your system
- Share configurations with other builders
- Debug issues

**Organizing Your Library:**

As you build up commands, consider a naming scheme:
- **Sounds:** `s1`, `s2`, `s3` (or `scream`, `happy`, `sad`)
- **Movements:** `m1`, `m2`, `m3` (or `wave`, `nod`, `spin`)
- **Sequences:** `seq1`, `seq2` (or `dance`, `show`, `scared`)
- **Tests:** `test1`, `test2`, `test3`

Pick a system that works for your RC controller and stick with it."

---

## 7.6 Updating Stored Commands

"What if you want to change a stored command?

**Just Store It Again:**

To update, use the same name with new content:
```
?CSdance,;W3;S3TRACK11^;M116^;M211^;M316
```

Response:
```
Stored: Key='dance', Value=';W3;S3TRACK11^;M116^;M211^;M316'
```

The old 'dance' command is replaced with the new one.

**Why Update Instead of Delete:**
- Faster than delete + create
- Maintains your naming scheme
- Perfect for iterating on sequences
- RC controller doesn't need reprogramming

**Example Workflow:**

1. Create initial command:
```
?CSwave,;M120
```

2. Test it:
```
;Cwave
```

3. Not quite right? Update it to add sound:
```
?CSwave,;M120^;W3;S3TRACK02
```

4. Test again:
```
;Cwave
```

Much better! Now it moves servos AND plays a sound via Marcduino.

This iterative workflow is how you perfect your sequences without constantly updating your RC controller."

---

## 7.7 Deleting Stored Commands

"To remove a stored command:

**Command Format:**
```
?CE[name]
```
- `?CE` = Erase Command
- `[name]` = The command name to delete

**Example:**
```
?CEtest1
```

Response:
```
Deleted stored command key: 'test1'
```

The command is permanently removed from NVS.

**When to Delete:**
- Cleaning up test commands
- Removing unused sequences
- Making room for new commands
- Reorganizing your library

**Warning:** Deletion is permanent. If you might want the command later, consider updating it to a placeholder instead of deleting.

**Clearing All Commands:**

To delete ALL stored commands on a board:
```
?CCLEAR
```

Response:
```
All stored commands cleared
```

**Use with caution!** This erases your entire command library. Only use this when:
- Starting fresh
- Clearing a board for a different project
- Troubleshooting storage issues"

---

## 7.8 Using Comments in Stored Commands

"You can add comments to command chains using `***` (three asterisks).

**Syntax:** `***comment text`

**Example:**
```
;M15^***wait for servo^;S5TRACK1^***play sound^;M210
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
**Example with Comments:**
```
?CSsequence1,***start^;M115^***servo move^;W3;S3TRACK05^***sound^;M210^***remote servo
```

When recalled, the `***` parts are ignored, but they help you remember what each part does.

**Viewing Commands with Comments:**

When you list stored commands:
```
Key: 'sequence1' -> Value: '***start^;M115^***servo move^;W3;S3TRACK05^***sound^;M210^***remote servo'
```

You can see your documentation right there.

**Best Practice:**

Add comments when:
- Storing complex sequences
- Using timing commands (next chapter)
- Creating sequences others will use
- Documenting multi-board choreography
- Marking synchronization points"

---

## 7.9 Multi-Board Stored Commands

"Here's an important concept: Stored commands are LOCAL to each board.

**Scenario:**

You have a 'dance' command stored on WCB1:
```
WCB1: ?CSdance,;W3;S3TRACK10^;M115
```

If you try to recall it from WCB2:
```
WCB2: ;W1;Cdance
```

This works! WCB1 receives `;Cdance` and executes its local 'dance' command.

**But this won't work:**
```
WCB2: ;Cdance
```

WCB2 doesn't have a 'dance' command stored - only WCB1 does.

**Strategy 1 - Board-Specific Commands:**

Store different commands on each board:
- WCB1 (body): 'wave', 'nod', 'lean'
- WCB2 (dome plate): 'spin', 'tilt'
- WCB3 (dome): 'rotate', 'periscope'

Call them via unicast:
```
;W1;Cwave^;W2;Cspin^;W3;Crotate
```

**Strategy 2 - Duplicate Commands:**

Store the same command on multiple boards for redundancy or convenience. Useful when any board might initiate the sequence.

**Strategy 3 - Master Command Board:**

Designate WCB1 as your "command master" and store all sequences there. Other boards send unicast to WCB1 to trigger sequences:
```
;W1;Cdance
;W1;Cwave
;W1;Cscared
```

This is my preferred approach - one source of truth for all sequences."

---

## 7.10 Stored Commands with RC Controllers

"Stored commands are designed for RC controller integration. Here's how it works:

**The Problem Without Stored Commands:**

Your RC controller (Kyber, Shadow, Stealth, etc.) sends simple text commands. To trigger a complex sequence, you'd need to program:
```
;W3;S3TRACK10^;M115^;M210^;M315
```

...into your RC controller. If you change the sequence, you need to reprogram the controller.

**The Solution With Stored Commands:**

1. Store the sequence on WCB1:
```
?CSdance,;W3;S3TRACK10^;M115^;M210^;M315
```

2. Program your RC controller to send:
```
;Cdance
```

Now if you change the sequence, just update the stored command - no need to touch the RC controller.

**Example RC Setup:**

Let's say you're using a Kyber. You program buttons to send:
- Button 1: `;Cwave`
- Button 2: `;Cnod`
- Button 3: `;Cdance`
- Button 4: `;Cscared`

On WCB1, you store:
```
?CSwave,;M110^;W3;S3TRACK01
?CSnod,;M111
?CSdance,;W3;S3TRACK10^;M115^;M210
?CSscared,;M120^;W3;S3TRACK15^;W3;S2panic
```

Button press → Simple command → Complex sequence executes.

**Updating Sequences:**

Let's say 'scared' needs to be scarier. Just update WCB1:
```
?CSscared,;M120^;M121^;W3;S3TRACK15^;W3;S3TRACK16^;W3;S2panic^;W2;S3alarm
```

Press the button - new sequence! No RC controller reprogramming needed."

---

## 7.11 Practical Stored Command Examples

"Let's look at real-world examples:

**Example 1 - Sound Effects via Marcduino:**
```
?CShappy,;W3;S3TRACK01
?CSsad,;W3;S3TRACK02
?CSscream,;W3;S3TRACK03
?CSlaughing,;W3;S3TRACK04
```

Simple names for sounds, easy to remember. All routed through Marcduino on WCB3.

**Example 2 - Body Movements:**
```
?CSwave,;M110^;W3;S3TRACK01
?CSnod,;M111
?CSlean_left,;M112
?CSlean_right,;M113
```

**Example 3 - Dome Movements:**
```
?CSdome_left,;M310
?CSdome_right,;M311
?CSdome_spin,;M312^;W3;S3TRACK05
```

**Example 4 - Choreographed Sequence:**
```
?CSdance,***sound^;W3;S3TRACK10^***body^;M115^***pause^;M210^***dome^;M315
```

**Example 5 - Emergency Stop:**
```
?CSstop,;M00^;W3;S3TRACKSTOP
```

All Maestros to script 0 (stop), plus stop command to Marcduino.

**Example 6 - System Test:**
```
?CStest_all,;S1test^;W2;S1test^;W3;S1test^;W3;S3TRACK01
```

Tests Serial1 on all boards, plays a sound via Marcduino.

**Example 7 - Scared Reaction:**
```
?CSscared,;M120^;M121^;W3;S3TRACK15^;W2;S3alarm^;M320^;W3;S2panic
```

Multiple servos on WCB1 and WCB3, sound via Marcduino, alarm on WCB2, panic message on WCB3."

---

## 7.12 Advanced: Nested Stored Commands

"Can you store a command that calls another stored command? Yes!

**Example:**

Store individual actions:
```
?CSmove_body,;M115
?CSmove_dome,;M315
?CSplay_sound,;W3;S3TRACK10
```

Store a sequence that uses them:
```
?CSfull_dance,;Cmove_body^;Cmove_dome^;Cplay_sound
```

Recall 'full_dance':
```
;Cfull_dance
```

The WCB expands it:
1. `;Cmove_body` → Looks up and executes `;M115`
2. `;Cmove_dome` → Looks up and executes `;M315`
3. `;Cplay_sound` → Looks up and executes `;W3;S3TRACK10`

**Benefits:**
- Modular command design
- Reusable building blocks
- Easier updates (change 'move_body' once, affects all sequences using it)
- Clearer organization

**Caution:**
- Don't nest too deeply (2-3 levels max)
- Can be harder to debug
- Each level of nesting adds processing time
- Simple is usually better"

---

## 7.13 Troubleshooting Stored Commands

"Common issues and solutions:

**Problem: Command not found**
```
;Cdance
No command stored under key: 'dance'
```

**Solution:**
- Check spelling (case sensitive!)
- List commands with `?CONFIG`
- Make sure you're on the right board
- Store the command if it doesn't exist

**Problem: Command doesn't do what you expect**

**Solution:**
- List the command to see its value
- Test the command sequence directly first
- Use debug mode (`?DON`) to see execution
- Update the command with corrected sequence

**Problem: Storage full / can't save new commands**

**Solution:**
- Delete unused commands with `?CE[name]`
- Clear all commands with `?CCLEAR`
- Simplify complex commands
- Use shorter command names

**Problem: Stored command works locally but not via RC**

**Solution:**
- Verify RC is sending `;C[name]` correctly
- Check baud rates on RC connection port
- Enable debug to see what's being received
- Test by typing the command manually first

**Problem: Updated command but still executes old version**

**Solution:**
- Verify update was saved (check with `?CONFIG`)
- Commands are stored immediately, no reboot needed
- Make sure you updated the correct board"

---

## 7.14 Backing Up Your Commands

"Stored commands are valuable - document them!

**Method 1 - Manual Documentation:**

List all commands with `?CONFIG` and copy them to a text file:
```
# WCB1 Stored Commands
?CSwave,;M110^;W3;S3TRACK01
?CSnod,;M111
?CSdance,;W3;S3TRACK10^;M115^;M210
```

Save this file. If you need to reprogram a board, just paste these commands in.

**Method 2 - Screenshot:**

Take screenshots of the stored commands section from `?CONFIG`.

**Method 3 - Video Documentation:**

Record a video of yourself listing all commands on each board.

**When to Backup:**
- After creating a complex command library
- Before making major changes
- After perfecting sequences for an event
- Periodically (monthly for active development)

**Restoring from Backup:**

If you clear a board or need to set up a new board, just paste in your stored command lines one by one."

---

## 7.15 What We've Accomplished

"Let's review what we've learned:

✓ Understanding stored commands (name-value pairs)
✓ Storing commands with `?CS[name],[command]`
✓ Recalling commands with `;C[name]`
✓ Listing commands with `?CONFIG`
✓ Updating commands (store again with same name)
✓ Deleting commands with `?CE[name]`
✓ Clearing all commands with `?CCLEAR`
✓ Using comments in stored commands
✓ Multi-board command strategies
✓ RC controller integration
✓ Practical examples with proper Maestro syntax
✓ Sound routing through Marcduino
✓ Nested stored commands
✓ Troubleshooting
✓ Backing up your command library

**You can now:**
- Create a library of reusable command sequences
- Update sequences without reprogramming your RC
- Organize complex choreography
- Build modular, maintainable command systems
- Integrate seamlessly with RC controllers
- Route sounds properly through Marcduino"

---

## 7.16 Chapter Wrap-Up

"Excellent work! You've learned how to create and manage a library of stored commands. This is a game-changer for RC integration and complex sequence management.

In the next chapter, we'll add timing control with Timer Commands. We'll learn how to:
- Add delays between commands
- Create timed sequences
- Synchronize actions with specific timing
- Build time-based choreography
- Stop and control timer sequences

Timer commands take your choreography from 'fast' to 'perfect' by giving you precise control over when things happen. Let's learn how to use them."

---

## Transition to Chapter 8

[FADE TO CHAPTER 8 TITLE CARD: "Timer Commands & Sequencing"]

---

## Notes for Recording

**Commands to Demonstrate:**
- `?CS[name],[command]` - Store command
- `;C[name]` - Recall command
- `?CONFIG` - List commands
- `?CE[name]` - Delete command
- `?CCLEAR` - Clear all commands
- Multiple examples of storing and recalling
- Chain with stored commands: `;Cdance^;Cwave`

**Key Corrections Highlighted:**
- Maestro commands use ID-based routing (`;M115` not `;W1;M115`)
- Sound commands routed to WCB3 Serial3 via Marcduino (`;W3;S3TRACK01`)
- First example uses realistic servo controller command

**Visual Aids:**
- Diagram showing name → command mapping
- Storage location (NVS) visualization
- RC controller button → stored command flow
- Multi-board stored command strategy diagram
- Marcduino sound routing diagram

**Demonstrations Needed:**
- Store a simple command and recall it
- Store a complex multi-board command and recall it
- Update a command and show the new behavior
- List all stored commands
- Delete a command
- Use stored command from another board via unicast
- Show RC controller triggering stored commands

**Screen Recordings:**
- Multiple serial monitors showing stored command execution
- Debug output showing command lookup and execution
- Command library being built up step by step

**Timing Breakdown:**
- 7.1 Introduction: 45 seconds
- 7.2 Understanding: 1.5 minutes
- 7.3 Storing First Command: 2 minutes
- 7.4 Recalling: 1.5 minutes
- 7.5 Listing: 1 minute
- 7.6 Updating: 1.5 minutes
- 7.7 Deleting: 1.5 minutes
- 7.8 Comments: 1 minute
- 7.9 Multi-Board: 2 minutes
- 7.10 RC Integration: 2 minutes
- 7.11 Examples: 2 minutes
- 7.12 Nested Commands: 1.5 minutes
- 7.13 Troubleshooting: 1.5 minutes
- 7.14 Backup: 1 minute
- 7.15 Accomplishments: 45 seconds
- 7.16 Wrap-up: 30 seconds

**Total: ~22 minutes** (can be condensed to 10-12 by combining examples, faster demonstrations, and shorter troubleshooting)