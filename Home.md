<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Welcome to the WCB Documentation</h1>
&lt;p align="center"&gt;
  &lt;img src="https://raw.githubusercontent.com/YOUR_USERNAME/Wireless_Communication_Board-WCB/main/Images/r2logo.png" height="100"&gt;
&lt;/p&gt;
<p>The <strong>Wireless Communication Board (WCB)</strong> is an ESP32-based system that enables seamless wireless and wired communication between multiple microcontrollers in your droid or robotics project.</p>
<p><strong>Current Version:</strong> 5.2_170941ROCT2025</p>
<hr>
<h2>🚀 Quick Navigation</h2>
<h3>Getting Started</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Hardware-Setup">Hardware Setup</a></strong> - Physical installation and connections</li>
<li><strong><a href="https://claude.ai/chat/Firmware-Installation">Firmware Installation</a></strong> - Loading software onto your WCB</li>
<li><strong><a href="https://claude.ai/chat/Initial-Configuration">Initial Configuration</a></strong> - First-time setup and testing</li>
<li><strong><a href="https://claude.ai/chat/First-Commands">Your First Commands</a></strong> - Learning the basics</li>
</ul>
<h3>Core Features</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Serial-Communication">Serial Communication</a></strong> - Using the 5 serial ports</li>
<li><strong><a href="https://claude.ai/chat/ESP-NOW-Communication">ESP-NOW Wireless</a></strong> - Wireless mesh networking</li>
<li><strong><a href="https://claude.ai/chat/Stored-Commands">Stored Commands</a></strong> - Saving sequences to memory</li>
<li><strong><a href="https://claude.ai/chat/Timer-Commands">Timer Commands</a></strong> - Scheduling with delays</li>
</ul>
<h3>Advanced Features</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/PWM-Passthrough">PWM Passthrough</a></strong> - RC signal distribution</li>
<li><strong><a href="https://claude.ai/chat/Kyber-Support">Kyber Support</a></strong> - Integrating with Kyber controller</li>
<li><strong><a href="https://claude.ai/chat/Maestro-Control">Maestro Control</a></strong> - Pololu servo controller support</li>
</ul>
<h3>Reference</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Command-Reference">Command Reference</a></strong> - Complete command list</li>
<li><strong><a href="https://claude.ai/chat/Hardware-Versions">Hardware Versions</a></strong> - Board specifications</li>
<li><strong><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></strong> - Common issues and solutions</li>
<li><strong><a href="https://claude.ai/chat/FAQ">FAQ</a></strong> - Frequently asked questions</li>
<li><strong><a href="https://claude.ai/chat/Technical-Specifications">Technical Specifications</a></strong> - Detailed specs</li>
</ul>
<hr>
<h2>⚡ Quick Start</h2>
<h3>1. Set Your Hardware Version</h3>
<pre><code>?HW24
</code></pre>
<p>Replace <code>24</code> with your version: <code>1</code>, <code>21</code>, <code>23</code>, <code>24</code>, or <code>31</code></p>
<h3>2. Configure Basic Settings</h3>
<pre><code>?WCB1^?WCBQ3^?EPASSsecure123^?M222^?M333^?REBOOT
</code></pre>
<p>This configures WCB as unit #1 in a 3-board system with password "secure123"</p>
<h3>3. Test Communication</h3>
<pre><code>;S1Hello World     // Send to local Serial1
;W2;S1Test         // Send to WCB2's Serial1
?CONFIG            // Show configuration
</code></pre>
<p><strong><a href="https://claude.ai/chat/Getting-Started">👉 Detailed Getting Started Guide</a></strong></p>
<hr>
<h2>📋 Essential Commands</h2>

Command | Description | Example
-- | -- | --
?CONFIG | Show settings | ?CONFIG
?REBOOT | Reboot WCB | ?REBOOT
;Sx<msg> | Send to Serial x | ;S1:PP100
;Wx;Sy<msg> | Send to WCB x, Serial y | ;W2;S1Test
;Ckey | Recall stored command | ;Cwave
?CSkey,cmd | Store command | ?CStest,;S1Hi


<p>All versions are 100% compatible and can work together.</p>
<p><strong><a href="https://claude.ai/chat/Hardware-Versions">📖 Hardware Details</a></strong></p>
<hr>
<h2>💡 Popular Examples</h2>
<h3>Timed Animation Sequence</h3>
<pre><code>;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3
</code></pre>
<p>Execute servo positions with 1-second delays between each.</p>
<h3>Multi-Board Light Show</h3>
<pre><code>;W1;S2A001^;W2;S2A001^;W3;S2A001^;T500^;W1;S2A002^;W2;S2A002^;W3;S2A002
</code></pre>
<p>Synchronize lights across 3 boards with timing.</p>
<h3>Stored Complex Sequence</h3>
<pre><code>?CSmove,;M11^;T2000^;S4&lt;SH1,M1&gt;^;T1000^;M10
</code></pre>
<p>Store animation, then trigger with <code>;Cmove</code>.</p>
<p><strong><a href="https://claude.ai/chat/Examples">📖 More Examples</a></strong></p>
<hr>
<h2>🆘 Need Help?</h2>
<h3>Common Issues</h3>
<ul>
<li><a href="https://claude.ai/chat/Troubleshooting#no-response">WCB Not Responding</a></li>
<li><a href="https://claude.ai/chat/Troubleshooting#espnow-issues">ESP-NOW Not Working</a></li>
<li><a href="https://claude.ai/chat/Troubleshooting#serial-issues">Serial Port Problems</a></li>
<li><a href="https://claude.ai/chat/Troubleshooting#pwm-issues">PWM Not Working</a></li>
</ul>
<h3>Getting Support</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/FAQ">FAQ</a></strong> - Frequently asked questions</li>
<li><strong><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting Guide</a></strong> - Solve common problems</li>
<li><strong><a href="https://astromech.net/forums/showthread.php?44271">Astromech Forum</a></strong> - Community support</li>
<li><strong><a href="https://github.com/greghulette/Wireless_Communication_Board-WCB/issues">GitHub Issues</a></strong> - Report bugs</li>
</ul>
<hr>
<h2>📚 Documentation Sections</h2>
<h3>Beginner Topics</h3>
<ol>
<li><a href="https://claude.ai/chat/Getting-Started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/Hardware-Setup">Hardware Setup</a></li>
<li><a href="https://claude.ai/chat/Firmware-Installation">Firmware Installation</a></li>
<li><a href="https://claude.ai/chat/Initial-Configuration">Initial Configuration</a></li>
<li><a href="https://claude.ai/chat/First-Commands">Your First Commands</a></li>
</ol>
<h3>Features</h3>
<ol>
<li><a href="https://claude.ai/chat/Serial-Communication">Serial Communication</a></li>
<li><a href="https://claude.ai/chat/ESP-NOW-Communication">ESP-NOW Wireless</a></li>
<li><a href="https://claude.ai/chat/Stored-Commands">Stored Commands</a></li>
<li><a href="https://claude.ai/chat/Timer-Commands">Timer Commands</a></li>
<li><a href="https://claude.ai/chat/PWM-Passthrough">PWM Passthrough</a></li>
<li><a href="https://claude.ai/chat/Kyber-Support">Kyber Support</a></li>
<li><a href="https://claude.ai/chat/Maestro-Control">Maestro Control</a></li>
</ol>
<h3>Reference</h3>
<ol>
<li><a href="https://claude.ai/chat/Command-Reference">Command Reference</a></li>
<li><a href="https://claude.ai/chat/Command-Syntax">Command Syntax</a></li>
<li><a href="https://claude.ai/chat/Hardware-Versions">Hardware Versions</a></li>
<li><a href="https://claude.ai/chat/Pin-Maps">Pin Maps</a></li>
<li><a href="https://claude.ai/chat/Technical-Specifications">Technical Specifications</a></li>
</ol>
<h3>Help &amp; Support</h3>
<ol>
<li><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/FAQ">FAQ</a></li>
<li><a href="https://claude.ai/chat/Examples">Examples</a></li>
</ol>
<hr>
<h2>🔄 Recent Updates</h2>
<p><strong>Version 5.2</strong> (Latest)</p>
<ul>
<li>✨ PWM passthrough system</li>
<li>✨ Timer-based command execution</li>
<li>✨ Non-blocking delays</li>
<li>🐛 Bug fixes and improvements</li>
</ul>
<p><strong><a href="https://claude.ai/chat/Changelog">📖 Full Changelog</a></strong></p>
<hr>
<h2>🤝 Community</h2>
<ul>
<li><strong>Forum:</strong> <a href="https://astromech.net/forums/showthread.php?44271">Astromech.net WCB Thread</a></li>
<li><strong>Repository:</strong> <a href="https://github.com/greghulette/Wireless_Communication_Board-WCB">GitHub</a></li>
<li><strong>Issues:</strong> <a href="https://github.com/greghulette/Wireless_Communication_Board-WCB/issues">Report Problems</a></li>
<li><strong>Ordering:</strong> Available to astromech community members</li>
</ul>
<hr>
<h2>📄 About</h2>
<p><strong>Author:</strong> Greg Hulette<br>
<strong>License:</strong> See repository<br>
<strong>Version:</strong> 5.2_170941ROCT2025</p>
<p>This wiki is the official documentation for the Wireless Communication Board project.</p>
<hr>
<p><strong>Ready to get started?</strong> Begin with the <strong><a href="https://claude.ai/chat/Getting-Started">Getting Started Guide</a></strong> →</p></body></html><!--EndFragment-->
</body>
</html># Welcome to the WCB Documentation

<p align="center">
  <img src="https://raw.githubusercontent.com/YOUR_USERNAME/Wireless_Communication_Board-WCB/main/Images/r2logo.png" height="100">
</p>

The **Wireless Communication Board (WCB)** is an ESP32-based system that enables seamless wireless and wired communication between multiple microcontrollers in your droid or robotics project.

**Current Version:** 5.2_170941ROCT2025

---

## 🚀 Quick Navigation

### Getting Started
- **[[Hardware Setup](https://claude.ai/chat/Hardware-Setup)](Hardware-Setup)** - Physical installation and connections
- **[[Firmware Installation](https://claude.ai/chat/Firmware-Installation)](Firmware-Installation)** - Loading software onto your WCB
- **[[Initial Configuration](https://claude.ai/chat/Initial-Configuration)](Initial-Configuration)** - First-time setup and testing
- **[[Your First Commands](https://claude.ai/chat/First-Commands)](First-Commands)** - Learning the basics

### Core Features
- **[[Serial Communication](https://claude.ai/chat/Serial-Communication)](Serial-Communication)** - Using the 5 serial ports
- **[[ESP-NOW Wireless](https://claude.ai/chat/ESP-NOW-Communication)](ESP-NOW-Communication)** - Wireless mesh networking
- **[[Stored Commands](https://claude.ai/chat/Stored-Commands)](Stored-Commands)** - Saving sequences to memory
- **[[Timer Commands](https://claude.ai/chat/Timer-Commands)](Timer-Commands)** - Scheduling with delays

### Advanced Features
- **[[PWM Passthrough](https://claude.ai/chat/PWM-Passthrough)](PWM-Passthrough)** - RC signal distribution
- **[[Kyber Support](https://claude.ai/chat/Kyber-Support)](Kyber-Support)** - Integrating with Kyber controller
- **[[Maestro Control](https://claude.ai/chat/Maestro-Control)](Maestro-Control)** - Pololu servo controller support

### Reference
- **[[Command Reference](https://claude.ai/chat/Command-Reference)](Command-Reference)** - Complete command list
- **[[Hardware Versions](https://claude.ai/chat/Hardware-Versions)](Hardware-Versions)** - Board specifications
- **[[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Common issues and solutions
- **[[FAQ](https://claude.ai/chat/FAQ)](FAQ)** - Frequently asked questions
- **[[Technical Specifications](https://claude.ai/chat/Technical-Specifications)](Technical-Specifications)** - Detailed specs

---

## ⚡ Quick Start

### 1. Set Your Hardware Version
```
?HW24
```
Replace `24` with your version: `1`, `21`, `23`, `24`, or `31`

### 2. Configure Basic Settings
```
?WCB1^?WCBQ3^?EPASSsecure123^?M222^?M333^?REBOOT
```
This configures WCB as unit #1 in a 3-board system with password "secure123"

### 3. Test Communication
```
;S1Hello World     // Send to local Serial1
;W2;S1Test         // Send to WCB2's Serial1
?CONFIG            // Show configuration
```

**[[👉 Detailed Getting Started Guide](https://claude.ai/chat/Getting-Started)](Getting-Started)**

---

## 📋 Essential Commands

| Command | Description | Example |
|---------|-------------|---------|
| `?CONFIG` | Show settings | `?CONFIG` |
| `?REBOOT` | Reboot WCB | `?REBOOT` |
| `;Sx<msg>` | Send to Serial x | `;S1:PP100` |
| `;Wx;Sy<msg>` | Send to WCB x, Serial y | `;W2;S1Test` |
| `;Ckey` | Recall stored command | `;Cwave` |
| `?CSkey,cmd` | Store command | `?CStest,;S1Hi` |

**[[📖 Complete Command Reference](https://claude.ai/chat/Command-Reference)](Command-Reference)**

---

## 🎯 What Can You Do?

### Basic Communication
- ✅ Send commands to any of 5 serial ports
- ✅ Broadcast to all ports simultaneously
- ✅ Wireless communication between up to 8 boards
- ✅ Chain multiple commands together

### Advanced Features
- ✅ Store up to 50 command sequences in memory
- ✅ Schedule commands with millisecond precision
- ✅ Distribute RC PWM signals wirelessly
- ✅ Control Pololu Maestro servo controllers
- ✅ Integrate with Kyber controller

### Example Use Cases
- Multi-room synchronized audio playback
- Timed light shows and animations
- RC receiver signal distribution
- Coordinated servo movements across multiple boards
- Wireless dome-to-body communication (R2-D2 builders)

---

## 🔧 Hardware Versions

| Version | Board | Features |
|---------|-------|----------|
| **1.0** | LilyGo T7 Mini32 | 5 ports, NeoPixel LED |
| **2.1/2.3/2.4** | Custom ESP32-PICO | Integrated design |
| **3.1** | ESP32S3-DevKit | Latest hardware |

All versions are 100% compatible and can work together.

**[[📖 Hardware Details](https://claude.ai/chat/Hardware-Versions)](Hardware-Versions)**

---

## 💡 Popular Examples

### Timed Animation Sequence
```
;S1:PS1^;T1000^;S1:PS2^;T1000^;S1:PS3
```
Execute servo positions with 1-second delays between each.

### Multi-Board Light Show
```
;W1;S2A001^;W2;S2A001^;W3;S2A001^;T500^;W1;S2A002^;W2;S2A002^;W3;S2A002
```
Synchronize lights across 3 boards with timing.

### Stored Complex Sequence
```
?CSmove,;M11^;T2000^;S4<SH1,M1>^;T1000^;M10
```
Store animation, then trigger with `;Cmove`.

**[[📖 More Examples](https://claude.ai/chat/Examples)](Examples)**

---

## 🆘 Need Help?

### Common Issues
- [[WCB Not Responding](https://claude.ai/chat/Troubleshooting#no-response)](Troubleshooting#no-response)
- [[ESP-NOW Not Working](https://claude.ai/chat/Troubleshooting#espnow-issues)](Troubleshooting#espnow-issues)
- [[Serial Port Problems](https://claude.ai/chat/Troubleshooting#serial-issues)](Troubleshooting#serial-issues)
- [[PWM Not Working](https://claude.ai/chat/Troubleshooting#pwm-issues)](Troubleshooting#pwm-issues)

### Getting Support
- **[[FAQ](https://claude.ai/chat/FAQ)](FAQ)** - Frequently asked questions
- **[[Troubleshooting Guide](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Solve common problems
- **[[Astromech Forum](https://astromech.net/forums/showthread.php?44271)](https://astromech.net/forums/showthread.php?44271)** - Community support
- **[[GitHub Issues](https://github.com/greghulette/Wireless_Communication_Board-WCB/issues)](https://github.com/greghulette/Wireless_Communication_Board-WCB/issues)** - Report bugs

---

## 📚 Documentation Sections

### Beginner Topics
1. [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started)
2. [[Hardware Setup](https://claude.ai/chat/Hardware-Setup)](Hardware-Setup)
3. [[Firmware Installation](https://claude.ai/chat/Firmware-Installation)](Firmware-Installation)
4. [[Initial Configuration](https://claude.ai/chat/Initial-Configuration)](Initial-Configuration)
5. [[Your First Commands](https://claude.ai/chat/First-Commands)](First-Commands)

### Features
1. [[Serial Communication](https://claude.ai/chat/Serial-Communication)](Serial-Communication)
2. [[ESP-NOW Wireless](https://claude.ai/chat/ESP-NOW-Communication)](ESP-NOW-Communication)
3. [[Stored Commands](https://claude.ai/chat/Stored-Commands)](Stored-Commands)
4. [[Timer Commands](https://claude.ai/chat/Timer-Commands)](Timer-Commands)
5. [[PWM Passthrough](https://claude.ai/chat/PWM-Passthrough)](PWM-Passthrough)
6. [[Kyber Support](https://claude.ai/chat/Kyber-Support)](Kyber-Support)
7. [[Maestro Control](https://claude.ai/chat/Maestro-Control)](Maestro-Control)

### Reference
1. [[Command Reference](https://claude.ai/chat/Command-Reference)](Command-Reference)
2. [[Command Syntax](https://claude.ai/chat/Command-Syntax)](Command-Syntax)
3. [[Hardware Versions](https://claude.ai/chat/Hardware-Versions)](Hardware-Versions)
4. [[Pin Maps](https://claude.ai/chat/Pin-Maps)](Pin-Maps)
5. [[Technical Specifications](https://claude.ai/chat/Technical-Specifications)](Technical-Specifications)

### Help & Support
1. [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)
2. [[FAQ](https://claude.ai/chat/FAQ)](FAQ)
3. [[Examples](https://claude.ai/chat/Examples)](Examples)

---

## 🔄 Recent Updates

**Version 5.2** (Latest)
- ✨ PWM passthrough system
- ✨ Timer-based command execution
- ✨ Non-blocking delays
- 🐛 Bug fixes and improvements

**[[📖 Full Changelog](https://claude.ai/chat/Changelog)](Changelog)**

---

## 🤝 Community

- **Forum:** [[Astromech.net WCB Thread](https://astromech.net/forums/showthread.php?44271)](https://astromech.net/forums/showthread.php?44271)
- **Repository:** [[GitHub](https://github.com/greghulette/Wireless_Communication_Board-WCB)](https://github.com/greghulette/Wireless_Communication_Board-WCB)
- **Issues:** [[Report Problems](https://github.com/greghulette/Wireless_Communication_Board-WCB/issues)](https://github.com/greghulette/Wireless_Communication_Board-WCB/issues)
- **Ordering:** Available to astromech community members

---

## 📄 About

**Author:** Greg Hulette  
**License:** See repository  
**Version:** 5.2_170941ROCT2025

This wiki is the official documentation for the Wireless Communication Board project.

---

**Ready to get started?** Begin with the **[[Getting Started Guide](https://claude.ai/chat/Getting-Started)](Getting-Started)** →