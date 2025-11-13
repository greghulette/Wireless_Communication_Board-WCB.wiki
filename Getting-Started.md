<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started with WCB</h1>
<p>Welcome! This guide will help you set up your Wireless Communication Board from unboxing to sending your first commands.</p>
<hr>
<h2>What You'll Need</h2>
<h3>Hardware</h3>
<ul>
<li>✅ WCB board (any version)</li>
<li>✅ USB cable (micro-USB for v1.0/2.x, USB-C for v3.1)</li>
<li>✅ 5V power supply (for final installation)</li>
<li>✅ Computer with USB port</li>
</ul>
<h3>Software</h3>
<ul>
<li>✅ Arduino IDE 2.0+ or VS Code with PlatformIO</li>
<li>✅ CP2102N USB driver (<a href="https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers">Download</a>)</li>
<li>✅ ESP32 board package v3.1+</li>
<li>✅ WCB firmware (<a href="https://github.com/greghulette/Wireless_Communication_Board-WCB">Download</a>)</li>
</ul>
<h3>Knowledge</h3>
<ul>
<li>Basic understanding of serial communication</li>
<li>Ability to upload sketches to ESP32</li>
<li>Text editor for viewing/editing code</li>
</ul>
<hr>
<h2>Step-by-Step Setup</h2>
<h3>Step 1: Install Drivers</h3>
<p><strong>Windows:</strong></p>
<ol>
<li>Download CP2102N driver from Silicon Labs</li>
- **CP2102N Driver** (Required for many ESP32 boards)

  - Download: [Silicon Labs CP2102N Driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
<li>Run installer</li>
<li>Restart computer</li>
<li>Verify in Device Manager under "Ports (COM &amp; LPT)"</li>
</ol>
<p><strong>macOS:</strong></p>
<ol>
<li>Download driver package</li>
<li>Install (may need to allow in Security &amp; Privacy)</li>
<li>Restart</li>
<li>Check System Information → USB</li>
</ol>
<p><strong>Linux:</strong></p>
<ul>
<li>Usually works out of the box</li>
<li>If needed: <code>sudo apt-get install brltty</code></li>
</ul>
<p><strong><a href="">📖 Detailed driver installation</a></strong></p>
<hr>
<h3>Step 2: Install Arduino IDE and Libraries</h3>
<p><strong>Install Arduino IDE:</strong></p>
<ol>
<li>Download from <a href="https://www.arduino.cc/en/software">arduino.cc</a></li>
<li>Install for your operating system</li>
<li>Launch Arduino IDE</li>
</ol>
<p><strong>Add ESP32 Board Support:</strong></p>
<ol>
<li>Go to <strong>File → Preferences</strong></li>
<li>Add to "Additional Board Manager URLs":
<pre><code>https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
</code></pre></li>
<li>Go to <strong>Tools → Board → Boards Manager</strong></li>
<li>Search "ESP32"</li>
<li>Install "ESP32 by Espressif" version 3.1 or newer</li>
</ol>
<p><strong>Install Required Libraries:</strong></p>
<ol>
<li>Go to <strong>Tools → Manage Libraries</strong></li>
<li>Search and install:
<ul>
<li><code>EspSoftwareSerial</code> by Dirk Kaar (v8.1.0+)</li>
<li><code>Adafruit NeoPixel</code> by Adafruit (v1.12.4+)</li>
</ul>
</li>
</ol>
<p><strong><a href="https://claude.ai/chat/Firmware-Installation">📖 Detailed firmware installation</a></strong></p>
<hr>
<h3>Step 3: Load WCB Firmware</h3>
<p><strong>Download Firmware:</strong></p>
<ol>
<li>Go to <a href="https://github.com/greghulette/Wireless_Communication_Board-WCB">GitHub repository</a></li>
<li>Click <strong>Code → Download ZIP</strong></li>
<li>Extract to your Arduino folder</li>
</ol>
<p><strong>Configure Arduino IDE:</strong></p>
<ol>
<li>Go to <strong>Tools → Board</strong></li>
<li>Select:
<ul>
<li><strong>ESP32 Dev Module</strong> (for v1.0, v2.x)</li>
<li><strong>ESP32S3 Dev Module</strong> (for v3.1)</li>
</ul>
</li>
<li>Set upload speed: <strong>115200</strong></li>
<li>Set Flash Frequency: <strong>80MHz</strong></li>
</ol>
<p><strong>Upload Firmware:</strong></p>
<ol>
<li>Open <code>WCB.ino</code> from extracted folder</li>
<li>Connect WCB via USB</li>
<li>Select correct COM port in <strong>Tools → Port</strong></li>
<li>Click <strong>Upload</strong> button (→)</li>
<li>Wait for "Done uploading"</li>
</ol>
<p><strong>Verify Upload:</strong></p>
<ol>
<li>Open <strong>Tools → Serial Monitor</strong></li>
<li>Set baud rate to <strong>115200</strong></li>
<li>Press reset button on WCB</li>
<li>Should see boot messages</li>
</ol>
<hr>
<h3>Step 4: Configure Your WCB</h3>
<blockquote>
<p><strong>⚠️ CRITICAL:</strong> You MUST set hardware version before anything will work!</p>
</blockquote>
<p><strong>Set Hardware Version:</strong></p>
<pre><code>?HW24
</code></pre>
<p>Replace with your version:</p>
<ul>
<li><code>?HW1</code> for version 1.0</li>
<li><code>?HW21</code> for version 2.1</li>
<li><code>?HW23</code> for version 2.3</li>
<li><code>?HW24</code> for version 2.4</li>
<li><code>?HW31</code> for version 3.1</li>
</ul>
<p><strong>Basic Configuration (Single Board):</strong></p>
<pre><code>?WCB1              // Set as WCB #1
?WCBQ1             // Only 1 WCB in system
?REBOOT            // Reboot to apply
</code></pre>
<p><strong>Multi-Board Configuration:</strong></p>
<pre><code>?WCB1              // Set as WCB #1
?WCBQ3             // 3 WCBs total in system
?EPASSsecure123    // ESP-NOW password (MUST match on all boards)
?M222              // 2nd MAC octet (MUST match on all boards)
?M333              // 3rd MAC octet (MUST match on all boards)
?REBOOT            // Reboot to apply
</code></pre>
<p><strong>Quick Setup (All at Once):</strong></p>
<pre><code>?HW24^?WCB1^?WCBQ3^?EPASSsecure123^?M222^?M333^?REBOOT
</code></pre>
<p><strong><a href="https://claude.ai/chat/Initial-Configuration">📖 Detailed configuration</a></strong></p>
<hr>
<h3>Step 5: Test Your Setup</h3>
<p><strong>Check Configuration:</strong></p>
<pre><code>?CONFIG
</code></pre>
<p>Should display:</p>
<ul>
<li>Hostname (WCB number)</li>
<li>Hardware version</li>
<li>Software version</li>
<li>Serial port settings</li>
<li>ESP-NOW settings</li>
</ul>
<p><strong>Test Local Serial Communication:</strong></p>
<pre><code>;S1Hello World
</code></pre>
<p>If you have a device on Serial1, it should receive "Hello World\r"</p>
<p><strong>Test ESP-NOW (Multi-Board):</strong></p>
<pre><code>;W2;S1Test
</code></pre>
<p>WCB2 should receive and forward "Test" to its Serial1</p>
<p><strong>Enable Debug Mode:</strong></p>
<pre><code>?DON
</code></pre>
<p>See detailed execution information</p>
<hr>
<h2>Your First Commands</h2>
<h3>Send to Local Serial Port</h3>
<pre><code>;S1:PP100          // Send :PP100 to Serial1
;S2#SD00           // Send #SD00 to Serial2
;S3A001            // Send A001 to Serial3
</code></pre>
<h3>Send to Remote WCB</h3>
<pre><code>;W2;S1:PP100       // Send to WCB2's Serial1
;W3;S4#SD00        // Send to WCB3's Serial4
</code></pre>
<h3>Chain Commands</h3>
<pre><code>;S1:PS1^;S2:PS2^;S3:PS3
</code></pre>
<p>Sends 3 commands in sequence</p>
<h3>Store a Command</h3>
<pre><code>?CStest,;S1Hello
</code></pre>
<p>Store command with key "test"</p>
<h3>Recall Stored Command</h3>
<pre><code>;Ctest
</code></pre>
<p>Execute stored command</p>
<p><strong><a href="https://claude.ai/chat/Command-Reference">📖 More about commands</a></strong></p>
<hr>
<h2>Common First-Time Issues</h2>
<h3>"No response from WCB"</h3>
<ul>
<li>✅ Check USB cable is data-capable (not charge-only)</li>
<li>✅ Verify correct COM port selected</li>
<li>✅ Try pressing reset button on WCB</li>
<li>✅ Check baud rate is 115200 in Serial Monitor</li>
</ul>
<h3>"Upload failed" or "Timed out"</h3>
<ul>
<li>✅ Hold BOOT button while clicking Upload</li>
<li>✅ Try different USB port</li>
<li>✅ Reduce upload speed to 460800 or 115200</li>
<li>✅ Check USB cable quality</li>
</ul>
<h3>"Commands not working"</h3>
<ul>
<li>✅ Did you set hardware version with <code>?HWx</code>?</li>
<li>✅ Check boot message shows correct pin configuration</li>
<li>✅ Verify baud rates match connected devices</li>
<li>✅ Try enabling debug mode with <code>?DON</code></li>
</ul>
<h3>"ESP-NOW not connecting"</h3>
<ul>
<li>✅ All boards must have same ESP-NOW password</li>
<li>✅ All boards must have same MAC octets (M2, M3)</li>
<li>✅ WCB quantity must match on all boards</li>
<li>✅ Check boards are within range (~100m)</li>
</ul>
<p><strong><a href="https://claude.ai/chat/Troubleshooting">📖 Full troubleshooting guide</a></strong></p>
<hr>
<h2>Next Steps</h2>
<h3>Learn Core Features</h3>
<ol>
<li><strong><a href="https://claude.ai/chat/Serial-Communication">Serial Communication</a></strong> - Master the 5 serial ports</li>
<li><strong><a href="https://claude.ai/chat/ESP-NOW-Communication">ESP-NOW Wireless</a></strong> - Set up multi-board mesh</li>
<li><strong><a href="https://claude.ai/chat/Stored-Commands">Stored Commands</a></strong> - Save complex sequences</li>
</ol>
<h3>Explore Advanced Features</h3>
<ol>
<li><strong><a href="https://claude.ai/chat/Timer-Commands">Timer Commands</a></strong> - Add precise timing</li>
<li><strong><a href="https://claude.ai/chat/PWM-Passthrough">PWM Passthrough</a></strong> - Distribute RC signals</li>
<li><strong><a href="https://claude.ai/chat/Maestro-Control">Maestro Control</a></strong> - Control servo controllers</li>
</ol>
<h3>Integration Examples</h3>
<ol>
<li><strong><a href="https://claude.ai/chat/Stealth-Controller-Setup">Stealth Controller</a></strong> - Connect to Stealth</li>
<li><strong><a href="https://claude.ai/chat/Multi-Board-Configuration">Multi-Board Setup</a></strong> - Configure mesh network</li>
<li><strong><a href="https://claude.ai/chat/Examples">Example Projects</a></strong> - Real-world applications</li>
</ol>
<hr>
<h2>Quick Reference Card</h2>
<h3>Essential Commands</h3>

Command | Action
-- | --
?CONFIG | Show configuration
?DON / ?DOFF | Debug on/off
?REBOOT | Restart WCB
;Sx<msg> | Send to Serial x
;Wx;Sy<msg> | Send to WCB x, Serial y
?CSkey,cmd | Store command
;Ckey | Recall command


<p><strong><a href="https://claude.ai/chat/Command-Reference">📖 Complete command reference</a></strong></p>
<hr>
<h2>Getting Help</h2>
<h3>Documentation</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Command-Reference">Command Reference</a></strong> - All commands explained</li>
<li><strong><a href="https://claude.ai/chat/FAQ">FAQ</a></strong> - Common questions answered</li>
<li><strong><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></strong> - Fix common issues</li>
<li><strong><a href="https://claude.ai/chat/Examples">Examples</a></strong> - Real-world use cases</li>
</ul>
<h3>Community Support</h3>
<ul>
<li><strong><a href="https://astromech.net/forums/showthread.php?44271">Astromech Forum</a></strong> - Active community</li>
<li><strong><a href="https://github.com/greghulette/Wireless_Communication_Board-WCB/issues">GitHub Issues</a></strong> - Bug reports</li>
<li><strong><a href="https://github.com/greghulette/Wireless_Communication_Board-WCB/discussions">GitHub Discussions</a></strong> - Q&amp;A</li>
</ul>
<hr>
<p><strong>Navigation:</strong> <a href="https://claude.ai/chat/Home">Home</a> | <a href="https://claude.ai/chat/Hardware-Setup">Next: Hardware Setup →</a></p></body></html><!--EndFragment-->
</body>
</html># Getting Started with WCB

Welcome! This guide will help you set up your Wireless Communication Board from unboxing to sending your first commands.

---

## What You'll Need

### Hardware
- ✅ WCB board (any version)
- ✅ USB cable (micro-USB for v1.0/2.x, USB-C for v3.1)
- ✅ 5V power supply (for final installation)
- ✅ Computer with USB port

### Software
- ✅ Arduino IDE 2.0+ or VS Code with PlatformIO
- ✅ CP2102N USB driver ([[Download](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers))
- ✅ ESP32 board package v3.1+
- ✅ WCB firmware ([[Download](https://github.com/greghulette/Wireless_Communication_Board-WCB)](https://github.com/greghulette/Wireless_Communication_Board-WCB))

### Knowledge
- Basic understanding of serial communication
- Ability to upload sketches to ESP32
- Text editor for viewing/editing code

---

## Step-by-Step Setup

### Step 1: Install Drivers

**Windows:**
1. Download CP2102N driver from Silicon Labs
2. Run installer
3. Restart computer
4. Verify in Device Manager under "Ports (COM & LPT)"

**macOS:**
1. Download driver package
2. Install (may need to allow in Security & Privacy)
3. Restart
4. Check System Information → USB

**Linux:**
- Usually works out of the box
- If needed: `sudo apt-get install brltty`

**[[📖 Detailed driver installation](https://claude.ai/chat/Hardware-Setup#drivers)](Hardware-Setup#drivers)**

---

### Step 2: Install Arduino IDE and Libraries

**Install Arduino IDE:**
1. Download from [[arduino.cc](https://www.arduino.cc/en/software)](https://www.arduino.cc/en/software)
2. Install for your operating system
3. Launch Arduino IDE

**Add ESP32 Board Support:**
1. Go to **File → Preferences**
2. Add to "Additional Board Manager URLs":
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Go to **Tools → Board → Boards Manager**
4. Search "ESP32"
5. Install "ESP32 by Espressif" version 3.1 or newer

**Install Required Libraries:**
1. Go to **Tools → Manage Libraries**
2. Search and install:
   - `EspSoftwareSerial` by Dirk Kaar (v8.1.0+)
   - `Adafruit NeoPixel` by Adafruit (v1.12.4+)

**[[📖 Detailed firmware installation](https://claude.ai/chat/Firmware-Installation)](Firmware-Installation)**

---

### Step 3: Load WCB Firmware

**Download Firmware:**
1. Go to [[GitHub repository](https://github.com/greghulette/Wireless_Communication_Board-WCB)](https://github.com/greghulette/Wireless_Communication_Board-WCB)
2. Click **Code → Download ZIP**
3. Extract to your Arduino folder

**Configure Arduino IDE:**
1. Go to **Tools → Board**
2. Select:
   - **ESP32 Dev Module** (for v1.0, v2.x)
   - **ESP32S3 Dev Module** (for v3.1)
3. Set upload speed: **115200**
4. Set Flash Frequency: **80MHz**

**Upload Firmware:**
1. Open `WCB.ino` from extracted folder
2. Connect WCB via USB
3. Select correct COM port in **Tools → Port**
4. Click **Upload** button (→)
5. Wait for "Done uploading"

**Verify Upload:**
1. Open **Tools → Serial Monitor**
2. Set baud rate to **115200**
3. Press reset button on WCB
4. Should see boot messages

---

### Step 4: Configure Your WCB

> **⚠️ CRITICAL:** You MUST set hardware version before anything will work!

**Set Hardware Version:**
```
?HW24
```
Replace with your version:
- `?HW1` for version 1.0
- `?HW21` for version 2.1
- `?HW23` for version 2.3
- `?HW24` for version 2.4
- `?HW31` for version 3.1

**Basic Configuration (Single Board):**
```
?WCB1              // Set as WCB #1
?WCBQ1             // Only 1 WCB in system
?REBOOT            // Reboot to apply
```

**Multi-Board Configuration:**
```
?WCB1              // Set as WCB #1
?WCBQ3             // 3 WCBs total in system
?EPASSsecure123    // ESP-NOW password (MUST match on all boards)
?M222              // 2nd MAC octet (MUST match on all boards)
?M333              // 3rd MAC octet (MUST match on all boards)
?REBOOT            // Reboot to apply
```

**Quick Setup (All at Once):**
```
?HW24^?WCB1^?WCBQ3^?EPASSsecure123^?M222^?M333^?REBOOT
```

**[[📖 Detailed configuration](https://claude.ai/chat/Initial-Configuration)](Initial-Configuration)**

---

### Step 5: Test Your Setup

**Check Configuration:**
```
?CONFIG
```
Should display:
- Hostname (WCB number)
- Hardware version
- Software version
- Serial port settings
- ESP-NOW settings

**Test Local Serial Communication:**
```
;S1Hello World
```
If you have a device on Serial1, it should receive "Hello World\r"

**Test ESP-NOW (Multi-Board):**
```
;W2;S1Test
```
WCB2 should receive and forward "Test" to its Serial1

**Enable Debug Mode:**
```
?DON
```
See detailed execution information

---

## Your First Commands

### Send to Local Serial Port
```
;S1:PP100          // Send :PP100 to Serial1
;S2#SD00           // Send #SD00 to Serial2
;S3A001            // Send A001 to Serial3
```

### Send to Remote WCB
```
;W2;S1:PP100       // Send to WCB2's Serial1
;W3;S4#SD00        // Send to WCB3's Serial4
```

### Chain Commands
```
;S1:PS1^;S2:PS2^;S3:PS3
```
Sends 3 commands in sequence

### Store a Command
```
?CStest,;S1Hello
```
Store command with key "test"

### Recall Stored Command
```
;Ctest
```
Execute stored command

**[[📖 More about commands](https://claude.ai/chat/Command-Reference)](Command-Reference)**

---

## Common First-Time Issues

### "No response from WCB"
- ✅ Check USB cable is data-capable (not charge-only)
- ✅ Verify correct COM port selected
- ✅ Try pressing reset button on WCB
- ✅ Check baud rate is 115200 in Serial Monitor

### "Upload failed" or "Timed out"
- ✅ Hold BOOT button while clicking Upload
- ✅ Try different USB port
- ✅ Reduce upload speed to 460800 or 115200
- ✅ Check USB cable quality

### "Commands not working"
- ✅ Did you set hardware version with `?HWx`?
- ✅ Check boot message shows correct pin configuration
- ✅ Verify baud rates match connected devices
- ✅ Try enabling debug mode with `?DON`

### "ESP-NOW not connecting"
- ✅ All boards must have same ESP-NOW password
- ✅ All boards must have same MAC octets (M2, M3)
- ✅ WCB quantity must match on all boards
- ✅ Check boards are within range (~100m)

**[[📖 Full troubleshooting guide](https://claude.ai/chat/Troubleshooting)](Troubleshooting)**

---

## Next Steps

### Learn Core Features
1. **[[Serial Communication](https://claude.ai/chat/Serial-Communication)](Serial-Communication)** - Master the 5 serial ports
2. **[[ESP-NOW Wireless](https://claude.ai/chat/ESP-NOW-Communication)](ESP-NOW-Communication)** - Set up multi-board mesh
3. **[[Stored Commands](https://claude.ai/chat/Stored-Commands)](Stored-Commands)** - Save complex sequences

### Explore Advanced Features
1. **[[Timer Commands](https://claude.ai/chat/Timer-Commands)](Timer-Commands)** - Add precise timing
2. **[[PWM Passthrough](https://claude.ai/chat/PWM-Passthrough)](PWM-Passthrough)** - Distribute RC signals
3. **[[Maestro Control](https://claude.ai/chat/Maestro-Control)](Maestro-Control)** - Control servo controllers

### Integration Examples
1. **[[Stealth Controller](https://claude.ai/chat/Stealth-Controller-Setup)](Stealth-Controller-Setup)** - Connect to Stealth
2. **[[Multi-Board Setup](https://claude.ai/chat/Multi-Board-Configuration)](Multi-Board-Configuration)** - Configure mesh network
3. **[[Example Projects](https://claude.ai/chat/Examples)](Examples)** - Real-world applications

---

## Quick Reference Card

### Essential Commands
| Command | Action |
|---------|--------|
| `?CONFIG` | Show configuration |
| `?DON` / `?DOFF` | Debug on/off |
| `?REBOOT` | Restart WCB |
| `;Sx<msg>` | Send to Serial x |
| `;Wx;Sy<msg>` | Send to WCB x, Serial y |
| `?CSkey,cmd` | Store command |
| `;Ckey` | Recall command |

**[[📖 Complete command reference](https://claude.ai/chat/Command-Reference)](Command-Reference)**

---

## Getting Help

### Documentation
- **[[Command Reference](https://claude.ai/chat/Command-Reference)](Command-Reference)** - All commands explained
- **[[FAQ](https://claude.ai/chat/FAQ)](FAQ)** - Common questions answered
- **[[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Fix common issues
- **[[Examples](https://claude.ai/chat/Examples)](Examples)** - Real-world use cases

### Community Support
- **[[Astromech Forum](https://astromech.net/forums/showthread.php?44271)](https://astromech.net/forums/showthread.php?44271)** - Active community
- **[[GitHub Issues](https://github.com/greghulette/Wireless_Communication_Board-WCB/issues)](https://github.com/greghulette/Wireless_Communication_Board-WCB/issues)** - Bug reports
- **[[GitHub Discussions](https://github.com/greghulette/Wireless_Communication_Board-WCB/discussions)](https://github.com/greghulette/Wireless_Communication_Board-WCB/discussions)** - Q&A

---

**Navigation:** [[Home](https://claude.ai/chat/Home)](Home) | [[Next: Hardware Setup →](https://claude.ai/chat/Hardware-Setup)](Hardware-Setup)