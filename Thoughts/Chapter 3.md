# Chapter 3: Initial Configuration - Script

**Target Duration:** 7-9 minutes

---

## 3.1 Introduction

"Now that you've seen the complete test bed setup, it's time to get your hands dirty. In this chapter, we're going to download the WCB firmware from GitHub, set up the Arduino IDE with the correct libraries, and upload the firmware to your boards. This is where everything starts - getting the basic firmware loaded so we can begin configuration.

Even if you already have the firmware on your boards, I recommend watching this chapter because I'll show you how to verify your library versions and make sure everything is set up correctly."

---

## 3.2 Prerequisites

"Before we start, make sure you have:

**Hardware:**
- At least one WCB board (any version)
- A USB cable to connect the board to your computer. I recommend using 1 cable per WCB so you can connect and configure multiple at the same time.  A USB hub may be needed if your computer doesn't have enough USB ports on it.  It's not a requiurement but does make it easier.
- Your computer (Windows, Mac, or Linux all work)

**Software:**
- Arduino IDE installed - I'm using version [YOUR VERSION]. You can download it free from arduino.cc. The WCB works with Arduino IDE 1.8.x or 2.x versions.

**Skills:**
- Basic familiarity with Arduino IDE is helpful but not required
- Ability to download files and navigate folders on your computer

Let's get started."

---

## 3.3 Downloading the Code from GitHub

"First, we need to get the WCB firmware from GitHub.

**Step 1: Navigate to the GitHub Repository**

Open your web browser and go to: https://github.com/greghulette/Wireless_Communication_Board-WCB

[SHOW BROWSER WITH GITHUB PAGE]

This is the official WCB repository. Here you'll find the firmware code, documentation, hardware designs, and everything else related to the project.

**Step 2: Download the Repository**

You have two options for downloading:

**Option 1 - Download ZIP (Easiest for most people):**
- Click the green "Code" button near the top right
- Select "Download ZIP"
- Save the file to your Downloads folder or wherever you prefer
- Once downloaded, unzip the file - you'll get a folder called "Wireless_Communication_Board-WCB-main"

**Option 2 - Git Clone (If you're familiar with Git):**
- If you have Git installed, you can clone the repository with:
  ```
  git clone https://github.com/greghulette/Wireless_Communication_Board-WCB.git
  ```
- This is useful if you want to easily pull updates later

For this tutorial, I'll use the ZIP download method since it's the most straightforward.

**Step 3: Locate the Arduino Sketch**

Navigate into the unzipped folder:
- Open "Wireless_Communication_Board-WCB-main"
- You'll see several folders and files
- Look for the "WCB" folder - this contains the Arduino sketch
- Inside the WCB folder, you'll find "WCB.ino" - this is the main firmware file

[SHOW FILE BROWSER WITH FOLDER STRUCTURE]

Double click on the WCB.ino to open the Arduino IDE.  

---

## 3.4 Setting Up Arduino IDE

"Now let's make sure your Arduino IDE is configured correctly with the right board support and libraries.

**Step 1: Install ESP32 Board Support**

The WCB uses an ESP32 microcontroller, so we need to install the ESP32 board definitions.

Open Arduino IDE, then:

Now install the ESP32 boards:
- Go to **Tools → Board → Boards Manager**
- In the search box, type "esp32"
- Find "esp32 by Espressif Systems"
- **IMPORTANT:** We need to check which version you should install

[SHOW BOARDS MANAGER]

**Step 2: Verify ESP32 Board Version**

The WCB firmware is currently developed and tested with **ESP32 Arduino Core version [YOUR CURRENT VERSION - likely 3.0.x or 2.0.x]**.

Look at the version number in the Boards Manager. If you're installing fresh:
- Install version 3.3.4.  DO NOT INSTALL 3.3.5
- Click "Install" and wait for it to download

If you already have ESP32 boards installed:
- Check which version you have
- If it's different from [YOUR RECOMMENDED VERSION], you can either:
  - Update/downgrade to the recommended version for guaranteed compatibility
  - Or try your current version - the WCB firmware is fairly compatible across versions, but if you have issues, come back and match the recommended version

[SHOW VERSION SELECTION IN BOARDS MANAGER]

Why does version matter? Different versions of the ESP32 core can have different library dependencies and slightly different behaviors. Using the same version I'm using ensures everything works exactly as shown in this video."

---

## 3.5 Installing and Verifying Required Libraries

"The WCB firmware needs two specific libraries. Let's install them and verify we have the correct versions.

In the Arduino IDE

**Step 1: Open the Library Manager**

- Go to **Tools → Manage Libraries** (or **Sketch → Include Library → Manage Libraries**)
- This opens the Library Manager window

[SHOW LIBRARY MANAGER]

**Library 1: EspSoftwareSerial**

- In the search box, type "EspSoftwareSerial"
- Find "EspSoftwareSerial by Dirk Kaar, Peter Lerup"
- **Recommended version:** V8.1.0
- Click Install (or verify your version matches)

[SHOW LIBRARY WITH VERSION]

This library provides the software serial ports. The WCB uses hardware serial for Serial1 and Serial2, and software serial for Serial3, Serial4, and Serial5.

**Library 2: Adafruit NeoPixel**

- Search for "Adafruit NeoPixel"
- Find "Adafruit NeoPixel by Adafruit"
- **Recommended version:** V1.12.5
- Click Install (or verify your version)

[SHOW LIBRARY WITH VERSION]

This library controls the RGB status LED on version 2.x and 3.x boards. Version 1.0 boards don't have a NeoPixel, but the library is still required for the code to compile.


[SHOW VERIFICATION]

If your versions are different, you can click on the library and use the version dropdown to select the specific version, then click Install/Update."

---

## 3.6 Opening the WCB Sketch

"Now we're ready to open the firmware.  You may have this open already but if you don't, 

**Step 1: Open the Sketch**

There are two ways to do this:

**Method 1 - Double-click the .ino file:**
- Navigate to your downloaded WCB folder
- Go to WCB folder → WCB.ino
- Double-click WCB.ino
- Arduino IDE should open with the sketch loaded

**Method 2 - Open from Arduino IDE:**
- In Arduino IDE, go to **File → Open**
- Navigate to the WCB folder
- Select WCB.ino
- Click Open

[SHOW ARDUINO IDE WITH SKETCH LOADED]

You should see multiple tabs at the top of the Arduino IDE window:
- WCB (the main tab)
- WCB_Maestro.cpp
- WCB_Maestro.h
- WCB_Storage.cpp
- WCB_Storage.h
- command_timer.cpp
- command_timer_queue.h
- wcb_pin_map.cpp
- wcb_pin_map.h

This is a multi-file Arduino sketch. Don't worry about all these files right now - they're organized this way to keep the code manageable."

---

## 3.7 Configuring Board Settings

"Before we upload, we need to tell Arduino IDE what kind of ESP32 board we're programming.

**Step 1: Select the Board**

Go to **Tools → Board → esp32** and select your board type:

- **For Version 1.0 (LilyGo T7):** Select "Lily-Go T-Display"
- **For Version 2.x :** Select "ESP32 Dev Module"
- **For Version 3.x :** Select "ESP32S3 Dev Module"

[SHOW BOARD SELECTION]


**Step 3: Select the Port**

Connect your WCB board to your computer via USB.

- Go to **Tools → Port**
- You should see a new port appear (it might take a few seconds)
  - On Windows: Usually "COM3", "COM4", or similar
  - On Mac: Usually "/dev/cu.usbserial-XXXX" or "/dev/cu.SLAB_USBtoUART"
  - On Linux: Usually "/dev/ttyUSB0" or similar
- Select the port that corresponds to your board

[SHOW PORT SELECTION]

If you don't see a port:
- Make sure your USB cable is a data cable, not just a charging cable
- Try a different USB port on your computer
- You might need to install CH340 or CP2102 USB drivers (depends on your board)
- On Windows, check Device Manager to see if the device is recognized
- On Mac/Linux, check if the port appears in `/dev/`"

---

## 3.8 Uploading the Firmware

"Everything is configured. Now let's upload the firmware to your WCB.

**Step 1: Compile the Sketch**

Before uploading, let's compile to make sure everything is working:
- Click the checkmark icon (Verify) in the upper left
- Wait for compilation to complete
- The bottom of the Arduino IDE window will show compilation progress
- When complete, you should see something like:
  ```
  Sketch uses XXXXX bytes (XX%) of program storage space.
  Global variables use XXXXX bytes (XX%) of dynamic memory.
  ```

[SHOW COMPILATION OUTPUT]

If you get errors:
- Check that all libraries are installed correctly
- Make sure you selected the right board type
- Make sure ESP32 board support is installed

**Step 2: Upload to the Board**

Now let's upload:
- Click the right arrow icon (Upload) in the upper left
- The sketch will compile again, then upload
- Watch the progress bar at the bottom

[SHOW UPLOAD PROGRESS]

During upload, you might see:
- "Connecting..." - the IDE is trying to connect to your board
- Some boards require you to hold the BOOT button when it says "Connecting..."
- If it fails to connect, try pressing and holding BOOT, then clicking Upload again
- Release BOOT once upload starts

The output will show:
```
Writing at 0x00010000... (XX%)
...
Writing at 0x000XXXXX... (100%)
Wrote XXXXX bytes (XXXXX compressed) at 0x00010000 in X.X seconds
Leaving... Hard resetting via RTS pin...
```



**Step 4: Open Serial Monitor**

Let's verify the firmware is running:
- Go to **Tools → Serial Monitor** (or click the magnifying glass icon in upper right)
- Set the baud rate at the bottom to **115200**
- Press the RESET button on your WCB board (or unplug and replug USB)

[SHOW SERIAL MONITOR]

You should see the boot messages:
```
-------------------------------------------------------
Booting up the Wireless Communication Board 1 (W1)
Hardware Version: [not set - defaults to 0]
Software Version: 5.5_XXXXXX
Number of WCBs in the system: 1
-------------------------------------------------------
[Serial port information]
-------------------------------------------------------
ESP-NOW MAC Address: XX:XX:XX:XX:XX:XX
-------------------------------------------------------
```

If you see this, congratulations! The firmware is loaded and running."

---

## 3.9 Troubleshooting Upload Issues

"If you're having trouble uploading, here are common issues and solutions:

**Problem: "Failed to connect" or "Timed out waiting for packet header"**
- Hold the BOOT button while clicking Upload
- Release BOOT once "Connecting..." changes to "Writing..."
- Try a different USB cable (must be a data cable)
- Try a different USB port on your computer
- Lower the upload speed to 460800 or 115200 in Tools → Upload Speed

**Problem: "Serial port not found" or port doesn't appear**
- Install USB-to-serial drivers:
  - CH340/CH341 drivers for most boards
  - CP2102 drivers for some boards
  - Search online for your specific board's driver requirements
- Check Device Manager (Windows) or System Information (Mac) to see if device is detected

**Problem: Compilation errors about missing libraries**
- Go back to section 3.5 and verify all libraries are installed
- Make sure library versions match recommendations
- Try closing and reopening Arduino IDE

**Problem: "Brownout detector" or "Guru Meditation Error"**
- Your board isn't getting enough power
- Try a different USB cable or USB port
- Some USB hubs don't provide enough power - plug directly into computer
- The board might be defective

**Problem: Upload succeeds but serial monitor shows garbage characters**
- Check that serial monitor baud rate is set to 115200
- Make sure you selected the correct board type in Tools → Board
- Try pressing the RESET button on the board"

---

## 3.10 Uploading to Multiple Boards

"If you have multiple WCB boards, you'll need to upload the firmware to each one:

**For each board:**
1. Connect the board via USB
2. Select the correct port in Tools → Port
3. Click Upload
4. Wait for completion
5. Verify via Serial Monitor
6. Disconnect and move to next board

You can leave the Arduino IDE open with the WCB sketch loaded - just switch the port for each board.

Don't worry about configuring anything yet - we're just getting the basic firmware on all boards. In the next chapter, we'll start the actual configuration process."

---

## 3.11 What We've Accomplished

"Let's review what we've done in this chapter:

✓ Downloaded the WCB firmware from GitHub
✓ Set up Arduino IDE with ESP32 board support
✓ Verified we have the correct library versions:
  - EspSoftwareSerial [YOUR VERSION]
  - Adafruit NeoPixel [YOUR VERSION]
✓ Configured board settings for upload
✓ Successfully uploaded firmware to at least one WCB
✓ Verified the firmware is running via Serial Monitor

Your WCB now has the firmware loaded, but it's in factory-default state. In the next chapter, we'll configure the hardware version, board number, and get our boards ready for wireless communication."

---

## 3.12 Chapter Wrap-Up

"Great job! You've successfully loaded the WCB firmware. Your board is now running the software, but it needs configuration before it will work properly.

In Chapter 4, we'll dive into the actual configuration process. We'll set your hardware version so the board knows which pins to use, assign board numbers, configure the MAC addresses, and set up the ESP-NOW password. This is where your WCB becomes part of your system.

Let's continue to the configuration."

---

## Transition to Chapter 4

[FADE TO CHAPTER 4 TITLE CARD: "Hardware Version and Board Configuration"]

---

## Notes for Recording

**Screen Recording Needed:**
- GitHub repository page and download process
- Arduino IDE preferences and board manager
- Library manager with version numbers
- File browser showing WCB folder structure
- Arduino IDE with sketch loaded
- Tools menu with all settings
- Port selection
- Compilation output
- Upload progress
- Serial monitor with boot messages

**Information Still Needed:**
- Your current ESP32 Arduino Core version (check Tools → Board → Boards Manager)
- Your current EspSoftwareSerial version (check Library Manager)
- Your current Adafruit NeoPixel version (check Library Manager)
- Current firmware version string (check WCB.ino for the version number)

**Common Variations to Mention:**
- Windows vs Mac vs Linux port naming
- Different USB drivers for different boards
- Boards that need BOOT button held vs auto-upload boards

**Timing Breakdown:**
- 3.1 Introduction: 30 seconds
- 3.2 Prerequisites: 30 seconds
- 3.3 GitHub Download: 1.5 minutes
- 3.4 Arduino IDE Setup: 2 minutes
- 3.5 Library Installation: 2 minutes
- 3.6 Opening Sketch: 45 seconds
- 3.7 Board Configuration: 1.5 minutes
- 3.8 Upload Process: 2 minutes
- 3.9 Troubleshooting: 1 minute
- 3.10 Multiple Boards: 45 seconds
- 3.11 Accomplishments: 30 seconds
- 3.12 Wrap-up: 30 seconds

**Total: ~13 minutes** (can be condensed to 9-10 by moving faster through known steps)