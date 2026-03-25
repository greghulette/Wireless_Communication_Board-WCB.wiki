# WCBClient Library — Third-Party Integration Guide

The WCBClient library lets any ESP32-based device join a WCB ESP-NOW network as a full peer. It can send commands to individual WCBs or broadcast to all of them, receive commands back from the network, and forward Pololu Maestro servo packets wirelessly using the companion WCBStream class.

---

## Table of Contents

- [Installation](#installation)
- [Dependencies](#dependencies)
- [Network Credentials](#network-credentials)
- [Device ID Assignment](#device-id-assignment)
- [Basic Setup](#basic-setup)
- [Sending Commands](#sending-commands)
- [Receiving Commands](#receiving-commands)
- [Board Online / Offline Status](#board-online--offline-status)
- [Maestro Servo Control (WCBStream)](#maestro-servo-control-wcbstream)
- [Checksum Setting](#checksum-setting)
- [Full Examples](#full-examples)

---

## Installation

The library is included in the WCB repository as a zip file:

```
Library/WCBClient.zip
```

Install it in the Arduino IDE:

1. Open **Sketch → Include Library → Add .ZIP Library...**
2. Select `WCBClient.zip`
3. The library is now available as `WCBClient` in the library manager

The library requires an ESP32 board target. It does not work on AVR, SAMD, or other architectures.

---

## Dependencies

**WCBClient itself has no external dependencies** — it uses only built-in ESP32 Arduino libraries (`WiFi.h`, `esp_now.h`).

**If you are using WCBStream for Maestro control**, you also need the Pololu Maestro library:

- Library: **PololuMaestro** by Pololu
- Install via **Sketch → Include Library → Manage Libraries...**, search for `PololuMaestro`
- Provides the `MiniMaestro` and `MicroMaestro` classes that WCBStream works with

---

## Network Credentials

Your device needs four values to join the WCB network. All of them must match the settings on every WCB in the system exactly. You can find them by sending `?config` to any WCB over serial, or reading them from the WCB Config Tool wizard.

| Parameter | What it is | How to find it |
|-----------|-----------|----------------|
| `mac_oct2` | 2nd octet of the shared WCB MAC scheme | `?config` → MAC section |
| `mac_oct3` | 3rd octet of the shared WCB MAC scheme | `?config` → MAC section |
| `password` | ESP-NOW network password | `?config` → Password section |
| `wcb_quantity` | Total WCBs in the system | `?config` → WCB count |

**Example:**
```cpp
const uint8_t MAC_OCT2     = 0x5C;
const uint8_t MAC_OCT3     = 0x57;
const char*   PASSWORD     = "MyNetworkPassword";
const uint8_t WCB_QUANTITY = 3;
```

---

## Device ID Assignment

Your device needs a unique ID on the network. This ID determines the MAC address the library sets on the ESP32's WiFi interface — WCBs derive every peer's MAC from the shared octets and ID, so your device must use the expected scheme to be recognised.

**Option A — Regular ID (1–WCB_QUANTITY):**
Use any number from 1 up to `WCB_QUANTITY`. This ID must not already be used by a real WCB. The ID also means WCBs will already have your MAC pre-registered when they boot, since they register all IDs up to `wcb_quantity` automatically.

```cpp
const uint8_t DEVICE_ID = 3;  // Only valid if your system has fewer than 3 real WCBs,
                                // or one of those slots is reserved for this device
```

**Option B — Special slot (ID 20):**
ID 20 is an out-of-band slot for third-party devices that should not consume a WCB slot. It requires `specialPeerEnabled = true` on the WCBs (this is the default). Your device still gets a proper MAC and full network participation — it just sits outside the normal WCB numbering.

```cpp
const uint8_t DEVICE_ID = 20;  // Recommended for custom devices
```

---

## Basic Setup

Declare a `WCBClient` at global scope, then call `begin()` once from `setup()` and `update()` every iteration of `loop()`.

```cpp
#include <WCBClient.h>

const uint8_t MAC_OCT2     = 0x5C;
const uint8_t MAC_OCT3     = 0x57;
const char*   PASSWORD     = "MyNetworkPassword";
const uint8_t WCB_QUANTITY = 3;
const uint8_t DEVICE_ID    = 20;

WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID);

void setup() {
    Serial.begin(115200);
    wcb.begin();
}

void loop() {
    wcb.update();   // Must be called every loop — drives heartbeats and offline detection
}
```

`begin()` sets the ESP32's WiFi MAC to the WCB network scheme, initialises ESP-NOW, registers all WCB peers, and arms the heartbeat timer. It prints status to Serial. If it returns `false`, check the Serial output for the error.

`update()` must run every loop iteration without blocking. It sends heartbeat broadcasts on a 10-second interval so other WCBs know this device is still alive, and it checks whether any WCB has stopped sending heartbeats (offline detection). If `loop()` blocks — long `delay()` calls, slow I/O — heartbeats will be missed and the network will mark this device as offline.

---

## Sending Commands

### Unicast — one WCB

```cpp
wcb.send(1, ":PP100");          // Send :PP100 to WCB1
wcb.send(2, ";M11");            // Send ;M11 to WCB2
```

`send()` returns `true` if ESP-NOW accepted the packet. `true` does not guarantee delivery — use `isOnline()` first if you need to confirm the target is reachable.

### Broadcast — all WCBs simultaneously

```cpp
wcb.broadcast(":PP100");        // Every WCB on the network receives :PP100
```

A broadcast sends one packet to the shared network broadcast MAC. All WCBs receive and process it in the same way they would a normal broadcast command from any other WCB.

### Checking before sending

```cpp
if (wcb.isOnline(1)) {
    wcb.send(1, "critical_command");
} else {
    Serial.println("WCB1 is offline — skipping");
}
```

---

## Receiving Commands

Register a callback and the library will call it automatically whenever a command arrives addressed to your device or broadcast to all devices.

```cpp
void onCommandReceived(uint8_t senderID, const char* command) {
    Serial.printf("Command from WCB%d: %s\n", senderID, command);

    // Act on the command
    if (strcmp(command, "TRIGGER") == 0) {
        // do something
    }
}
```

Pass the callback in the constructor:

```cpp
WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID,
               onCommandReceived);
```

Or register it after construction:

```cpp
void setup() {
    wcb.begin();
    wcb.onCommand(onCommandReceived);
}
```

The `command` string is already stripped of the checksum suffix — you receive the clean command exactly as the sender wrote it.

If your device only sends and never needs to receive, omit the callback entirely. The library handles the receive path regardless; you just won't be notified.

---

## Board Online / Offline Status

The library tracks each WCB's heartbeat and considers it offline if heartbeats stop arriving within the expected window (3 missed × 10-second interval = 30 seconds by default, matching WCB firmware defaults).

### Poll status at any time

```cpp
if (wcb.isOnline(2)) {
    // WCB2 is alive
}
```

### React to transitions with a callback

```cpp
void onStatusChanged(uint8_t wcbID, bool online) {
    if (online) {
        Serial.printf("WCB%d came online\n", wcbID);
    } else {
        Serial.printf("WCB%d went offline\n", wcbID);
    }
}

WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID,
               nullptr, onStatusChanged);
```

Or register it after construction:

```cpp
wcb.onStatusChange(onStatusChanged);
```

---

## Maestro Servo Control (WCBStream)

WCBStream lets you use the Pololu Maestro library exactly as normal — calling `maestro.setTarget()`, `maestro.runScript()`, etc. — but instead of writing bytes to a serial port, the bytes travel wirelessly over ESP-NOW to a WCB that then forwards them to the physical Maestro controller.

### How it works

1. You create a `WCBStream` targeting a specific WCB and serial port number.
2. You pass the `WCBStream` to the Pololu `MiniMaestro` or `MicroMaestro` constructor instead of a `Serial` object.
3. The Pololu library writes binary Pololu protocol bytes to `WCBStream` exactly as it would to a UART.
4. `wcb.update()` detects the 2 ms inter-frame gap after each command burst and calls `sendRaw()` to forward the buffered bytes wirelessly.
5. The receiving WCB writes those raw bytes directly to its serial port, and the Maestro executes the command.

### WCB-side requirement

The WCB that physically has the Maestro wired to it must have `?KYBER,REMOTE` configured so its serial port forwards raw incoming bytes directly to the Maestro without interpreting them as text commands.

Set this on the receiving WCB:
```
?KYBER,REMOTE
```

Verify with `?config` — the Maestro serial port should show as reserved.

### Required library

`#include <PololuMaestro.h>` — install via Library Manager (search `PololuMaestro`).

### Minimal example — one Maestro

```cpp
#include <WCBClient.h>
#include <WCBStream.h>
#include <PololuMaestro.h>

const uint8_t MAC_OCT2     = 0x5C;
const uint8_t MAC_OCT3     = 0x57;
const char*   PASSWORD     = "MyNetworkPassword";
const uint8_t WCB_QUANTITY = 3;
const uint8_t DEVICE_ID    = 20;

// WCBClient manages the ESP-NOW network connection
WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID);

// WCBStream intercepts Pololu library writes and forwards them to WCB2, Serial port 1.
// The Maestro controller must be physically wired to WCB2's S1 TX pin.
// stream1 / maestro1 — names match device number 1 set in Maestro Control Center.
WCBStream stream1(wcb, /*target_wcb=*/2, /*target_port=*/1);

// Pass WCBStream to the Pololu library instead of a serial port.
// The device number must match the Device Number in Maestro Control Center (Serial Settings tab).
// This enables the Pololu protocol (0xAA start byte + device number).
// Use Maestro::deviceNumberDefault (255) for compact protocol if you only have one Maestro.
MiniMaestro maestro1(stream1, Maestro::noResetPin, /*device_number=*/1);

void setup() {
    Serial.begin(115200);
    wcb.begin();
}

void loop() {
    wcb.update();   // Drives heartbeats AND flushes the WCBStream automatically

    // Move servo 0 to centre position (6000 = 1500µs in quarter-microseconds)
    maestro1.setTarget(0, 6000);
}
```

### Multiple Maestros

Up to 4 `WCBStream` instances are supported simultaneously. Each targets a different WCB + port combination. They self-register with `wcb` during construction — `wcb.update()` flushes all of them without any extra calls.

```cpp
WCBClient wcb(MAC_OCT2, MAC_OCT3, PASSWORD, WCB_QUANTITY, DEVICE_ID);

// Maestro 1 on WCB2 Serial1
WCBStream stream1(wcb, 2, 1);
MiniMaestro maestro1(stream1, Maestro::noResetPin, 1);

// Maestro 2 on WCB2 Serial2
WCBStream stream2(wcb, 2, 2);
MiniMaestro maestro2(stream2, Maestro::noResetPin, 2);

// Maestro 3 on WCB3 Serial1
WCBStream stream3(wcb, 3, 1);
MiniMaestro maestro3(stream3, Maestro::noResetPin, 3);

void setup() {
    Serial.begin(115200);
    wcb.begin();
}

void loop() {
    wcb.update();   // Flushes all three streams automatically

    maestro1.setTarget(0, 6000);
    maestro2.setTarget(0, 6000);
    maestro3.setTarget(0, 6000);
}
```

### Maestro device number

The device number in `MiniMaestro`'s constructor corresponds to the **Device Number** setting in Maestro Control Center under the **Serial Settings** tab. It enables the Pololu protocol so each packet includes the `0xAA` start byte and device address.

- If you have **one Maestro** and are not using device addressing, use `Maestro::deviceNumberDefault` (255) for compact protocol.
- If you have **multiple Maestros** or your show control software addresses them by number, set it to the number configured in Maestro Control Center (typically 1, 2, 3...).

```cpp
// Compact protocol — one Maestro, no device addressing
MiniMaestro maestro(stream, Maestro::noResetPin, Maestro::deviceNumberDefault);

// Pololu protocol — device number 1
MiniMaestro maestro(stream, Maestro::noResetPin, 1);
```

### Pololu library methods

The Pololu library works identically over WCBStream as it does over a physical serial port. The most commonly used methods:

```cpp
// Set servo channel 0 to 1500µs centre (6000 quarter-microseconds)
maestro.setTarget(0, 6000);

// Set servo speed (lower = slower, 0 = unlimited)
maestro.setSpeed(0, 40);

// Set servo acceleration (lower = smoother, 0 = unlimited)
maestro.setAcceleration(0, 10);

// Run a script subroutine stored on the Maestro (subroutine number 5)
maestro.runScriptSubroutine(5);

// Stop the currently running script
maestro.stopScript();
```

Quarter-microsecond values for common positions:

| µs | Quarter-µs | Position |
|----|-----------|----------|
| 1000 | 4000 | Full left / min |
| 1500 | 6000 | Centre |
| 2000 | 8000 | Full right / max |

---

## Checksum Setting

The WCBClient library appends a CRC32 checksum to every outgoing command and verifies checksums on incoming commands. **This must match the `?ETM,CHKSM` setting on all WCBs in the network.**

The default on both the library and WCB firmware is **ON**. You only need to change this if your WCB network has checksums disabled.

```cpp
wcb.setChecksum(false);   // Disable — only if ?ETM,CHKSM,OFF on all WCBs
wcb.setChecksum(true);    // Enable (default — matches WCB factory default)
```

When enabled, the checksum suffix is automatically appended to outgoing commands and stripped from received commands before they reach your callback. You never see or handle the suffix.

When enabled, the usable command length is reduced from 200 to approximately 188 characters.

---

## Full Examples

Three complete example sketches are included with the library:

### BasicUsage.ino

Joins the network, broadcasts a command every 5 seconds, sends a unicast every 5 seconds, and prints received commands. No Maestro or serial wiring required — everything is wireless.

Good starting point for verifying your network credentials and ESP-NOW connectivity before adding Maestro control.

### MaestroForward.ino

Demonstrates WCBStream with two Maestros on different WCB+port targets. The Pololu library controls both Maestros through WCBStream — no serial wires from this ESP32 to any Maestro. Includes an optional command callback.

### CombinedUsage.ino

Both text command sending/receiving AND Maestro control running simultaneously. Shows how to use `isOnline()` before sending critical unicast commands, how to register callbacks either in the constructor or after `begin()`, and how multiple WCBStream instances self-flush through a single `wcb.update()` call.

---

## Quick Reference

```cpp
// Include
#include <WCBClient.h>
#include <WCBStream.h>       // Only needed for Maestro control
#include <PololuMaestro.h>   // Only needed for Maestro control

// Construct
WCBClient wcb(mac_oct2, mac_oct3, password, wcb_quantity, device_id);
WCBClient wcb(mac_oct2, mac_oct3, password, wcb_quantity, device_id,
               commandCb, statusCb);   // With optional callbacks

// Setup / loop
wcb.begin();     // Call once from setup()
wcb.update();    // Call every loop() iteration

// Send
wcb.send(target_wcb, "command");     // Unicast to one WCB
wcb.broadcast("command");            // All WCBs simultaneously
wcb.isOnline(wcb_number);           // true if that WCB is sending heartbeats

// Receive
wcb.onCommand(callback);             // void fn(uint8_t senderID, const char* command)
wcb.onStatusChange(callback);        // void fn(uint8_t wcbID, bool online)

// Maestro via WCBStream
WCBStream stream(wcb, target_wcb, target_port);
MiniMaestro maestro(stream, Maestro::noResetPin, device_number);
maestro.setTarget(channel, position);   // Works exactly as wired serial

// Checksum (must match ?ETM,CHKSM on WCBs)
wcb.setChecksum(true);    // Default — matches WCB factory default
wcb.setChecksum(false);   // Only if WCBs have CHKSM OFF
```
