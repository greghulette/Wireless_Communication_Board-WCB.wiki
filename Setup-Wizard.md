# WCB Setup Wizard

The WCB Setup Wizard walks you through configuring your entire WCB network — then flashes all your boards at the end. It handles single-board and multi-board setups equally well.

🔗 **[Launch the WCB Setup Wizard](https://greghulette.github.io/Wireless_Communication_Board-WCB/Wizard)**

> **📝 The Wizard and the [Config Tool](Config-Tool) are the same page.** The Wizard runs as a guided modal over the Config Tool — pick it from the splash screen, or open it any time with the **✦ Wizard** button in the header. When you finish, you land in the full Config Tool with everything the wizard collected already filled in, ready to fine-tune or push.

---

## Table of Contents
- [Overview](#overview)
- [Requirements](#requirements)
- [Wizard Steps](#wizard-steps)
  - [Splash Screen](#splash-screen)
  - [Welcome](#welcome)
  - [Step 1: System Size](#step-1-system-size)
  - [Step 2: Board Identity](#step-2-board-identity)
  - [Step 3: Control System](#step-3-control-system)
  - [Step 4: Maestro Controller](#step-4-maestro-controller)
  - [Step 5: Serial Ports](#step-5-serial-ports)
  - [Step 6: Network](#step-6-network)
  - [Step 7: Event Tracking (ETM)](#step-7-event-tracking-etm)
  - [Review & Export](#review--export)
  - [Step 8: Firmware](#step-8-firmware)
  - [Connect & Push](#connect--push)
- [Troubleshooting](#troubleshooting)

---

## Overview

The wizard collects all your configuration choices upfront — board count, hardware versions, Kyber/Maestro setup, serial port settings, network credentials, and ETM options — then flashes each board and applies the complete configuration in one pass.

**What it handles:**
- ✅ Any number of WCBs (1–20)
- ✅ Control system choice — NaviCore, Kyber, or neither
- ✅ Kyber + Maestro setup with automatic port locking
- ✅ Serial port baud rates and labels for every board
- ✅ ESP-NOW network credentials (with random generator)
- ✅ ETM heartbeat and retry settings
- ✅ Firmware flashing (or skip if already installed)
- ✅ Configuration export for backup

**What it doesn't cover** — configure these in the [Config Tool](Config-Tool) afterwards: MP3 Trigger, HCR Vocalizer, [WLED](WLED-Control), serial/PWM mappings, stored sequences, variables, and [WiFi](WiFi) (Advanced mode, on each board card).

---

## Requirements

- **Browser:** Google Chrome or Microsoft Edge *(Firefox and Safari don't support Web Serial)*
- **USB Driver:** CP210x driver installed — see [Getting Started](Getting-Started#step-1-install-drivers)
- **USB Cable:** Data-capable cable (not charge-only)
- **WCB Board:** Any hardware version (v1.0, v2.x, v3.1, v3.2)

---

## Wizard Steps

A progress indicator at the top of the wizard shows all steps. Some steps only appear based on your choices — for example, Kyber Config only shows if you said you use Kyber.

Use **Back** and **Next** to navigate. Each step validates your inputs before allowing you to proceed.

---

### Splash Screen

When you open the webpage, you'll see a landing modal asking how you want to proceed.

![Splash screen showing Setup Wizard and Config Tool options](Images/Wizard/00-Splash.png)

Select **Setup Wizard (Recommended)** to walk through guided configuration and firmware flashing. The **Config Tool** option provides direct access to individual settings without the guided flow.

---

### Welcome

The welcome screen introduces the wizard and explains what it does.

![Welcome screen](Images/Wizard/01-welcome.png)

**Requirements listed on this screen:**
- Google Chrome or Microsoft Edge
- CP210x USB driver installed
- USB data cable (not charge-only)
- Approximately 5 minutes

> **💡 Tip:** The wizard works best when all boards are connected simultaneously. You'll still be guided through each board one at a time if needed, but having them all plugged in before starting the Connect step makes it faster.

Click **Next** when ready.

---

### Step 1: System Size

Select how many WCB boards are in your system (1–20).

![Step 1 — System Size](Images/Wizard/2-Quantity.png)

If you have more than 8 WCBs, click the more button to see the full quantity limit

![Step 1 — System Size](Images/Wizard/2a-Quantity.png)

Click the number that matches your setup. This determines how many board tabs appear in the following steps.

---

### Step 2: Board Identity

For **each board**, set its WCB number and hardware version.

![Step 2 — Board Identity](Images/Wizard/03-HWVersions.png)

If you have multiple boards, they appear as tabs (WCB1, WCB2, etc.) — configure each one before proceeding.

| Setting | Description |
|---------|-------------|
| **WCB Number** | Unique number for this board (1–20). Each board must have a different number. |
| **Hardware Version** | The PCB version printed on the board. Sets the correct pin map. |

> **💡 Tip:** The hardware version is silk-screened on the PCB (e.g., "VER:2.4"). Not sure which version you have? See [Hardware Versions](Hardware-Versions).

---

### Step 3: Control System

Choose which animation controller drives your system.

> **📸 Screenshot needed:** the Control System selection step (NaviCore / Kyber / Other).

| Choice | Meaning |
|---|---|
| **NaviCore** | A NaviCore controller drives the mesh — a follow-up setup step appears |
| **Kyber** | A Kyber Control System drives the mesh — a follow-up setup step appears |
| **Other / None** | Neither — no follow-up step; boards are driven by serial devices and sequences |

> **⚠️ These are mutually exclusive.** Kyber can't run remote, so a system uses one controller or the other — pick the one you have.

#### Step 3b — NaviCore Setup *(shown only if NaviCore is selected)*

> **📸 Screenshot needed:** the NaviCore configuration step.

Choose which boards NaviCore drives. A board with an attached Maestro is set to be driven by NaviCore over the mesh.

> **💡 This is often handled for you.** Once a NaviCore is on the mesh, [WDP](WDP-Discovery) adopts it automatically and flips Maestro-remote on for boards that have a Maestro attached — so the wizard is confirming the intent rather than doing something that couldn't happen on its own.

#### Step 3b — Kyber Setup *(shown only if Kyber is selected)*

![Step 3b — Kyber setup details](Images/Wizard/05-kyber-details.png)

| Setting | Description |
|---------|-------------|
| **Local Kyber Board** | Which WCB the Kyber is physically connected to |
| **Kyber's Maestro Port** | Serial port and baud rate used for Kyber's Maestro output — **Serial 1 or Serial 2 only**, since S3–S5 are software serial and can't receive the Kyber at 115,200 |
| **Kyber's Marcduino Port** | Serial port used for Kyber's Marcduino output (baud rate is always 9600) |

The wizard automatically locks these ports so they can't be reassigned in later steps.

See [Kyber Support](Kyber-Support) for hardware wiring details.

---

### Step 4: Maestro Controller

Choose whether your system uses Pololu Maestro servo controllers.

![Step 4 — Maestro selection](Images/Wizard/06-Maestro-Selection.png)

- **No Maestro** — Skip to Step 5.
- **Yes, I use Maestro** — An additional configuration screen appears.

#### Step 4b — Maestro Setup *(shown only if Maestro is enabled)*

![Step 4b — Maestro setup details](Images/Wizard/07-Maestro-Details.png)

Add one or more Maestros to the routing table. For each Maestro, set:

| Column | Description |
|--------|-------------|
| **ID** | The device number set in Maestro Control Center (1–9) |
| **Board** | Which WCB this Maestro is physically connected to |
| **Port** | Which serial port on that WCB it's connected to |
| **Baud** | Must match the baud rate set in Maestro Control Center |

Click **+ Add Maestro** to add more rows. Use the trash icon to remove a row.

The wizard builds the full routing table that gets applied to all boards.

See [Maestro Control](Maestro-Control) for hardware wiring and Maestro Control Center setup.

---

### Step 5: Serial Ports

Configure baud rates and labels for all serial ports on **each board**.

![Step 5 — Serial Ports](Images/Wizard/08-SerialConfiguration.png)

If you have multiple boards, use the tabs to configure each one.

- Ports already claimed by Kyber or Maestro are shown as **locked** — the baud rate is fixed and the label shows a lock icon. You can't change these.
- For free ports, set the baud rate to match whatever device you've connected (default is 9600).
- Labels are optional but make debug output much easier to read (e.g. "Dome", "Body", "MP3").

> **💡 Tip:** You can always change baud rates and labels later with `?BAUD,Sx,rate` and `?LABEL,Sx,name`.

---

### Step 6: Network

Configure the ESP-NOW wireless network. These settings must be **identical on every WCB** in your system and are autopopulated with random characters to make it easier if you want to use them.  Feel free to change them to a value of your choosing.

![Step 6 — Network settings](Images/Wizard/09-Network_General_Settings.png)

| Setting | Description |
|---------|-------------|
| **ESP-NOW Password** | Shared password for your WCB network (up to 40 characters,Case sensitive) |
| **MAC Octet 2** | 2nd byte of the custom MAC address (hex, e.g. `58`) |
| **MAC Octet 3** | 3rd byte of the custom MAC address (hex, e.g. `9E`) |
| **Delimiter** | Character used to chain commands (default: `^`) |
| **Function Char** | Prefix character for config commands (default: `?`) |
| **Command Char** | Prefix character for execution commands (default: `;`) |

**Random generators:** Use the dice buttons next to the password and MAC fields to generate new secure random values automatically.

**Choosing MAC octets:** Pick values that are unlikely to be used by other WCB networks in your area. Avoid `00` (too common) and `FF` (reserved for broadcast).

See [ESP-NOW Communication](ESP-NOW-Communication) for more on network isolation.

---

### Step 7: Event Tracking (ETM)

Configure Ensured Transmission Mode (ETM), which adds acknowledgment, retry, and heartbeat monitoring to ESP-NOW messages.

![Step 7 — ETM settings](Images/Wizard/10-ETM_Settings.png)

ETM is **enabled by default** and is required for remote management of WCBs over ESP-NOW.

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable ETM on all boards** | ✅ On | Turn ETM on or off for the whole system |
| **Timeout (MS)** | 500 | How long to wait for an ACK before retrying (milliseconds) |
| **Heartbeat (SEC)** | 10 | How often to send heartbeat pings between boards (seconds) |
| **Missed Before Action** | 5 | How many missed heartbeats before a board is marked offline |
| **Boot Heartbeat (SEC)** | 2 | Random window after boot in which a board announces itself, so co-booting boards don't collide |
| **Packet Checksum Verification** | ✅ On | Verifies data integrity on received packets |

> **📝 Note:** ETM must be either ON or OFF on all boards — mixed configurations cause issues.

> **⚠️ Leave ETM on unless you have a specific reason not to.** Besides reliable delivery, [WDP](WDP-Discovery) discovery rides on it — with ETM off, boards stop advertising, auto-join stops working, and the mesh view goes empty.

See [ETM](ETM) for full details on when and why to use it.  It is enabled by default.

---

### Review & Export

A summary of all your configuration choices is displayed before proceeding.

![Review — Almost Done!](Images/Wizard/11-ReviewandExport.png)

The review shows:
- **System** — Number of WCBs, ESP-NOW password, MAC octets
- **Boards** — Each board's WCB number and hardware version
- **Optional Features** — Which of the control system, Maestro, and ETM are enabled

If anything looks wrong, click **Back** to go fix it.

**Export Config:** Click this button to save your configuration to a file before proceeding. This is your backup — store it somewhere safe. You can use it to reconfigure replacement boards without re-running the full wizard.

When everything looks correct, click **Apply & Connect →** to proceed to firmware and connection.

---

### Step 8: Firmware

Choose whether to flash firmware to your boards.

![Step 8 — Firmware upload choice](Images/Wizard/12-Firmware_Upload_Choice.png)

| Option | When to use |
|--------|-------------|
| **Yes, upload firmware** | Brand new boards or boards that have never had WCB firmware installed |
| **No, already installed** | Firmware is already on the boards — just push the new configuration |

**Erase board memory (NVS only — no firmware re-flash):** When checked, this wipes all saved settings on the board before applying the new configuration. Use this when reconfiguring an existing board for a clean start. No firmware re-flash is performed.

> **⚠️ Erasing NVS wipes all saved settings** including stored commands, labels, mappings, and network credentials. Only use it when you want a clean slate.

---

### Connect & Push

The final step connects to each board and applies the configuration (and flashes firmware if selected).

#### Choosing a Connection Method

![Connect & Push — method selection](Images/Wizard/13-Connect_and_Push_Options.png)

| Mode | Best for |
|------|----------|
| **All at once**  *(recommended)* | USB hub setups where all boards are connected simultaneously |
| **One at a time**| Moving a single USB cable between boards — the wizard guides you exactly when to plug in, reset, and unplug each board |

---

#### All at Once Mode

![Connect & Push — All at once](Images/Wizard/14-Connect_All_Option.png)

Connect all boards via a USB hub, then click **Connect** for each board to assign its port. The wizard processes all boards in parallel.

> **💡 Tip:** Unplug all boards first, then plug them in one at a time. When the port picker appears, the newly-added port is your board — select it to assign it to the correct slot.

---

#### One at a Time Mode

![Connect & Push — One at a time](Images/Wizard/15-Connect_One_at_a_Time_Option.png)

The wizard highlights the first board and tells you exactly what to do: plug it in, then click **Auto-Detect** and press the reset button on the board, or click **Manual** to select the port yourself. The next board is shown as "Up next" and becomes active once the current board is complete.

---

#### Authorizing a Port

The first time you connect a board, the browser needs permission to access the serial port.

![Select Port dialog — no ports authorized yet](Images/Wizard/16-Authorize_New_Port.png)

Click **+ Authorize…** to open the browser's port permission dialog. Each board only needs to be authorized once per browser.

![Browser Web Serial permission dialog](Images/Wizard/17-SerialPickerWindow.png)

The browser shows a list of connected USB-serial devices. Select your WCB (it appears as "CP2102N USB to UART Bridge Controller") and click **Connect**.

![Select Port dialog — port now authorized](Images/Wizard/18-Connect_Windows_with_Authorized_Port.png)

Once authorized, the port appears in the list. Press the reset button on the board — its row flashes green — then click it to assign it to the correct WCB slot. You can also use **Select by COM#…** to pick by Windows device name.

---

#### Pushing Configuration

![Connect & Push — Pushing status](Images/Wizard/19-Pushing_Config_Window.png)

After selecting a port, the wizard pushes the configuration (and flashes firmware if selected). The board's row shows **Pushing…** while in progress. Wait for all boards to show a completed status before unplugging.

---

## Troubleshooting

### Port Not Listed When Authorizing

- ✅ Install the CP210x USB driver first — [Silicon Labs Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)
- ✅ Use Chrome or Edge — Firefox and Safari don't support Web Serial
- ✅ Unplug and re-plug the USB cable
- ✅ Check Windows Device Manager → Ports (COM & LPT) for the device

### Flash Failed

- ✅ **Tap RESET when the wizard asks.** The wizard puts the board into bootloader mode by itself; if that doesn't work after two tries — some computers and USB hubs are too slow for it — it holds the board ready and asks you to tap the board's **RESET** button (*"Tap the RESET button on the board now"*), waiting up to a minute. A WCB 2.4 has no BOOT button: RESET is its only button
- ✅ On a board with a **BOOT** button, holding BOOT while you tap RESET works too
- ✅ If the board drops off USB when you tap RESET, try another cable, or a USB port on the computer itself rather than a hub
- ✅ Try a different USB cable (must support data, not charge-only)
- ✅ If the board is completely unresponsive, use the [Arduino IDE](Getting-Started#step-3-arduino-ide-developers) path as a fallback

### Settings Not Applied After Wizard

- ✅ Confirm all boards showed a completed status before unplugging
- ✅ Open a serial monitor at 115200 baud and run `?config` to see what's actually saved
- ✅ If settings are missing, re-run the wizard with **Erase board memory** checked for a clean start

### Wrong Hardware Version Selected

Fix it after the wizard with a serial command:
```
?HW,xx      // e.g. ?HW,24 for v2.4
?reboot
```
See [Hardware Versions](Hardware-Versions) for the correct value.

---

## Related Topics

- **[Getting Started](Getting-Started)** — Overview and Arduino IDE alternative
- **[Configuration Guide](Configuration-Guide)** — Full manual configuration reference
- **[Command Reference](Command-Reference)** — All available commands
- **[Hardware Versions](Hardware-Versions)** — Identifying your board version
- **[Network Design](Network-Design)** — Planning a multi-WCB system
- **[ETM](ETM)** — Ensured Transmission Mode details

---

**Navigation:** [← Getting Started](Getting-Started) | [Home](Home) | [Configuration Guide →](Configuration-Guide)
