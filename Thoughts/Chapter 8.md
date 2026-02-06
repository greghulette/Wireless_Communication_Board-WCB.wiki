# Chapter 8: Timer Commands & Sequencing - Script

**Target Duration:** 8-10 minutes

---

## 8.1 Introduction

"So far, all our command sequences execute as fast as possible - milliseconds apart. That's great for some things, but what if you want a servo to move, THEN wait 2 seconds, THEN play a sound?

That's where Timer Commands come in.

In this chapter, we'll learn how to:
- Add delays between commands
- Create timed sequences with precise timing
- Synchronize actions across multiple boards
- Build choreographed routines with proper pacing
- Stop and control timer sequences
- Store timed sequences for reuse

Timer commands give you the 'pause' button you need to create realistic, well-paced animations and sequences. Let's learn how to use them."

---

## 8.2 Understanding Timer Commands

"Timer commands add delays to your command chains.

**The Problem Without Timers:**

Look at this sequence:
```
;M115^;W3;S3TRACK10^;M210
```

All three commands execute almost instantly:
- Maestro 1 script 15 starts
- Sound plays via Marcduino
- Maestro 2 script 10 starts

Everything happens at once - no pausing, no timing control.

**The Solution With Timers:**

Add timer commands to create delays:
```
;M115^;T2000^;W3;S3TRACK10^;T1000^;M210
```

Now:
1. Maestro 1 script 15 starts
2. **Wait 2000 milliseconds (2 seconds)**
3. Sound plays via Marcduino
4. **Wait 1000 milliseconds (1 second)**
5. Maestro 2 script 10 starts

Perfect choreography with controlled timing!

**Timer Command Syntax:**
```
;T[milliseconds]
```
- `;T` = Timer command prefix
- `[milliseconds]` = Delay duration in milliseconds

**Examples:**
```
;T500      // Wait 500ms (half second)
;T1000     // Wait 1 second
;T2000     // Wait 2 seconds
;T5000     // Wait 5 seconds
```

**Important Limits:**
- Maximum delay: 30 minutes (1,800,000 milliseconds)
- Delays longer than 30 minutes are automatically capped
- Timer sequences run in the background - they don't block other commands"

---

## 8.3 Your First Timed Sequence

"Let's create a simple timed sequence.

**Example: Wave and Sound**

We want to:
1. Wave (servo movement)
2. Wait 1 second
3. Play a sound

**Without Timer:**
```
;M110^;W3;S3TRACK1
```
Both happen instantly.

**With Timer:**
```
;M110^;T1000^;W3;S3TRACK1
```

Let's test it on WCB1:
```
;M110^;T1000^;W3;S3TRACK1
```

Watch what happens:
1. Maestro script 10 triggers (servo waves)
2. **Pause for 1 second**
3. Sound plays on WCB3

Perfect timing!

**Example 2: Multi-Step Sequence**

Let's build a more complex sequence:
```
;M115^;T500^;M210^;T500^;M315^;T1000^;W3;S3TRACK5
```

This creates:
1. WCB1 Maestro script 15
2. Wait 500ms
3. WCB2 Maestro script 10
4. Wait 500ms
5. WCB3 Maestro script 15
6. Wait 1 second
7. Play sound on WCB3

Cascading servo movements with a sound finale!"

---

## 8.4 Timer Commands in Stored Commands

"Timer commands are especially powerful when combined with stored commands.

**Example: Stored Timed Sequence**

Create a 'scared' reaction with timing:
```
?CSscared,;M120^;T200^;M121^;T300^;W3;S3TRACK15^;T500^;M320
```

This creates a scared sequence:
1. Body servo script 20 (recoil)
2. Wait 200ms
3. Body servo script 21 (shake)
4. Wait 300ms
5. Scream sound
6. Wait 500ms
7. Dome servo script 20 (look around)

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
?CSdance,;M115^;T800^;M116^;T800^;M115^;T1000^;W3;S3TRACK10^;T500^;M210^;T500^;M315
```

This creates a multi-board dance:
- Move → pause → move → pause → move
- Sound in the middle
- Dome movements at the end
- All perfectly timed

Trigger with: `;Cdance`"

---

## 8.5 Timing Best Practices

"Here are guidelines for choosing timing values:

**Quick Actions (100-500ms):**
- Rapid servo movements
- Quick reactions
- Fast sequences
- Blinking effects

Example:
```
;M110^;T200^;M111^;T200^;M110
```
Quick back-and-forth movement.

**Medium Pauses (500-1500ms):**
- Normal servo movements
- Natural pausing
- Standard choreography
- Sound + movement coordination

Example:
```
;M115^;T1000^;W3;S3TRACK5
```
Servo moves, then sound.

**Long Pauses (1500-5000ms):**
- Dramatic pauses
- Waiting for servo to complete
- Building suspense
- Long movements

Example:
```
;W3;S3TRACK20^;T3000^;M120
```
Long sound, then reaction.

**Very Long Pauses (5000ms+):**
- Waiting for long sounds
- Timed routines
- Patrol patterns
- Periodic actions

Example:
```
;M115^;T10000^;M116
```
Move, wait 10 seconds, move again.

**Testing Timing:**
Start with longer delays and reduce until it feels right. It's easier to shorten than to figure out what's too short."

---

## 8.6 Synchronizing Multi-Board Actions

"Timer commands let you synchronize actions across multiple boards.

**Example: Synchronized Movement**

You want all three boards to move servos simultaneously, then all stop simultaneously:

```
;M115^;M215^;M315^;T2000^;M100^;M200^;M300
```

Here's what happens:
1. All three Maestro scripts (15, 15, 15) trigger at once
2. Wait 2 seconds (while servos move)
3. All three Maestro scripts (00, 00, 00) trigger at once (stop/reset)

Perfect synchronization!

**Example: Cascade Effect**

You want servos to trigger in sequence with delays between:

```
;M115^;T500^;M215^;T500^;M315
```

This creates:
1. WCB1 servo moves
2. Wait 500ms
3. WCB2 servo moves
4. Wait 500ms
5. WCB3 servo moves

Wave effect across the boards!

**Example: Sound with Synchronized Reactions**

```
;W3;S3TRACK10^;M115^;M215^;M315^;T3000^;M100^;M200^;M300
```

1. Sound plays
2. All boards react with servo movements
3. Wait 3 seconds
4. All boards reset

Everything stays synchronized."

---

## 8.7 Complex Choreography Example

"Let's build a complex timed routine from scratch.

**Goal: 'Surprised' Reaction**

We want:
1. Head turns quickly (WCB3 dome)
2. Body leans back (WCB1)
3. Brief pause
4. Gasp sound
5. Head tilts (WCB3)
6. Body straightens (WCB1)
7. Dome spins (WCB3)
8. Everything resets

**Building It:**

```
?CSsurprised,***head turn^;M310^***body lean^;M115^;T300^***gasp^;W3;S3TRACK8^;T500^***head tilt^;M311^***straighten^;M110^;T200^***spin^;M312^;T2000^***reset all^;M100^;M300
```

Let's break it down:
- `;M310` = Dome turn (WCB3)
- `;M115` = Body lean (WCB1)
- `;T300` = Brief pause
- `;W3;S3TRACK8` = Gasp sound
- `;T500` = Pause
- `;M311` = Dome tilt (WCB3)
- `;M110` = Body straighten (WCB1)
- `;T200` = Quick pause
- `;M312` = Dome spin (WCB3)
- `;T2000` = Wait for completion
- `;M100^;M300` = Reset body and dome

Trigger it:
```
;Csurprised
```

The entire choreographed sequence plays perfectly!"

---

## 8.8 Stopping Timer Sequences

"What if you trigger a timed sequence and want to stop it?

**Stop Command:**
```
?STOP
```

This immediately halts any running timer sequence.

**Example:**

Start a long sequence:
```
;M115^;T5000^;M116^;T5000^;M117
```

This will run for 10+ seconds. But if you type:
```
?STOP
```

The timer sequence stops immediately. Whatever commands already executed stay executed, but future timed commands are cancelled.

**When to Use Stop:**
- Testing sequences
- Emergency stop
- Changing your mind mid-sequence
- Debugging timing issues

**Important:** Stop only affects timer sequences. Regular commands (without `;T` delays) execute instantly and can't be stopped."

---

## 8.9 Common Timer Mistakes

"Here are common mistakes and how to avoid them:

**Mistake 1: Timer Without Commands After**

```
;M115^;T1000
```

This waits 1 second... then does nothing. Always have commands after your timer.

**Correct:**
```
;M115^;T1000^;M116
```

**Mistake 2: Forgetting Milliseconds**

```
;M115^;T2^;M116
```

This waits 2 milliseconds (basically instant), not 2 seconds. Use `;T2000` for 2 seconds.

**Mistake 3: Too Many Short Delays**

```
;M115^;T50^;M116^;T50^;M117^;T50^;M118
```

Very short delays (under 100ms) can be unreliable. Combine actions or use slightly longer delays.

**Better:**
```
;M115^;T200^;M116^;T200^;M117^;T200^;M118
```

**Mistake 4: Exceeding Maximum Delay**

```
;M115^;T2000000^;M116
```

This tries to wait 2,000,000 milliseconds (33 minutes), but the limit is 30 minutes. The WCB will cap it at 1,800,000ms.

**Mistake 5: Not Accounting for Servo Movement Time**

```
;M115^;T500^;M116
```

If script 15 moves servos slowly, they might still be moving when script 16 starts. Watch your sequences and adjust timing to match actual movement duration.

**Best Practice:** Test with longer delays first, then reduce until timing feels right."

---

## 8.10 Combining Timers with Other Features

"Timer commands work with all WCB features.

**Timers + Stored Commands:**
```
?CSwave,;M110^;T1000^;W3;S3TRACK1
;Cwave
```

**Timers + Chaining:**
```
;Cwave^;T2000^;Cnod^;T2000^;Cdance
```
Execute stored commands with pauses between.

**Timers + Unicast:**
```
;W1;M115^;T1000^;W2;M215^;T1000^;W3;M315
```
Trigger boards in sequence with delays.

**Timers + Maestro Commands:**
```
;M05^;T100^;M05^;T100^;M05
```
Trigger script 5 on all Maestros with delays between.

**Timers + Serial Port Commands:**
```
;S1test^;T500^;S2test^;T500^;S3test
```
Test serial ports with delays.

**Timers + Comments:**
```
;M115^***move body^;T1000^***wait 1 sec^;W3;S3TRACK10^***sound
```
Document timing in stored commands."

---

## 8.11 RC Controller Integration with Timers

"Timer commands are perfect for RC controller choreography.

**Example Setup:**

On your RC controller, program buttons to trigger stored sequences:
- Button 1: `;Cwave`
- Button 2: `;Cnod`
- Button 3: `;Cscared`
- Button 4: `;Csurprised`

On WCB1, store timed sequences:
```
?CSwave,;M110^;T1000^;W3;S3TRACK1^;T500^;M100
?CSnod,;M111^;T300^;M112^;T300^;M111^;T300^;M100
?CSscared,;M120^;T200^;W3;S3TRACK15^;T500^;M121^;T1000^;M100
?CSsurprised,;M310^;M115^;T300^;W3;S3TRACK8^;T500^;M311^;M110
```

Now:
- Press button 1 → Wave animation with sound (2.5 seconds)
- Press button 2 → Three-part nod (1.2 seconds)
- Press button 3 → Scared reaction with scream (1.7 seconds)
- Press button 4 → Surprised reaction with gasp (0.8 seconds)

All perfectly timed, all triggered from your RC!

**Update Timing Without Touching RC:**

Scared reaction too fast? Update it:
```
?CSscared,;M120^;T500^;W3;S3TRACK15^;T1000^;M121^;T1500^;M100
```

Press button - new timing! No RC reprogramming needed."

---

## 8.12 Advanced: Looping Sequences

"Can you create a sequence that repeats? Not directly, but you can use stored commands creatively.

**Pseudo-Loop with Stored Commands:**

Create a sequence that calls itself at the end:
```
?CSpatrol,;M115^;T3000^;M116^;T3000^;Cpatrol
```

This creates:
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
?CSpatrol3,;M115^;T3000^;M116^;T3000^;M115^;T3000^;M116^;T3000^;M115^;T3000^;M100
```

This patrols 3 times then stops naturally."

---

## 8.13 Debugging Timer Sequences

"How to troubleshoot timer sequences:

**Problem: Sequence runs too fast**

**Check:**
- Are your delays in milliseconds? `;T2` is 2ms, not 2 seconds
- Did you forget timer commands? `;M115^;M116` has no delays

**Solution:**
- Use `;T2000` for 2 seconds
- Add timer commands: `;M115^;T2000^;M116`

**Problem: Sequence runs too slow**

**Check:**
- Are delays too long?
- Are you accounting for actual servo movement time?

**Solution:**
- Reduce timer values: `;T3000` → `;T1500`
- Test with shorter delays and adjust

**Problem: Actions happen out of sync**

**Check:**
- Are timer commands in the right places?
- Are you broadcasting vs unicasting?

**Solution:**
- Review command order
- Add `***comments` to track what should happen when

**Problem: Sequence stops partway through**

**Check:**
- Did you hit the 30-minute limit?
- Is there an error in the command chain?

**Solution:**
- Reduce timer values if exceeding limit
- Test command chain without timers first
- Use debug mode: `?DON`

**Debugging Technique:**

Add comments and test in pieces:
```
?CStest,***part1^;M115^;T1000^***part2^;M116^;T1000^***part3^;M117
```

Test with: `;Ctest`

Watch debug output to see which part executes and when."

---

## 8.14 Real-World Choreography Examples

"Let's look at complete timed routines:

**Example 1: Happy Greeting**
```
?CShello,;M310^***head turn^;T500^;W3;S3TRACK1^***happy sound^;M115^***body wave^;T2000^;M311^***head nod^;T1000^;M100^;M300^***reset
```

Duration: ~3.5 seconds of choreography

**Example 2: Sad Reaction**
```
?CSsad,;M312^***dome droop^;T1000^;W3;S3TRACK2^***sad sound^;T2000^;M117^***body slump^;T1500^;M100^;M300^***reset
```

Duration: ~4.5 seconds

**Example 3: Searching Pattern**
```
?CSsearch,;M310^***look left^;T800^;M311^***look right^;T800^;M310^***back left^;T800^;M312^***scan^;T2000^;M300^***center
```

Duration: ~4.4 seconds of head movement

**Example 4: Alarm Mode**
```
?CSalarm,;W3;S3TRACK20^***alarm sound^;M320^***spin^;T500^;M321^***reverse^;T500^;M320^***spin^;T500^;M321^***reverse^;T2000^;M300^***stop
```

Duration: ~3.5 seconds of frantic movement

**Example 5: Bootup Sequence**
```
?CSboot,;W3;S3TRACK30^***bootup sound^;T1000^;M315^***dome activate^;T500^;M215^***plate activate^;T500^;M115^***body activate^;T2000^;M100^;M200^;M300^***all reset
```

Duration: ~4 seconds startup"

---

## 8.15 What We've Accomplished

"Let's review what we've learned:

✓ Understanding timer commands (`;T[ms]`)
✓ Adding delays between commands
✓ Creating timed sequences
✓ Storing timed sequences for reuse
✓ Timing best practices (quick, medium, long pauses)
✓ Synchronizing multi-board actions
✓ Building complex choreography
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
- Synchronize actions across multiple boards
- Build complex choreographed routines
- Store and recall timed sequences from RC
- Debug and perfect your timing
- Create professional-looking movements"

---

## 8.16 Chapter Wrap-Up

"Excellent work! You've learned how to add timing and choreography to your WCB sequences. This transforms simple commands into polished, professional animations.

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
- Basic timer: `;M115^;T1000^;M116`
- Stored timed sequence: `?CSwave,;M110^;T1000^;W3;S3TRACK1`
- Recall: `;Cwave`
- Stop: `?STOP`
- Multi-step: `;M115^;T500^;M210^;T500^;M315`
- Complex choreography example

**Visual Aids:**
- Timeline showing command execution with delays
- Milliseconds to seconds conversion chart
- Synchronization diagram (multi-board timing)
- Choreography flowchart

**Demonstrations Needed:**
- Simple timed sequence executing in real-time
- Complex multi-board choreography
- Stopping a timer sequence mid-execution
- Side-by-side comparison: with timers vs without timers
- RC controller triggering timed stored commands

**Screen Recordings:**
- Serial monitor showing timer commands executing
- Debug output showing timing progression
- Multiple boards executing synchronized sequences

**Physical Demonstrations:**
- Show servos moving with proper pauses
- Show synchronized multi-board movements
- Show cascade effect across boards
- Show realistic choreography vs instant execution

**Timing Breakdown:**
- 8.1 Introduction: 45 seconds
- 8.2 Understanding: 2 minutes
- 8.3 First Timed Sequence: 2 minutes
- 8.4 Timers in Stored Commands: 2 minutes
- 8.5 Best Practices: 1.5 minutes
- 8.6 Multi-Board Sync: 2 minutes
- 8.7 Complex Choreography: 2 minutes
- 8.8 Stopping: 1 minute
- 8.9 Common Mistakes: 2 minutes
- 8.10 Combining Features: 1.5 minutes
- 8.11 RC Integration: 2 minutes
- 8.12 Looping: 1.5 minutes
- 8.13 Debugging: 1.5 minutes
- 8.14 Examples: 2 minutes
- 8.15 Accomplishments: 45 seconds
- 8.16 Wrap-up: 30 seconds

**Total: ~24 minutes** (can be condensed to 10-12 by combining examples, faster demonstrations, and shorter sections on mistakes/debugging)