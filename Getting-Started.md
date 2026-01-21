# Getting Started with WCB

This guide will walk you through setting up your Wireless Communication Board from unboxing to first communication test. Follow these steps in order for the smoothest experience.

---

## Table of Contents
- [What You'll Need](#what-youll-need)
- [Step 1: Install Drivers](#step-1-install-drivers)
- [Step 2: Install Arduino IDE & Libraries](#step-2-install-arduino-ide--libraries)
- [Step 3: Load Firmware](#step-3-load-firmware)
- [Step 4: Configure Your WCB](#step-4-configure-your-wcb)
- [Step 5: Test Communication](#step-5-test-communication)
- [Next Steps](#next-steps)
- [Troubleshooting](#troubleshooting)

---

## What You'll Need

### Hardware
- ✅ WCB board (any version)
- ✅ USB cable (Micro USB for v1.0/v2.x, USB-C for v3.1)
- ✅ Computer with Windows, Mac, or Linux
- ✅ 5V power supply (if not using USB power)
- ✅ (Optional) Serial devices to connect

### Software
- ✅ Arduino IDE 1.8.x or 2.x
- ✅ ESP32 Board Support Package
- ✅ Required libraries (listed below)
- ✅ USB-to-Serial driver (if needed)

### Knowledge
- ✅ Basic Arduino IDE usage
- ✅ Serial monitor operation
- ✅ Basic command line (helpful but not required)

> **⏱️ Time Required:** 30-60 minutes for first-time setup

---

## Step 1: Install Drivers

### For Version 2.x and 3.1 Boards

**Driver needed:** CP2102N USB-to-UART Bridge

**Download:**
- 🔗 [Silicon Labs CP210x Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)

**Installation:**
1. Download the driver for your operating system
2. Run the installer
3. Restart your computer if prompted
4. Connect WCB via USB
5. Verify device appears in Device Manager (Windows) or `ls /dev/tty*` (Mac/Linux)

### For Version 1.0 Boards

Version 1.0 uses the LilyGo T7 Mini32, which typically uses CH340 or CP2102 drivers. Check your specific board's documentation.

### Verify Driver Installation

**Windows:**
- Open Device Manager
- Look under "Ports (COM & LPT)"
- You should see "Silicon Labs CP210x USB to UART Bridge (COMx)"

**Mac:**
- Open Terminal
- Run: `ls /dev/tty.*`
- Look for something like `/dev/tty.SLAB_USBtoUART`

**Linux:**
- Open Terminal
- Run: `ls /dev/ttyUSB*`
- Should show `/dev/ttyUSB0` or similar

---

## Step 2: Install Arduino IDE & Libraries

### Install Arduino IDE

**Download:**
- 🔗 [Arduino IDE 2.x](https://www.arduino.cc/en/software) (recommended)
- 🔗 [Arduino IDE 1.8.x](https://www.arduino.cc/en/software) (also works)

**Installation:**
1. Download installer for your OS
2. Run installer
3. Launch Arduino IDE

### Install ESP32 Board Support

**Method 1: Via Boards Manager (Recommended)**

1. Open Arduino IDE
2. Go to **File → Preferences**
3. In "Additional Board Manager URLs" add:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
4. Click **OK**
5. Go to **Tools → Board → Boards Manager**
6. Search for "esp32"
7. Install **"esp32 by Espressif Systems"** version **3.1.0 or higher**
8. Wait for installation to complete

### Install Required Libraries

**Method: Via Library Manager**

1. Go to **Tools → Manage Libraries** (or Ctrl+Shift+I)
2. Search and install each library:

**Library 1: EspSoftwareSerial**
- Search: "EspSoftwareSerial"
- Author: Dirk Kaar, Peter Lerup
- Version: 8.1.0 or higher
- Click **Install**

**Library 2: Adafruit NeoPixel**
- Search: "Adafruit NeoPixel"
- Author: Adafruit
- Version: 1.12.4 or higher
- Click **Install**
- If prompted to install dependencies, click **Install All**

### Verify Installation

**Check ESP32 boards:**
- Go to **Tools → Board → esp32**
- You should see a long list of ESP32 boards

**Check libraries:**
- Go to **Sketch → Include Library**
- You should see both "EspSoftwareSerial" and "Adafruit NeoPixel" in the list

---

## Step 3: Load Firmware

### Download WCB Firmware

**Option 1: GitHub (Recommended)**
```bash
git clone https://github.com/greghulette/Wireless_Communication_Board-WCB.git
```

**Option 2: Download ZIP**
1. Go to [WCB GitHub Repository](https://github.com/greghulette/Wireless_Communication_Board-WCB)
2. Click **Code → Download ZIP**
3. Extract the ZIP file
4. Navigate to the `Code` folder

### Open Firmware in Arduino IDE

1. Navigate to downloaded/cloned repository
2. Open `WCB/Code/WCB.ino`
3. Arduino IDE will open with all project files

### Configure Board Settings

**For Version 1.0:**
- **Board:** Tools → Board → ESP32 Arduino → ESP32 Dev Module

**For Version 2.1/2.3/2.4:**
- **Board:** Tools → Board → ESP32 Arduino → ESP32 Dev Module

**For Version 3.1:**
- **Board:** Tools → Board → ESP32 Arduino → ESP32S3 Dev Module

**Common Settings (all versions):**
- **Upload Speed:** 921600
- **CPU Frequency:** 240MHz (WiFi/BT)
- **Flash Frequency:** 80MHz
- **Flash Mode:** QIO
- **Flash Size:** 4MB (32Mb)
- **Partition Scheme:** Default 4MB with spiffs
- **Core Debug Level:** None
- **Erase All Flash Before Sketch Upload:** Disabled (unless factory resetting)

### Upload Firmware

1. Connect WCB to computer via USB
2. Select correct **Port:** Tools → Port → (your COM port or /dev/tty.*)
3. Click **Upload** button (→)
4. Wait for compilation and upload
   - Status will show: "Connecting....." then upload progress
   - Takes 1-2 minutes first time
5. When complete, you'll see "Hard resetting via RTS pin..."

> **⚠️ Common Issue:** If upload fails with "Failed to connect", try:
> - Hold BOOT button while clicking Upload
> - Release BOOT after "Connecting..." appears
> - Check USB cable is data-capable (not charge-only)

### Verify Upload

1. Open **Serial Monitor:** Tools → Serial Monitor (or Ctrl+Shift+M)
2. Set baud rate to **115200**
3. Press RESET button on WCB
4. You should see boot messages:
   ```
   -------------------------------------------------------
   Booting up the Wireless Communication Board X (WX)
   SET YOUR HARDWARE VERSION BEFORE PROCEEDING!!
   -------------------------------------------------------
   ```

> **🎉 Success!** If you see boot messages, firmware is loaded correctly!

---

## Next Steps Configure Your WCB






**Navigation:** [← Hardwware Versions ](Hardware-Versions) | [Home](Home) | [Configuration Guide](Configuration-Guide)