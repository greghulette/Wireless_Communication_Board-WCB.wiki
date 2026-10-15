# Timer Commands

Execute commands with precise timing using non-blocking delays.

---

## Table of Contents
- [Overview](#overview)
- [Basic Syntax](#basic-syntax)
- [Simple Examples](#simple-examples)
- [Advanced Examples](#advanced-examples)
- [How It Works](#how-it-works)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

The WCB timer system allows you to schedule command execution with millisecond precision. Unlike blocking delays, timer commands are **non-blocking** - the WCB continues to process other commands while waiting for delays to expire.

### Key Features
- ✅ **Non-blocking** - WCB remains responsive during delays
- ✅ **Millisecond precision** - Accurate timing from 1ms to 30 minutes
- ✅ **Sequential execution** - Commands execute in order with specified delays
- ✅ **Chainable** - Combine with other commands using `^`
- ✅ **Storable** - Save complex sequences to memory
- ✅ **Emergency stop** - Halt sequences with `?STOP`

### Use Cases
- Timed animations and light shows
- Choreographed servo movements
- Audio-visual synchronization
- Multi-stage sequences
- Coordinated multi-board actions

---

## Basic Syntax

### Command Format
```
;Tdelay,command
```

### Parameters
- **delay** - Time in milliseconds (1 to 1,800,000 = 30 minutes max), written straight after the `;T` — `;T2000`, not `;T,2000`
- **command** - Any valid WCB command (optional)

**Out-of-range delays:**
- A delay over 30 minutes is capped, and the console always says so:
  ```
  ⏱️ Delay capped to 1800000 ms : originally requested 3600000 ms
  ```
- A **negative** delay refuses the whole chain — nothing in it runs, so a typo can't fire the steps it was meant to delay:
  ```
  ⚠️ Timer refused: ';T-500' is a negative delay. Nothing in this chain was run.
  ```

### Key Behavior
The delay applies **AFTER** the current group of commands executes:
```
;S1:PA^;S2:PB^;T2000^;S1:PC

Execution:
1. Execute ;S1:PA and ;S2:PB immediately
2. Wait 2000ms
3. Execute ;S1:PC
```

---

## Simple Examples

### Example 1: Single Delayed Command
```
;T5000,;S1:PP100
```
**Result:** Wait 5 seconds, then send `:PP100` to Serial1

### Example 2: Immediate + Delayed
```
;S2:PS1^;T3000^;S2:PS2
```
**Result:**
1. Send `:PS1` to Serial2 immediately
2. Wait 3 seconds
3. Send `:PS2` to Serial2

### Example 3: Multiple Commands Before Delay
```
;S1:PH^;S2:SE01^;T2000^;S1:PS1
```
**Result:**
1. Send `:PH` to Serial1 AND `:SE01` to Serial2 immediately
2. Wait 2 seconds
3. Send `:PS1` to Serial1

---

## Advanced Examples

### Multi-Stage Animation
```
;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3^;T1000^;S1:PS4
```
**Timeline:**
- T=0ms: Execute `:PS1`
- T=1000ms: Execute `:PS2`
- T=2000ms: Execute `:PS3`
- T=3000ms: Execute `:PS4`

### Coordinated Multi-Board Sequence
```
;W1;S1:PH^;W2;S1:PH^;T2000^;W1;S1:PP100^;T1000^;W2;S1:PP100
```
**Result:**
1. Both boards open panels simultaneously
2. Wait 2 seconds
3. WCB1 moves to position 100
4. Wait 1 second
5. WCB2 moves to position 100

### Light Show with Timing
```
;S2:A001^;T500^;S2:A002^;T500^;S2:A003^;T500^;S2:A001^;T500^;S2:A000
```
**Result:** Cycles through 4 light patterns, 500ms each

### Maestro Sequence with Delays
```
;M11^;T3000^;M12^;T5000^;M13
```
**Result:**
1. Start Maestro sequence 1
2. Wait 3 seconds
3. Start sequence 2
4. Wait 5 seconds
5. Start sequence 3

---

## How It Works

### Parsing and Grouping

When a chain contains a timer token, the WCB enters timer mode. A timer token is a whole `^`-separated part that starts with `;T` or `;t` followed by a number — so a `;t` inside other text, like `;S1set;temp`, is just text and doesn't start the timer engine.

1. Commands are split by delimiter (`^`)
2. Commands group together until `;T` is encountered
3. Each `;T` creates a new group with its delay

**Example:**
```
Input: ;S1:PA^;S2:PB^;T2000^;S1:PC^;T1000^;S2:PD

Groups:
  Group 1: [;S1:PA, ;S2:PB] delay=0ms
  Group 2: [;S1:PC] delay=2000ms
  Group 3: [;S2:PD] delay=1000ms
```

### Execution Flow

1. **Group 1** executes immediately
2. Wait for delay specified in first `;T`
3. **Group 2** executes
4. Wait for delay specified in second `;T`
5. Continue until all groups complete

### Technical Details

**Timing:**
- Uses FreeRTOS `millis()` for millisecond precision
- Non-blocking - runs in main loop via `processCommandGroups()`
- Maximum delay: 1,800,000ms (30 minutes) - automatically capped, with a message
- **One timed chain at a time.** Starting another — typing one, or a sequence recalling a sequence that has its own `;T` — replaces the one that's running, and the console says so: `⚠️ Timer sequence replaced mid-run — N remaining group(s) of the previous sequence dropped (nested timer sequences aren't supported).`

**Command Queue:**
- Each group's commands enqueue when delay expires
- Commands execute sequentially through normal queue
- No commands lost during timer operation

---

## Best Practices

### Planning Sequences

✅ **DO:**
- Sketch timeline before writing commands
- Group simultaneous actions together
- Test with short delays first, then extend
- Use comments in stored sequences (`***`)

❌ **DON'T:**
- Use very short delays (<100ms) - may not be precise
- Create overly long sequences (>20 groups)
- Forget that commands before first `;T` execute immediately

### Performance Tips

1. **Account for command duration** - Serial commands take time to transmit
2. **ESP-NOW latency** - Remote commands add ~5-10ms
3. **Avoid blocking operations** - Don't send commands that block
4. **Monitor during execution** - Use `?DON` to watch real-time
5. **Test incrementally** - Verify each stage works before adding more

### Debugging

**Enable debug mode:**
```
?DON
```
Shows execution messages:
```
[TimerGroup 1] Executing command: ;S1:PS1
[TimerGroup 2] Executing command: ;S1:PS2
✅ Timer command sequence complete.
```

**Common Issues:**
- Commands execute immediately? First group has no delay - expected behavior
- Sequence stops early? Check for `?STOP` or syntax errors
- Timing not accurate? Verify delays are in milliseconds, not seconds
- Wrong order? Review group structure and `;T` placement

---

## Storing Timer Sequences

Save complex sequences for easy recall:

```
?CSanimation,;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3
```

Recall with:
```
;Canimation
```

**With comments:**
```
?CSdemo,;S1:PH^;T500^***Open^;M11^;T2000^***Wave^;M10^;T500^***Close
```

**[📖 Learn more about Stored Commands](Stored-Commands)**

---

## Stopping Sequences

### Manual Stop
```
?STOP
```
Immediately halts running sequence and clears pending groups.

### Automatic Completion
Sequences complete automatically after all groups execute.

**Note:** Already-executed commands are NOT reversed.

---

## Examples by Use Case

### Audio-Visual Sync
```
;S4<SH1,M1>^;T200^;M11^;T3000^;M10
```
Play sound, wait 200ms, start servo, wait 3s, stop servo

### Repeating an Animation (via Stored Command)
```
?CSblink,;S1:PS1
?CSblink3,;Cblink^;T1000^;Cblink^;T1000^;Cblink
```
Runs `blink` three times, a second apart.

> **📝 A stored sequence can't call itself (firmware 6.2.1+).** Older firmware let `?CSloop,…^;Cloop` loop until `?STOP`. Since 6.2.1 the firmware refuses a sequence that recalls itself — directly, through others, or across a `;T` delay — so repeat it explicitly as above, or re-trigger it from your controller. See [Stored Commands](Stored-Commands#nested-stored-commands).

### Complex Choreography
```
?CSdance,;W1;S1:PS1^;W2;S1:PS2^;W3;S1:PS3^;T2000^;W1;S1:PS4^;W2;S1:PS5^;W3;S1:PS6
```
Three boards execute coordinated animations

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Sequence not executing | Verify `;T` syntax, check delays are numbers written straight after `;T` (`;T2000`) |
| "Timer refused: … negative delay" | A `;T` has a minus sign — fix it; nothing in that chain ran |
| Rest of a sequence never runs | A sequence it called has its own `;T` and replaced it — keep the delays in the outer sequence |
| Stops early | Enable `?DON`, check for syntax errors |
| Wrong timing | Verify milliseconds (not seconds) |
| Commands execute immediately | First group before `;T` is intentional |
| Can't stop sequence | Use `?STOP` command |

**[📖 Full Troubleshooting Guide](Troubleshooting)**

---

## Related Topics

- **[Command Reference](Command-Reference)** - Command structure and syntax rules
- **[Stored Commands](Stored-Commands)** - Save timer sequences
- **[Variables & Conditionals](Variables-and-Conditionals)** - Gate timed commands on state
- **[Maestro Control](Maestro-Control)** - Combine with servo control

---

**Navigation:** [← Stored Commands](Stored-Commands) | [Home](Home) | [Serial Communication →](Serial-Communication)