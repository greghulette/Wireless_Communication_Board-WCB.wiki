# WCB Config Tool

The WCB Config Tool is a browser-based interface for configuring one or more WCB boards. Unlike the [Setup Wizard](Setup-Wizard), which walks you through setup step-by-step, the Config Tool gives you direct access to all settings at once — useful for targeted changes, loading saved configs, or managing an already-running system.

🔗 **[Open the WCB Config Tool](https://greghulette.github.io/Wireless_Communication_Board-WCB/Wizard)**

---

## Table of Contents
- [Overview](#overview)
- [Header Toolbar](#header-toolbar)
- [Simple vs Advanced Mode](#simple-vs-advanced-mode)
- [General Settings](#general-settings)
  - [Network Identity](#network-identity)
  - [Controller](#controller)
  - [Command Characters](#command-characters-advanced)
  - [Event Tracking Module (ETM)](#event-tracking-module-etm-advanced)
- [Board Navigation Bar](#board-navigation-bar)
- [Board Sections](#board-sections)
  - [Board Identity](#board-identity)
  - [Serial Ports](#serial-ports)
  - [WiFi](#wifi-advanced)
  - [Kyber](#kyber)
  - [Maestro](#maestro)
  - [Mappings](#mappings)
  - [Stored Sequences](#stored-sequences)
  - [Variables](#variables)
  - [MP3 Trigger](#mp3-trigger)
  - [HCR Vocalizer](#hcr-vocalizer)
  - [NaviCore](#navicore)
  - [WLED](#wled)
- [Management Relays](#management-relays)
- [RC Controllers](#rc-controllers)
- [WDP Mesh](#wdp-mesh)
- [Connecting to a Board](#connecting-to-a-board)
- [Pushing & Pulling Config](#pushing--pulling-config)
- [Terminal](#terminal)
- [Sharing a Board Between Tabs](#sharing-a-board-between-tabs)
- [Import & Export](#import--export)
- [Firmware Update](#firmware-update)
- [OTA Update](#ota-update)
- [Factory Reset](#factory-reset)

---

## Overview

When you open the tool you'll see a splash screen with two choices:

![Splash screen showing Setup Wizard and Config Tool options](Images/Config_Tool/00-SplashScreen.png)

- **Setup Wizard** *(Recommended)* — step-by-step guided setup, perfect for new builds or first-time configuration
- **Config Tool** — jump straight to the configuration panel, best for updating an existing system or experienced users

Both are the **same page**. The Setup Wizard runs as a guided modal over the Config Tool, so you can open it at any time with the **✦ Wizard** button in the header, finish it, and land back in the full configuration panel with everything it collected already filled in. See [Setup Wizard](Setup-Wizard).

---

## Header Toolbar

![Header toolbar](Images/Config_Tool/01-Header-Toolbar.png)

| Button | Function |
|--------|----------|
| **Simple \| Advanced** | Toggle between Simple and Advanced mode (see below) |
| **✦ Wizard** | Open the [Setup Wizard](Setup-Wizard) as a guided modal |
| **▶▶ Push All** | Push configuration to all connected boards simultaneously |
| **⬆ Load File** | Import a previously exported `.txt` config file |
| **⬇ Export** | Save current config to a `.txt` file |
| **⌨ Terminal** | Show or hide the terminal drawer |
| **🌙 / ☀️** | Toggle dark / light theme |

---

## Simple vs Advanced Mode

The **Simple | Advanced** toggle in the header controls how much of the General Settings section is visible, and whether each board card shows its WiFi settings.

| Setting | Simple | Advanced |
|---------|--------|----------|
| Network Identity (Quantity, Password, MAC) | ✅ | ✅ |
| Mesh Channel, Region, Channel Sync | ❌ | ✅ |
| Command Characters | ❌ | ✅ |
| ETM Settings | ❌ | ✅ |
| Board Settings (except WiFi) | ✅ | ✅ |
| Board WiFi (firmware 7.0+) | ❌ | ✅ |

**Simple mode** (default) is right for most builds — it hides the command character and ETM fields that rarely need changing.

![General Settings in Simple mode](Images/Config_Tool/02-Simple-General.png)

Switch to **Advanced** when you need to tune ETM parameters or change delimiter and command prefix characters.

![General Settings in Advanced mode showing all subsections](Images/Config_Tool/03-Advanced-General.png)

---

## General Settings

The General Settings section sits at the top of the page, marked with a **System-Wide** badge. Every setting here is applied to **all boards** — they must match across your entire WCB network.

---

### Network Identity

| Setting | Default | Description |
|---------|---------|-------------|
| **Total WCB Quantity** | 1 | How many WCB boards are in your system (1–20). Controls how many board sections appear below. |
| **ESP-NOW Password** | `change_me_or_risk_takeover` | Shared passphrase for the ESP-NOW wireless network. Case-sensitive, up to 39 characters. |
| **MAC Octet 2** | `00` | Second byte of the ESP-NOW broadcast MAC address (hex, 00–FF). Must match on all boards. |
| **MAC Octet 3** | `00` | Third byte of the ESP-NOW broadcast MAC address (hex, 00–FF). Must match on all boards. |
| **Mesh Channel** *(Advanced)* | 1 | The radio channel every board and client device shares. 12 and 13 are offered only when **Region** allows them. A push stages it; each board applies it at its next reboot. |
| **Region** *(Advanced)* | `01 — world-safe (1–11)` | The WiFi country, which decides whether channels 12–13 exist. Each entry shows the channels it opens. Applies at each board's next reboot, so a push that changes it reboots the board. |
| **Channel Sync** *(Advanced)* | On | **On:** the mesh moves together, and a board that went missing is searched for and brought back. **Off:** a board never moves, searches or answers a search. Takes effect at once, no reboot. |

> **⚠ Whether channels 12–13 are legal is your call.** They're legal in Europe and most of the world; WiFi devices in the US are limited to 1–11. Set the same region on every board and every client device. See [Channel Sync](Channel-Sync#region-channels-12-and-13).

> **⚠ Change the default password.** The default is public — any nearby WCB system using the same defaults could interfere with yours.

> **📝 WCB Quantity is a floor, not a ceiling.** It decides how many board sections appear and limits mapping destination choices, but with [WDP](WDP-Discovery) auto-join (on by default) boards heard on the mesh join beyond it automatically. A read-only **mesh: N live peers** badge next to the field shows what the connected board *actually* talks to right now, pulled from the board itself.

See [ESP-NOW Communication](ESP-NOW-Communication) for guidance on choosing MAC octets and passwords.

---

### Controller

Which animation controller drives the system. **NaviCore and Kyber are mutually exclusive** — pick one here, then choose which boards participate in each board section below.

| Option | Meaning |
|---|---|
| **None** | No controller; boards are driven by serial devices and sequences |
| **Kyber** | A Kyber Control System drives the mesh — configure per board under [Kyber](#kyber) |
| **NaviCore** | A NaviCore drives the mesh — configure per board under [NaviCore](#navicore) |

> **💡 A NaviCore or Sabé heard on the mesh is adopted automatically** by [WDP](WDP-Discovery), so this often reflects what's already happened rather than something you need to set. A manually pinned controller is never overridden.

---

### Command Characters *(Advanced)*

![Command Characters section highlighted](Images/Config_Tool/04-advanced-command-characters.png)

These characters define the WCB command syntax and **must match across all boards**.

| Setting | Default | Description |
|---------|---------|-------------|
| **Command Delimiter** | `^` | Separates commands in a chained command string |
| **Local Function Identifier** | `?` | Prefix for configuration commands (processed locally, not relayed) |
| **Command Character** | `;` | Prefix for execution commands |

> **⚠ Only change these if you have a specific reason to.** Changing them requires updating all stored sequences, documentation references, and any external controllers sending commands.

---

### Event Tracking Module (ETM) *(Advanced)*

![ETM settings section highlighted](Images/Config_Tool/05-advanced-ETM.png)

ETM adds acknowledgment, retry, and heartbeat monitoring to ESP-NOW messages. It is **enabled by default** and required for remote board management.

| Setting | Default | Description |
|---------|---------|-------------|
| **ETM Enabled** | ✅ On | Enable Ensured Transmission Mode system-wide |
| **Timeout (ms)** | 500 | How long to wait for an ACK before retrying a message |
| **Heartbeat Interval (sec)** | 10 | How often each board sends a heartbeat ping |
| **Missed Heartbeats** | 5 | Consecutive missed heartbeats before a board is marked offline |
| **Boot Heartbeat (sec)** | 2 | Random window after boot in which a board announces itself, so co-booting boards don't collide |
| **Message Delay (ms)** | 100 | Delay between messages during a network characterization run |
| **Packet Checksum Verification** | ✅ On | Validates incoming packet integrity |

> **📝 A board is declared offline by heartbeats, not by Timeout** — (heartbeat interval + 1 s) × missed count, so (10 + 1) s × 5 = 55 s by default. Timeout only governs ACK retries.

> **📝 Note:** ETM must be uniformly ON or OFF across all boards. Disable only if you have a specific compatibility reason.

> **⚠️ Leave ETM on unless you have a specific reason not to.** [WDP](WDP-Discovery) discovery rides on it — with ETM off, boards stop advertising, auto-join stops, and the mesh view goes empty.

See [ETM](ETM) for full details.

---

## Board Navigation Bar

When your system has more than one WCB, a sticky navigation bar appears below the page header listing a button for each board — **WCB 1**, **WCB 2**, etc.

![Board navigation bar showing WCB 1 through WCB 6 buttonse](Images/Config_Tool/05a-WCB-Selection-Buttons.png)

The active button highlights as you scroll, tracking which board section is currently in view. Click any button to jump directly to that board's section without scrolling.

The nav bar stays pinned near the top of the page as you scroll, so you always have quick access to any board regardless of how far down the page you are.

---

## Board Sections

Below General Settings, one collapsible section appears per board (WCB 1 through N). Click any section header to expand or collapse it.

Each section header shows the board number, connection status, and action buttons:

![Board section header showing Connected status, action buttons, and Board Identity](Images/Config_Tool/06-wcb-header.png)

| Element | Description |
|---------|-------------|
| **Status badge** | `Not Connected` / `• Connected` / `Configured` / `Remote via WCB X` / `⚠ Unsaved` |
| **Identify** | Blinks the board's LED red/green for 5 seconds (enabled when connected) |
| **Connect / Disconnect** | Opens the connection modal or disconnects the board |
| **Network Test** | Runs an ETM characterization test (~10 sec) and shows delivery metrics |
| **ESP-NOW Stats** | Fetches and displays ESP-NOW packet statistics from the board |
| **Pull Config** | Reads the board's stored configuration and populates the UI |
| **Push Config** | Sends all settings for this board to the device |
| **🏭 Factory Reset** | Wipe settings and optionally re-flash firmware (USB only) |

---

### Board Identity

![Board Identity with Hardware Version dropdown open](Images/Config_Tool/07-wcb-board-identifier.png)

| Setting | Description |
|---------|-------------|
| **WCB Number** | This board's unique ID in the system (1–20). Must differ from every other board — pushing a number another board has asks first (see [Changing a board's number](#changing-a-boards-number)). |
| **Hardware Version** | The PCB revision silkscreened on the board. Sets the correct pin map for serial ports and LED. |
| **Software Version** | Read-only. Auto-populated when the board connects. Shows the firmware version running. |

**Hardware version options:**

| Version | Board Type |
|---------|-----------|
| 1.0 | LilyGo T7 V1.5 |
| 2.1 | Custom Board |
| 2.3 | Custom Board |
| 2.4 | Custom Board |
| 3.1 | ESP32-S3 |
| 3.2 | ESP32-S3 |

If the board is running outdated firmware, an **↑ Update FW** button appears next to the Software Version field — see [Firmware Update](#firmware-update).

---

### Serial Ports

Each board has five serial ports (S1–S5). Ports claimed by Kyber or Maestro are locked — their baud rates are fixed and their settings are grayed out.

![Serial Ports table showing free and locked ports](Images/Config_Tool/08-wcb-serial-port.png)

| Column | Description |
|--------|-------------|
| **Port** | S1–S5 |
| **Baud Rate** | Communication speed. Must match the connected device. Ports S3–S5 cap at 57,600. |
| **Bcast IN** | If enabled, data received on this port is broadcast over ESP-NOW to all other boards. |
| **Bcast OUT** | If enabled, broadcast messages from other WCBs are forwarded out this port. |
| **Label** | Friendly name for display only (e.g., "Dome", "Body", "MP3"). Does not affect behavior. |
| **Status** | Shows which feature owns this port if it's been claimed (e.g., "Managed by Maestro ID 1", "Managed by Kyber (Maestro port)"). |

**Available baud rates:** 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

> **💡 Tip:** Port priority determines which features get first pick of ports. See [Serial Communication](Serial-Communication) for the full priority order.

---

### WiFi *(Advanced)*

Lets this board host a WiFi access point, or join an existing network, so the mesh can be managed without a USB cable (firmware 7.0+). Shown in **Advanced** mode. See [WiFi](WiFi) for the full picture.

| Setting | Description |
|---------|-------------|
| **Mode** | **Off** (default) — ESP-NOW only. **Host AP** — the board runs its own access point. **Join** — the board joins an existing network, e.g. a NaviCore's access point |
| **Network Name (SSID)** *(Host AP)* | Up to 32 characters. Leave blank and the board uses `WCB-<alias>`, or `WCB-<number>` with no alias |
| **Password** *(Host AP)* | Required, at least 8 characters — the firmware refuses to start an open access point |
| **Network to Join** / **Password** *(Join)* | The network the board joins |
| **Access Token** | The WiFi console's login: a client must sign in with it before the board runs anything it sends. **Join mode needs one.** 8–32 characters, no spaces and none of `,` `^` `;` `?` `"` `\`; blank = none. Masked — **Show** reveals it. Intellex asks for it when it connects |

A note under the fields names the **mesh channel** the WiFi will use. There's no channel setting: the radio is shared with ESP-NOW, so WiFi always runs on the mesh channel. In Join mode the note says what happens when the network is on another channel — with [Channel Sync](Channel-Sync) on, the board moves the whole mesh there — and whether the board still **needs an access token**.

**Commands generated on push** (only when the setting changed):
- `?WIFI,AP,<ssid>,<password>`, `?WIFI,JOIN,<ssid>,<password>` or `?WIFI,OFF`
- `?WIFI,TOKEN,<token>`, or `?WIFI,TOKEN,CLEAR` when you blank the field

WiFi mode changes take effect after a reboot, so a push that changes them reboots the board. A token applies at once, to the next connection, so it doesn't reboot it. A token the firmware would refuse turns the field red and isn't pushed. **Pull Config** reads them all back.

> **⚠ A board updated from 7.0.1 in Join mode keeps WiFi off until it has a token.** Pull Config, type an **Access Token**, Push Config, then reboot the board (`?REBOOT` in its terminal). See [WiFi → The Access Token](WiFi#the-access-token).

---

### Kyber

Configure how this board interacts with a Kyber Control System.

![Kyber section in Local mode](Images/Config_Tool/09-wcb-kyber.png)

| Mode | Description |
|------|-------------|
| **None** | No Kyber on this board |
| **Local** | The Kyber receiver is physically wired to this board |
| **Remote** | Kyber is on another WCB — no additional settings needed here |

**When mode is set to Local:**

| Setting | Default | Description |
|---------|---------|-------------|
| **Kyber Maestro Port** | Serial 2 | Serial port the Kyber receiver is wired to — **Serial 1 or Serial 2 only**: S3–S5 are software serial and can't receive the Kyber at 115,200, and a port with a local Maestro can't also be the Kyber port |
| **Kyber Maestro Baud** | 115,200 | Baud rate for that Maestro connection |
| **Kyber Marcuino Port** | None | Optional port connected to a Marcuino board. Baud is automatically set to 9,600. |

**Kyber Targets:** A read-only line auto-computed from all Maestro IDs across all boards (e.g., *"Will target: M1 · WCB1 S1 · 115,200 baud"*). If you add or change Maestros on any board, this updates automatically — but you'll need to re-push to apply the changes.

See [Kyber Support](Kyber-Support) for hardware wiring details.

---

### Maestro

Add one or more Pololu Maestro servo controllers wired to this board.

![Maestro table with two entries](Images/Config_Tool/10-wcb-maestro.png)

Click **+ Add** to add a row. Click the red 🗑 trash button to remove one.

| Column | Description |
|--------|-------------|
| **Maestro ID** | Numeric ID (1–9) set in Maestro Control Center. Multiple boards can share the same ID to trigger them simultaneously. |
| **Port** | The serial port on this board the Maestro is connected to. Only unclaimed ports are shown. |
| **Baud** | Must match the baud rate set in Maestro Control Center. Ports S3–S5 cap at 57,600. |

> **📝 Note:** IDs don't need to be unique — the same ID on multiple boards triggers all of them simultaneously with one command.

See [Maestro Control](Maestro-Control) for hardware wiring and Maestro Control Center setup.

---

### Mappings

Mappings define how data is forwarded — either between ports on this board or to ports on other boards over ESP-NOW.

![Mappings section showing a Serial mapping and a PWM mapping](Images/Config_Tool/11-wcb-mappings.png)

Click **+ Add Mapping** to create one. Each mapping card has:

| Setting | Description |
|---------|-------------|
| **Type** | `Serial` — forward TTL serial data. `PWM` — forward RC-style servo signals. |
| **Source Port** | The local port whose incoming data will be forwarded. |
| **Raw** | *(Serial only)* Forward data byte-for-byte without command parsing. Use for devices that don't terminate with `\r` or `\n`. |
| **Bidir** | *(Serial only)* Automatically create a return mapping on the destination board so data flows both ways. |

Each mapping can have multiple destinations. Click **+ Add Destination** to add another target. Each destination specifies a WCB number and a port on that board. Click **Save** to commit a mapping, or the red trash button to delete it.

> **💡 Example:** Map Serial 5 → Local S3 and WCB 2 S4 (with Raw + Bidir on) to relay commands bidirectionally to two destinations simultaneously.

---

### Stored Sequences

Sequences are named command strings stored in the board's flash memory and triggered with a `;SEQ` command.

![Stored Sequences section with two example sequences](Images/Config_Tool/12-wcb-stored-commands.png)

Click **+ Add** to create a new sequence, or **+ Timeline** to build one on a timeline in the **[Sequence Builder](Sequence-Builder)**.

**Finding your way around a long list:**
- **Show 5 / 10 / 25 / 50 / All** — how many sequences one page shows; page buttons appear below the table. The choice is remembered in this browser.
- **Filter** — shows only the sequences whose name or commands contain what you type (not case-sensitive).
- **Bytes used** — beside the count, e.g. *1–10 of 42 sequences · 6,120 of 32,768 bytes*: how much of the board's 32 KB sequence store these sequences take (firmware 7.0+), or of its 122,880 bytes on the [8 MB store](Stored-Commands#the-8-mb-store) (7.2.1+), which also holds at most 1,000 sequences. It turns amber near the limit and red past it, when the board would refuse the sequences that don't fit. A board behind a relay doesn't say which store it has, so there the count turns amber past 32,768 bytes and red only past 122,880.

Sequences on other pages, or hidden by the filter, are still pushed with the rest.

| Column | Description |
|--------|-------------|
| **Key** | Short name used to trigger this sequence (up to 15 characters). Example: `Periscope` → triggered with `;SEQPeriscope`. A character counter (e.g., `9/15`) shows remaining space. |
| **Value** | The command string. Enter **one command per line** — lines are joined with the Command Delimiter (`^`) when pushed to the board. Add inline comments with `***` at the end of a line (e.g., `;w2;s2:PP100 ***Raise periscope Up`). A total character counter is shown below the field. Up to 3,999 characters (firmware 7.0+). |

**Action buttons per sequence:**

| Button | Enabled When | Function |
|--------|-------------|----------|
| **TIMELINE** | Always | Opens the sequence in the [Sequence Builder](Sequence-Builder) |
| **TEST** | Connected | Executes the sequence on the board immediately without saving |
| **SAVE/UPDATE** | Connected | Saves the sequence to board flash (persistent) |
| **REMOVE** | Always | Deletes the sequence from the UI and immediately sends `?SEQ,CLEAR,key` to the board if connected |

Both TEST and SAVE/UPDATE work for remotely-connected boards via the ESP-NOW relay. Through a WCB relay, SAVE/UPDATE then asks the board what it holds and sends the save again if it didn't arrive, up to three tries: the toast says *saved … and checked*, or that it didn't store and what the board has. Through NaviCore or a MgmtRelay, which can't be asked, it is sent once and the toast asks you to pull the board to confirm.

> **💡 Tip:** Use TEST during development to try a sequence live. Use SAVE/UPDATE once it's working to make it permanent.

**A timing strip** under each sequence's commands shows when each one fires, coloured by device, with the sequence's length — `4.000 s · 4 cmds · 3 moments`. Click it to open the sequence in the [Sequence Builder](Sequence-Builder).

A sequence line that begins with `IF,` (a conditional) is shown together with the
command it gates — and any timer between them — on a **single line**, so
`IF,domeanims=1^;t500^;M1,23` reads as one step. See
[Variables & Conditional Execution](Variables-and-Conditionals).

See [Stored Commands](Stored-Commands) for command syntax and examples, and [Sequence Builder](Sequence-Builder) for the timeline editor.

---

### Variables

Persistent named integer variables stored on the board (firmware 6.1.0+), used to
make stored sequences conditional with `IF`. This section lists the board's
variables and lets you add, edit, and delete them.

| Column | Description |
|--------|-------------|
| **Name** | 1–15 characters (`A–Z a–z 0–9 _`, case-sensitive). |
| **Value** | A signed integer. "Booleans" are just `0` / non-zero. |

**+ Add** creates a variable; editing a value or removing a row sends
`?VAR,SET,name,value` / `?VAR,CLEAR,name` to a connected board. Variables
round-trip through Pull Config / Push Config and system-file export/import, and
are included in backups. See
**[Variables & Conditional Execution](Variables-and-Conditionals)** for how to use
them with `IF` in sequences.

---

### MP3 Trigger

Configure a SparkFun MP3 Trigger v2.x connected to this board. This section appears at the bottom of each board's configuration.

![MP3 Trigger section showing Enabled with port, baud, volume, and callback fields](Images/Config_Tool/24-wcb-mp3-trigger.png)

| Setting | Description |
|---------|-------------|
| **MP3 Trigger** | `None` — not configured. `Enabled` — MP3 Trigger is wired to this board. |
| **MP3 Port** | Serial port the MP3 Trigger is connected to (only unclaimed ports shown). The port is reserved exclusively — it does not broadcast or participate in normal serial processing. |
| **Baud Rate** | Must match the `#BAUD` setting in `MP3TRIGR.INI` on the SD card if present. Default 9,600. S3–S5 are capped at 57,600. |
| **Default Volume** | 0 = loudest, 64 = inaudible. Applied automatically before every PLAY command. The MP3 Trigger always boots at full volume (0) — this setting ensures consistent playback without SD card configuration. |
| **On Error Callback** | Optional: name of a stored sequence to run when the MP3 Trigger reports an error (`E` response). Leave blank to disable. |

When **Enabled**, the selected port is shown as **"Managed by MP3 Trigger"** in the Serial Ports table and all its settings are locked.

**Commands generated on push:**
- `?MP3,S<port>:<baud>:V<vol>` — configures the port, baud rate, and default volume
- `?MP3,ONERR,<key>` — sets the error callback (only if a key is specified)
- `?MP3,CLEAR` — when set to None (removes the MP3 configuration)

**Pull Config** restores all MP3 fields from the board's stored configuration.

See [MP3 Trigger](MP3-Trigger) for full command reference, wiring details, PLAY/STOP commands, and ONFIN callbacks.

---

### HCR Vocalizer

Configure a Human-Cyborg Relations Vocalizer connected to this board.

| Setting | Description |
|---------|-------------|
| **HCR Vocalizer** | `None` — not configured. `Enabled` — an HCR is wired to this board. |
| **HCR Port** | Serial port the HCR is connected to (only unclaimed ports shown). The port is reserved exclusively — it does not broadcast or participate in normal serial processing. |
| **Baud Rate** | Must match the HCR's serial baud. Software-serial ports (S3–S5) allow up to 57,600 (firmware 7.0+); 115,200 needs S1 or S2. |
| **Poll Interval** | How often (seconds) the board polls the HCR for status; the cached status feeds `?HCR,STATUS`. Default 10; set to off to stop polling. |

When **Enabled**, the selected port shows as managed by the HCR in the Serial
Ports table and its settings are locked.

**Commands generated on push:**
- `?HCR,PORT,S<port>:<baud>` — configures the port and baud rate
- `?HCR,POLL,<sec>` — sets the status poll interval
- `?HCR,CLEAR` — when set to None (removes the HCR configuration)

**Pull Config** restores all HCR fields from the board's stored configuration.

See [HCR Vocalizer](HCR-Vocalizer) for the full command reference (emotions, WAV
playback, volume/fades) and the `;H` runtime actions.

---

### NaviCore

Whether this board follows a NaviCore controller. Only shown when **Controller** is set to NaviCore in [General Settings](#controller).

| Setting | Description |
|---------|-------------|
| **NaviCore Remote** | This board's Maestro is driven by NaviCore over the mesh — the same backend as Kyber Remote, shown separately for clarity |

> **💡 Usually automatic.** When a board with an attached Maestro first hears a NaviCore advertise, [WDP](WDP-Discovery) flips this on so the controller can drive it — no configuration needed.

---

### WLED

Configure stock [WLED](WLED-Control) lighting nodes wired to this board. WLED is **ID-addressed**: every node in the system gets a unique ID (1–9) and is driven with `;L<id>` from anywhere on the mesh.

Press **+ Add** to add a row.

| Column | Description |
|---------|-------------|
| **WLED ID** | System-wide identifier (1–9). Address it from anywhere with `;L<id>,…` — the command routes to whichever board hosts it. **Must be unique across the whole network.** |
| **Port** | Serial port the node's RX is wired to on this board. Reserved exclusively (broadcast disabled). |
| **Baud** | WLED serial baud — default 115200. |

> **⚠ Use a hardware port (S1/S2).** WLED wants 115200, and S3–S5 are software serial capped at 57,600 (9,600 before firmware 7.0).

A board can host **several** WLED nodes — one per serial port.

**Live controls** appear once at least one WLED is configured on the board, so you can fire presets and test looks without leaving the tool.

**Commands generated on push:**
- `?WLED,<id>:W<wcb>S<port>:<baud>` — registers each node
- `?WLED,CLEAR,<id>` — when a row is removed

See [WLED Control](WLED-Control) for wiring, the `;L` verbs, and the preset workflow.

---

## Management Relays

A [management relay](Management-Relay) is a spare ESP32 that acts as a USB↔mesh doorway. The tool recognises one automatically and gives it a **📡 Management Relay** card *above* the board sections — it isn't a configurable board, so it never claims a board slot, seeds your network settings, or inflates the board grid.

The card shows:

| Row | Meaning |
|---|---|
| **Status** | Connected (USB) or Offline |
| **Identity** | Its ID, hardware version, firmware version |
| **Relaying** | How many mesh boards it currently hears |
| *(board list)* | Each WCB it has heard, with a **Manage via relay** button |

**Buttons:**

| Button | Effect |
|---|---|
| **Manage via relay** *(per board)* | Arms that board for remote management and pulls its config now |
| **Manage all via relay** | Arms every heard board, then pulls their configs one at a time |
| **🕸️ Mesh** | Jumps to the [WDP Mesh](#wdp-mesh) panel |
| **Terminal** | Opens the relay's own terminal pane |
| **Disconnect** | Drops the relay |

Once a board is managed through the relay, push, pull, identify, network test, terminal, and OTA all route through it — **one USB cable manages the whole droid.**

> **📝 Configs are pulled one at a time.** The relay reassembles a single config reply at a time, so overlapping pulls would cross-assign settings to the wrong boards. A toast reports how many succeeded; pressing the button again only fills gaps.

> **📝 Large configs come in parts.** A board whose config is over 2,912 characters — usually one with many stored sequences — is pulled in parts and reassembled, so whatever a board can store comes through, as long as the relay is current. ESP-NOW Stats, Network Test and pushes of any size get across too. See [Management Relay](Management-Relay#large-configs-come-in-parts).

> **📝 Directly-connected boards are never overridden.** A board on its own USB cable is left alone.

---

## RC Controllers

Controllers heartbeating on the WCB network appear in a **📻 RC Controllers** panel below the board sections. They're discovered passively — every line a tethered WCB prints to USB is watched for controller heartbeats.

Each entry offers an **Open** action that launches that controller's own config tool in a new tab, handing it a flag so it connects through the shared serial port automatically.

The panel hides itself when no controllers are heard.

---

## WDP Mesh

The **🕸️ WDP Mesh** panel is the inventory of everything [WDP](WDP-Discovery) has discovered across the droid. Connect a board and press **↻ Refresh**.

For every neighbor it shows kind (board or client device), platform, firmware, capabilities, hosted Maestros with their baud rates, remote WLED routes, remote-PWM wiring, per-port devices, and membership status.

A **Channel** column shows each device's [channel sync](Channel-Sync) facts — its channel, region and rank — tagged **leader**, **pinned** (joined to a network), **sync off** or **never leads**. A device whose firmware predates channel sync is tagged **older firmware: won't follow a channel move**: update it before you move the mesh. The line above the table says who leads, as of the last **↻ Refresh**.

It also gives you:
- An **auto-join** toggle
- Per-row **Forget** for learned peers
- **Clear learned**
- **Forget** for a saved serial-attached device, on whichever board it's wired to (firmware 7.0+ keeps these devices until they're forgotten)

> **💡 This is the fastest way to answer "what's actually in this droid?"** — including devices that announce themselves over a serial port, which appear by name with no configuration.

---

## Connecting to a Board

Click the **Connect** button on any board section to open the connection modal.

### Auto-Detect *(Recommended)*

![Connect modal showing Auto-Detect and Select Port Manually options](Images/Config_Tool/13-wcb-connect-modal.png)

1. Click **Auto-Detect**
2. Press the **reset button** on the WCB
3. The board is detected automatically

![Auto-detect toast showing "board detected — waiting for boot…"](Images/Config_Tool/14-wcb-autoconnect-message.png)

A toast notification confirms detection: *"WCB 1: board detected — waiting for boot…"*. The tool waits for the board to finish booting and then connects automatically.

> **💡 First time?** Auto-Detect will prompt you to pick your board from a list once so the browser can remember it. After that it connects automatically on reset.

---

### Select Port Manually

1. Click **Select Port Manually**
2. A port picker lists all USB-serial ports authorized in the browser

![Manual port picker with an authorized port listed](Images/Config_Tool/15-wcb-connect-manual-already-authorized.png)

3. Press reset on the board — its row flashes green to identify itself
4. Click that row to assign it to this board slot, or use **Select by COM#…** to pick by Windows device name

If no ports are listed yet, click **+ Authorize…** to grant the browser access to your USB-serial devices. The browser shows a list of all connected USB-serial devices — select your WCB and click Connect.

![Browser Web Serial port selector showing multiple devices](Images/Config_Tool/16-wcb-connect-com-port-selector.png)

Each port only needs to be authorized once per browser.

---

### Remote via WCB X

If another WCB is already connected via USB, you can reach additional boards wirelessly through it.

![Connect modal showing the Remote via WCB 1 option](Images/Config_Tool/17-wcb-connect-via-relay.png)

Click **Remote via WCB X** — the board connects through the ESP-NOW mesh with no USB cable needed. This option only appears in the modal when a relay board is already connected.

| Feature | Remote | Direct USB |
|---------|--------|------------|
| Pull Config | ✅ | ✅ |
| Push Config | ✅ | ✅ |
| Identify | ✅ | ✅ |
| TEST / UPDATE Sequences | ✅ | ✅ |
| ESP-NOW Stats / Network Test | ✅ | ✅ |
| Flash Firmware | ❌ | ✅ |
| Update FW | ❌ | ✅ |
| Factory Reset | ❌ | ✅ |

---

## Pushing & Pulling Config

![Board section action bar showing Pull Config and Push Config buttons](Images/Config_Tool/18-wcb-push-pull-header.png)

### Push Config *(per board)*
Sends all settings for that board. The board reboots to apply them, and the tool automatically reconnects and verifies the config was saved.

**Through a relay**, a push too long for one relay session goes as several, the network and restart commands last — see [Management Relay → Pushes of any size](Management-Relay#pushes-of-any-size).

### Push All
The **▶▶ Push All** button in the header pushes to all connected boards in the correct order:
1. Remote boards first (via ESP-NOW relay)
2. Non-relay direct boards next
3. Relay boards last — after all remote boards have received their config

This prevents the relay from rebooting before remote boards have gotten their updates.

### Changing a board's number
Change **WCB Number** in the board's [Board Identity](#board-identity) and push. The board restarts under its new number. Through a relay, a push too long for one relay session goes in two steps — the new number and a restart first, then the rest once the board is heard under its new number (up to 45 seconds) — see [Management Relay → Changing a board's number](Management-Relay#changing-a-boards-number).

**A number another board already has** — the relay's own, another board in the tool, or one heard on the mesh — isn't refused, but the tool asks first:

| Dialog | |
|---|---|
| **⚠ Board Number Already in Use** | Two boards on one number share one radio address, so the mesh can't tell them apart until one of them gets another number: commands for that number reach both or neither |
| **Cancel** *(the default)* | Sends nothing and leaves both boards as they are. **Enter**, **Escape** and a click outside cancel too |
| **Push anyway — two boards on one number** | Pushes it. Choose this only if you're about to give the other board a new number as well |

It asks over USB and through a relay alike.

### Pull Config
Reads the board's currently stored settings and populates the UI. Use this to inspect what's actually on a board, or to start editing from its existing configuration.

**It loads everything the board stores**, however many sequences that is. A board with a full sequence store takes a while to read — up to about 20 seconds over USB, about 30 through a relay — and the tool waits as long as the board keeps sending.

> **💡 Tip:** If the pulled config has different General Settings (password, MAC) than your current session, a dialog asks which settings to keep. Choose carefully — all boards need to share the same baseline.

---

## Terminal

Click **🖥 Terminal** in the header to open the terminal drawer. It shows real-time serial I/O for all connected boards side by side.

![Terminal drawer showing two board panes with live output](Images/Config_Tool/20-terminal-window.png)

Each board gets its own pane with:
- **Debug buttons** — `COMMANDS`, `MAESTRO`, `PWM`, `HCR`, `ETM` and `MGMT` turn that board's debug output on and off (`?DEBUG,ON`, `?DEBUG,MAESTRO,ON`, …). Since 7.0, statistics reports and remote-terminal renewals show only under **MGMT** — see [Debug Mode](Debug-Mode#management-debug-mgmt)
- **Live output** — shows commands sent and responses received
- **Send bar** — type a command at the bottom and press **Send ↵** to send it directly to that board

The tab row at the top shows which boards are visible. Each tab is a checkbox — uncheck a board to hide its pane and focus on the others.

![Terminal tab row showing board checkboxes](Images/Config_Tool/21-terminal-window-wcb-selection-checkboxes.png)

Use **× Clear All** to wipe the output, or **▼ Close** to hide the terminal drawer.

**Boards managed through a [relay](#management-relays) get panes too.** Their serial output is mirrored over the mesh to the relay and routed to the right pane, so you can read a board you can't physically reach. Routine mesh chatter — discovery dumps and RC telemetry — is filtered out so the pane stays readable.

> **💡 If a relayed pane goes quiet** after the relay reconnected, press **Manage all via relay** to re-arm the mirror sessions.

> **📝 Mirror sessions are renewed every 12 seconds** while a board is managed. A board stops mirroring 30 seconds after the last renewal (firmware 7.0+), so closing the tool doesn't leave boards streaming their consoles over the mesh.

---

## Sharing a Board Between Tabs

A USB serial port can only be opened by one page at a time — which used to mean the Config Tool and any other browser tool fought over the same board.

Now a single connection can be **shared across tabs in the same browser**. One tab owns the physical port and relays traffic to the others, so you can have the Config Tool and another tool (a controller's own config page, for example) talking to the same board at once. If the owning tab closes, another takes over automatically.

The **Open** action on an [RC Controller](#rc-controllers) entry uses this — it launches that controller's tool already set up to share the port you're connected on.

---

## Import & Export

### Export
Click **↓ Export** to save your entire configuration as a `.txt` file.

- Filename format: `WCB_system_YYYY-MM-DD.txt`
- Includes all General Settings and all board configs (serial ports, Kyber, Maestro, mappings, sequences)
- Store this as your system backup — you can reload it at any time to restore the full config

### Import
Click **↑ Load File** to load a previously exported `.txt` file.

- All current settings are replaced with the file's config
- The number of board sections updates automatically to match
- A success toast confirms the load, or an error toast explains why it failed

> **💡 Tip:** Export before making major changes, and export again after a successful push. If a board ever needs replacing, load the file and push — no manual re-entry needed.

---

## Firmware Update

If a connected board is running outdated firmware, an **↑ Update FW** button appears next to the Software Version field.

![Board Identity showing the Update FW button](Images/Config_Tool/22-wcb-update-fw-button.png)

Clicking **↑ Update FW**:
- Flashes the application firmware only — saved settings (NVS) are preserved
- Automatically reconnects after flashing and verifies settings survived
- If the tool can't put the board into bootloader mode by itself, it asks you to tap the board's **RESET** button, and waits up to a minute for it

> **📝 Note:** This path requires a **direct USB connection** and puts the board into a normal flash cycle. To update a board you *can't* reach, use OTA below.

---

## OTA Update

Every board card has an **⬆ OTA** button — update firmware with **no BOOT button, no reset, and no download mode**, whether the board is on your desk or buried in a droid.

The tool picks the transport automatically:

| Board is… | Transport |
|---|---|
| Connected directly over USB | Serial, with the link temporarily raised to 921600 (about 30 seconds) |
| Reachable on the mesh via a relay | Wireless over ESP-NOW (about 3 minutes a board, whether the relay is on USB or reached over WiFi through Intellex) |

It also selects the right image for the target's chip (ESP32 vs ESP32-S3) from its configured hardware version.

**It cannot brick a board.** Writes go to the inactive app slot, the image is verified before the boot pointer moves, and any failure — error, timeout, closed tab, lost power — leaves the running firmware untouched.

After the update the board reboots; the tool re-pulls its config and re-arms its terminal automatically.

> **⚠ Requires the `min_spiffs` partition scheme** (two app slots). Release firmware is built this way; a board flashed with a single-app table will reject the update.

> **💡 Combined with a [management relay](Management-Relay), one USB cable updates every board in the droid.**

See [OTA Updates](OTA-Updates) for the full picture, including the otadata gotcha if you also flash with third-party esptool GUIs.

---

## Factory Reset

The **🏭 Factory Reset** button in the action bar opens the Factory Reset modal. It is only enabled when the board is connected directly via USB.

![Factory Reset modal showing two reset options](Images/Config_Tool/23-wcb-factory-reset-modal.png)

The modal explains what will be erased: baud rates, MAC octets, ESP-NOW password, WCB number, hardware version, sequences, and Kyber config — and, on firmware 7.0+, the WiFi settings. (Stored sequences live in a store of their own from 7.0; a board clears them at its next boot once its settings have been erased.) Two options are available:

| Option | What it does |
|--------|-------------|
| **Erase NVS + Load Fresh Firmware** | Complete clean slate — erases all settings AND re-flashes the latest firmware. Use for a true fresh start or a corrupted board. |
| **Erase NVS Only** | Erases all settings but keeps the existing firmware. Board reboots with factory defaults. |

A checkbox **"Push current configuration after flashing"** (firmware flash only) is also available — when checked, the tool automatically pushes your current UI config to the board immediately after flashing.

> **⚠ Factory reset cannot be undone.** Export your config first if you want to preserve it. After erasing, push your config back to restore the board.

---

## Tips & Workflow

**Starting fresh on an existing build:**
1. Connect each board → Pull Config to see what's on it
2. Adjust settings in the UI
3. Export the config as a backup
4. Push All to apply

**Replacing a board:**
1. Load the exported config file
2. Connect the new board → select its hardware version
3. Push Config → done

**Making a targeted change (one board):**
1. Connect only the board you want to change
2. Make the change in the UI
3. Push Config on just that board

**Debugging with the terminal:**
1. Open the Terminal drawer
2. Connect to the board
3. Pull Config to see what's actually saved
4. Make changes and Push — watch the commands go out in the Commands pane

---

## Related Topics

- **[Setup Wizard](Setup-Wizard)** — Guided first-time setup
- **[Getting Started](Getting-Started)** — Driver installation and first steps
- **[Configuration Guide](Configuration-Guide)** — Manual configuration reference
- **[Serial Communication](Serial-Communication)** — Serial port setup and port priority
- **[Kyber Support](Kyber-Support)** — Kyber hardware wiring and configuration
- **[Maestro Control](Maestro-Control)** — Maestro hardware wiring and Control Center setup
- **[Stored Commands](Stored-Commands)** — Sequence syntax and usage
- **[Sequence Builder](Sequence-Builder)** — Building a sequence on a timeline
- **[ESP-NOW Communication](ESP-NOW-Communication)** — Network setup and MAC addressing
- **[ETM](ETM)** — Ensured Transmission Mode deep-dive

---

**Navigation:** [← Setup Wizard](Setup-Wizard) | [Home](Home) | [Configuration Guide →](Configuration-Guide)
