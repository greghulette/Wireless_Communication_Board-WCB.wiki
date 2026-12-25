# Stored Commands

Stored commands allow you to save complex command sequences in the WCB's flash memory and recall them instantly with a simple key. This is perfect for animations, routines, and frequently-used command sequences.

---

## Table of Contents
- [Overview](#overview)
- [Command Syntax](#command-syntax)
- [Creating Stored Commands](#creating-stored-commands)
- [Managing Stored Commands](#managing-stored-commands)
- [Usage Examples](#usage-examples)
- [Best Practices](#best-practices)
- [Technical Details](#technical-details)
- [Troubleshooting](#troubleshooting)
- [Legacy Commands](#legacy-commands)

---

## Overview

### What Are Stored Commands?

Stored commands are command sequences saved in the board's flash with a unique key name. They persist across reboots and firmware updates, making them perfect for:
- Complex animations
- Multi-step routines
- Frequently-used sequences
- Reducing controller memory usage

### Key Features

- ✅ **Persistent storage** - Survives reboots and firmware updates
- ✅ **Simple recall** - Execute with `;SEQkey` command
- ✅ **Up to 3,999 characters** - Per stored command, on every board — ESP32 and ESP32-S3 alike (firmware 7.1+)
- ✅ **32 KB sequence store** - Room for hundreds of sequences, kept apart from the board's settings (firmware 7.0+)
- ✅ **120 KB and 1,000 sequences** - On a board with 8 MB of flash: [the 8 MB store](#the-8-mb-store) (firmware 7.2.1+)
- ✅ **Comment support** - Document your sequences with `***`
- ✅ **Chainable** - Stored commands can call other stored commands

### Use Cases

**Animation Sequences:**
```
?SEQ,SAVE,wave,;M11^;T2000^;M12^;T1000^;M10
```

**Multi-Board Choreography:**
```
?SEQ,SAVE,show,;W1;S1:PS1^;W2;S1:PS2^;W3;S1:PS3
```

**Controller Integration:**
- Store complex sequences on WCB
- Controller sends simple `;SEQkey` commands
- Reduces controller code complexity

> **💡 Rather lay it out on a timeline?** The [Config Tool](Config-Tool)'s **[Sequence Builder](Sequence-Builder)** builds a sequence from a library of droid devices, placed to the millisecond, and writes the `;T` delays for you.

---

## Command Syntax

### Storing Commands

**Format:**
```
?SEQ,SAVE,key,value
```

**Parameters:**
- `key` = Identifier (A-Z, a-z, 0-9, max 15 characters)
- `value` = Command sequence (any valid WCB commands, max 3,999 characters)

**Examples:**
```
?SEQ,SAVE,test,;M11
?SEQ,SAVE,wave,;M11^;T2000^;M12
?SEQ,SAVE,show,;W1;S1:PS1^;W2;S1:PS2
```

### Recalling Commands

**Format:**
```
;SEQkey
```

**Example:**
```
;SEQtest
;SEQwave
;SEQshow
```

### Managing Commands

| Command | Description |
|---------|-------------|
| `?SEQ,SAVE,key,value` | Store a named command sequence |
| `;SEQkey` | Recall and execute stored command |
| `?SEQ,LIST` | List all stored sequences and their contents |
| `?SEQ,CLEAR,key` | Erase a specific stored command |
| `?SEQ,CLEAR,ALL` | Clear all stored commands |

> 💡 `?CONFIG` also shows all stored commands as part of the full configuration listing.

> 💡 `?NVS` includes a `Sequences:` line showing how many sequences the board holds and how much of its store they use (32 KB, or 120 KB on [the 8 MB store](#the-8-mb-store)).

---

## Creating Stored Commands

### Simple Command

**Store:**
```
?SEQ,SAVE,wave,;M11
```

**Recall:**
```
;SEQwave
```

**Result:** Triggers Maestro 1 sequence 1

---

### Chained Commands

**Store:**
```
?SEQ,SAVE,sequence,;S1:PS1^;S2:PS2^;S3:PS3
```

**Recall:**
```
;SEQsequence
```

**Result:** Sends `:PS1` to Serial1, `:PS2` to Serial2, `:PS3` to Serial3

---

### Timer-Based Sequences

**Store:**
```
?SEQ,SAVE,animation,;S1:PS1^;T1000,;S1:PS2^;T1000,;S1:PS3
```

**Recall:**
```
;SEQanimation
```

**Result:** Three-frame animation with 1-second intervals

---

### Multi-Board Commands

**Store:**
```
?SEQ,SAVE,dome_wave,;W1;M11^;T2000^;W1;M10
```

**Recall:**
```
;SEQdome_wave
```

**Result:** Remote WCB1 executes wave, waits 2 seconds, returns to neutral

---

### Commands with Comments

**Store:**
```
?SEQ,SAVE,show,;M11^***Wave start^;T2000^;S4:SH1^***Sound^;M10^***Home
```

**View:**
```
?SEQ,LIST
```

**Shows:**
```
Key: 'show' -> Value: ';M11^***Wave start^;T2000^;S4:SH1^***Sound^;M10^***Home'
```

**Recall:**
```
;SEQshow
```

**Result:** Comments (`***`) are ignored during execution, only commands run

---

### Nested Stored Commands

**Store parent:**
```
?SEQ,SAVE,part1,;M11^;M21
?SEQ,SAVE,part2,;S1:PS1^;S2:PS1
?SEQ,SAVE,full,;SEQpart1^;T2000^;SEQpart2
```

**Recall:**
```
;SEQfull
```

**Result:** Executes part1, waits 2 seconds, executes part2

**Rules for nesting:**
- **Up to 8 levels deep.** A deeper call is refused: `Sequence nesting deeper than 8 — refusing to expand '<key>'.`
- **A sequence may call the same sub-sequence as often as it likes** — `;SEQblink^;T500^;SEQblink^;T500^;SEQblink` runs `blink` three times.
- **A sequence can never call itself**, directly or through others (`A` → `B` → `A`), even across a `;T` delay. The sequence runs once; the call to itself is refused:
  ```
  Sequence 'loop' recalls itself (directly or in a loop) — refusing to expand it again. Break the cycle in the stored sequence.
  ```
- **Keep the timing in the outer sequence.** Only one timed chain runs at a time, so a called sequence that contains its own `;T` replaces the caller's remaining timed steps, and the console says so: `⚠️ Timer sequence replaced mid-run — N remaining group(s) of the previous sequence dropped (nested timer sequences aren't supported).` In the example above, `part1` and `part2` have no `;T` of their own.

### Conditional Sequences (IF)

A sequence can gate a command on a **variable** with `IF`, so the same trigger
behaves differently depending on a flag you set:

```
?SEQ,SAVE,EnableDome,;V,domeanims,1          // set a flag
?SEQ,SAVE,DisableDome,;V,domeanims,0         // clear it
?SEQ,SAVE,march,IF,domeanims=1^;M1,23        // runs only when flag is 1
?SEQ,SAVE,marchDelayed,IF,domeanims=1^;T500^;M1,23  // if flag: wait, then run
```

`IF` gates the next command; operators `= != < > <= >=`, combine with
`,AND,`/`,OR,`. The condition is evaluated each time the sequence is recalled.
See **[Variables & Conditional Execution](Variables-and-Conditionals)** for the
full guide.

---

## Managing Stored Commands

### Viewing Stored Commands

**List stored commands:**
```
?SEQ,LIST
```

**Output shows:**
```
--- Stored Commands ---
Key: 'wave' -> Value: ';M11'
Key: 'test' -> Value: ';S1Hello^;S2World'
Key: 'show' -> Value: ';M11^;T2000^;M10'
--- End of Stored Commands ---
```

> 💡 **In the [Config Tool](Config-Tool#stored-sequences)** the Stored Sequences table shows a page at a time (5/10/25/50/All), with a filter on name or contents and how much of the board's store its sequences use. Each row has a timing strip of when its commands fire; click it, or **TIMELINE**, to open the sequence in the [Sequence Builder](Sequence-Builder).

---

### Erasing Commands

**Erase specific command:**
```
?SEQ,CLEAR,wave
```

**Result:**
```
Deleted stored command key: 'wave'
```

**Erase all commands:**
```
?SEQ,CLEAR,ALL
```

---

### Updating Commands

**To update, just store with the same key:**
```
?SEQ,SAVE,wave,;M11                    // Original
?SEQ,SAVE,wave,;M11^;T1000^;M10       // Updated - replaces original
```

---

## Usage Examples

### Example 1: Simple Maestro Wave

**Store:**
```
?SEQ,SAVE,wave,;M11
```

**Use in controller:**
```
;SEQwave
```

**Benefit:** Controller doesn't need to know Maestro command syntax

---

### Example 2: Multi-Step Animation

**Store:**
```
?SEQ,SAVE,anim,;S1:PS1^;T500,;S1:PS2^;T500,;S1:PS3^;T500,;S1:PS4
```

**Use:**
```
;SEQanim
```

**Benefit:** Complex 4-frame animation stored once, recalled easily

---

### Example 3: Synchronized Multi-Board

**Store on all boards:**
```
?SEQ,SAVE,sync,;W1;M11^;W2;M11^;W3;M11
```

**Trigger from any board:**
```
;SEQsync
```

**Result:** All Maestros execute sequence 1 simultaneously

---

### Example 4: Stealth Controller Integration

**Store on WCB:**
```
?SEQ,SAVE,dome_wave,;W1;M11
?SEQ,SAVE,body_wave,;W2;M11
?SEQ,SAVE,scream,;W1;M12^;W2;M12
```

**In Stealth config.txt:**
```
b=3,5,1
b=4,5,2
b=5,5,3
a=;SEQdome_wave
a=;SEQbody_wave
a=;SEQscream
```

**Result:** Buttons 3, 4, 5 trigger WCB stored commands

---

### Example 5: Complex Show Routine

**Store:**
```
?SEQ,SAVE,show,;M11^***Wave^;T2000,;S4<SH1,M1>^***Sound^;T500,;S1:PS1^***Panel^;T2000,;M10^***Home
```

**Use:**
```
;SEQshow
```

**Timeline:**
1. Maestro wave
2. Wait 2 seconds
3. Play sound
4. Wait 0.5 seconds
5. Panel animation
6. Wait 2 seconds
7. Return home

---

### Example 6: Emergency Routines

**Store safe position:**
```
?SEQ,SAVE,safe,;M00^;W1;M00^;W2;M00^;W3;M00
```

**Store emergency stop:**
```
?SEQ,SAVE,emergency,;SEQsafe^?STOP
```

**Use:**
```
;SEQemergency
```

**Result:** All Maestros to neutral, stop all timers

---

### Example 7: Startup Sequence

**Store:**
```
?SEQ,SAVE,startup,;T2000,;M01^;T1000,;S2:A001^;T500,;S1:PH
```

**Use at power-on:**
```
;SEQstartup
```

**Result:** Automated startup with delays

---

### Example 8: Testing Suite

**Store test commands:**
```
?SEQ,SAVE,test1,;S1Test1
?SEQ,SAVE,test2,;S2Test2
?SEQ,SAVE,test3,;S3Test3
?SEQ,SAVE,testall,;SEQtest1^;T500,;SEQtest2^;T500,;SEQtest3
```

**Run full test:**
```
;SEQtestall
```

---

## Best Practices

### Naming Conventions

**Good key names:**
- ✅ `wave` - Simple, descriptive
- ✅ `dome_open` - Underscore for readability
- ✅ `seq1` - Short, numbered
- ✅ `emergency` - Clear purpose

**Bad key names:**
- ❌ `my sequence` - No spaces allowed
- ❌ `super-long-description-that-exceeds-fifteen-chars` - Too long
- ❌ `x` - Not descriptive

### Command Organization

**1. Group by function:**
```
?SEQ,SAVE,panel1,;M11
?SEQ,SAVE,panel2,;M12
?SEQ,SAVE,panel3,;M13
```

**2. Use consistent numbering:**
```
?SEQ,SAVE,wave1,;M11
?SEQ,SAVE,wave2,;M12
?SEQ,SAVE,wave3,;M13
```

**3. Document with comments:**
```
?SEQ,SAVE,show,;M11^***Wave^;T2000^***Wait^;M10^***Home
```

**4. Create building blocks:**
```
?SEQ,SAVE,open,;M11
?SEQ,SAVE,close,;M10
?SEQ,SAVE,full,;SEQopen^;T3000^;SEQclose
```

### Documentation

**Keep a list:**
```
Keys stored on WCB1:
- wave: Maestro wave sequence
- scream: Maestro scream + sound
- safe: Return all to neutral
- startup: Power-on sequence
```

**Backup commands:**
```
?BACKUP
```

Run `?BACKUP` and save the output — it includes all stored commands in a single restorable string.

### Testing

**1. Test before storing:**
```
;M11^;T2000^;M10  // Test directly first
```

**2. Store after verification:**
```
?SEQ,SAVE,test,;M11^;T2000^;M10
```

**3. Test stored command:**
```
;SEQtest
```

**4. Update if needed:**
```
?SEQ,SAVE,test,;M11^;T3000^;M10  // Longer delay
```

### Character Limit Management

**If a command approaches 3,999 characters:**

**Option 1: Split into nested commands:**
```
?SEQ,SAVE,part1,;M11^;T1000^;M12^;T1000^;M13
?SEQ,SAVE,part2,;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3
?SEQ,SAVE,full,;SEQpart1^;T2000^;SEQpart2
```

**Option 2: Remove comments:**
```
Before: ?SEQ,SAVE,test,;M11^***Wave^;T1000^***Wait^;M10^***Home
After:  ?SEQ,SAVE,test,;M11^;T1000^;M10
```

**Option 3: Optimize delays:**
```
Before: ?SEQ,SAVE,test,;T1000^;T1000^;T1000
After:  ?SEQ,SAVE,test,;T3000
```

---

## Technical Details

### Storage Architecture

**Firmware 7.0 and later keep sequences in a store of their own** — a small file system in the board's flash (the `spiffs` partition of the `min_spiffs` layout), separate from the settings storage (NVS). Each sequence is one `key,value` line, in the order it was first saved; saving an existing key replaces it in place.

| Limit | Value |
|-------|-------|
| Key name | 15 characters |
| Value | 3,999 characters, on every board |
| Whole store | 32 KB (32,768 bytes) — each sequence takes its key, its value and 2 bytes. On [the 8 MB store](#the-8-mb-store): 120 KB (122,880 bytes) and at most 1,000 sequences |

**A long sequence saves on a classic ESP32 too** (HW 1.0 and 2.x), even one hosting its [WiFi](WiFi) access point: the board saves it straight from the command line into the store. On firmware before 7.1 a save took several times its length in memory, so a classic ESP32 could run out of memory saving more than about 2,400 characters:
```
Out of memory: could not copy a 2784-character value (largest free block 692 bytes). Not stored.
```
Update such a board to save longer sequences. The [Sequence Builder](Sequence-Builder) warns about a sequence over about 2,400 characters only for a board on that older firmware.

A save that would pass a limit is refused, and nothing changes:
```
Sequence key 'super_long_name1' is 16 characters — the limit is 15. Not stored.
Failed to store sequence 'show' (it is 4120 characters - the limit is 3999). Not stored.
Failed to store sequence 'show' (the sequence store is full - see ?NVS). Not stored.
```

The board reports the store at every boot:
```
[SEQ] 26 stored sequence(s) in the sequence store (3412 of 32768 bytes)
```

> **📝 Firmware 6.2.1 and earlier** kept sequences in the settings storage (NVS namespace `stored_cmds`), shared with every other setting — about 50 typical sequences fitted, and a long one could fail to save.

### The 8 MB store

**A board with 8 MB of flash or more can keep 120 KB of sequences, up to 1,000 of them** (firmware 7.2.1 and later). Until 7.2 every board used the `min_spiffs` partition layout, which ends at 4 MB, so the store had 128 KB of flash and a 32 KB cap. The 8 MB layout keeps every partition where it was and adds `wcbfs`, a 4 MB partition above it for the store. Settings (NVS) and the firmware slots don't move.

**How a board gets it:** one USB update from the Config Tool's **Update FW** (or Intellex, which uses it). The Config Tool measures the board's flash; on 8 MB or more it sees the old layout and writes the new layout, its bootloader and the firmware once:
```
⚠ Partition table mismatch — performing one-time full update to migrate to the new layout (settings preserved)
```
Settings are kept. At its first boot the board sets up the new store and moves its sequences in, reading each one back before it removes the old copy:
```
[SEQ] Setting up the large sequence store on wcbfs (first use)...
[SEQ] Moved 26 sequence(s) (3412 bytes) from the 128 KB store into wcbfs.
```

**These keep the 32 KB store:** a board with 4 MB of flash, an [OTA](OTA-Updates) update (it writes only the firmware), and a build from the Arduino IDE. Do one USB **Update FW** to move a board.

**Which store a board has** is on its `?VERSION` and in its boot report:
```
Sequence store: 122880 bytes, 1000 sequences (partition wcbfs)     // the 8 MB store
Sequence store: 32768 bytes (partition spiffs)                     // the 32 KB store
[SEQ] 26 stored sequence(s) in the sequence store (3412 of 122880 bytes, at most 1000 sequences, on wcbfs)
```
The Config Tool's Stored Sequences pager counts against the board's store. The whole store comes through a [relay](Management-Relay) in one config pull when the relay is current (a WCB on 7.1 or later, or WCB_Client 1.20.0 or later).

> **⚠️ Going back to 7.1:** 7.1 can't see the 8 MB store, so a board downgraded to it shows only the sequences saved since. They come back when the board is updated again, merged with anything saved meanwhile (a sequence saved on 7.1 replaces one of the same name). A `?SEQ,CLEAR,ALL` or factory reset made on 7.1 clears the 8 MB store too when the board comes back; deleting a single sequence there doesn't carry over. Take a `?BACKUP` before downgrading.

### Upgrading from 6.2.1

**Your sequences move into the new store on their own** the first time a board boots 7.0. Each one is read back from the new store before it is removed from the old one:
```
[SEQ] Moved 26 sequence(s) from the settings store into the sequence store.
```

> **⚠️ Going back to 6.2.1:** 6.2.1 can't read the sequence store, and the sequences have left the settings storage, so a board downgraded to 6.2.1 shows **no stored sequences**. Take a `?BACKUP` before downgrading and paste it back afterwards.

### What Keeps and What Clears Them

| Action | Sequences |
|--------|-----------|
| Reboot, firmware update (USB **Update FW** or [OTA](OTA-Updates)) | Kept |
| The first USB **Update FW** to 7.2.1 or later on a board with 8 MB of flash | Kept — moved into [the 8 MB store](#the-8-mb-store) |
| `?SEQ,CLEAR,ALL` | Cleared |
| `?ERASE,NVS`, or the Config Tool's **Factory Reset** | Cleared — a factory reset takes the sequences with the settings |
| A full flash erase | Cleared |

If the sequence store can't be opened at boot, the board keeps its sequences in the settings storage for that boot and says so (`[SEQ] Stored sequences are kept in the settings store this boot: …`); they move back into the store at the next boot that can open it.

### Execution Process

**When `;SEQkey` is received:**

1. **Lookup:** Search the sequence store for key
2. **Load:** Retrieve command string
3. **Parse:** Check if timer command
4. **Execute:**
   - If timer command: `parseCommandGroups()`
   - Else: `parseCommandsAndEnqueue()`
5. **Queue:** Commands enter normal command queue
6. **Process:** Execute like any other command

### Performance

**Lookup time:** <10ms typical
**Execution:** Same as direct command

> **📝 A sequence runs whole or not at all.** If the command queue has no room for every command in a sequence, none of it runs: `Sequence 'show' has 60 commands and the command queue has room for 40 — not run. Split it with ;T, or into smaller sequences.`

---

## Troubleshooting

### Command Not Found

**Symptom:** "No command stored under key: 'xxx'"

**Solutions:**
- ✅ Check key name spelling
- ✅ Keys are case-sensitive: `Wave` ≠ `wave`
- ✅ List all keys: `?SEQ,LIST`
- ✅ Verify command was stored: look for confirmation message
- ✅ Check if accidentally erased

### Command Not Executing

**Symptom:** Recall command accepted but nothing happens

**Solutions:**
- ✅ Enable debug: `?DEBUG,ON`
- ✅ Check command syntax in stored value
- ✅ Test command directly (not stored)
- ✅ Verify target devices are connected
- ✅ Check for timer command syntax

### Storage Failed

**Symptom:** "Failed to store sequence" or no confirmation

**Solutions:**
- ✅ Check key name is ≤15 characters
- ✅ Verify value is ≤3,999 characters
- ✅ `Out of memory: could not copy a … value` on a sequence over about 2,400 characters: the board is a classic ESP32 on firmware before 7.1 — update it (see [Storage Architecture](#storage-architecture))
- ✅ The sequence store may be full: check the `Sequences:` line of `?NVS`, and clear sequences you no longer use with `?SEQ,CLEAR,key`. A board with 8 MB of flash gets 120 KB with one USB **Update FW** ([the 8 MB store](#the-8-mb-store))
- ✅ Try `?ERASE,NVS` if storage is corrupted (this erases everything — `?BACKUP` first)
- ✅ Check for special characters in key

### Commands Lost After Reboot

**Symptom:** Stored commands disappear

**Solutions:**
- ✅ Commands should persist — check the `Sequences:` line of `?NVS`
- ✅ Verify "Stored:" confirmation appeared
- ✅ Don't power off during "Storing..." message
- ✅ Downgraded to 6.2.1? It can't read the 7.0 sequence store — see [Upgrading from 6.2.1](#upgrading-from-621)
- ✅ Check for flash corruption
- ✅ Try storing again with different key

### Can't Update Command

**Symptom:** Storing same key doesn't update

**Solutions:**
- ✅ Clear first: `?SEQ,CLEAR,key`
- ✅ Then store new: `?SEQ,SAVE,key,newvalue`
- ✅ Or just store — should auto-update
- ✅ Verify update with `?SEQ,LIST`

### Key Name Rejected

**Symptom:** "Key or value cannot be empty" or similar

**Solutions:**
- ✅ Key must be 1-15 characters
- ✅ No spaces in key names
- ✅ Use only A-Z, a-z, 0-9, underscore
- ✅ Format must be: `?SEQ,SAVE,key,value`
- ✅ Comma required between key and value

---

## Advanced Techniques

### Conditional Execution

**Different actions based on state:**
```
?SEQ,SAVE,action1,;M11^;S1:PS1
?SEQ,SAVE,action2,;M12^;S1:PS2
```

Controller decides which to call based on state.

### Repeating a Sequence

**A sequence that calls itself is refused** (firmware 6.2.1 and later), directly or through a ring of others, even across a `;T` delay (see [Nested Stored Commands](#nested-stored-commands)). Firmware before 6.2.1 let a sequence re-trigger itself endlessly; that pattern no longer runs.

**To repeat a sequence on a schedule, or until a variable says to stop,** use `;R` (firmware 7.2.1 and later): `;Rwave,1000,3` runs `wave` now and twice more a second apart. See **[Repeating Sequences](Repeating-Sequences)**.

**On older firmware, to repeat an animation,** call it several times from one sequence:
```
?SEQ,SAVE,wave,;M11
?SEQ,SAVE,wave3,;SEQwave^;T1000^;SEQwave^;T1000^;SEQwave
```

…or have your controller trigger it again each time you want it.

### Progressive Sequences

**Build up complexity:**
```
?SEQ,SAVE,start,;M11
?SEQ,SAVE,mid,;SEQstart^;M12
?SEQ,SAVE,full,;SEQmid^;T1000^;M13
```

Keep the `;T` delays in the outermost sequence — see the timing rule under [Nested Stored Commands](#nested-stored-commands).

---

## Legacy Commands

These commands from earlier firmware versions still work but the new format above is preferred going forward.

| Legacy | New Format | Notes |
|--------|-----------|-------|
| `?CSkey,value` | `?SEQ,SAVE,key,value` | e.g. `?CSwave,;M11` |
| `;Ckey` | `;SEQkey` | e.g. `;Cwave` |
| `?CEkey` | `?SEQ,CLEAR,key` | e.g. `?CEwave` |
| `?CCLEAR` | `?SEQ,CLEAR,ALL` | |

---

## Related Topics

- **[Command Reference](Command-Reference)** - All storage commands
- **[Timer Commands](Timer-Commands)** - Using timers in stored commands
- **[Sequence Builder](Sequence-Builder)** - Building a stored sequence on a timeline in the Config Tool
- **[Maestro Control](Maestro-Control)** - Storing Maestro sequences
- **[Stealth Integration](Stealth-Integration)** - Using with Stealth controller

---

**Navigation:** [← Command Reference](Command-Reference) | [Home](Home) | [Timer Commands →](Timer-Commands)
