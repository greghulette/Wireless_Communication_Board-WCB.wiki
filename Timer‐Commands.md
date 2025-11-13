<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Timer Commands</h1>
<p>Execute commands with precise timing using non-blocking delays.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#basic-syntax">Basic Syntax</a></li>
<li><a href="https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#simple-examples">Simple Examples</a></li>
<li><a href="https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#advanced-examples">Advanced Examples</a></li>
<li><a href="https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#how-it-works">How It Works</a></li>
<li><a href="https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#best-practices">Best Practices</a></li>
<li><a href="https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#troubleshooting">Troubleshooting</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>The WCB timer system allows you to schedule command execution with millisecond precision. Unlike blocking delays, timer commands are <strong>non-blocking</strong> - the WCB continues to process other commands while waiting for delays to expire.</p>
<h3>Key Features</h3>
<ul>
<li>✅ <strong>Non-blocking</strong> - WCB remains responsive during delays</li>
<li>✅ <strong>Millisecond precision</strong> - Accurate timing from 1ms to 30 minutes</li>
<li>✅ <strong>Sequential execution</strong> - Commands execute in order with specified delays</li>
<li>✅ <strong>Chainable</strong> - Combine with other commands using <code>^</code></li>
<li>✅ <strong>Storable</strong> - Save complex sequences to memory</li>
<li>✅ <strong>Emergency stop</strong> - Halt sequences with <code>?STOP</code></li>
</ul>
<h3>Use Cases</h3>
<ul>
<li>Timed animations and light shows</li>
<li>Choreographed servo movements</li>
<li>Audio-visual synchronization</li>
<li>Multi-stage sequences</li>
<li>Coordinated multi-board actions</li>
</ul>
<hr>
<h2>Basic Syntax</h2>
<h3>Command Format</h3>
<pre><code>;Tdelay,command
</code></pre>
<h3>Parameters</h3>
<ul>
<li><strong>delay</strong> - Time in milliseconds (1 to 1,800,000 = 30 minutes max)</li>
<li><strong>command</strong> - Any valid WCB command (optional)</li>
</ul>
<h3>Key Behavior</h3>
<p>The delay applies <strong>AFTER</strong> the current group of commands executes:</p>
<pre><code>;S1:PA^;S2:PB^;T2000^;S1:PC

Execution:
1. Execute ;S1:PA and ;S2:PB immediately
2. Wait 2000ms
3. Execute ;S1:PC
</code></pre>
<hr>
<h2>Simple Examples</h2>
<h3>Example 1: Single Delayed Command</h3>
<pre><code>;T5000,;S1:PP100
</code></pre>
<p><strong>Result:</strong> Wait 5 seconds, then send <code>:PP100</code> to Serial1</p>
<h3>Example 2: Immediate + Delayed</h3>
<pre><code>;S2:PS1^;T3000^;S2:PS2
</code></pre>
<p><strong>Result:</strong></p>
<ol>
<li>Send <code>:PS1</code> to Serial2 immediately</li>
<li>Wait 3 seconds</li>
<li>Send <code>:PS2</code> to Serial2</li>
</ol>
<h3>Example 3: Multiple Commands Before Delay</h3>
<pre><code>;S1:PH^;S2:SE01^;T2000^;S1:PS1
</code></pre>
<p><strong>Result:</strong></p>
<ol>
<li>Send <code>:PH</code> to Serial1 AND <code>:SE01</code> to Serial2 immediately</li>
<li>Wait 2 seconds</li>
<li>Send <code>:PS1</code> to Serial1</li>
</ol>
<hr>
<h2>Advanced Examples</h2>
<h3>Multi-Stage Animation</h3>
<pre><code>;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3^;T1000^;S1:PS4
</code></pre>
<p><strong>Timeline:</strong></p>
<ul>
<li>T=0ms: Execute <code>:PS1</code></li>
<li>T=1000ms: Execute <code>:PS2</code></li>
<li>T=2000ms: Execute <code>:PS3</code></li>
<li>T=3000ms: Execute <code>:PS4</code></li>
</ul>
<h3>Coordinated Multi-Board Sequence</h3>
<pre><code>;W1;S1:PH^;W2;S1:PH^;T2000^;W1;S1:PP100^;T1000^;W2;S1:PP100
</code></pre>
<p><strong>Result:</strong></p>
<ol>
<li>Both boards open panels simultaneously</li>
<li>Wait 2 seconds</li>
<li>WCB1 moves to position 100</li>
<li>Wait 1 second</li>
<li>WCB2 moves to position 100</li>
</ol>
<h3>Light Show with Timing</h3>
<pre><code>;S2:A001^;T500^;S2:A002^;T500^;S2:A003^;T500^;S2:A001^;T500^;S2:A000
</code></pre>
<p><strong>Result:</strong> Cycles through 4 light patterns, 500ms each</p>
<h3>Maestro Sequence with Delays</h3>
<pre><code>;M11^;T3000^;M12^;T5000^;M13
</code></pre>
<p><strong>Result:</strong></p>
<ol>
<li>Start Maestro sequence 1</li>
<li>Wait 3 seconds</li>
<li>Start sequence 2</li>
<li>Wait 5 seconds</li>
<li>Start sequence 3</li>
</ol>
<hr>
<h2>How It Works</h2>
<h3>Parsing and Grouping</h3>
<p>When a command contains <code>;T</code>, the WCB enters timer mode:</p>
<ol>
<li>Commands are split by delimiter (<code>^</code>)</li>
<li>Commands group together until <code>;T</code> is encountered</li>
<li>Each <code>;T</code> creates a new group with its delay</li>
</ol>
<p><strong>Example:</strong></p>
<pre><code>Input: ;S1:PA^;S2:PB^;T2000^;S1:PC^;T1000^;S2:PD

Groups:
  Group 1: [;S1:PA, ;S2:PB] delay=0ms
  Group 2: [;S1:PC] delay=2000ms
  Group 3: [;S2:PD] delay=1000ms
</code></pre>
<h3>Execution Flow</h3>
<ol>
<li><strong>Group 1</strong> executes immediately</li>
<li>Wait for delay specified in first <code>;T</code></li>
<li><strong>Group 2</strong> executes</li>
<li>Wait for delay specified in second <code>;T</code></li>
<li>Continue until all groups complete</li>
</ol>
<h3>Technical Details</h3>
<p><strong>Timing:</strong></p>
<ul>
<li>Uses FreeRTOS <code>millis()</code> for millisecond precision</li>
<li>Non-blocking - runs in main loop via <code>processCommandGroups()</code></li>
<li>Maximum delay: 1,800,000ms (30 minutes) - automatically capped</li>
</ul>
<p><strong>Command Queue:</strong></p>
<ul>
<li>Each group's commands enqueue when delay expires</li>
<li>Commands execute sequentially through normal queue</li>
<li>No commands lost during timer operation</li>
</ul>
<hr>
<h2>Best Practices</h2>
<h3>Planning Sequences</h3>
<p>✅ <strong>DO:</strong></p>
<ul>
<li>Sketch timeline before writing commands</li>
<li>Group simultaneous actions together</li>
<li>Test with short delays first, then extend</li>
<li>Use comments in stored sequences (<code>***</code>)</li>
</ul>
<p>❌ <strong>DON'T:</strong></p>
<ul>
<li>Use very short delays (&lt;100ms) - may not be precise</li>
<li>Create overly long sequences (&gt;20 groups)</li>
<li>Forget that commands before first <code>;T</code> execute immediately</li>
</ul>
<h3>Performance Tips</h3>
<ol>
<li><strong>Account for command duration</strong> - Serial commands take time to transmit</li>
<li><strong>ESP-NOW latency</strong> - Remote commands add ~5-10ms</li>
<li><strong>Avoid blocking operations</strong> - Don't send commands that block</li>
<li><strong>Monitor during execution</strong> - Use <code>?DON</code> to watch real-time</li>
<li><strong>Test incrementally</strong> - Verify each stage works before adding more</li>
</ol>
<h3>Debugging</h3>
<p><strong>Enable debug mode:</strong></p>
<pre><code>?DON
</code></pre>
<p>Shows execution messages:</p>
<pre><code>[TimerGroup 1] Executing command: ;S1:PS1
[TimerGroup 2] Executing command: ;S1:PS2
✅ Timer command sequence complete.
</code></pre>
<p><strong>Common Issues:</strong></p>
<ul>
<li>Commands execute immediately? First group has no delay - expected behavior</li>
<li>Sequence stops early? Check for <code>?STOP</code> or syntax errors</li>
<li>Timing not accurate? Verify delays are in milliseconds, not seconds</li>
<li>Wrong order? Review group structure and <code>;T</code> placement</li>
</ul>
<hr>
<h2>Storing Timer Sequences</h2>
<p>Save complex sequences for easy recall:</p>
<pre><code>?CSanimation,;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3
</code></pre>
<p>Recall with:</p>
<pre><code>;Canimation
</code></pre>
<p><strong>With comments:</strong></p>
<pre><code>?CSdemo,;S1:PH^;T500^***Open^;M11^;T2000^***Wave^;M10^;T500^***Close
</code></pre>
<p><strong><a href="https://claude.ai/chat/Stored-Commands">📖 Learn more about Stored Commands</a></strong></p>
<hr>
<h2>Stopping Sequences</h2>
<h3>Manual Stop</h3>
<pre><code>?STOP
</code></pre>
<p>Immediately halts running sequence and clears pending groups.</p>
<h3>Automatic Completion</h3>
<p>Sequences complete automatically after all groups execute.</p>
<p><strong>Note:</strong> Already-executed commands are NOT reversed.</p>
<hr>
<h2>Examples by Use Case</h2>
<h3>Audio-Visual Sync</h3>
<pre><code>;S4&lt;SH1,M1&gt;^;T200^;M11^;T3000^;M10
</code></pre>
<p>Play sound, wait 200ms, start servo, wait 3s, stop servo</p>
<h3>Looping Animation (via Stored Command)</h3>
<pre><code>?CSloop,;S1:PS1^;T1000^;S1:PS2^;T1000^;Cloop
</code></pre>
<p>Creates infinite loop - use <code>?STOP</code> to exit</p>
<h3>Complex Choreography</h3>
<pre><code>?CSdance,;W1;S1:PS1^;W2;S1:PS2^;W3;S1:PS3^;T2000^;W1;S1:PS4^;W2;S1:PS5^;W3;S1:PS6
</code></pre>
<p>Three boards execute coordinated animations</p>
<hr>
<h2>Troubleshooting</h2>

Issue | Solution
-- | --
Sequence not executing | Verify ;T syntax, check delays are numbers
Stops early | Enable ?DON, check for syntax errors
Wrong timing | Verify milliseconds (not seconds)
Commands execute immediately | First group before ;T is intentional
Can't stop sequence | Use ?STOP command


<p><strong><a href="https://claude.ai/chat/Troubleshooting">📖 Full Troubleshooting Guide</a></strong></p>
<hr>
<h2>Related Topics</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Command-Syntax">Command Syntax</a></strong> - Learn command structure</li>
<li><strong><a href="https://claude.ai/chat/Stored-Commands">Stored Commands</a></strong> - Save timer sequences</li>
<li><strong><a href="https://claude.ai/chat/Examples">Examples</a></strong> - More timer examples</li>
<li><strong><a href="https://claude.ai/chat/Maestro-Control">Maestro Control</a></strong> - Combine with servo control</li>
</ul>
<hr>
<p><strong>Navigation:</strong> <a href="https://claude.ai/chat/Stored-Commands">← Stored Commands</a> | <a href="https://claude.ai/chat/Home">Home</a> | <a href="https://claude.ai/chat/PWM-Passthrough">PWM Passthrough →</a></p></body></html><!--EndFragment-->
</body>
</html># Timer Commands

Execute commands with precise timing using non-blocking delays.

---

## Table of Contents
- [[Overview](https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#overview)](#overview)
- [[Basic Syntax](https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#basic-syntax)](#basic-syntax)
- [[Simple Examples](https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#simple-examples)](#simple-examples)
- [[Advanced Examples](https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#advanced-examples)](#advanced-examples)
- [[How It Works](https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#how-it-works)](#how-it-works)
- [[Best Practices](https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#best-practices)](#best-practices)
- [[Troubleshooting](https://claude.ai/chat/3bd71206-f298-483e-a5a1-0e2f6e7debb1#troubleshooting)](#troubleshooting)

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
- **delay** - Time in milliseconds (1 to 1,800,000 = 30 minutes max)
- **command** - Any valid WCB command (optional)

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

When a command contains `;T`, the WCB enters timer mode:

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
- Maximum delay: 1,800,000ms (30 minutes) - automatically capped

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

**[[📖 Learn more about Stored Commands](https://claude.ai/chat/Stored-Commands)](Stored-Commands)**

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

### Looping Animation (via Stored Command)
```
?CSloop,;S1:PS1^;T1000^;S1:PS2^;T1000^;Cloop
```
Creates infinite loop - use `?STOP` to exit

### Complex Choreography
```
?CSdance,;W1;S1:PS1^;W2;S1:PS2^;W3;S1:PS3^;T2000^;W1;S1:PS4^;W2;S1:PS5^;W3;S1:PS6
```
Three boards execute coordinated animations

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Sequence not executing | Verify `;T` syntax, check delays are numbers |
| Stops early | Enable `?DON`, check for syntax errors |
| Wrong timing | Verify milliseconds (not seconds) |
| Commands execute immediately | First group before `;T` is intentional |
| Can't stop sequence | Use `?STOP` command |

**[[📖 Full Troubleshooting Guide](https://claude.ai/chat/Troubleshooting)](Troubleshooting)**

---

## Related Topics

- **[[Command Syntax](https://claude.ai/chat/Command-Syntax)](Command-Syntax)** - Learn command structure
- **[[Stored Commands](https://claude.ai/chat/Stored-Commands)](Stored-Commands)** - Save timer sequences
- **[[Examples](https://claude.ai/chat/Examples)](Examples)** - More timer examples
- **[[Maestro Control](https://claude.ai/chat/Maestro-Control)](Maestro-Control)** - Combine with servo control

---

**Navigation:** [[← Stored Commands](https://claude.ai/chat/Stored-Commands)](Stored-Commands) | [[Home](https://claude.ai/chat/Home)](Home) | [[PWM Passthrough →](https://claude.ai/chat/PWM-Passthrough)](PWM-Passthrough)