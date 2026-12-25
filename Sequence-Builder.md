# Sequence Builder

**Lay a stored sequence out on a timeline.** The Sequence Builder is the [Config Tool](Config-Tool)'s timeline editor for one [stored sequence](Stored-Commands). Drag commands from a library of droid devices onto a timeline, place each one to the millisecond, watch the timing play back, then apply it. The builder writes the `;T` delays for you.

What it makes is an ordinary stored sequence. It goes to the board the same way a sequence you type does — **SAVE/UPDATE**, **TEST** or **Push Config** — so it works with any WCB firmware.

---

## Table of Contents
- [Opening It](#opening-it)
- [The Screen](#the-screen)
- [Adding Commands](#adding-commands)
- [Placing and Moving Steps](#placing-and-moving-steps)
- [Where a Command Goes](#where-a-command-goes)
- [Lining Up With Other Sequences](#lining-up-with-other-sequences)
- [Previewing and Testing](#previewing-and-testing)
- [Saving It](#saving-it)
- [Warnings](#warnings)
- [How the Timeline Becomes a Sequence](#how-the-timeline-becomes-a-sequence)
- [Opening a Sequence You Typed](#opening-a-sequence-you-typed)
- [The Timing Strip](#the-timing-strip)
- [The Command Library](#the-command-library)
- [Keyboard and Mouse](#keyboard-and-mouse)
- [Troubleshooting](#troubleshooting)
- [Related Topics](#related-topics)

---

## Opening It

The builder lives in each board's **Stored Sequences** section in the Config Tool:

| To | Do this |
|---|---|
| Build a **new** sequence | Press **+ Timeline** in the Stored Sequences header |
| Open an **existing** sequence | Press **TIMELINE** on its row, or click the [timing strip](#the-timing-strip) under its commands |

It opens over the page. **✕** or **Cancel** closes it and leaves the row as it was.

> **📝 Intellex users:** the builder comes with the Config Tool. Press **Update tools** (Intellex 0.2.2 or later) to get it.

---

## The Screen

![The Sequence Builder with a sequence open: the library on the left, a lane each for Maestro 1, the MP3 Trigger and the FlthyHPs on Serial 3, and the sequence it makes in the footer](Images/Sequence_Builder/01-Builder.png)

| Part | What it is |
|---|---|
| **Header** | The board, the sequence's **Key** (its name, up to 15 characters), **Shortcuts** and ✕ |
| **Library** *(left)* | Every command you can add, grouped by device, with a search box |
| **Toolbar** | **▶ Preview**, **⏮** (playhead to 0), the playhead's time, **⇆ Line up with…**, **+ Custom**, **+ Note**, **Snap**, zoom **−** / **+**, **Fit**, undo **↶** and redo **↷** |
| **Timeline** | One lane per device, a ruler in seconds, and the playhead |
| **Inspector** *(under the timeline)* | The selected step's settings, or tools for the playhead when nothing is selected |
| **Footer** | The sequence as the board will store it, its size (`N / 3,999 characters`), the [warnings](#warnings), and **Cancel**, **Save & Test**, **Apply to sequence** |

**Every device gets its own lane** — Maestro 1, the MP3 Trigger, WLED 2, the FlthyHPs on Serial 3, Sequences, Variables, and so on — and its own colour, which it also wears in the library and in the row's timing strip. Lanes and steps are always labelled, so you never have to tell devices apart by colour alone.

**A step fires at its dot.** Each step has a dot exactly at the moment it fires; the box beside it is only its label. A step that starts a sequence with delays of its own, or that runs for a set time (a FlthyHPs or PSI Pro effect with **Runs for**), also draws a hatched bar for how long it lasts.

The builder follows the Config Tool's light or dark theme.

---

## Adding Commands

**From the library:**

1. Find the command — open a device's section, or type in **Search commands…** (a search opens every section with a match).
2. **Click it.** Its fields open, with a live preview of the command it makes and a **Send to** choice ([below](#where-a-command-goes)).
3. Fill in the fields and press **Add at** *(the playhead's time)* — or drag the preview onto the timeline where you want it.

![A search for "play track" in the library, and the new MP3 Trigger step selected in the inspector with its Track field, Send to, IF and Note](Images/Sequence_Builder/02-Adding-a-Command.png)

You can also **drag a command straight from the list** onto the timeline. Either way the new step is selected and the library goes back to the list as it was, so you can finish the step in the inspector and pick the next one.

**Your own command:** **+ Custom** adds a step at the playhead with an empty **Command text**: type any WCB command.

**A note:** **+ Note** adds a note to the timeline at the playhead — "dome opens", "music starts". It's stored in the sequence as a `***` comment, which the board skips.

**Changing a step's command:** select it, press **Change…** in the inspector, then pick the new command in the library. It replaces the step and keeps its time.

---

## Placing and Moving Steps

| To | Do this |
|---|---|
| Move a step | Drag it. It lands on the **Snap** grid (off, 1, 5, 10, 25, 50, 100, 250, 500 or 1000 ms); hold **Alt** to place it to the millisecond |
| Set an exact time | Type it in the inspector's **Time** (ms), or use **−100 −10 −1 +1 +10 +100** |
| Nudge | **←** / **→** 10 ms, with **Shift** 100 ms, with **Alt** 1 ms |
| Select several | **Shift**-click, or **Ctrl+A** for all |
| Copy and paste | **Ctrl+C**, then **Ctrl+V** pastes at the playhead |
| Duplicate / remove | **Ctrl+D** / **Del**, or the inspector's **Duplicate** / **Remove** |
| Move the playhead | Click the ruler or an empty spot |

**Steps stick to each other.** A step you drag snaps to another step, a step of a sequence you're [lining up with](#lining-up-with-other-sequences), a note or the playhead when it comes within a few pixels; a dashed line shows what it stuck to.

**Steps at the same time** run in the order they're listed. The inspector shows *order at this time 1/3*, with **↑** and **↓** to change it.

**With two or more steps selected** the inspector offers:

![Three steps aligned at 1.000 s, with Align, space evenly, Move by and First one to the playhead in the inspector](Images/Sequence_Builder/03-Align.png)

| Button | Does |
|---|---|
| **Align** — **to first** / **to last** / **to playhead** | Puts every selected step at the time of the earliest, of the latest, or of the playhead. They keep the order they were in |
| **space evenly** *(three or more)* | Keeps the first and last where they are and spaces the ones between equally |
| **Move by** … **Later** / **Earlier** | Shifts them all by that many ms |
| **First one to the playhead** | Moves them together, spacing kept, so the first sits at the playhead |

**With nothing selected** the inspector works at the playhead: **Insert gap** pushes every step at or after it later by the gap you set, **Close gap** pulls the steps after it earlier (never past the playhead), and **Select after playhead** selects everything from there on.

Every change is one **undo** step (**Ctrl+Z**; redo **Ctrl+Y**).

---

## Where a Command Goes

Each step has a **Send to**. What it offers depends on the command.

**A WCB command** — Maestro (`;M`), MP3 Trigger (`;A`), DFPlayer (`;D`), HCR (`;H`), WLED (`;L`), variables (`;V`), a `?` setting:

| Send to | Written as |
|---|---|
| **Auto: the board that has the device** *(default)* | The command as it is — the board routes it to wherever that Maestro, sound board or WLED lives |
| **Run it on WCB n** | `;W<n>,<command>` |

> **💡 Leave WLED commands on Auto.** A `;L<id>` finds its WLED by ID wherever it's wired.

**A device's own text** — FlthyHPs, PSI Pro, Magic Panels, AstroPixels, raw HCR `<…>` strings, serial text — goes out a serial port:

| Send to | Written as |
|---|---|
| **This board · Serial p** | `;S<p><text>` |
| **WCB n · Serial p** | `;W<n>,;S<p><text>` |
| **Serial 0 (USB)** | `;S0<text>` — printed on that board's USB port |
| **Every port, every board (broadcast)** | the text on its own, which the board [broadcasts](Broadcast) |
| **Every port on WCB n** | `;W<n>,<text>` |

**A new device step goes to the port labelled for that device**, on any board the Config Tool has loaded — so label your ports (**Serial Ports → Label**, e.g. "Flthy HP Controller") and the builder finds them. With no matching label it goes to this board's Serial 1, with a warning to pick the right port.

The `;W<n>,` comma form is used for every board number, since it works for 1–20.

---

## Lining Up With Other Sequences

**⇆ Line up with…** lists the other sequences on every board the Config Tool has loaded. Pick one and it's drawn above your lanes as a **reference track** — one line, its steps in their devices' colours — so you can time this sequence against it. Add as many as you like.

![The sequence "sub" drawn as a reference track above "show", its step times running as dashed guide lines, and the footer warning that "sub" has delays of its own](Images/Sequence_Builder/04-Line-Up.png)

- **It starts where your sequence runs it** (a `;SEQ` step for that key on this board), or else with your sequence.
- **Drag its line sideways** to move it, or set **Starts at** in the inspector. **Start with its step** goes back to following the step that runs it; **Start at the playhead** puts it there.
- **Select it** and its step times run as guide lines through every lane, for your steps to stick to.
- **Stop showing it** removes it.

References are **for timing only**: nothing about them is written into either sequence. Which ones you had open is remembered in this browser, for that board and key.

---

## Previewing and Testing

**▶ Preview** (or **Space**) runs the playhead in real time from where it is and flashes each step as it passes — reference tracks included. It needs no board.

**Save & Test** applies the timeline to the sequence row, saves it to the board (**SAVE/UPDATE**) and runs it there (**TEST**), with the preview running alongside so you can watch the droid and the timeline together. It needs the board connected — over USB or through a [relay](Management-Relay).

> **📝 Timing on the board** is the timeline's, give or take about a millisecond for each command that fires at the same moment: the board queues them one after another.

---

## Saving It

**Apply to sequence** writes the timeline into the sequence's row in the Stored Sequences table — a new row for a sequence you started with **+ Timeline**. Like an edit you type, **it isn't on the board yet**:

- **SAVE/UPDATE** on the row saves that one sequence, or
- **Push Config** sends it with the rest of the board's settings.

Applying a sequence you didn't change leaves its row exactly as it was, so nothing is re-saved that you didn't edit.

**The key** must be 1–15 characters, with no comma, and not a key another sequence on this board already has. The header says what's wrong with one it won't take.

**Cancel** with unsaved changes asks first: it turns into **Discard changes?** — press it again to close.

---

## Warnings

The footer lists anything the board wouldn't run the way the timeline shows it. **Click a warning to select the steps it's about.** Errors stop **Apply** until they're fixed.

| Level | When | Why |
|---|---|---|
| Error | A command contains the delimiter (`^`) | It would split into separate commands |
| Error | A step's command is a delay (`;T…`) or an `IF` | Time comes from the timeline, conditions from the step's **IF** field |
| Error | A step runs this sequence itself | The board refuses a sequence that calls itself |
| Error | A field is out of range, or a required one is empty | The device wouldn't understand it |
| Error | Over 3,999 characters | The board stores at most 3,999 — split it into sequences that run one another |
| Error | A timed sequence holds a `?SEQ,SAVE`, `?CS` or `?MGMT` command | The board runs a sequence holding one without any of its delays |
| Warning | A step runs a sequence with delays of its own, and steps follow it | The board runs one timed sequence at a time: starting the second stops this one, and the steps after it never run |
| Warning | A step runs a sequence this board doesn't have | A sequence run from inside another runs only this board's copy |
| Warning | Over about 2,400 characters, on a board that may run out of memory saving it | A classic ESP32 board on firmware before 7.1 can't save a sequence that long; boards on 7.1 save all 3,999 |
| Warning | A device command went to Serial 1 by default | No board has a port labelled for that device — pick the port it's wired to |
| Note | A timed sequence has an `IF` | Conditions are checked when the sequence starts, not when their step fires |
| Note | A gap is over 30 minutes | It's written as several delays — the board caps each one at 30 minutes |

---

## How the Timeline Becomes a Sequence

The board has no clock inside a sequence: a sequence is one chain, and a `;T<ms>` starts a new group that fires that long after the group before it ([Timer Commands](Timer-Commands)). Each step on the timeline has a time from the start, so the builder turns those times into gaps:

```
;M11^;A,PLAY,5^;T1250^;S3A001***holos^;T2750^;M12
```

| Time | Step | In the chain |
|---|---|---|
| 0 s | Maestro 1, subroutine 1 | `;M11` |
| 0 s | MP3 Trigger, track 5 | `;A,PLAY,5` — same time, no delay between |
| 1.25 s | FlthyHPs on Serial 3, with the note "holos" | `;T1250^;S3A001***holos` |
| 4.00 s | Maestro 1, subroutine 2 | `;T2750^;M12` — 2,750 ms after the step before |

- **One delay per distinct time,** carrying the gap from the time before. A sequence whose first step isn't at 0 starts with a delay.
- **A step's IF** is written after its delay, right before its command: `;T500^IF,mode=2^;M12`. Written before the delay, a false condition would skip the delay too, and every later step would run early.
- **A step's note** rides on its command (`;M12***wave`); a note on the timeline stands on its own (`^^***dome opens`). The board drops every comment before it runs the sequence.
- **A gap over 30 minutes** is written as several delays, which the board adds together.

---

## Opening a Sequence You Typed

**A sequence opens as the board would run it.** Where the timeline shows something differently, a toast says so on opening, and the notes stay listed under the timeline:

| You stored | It shows | Apply writes |
|---|---|---|
| `IF,c^;T500^;M11` | `;M11` at 0.5 s, with IF `c` | `;T500^IF,c^;M11` — now a false `c` no longer skips the 500 ms as well |
| `;T2000000` | a 30:00 gap | `;T1800000`, which is what the board ran |
| `;T-500` | an error: the board refuses the whole chain | nothing, until you fix it |
| An `IF` with nothing after it | dropped, with a note | the sequence without it |

**It won't open a sequence that stores a value of its own** — one holding `?SEQ,SAVE`, `?CS` or `?MGMT,` — because the board runs those without any of their delays. Edit those as text; their timing strip says *stores a value: edit as text*.

---

## The Timing Strip

**Every sequence row shows a small picture of its timing** under its commands: a tick for each moment a command fires, coloured by device, with the sequence's length and how many commands and moments it has — `4.000 s · 4 cmds · 3 moments`. Commands at the same moment stack in one tick.

![Timing strips under five sequence rows in the Stored Sequences table, each with its length, commands and moments](Images/Sequence_Builder/05-Timing-Strips.png)

It redraws as you type. **Click it to open the sequence in the builder.**

---

## The Command Library

The library is the **DroidNet command library** — the same one NaviCore's config tool and Intellex use — with the WCB's own commands added:

| Group | What's in it |
|---|---|
| **WCB** | Maestro (subroutines, servo positions, speed, acceleration, home, stop the script, and DroidNet's *Run a DroidNet sequence (by name)*), MP3 Trigger, DFPlayer Mini, HCR Vocalizer, WLED, Stored Sequences, and Actions (variables, a PWM pulse, text to a serial port) |
| **AstroPixels** | AstroPixelsPlus holos, logics, PSI, servos and sound |
| **The rest of DroidNet's devices** | FlthyHPs, PSI Pro, PD and IA Magic Panels, CHiRP, Roam-A-Dome, R2 Uppity Spinner, RSeriesLogic, the HCR's own `<…>` strings |

Each command carries its fields and their ranges, so the builder can check what you enter. The WCB's setup commands (`?BAUD`, `?MAESTRO` …) aren't offered: they set a board up rather than run in a sequence.

> **💡 DroidNet on the WCB's USB port.** *Run a DroidNet sequence (by name)* sends `@A<name>` to Serial 0, where DroidNet listens, so a sequence can start a Maestro sequence DroidNet holds by name.

**Import…** adds a library file of your own — a DroidNet board `.json` — and keeps it in this browser. Boards you imported into NaviCore's config tool in the same browser show up too.

**Check online for a newer library** *(at the bottom of the list)* loads DroidNet's latest library from GitHub, for this session only. It's optional: a full library is already built in.

A board with its own command characters (`?CMDCHAR`, `?FUNCCHAR`) gets them in every WCB command the builder writes.

---

## Keyboard and Mouse

**Shortcuts** in the header shows these too. On a Mac, **⌘** works wherever **Ctrl** is listed.

| Key | Does |
|---|---|
| **Space** | Preview from the playhead / stop |
| **Home** | Playhead to 0 |
| **←** / **→** | Nudge the selection 10 ms (**Shift** 100, **Alt** 1) — or move the playhead when nothing is selected |
| **Del** / **Backspace** | Remove the selected steps |
| **Ctrl+D** | Duplicate |
| **Ctrl+C** / **Ctrl+V** | Copy / paste at the playhead |
| **Ctrl+A** | Select every step |
| **Ctrl+Z** / **Ctrl+Y** | Undo / redo |
| **+** / **−**, or **Ctrl+wheel** | Zoom — out as far as 30 minutes, or the whole of a longer sequence |
| **F** | Fit the whole sequence |
| **Esc** | Close the open picker or the command's fields, or clear the selection |
| **Alt** while dragging | Place to the millisecond, off the Snap grid |

---

## Troubleshooting

### The library says it couldn't load

The Config Tool was opened as a file. The library loads only over http: use the [online Config Tool](https://greghulette.github.io/Wireless_Communication_Board-WCB/Wizard), or Intellex.

### TIMELINE and + Timeline do nothing

The Config Tool you're running doesn't include the builder — usually an Intellex whose tools predate it. Press **Update tools** in Intellex.

### Apply is greyed out

There's an error in the footer — hover over **Apply** to see it, or click the error to select the steps it's about. An empty sequence can't be applied either.

### Save & Test is greyed out

The board isn't connected. Connect it over USB, or manage it through a [relay](Management-Relay).

### A step went to the wrong serial port

The builder sends a device's text to the port labelled for that device. Pick the right port in the step's **Send to**, and label the port in **Serial Ports** so the next one goes there by itself.

### The sequence stops part-way on the board

A step that runs another sequence with delays of its own stops this one — the board runs one timed sequence at a time. The footer warns about it. Put the steps of both on one timeline, or run the other sequence last. See [Stored Commands → Nested Stored Commands](Stored-Commands#nested-stored-commands).

### It won't open a sequence

The sequence holds `?SEQ,SAVE`, `?CS` or `?MGMT` — see [Opening a Sequence You Typed](#opening-a-sequence-you-typed). Edit it as text.

---

## Related Topics

- **[Stored Commands](Stored-Commands)** — how stored sequences work, nesting, and their limits
- **[Timer Commands](Timer-Commands)** — the `;T` delays the builder writes
- **[Variables & Conditionals](Variables-and-Conditionals)** — the `IF` field
- **[Config Tool](Config-Tool)** — the Stored Sequences table, SAVE/UPDATE, TEST and Push Config
- **[Serial Communication](Serial-Communication)** — port labels, and where device text goes
- **[Management Relay](Management-Relay)** — saving and testing a sequence on a board you can't reach

---

**Navigation:** [← Stored Commands](Stored-Commands) | [Home](Home) | [Timer Commands →](Timer-Commands)
