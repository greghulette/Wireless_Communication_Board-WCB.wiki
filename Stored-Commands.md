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
- ✅ **Simple recall** - Execute with `;Ckey` command
- ✅ **200 character limit** - Per stored command
- ✅ **Unlimited storage** - Limited only by NVS space
- ✅ **Comment support** - Document your sequences with `***`
- ✅ **Chainable** - Stored commands can call other stored commands

### Use Cases

**Animation Sequences:**
```
?CSwave,;M11^;T2000^;M12^;T1000^;M10
```

**Multi-Board Choreography:**
```
?CSshow,;W1;S1:PS1^;W2;S1:PS2^;W3;S1:PS3
```

**Controller Integration:**
- Store complex sequences on WCB
- Controller sends simple `;Ckey` commands
- Reduces controller code complexity

---

## Command Syntax

### Storing Commands

**Format:**
```
?CSkey,value
```

**Parameters:**
- `key` = Identifier (A-Z, a-z, 0-9, max 15 characters)
- `value` = Command sequence (any valid WCB commands, max 200 characters)

**Examples:**
```
?CStest,;M11
?CSwave,;M11^;T2000^;M12
?CSshow,;W1;S1:PS1^;W2;S1:PS2
```

### Recalling Commands

**Format:**
```
;Ckey
```

**Example:**
```
;Ctest
;Cwave
;Cshow
```

### Managing Commands

| Command | Description |
|---------|-------------|
| `?CSkey,value` | Store command |
| `;Ckey` | Recall command |
| `?CEkey` | Erase specific command |
| `?CCLEAR` | Clear all stored commands |
| `?CONFIG` | List all stored commands |

---

## Creating Stored Commands

### Simple Command

**Store:**
```
?CSwave,;M11
```

**Recall:**
```
;Cwave
```

**Result:** Triggers Maestro 1 sequence 1

---

### Chained Commands

**Store:**
```
?CSsequence,;S1:PS1^;S2:PS2^;S3:PS3
```

**Recall:**
```
;Csequence
```

**Result:** Sends `:PS1` to Serial1, `:PS2` to Serial2, `:PS3` to Serial3

---

### Timer-Based Sequences

**Store:**
```
?CSanimation,;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3
```

**Recall:**
```
;Canimation
```

**Result:** Three-frame animation with 1-second intervals

---

### Multi-Board Commands

**Store:**
```
?CSdome_wave,;W1;M11^;T2000^;W1;M10
```

**Recall:**
```
;Cdome_wave
```

**Result:** Remote WCB1 executes wave, waits 2 seconds, returns to neutral

---

### Commands with Comments

**Store:**
```
?CSshow,;M11^***Wave start^;T2000^;S4:SH1^***Sound^;M10^***Home
```

**View:**
```
?CONFIG
```

**Shows:**
```
Key: 'show' -> Value: ';M11^***Wave start^;T2000^;S4:SH1^***Sound^;M10^***Home'
```

**Recall:**
```
;Cshow
```

**Result:** Comments (`***`) are ignored during execution, only commands run

---

### Nested Stored Commands

**Store parent:**
```
?CSpart1,;M11^;T1000^;M12
?CSpart2,;S1:PS1^;T1000^;S1:PS2
?CSfull,;Cpart1^;T2000^;Cpart2
```

**Recall:**
```
;Cfull
```

**Result:** Executes part1, waits 2 seconds, executes part2

---

## Managing Stored Commands

### Viewing Stored Commands

**List all:**
```
?CONFIG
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
?CEwave
```

**Result:**
```
Deleted stored command key: 'wave'
```

**Erase all commands:**
```
?CCLEAR
```

**Result:**
```
(All stored commands removed)
```

---

### Updating Commands

**To update, just store with same key:**
```
?CSwave,;M11           // Original
?CSwave,;M11^;T1000^;M10  // Updated - replaces original
```

---

## Usage Examples

### Example 1: Simple Maestro Wave

**Store:**
```
?CSwave,;M11
```

**Use in controller:**
```
;Cwave
```

**Benefit:** Controller doesn't need to know Maestro command syntax

---

### Example 2: Multi-Step Animation

**Store:**
```
?CSanim,;S1:PS1^;T500^;S1:PS2^;T500^;S1:PS3^;T500^;S1:PS4
```

**Use:**
```
;Canim
```

**Benefit:** Complex 4-frame animation stored once, recalled easily

---

### Example 3: Synchronized Multi-Board

**Store on all boards:**
```
?CSsync,;W1;M11^;W2;M11^;W3;M11
```

**Trigger from any board:**
```
;Csync
```

**Result:** All Maestros execute sequence 1 simultaneously

---

### Example 4: Stealth Controller Integration

**Store on WCB:**
```
?CSdome_wave,;W1;M11
?CSbody_wave,;W2;M11
?CSscream,;W1;M12^;W2;M12
```

**In Stealth config.txt:**
```
b=3,5,1
b=4,5,2
b=5,5,3
a=;Cdome_wave
a=;Cbody_wave
a=;Cscream
```

**Result:** Buttons 3, 4, 5 trigger WCB stored commands

---

### Example 5: Complex Show Routine

**Store:**
```
?CSshow,;M11^***Wave^;T2000^;S4<SH1,M1>^***Sound^;T500^;S1:PS1^***Panel^;T2000^;M10^***Home
```

**Use:**
```
;Cshow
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
?CSsafe,;M00^;W1;M00^;W2;M00^;W3;M00
```

**Store emergency stop:**
```
?CSemergency,;Csafe^?STOP
```

**Use:**
```
;Cemergency
```

**Result:** All Maestros to neutral, stop all timers

---

### Example 7: Startup Sequence

**Store:**
```
?CSstartup,;T2000^;M01^;T1000^;S2:A001^;T500^;S1:PH
```

**Use at power-on:**
```
;Cstartup
```

**Result:** Automated startup with delays

---

### Example 8: Testing Suite

**Store test commands:**
```
?CStest1,;S1Test1
?CStest2,;S2Test2
?CStest3,;S3Test3
?CStestall,;Ctest1^;T500^;Ctest2^;T500^;Ctest3
```

**Run full test:**
```
;Ctestall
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
?CSpanel1,;M11
?CSpanel2,;M12
?CSpanel3,;M13
```

**2. Use consistent numbering:**
```
?CSwave1,;M11
?CSwave2,;M12
?CSwave3,;M13
```

**3. Document with comments:**
```
?CSshow,;M11^***Wave^;T2000^***Wait^;M10^***Home
```

**4. Create building blocks:**
```
?CSopen,;M11
?CSclose,;M10
?CSfull,;Copen^;T3000^;Cclose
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
?CONFIG > wcb1_backup.txt
```

Save output to file for disaster recovery.

### Testing

**1. Test before storing:**
```
;M11^;T2000^;M10  // Test directly first
```

**2. Store after verification:**
```
?CStest,;M11^;T2000^;M10
```

**3. Test stored command:**
```
;Ctest
```

**4. Update if needed:**
```
?CStest,;M11^;T3000^;M10  // Longer delay
```

### Character Limit Management

**If command exceeds 200 characters:**

**Option 1: Split into multiple commands:**
```
?CSpart1,;M11^;T1000^;M12^;T1000^;M13
?CSpart2,;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3
?CSfull,;Cpart1^;T2000^;Cpart2
```

**Option 2: Remove comments:**
```
Before: ?CStest,;M11^***Wave^;T1000^***Wait^;M10^***Home  // 51 chars
After:  ?CStest,;M11^;T1000^;M10                         // 25 chars
```

**Option 3: Optimize delays:**
```
Before: ?CStest,;T1000^;T1000^;T1000
After:  ?CStest,;T3000
```

---

## Technical Details

### Storage Architecture

**NVS namespace:** `stored_cmds`

**Key-value pairs:**
- Key: Your command name (max 15 chars)
- Value: Your command sequence (max 200 chars)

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
- Value: 200 characters (WCB command buffer)
- Total stored: Limited by NVS space

### Execution Process

**When `;Ckey` is received:**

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
- ✅ List all keys: `?CONFIG`
- ✅ Verify command was stored: look for confirmation message
- ✅ Check if accidentally erased

### Command Not Executing

**Symptom:** Recall command accepted but nothing happens

**Solutions:**
- ✅ Enable debug: `?DON`
- ✅ Check command syntax in stored value
- ✅ Test command directly (not stored)
- ✅ Verify target devices are connected
- ✅ Check for timer command syntax

### Storage Failed

**Symptom:** "Failed to store command" or no confirmation

**Solutions:**
- ✅ Check key name is ≤15 characters
- ✅ Verify value is ≤200 characters
- ✅ NVS may be full: clear old commands
- ✅ Try `?WCB_ERASE` if NVS corrupted
- ✅ Check for special characters in key

### Commands Lost After Reboot

**Symptom:** Stored commands disappear

**Solutions:**
- ✅ Commands should persist - check NVS health
- ✅ Verify "Stored:" confirmation appeared
- ✅ Don't power off during "Storing..." message
- ✅ Check for flash corruption
- ✅ Try storing again with different key

### Can't Update Command

**Symptom:** Storing same key doesn't update

**Solutions:**
- ✅ Erase first: `?CEkey`
- ✅ Then store new: `?CSkey,newvalue`
- ✅ Or just store - should auto-update
- ✅ Verify update with `?CONFIG`

### Key Name Rejected

**Symptom:** "Key or value cannot be empty" or similar

**Solutions:**
- ✅ Key must be 1-15 characters
- ✅ No spaces in key names
- ✅ Use only A-Z, a-z, 0-9, underscore
- ✅ Format must be: `?CSkey,value`
- ✅ Comma required between key and value

---

## Advanced Techniques

### Conditional Execution

**Different actions based on state:**
```
?CSaction1,;M11^;S1:PS1
?CSaction2,;M12^;S1:PS2
```

Controller decides which to call based on state.

### Recursive Commands (Use Carefully)

**Looping animation:**
```
?CSloop,;M11^;T1000^;M12^;T1000^;Cloop
```

**Stop with:**
```
?STOP
```

> **⚠️ Warning:** Infinite loops! Always have stop mechanism.

### Progressive Sequences

**Build up complexity:**
```
?CSstart,;M11
?CSmid,;Cstart^;T1000^;M12
?CSfull,;Csmid^;T1000^;M13
```

### State Machines

**Use keys as states:**
```
?CSstate1,;M11^;T2000^;Cstate2
?CSstate2,;M12^;T2000^;Cstate3
?CSstate3,;M13^;T2000^;Cstate1
```

Trigger: `;Cstate1` starts the cycle

---

## Related Topics

- **[Command Reference](Command-Reference)** - All storage commands
- **[Timer Commands](Timer-Commands)** - Using timers in stored commands
- **[Command Syntax](Command-Syntax)** - Understanding command format
- **[Maestro Control](Maestro-Control)** - Storing Maestro sequences
- **[Stealth Integration](Stealth-Integration)** - Using with Stealth controller

---

**Navigation:** [← Maestro Control](Maestro-Control) | [Home](Home) | [Serial Communication →](Serial-Communication)