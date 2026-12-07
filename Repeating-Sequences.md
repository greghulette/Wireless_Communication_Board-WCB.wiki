# Repeating Sequences — `;R`

> **Firmware:** `;R` is in the firmware built from the **`storage-8mb`** test branch. It is not in a release yet; on
> released firmware `;R` answers `Invalid Serial Command`. Flash the test branch from its Config Tool:
> <https://greghulette.github.io/Wireless_Communication_Board-WCB/dev/storage-8mb/Wizard/>

`;R` runs a [stored sequence](Stored-Commands) again and again: now, then every so many milliseconds, until a
[variable](Variables-and-Conditionals) says to stop or a set number of runs is reached. Each run is a fresh run of the
sequence, so the `IF`s inside it see your variables **as they are at that moment**.

Typical uses:
- **Polling a device until it answers:** ask a lift whether it is down every 0.4 s, and stop when it says yes.
- **Waiting for a flag:** keep checking a variable that another sequence, a button or a sensor sets.
- **A pulse:** flash a light or nudge a servo every few seconds, a fixed number of times.

---

## Table of Contents
- [Quick Start](#quick-start)
- [The command](#the-command)
- [How a repeat runs](#how-a-repeat-runs)
- [Stopping, restarting and listing](#stopping-restarting-and-listing)
- [Rules and limits](#rules-and-limits)
- [Example: wait for a lift to come down](#example-wait-for-a-lift-to-come-down)
- [In the Config Tool](#in-the-config-tool)
- [Messages](#messages)
- [Command summary](#command-summary)

---

## Quick Start

```
?SEQ,SAVE,poll,;V,checks,INC^;S1STATUS?   // the sequence to repeat: count, and ask a device on Serial 1
;V,ready,0                                // not ready yet
;Rpoll,500,10,UNTIL,ready=1               // run 'poll' now, then every 0.5 s, at most 10 times, until ready=1
;V,ready,1                                // set from anywhere: the repeat ends before its next run
```

The serial monitor shows the repeat start and end:

```
[REPEAT] 'poll' started: every 500 ms, at most 10 passes, until ready=1.
[REPEAT] 'poll' ended after 4 pass(es): UNTIL ready=1 holds.
```

---

## The command

```
;R<key>,<ms>,<max>[,UNTIL,<condition>]
```

| Part | Meaning |
|---|---|
| `<key>` | The stored sequence to repeat (case-sensitive, like every sequence name) |
| `<ms>` | Time between runs: **100** ms to **1,800,000** ms (30 minutes) |
| `<max>` | The most runs: **1** to **10,000**. Required, so a repeat always ends |
| `UNTIL,<condition>` | Optional. Stop as soon as the condition holds. Same conditions as [`IF`](Variables-and-Conditionals#conditional-execution--if): `ready=1`, `count>=5`, `a=1,AND,b!=0`. The value on the right is a whole number, or `true` / `false` (read as 1 / 0, as `;V` stores them) |

`;R` is a `;` runtime command, like `;C`. It works typed on the serial monitor, inside a stored sequence or a timer
chain, and routed to another board with `;W`.

---

## How a repeat runs

- **The first run is immediate.** After that, one run every `<ms>`.
- **Each run is fresh.** A run of the repeat is exactly what `;C<key>,L` does: the board reads the sequence from the
  start, so its `IF`s are decided at that run. That is what a single sequence can't do: an `IF` is decided once, when
  the sequence starts ([Variables & Conditionals](Variables-and-Conditionals#limitations)).
- **`UNTIL` is checked before every run,** the first one included. Once it holds, the repeat ends without running
  again. If it already holds when you start the repeat, nothing runs.
- **A repeat runs on the board that received it.** Unlike `;C`, it does not fan out to other boards. To start one on
  another board, route it: `;W2,;Rpoll,500,10`. The repeated sequence's own commands still go wherever they are
  addressed (`;W`, serial ports, broadcasts).
- **Up to 4 repeats** run at the same time on a board.
- **A reboot ends every repeat.** Nothing about them is saved.
- Runs pause for a moment while the board changes radio channel or is about to restart. A paused run is not made up
  later; the next one comes `<ms>` after it.
- **A run waits while the board is busy.** If the board's command queue doesn't have room for the whole sequence when
  a run is due, the run waits until it does. It isn't skipped or counted, and `;R` shows it waiting.
- **`UNTIL` is not checked after the last run.** The repeat ends as soon as its last run starts.

---

## Stopping, restarting and listing

| Command | What it does |
|---|---|
| `;Rpoll,STOP` | Stop repeating `poll` |
| `;R,STOP` | Stop every repeat on this board |
| `;R` | List the repeats running: their interval, runs so far, and time to the next run |
| `;Rpoll,…` again | **Restart** it with the new interval and count. A second press of a button restarts the repeat instead of starting a second one |

A stop works from anywhere, the repeated sequence included. A sequence can end its own repeat as soon as it sees what it
was waiting for: `IF,liftdown=1^;Rpoll,STOP`.

**`?STOP` stops everything:** the sequence with delays (`;t`) that is running, and every repeat on the board. Each
repeat says `[REPEAT] 'poll' ended after 3 pass(es): stopped (?STOP).` One exception: a `?STOP` inside the repeated
sequence itself stops only the delays, and the repeat carries on. That lets a repeated sequence start with `?STOP` to
clear what its previous run left. `;Rpoll,STOP` and `;R,STOP` end repeats only, not the delays a run has already
started.

---

## Rules and limits

The board refuses these when the repeat starts. It prints one line saying why, and nothing runs:

- **The sequence must exist** on this board.
- **The interval and count must be in range** (100 ms to 30 minutes; 1 to 10,000 runs).
- **`UNTIL` must be a condition.** A typo is refused at the start, not run to `<max>`: `UNTIL,ready` (no operator),
  `UNTIL,ready==1` (the operator is a single `=`), `UNTIL,ready=yes` (not a number or `true`/`false`).
- **A sequence can't repeat itself** from inside its own run.
- **A repeated sequence can't start a repeat,** and neither can a sequence it calls, or a delayed step of either. Two
  repeats could otherwise keep restarting each other forever. That holds in the last run too, and after the repeat has
  stopped. Stopping is still allowed.
- **At most 4** at a time. Stop one first.

Also keep in mind:

- **Don't put `;t` delays in the repeated sequence.** A board runs one timed chain at a time, so a run that has delays
  replaces whatever timed chain is running then. That might be the sequence that started the repeat. Use the repeat's
  `<ms>` for the timing; the board warns when a repeated sequence has delays of its own.
- **Commands after the `;R` don't wait for the repeat.** In a timed sequence, the steps after the `;R` fire at their
  own times while the repeat carries on. Anything that should happen after the repeat ends goes in the repeated
  sequence, behind an `IF`.
- **Each run reads the sequence from the board's storage,** so very short intervals cost the board time. That is why
  the interval starts at 100 ms.

---

## Example: wait for a lift to come down

A lift reports whether it is down when asked. Without `;R`, waiting for it means pasting the same three steps twenty
times with a delay between each. With `;R`:

```
// One check: act on the last answer, then ask again
?SEQ,SAVE,liftstep,;Cliftact,L^;Cliftask,L

// The retract: lower the lift, wait 1.5 s, then check every 0.4 s, at most 20 times, until it says it is down
?SEQ,SAVE,retract,;V,liftdown,0^;wLifter,#DOWN^;t1500^;Rliftstep,400,20,UNTIL,liftdown=1
```

`liftask` asks the lift, and whatever reads the lift's answer sets `liftdown`. `liftact` holds whatever should happen
when the lift is down, behind `IF,liftdown=1`. If the lift never says it is down, the repeat stops after 20 checks.

---

## In the Config Tool

**In the sequence text editor,** type `;R…` as a line of the sequence, like any other command.

**In the timeline ([Sequence Builder](Sequence-Builder)):**
1. Save the sequence you want repeated as its own row, with no delays in it.
2. Open the sequence that should start the repeat, and put the playhead where the repeat begins.
3. In the library, open **WCB · Actions → Repeat**, or type *repeat* in **Search commands…**. It has four commands:

   | Command | Fields | Writes |
   |---|---|---|
   | **Repeat a sequence** | Sequence (suggested from the boards loaded in the tool, each marked with its board; or type a name), Every (ms), At most (runs) | `;Rliftstep,400,20` |
   | **Repeat a sequence until a condition holds** | The same, plus **Until** (a condition, as in `IF`) | `;Rliftstep,400,20,UNTIL,liftdown=1` |
   | **Stop repeating a sequence** | Sequence | `;Rliftstep,STOP` |
   | **Stop every repeat** | none | `;R,STOP` |

4. Click the command, fill in its fields, and press **Add at** — or drag its preview onto the timeline. The step goes in
   the **Sequences** lane, and selecting it later shows the same fields in the inspector.
5. The builder checks the step as you edit it: it is an **error** (Apply is blocked) when a number is out of range or
   the sequence would repeat itself, and it **warns** when the repeated sequence is not on this board or has delays of
   its own.

You can also type the command yourself: **+ Custom**, then the text in *Command text*. The builder reads it the same
way and fills the fields in.

The **Repeat** commands are in the Config Tool from the `storage-8mb` test branch (linked at the top of this page).
NaviCore's config tool does not list them yet.

---

## Messages

| Message | Meaning |
|---|---|
| `[REPEAT] 'poll' started: every 500 ms, at most 10 passes, until ready=1.` | Running. A *pass* is one run |
| `[REPEAT] 'poll' restarted: …` | It was already running; it starts over with the new numbers |
| `[REPEAT] 'poll' ended after 10 pass(es): its most passes.` | Reached `<max>` |
| `[REPEAT] 'poll' ended after 4 pass(es): UNTIL ready=1 holds.` | The condition came true |
| `[REPEAT] 'poll' ended after 3 pass(es): stopped.` | `;Rpoll,STOP` (or `stopped (;R,STOP)`, or `stopped (?STOP)`) |
| `[REPEAT] 'poll' ended after 2 pass(es): a pass did not run (the line above says why).` | The sequence was deleted |
| `[REPEAT] 'poll' ended after 2 pass(es): its sequence is too big for the command queue.` | It has more than 200 commands. Split it with `;T`, or into smaller sequences |
| `[REPEAT] 'poll': UNTIL ready=1 already holds - no passes.` | Nothing to wait for |
| `No command stored under key: 'poll'` | No such sequence on this board |
| `[REPEAT] The interval is 100 to 1800000 ms, not '50' - 'poll' not started.` | Interval out of range |
| `[REPEAT] The most passes is 1 to 10000, not '0' - 'poll' not started.` | `<max>` out of range |
| `[REPEAT] UNTIL ready is not a condition - 'poll' not started.` | The line above it (`[VAR] IF: …`) says what is wrong |
| `[REPEAT] 'poll' cannot repeat itself from inside its own run - not started.` | The sequence holds a `;R` of itself |
| `[REPEAT] 'outer' is repeating, and a repeated sequence cannot start a repeat - 'poll' not started.` | A repeat's sequence tried to start another repeat |
| `[REPEAT] This ;R comes from a repeat's pass, and a repeated sequence cannot start a repeat - 'poll' not started.` | The same, from a repeat that has already ended (its last run, or a delayed step) |
| `[REPEAT] 4 repeats are running already; stop one first (;R<key>,STOP) - 'poll' not started.` | The board's limit |
| `[REPEAT] 'poll' has delays of its own (;t): …` | A warning: see [Rules and limits](#rules-and-limits) |
| `[REPEAT] No repeats running.` | Answer to `;R` or `;R,STOP` when nothing runs |

---

## Command summary

| Command | Purpose |
|---|---|
| `;R<key>,<ms>,<max>` | Run `<key>` now, then every `<ms>`, `<max>` times |
| `;R<key>,<ms>,<max>,UNTIL,<cond>` | The same, ending as soon as `<cond>` holds |
| `;R<key>,STOP` | Stop repeating `<key>` |
| `;R,STOP` | Stop every repeat |
| `?STOP` | Stop every repeat and the running delays (`;t`) |
| `;R` | List the repeats running |

See also: [Stored Commands](Stored-Commands) · [Variables & Conditionals](Variables-and-Conditionals) ·
[Timer Commands](Timer-Commands) · [Sequence Builder](Sequence-Builder) · [Command Reference](Command-Reference).
