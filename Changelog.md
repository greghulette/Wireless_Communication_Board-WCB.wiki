# Changelog

Version history and release notes for WCB firmware.
---
# Version 6.2.0

### New Features

- **WDP — Wireless Discovery Protocol** — "CDP/LLDP for WCBs." Every board
  advertises its own identity and capabilities on the mesh and learns its
  neighbors into a live table, so the network maps itself. View it with `?WDP`
  (`LIST`/`<n>`/`STATUS`/`DUMP`/`DA`/`POLL`) or the Config Tool's **WDP Mesh**
  panel. Enabled by default; requires ETM. See **[WDP — Wireless Discovery](WDP-Discovery)**.
  - **Dynamic peer membership (auto-join)** — `?WCBQ` is now a **floor, not a
    ceiling**. Boards heard advertising twice are registered as ESP-NOW peers live
    and remembered across reboots, so adding a board no longer means editing every
    other board's quantity. Manage with `?WDP,AUTOJOIN`, `?WDP,ADD`,
    `?WDP,FORGET`, `?WDP,CLEAR`; `?PEERSLIVE` reports the live count. A live
    `?WCBQ` change now reconciles registrations without a reboot.
  - **Temporary peers** — a device can advertise itself as temporary, so the mesh
    adopts it live but never persists it (evicted after ~50 s of silence, gone on
    reboot). Keeps occasional tools from permanently consuming ESP-NOW peer slots.
  - **Controller auto-adopt** — a NaviCore/Sabé heard on the mesh is adopted as the
    controller automatically (a manually pinned controller is never overridden),
    and a board with an attached Maestro flips to Maestro-remote so the controller
    can drive it.
  - **Remote Maestro & WLED auto-config** — boards auto-add remote proxies for
    Maestro and WLED IDs hosted elsewhere, so `;M<id>` / `;L<id>` route correctly
    from anywhere with no cross-board configuration.
  - **Receiver-side PWM output auto-config** — a board named as a remote PWM output
    target configures that port itself on hearing the advert, even if it was
    powered off when the mapping was created. Self-healing: when the driving board
    stops advertising the mapping, the receiver clears its own stale config.
    Manually configured PWM outputs are never auto-removed.
  - **Serial device announce (WDP-DA)** — a device wired to a serial port can
    introduce itself with one `@WDP1 {…}` line every 25–30 s and appear mesh-wide by
    name and firmware version, with no configuration. Inspect with `?WDP,DA`.

- **OTA firmware updates** — update a board's firmware without touching it: no BOOT
  button, no reset, no download mode. Two transports — **USB serial**
  (`?OTALOCAL,*`, which raises the link to 921600 for the transfer, cutting it from
  minutes to about 30 seconds) and **wireless via a relay board** (`?OTA,*`) — both
  driven by the ⬆ OTA button on each board card in the Config Tool.
  **Brick-safe by construction:** writes always go to the inactive app slot, the
  image is verified before the boot pointer moves, and any failure, timeout or power
  loss leaves the running firmware untouched. Requires the `min_spiffs` partition
  scheme. See **[OTA Updates](OTA-Updates)**.

- **Management relay** — flash any spare ESP32 with the WCB_Client `MgmtRelay`
  example and it becomes a transparent USB↔mesh doorway. The Config Tool gives it
  its own card (not a board slot) and can arm every heard board for remote
  management in one click — push, pull, identify, network test, terminal and OTA all
  route through it. Configure, monitor and update an entire droid from one USB
  cable. See **[Management Relay](Management-Relay)**.

- **Remote terminal** — `?RTERM,START,<relayWCB>` mirrors a board's USB serial output
  over ESP-NOW to a connected relay board, so you can read a buried board's output
  without reaching it. USB output on the target is unchanged and S1–S5 are
  unaffected. The Config Tool arms this automatically per managed board and gives
  each one its own terminal pane.

- **WLED lighting integration** — drive stock [WLED](https://kno.wled.ge/) nodes
  over reserved serial ports using WLED's built‑in JSON API (no custom WLED
  firmware, no extra libraries). Power (`ON`/`OFF`/`TOGGLE`), master brightness
  (`BRI`), **preset recall (`PS`, the primary workflow)**, solid color (`COL`),
  effect (`FX`), palette (`PAL`), plus a raw `;L,JSON,` passthrough for the full
  WLED state API. Usable inside stored sequences and `IF`. Uses a hardware UART
  (S1/S2) at 115200; the port is reserved (broadcast disabled) and conflict‑guarded
  against HCR/MP3/Maestro/Kyber/PWM. Config persists in NVS and is included in
  `?backup`. See **[WLED Control](WLED-Control)**.

- **Native Maestro servo verbs** — beyond triggering subroutines, `;M<dev>,<verb>`
  now speaks the Pololu servo protocol directly: `setTarget`, `setSpeed`,
  `setAccel`, `goHome`, `stopScript`, and `sub,<n>[,<param>]`. A bad verb or
  argument is rejected outright — nothing is sent to the Maestro.
  - **Position & status queries** — `getPosition,<ch>`, `getMovingState` and
    `getErrors` land their answers in RAM variables (`m<dev>pos<ch>`,
    `m<dev>moving`, `m<dev>err`) that `IF` can read, so a sequence can wait for a
    servo to settle. Queries are asynchronous, so the query and the `IF` must be
    separate triggers. Cross-board queries route themselves — issue them from the
    asking board, never wrapped in `;w`.
  - `;M<dev>,<n>` is accepted as an exact synonym for `;M<dev><n>`, and takes an
    optional subroutine parameter.

- **Broadcast echo to USB (`?BCAST,OUT,S0,ON`)** — opt-in echo of broadcast traffic
  to the USB console so you can watch the mesh from a terminal. Includes broadcasts
  that arrived on S0 itself, so a command you type comes back — confirmation that it
  was actually accepted and broadcast. Off by default; persisted and included in
  `?backup`.

### Changed

- **WLED is now ID-addressed**, mirroring the Maestro model. Every node gets a
  system-wide unique ID (1–9) and is driven with `;L<id>,…` from anywhere on the
  mesh — no `;W` wrapper needed. A board can host several WLED nodes (one per port)
  and tracks up to 9 slots, locals and auto-learned remote proxies together.
  Configure with `?WLED,<id>:W<wcb>S<port>:<baud>`; clear one with
  `?WLED,CLEAR,<id>`. The old `?WLED,PORT,Sx:baud` form still works and becomes
  WLED 1, and existing single-WLED configs migrate automatically on first boot.
- **Config Tool and Setup Wizard are one page.** The Setup Wizard now runs as a
  guided modal inside the Config Tool rather than a separate app — the splash screen
  still offers both, and the ✦ Wizard button opens it at any time.
- The Config Tool gained **Management Relay** cards, an **RC Controllers** panel for
  controllers heartbeating on the mesh, the **WDP Mesh** inventory panel, a
  per-board **⬆ OTA** button, per-board WLED configuration and live controls, and a
  read-only **mesh: N live peers** badge next to WCB Quantity.
- **Cross-tab port sharing** — one WebSerial connection can now be shared between
  browser tabs, so the Config Tool and other tools can talk to the same board
  without fighting over the port.

### Bug Fixes

- **Boards numbered above 8 or 9 now work everywhere.** A family of legacy caps
  rejected high-numbered boards and relays — remote terminal relays, stats, ETM,
  Maestro, PWM and storage paths all now honour the full 20-board maximum. If a
  high-numbered board or relay behaved as though it wasn't there, reflash it.
- Maestro mesh replies and resource handling improved; queries from a board that
  doesn't host the Maestro now route back correctly.
- Config Tool: fixed phantom terminal panes on relay and direct connections, a
  shared-port board showing "Not Connected" while live, Network Test capture, and a
  read-loop stall that could freeze a second tab on connect.

---
# Version 6.1.0

### New Features
- **HCR Vocalizer integration** — native support for the Human-Cyborg Relations
  Vocalizer on a reserved serial port (one per board). Configure & query with
  `?HCR` (`PORT`/`POLL`/`LIST`/`STATUS`/`REFRESH`/`GET`/`CLEAR`); drive at runtime
  with `;H` — emotions (`STIM`/`SETEMOTION`/`OVERLOAD`/…), muse, WAV playback on
  channels A/B, and WCB-synthesized non-blocking volume fades
  (`VOLUP`/`VOLDN`/`FADEIN`/`FADEOUT`/crossfade). Routable to a remote board's HCR
  (`;W2,;H,…`) and usable inside stored sequences / `IF`. Config persists in NVS
  and is included in `?backup`. See **[HCR Vocalizer](HCR-Vocalizer)**.
- **Variables & Conditional Execution** — persistent named integer variables and
  an `IF` conditional, so one stored sequence can behave differently based on
  flags you set. Set/mutate at runtime with `;V` (set / `TOGGLE` / `INC` / `DEC`),
  manage with `?VAR` (`LIST`/`SET`/`GET`/`CLEAR`), and gate commands with
  `IF,cond^command` (operators `= != < > <= >=`, `AND`/`OR`, timers allowed
  between the `IF` and its command). Up to 100 variables/board, saved to NVS and
  included in `?backup`. See **[Variables & Conditional Execution](Variables-and-Conditionals)**.
- **Config Tool variables manager** — list/add/edit/delete variables on a
  connected board; they round-trip through Pull/Push Config and system-file
  export. The sequence editor shows an `IF` and its gated command on one line.
- **Custom cold-boot bootloader (ESP32-S3)** — release S3 firmware now ships a
  short-watchdog bootloader so a board that stalls in the pre-app boot window
  (cold / marginal power) auto-resets and retries instead of sitting dark. The
  boot banner reports which bootloader is installed.

### Bug Fixes
- **`;w` routing** — restored the legacy single-digit no-comma form so payloads
  that begin with a digit (e.g. `;w2100`) route correctly again; two-digit
  targets (10–20) still use the comma form (`;w13,command`).
- **Backup restore** — backups written by 6.0.x with a leading-zero checksum now
  verify and restore correctly (previously ~1 in 16 were rejected). Important for
  restoring config after a partition-layout update.
- **Backup of variables/HCR/MP3/Maestro with a custom delimiter** — backup lines
  now use the correct separators throughout, so restores onto boards with a
  non-default command delimiter no longer drop those settings.
- **ESP-NOW range** — reverted an unintended WiFi TX-power reduction; boards keep
  their full ESP-NOW range.

### Changed
- Setting a variable to the value it already holds no longer writes flash.

---
# Version 6.0.1



### New Features
- Serial Raw Debuggging added (?DEBUG,RAW,ON/OFF)
- Update onboard LED pin to match your ESP32S3 Dev Kit via command line and web page
  - ?LED,PIN,x where x is the pin that you are using is the new command for this function.  

### Bug Fixes
- Serial raw mapping fixed.  Had an issue with passing DFPlayer mini packets that was resolved.
- Fixed bug in Maestro if sequence number was higher than 256
- Fixed bug in ETM for boards with WCB ID higher than 9
- Fixed bug in remote terminal for boards with ID higher than 9

---
# Version 6.0


### New Features

- **ETM (Ensured Transmission Mode)** — New reliable ESP-NOW delivery layer with ACKs, retries, heartbeats, duplicate detection, and optional CRC32 checksums. Per-board delivery stats via `?stats`
- **ETM Network Characterization** — `?ETM,CHAR` runs a 3-phase latency/loss test across online boards and recommends a timeout value
- **MP3 Trigger** — Native driver for MP3 Trigger v2.x, assignable to any serial port, controlled via `;A,...`

## Changed Features
- **20-WCB Support** — Maximum raised from 9 to 20. Special internal targets moved to 97/98, freeing those IDs for real peers
- **Multi-Maestro** — Up to 5 Maestros per WCB, each on its own serial port and ID, with automatic command routing
---

## Command Structure

- All commands now follow `?CATEGORY,subcommand,value` — legacy shorthands remain fully backward compatible
- Append `,?` to any command for built-in help — e.g. `?ETM,?`, `?MAP,?`, `?MAESTRO,?`
- **`;w` extended** — comma delimiter enables 2-digit WCB targets (`;w13,command`); single-digit format unchanged
- **`?ETM`** — new, see ETM above
- **`?MAESTRO`** — redesigned to support multiple Maestros in one command (`?MAESTRO,M1:W1S1:57600,M2:W2S1:57600`)
- **`?MAP`** — serial and PWM mappings unified under one command; supports local and remote destinations
- **`?MP3`** — new, configure and manage MP3 Trigger
- **`?LABEL`** — new, assign human-readable names to serial ports
- **`?BCAST`, `?BAUD`, `?DEBUG`** — restructured to consistent format, legacy syntax still works

---

## Wizard & Config Tool *(entirely new)*

- **Setup Wizard** — guided first-time configuration, auto-pushes complete config to each board
- **Config Webpage** — full UI for all settings, color-coded per-board sections, sticky jump nav, remote push, web terminal, version tracking
- **Push/Pull Config** — Send or request full board configuration over ESP-NOW without physical access
- **Remote Terminal** — Monitor a remote board's serial output over ESP-NOW from a single USB connection
---


## Version 5.4 

**Release Date:** January 26, 2026  
**Version String:** `5.4_261550RJAN2026`

### New Features
- **Serial Mapping System Enhancement**: Updated serial mapping commands to use consistent `Sx` notation for both source and destination ports
  - Format: `?SMSS3,S1,S5` (was `?SM3,S1,S5`)
  - Removal format: `?SMRS3` (was `?SMR3`)

- **Broadcast Control Refinement**: Separated broadcast input and output control for granular filtering
  - `?SBIx1` / `?SBIx0` - Enable/disable broadcast INPUT from a port (prevents port from triggering broadcasts)
  - `?SBOx1` / `?SBOx0` - Enable/disable broadcast OUTPUT to a port (prevents port from receiving broadcasts)
  - Independent control allows one-way broadcast blocking
  - Serial mappings automatically enable input blocking to prevent broadcast loops
  - Deprecation notice: `?Sx0/1` still works but will be removed in future versions (use `?SBOx0/1` instead)


### Bug Fixes
- **Fixed `?WCB_ERASE` command**: Now properly clears the `stored_cmds` namespace
  - Previously missed clearing user-defined stored commands
  - All NVS namespaces now correctly erased on full reset

### Migration Notes
**To update broadcast control:**
1. Replace `?S31` with `?SBO31` (broadcast output enable for Serial3)
2. Replace `?S30` with `?SBO30` (broadcast output disable for Serial3)
3. Use `?SBI31` to allow Serial3 to trigger broadcasts (input enable)
4. Use `?SBI30` to block Serial3 from triggering broadcasts (input disable)

### Examples
**Broadcast filtering scenarios:**
```
?SBI30^?SBO31    # Serial3: Block INPUT, Allow OUTPUT (receive only, doesn't trigger broadcasts)
?SBI31^?SBO30    # Serial3: Allow INPUT, Block OUTPUT (can trigger broadcasts, doesn't receive them)
?SBI30^?SBO30    # Serial3: Complete isolation (no broadcast interaction)
?SBI31^?SBO31    # Serial3: Full broadcast participation (default)
```

### Deprecation Notice
- `?Sx0` and `?Sx1` commands are deprecated in favor of `?SBOx0` and `?SBOx1`
  - Old commands still functional but will be removed in v6.0
  - Update your configurations to use new broadcast output control syntax

## Major Version 5.3 

**Release Date:** November 2025

### New Features
- PWM Passthrough
- Added ESP-NOW statistics back into the code.  This is only for Unicast messages.  There is no reliable method to track broadcast messages withought adding code that would slow down the proccessing of the messages.
- Added Serial Labeling for ease of user interaction.
- Added a backup method that prints all user configurable data to the screen for the user to copy in into a text document.  All data can be captured in a single chained command and pasted as a single action.
- Added an option for checksum to ensure data/command integrity

### Bug Fixes
- Fixed Baud Rates persistent storage
- Fixed Timers bug where timers were not working without debugging on
- Fixed LED initialization bug

---
## Version 5.2

**Release Date:** July 2025

### New Features
- Timer-based command execution with `;T` syntax
- Enhanced Kyber support with Local and Remote modes
- Kyber Debug feature added (maestro debugging)


---

## Version 5.0

**Release Date:** November 2024

### Major Changes
- **Command structure redesign** - New syntax for all commands
- Separated local functions (`?`) from routing commands (`;`)
- Introduced WCB-to-WCB routing syntax (`;W2;S1`)

### New Features
- Stored command system with NVS persistence
- Configurable command delimiter
- Configurable function identifiers
- Key-value stored command system
- List and erase stored commands

### Improvements
- FreeRTOS task-based architecture
- Asynchronous command queue processing
- Better memory management
- Enhanced error handling

### Breaking Changes
- **All command syntax changed** - Old firmware commands not compatible
- Must reconfigure all stored commands
- Stealth controller configs need updating

---

## Version 4.x

**Release Date:** 2024

### Features
- Kyber support (basic)
- Maestro serial control
- ESP-NOW unicast and broadcast
- 5 serial ports operational
- Basic stored commands (array-based)

### Improvements
- Stable ESP-NOW communication
- Reliable serial bridging
- Persistent baud rate storage

---

## Version 3.x

**Release Date:** 2023

### Features
- ESP-NOW wireless communication
- Serial port bridging
- Configurable baud rates
- Basic command routing
- Hardware version support (V1.0, V2.1)

### Improvements
- Added broadcast control per port
- MAC address customization
- ESP-NOW password protection

---

## Version 2.x

**Release Date:** 2023

### Features
- Serial-to-serial bridging
- Multiple hardware versions
- Basic configuration via commands

---

## Version 1.x (Initial Release)

**Release Date:** 2022

### Features
- Basic serial port routing
- ESP-NOW proof of concept
- Version 1.0 hardware support

---

## Hardware Version History

### Version 3.2 (2025)
- ESP32-S3 based
- Refined layout from V3.1
- Updated pin assignments

### Version 3.1 (2024)
- ESP32-S3 based
- DIY-friendly design
- External NeoPixel support
- Updated pin assignments

### Version 2.4 (2024)
- Minor pin revisions from V2.3
- Improved layout

### Version 2.3 (2024)
- Pin assignment updates
- Improved serial port routing

### Version 2.1 (2023)
- First custom PCB design
- Integrated ESP32-PICO-MINI-02
- Onboard NeoPixel
- 5V terminal block

### Version 1.0 (2022)
- LilyGo T7 V1.5 based
- Proof of concept
- Basic functionality

---

## Migration Guides

### 2.x to 3.x and higher

**Required changes:**
1. Update all commands to new syntax:
   - Old: `W2S1:PP100` → New: `;W2;S1:PP100`
   - Old: `#C1` → New: `;C1` or `;Ckey`
2. Re-store all saved commands with new syntax
3. Update Stealth controller config.txt
4. Reconfigure WCB settings

**Process:**
```
?ERASE,NVS                        // Clear old settings
?HW,21^?WCB,1^...                 // Reconfigure
?SEQ,SAVE,wave,;M11^...           // Re-store commands
```

### 3.x to 4.x

**Changes:**
- Kyber support added
- Maestro control via WCB
- Enhanced stored commands

**No breaking changes** - commands compatible

---

## Known Issues

### Current (v5.5)

**Minor Issues:**
- Software serial (Serial3-5) unreliable above 57600 baud
- Timer commands limited to 30 minutes max delay

**Workarounds:**
- Use hardware serial (Serial1-2) for >57600 baud
- Chain multiple timer groups for longer sequences

### Resolved in Previous Versions

- ✅ Kyber GPIO conflicts (fixed in v5.1 with priority system)
- ✅ NVS namespace length errors (fixed in v5.1 with shorter names)
- ✅ ESP-NOW broadcast loops (fixed in v5.1 with flag system)
- ✅ Serial buffer overflow (fixed in v5.1 with queue system)
- ✅ Local WCB identifier ignoring local ID (fixed in v5.5)

---

## Upcoming Features

**Not guaranteed - community feedback welcome**

---

## Compatibility Matrix

| Firmware | HW v1.0 | HW v2.1 | HW v2.3 | HW v2.4 | HW v3.1 | HW v3.2 |
|----------|---------|---------|---------|---------|---------|---------|
| v5.5 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v5.4 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v5.3 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v5.2 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v5.1 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v5.0 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v4.x | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| v3.x | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

✅ Fully supported | ⚠️ Limited support | ❌ Not supported

---

## Support Policy

**Current version:** v5.5
- Full support and updates
- Bug fixes and improvements
- New feature development

**Previous version:** v5.4
- Full support
- No new features

**Older versions:** v5.3 and earlier
- Full support
- Upgrade recommended

---

## Contributing

### Reporting Bugs

1. Enable debug mode: `?DEBUG,ON`
2. Capture serial output
3. Note firmware version: Check boot message
4. Capture backup with `?backup`
5. Post on Astromech.net forums with:
   - Hardware version
   - Firmware version
   - Debug output
   - Steps to reproduce

### Feature Requests

Post on Astromech.net forums or Discord with:
- Description of feature
- Use case
- Benefits

### Code Contributions

- Repository: GitHub - greghulette/Wireless_Communication_Board-WCB
- License: GPL-3.0
- Pull requests welcome

---

## Related Topics
- [Getting Started](Getting-Started)
- [Technical Specifications](Technical-Specifications)
- [FAQ](FAQ)

---

**Navigation:** [← Technical Specs](Technical-Specifications) | [Home](Home) | [Ordering →](Ordering)