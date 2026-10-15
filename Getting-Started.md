# Getting Started with WCB

This guide will walk you through setting up your Wireless Communication Board — from unboxing to first communication test.

**Choose your setup method:**

| | **WCB Setup Wizard** | **Arduino IDE** |
|---|---|---|
| **Best for** | Most users | Developers / code changes |
| **Does** | Firmware + configuration in one guided flow | Compile and upload source code |
| **Software needed** | Chrome or Edge browser | Arduino IDE + libraries |
| **Time** | ~10 minutes | 30-60 minutes |

---

## Table of Contents
- [What You'll Need](#what-youll-need)
- [Step 1: Install Drivers](#step-1-install-drivers)
- [Step 2: WCB Setup Wizard (Recommended)](#step-2-wcb-setup-wizard-recommended)
- [Step 3: Arduino IDE (Developers)](#step-3-arduino-ide-developers)
- [Step 4: Test Communication](#step-4-test-communication)
- [Next Steps](#next-steps)
- [Troubleshooting](#troubleshooting)

---

## What You'll Need

### Hardware (Both Methods)
- ✅ WCB board (any version)
- ✅ USB cable (Micro USB for v1.0/v2.x, USB-C for v3.1/v3.2) — **data cable, not charge-only**
- ✅ Computer with Windows, Mac, or Linux

### For the Setup Wizard
- ✅ Google Chrome or Microsoft Edge
- ✅ USB driver (see Step 1)

### For Arduino IDE
- ✅ USB driver (see Step 1)
- ✅ Arduino IDE 2.x
- ✅ ESP32 Board Support Package + required libraries

---

## Step 1: Install Drivers

A USB driver is required for both methods. Install this first.

### For Version 2.x, 3.1, and 3.2 Boards

**Driver needed:** CP2102N USB-to-UART Bridge

**Download:**
- 🔗 [Silicon Labs CP210x Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)

**Installation:**
1. Download the driver for your operating system
2. Run the installer
3. Restart your computer if prompted
4. Connect WCB via USB

### For Version 1.0 Boards

Version 1.0 uses the LilyGo T7 Mini32, which typically uses a CH340 or CP2102 driver. Check your specific board's documentation.

### Verify Driver Installation

**Windows:**
- Open Device Manager → **Ports (COM & LPT)**
- You should see "Silicon Labs CP210x USB to UART Bridge (COMx)"

**Mac:**
- Terminal: `ls /dev/tty.*`
- Look for `/dev/tty.SLAB_USBtoUART`

**Linux:**
- Terminal: `ls /dev/ttyUSB*`
- Should show `/dev/ttyUSB0` or similar

---

## Step 2: WCB Setup Wizard (Recommended)

The WCB Setup Wizard handles everything in a single guided browser session — it flashes the latest firmware **and** walks you through all essential configuration steps. No Arduino IDE, no manual command entry required.

🔗 **[Launch the WCB Setup Wizard](https://greghulette.github.io/Wireless_Communication_Board-WCB/Wizard)**

**Requirements:** Google Chrome or Microsoft Edge, USB driver from Step 1.

**The wizard covers:** hardware version selection → firmware flash → board identity → ESP-NOW network settings → optional features (Maestro, Kyber, MP3 Trigger, ETM) → verify.

For a full walkthrough of each stage, multi-board tips, and troubleshooting, see the **[Setup Wizard](Setup-Wizard)** page.

> **🎉 Done!** Once the wizard completes, skip to [Step 4: Test Communication](#step-4-test-communication)

---

## Step 3: Arduino IDE (Developers)

Use this path if you want to modify the WCB source code. If you just need to load firmware and configure your board, use the [Setup Wizard](#step-2-wcb-setup-wizard-recommended) instead.

### Install Arduino IDE

**Download:**
- 🔗 [Arduino IDE 2.x](https://www.arduino.cc/en/software) (recommended)

### Install ESP32 Board Support

1. Open Arduino IDE → **File → Preferences**
2. In "Additional Board Manager URLs" add:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Click **OK**
4. Go to **Tools → Board → Boards Manager**
5. Search for "esp32" and install **"esp32 by Espressif Systems"** version **3.3.4**

> **⚠️ Use version 3.3.4 specifically.**
> Versions 3.3.5 and 3.3.6 have critical bugs affecting USB CDC serial input and compilation. Do not use any version newer than 3.3.4 until this is resolved.

### Install Required Libraries

Go to **Tools → Manage Libraries** (Ctrl+Shift+I) and install:

| Library | Author | Version |
|---------|--------|---------|
| EspSoftwareSerial | Dirk Kaar, Peter Lerup | 8.1.0 |
| Adafruit NeoPixel | Adafruit | 1.12.5 |

If prompted to install dependencies for NeoPixel, click **Install All**.

> **📝 Firmware 7.0 carries its own patched copy of EspSoftwareSerial** (in `Code/WCB/src`), so you only need to install that library to build older versions.

### Download WCB Firmware

```bash
git clone https://github.com/greghulette/Wireless_Communication_Board-WCB.git
```

Or download ZIP from [GitHub](https://github.com/greghulette/Wireless_Communication_Board-WCB) → Code → Download ZIP, then navigate to `Code/WCB/`.

### Configure Board Settings

**Board selection:**

| Hardware Version | Board Setting |
|-----------------|---------------|
| v1.0 | ESP32 Arduino → LilyGo T-Display |
| v2.1 / v2.3 / v2.4 | ESP32 Arduino → ESP32 Dev Module |
| v3.1 / v3.2 | ESP32 Arduino → ESP32S3 Dev Module |

**Common settings (all versions):**

| Setting | Value |
|---------|-------|
| Upload Speed | 921600 |
| CPU Frequency | 240MHz (WiFi/BT) |
| Flash Frequency | 80MHz |
| Flash Mode | QIO |
| Flash Size | 4MB (32Mb) |
| Partition Scheme | Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS) |
| Core Debug Level | None |
| Erase All Flash Before Sketch Upload | Disabled |

> ⚠️ **Partition Scheme must be "Minimal SPIFFS"** — this matches the partition
> layout of the official builds and deployed boards. Building with the default
> scheme produces a different layout that can corrupt NVS-stored config — and firmware
> 7.0 keeps its stored sequences in that layout's SPIFFS partition.

### Upload Firmware

1. Open `WCB.ino` from the `Code/WCB/` folder
2. Connect WCB via USB
3. Select your port: **Tools → Port**
4. Click **Upload** (→) and wait ~1-2 minutes
5. Upload complete when you see "Hard resetting via RTS pin..."

> **⚠️ "Failed to connect"?** Hold the **BOOT** button while clicking Upload, release after "Connecting..." appears. Also check that your USB cable supports data (not charge-only).

### Verify Upload

1. Open Serial Monitor (Ctrl+Shift+M), set baud to **115200**
2. Press RESET on the WCB
3. You should see:
   ```
   -------------------------------------------------------
   Booting up the Wireless Communication Board X (WX)
   SET YOUR HARDWARE VERSION BEFORE PROCEEDING!!
   -------------------------------------------------------
   ```

After loading firmware via Arduino IDE, use the [Configuration Guide](Configuration-Guide) to configure your board manually via serial commands.

---

## Step 4: Test Communication

Open a serial monitor at **115200 baud** (Arduino IDE Serial Monitor, PuTTY, or the wizard's built-in console) and run a quick test.

**Enable debug mode:**
```
?DEBUG,ON
```

**View current settings:**
```
?config
```

**Test sending to Serial1:**
```
;S1Test
```

**Expected debug output:**
```
Processing input from Serial0: ;S1Test
Sent to Serial1: Test
```

**Test ESP-NOW (if you have multiple WCBs configured):**
```
;W2Hello
```

**Expected output:**
```
Sending Unicast ESP-NOW message to WCB2: Hello
ESP-NOW message sent successfully!
```

---

## Next Steps

1. **[Configuration Guide](Configuration-Guide)** — Full manual configuration reference (used with Arduino IDE path, or to make changes after running the wizard)
2. **[Command Reference](Command-Reference)** — Bookmark this for day-to-day use
3. **[Network Design](Network-Design)** — Planning a multi-WCB system
4. **[Debug Mode](Debug-Mode)** — Diagnosing issues

---

## Updating Firmware Later

**This is the last time you'll need to physically flash a board.** Once a board is running 6.2 or later on the `min_spiffs` partition scheme (which both paths above use), firmware updates happen over the air:

- **Over USB** — press **⬆ OTA** on the board's card in the [Config Tool](Config-Tool). No BOOT button, no reset, no download mode.
- **Wirelessly** — with one board connected, update any *other* board on the mesh through it.
- **Whole droid, one cable** — add a [management relay](Management-Relay) and update everything without opening anything.

Updates are brick-safe by construction: the new image is written to the inactive app slot and verified before the board switches to it, so a failure or power loss just leaves the current firmware running.

See **[OTA Updates](OTA-Updates)**.

---

## Troubleshooting

### No Boot Messages After Flashing

- ✅ Verify baud rate is **115200**
- ✅ Check USB cable supports data (not charge-only)
- ✅ Press the RESET button on the board
- ✅ Try a different USB port or cable

### Wizard Port Not Listed in Browser

- ✅ Install the driver first (Step 1) and reconnect the USB cable
- ✅ Use Chrome or Edge — Firefox and Safari don't support Web Serial
- ✅ Check Device Manager (Windows) to confirm the driver is active

### "SET YOUR HARDWARE VERSION" at Boot

This is normal on a fresh firmware load. Run `?HW,xx` to set your hardware version, then `?reboot`. The wizard handles this automatically if you used it.

### Upload Failed (Arduino IDE)

- ✅ Hold **BOOT** while clicking Upload, release after "Connecting..." appears
- ✅ Verify the correct board and port are selected
- ✅ Try reducing upload speed: Tools → Upload Speed → 115200

### Board Not Responding to Commands

- ✅ Verify serial monitor baud rate is 115200
- ✅ Ensure your terminal sends a carriage return (`\r`) with commands
- ✅ Enable debug: `?DEBUG,ON`
- ✅ See the [Troubleshooting Guide](Troubleshooting) for more

---

**Navigation:** [← Hardware Versions](Hardware-Versions) | [Home](Home) | [Configuration Guide →](Configuration-Guide)
