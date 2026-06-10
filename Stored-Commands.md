# Stored Commands

Stored commands allow you to save complex command sequences in the WCB's non-volatile storage (NVS) and recall them instantly with a simple key. This is perfect for animations, routines, and frequently-used command sequences.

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

Stored commands are command sequences saved to NVS (Non-Volatile Storage) with a unique key name. They persist across reboots and sketch uploads, making them perfect for:
- Complex animations
- Multi-step routines
- Frequently-used sequences
- Reducing controller memory usage

### Key Features

- ✅ **Persistent storage** - Survives reboots and firmware updates
- ✅ **Simple recall** - Execute with `;SEQkey` command
- ✅ **2000 character limit** - Per stored command
- ✅ **Unlimited storage** - Limited only by NVS space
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

---

## Command Syntax

### Storing Commands

**Format:**
```
?SEQ,SAVE,key,value
```

**Parameters:**
- `key` = Identifier (A-Z, a-z, 0-9, max 15 characters)
- `value` = Command sequence (any valid WCB commands, max 2000 characters)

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
?SEQ,SAVE,part1,;M11^;T1000^;M12
?SEQ,SAVE,part2,;S1:PS1^;T1000^;S1:PS2
?SEQ,SAVE,full,;SEQpart1^;T2000^;SEQpart2
```

**Recall:**
```
;SEQfull
```

**Result:** Executes part1, waits 2 seconds, executes part2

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

**If command approaches 2000 characters:**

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

**NVS namespace:** `stored_cmds`

**Key-value pairs:**
- Key: Your command name (max 15 chars)
- Value: Your command sequence (max 2000 chars)

**Key list:**
- Stored in `key_list` entry
- Comma-separated list of all keys
- Used for listing and iteration

### Storage Example

```
Namespace: stored_cmds
Keys:
  wave → ";M11"
  test → ";S1Hello^;S2World"
  show → ";M11^;T2000^;M10"
  key_list → "wave,test,show,"
```

### Memory Considerations

**NVS limits:**
- Total NVS: ~4KB available for user data
- Per-key overhead: ~24 bytes
- Practical limit: ~50-100 stored commands

**Character limits:**
- Key name: 15 characters (NVS limitation)
- Value: 2000 characters
- Total stored: Limited by NVS space

### Execution Process

**When `;SEQkey` is received:**

1. **Lookup:** Search NVS for key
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
**Storage write:** ~50ms
**Storage read:** ~10ms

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

**Symptom:** "Failed to store command" or no confirmation

**Solutions:**
- ✅ Check key name is ≤15 characters
- ✅ Verify value is ≤2000 characters
- ✅ NVS may be full: clear old commands with `?SEQ,CLEAR,ALL`
- ✅ Try `?ERASE,NVS` if NVS corrupted
- ✅ Check for special characters in key

### Commands Lost After Reboot

**Symptom:** Stored commands disappear

**Solutions:**
- ✅ Commands should persist — check NVS health
- ✅ Verify "Stored:" confirmation appeared
- ✅ Don't power off during "Storing..." message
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

### Recursive Commands (Use Carefully)

**Looping animation:**
```
?SEQ,SAVE,loop,;M11^;T1000,;M12^;T1000,;SEQloop
```

**Stop with:**
```
?STOP
```

> **⚠️ Warning:** Infinite loops! Always have a stop mechanism.

### Progressive Sequences

**Build up complexity:**
```
?SEQ,SAVE,start,;M11
?SEQ,SAVE,mid,;SEQstart^;T1000,;M12
?SEQ,SAVE,full,;SEQmid^;T1000,;M13
```

### State Machines

**Use keys as states:**
```
?SEQ,SAVE,state1,;M11^;T2000,;SEQstate2
?SEQ,SAVE,state2,;M12^;T2000,;SEQstate3
?SEQ,SAVE,state3,;M13^;T2000,;SEQstate1
```

Trigger: `;SEQstate1` starts the cycle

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
- **[Maestro Control](Maestro-Control)** - Storing Maestro sequences
- **[Stealth Integration](Stealth-Integration)** - Using with Stealth controller

---

**Navigation:** [← Command Reference](Command-Reference) | [Home](Home) | [Timer Commands →](Timer-Commands)
