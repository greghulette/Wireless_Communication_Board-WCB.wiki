# Chapter 8: Timer Commands & Sequencing - Script (REVISED)

**Target Duration:** 8-10 minutes

---

## 8.1 Introduction

"So far, all our command sequences execute as fast as possible - milliseconds apart. That's great for some things, but what if you want a servo to move, THEN wait 2 seconds, THEN play a sound?

That's where Timer Commands come in.

In this chapter, we'll learn how to:
- Add delays between command groups
- Create timed sequences with precise timing
- Understand timer groups and how commands are grouped
- Synchronize actions across multiple boards
- Build choreographed routines with proper pacing
- Stop and control timer sequences
- Store timed sequences for reuse

Timer commands give you the 'pause' button you need to create realistic, well-paced animations and sequences. Let's learn how to use them."

---

## 8.2 Understanding Timer Commands and Timer Groups

"Timer commands add delays between groups of commands.

**The Problem Without Timers:**

Look at this sequence:
```
;M115^;W3;S3TRACK10^;M210
```

All three commands execute almost instantly as a single group:
- Maestro 1 script 15 starts
- Sound plays via Marcduino
- Maestro 2 script 10 starts

Everything happens at once - no pausing, no timing control.

**The Solution With Timers:**

Add timer commands to create delays between command groups:
```
;M115^;T2000,W3;S3TRACK10^;T1000,M210
```

Now we have three timer groups:
1. **Group 1 (immediate):** Maestro 1 script 15 starts
2. **Wait 2000 milliseconds (2 seconds)**
3. **Group 2:** Sound plays via Marcduino
4. **Wait 1000 milliseconds (1 second)**
5. **Group 3:** Maestro 2 script 10 starts

Perfect choreography with controlled timing!

**Timer Command Syntax:**
```
;T[milliseconds],
```
- `;T` = Timer command prefix
- `[milliseconds]` = Delay duration in milliseconds
- `,` = Comma separator (required)
- Everything AFTER the comma executes after the delay

**Understanding Timer Groups:**

Timer commands divide your sequence into groups:
```
command1^command2^;T1000,command3^command4^;T500,command5
```

This creates three timer groups:
- **Group 1 (immediate):** command1, command2
- **Wait 1000ms**
- **Group 2:** command3, command4
- **Wait 500ms**
- **Group 3:** command5

All commands within a group execute together (fast), then the timer waits, then the next group executes.

**Examples:**
```
;T500,M115      // Wait 500ms, then execute M115
;T1000,M115^M210    // Wait 1 second, then execute both commands
;T2000,W3;S3TRACK5  // Wait 2 seconds, then play sound
;T5000,M100     // Wait 5 seconds, then reset
```

**Important Limits:**
- Maximum delay: 30 minutes (1,800,000 milliseconds)
- Delays longer than 30 minutes are automatically capped
- Timer sequences run in the background - they don't block other commands"
**Important: Timers Are Relative to Previous Group**

Timer delays are measured from when the PREVIOUS timer group completes, not from the start of the sequence.

Example:
```
;M115^;T1000,M116^;T2000,M117
```

Timeline:
- **0ms:** Group 1 executes (M115)
- **1000ms:** Group 2 executes (M116) - 1 second after Group 1
- **3000ms:** Group 3 executes (M117) - 2 seconds after Group 2, not after start!

Total sequence time: 3 seconds (1000ms + 2000ms)

**This means:**
- `;T1000,` = wait 1 second from previous group
- NOT: wait 1 second from sequence start

This is why you can build precise choreography - each timer group waits relative to the one before it.

---

## 8.3 Your First Timed Sequence

"Let's create a simple timed sequence.

**Example: Wave and Sound**

We want to:
1. Wave (servo movement) - executes immediately
2. Wait 1 second
3. Play a sound

**Without Timer:**
```
;M110^;W3;S3TRACK1
```
Both happen instantly in one group.

**With Timer:**
```
;M110^;T1000,W3;S3TRACK1
```

Let's break down the timer groups:
- **Group 1 (immediate):** `;M110` - Maestro script 10 triggers
- **Wait 1000ms**
- **Group 2:** `;W3;S3TRACK1` - Sound plays

Let's test it on WCB1:
```
;M110^;T1000,W3;S3TRACK1
```

Watch what happens:
1. Maestro script 10 triggers (servo waves)
2. **Pause for 1 second**
3. Sound plays on WCB3

Perfect timing!

**Example 2: Multi-Step Sequence**

Let's build a sequence with multiple timer groups:
```
;M115^;T500,M210^;T500,M315^;T1000,W3;S3TRACK5
```

This creates four timer groups:
1. **Group 1 (immediate):** WCB1 Maestro script 15
2. **Wait 500ms**
3. **Group 2:** WCB2 Maestro script 10
4. **Wait 500ms**
5. **Group 3:** WCB3 Maestro script 15
6. **Wait 1 second**
7. **Group 4:** Play sound on WCB3

Cascading servo movements with a sound finale!"

---

## 8.4 Timer Commands in Stored Commands

"Timer commands are especially powerful when combined with stored commands.

**Example: Stored Timed Sequence**

Create a 'scared' reaction with multiple timer groups:
```
?CSscared,;M120^;T200,M121^;T300,W3;S3TRACK15^;T500,M320
```

This creates a scared sequence with four timer groups:
1. **Group 1 (immediate):** Body servo script 20 (recoil)
2. **Wait 200ms**
3. **Group 2:** Body servo script 21 (shake)
4. **Wait 300ms**
5. **Group 3:** Scream sound
6. **Wait 500ms**
7. **Group 4:** Dome servo script 20 (look around)

Now trigger it with:
```
;Cscared
```

The entire choreographed sequence plays with perfect timing.

**Benefits:**
- Store complex timing once
- Reuse from RC controller
- Update timing without touching RC
- Build a library of timed routines

**Example: Dance Routine**

```
?CSdance,;M115^;T800,M116^;T800,M115^;T1000,W3;S3TRACK10^;T500,M210^;T500,M315
```

This creates a multi-board dance with seven timer groups:
- Group 1: Move
- Wait 800ms
- Group 2: Move
- Wait 800ms
- Group 3: Move
- Wait 1000ms
- Group 4: Sound
- Wait 500ms
- Group 5: Dome plate movement
- Wait 500ms
- Group 6: Dome movement

All perfectly timed! Trigger with: `;Cdance`"

---

## 8.5 Multiple Commands in a Timer Group

"You can put multiple commands in a single timer group - they all execute together.

**Example: Synchronized Multi-Board Action**

```
;T1000,M115^M215^M315^W3;S3TRACK5
```

This creates two timer groups:
1. **Group 1 (immediate):** (empty - nothing happens immediately)
2. **Wait 1000ms**
3. **Group 2:** All four commands execute together:
   - WCB1 Maestro script 15
   - WCB2 Maestro script 15
   - WCB3 Maestro script 15
   - Sound on WCB3

All servos move and sound plays simultaneously after 1 second delay.

**Example: Complex Timer Group**

```
;M110^;T2000,M115^M215^W3;S3TRACK10^W2;S5:D308^;T1000,M100^M200^M300
```

Timer groups:
1. **Group 1 (immediate):** `;M110` - Single action
2. **Wait 2000ms**
3. **Group 2:** Four commands execute together:
   - `;M115` - WCB1 Maestro
   - `;M215` - WCB2 Maestro
   - `;W3;S3TRACK10` - Sound
   - `;W2;S5:D308` - Servo controller
4. **Wait 1000ms**
5. **Group 3:** Three reset commands execute together:
   - `;M100` - Reset WCB1
   - `;M200` - Reset WCB2
   - `;M300` - Reset WCB3

This is the power of timer groups - complex synchronized actions!"

---

## 8.6 Timing Best Practices

"Here are guidelines for choosing timing values:

**Quick Actions (100-500ms):**
- Rapid servo movements
- Quick reactions
- Fast sequences
- Blinking effects

Example:
```
;M110^;T200,M111^;T200,M110
```
Quick back-and-forth movement with three timer groups.

**Medium Pauses (500-1500ms):**
- Normal servo movements
- Natural pausing
- Standard choreography
- Sound + movement coordination

Example:
```
;M115^;T1000,W3;S3TRACK5
```
Servo moves, then sound after 1 second.

**Long Pauses (1500-5000ms):**
- Dramatic pauses
- Waiting for servo to complete
- Building suspense
- Long movements

Example:
```
;W3;S3TRACK20^;T3000,M120
```
Long sound, then reaction after 3 seconds.

**Very Long Pauses (5000ms+):**
- Waiting for long sounds
- Timed routines
- Patrol patterns
- Periodic actions

Example:
```
;M115^;T10000,M116
```
Move, wait 10 seconds, move again.

**Testing Timing:**
Start with longer delays and reduce until it feels right. It's easier to shorten than to figure out what's too short."

---

## 8.7 Synchronizing Multi-Board Actions

"Timer groups let you synchronize actions across multiple boards.

**Example: Synchronized Movement**

You want all three boards to move servos simultaneously, then wait, then all stop simultaneously:

```
;M115^M215^M315^;T2000,M100^M200^M300
```

Timer groups:
1. **Group 1 (immediate):** All three Maestro scripts (15, 15, 15) trigger together
2. **Wait 2 seconds** (while servos move)
3. **Group 2:** All three Maestro scripts (00, 00, 00) trigger together (stop/reset)

Perfect synchronization!

**Example: Cascade Effect**

You want servos to trigger in sequence with delays between:

```
;M115^;T500,M215^;T500,M315
```

Timer groups:
1. **Group 1 (immediate):** WCB1 servo moves
2. **Wait 500ms**
3. **Group 2:** WCB2 servo moves
4. **Wait 500ms**
5. **Group 3:** WCB3 servo moves

Wave effect across the boards!

**Example: Sound with Synchronized Reactions**

```
;W3;S3TRACK10^M115^M215^M315^;T3000,M100^M200^M300
```

Timer groups:
1. **Group 1 (immediate):** Sound plays AND all boards react with servo movements
2. **Wait 3 seconds**
3. **Group 2:** All boards reset together

Everything stays synchronized."

---

## 8.8 Complex Choreography Example

"Let's build a complex timed routine from scratch.

**Goal: 'Surprised' Reaction**

We want:
1. Head turns quickly + body leans (simultaneous)
2. Brief pause
3. Gasp sound
4. Another pause
5. Head tilts + body straightens (simultaneous)
6. Quick pause
7. Dome spins
8. Long pause
9. Everything resets

**Building It:**

```
?CSsurprised,***head and body^;M310^M115^;T300,***gasp^W3;S3TRACK8^;T500,***tilt and straighten^M311^M110^;T200,***spin^M312^;T2000,***reset all^M100^M300
```

Let's break down the timer groups:
1. **Group 1 (immediate):** Dome turn + Body lean (synchronized)
2. **Wait 300ms**
3. **Group 2:** Gasp sound
4. **Wait 500ms**
5. **Group 3:** Dome tilt + Body straighten (synchronized)
6. **Wait 200ms**
7. **Group 4:** Dome spin
8. **Wait 2000ms**
9. **Group 5:** Reset body and dome

Trigger it:
```
;Csurprised
```

The entire choreographed sequence plays perfectly with five distinct timer groups!"

---

## 8.9 Stopping Timer Sequences

"What if you trigger a timed sequence and want to stop it?

**Stop Command:**
```
?STOP
```

This immediately halts any running timer sequence.

**Example:**

Start a long sequence:
```
;M115^;T5000,M116^;T5000,M117
```

This has three timer groups and will run for 10+ seconds. But if you type:
```
?STOP
```

The timer sequence stops immediately. Whatever timer groups already executed stay executed, but future timer groups are cancelled.

**When to Use Stop:**
- Testing sequences
- Emergency stop
- Changing your mind mid-sequence
- Debugging timing issues

**Important:** Stop only affects timer sequences. Regular commands (without `;T` delays) execute instantly and can't be stopped because they're already done."

---

## 8.10 Common Timer Mistakes

"Here are common mistakes and how to avoid them:

**Mistake 1: Timer Without Commands After**

```
;M115^;T1000
```

This creates a timer group that waits 1 second... with nothing after. Always have commands after your timer.

**Correct:**
```
;M115^;T1000,M116
```

**Mistake 2: Forgetting the Comma**

```
;M115^;T1000M116
```

Missing comma! The timer won't work correctly.

**Correct:**
```
;M115^;T1000,M116
```

**Mistake 3: Forgetting Milliseconds**

```
;M115^;T2,M116
```

This waits 2 milliseconds (basically instant), not 2 seconds. Use `;T2000` for 2 seconds.

**Correct:**
```
;M115^;T2000,M116
```

**Mistake 4: Too Many Short Delays**

```
;M115^;T50,M116^;T50,M117^;T50,M118
```

Very short delays (under 100ms) can be unreliable. Combine actions in timer groups or use slightly longer delays.

**Better:**
```
;M115^;T200,M116^;T200,M117^;T200,M118
```

**Mistake 5: Exceeding Maximum Delay**

```
;M115^;T2000000,M116
```

This tries to wait 2,000,000 milliseconds (33 minutes), but the limit is 30 minutes. The WCB will cap it at 1,800,000ms.

**Mistake 6: Not Accounting for Servo Movement Time**

```
;M115^;T500,M116
```

If script 15 moves servos slowly, they might still be moving when script 16 starts 500ms later. Watch your sequences and adjust timing to match actual movement duration.

**Best Practice:** Test with longer delays first, then reduce until timing feels right."

---

## 8.11 Combining Timers with Other Features

"Timer commands work with all WCB features.

**Timers + Stored Commands:**
```
?CSwave,;M110^;T1000,W3;S3TRACK1
;Cwave
```

**Timers + Chaining Regular Commands:**
```
;Cwave^;T2000,Cnod^;T2000,Cdance
```
Execute stored commands with pauses between as timer groups.

**Timers + Unicast:**
```
;W1;M115^;T1000,W2;M215^;T1000,W3;M315
```
Trigger boards in sequence with delays.

**Timers + Maestro Commands:**
```
;M05^;T100,M05^;T100,M05
```
Trigger script 5 on all Maestros with delays between.

**Timers + Serial Port Commands:**
```
;S1test^;T500,S2test^;T500,S3test
```
Test serial ports with delays.

**Timers + Comments:**
```
;M115^***move body^;T1000,***wait 1 sec^W3;S3TRACK10^***sound
```
Document timing in stored commands - helps track timer groups."

---

## 8.12 RC Controller Integration with Timers

"Timer commands are perfect for RC controller choreography.

**Example Setup:**

On your RC controller, program buttons to trigger stored sequences:
- Button 1: `;Cwave`
- Button 2: `;Cnod`
- Button 3: `;Cscared`
- Button 4: `;Csurprised`

On WCB1, store timed sequences:
```
?CSwave,;M110^;T1000,W3;S3TRACK1^;T500,M100
?CSnod,;M111^;T300,M112^;T300,M111^;T300,M100
?CSscared,;M120^;T200,W3;S3TRACK15^;T500,M121^;T1000,M100
?CSsurprised,;M310^M115^;T300,W3;S3TRACK8^;T500,M311^M110
```

Now:
- Press button 1 → Wave animation with sound (3 timer groups, 2.5 seconds)
- Press button 2 → Three-part nod (4 timer groups, 1.2 seconds)
- Press button 3 → Scared reaction with scream (4 timer groups, 1.7 seconds)
- Press button 4 → Surprised reaction with gasp (3 timer groups, 0.8 seconds)

All perfectly timed with timer groups, all triggered from your RC!

**Update Timing Without Touching RC:**

Scared reaction too fast? Update the timer groups:
```
?CSscared,;M120^;T500,W3;S3TRACK15^;T1000,M121^;T1500,M100
```

Press button - new timing! No RC reprogramming needed."

---

## 8.13 Advanced: Looping Sequences

"Can you create a sequence that repeats? Not directly, but you can use stored commands creatively.

**Pseudo-Loop with Stored Commands:**

Create a sequence that calls itself at the end:
```
?CSpatrol,;M115^;T3000,M116^;T3000,Cpatrol
```

This creates timer groups that loop:
1. Move to position 1
2. Wait 3 seconds
3. Move to position 2
4. Wait 3 seconds
5. Call 'patrol' again (loop!)

**WARNING:** This creates an infinite loop. Use carefully!

**Stopping a Loop:**

Use the stop command:
```
?STOP
```

This breaks the loop.

**Practical Use:**

Looping is useful for:
- Patrol patterns
- Idle animations
- Periodic scanning
- Demo modes

But always have a way to stop it!

**Better Approach - Counted Sequences:**

Instead of infinite loops, create sequences with natural endpoints:
```
?CSpatrol3,;M115^;T3000,M116^;T3000,M115^;T3000,M116^;T3000,M115^;T3000,M100
```

This patrols 3 times with timer groups then stops naturally."

---

## 8.14 Debugging Timer Sequences

"How to troubleshoot timer sequences:

**Problem: Sequence runs too fast**

**Check:**
- Are your delays in milliseconds? `;T2` is 2ms, not 2 seconds
- Did you forget timer commands?
- Did you forget the comma after the timer value?

**Solution:**
- Use `;T2000,` for 2 seconds (note the comma!)
- Add timer commands: `;M115^;T2000,M116`

**Problem: Sequence runs too slow**

**Check:**
- Are delays too long?
- Are you accounting for actual servo movement time?

**Solution:**
- Reduce timer values: `;T3000,` → `;T1500,`
- Test with shorter delays and adjust

**Problem: Actions happen out of sync**

**Check:**
- Are timer commands in the right places?
- Are commands grouped correctly?
- Are you broadcasting vs unicasting?

**Solution:**
- Review timer group structure
- Add `***comments` to mark timer groups
- Use debug mode: `?DON`

**Problem: Commands execute but no delay**

**Check:**
- Missing comma after timer value?

**Solution:**
```
;T1000M115    // WRONG - no comma
;T1000,M115   // CORRECT - comma required
```

**Problem: Sequence stops partway through**

**Check:**
- Did you hit the 30-minute limit?
- Is there an error in the command chain?

**Solution:**
- Reduce timer values if exceeding limit
- Test command chain without timers first
- Use debug mode: `?DON`

**Debugging Technique:**

Add comments to mark timer groups:
```
?CStest,***group1^;M115^;T1000,***group2^M116^;T1000,***group3^M117
```

Test with: `;Ctest`

Watch debug output to see which timer group executes and when."

---

## 8.15 Real-World Choreography Examples

"Let's look at complete timed routines with timer groups:

**Example 1: Happy Greeting**
```
?CShello,;M310^***head turn^;T500,W3;S3TRACK1^M115^***happy sound and wave^;T2000,M311^***head nod^;T1000,M100^M300^***reset
```

4 timer groups, duration: ~3.5 seconds

**Example 2: Sad Reaction**
```
?CSsad,;M312^***dome droop^;T1000,W3;S3TRACK2^***sad sound^;T2000,M117^***body slump^;T1500,M100^M300^***reset
```

4 timer groups, duration: ~4.5 seconds

**Example 3: Searching Pattern**
```
?CSsearch,;M310^***look left^;T800,M311^***look right^;T800,M310^***back left^;T800,M312^***scan^;T2000,M300^***center
```

5 timer groups, duration: ~4.4 seconds of head movement

**Example 4: Alarm Mode**
```
?CSalarm,;W3;S3TRACK20^M320^***alarm sound and spin^;T500,M321^***reverse^;T500,M320^***spin^;T500,M321^***reverse^;T2000,M300^***stop
```

5 timer groups, duration: ~3.5 seconds of frantic movement

**Example 5: Bootup Sequence**
```
?CSboot,;W3;S3TRACK30^***bootup sound^;T1000,M315^***dome activate^;T500,M215^***plate activate^;T500,M115^***body activate^;T2000,M100^M200^M300^***all reset
```

5 timer groups, duration: ~4 seconds startup"

---

## 8.16 What We've Accomplished

"Let's review what we've learned:

✓ Understanding timer commands (`;T[ms],`)
✓ Understanding timer groups (commands grouped between timers)
✓ Correct timer syntax with comma separator
✓ Adding delays between command groups
✓ Creating timed sequences
✓ Storing timed sequences for reuse
✓ Multiple commands in a timer group (synchronized execution)
✓ Timing best practices (quick, medium, long pauses)
✓ Synchronizing multi-board actions
✓ Building complex choreography with timer groups
✓ Stopping timer sequences (`?STOP`)
✓ Common timing mistakes to avoid
✓ Combining timers with other features
✓ RC controller integration
✓ Looping sequences (with caution)
✓ Debugging timer sequences
✓ Real-world choreography examples

**You can now:**
- Add precise timing to any sequence
- Create realistic, well-paced animations
- Synchronize actions across multiple boards using timer groups
- Build complex choreographed routines
- Store and recall timed sequences from RC
- Debug and perfect your timing
- Create professional-looking movements with proper pacing"

---

## 8.17 Chapter Wrap-Up

"Excellent work! You've learned how to add timing and choreography to your WCB sequences using timer groups. This transforms simple commands into polished, professional animations.

In the next chapter, we'll explore PWM Passthrough - a powerful feature that lets you use RC receiver PWM signals to control servos through the WCB network. This is perfect for direct RC control with wireless distribution.

We'll learn how to:
- Connect RC receivers to the WCB
- Map PWM channels to remote boards
- Control remote servos with your RC transmitter
- Combine PWM with command sequences
- Troubleshoot PWM issues

Let's continue with PWM Passthrough and RC integration."

---

## Transition to Chapter 9

[FADE TO CHAPTER 9 TITLE CARD: "PWM Passthrough & RC Integration"]

---

## Notes for Recording

**Commands to Demonstrate:**
- Basic timer with groups: `;M115^;T1000,M116^;T500,M117`
- Stored timed sequence: `?CSwave,;M110^;T1000,W3;S3TRACK1`
- Multiple commands in a group: `;T1000,M115^M215^M315`
- Recall: `;Cwave`
- Stop: `?STOP`
- Complex choreography with multiple timer groups

**Key Points to Emphasize:**
- Comma after timer value is REQUIRED
- Commands between timers are a "timer group"
- All commands in a group execute together (fast)
- Then the delay happens
- Then the next group executes

**Visual Aids:**
- Timeline showing timer groups executing with delays between
- Milliseconds to seconds conversion chart
- Timer group diagram showing grouping
- Choreography flowchart with timer groups labeled

**Demonstrations Needed:**
- Simple timed sequence executing in real-time
- Multiple commands in one timer group (synchronized)
- Complex multi-board choreography
- Stopping a timer sequence mid-execution
- Side-by-side: with timers vs without timers
- RC controller triggering timed stored commands

**Screen Recordings:**
- Serial monitor showing timer commands executing
- Debug output showing timer groups progressing
- Multiple boards executing synchronized timer groups

**Physical Demonstrations:**
- Show servos moving with proper pauses between groups
- Show synchronized multi-board movements in one group
- Show cascade effect across boards with timer groups
- Show realistic choreography vs instant execution

**Timing Breakdown:**
- 8.1 Introduction: 45 seconds
- 8.2 Understanding: 2.5 minutes
- 8.3 First Timed Sequence: 2 minutes
- 8.4 Timers in Stored Commands: 2 minutes
- 8.5 Multiple Commands in Group: 2 minutes
- 8.6 Best Practices: 1.5 minutes
- 8.7 Multi-Board Sync: 2 minutes
- 8.8 Complex Choreography: 2 minutes
- 8.9 Stopping: 1 minute
- 8.10 Common Mistakes: 2 minutes
- 8.11 Combining Features: 1.5 minutes
- 8.12 RC Integration: 2 minutes
- 8.13 Looping: 1.5 minutes
- 8.14 Debugging: 1.5 minutes
- 8.15 Examples: 2 minutes
- 8.16 Accomplishments: 45 seconds
- 8.17 Wrap-up: 30 seconds

**Total: ~26 minutes** (can be condensed to 10-12 by combining examples, faster demonstrations, and shorter sections on mistakes/debugging)