# Chapter 1: Introduction & Overview - Script

**Target Duration:** 4-5 minutes

---

## 1.0 Overview

## 1.1 Opening Hook/Title Page

"Welcome to the complete Wireless Communication Board or WCB guide. I'm Greg Hulette, and today I'm going to walk you through everything you need to know to build a sophisticated, multi-board communication system for your droid or robotics project. By the end of this video, you'll know how to configure, control, and choreograph complex sequences across multiple devices wirelessly."

---

## 1.2 Problem

"If you've ever built a droid or complex robotics project, you face a fundamental challenge: getting commands and signals from one place to another. Typically, your controller to your microcontrollers so that when you hit a button on the remote, someting happens When I first started building, there were really only 2 practical options: Serial/UART, or I2C. Let's talk about the benefits and disadvantages of each.

**First, Serial communication.** It's point-to-point, and it's dead simple to send data from one device to another. The problem? IT's point to point and it It doesn't scale. What happens when you want to command multiple devices - lets say, trigger a sound AND move servos AND activate LEDs all at the same time, things get complicated. To make this work, you need something listening on serial, parsing every command, and rebroadcasting to other serial ports. That means custom code, managing multiple serial ports in software, dealing with timing issues, and hoping you don't drop characters when everything fires at once. It works, but it's a lot of overhead.

**Second, I2C.** On paper, this looks perfect - one bus where multiple devices all listen and communicate on the same pair of wires. Every device can talk to every device? That sounds perfect, right?  In practice? I2C is incredibly susceptible to electrical noise. Those motors spinning in your droid create brush sparks - which causes electrical interference or electrical noise. Servo controllers drawing current spikes? More noise. Long cable runs? Forget about it. I2C was designed for chips talking to each other on a single PCB - distances measured in inches, not feet. In a real robot, you end up with communication dropouts, frozen devices, and systems that work perfectly on the bench but fail when you actually run them in your droid.


The Wireless Communication Board solves these problems by handling the serial routing, wireless bridging, and command distribution for you - all through simple text commands."

---

## 1.3 What is a WCB

"So what exactly is the Wireless Communication Board?

At its core, it's an ESP32-based system. You can see the ESP32 module right here [POINT]. The ESP32 gives us WiFi and Bluetooth capabilities, although we're primarily using its ESP-NOW protocol for fast, peer-to-peer communication. ESP-NOW is a connectionless communication protocol developed by Espressif. Unlike traditional WiFi that requires a router and network setup, ESP-NOW allows devices to communicate directly with each other. It's fast, reliable, and doesn't require any infrastructure. Once you configure your WCBs with matching settings, they just talk to each other automatically.  I've also found that this communication protocol is very resilient at conventions where a normal Bluetooth or WiFi signal struggles.  Up to 7 boards can communicate wirelessly using ESP-NOW with a full mesh. It's direct peer-to-peer communication with latency typically under 30 milliseconds. Fast enough for real-time control.  

**Five Serial Ports Per Board** - Each WCB gives you five independent serial ports [POINT TO Point]. That's five different devices you can connect to each board. Servo controllers, sound boards, LED systems, sensor modules - anything that uses serial communication. Each port can be configured with it's own settings so no need to worry about matching all the devices on a sibne WCB with the same settings.  With three boards like I have here, that's 15 serial devices, all virtually connected. And as I said a moment ago, you can have up to 7 WCBs all communicating - that's 35 different devices in a single network.

**Intelligent Command Routing** - This is where it gets really powerful. The WCB understands a simple command syntax. You tell it where to send commands - to a specific serial port, to all devices locally, or to another board wirelessly. It routes the message exactly where it needs to go, and you can even chain multiple commands together, but we'll talk more about chaining commands later.

### Unicast vs Broadcast

#### 1.3.1.4 Unicast Communication

Unicast means sending a message to one specific board. When you want to control a device on WCB2 from WCB1, you send a unicast message directly to WCB2. Only WCB2 receives and processes that command. This is perfect for targeted control - moving a specific servo, triggering a sound on a specific board, or sending data to one particular device. The syntax is simple: you just specify which board number you're targeting in your command.

#### 1.3.1.5 Broadcast (Input/Output)

Broadcast means sending a message to ALL boards simultaneously. When you broadcast a command, every WCB in your network receives it and processes it based on their individual configuration. This is powerful for synchronized actions - imagine all your servos moving at once, or all your sound boards playing synchronized audio. 

But broadcast goes beyond just sending commands to multiple boards. Each serial port can be configured for broadcast input or output filteting. If a serial port has broadcast INPUT enabled, any command that comes in on that port gets automatically rebroadcast to the other boards.  If it is disabled, that port is not allowed to send broadcasts into the network. If a serial port has broadcast OUTPUT enabled, any command received by that WCB - whether from another board or another serial port - gets forwarded out that port.

This means you can have devices that 'listen' or 'don't listen' to everything happening in your system, or devices that 'announce' their commands to everyone. We'll explore the power of broadcast filtering configurations throughout this video."


**Kyber RC Integration** - The WCB bridges your Kyber RC system with dual functionality. It transparently forwards the raw Maestro protocol connection wirelessly, so Kyber can control remote Maestros directly. It also routes standard serial commands from Kyber to trigger sequences across all your boards. Your RC transmitter becomes the control hub for both direct servo control and complex choreography. We'll explore this integration in depth later in the video.

**Stealth/Shadow/Penumbra Integration** - The WCB integrates with Stealth, Shadow, and Penumbra controllers by routing their serial commands. Unlike Kyber which uses raw Maestro protocol bridging, these systems can send standard serial commands - like Maestro script triggers - that get parsed and routed locally or wirelessly. One button press on your controller can trigger coordinated sequences across your entire multi-board system.

**No Coding Required** - Here's the best part: everything is controlled through simple text commands via serial connection. No need to recompile firmware. No need to write custom code for every change. Just type commands, test them, and when they work, store them. It's that simple."

---

### Unicast vs Broadcast

#### 1.3.1.4 Unicast Communication

Unicast means sending a message to one specific board. When you want to control a device on WCB2 from WCB1, you send a unicast message directly to WCB2. Only WCB2 receives and processes that command. This is perfect for targeted control - moving a specific servo, triggering a sound on a specific board, or sending data to one particular device. The syntax is simple: you just specify which board number you're targeting in your command.

#### 1.3.1.5 Broadcast (Input/Output)

Broadcast means sending a message to ALL boards simultaneously. When you broadcast a command, every WCB in your network receives it and processes it based on their individual configuration. This is powerful for synchronized actions - imagine all your servos moving at once, or all your sound boards playing synchronized audio. 

But broadcast goes beyond just sending commands to multiple boards. Each serial port can be configured for broadcast input or output filteting. If a serial port has broadcast INPUT enabled, any command that comes in on that port gets automatically rebroadcast to the other boards.  If it is disabled, that port is not allowed to send broadcasts into the network. If a serial port has broadcast OUTPUT enabled, any command received by that WCB - whether from another board or another serial port - gets forwarded out that port.

This means you can have devices that 'listen' or 'don't listen' to everything happening in your system, or devices that 'announce' their commands to everyone. We'll explore the power of broadcast filtering configurations throughout this video."

---

## 1.4 Hardware Versions

"Before we dive into the configuration chapters, I need to talk about hardware versions. The WCB firmware supports multiple hardware platforms, and they're all fully interoperable with each other. You can mix and match versions in the same network - they all speak the same language.

### 1.4.1 Version 1.0

Version 1.0 was the original platform, based on the LilyGo T7 V1.5 ESP32 development board. This is a commercially available ESP32 board that many people already own. It has a single green LED for status indication. If you have one of these boards, you can load the WCB firmware on it and start using it immediately. The pin mappings are built into the firmware - you just tell it you have a version 1.0 board during setup.

### 1.4.2 Versions 2.1, 2.3, and 2.4

These are custom-designed PCBs specifically made for the WCB project. They have integrated ESP32 modules, optimized pin layouts, and onboard RGB NeoPixel LEDs for visual status feedback. Version 2.1 was the first custom board and had an issue with the Rx on serial 5 tied to a bootstrap pin causing an issue at boot. Version 2.3 fixed that issue but had a short from GND to 5V.  Version 2.4 fixed that issue and was the current production version of the custom board. These boards are more compact than the LilyGo boards and have mounting holes for easy installation in your projects.  If you have either versino 2.1 or 2.3, reach out to me on Discord and I can walk you through the limitations and correction actions for those versions.  

### 1.4.3 Version 3.2

Version 3.2 is the DIY-friendly design. It's specifically designed so makers can build their own boards from scratch. The complete KiCad design files and Gerber files are available on the GitHub repository - anyone can download them and order boards from their favorite PCB fabrication service. I also offer bare PCBs to Astromech club members for those who want to purchase them from me. Version 3.2 includes all the features of the 2.x custom boards but with a layout that's easier for hand-assembly.

The key thing to remember is that all these versions run the same firmware and work together seamlessly. In my test setup for this video series, I'm actually using all three versions to demonstrate that interoperability. The commands, features, and functionality are identical - only the physical board layout and pin numbers differ, and the firmware handles those differences automatically once you tell it which version you have.

In the next chapter, I'll show you my complete test bed setup and explain how all these boards and devices connect together."

---

## Transition to Chapter 2

"Alright, now that you understand what the WCB is and the problems it solves, let's look at the complete system we'll be building throughout this series."

[FADE TO CHAPTER 2 TITLE CARD]