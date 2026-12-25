# Changelog

Version history and release notes for WCB firmware.
---
# Version 7.2

The first release since 7.1.2. A board with 8 MB of flash now keeps up to 1,000 sequences in a 120 KB store, `;R` repeats a stored sequence until a condition holds, and an HCR vocalizer can list its WAV files. Plus a round of memory fixes for a board hosting its WiFi access point. The first published build of the line is **7.2.1**.

### Upgrading from 7.1.2

- **Your settings and stored sequences come through.** Update the usual way — the Config Tool's **Update FW**, Intellex, or [OTA](OTA-Updates) through a relay.
- **On a board with 8 MB of flash or more, the first USB update is a full one.** The Config Tool measures the flash, sees the board's partition table is the old one, and writes the new table, its bootloader and the firmware once (*Partition table mismatch — performing one-time full update*). Settings are kept. At the first boot the board moves its sequences into the new store and says so: `[SEQ] Moved 26 sequence(s) (3412 bytes) from the 128 KB store into wcbfs.` See [Stored Commands → The 8 MB store](Stored-Commands#the-8-mb-store).
- **An OTA update, an Arduino IDE build, or a 4 MB board keeps the 32 KB store.** Only a USB update from the Config Tool (or Intellex, which uses it) writes the new partition table. Do one USB **Update FW** on each board that should get the larger store.
- **Going back to 7.1 after the move:** 7.1 can't see the new store, so the board shows only the sequences saved since. They come back when you update again, merged with anything saved meanwhile. Take a `?BACKUP` before downgrading.
- **Use the current Config Tool.** Intellex users: press **Update tools**.

### New Features

- **The 8 MB sequence store** — on a board with 8 MB of flash or more, sequences live in a 4 MB partition of their own (`wcbfs`): **120 KB and up to 1,000 sequences**, up from 32 KB. Every sequence can still be 3,999 characters. `?VERSION` says which store a board has (`Sequence store: 122880 bytes, 1000 sequences (partition wcbfs)`), and the Config Tool's Stored Sequences pager counts against it. The whole store still comes through a relay in one config pull. See **[Stored Commands](Stored-Commands#the-8-mb-store)**.
- **`;R` — repeat a stored sequence** now, then every so many milliseconds, until a variable says to stop or a number of runs is reached: `;R<key>,<ms>,<max>[,UNTIL,<condition>]`. Each run is a fresh run, so the `IF`s inside it see your variables as they are at that moment — poll a lift until it's down, wait for a flag, pulse a light. 100 ms to 30 minutes between runs, 1 to 10,000 runs, up to 4 repeats at once. `;R<key>,STOP` stops one, `;R,STOP` stops them all, `;R` lists them; `?STOP` ends every repeat too. See **[Repeating Sequences](Repeating-Sequences)**.
  - **In the Config Tool:** the Sequence Builder's library has **WCB · Actions → Repeat**, with a sequence picker and the interval and count as fields.
- **The HCR WAV list** — HCR vocalizer firmware v7 lists the WAV files on its SD card, one entry at a time. `?HCR,GET,WAV,<n>` prints entry `n` on this board's console (`[HCR] WAV 0 = 0,3249,0000Leia.wav`: file number, duration in ms, name); `;H,WAVLIST,<n>` asks for it and broadcasts the reply, for a controller or another board. A WAV-list reply to a raw `;H,RAW,<QLn>` is broadcast too, where it used to go nowhere. Thanks to Jessica Janiuk ([#21](https://github.com/greghulette/Wireless_Communication_Board-WCB/pull/21)). See **[HCR Vocalizer → The WAV list](HCR-Vocalizer#the-wav-list)**.

### Changed

- **An `IF` or `UNTIL` value must be a number or `true`/`false`.** `IF,lift=true` used to compare `lift` with 0; it now compares with 1 (`false` is 0). Any other value, such as `IF,lift=yes`, also used to mean 0; now the condition is never true, so the `IF` skips its command, and a `;R … UNTIL` with it is refused when it starts. The Sequence Builder flags both. See [Variables and Conditionals](Variables-and-Conditionals).
- **The Sequence Builder zooms out to 30 minutes**, or to the whole of a longer sequence, and **Fit** fits it. The view used to stop at about 3½ minutes. The ruler and the time readouts show hours past an hour.
- **Serial input waits when the command queue holds 2 KB of it.** A burst of long typed or pasted lines while the board is busy waits in the serial buffer instead of taking the board's memory. A command still waiting after 30 seconds is dropped, as for a full queue. `?STATS` counts the waits.
- **`?WIFI` reports the access point's incoming frames**: how many were copied out of the WiFi driver's buffers and how many multicast frames were dropped.

### Bug Fixes

- **A board hosting its access point keeps about 10 KB more memory free** with a computer connected:
  - the WiFi console's command queue no longer holds 9.7 KB for as long as the access point is up; each waiting command takes only its own size;
  - each frame from a computer leaves the WiFi driver's 2.4 KB receive buffer at once;
  - multicast frames (a Mac's or PC's network discovery) are dropped on arrival, since nothing on the access point listens for them.
- **A stuck WiFi console client no longer holds the board's memory.** A client that stopped reading kept about 6.5 KB tied up after the board closed it, until the computer left the access point; that could hold every other client's output back. The board now resets the connection when it closes it, and a slow client can have at most two segments of output waiting. When the last computer leaves the access point, any connection it left behind is reset too.
- **An HCR WAV-list entry with a long file name** (past about 38 characters) is no longer dropped; names up to the mesh's limit come through whole.

### Known Issues

- **A computer joining a WCB's access point can wait up to 47 seconds for an address.** The cause is still being looked for.
- **A WCB going silent mid-run** was seen on the bench in long test runs and couldn't be reproduced on demand. The loop watch will show where it stopped if it happens again.

### Compatibility

- **NaviCore:** works with the current NaviCore firmware (WCB_Client 1.20.0). Its config tool has the `;R` commands in its library.
- **Relays:** a store of 1,000 sequences comes through a relay in one config pull when the relay is current — a WCB on 7.1 or later, or WCB_Client 1.20.0 or later.
- **HCR vocalizer:** the WAV list needs vocalizer firmware v7 or later. An older one doesn't answer: `?HCR,GET,WAV` prints *no reply (the WAV list needs vocalizer firmware v7 or later)* after 1.5 s.
- **Config Tool and Intellex:** use the current Config Tool. Intellex users: press **Update tools**.

---
# Version 7.1

The first release since 7.0.1. The whole mesh now keeps to one radio channel — and follows a WiFi network across channels — the Config Tool gains a Sequence Builder, and a management relay carries configs, results and pushes of any size. Plus a round of reliability fixes, among them a board that clears a wedged ESP-NOW transmit by itself. The first published build of the line is **7.1.1**.

### 7.1.2

- **A Kyber board's target list keeps to what you gave it.** On the board that hosts the Kyber in targeted mode (`?KYBER,LOCAL,S<n>,M...`), learning a Maestro from another board's announcement used to add a Kyber target for every Maestro in its table that had none, including ones the list deliberately left out. If another board's Maestro of the same number was already a target, the Maestro it had just learned got none. Now a remote Maestro's target follows its Maestro entry. A new one, typed with `?MAESTRO` or learned over WDP, adds its own target and nothing else, and `?MAESTRO,CLEAR` removes it. `?BACKUP` writes each target with its own Maestro's baud. Only the board that hosts the Kyber needs the update. See [Kyber Support](Kyber-Support#kyber-local-mode).

### Upgrading from 7.0.1

- **Your settings and stored sequences come through.** Update the usual way — the Config Tool's **Update FW**, Intellex, or [OTA](OTA-Updates) through a relay. The partition layout is unchanged (`min_spiffs`).
- **A board in WiFi JOIN mode needs an access token.** It keeps WiFi off until it has one, and says so at every boot. Set one and reboot: `?WIFI,TOKEN,<token>`, then `?REBOOT`. ESP-NOW keeps working meanwhile, so the board stays reachable through the mesh. See [WiFi → The Access Token](WiFi#the-access-token).
- **Channel sync is on by default.** Once your boards are on 7.1, a board joined to a WiFi network on another channel moves the whole mesh to it. Turn it off on every board with `?CHSYNC,OFF` (or **Channel Sync** in the Config Tool) if you'd rather it didn't.
- **Update every board, and NaviCore.** A board on older firmware doesn't follow a channel move and is left behind; the [WDP Mesh](Config-Tool#wdp-mesh) panel tags each one *older firmware: won't follow a channel move*. Results and pushes of any size through a relay need the board and the relay current too.
- **An OTA refused for size** means the board still has the old 1.25 MB partition layout from a USB flash before 6.1.0. The Config Tool says so now; one **Update FW** over USB fixes it. See [OTA Updates](OTA-Updates#the-old-partition-layout--begin-rejected-for-size).
- **Use the current Config Tool, and Intellex 0.2.6.** Intellex users: update Intellex itself (**Update Intellex**), then press **Update tools**. Intellex 0.2.6 signs in with a board's access token.

### New Features

- **Channel sync** — the whole mesh on one radio channel. The board that leads moves everyone with it, and a leader that misses a board it knows searches the other channels and brings it home. `?CHSYNC,MOVE,<ch>` on one board moves the whole running mesh, no reboot for a board without WiFi. On by default; needs ETM and WDP. See **[Channel Sync](Channel-Sync)**.
  - **JOIN follows its network.** A board joined to a WiFi network that's on another channel moves the mesh there, and finds the network again when the router changes channel.
  - **`?REGION,<cc>`** — the WiFi region, which decides whether channels 12–13 exist. `01`, world-safe channels 1–11, is the default.
  - **In the Config Tool:** Mesh Channel, Region and Channel Sync in General Settings (Advanced), and a **Channel** column in the WDP Mesh panel showing who leads.
- **The WiFi access token** — the WiFi console's login. `?WIFI,TOKEN,<token>` sets it; a client signs in with `?AUTH,<token>`, and Intellex asks for it once. **JOIN mode requires one.** It's on the Config Tool's board card too. See **[WiFi](WiFi#the-access-token)**.
- **Sequence Builder in the Config Tool** — lay a stored sequence out on a timeline: drag commands from the DroidNet command library (the one NaviCore's tool uses, with the WCB's own commands added), place them to the millisecond, line them up against other sequences, preview the timing and apply. It writes the `;T` delays and warns about anything the board wouldn't run as drawn. Each sequence row also shows a timing strip. See **[Sequence Builder](Sequence-Builder)**.
- **Configs of any size through a relay** — a config pull goes in up to 64 parts, about 184,000 characters, more than any board's config can reach: whatever a board can store comes through. Over 16 parts needs the board on 7.1. See **[Management Relay](Management-Relay#large-configs-come-in-parts)**.
- **Stats, network tests and sequence lists of any size through a relay** — `?MGMT,STATS`, `?MGMT,ETM,CHAR`, the sequence-names list (`?MGMT,SEQ`) and one long sequence (`?MGMT,SEQGET`) come in parts and arrive whole, when the board and the relay are both current (a WCB on 7.1, or WCB_Client 1.20.0). An older requester still gets `[ERROR] Result too large to relay` for a result it can't take in parts. See **[Management Relay](Management-Relay#stats-and-network-tests-of-any-size)**.
- **Pushes of any size through a relay** — the Config Tool sends a long push as several sessions, the network and restart commands last; one long sequence goes as one long session to a board and relay on 7.1. The Config Tool used to refuse a relay push over 2,864 characters. See **[Management Relay](Management-Relay#pushes-of-any-size)**.
- **WDP capability tags** — every WCB advertises what its firmware takes (`mgmt.rx24`: a 24-chunk push session), shown as `Tags` in `?WDP,<n>` and read by the Config Tool. See **[WDP](WDP-Discovery#capability-tags)**.
- **Test-only switches** `?DEBUG,RESULTPART` and `?DEBUG,ONEREPLY`, for testing results in parts and how older relays ask. Not for use on a droid.

### Changed

- **A relay OTA takes about 3 minutes a board**, down from about 4½ with the relay on USB and about 10 over WiFi through Intellex. The Config Tool keeps several packets in flight, so it works with the firmware already on your boards.
- **Changing a board's number through a relay** goes in two steps when the push is longer than one relay session: the new number and a restart first, then the rest once the relay hears the board under its new number (up to 45 seconds). The board then shows once, under its new number. See **[Management Relay](Management-Relay#changing-a-boards-number)**.
- **A sequence saved through a relay is checked.** **SAVE/UPDATE** on a sequence row asks the board what it now holds and, through a WCB relay, sends the save again if it didn't arrive — up to three tries — then says whether it stored. Through NaviCore or a MgmtRelay it is sent once and the Config Tool asks you to pull the board to confirm. See **[Config Tool](Config-Tool#stored-sequences)**.
- **Pushing a number another board already has asks first** — over USB or through a relay, with **Cancel** the default. Two boards on one number share one radio address. See **[Config Tool](Config-Tool#changing-a-boards-number)**.
- **An OTA refused for size says why**: the old partition layout, and the one USB **Update FW** that fixes it.
- **A USB flash asks for a RESET tap** when the flasher can't put the board into bootloader mode by itself in two tries. A WCB 2.4 has no BOOT button, and some computers and hubs are too slow for the automatic reset.
- **ETM characterization takes its 3.6 KB of memory only while it runs**, so every board has that much more free the rest of the time. A run with no 3.6 KB block free is refused and says why.
- **The WDP Mesh, RC Controllers and Management Relays panels follow the Config Tool's light theme.**

### Bug Fixes

- **A wedged ESP-NOW transmit clears itself.** A board whose radio takes frames and never sends them restarts ESP-NOW, then — with WiFi off — its WiFi driver, and as a last resort restarts itself, at most twice in a row. It used to stay off the mesh until it was rebooted. `?STATS` counts the wedges. See **[Debug Mode](Debug-Mode#mesh--esp-now-transmit-problems)**.
- **A 3,999-character stored sequence saves on a classic ESP32 too**, even one hosting its access point. A classic board could run out of memory saving more than about 2,400 characters; the save now goes straight from the command line into the store. See **[Stored Commands](Stored-Commands#storage-architecture)**.
- **The Config Tool loads a full sequence store**, over USB and through a relay, however many sequences it holds. A USB pull of a big store was cut off part-way, a relay pull of one could run out of time, and nearly 3,000 sequences took about 15 seconds to fill the table — now well under a second.
- **A board gives back the memory a relayed request or an OTA used.** It no longer keeps up to about 8 KB tied up until its next reboot after a relayed `?STATS` or network test, or after an OTA — even an aborted one, or a stray OTA packet.
- **A `?BACKUP` of a full sequence store no longer trips the loop watch**, whose `[HANG]` line landed inside the backup's chain and broke its checksum.
- **`?SEQ,NAMES` reads the store when asked**, instead of answering "try again" for 5 seconds after a background read failed.
- **Changing a board's number through a relay works.** The push was addressed to the new number, which the board doesn't answer to until the push has run, so it never arrived.
- **A relay push** with an accented or other non-ASCII character, or cut just after a space, arrives intact, and a command the board can't reassemble whole, short of memory, is dropped instead of run with a piece missing.
- **`?WIFI,JOIN` on a board hosting an access point waits for the reboot**, as it says. It started joining at once, underneath the running access point.
- **The WiFi console echoes a client's close** with its status code and closes cleanly, so a Windows client no longer sees a dropped connection.
- **Config Tool:** a port label's device list no longer closes while you type when something else on the page scrolls.

### Known Issues

- **A computer joining a WCB's access point can wait up to 47 seconds for an address.** The cause is still being looked for.
- **A WCB going silent mid-run** was seen on the bench in long test runs and couldn't be reproduced on demand. The loop watch will show where it stopped if it happens again.

### Compatibility

- **NaviCore:** works with the current NaviCore firmware, built with WCB_Client 1.20.0 and WcbCmd 0.9.2. An older NaviCore doesn't follow a channel move, and one built with WCB_Client 1.18.1 or earlier shows no sequences for a board whose list is too long for one reply (from about 180 sequences).
- **MgmtRelay:** rebuild it with WCB_Client 1.20.0 for channel sync and for stats and network tests of any size.
- **Your own WCB_Client devices:** 1.19.0 or later takes part in channel sync — see [Third-Party Integration](Third-Party-Integration#channel-sync--following-the-mesh).
- **Config Tool and Intellex:** use the current Config Tool. Intellex users: Intellex 0.2.6 (the access token), then **Update tools**; the Sequence Builder needs Intellex 0.2.2 or later.

---
# Version 7.0

The first release since 6.2.1. WCBs can now host or join WiFi, stored sequences get a store of their own, and a long list of reliability fixes lands across serial, PWM, HCR, Kyber/Maestro and ETM. The first published build of the line is **7.0.1**.

### Upgrading from 6.2.1

- **Your settings and stored sequences come through.** Update the usual way — the Config Tool's **Update FW**, Intellex, or [OTA](OTA-Updates) through a relay — and the board keeps every setting. Its stored sequences move into the new sequence store on their own at the first boot. A factory reset — the Config Tool's **Factory Reset**, or Intellex's **Full Wipe & Flash** — erases everything, as before.
- **Use the 7.0 Config Tool with 7.0 boards.** Intellex users: press **Update tools**, or use Intellex 0.2.1 or later. An older Config Tool still works, except that a managed board's remote terminal goes quiet 30 seconds after it was armed.
- **Going back to 6.2.1:** 6.2.1 can't read the new sequence store, so a downgraded board shows no stored sequences. Take a `?BACKUP` before downgrading. Other settings are unaffected.
- **The partition layout is unchanged** (`min_spiffs`), so no full reflash is needed.

### New Features

- **WiFi** — a WCB can host an access point (`?WIFI,AP,<ssid>,<password>`) or join an existing network (`?WIFI,JOIN,<ssid>,<password>`), always on the mesh's own channel so ESP-NOW keeps working. **Off by default** (`?WIFI,OFF`); `?WIFI` shows the status. Changes apply at the next reboot, and an access point always needs a password of 8 or more characters. See **[WiFi](WiFi)**.
  - **A command console over WiFi** at `ws://<board>/ws` — the same console as USB, for two clients at once. A slow or vanished client loses output lines or is closed; it can no longer stall the board or exhaust its memory.
  - **WiFi settings on the Config Tool's board card** (Advanced mode).
- **A sequence store of its own** — stored sequences leave the shared settings storage for a store of their own: **32 KB** of sequences, each up to **3,999 characters** (6.2.1 fitted about 50 typical sequences, and a long one could fail to save with "NVS write rejected"). `?NVS` shows how full it is. See **[Stored Commands](Stored-Commands)**.
- **`?NVS`** — how full the settings storage is, namespace by namespace, plus a line for the sequence store. Read-only.
- **Sequence pager in the Config Tool** — the Stored Sequences table shows 5/10/25/50/All at a time, with a filter on name or contents and how much of the 32 KB store is used.
- **Large configs pull in parts** — a board whose config is over 2,912 characters can now be pulled through a relay (`?MGMT,PULL,<n>,P`). The relay must be current: a WCB on 7.0, or a MgmtRelay built with WCB_Client 1.17.1 or later. See **[Management Relay](Management-Relay)**.
- **Serial-attached devices (WDP-DA) are saved** on their second announce, shared with every board, and kept until forgotten — `?WDP,DA,FORGET,S<n>[,<type>]`, `?WDP,DA,CLEAR`, or **Forget** in the WDP Mesh panel. Up to four devices per port. See **[WDP — Wireless Discovery](WDP-Discovery)**.
- **Loop watch** — a board whose main loop stops for 15 seconds says where, on its USB console: `[HANG] loop() stuck …`. See **[Debug Mode](Debug-Mode)**.
- **Test-only fault switches** (`?DEBUG,FAULT,…`) that force failure paths a working board never reaches. Not for use on a droid.

### Changed

- **`?DEBUG,MGMT` carries the management chatter** — other boards' statistics reports and remote-terminal renewals — so `?DEBUG,ON` shows only the commands you're debugging.
- **Remote terminals end on their own** 30 seconds after the last `?RTERM,START`. The Config Tool renews them every 12 seconds while a board is managed, so a closed page no longer leaves boards mirroring their consoles over the mesh.
- **A sub-sequence can be called more than once.** A sequence that calls the same sub-sequence twice runs it both times; 6.2.1 refused the second call as a loop. Sequences nest up to 8 levels deep. A sequence that calls itself, directly or through others, is still refused, as it has been since 6.2.1.
- **Timer chains are stricter.** A chain is timed only when one of its parts is a real `;T<number>` token; a delay over 30 minutes is capped with a message; a negative delay refuses the whole chain.
- **`?LED,PIN` refuses pins that would lock a board out** — flash and PSRAM pins, the USB console's UART, the ESP32-S3's USB pins, and pins a serial port or PWM output uses.
- **One port, one owner.** Devices, PWM, the Kyber and serial mappings refuse a port another of them already uses. **Kyber LOCAL takes only its own port, which must be S1 or S2**; the other hardware port is free for a Maestro, a device or PWM. Moving or clearing the Kyber gives its old port back (9600 baud, broadcasts on).
- **More speed on S3–S5 for devices.** The HCR and WLED accept up to 57600 on S3–S5 (was 9600), and the MP3 Trigger takes 9600 or 38400 on any port. `?BAUD` refuses 128000 and 256000 on S3–S5, and warns at 115200.
- **Maestro subroutines are 0–127** in every `;M` form; a higher number is never sent.
- **A line too long** for its port (4,096 characters on S1–S5, 32,768 on USB) or for the free memory is **dropped whole**, with a message, instead of being cut short and half-run.
- **ESP-NOW sends are paced**, and a board says when frames are given up, when its transmit stalls and when it recovers (`[MESH] …`). `?STATS` counts the frames not sent.
- **ETM** no longer acknowledges a command its queue can't take — the sender retries instead — and a rebooted board's first commands are no longer dropped as duplicates.
- **Config Tool:** the ETM **Missed Heartbeats** default is now 5, matching the firmware.

### Bug Fixes

- **PWM output pulses are clocked by hardware**, so other work can no longer stretch them.
- **Soft serial S3–S5:** a level-triggered receiver, transmit clocked by hardware, a first line after boot that arrives whole, and baud changes that can't crash a board short of memory.
- **HCR:** a status readback that works on S3–S5, and a graceful stop (`;H,STOP,GRACEFUL`, `;H,STOPEMOTE,GRACEFUL`, fn 20/21) that really is graceful.
- **Kyber and Maestro:** ports a device has taken are respected by mappings and by each other, and the `?KYBER,LIST` setup line uses each Maestro's own baud.
- **ETM:** boot announces, duplicate filtering and ACK accounting; `?ETM,CHAR` counts only ACKs from the boards each phase sent to.
- Many more fixes across the firmware and the Config Tool.

### Known Issues

- **A computer joining a WCB's access point can wait up to 47 seconds for an address.** The cause is still being looked for.
- **A board's ESP-NOW transmit can stall after heavy load, until it is rebooted.** It's rare. The board says so on its console (`[MESH] ESP-NOW transmit stalled …`); NaviCore now detects and recovers from it on its own, but a WCB doesn't yet.
- **A WCB going silent mid-run** was seen twice on the bench in long test runs and couldn't be reproduced on demand. The new loop watch will show where it stopped if it happens again.

### Compatibility

- **NaviCore:** works with the current NaviCore firmware, built with WCB_Client 1.18.1 and WcbCmd 0.9.2.
- **Config Tool and Intellex:** use the 7.0 Config Tool. Intellex users: **Update tools**, or Intellex 0.2.1 or later.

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