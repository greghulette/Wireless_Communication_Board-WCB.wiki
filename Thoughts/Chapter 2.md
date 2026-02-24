# Chapter 2: Test Bed Setup Explanation - Script

**Target Duration:** 4-6 minutes

---

## 2.0 Overview

This chapter walks through the complete test bed setup - the three-board system we'll be configuring throughout the entire video series. The goal is to show the physical layout, explain what's connected where, and preview what we'll accomplish with this system.

---

## 2.1 Introduction

"In Chapter 1, I explained what the WCB is and the problems it solves. Now I want to show you the complete test bed we'll be building throughout this series. This is a three-board system that demonstrates every feature of the WCB - wireless communication, multiple device types, RC integration, and complex choreography. By the end of this series, you'll know how to configure a system just like this, or adapt it for your specific project."

---

## 2.2 Physical Layout Overview

"Let me show you the complete setup. I have three WCB boards here, and I'm going to walk through each one, showing you what's connected and why.

[POINT TO DIAGRAM OR PHYSICAL SETUP] 

These three boards form a wireless mesh network. They can all talk to each other - WCB1 can send commands to WCB2 or WCB3, WCB2 can talk to WCB1 or WCB3, and so on. Any board can communicate with any other board. This is the power of ESP-NOW - true peer-to-peer mesh networking.

Now let's look at each board individually."

---

## 2.3 WCB1 - The Body Board

"WCB1 is located in the body of the droid and serves as the RC Input Hub. This is where the Kyber RC system connects, so this board acts as the entry point for all RC commands.

**Hardware Version:** This is a version 1.0 board.

**Connected Devices:**


**Serial Port 1: Maestro Servo Controller ID1** - This is a Pololu Maestro servo controller controlling body servos. It's connected at 115200 baud using the Pololu protocol. This baud rate is for Kyber version 2.0.  Previous version of Kyber used the baud rate of 57600.  The Kyber can send direct commands to this Maestro.

**Serial Port 2 & 3: Kyber RC System - Connected to both Maestro Port and Marcduino/Sound Port** - The Kyber is the bridge between my RC transmitter and the othe microcontrollers. It has two outputs that need to connect to the WCB: one goes to the Maestro for direct servo control using the Pololu protocol, and the other goes to the Marcduino port for triggering sounds and other functions. The WCB will bridge these Kyber connections wirelessly to other boards. 

**Serial Port 4: Control Board** - This is a generic demonstration board that we'll use to show broadcast filtering. It will help demonstrate how you can configure serial ports to listen/send or not listen/send  broadcast commands - a powerful feature for controlling which devices respond or send to system-wide commands.

**Serial Port 5: MP3 Trigger** - This is an audio playback board that plays sound effects. It's connected at 9600 baud to trigger audio tracks based on serial commands.

**Purpose of WCB1:** This board receives RC input from the Kyber, controls local devices like the Maestro ID1, MP3 Trigger, and Control Board, and broadcasts commands wirelessly to the other boards. When I press a button on my RC transmitter, Kyber sends commands - some go directly to the local Maestro, others get routed through the WCB to remote devices on WCB2 or WCB3."

---

## 2.4 WCB2 - The Dome Plate Board

"WCB2 is located in the dome plate.. This board focuses on servo control and the Uppity Spinner/Periscope mechanism.

**Hardware Version:** This is a version 2.4 board.

**Connected Devices:**

**Serial Port 1 & 2: Maestro Servo Controller ID2** - A Pololu Maestro controlling servos in the dome plate area, connected at 115200 baud. This Maestro responds to commands sent from Kyber.  This Maestro has 2 connections to WCB2.  One is for serial communications, the other is the output of it's Channel 1 servo connection.  

**Serial Port 3: Servo** - Directly connected servos controlled through the Maestro2.

**Serial Port 4: Uppity Spinner/Periscope** - This mechanism controls the periscope lifter. It's connected via serial at 9600 baud for control.

**Serial Port 5: Servo Controller** - This is a custom PCB I designed for my R2 droid. It controls additional servos in the dome plate area, connected at 9600 baud.  It's just another board that I'm using for this demo.  



**Purpose of WCB2:** This board sits in the dome plate and handles the mechanisms between the body and dome. It receives wireless commands from WCB1 and controls the periscope, servos, and other dome plate functions. WCB2 can also send commands to WCB1 or WCB3 if needed."

---

## 2.5 WCB3 - The Dome Board

"WCB3 is located in the dome itself. This handles the connection to the mock/clone Marcduino board, direct servo connection and an addtional Maestro controller.  I say mock Marcduino because I don't actually have a Marcduino board and this is only demonstrating the MP3 trigger connection to demonstrate the ability to allow a MP3 Trigger on a remote port.  

**Hardware Version:** This is a version 3.2 board.

**Connected Devices:**

**Serial Port 1: Maestro Servo Controller ID3** - The third Maestro in our system, controlling dome servos including dome rotation. Connected at 57600 baud. This Maestro has the ID of 3.  Typically you can't have 3 Maestros in a Kyber system, but with the WCB's you can expand that up to 7, with the limitation that any boards past 2 are not capable of running servo passthrough.  You are limited to triggering sequences.  


**Serial Port 2 & 3 :Marcduino Clode/Demo and MP3 Trigger Source** - This is a Marcduino board, which is an Arduino-based controller popular in the droid building community. It controls the MP3 triggering. Connected at 9600 baud.

**Serial Port 5: Servo** - Directly connected servos for dome functions, controlled through Maestro ID3.

**Purpose of WCB3:** This board controls all dome functions. It controls the Marcduino for sounds, Maestro, and direct servo connections. Everything in the dome can be coordinated with the body movements on WCB1 and dome plate mechanisms on WCB2."

---

## 2.6 Network Architecture

"Now let's talk about how these three boards communicate.

**Wireless Mesh Network:** All three boards are on the same ESP-NOW network. They're configured with matching MAC addresses and passwords. This creates a private network where only these three boards can communicate.

**Unicast Communication:** I can send a command from WCB1 directly to WCB2, and only WCB2 will receive it. Or from WCB1 to WCB3, or from WCB2 to WCB3. Any board to any other board.

**Broadcast Communication:** I can also broadcast a command from any board, and all three boards receive it simultaneously. This is perfect for synchronized actions - all servos moving together, all boards responding to the same trigger.

**Serial Bridging:** WCB1 has Kyber configured as local, and WCB3 is configured as remote. This means the Kyber connection on WCB1 is bridged wirelessly to WCB3. The Maestro on WCB3 can be controlled directly from the Kyber on WCB1, even though they're on different boards with no physical connection between them.

**Command Routing:** Each board can route commands to its local serial ports, to other boards wirelessly, or both. We can chain commands together to create complex sequences."

---

## 2.7 What We'll Demonstrate

"With this three-board setup, we can demonstrate every feature of the WCB:

**Wireless Communication:** Commands flowing between boards with low latency.

**Multiple Device Types:** Maestro servo controllers, MP3 Trigger, Marcduino CLone, Kyber RC, and control boards - all different devices with different protocols, all working together.

**RC Integration:** Control everything from an RC transmitter through the Kyber system.

**Synchronized Actions:** One command triggering actions across multiple boards - sound on WCB1, servos on WCB2, LEDs on WCB3, all at once.

**Command Storage:** Storing complex sequences and recalling them with simple keywords.

**Timer Sequences:** Creating choreographed movements with precise timing between actions.

**Broadcast Filtering:** Configuring which devices listen to broadcasts and which don't.

**Local vs Remote Control:** Direct control of local devices and wireless control of remote devices.

This test bed represents a real-world droid control system. Everything you learn here applies directly to your own projects."

---

## 2.8 Power and Wiring Notes

"A quick note on power and wiring:

**Power:** Each WCB is powered via USB during this demonstration. In a real droid installation, you'd power them from your main battery system through 5V regulators. The WCB needs clean, stable 5V power.

**Serial Connections:** All the serial connections are standard TX/RX wiring. The TX pin from one device connects to the RX pin on the WCB, and vice versa. Make sure you also connect ground between devices.

**Baud Rates:** Each serial port is independently configurable. In this setup, most devices are at 9600 baud -  MP3 Trigger, the Marcduino, the Uppity Spinner, and the custom servo controller. This is convenient but not required - each port can have its own baud rate. We'll configure all of this in the next chapters.

**Cable Management:** In this demonstration setup, I have everything spread out so you can see it clearly. In a real installation, you'd route cables neatly and secure the WCB boards in your droid. The custom PCB versions have mounting holes for easy installation."

---

## 2.9 Starting State

"For this video series, we're starting from scratch. We will download the code from GitHub, and upload the code to the WCBs.   We'll go through the complete configuration process step by step:

- Setting hardware versions
- Assigning board numbers
- Configuring MAC addresses and passwords
- Setting up serial ports and baud rates
- Configuring broadcast settings
- Setting up Kyber integration
- Creating and storing command sequences
- Testing everything together

By the end, you'll have seen every configuration step and understand exactly how to set up your own system."

---

## 2.10 Hardware Versions in This Setup

"As I mentioned in Chapter 1, I'm using different hardware versions to show that they're fully interoperable:

**WCB1:** Version 1.0 
**WCB2:** Version 2.4 
**WCB3:** Version 3.2

They all run the same firmware, they all communicate perfectly, and the only difference is the physical board layout. This proves you can mix and match versions in your own projects."

---

## 2.11 Chapter Wrap-Up

"So that's the complete test bed. Three WCB boards, multiple device types, wireless communication, RC integration - everything you need for a sophisticated droid control system.

In the next chapter, we'll start the configuration process. We'll begin with the absolute basics - download the code and uploadint it to the WCBs, setting the hardware version, assigning board numbers, and getting the boards talking to each other wirelessly. We'll take it step by step, and by the end of this series, you'll have a fully functional system just like this one.

Let's get started with the configuration."

---

## Transition to Chapter 3

[FADE TO CHAPTER 3 TITLE CARD: "Initial Configuration"]

---

## Notes for Recording

**Things to Point Out Physically:**
- Each WCB board (have them labeled WCB1, WCB2, WCB3)
- Each connected device (label if possible)
- Serial connections (maybe close-up shots)
- Power connections
- The Kyber RC system and transmitter

**Visual Aids to Prepare:**
- System diagram showing all three boards and connections
- Color-coded diagram (WCB1=blue, WCB2=green, WCB3=orange)
- Wireless link indicators
- Serial connection indicators

**Information Still Needed from You:**
- Exact hardware versions for each board (1.0, 2.1, 2.3, 2.4, or 3.2)
- What is the "Control Board" on WCB1? (Function and purpose)
- What is the "Servo Controller" on WCB2? (Make/model)
- Baud rates for each device
- Are the "direct servo connections" through Maestros or separate?
- Any other devices I missed in the diagram?

**Timing Breakdown:**
- 2.1 Introduction: 30 seconds
- 2.2 Layout Overview: 30 seconds  
- 2.3 WCB1: 1 minute
- 2.4 WCB2: 45 seconds
- 2.5 WCB3: 45 seconds
- 2.6 Network Architecture: 1 minute
- 2.7 What We'll Demonstrate: 45 seconds
- 2.8 Power/Wiring: 30 seconds
- 2.9 Starting State: 30 seconds
- 2.10 Hardware Versions: 15 seconds
- 2.11 Wrap-Up: 30 seconds

**Total: ~6.5 minutes** (can be tightened to 5-6 minutes by condensing device descriptions)