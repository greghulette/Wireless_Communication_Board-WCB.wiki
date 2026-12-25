# Variables & Conditional Execution

WCB firmware **6.1.0+** adds **variables** and an **`IF` conditional** so a single
stored sequence can behave differently depending on flags you set — without
re-uploading anything. Set a flag once, and sequences gate themselves on it at
runtime. Variables are **volatile** (RAM-only) by default; add a **`P`** — `;VP` —
when you want one to **persist** across reboots.

Typical uses:
- A master "dome animations on/off" flag that several sequences check.
- A mode selector (`mode = 1/2/3`) that routes one trigger to different actions.
- Counters that increment across triggers.

---

## Table of Contents
- [Quick Start](#quick-start)
- [Variables](#variables)
  - [Setting / mutating — `;V` / `;VP`](#setting--mutating--v-volatile--vp-persistent)
  - [Managing — `?VAR`](#managing--var)
  - [Rules](#variable-rules)
- [Conditional Execution — `IF`](#conditional-execution--if)
  - [Operators](#operators)
  - [Compound conditions (AND / OR)](#compound-conditions-and--or)
  - [IF with timers](#if-with-timers)
  - [Limitations](#limitations)
- [Using it in stored sequences](#using-it-in-stored-sequences)
- [Persistence & backups](#persistence--backups)
- [Setup Wizard](#setup-wizard)
- [Command summary](#command-summary)

---

## Quick Start

```
;VP,domeanims,1                        // create a persistent flag = 1 (survives reboot)
?SEQ,SAVE,march,IF,domeanims=1^;M1,23  // sequence that only runs if flag = 1
;SEQmarch                              // runs ;M1,23  (flag is 1)
;VP,domeanims,0                        // turn the flag off
;SEQmarch                              // does nothing  (flag is 0)
?VAR,LIST                              // show all variables + their type
```

---

## Variables

A variable is a **named, signed 32‑bit integer**. A "boolean" is just `0` (false) /
non‑zero (true). An **undefined variable reads as `0`**, so sequences are safe
before a flag is ever set. Each variable is either **volatile** (RAM-only, the
default — cleared on reboot) or **persistent** (saved to the board's NVS — survives
reboots and power cycles); you choose per variable.

### Setting / mutating — `;V` (volatile) / `;VP` (persistent)

`;V` (volatile) and `;VP` (persistent) are the **runtime** set/mutate commands (the
`;` command character — so they live inside stored sequences and timer chains).
`;V` is the default; `;VP` is identical but also saves the value to NVS:

| Command | Action | Example |
|---|---|---|
| `;V,<name>,<int>` | Set (**volatile** — RAM only, creates if new) | `;V,count,2` |
| `;VP,<name>,<int>` | Set **and persist** to NVS | `;VP,mode,2` |
| `;V,<name>,TRUE` / `FALSE` | Set to 1 / 0 | `;V,armed,TRUE` |
| `;V,<name>,TOGGLE` | Flip 0 ↔ 1 | `;V,domeanims,TOGGLE` |
| `;V,<name>,INC` / `INC,<n>` | Add 1 (or `n`) | `;V,count,INC` · `;V,count,INC,5` |
| `;V,<name>,DEC` / `DEC,<n>` | Subtract 1 (or `n`) | `;V,count,DEC,2` |

`;VP` takes the same verbs. A name is **one** variable: `;VP` **promotes** an
existing volatile variable to persistent, and a plain `;V` **never demotes** a
persistent one — so a stray `;V` can't accidentally wipe a saved setting. To make a
persistent variable volatile again, `?VAR,CLEAR` it and recreate it with `;V`.

### Managing — `?VAR`

`?VAR` is the **config** family (the `?` function identifier) — used for listing,
inspecting, creating from the web tool, and clearing:

| Command | Action | Example |
|---|---|---|
| `?VAR,LIST` | List every variable, value, and type (`[volatile]`/`[persistent]`) | `?VAR,LIST` |
| `?VAR,SET,<name>,<value>` | Create/update a **persistent** variable (absolute) | `?VAR,SET,mode,2` |
| `?VAR,GET,<name>` | Show one variable | `?VAR,GET,mode` |
| `?VAR,CLEAR,<name>` | Delete one variable | `?VAR,CLEAR,mode` |
| `?VAR,CLEAR,ALL` | Delete all variables | `?VAR,CLEAR,ALL` |

> `;V`, `;VP`, and `?VAR,SET` all **create the variable on first use** — there is no
> separate "declare" step. `;V` creates it **volatile**; `;VP` and `?VAR,SET` create
> it **persistent**. Use `;V`/`;VP` for runtime logic (TOGGLE/INC/DEC) and `?VAR,SET`
> from the web tool.

### Variable Rules

- **Names:** 1–15 characters, `A–Z a–z 0–9 _` only, **case‑sensitive**
  (`Mode` and `mode` are different variables).
- **Values:** signed 32‑bit integers.
- **Volatile vs persistent:** volatile (`;V`) lives in RAM only and is cleared on
  reboot; persistent (`;VP` / `?VAR,SET`) is saved to NVS and survives. Default is
  volatile.
- **Flash wear:** volatile writes never touch flash, so a `;V` counter is safe in a
  fast loop or a live feed at any rate. **Only persist (`;VP`) values that change
  rarely** — a persistent value updated hundreds of times a second can wear out the
  board's flash over time. When in doubt, leave it volatile.
- **Capacity:** up to **100** variables per board.
- **Scope:** per‑board (each WCB has its own set).
- **Unchanged writes are free:** setting a variable to the value it already
  holds does **not** write flash (no wear, no delay).

---

## Conditional Execution — `IF`

`IF` evaluates one or more conditions against your variables and **gates the next
command in the same `^` chain**. If the condition is **true**, the next command
runs; if **false**, it is skipped.

```
IF,<name><op><int>^<command>
```

`IF` is evaluated **at the moment the sequence is invoked** (not after any
delays), and only makes sense inside a chained command / stored sequence.

The value on the right is a whole number, or `true` / `false` (1 / 0):
`IF,armed=true^;PP100`. Since firmware 7.2.1 any other value — `IF,armed=yes`, or
`IF,armed==1` with a doubled `=` — makes the condition **false**, so the command is
skipped; older firmware read such a value as 0, and `true` as 0 too. The
[Sequence Builder](Sequence-Builder) flags a value it would read this way. To run a
sequence again and again until a condition holds, see `;R` in
**[Repeating Sequences](Repeating-Sequences)**.

### Operators

| Operator | Meaning |
|---|---|
| `=` | equal |
| `!=` | not equal |
| `<` | less than |
| `>` | greater than |
| `<=` | less than or equal |
| `>=` | greater than or equal |

```
IF,mode=2^;M1,23          // run only if mode is exactly 2
IF,count>=10^;A,1         // run only if count is 10 or more
IF,armed!=0^;PP100        // run only if armed is non-zero (true)
```

### Compound conditions (AND / OR)

Chain conditions with `,AND,` / `,OR,`. They evaluate **left‑to‑right with no
parentheses / no precedence**:

```
IF,mode>2,AND,armed=1^;PP100        // both must hold
IF,alert=1,OR,mode=3^;M1,5          // either one
```

### IF with timers

A `;t` delay may sit **between** the `IF` and its command. When the condition is
true, the delay runs and then the command runs; when it is **false**, the delay
**and** the command are both skipped:

```
IF,domeanims=1^;t500^;M1,23
//  if domeanims is 1 → wait 500 ms, then run ;M1,23
//  if domeanims is 0 → do nothing (no wait, no command)
```

### Limitations

- **One command per `IF`.** `IF` gates exactly the next command in the chain.
  For "do several things," gate a stored sequence (`;SEQname`) that contains them.
- **Chained `IF`s AND together.** `IF,a=1^IF,b=2^cmd` runs `cmd` only when both
  conditions hold — the same result as the compound `IF,a=1,AND,b=2^cmd`. The
  compound form is clearer, but either works.
- **Set and test in separate sequences.** `IF` evaluates the moment the chain is
  invoked — before any command in that same chain has run. So
  `;V,x,1^IF,x=1^cmd` reads the **old** value of `x`. Correct pattern: one
  sequence sets the flag, another tests it.
- **`IF` can't ride inside a `;t` or `;w` payload.** `;t500,IF,…` and
  `;w2,IF,…` are rejected with an error. Gate the whole token instead:
  `IF,cond^;t500^cmd` and `IF,cond^;w2,cmd`.
- A condition that can't be parsed is treated as **false** (fail‑safe: the gated
  command is skipped) and the reason is printed to the serial monitor.

---

## Using it in stored sequences

Variables and `IF` shine inside `?SEQ,SAVE` sequences. The sequence stores the
`IF` verbatim and evaluates it **each time the sequence is recalled**:

```
// Disable / enable a feature flag (persistent, so it survives a reboot)
?SEQ,SAVE,DisableDome,;VP,domeanims,0
?SEQ,SAVE,EnableDome,;VP,domeanims,1

// A trigger that respects the flag
?SEQ,SAVE,ImperialMarch,IF,domeanims=1^;M1,23

;SEQEnableDome     // domeanims = 1
;SEQImperialMarch  // → runs ;M1,23
;SEQDisableDome    // domeanims = 0
;SEQImperialMarch  // → does nothing
```

When you test, the serial monitor shows each decision so it's never a mystery:

```
[IF] domeanims=1 -> true
[IF] domeanims=1 -> false (skipping next command)
[IF] skipped: ;M1,23
```

---

## Persistence & backups

- **Persistent** variables (`;VP` / `?VAR,SET`) live in NVS and **survive reboots and
  power cycles**. **Volatile** variables (`;V`) live in RAM only and are cleared on
  every reboot.
- Persistent variables are included in **`?backup`** / the Config Tool's *Pull Config*
  as `?VAR,SET,<name>,<value>` lines, so they restore with the rest of your config and
  transfer to a replacement board. Volatile variables are **not** backed up.
- `?VAR,CLEAR,ALL` (or a **Factory Reset**) removes them.

---

## Setup Wizard

The [Config Tool](Config-Tool) Tools page has a **Variables** section: list, add,
edit, and delete variables on a connected board, and they round‑trip through
Pull Config / Push Config and system‑file export/import. The sequence editor also
shows an `IF` and its gated command (and any timer between them) on a **single
line** for readability.

---

## Command summary

| Command | Type | Purpose |
|---|---|---|
| `;V,name,value` | runtime (`;`) | set / TOGGLE / INC / DEC a **volatile** variable |
| `;VP,name,value` | runtime (`;`) | same, but **persist** the variable to NVS |
| `?VAR,LIST` | config (`?`) | list variables |
| `?VAR,SET,name,value` | config (`?`) | create / update (absolute) |
| `?VAR,GET,name` | config (`?`) | show one |
| `?VAR,CLEAR,name` / `ALL` | config (`?`) | delete one / all |
| `IF,cond^command` | runtime (`;` chain) | gate the next command |

See also: [Stored Commands](Stored-Commands) · [Timer Commands](Timer-Commands) ·
[Command Reference](Command-Reference) · [Config Tool](Config-Tool).
