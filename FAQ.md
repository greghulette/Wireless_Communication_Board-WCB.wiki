# FAQ

Frequently asked questions about the WCB system.

---

## General Questions

### What is a WCB?

The Wireless Communication Board (WCB) is an ESP32-based device that routes serial commands between microcontrollers using both wired serial connections and wireless ESP-NOW protocol.

### Do I need a WCB?

**Yes, if you want to:**
- Control dome electronics wirelessly (no slip ring needed)
- Route commands between multiple microcontrollers
- Simplify wiring in complex droid builds
- Use Kyber with multiple Maestros

**No, if you:**
- Have a simple single-controller build
- Already have I2C or other networking working well
- Don't need wireless communication

### How many WCBs do I need?

**Minimum:** 2 (one for dome, one for body)
**Common:** 2-3 (add dome plate if needed)
**Maximum:** 8

### Can I mix different hardware versions?

Yes! All versions are 100% interoperable. You can mix V1.0, V2.1, V2.3, V2.4, and V3.2 in the same network.

---

## Setup Questions

### How do I know which hardware version I have?

**Version 1.0:** LilyGo T7 module on PCB
**Version 2.1-2.4:** Integrated ESP32-PICO-MINI-02
**Version 3.1:** Uses external ESP32-S3-DevKit-1C

Check your board physically or check documentation.

### What happens if I don't set the hardware version?

**Nothing works.** Pin assignments will be wrong and serial ports won't function. Always run `?HW21` (for your version) first.

### Do all WCBs need the same settings?

**Must match:**
- WCB Quantity (`?WCBQ`)
- MAC Octets (`?M2`, `?M3`)
- ESP-NOW Password (`?EPASS`)

**Must be unique:**
- WCB Number (`?WCB1`, `?WCB2`, etc.)

**Can be different:**
- Hardware version (`?HW`)
- Baud rates
- Broadcast settings
- Stored commands

### Can I change settings after initial setup?

Yes! All settings can be changed anytime using the `?` commands. Reboot after making changes.

---

## Communication Questions

### What's the difference between `;W` and `;S` commands?

- `;W2` = Send to WCB2 (wirelessly via ESP-NOW)
- `;S1` = Send to Serial1 (locally on this WCB)
- `;W2;S1` = Send to WCB2's Serial1 (remote serial)

### When do I use broadcasts vs direct commands?

**Broadcasts (no prefix):**
- Same command to all devices
- Panel sequences all droids respond to
- Sound effects

**Direct (`;W2;S1`):**
- Specific device only
- Different commands to different locations
- Prevents command spam

### How do I know if a command was received?

**Enable debug mode:**
```
?DON
```
Watch serial monitor for confirmation messages.

### What's the maximum command length?

- Individual command: ~200 characters
- Stored command: 200 characters
- ESP-NOW packet: 250 bytes

---

## Range and Performance

### What's the ESP-NOW range?

**Typical:** 50-100 feet line of sight
**Best case:** 200+ feet outdoor
**Worst case:** 20-30 feet through metal

**Factors affecting range:**
- Metal enclosures reduce range
- WiFi interference
- Wall/obstacles
- Antenna orientation

### Can ESP-NOW interfere with WiFi?

No. ESP-NOW uses 2.4GHz WiFi frequencies but:
- Doesn't require router
- Low interference even at conventions
- More reliable than standard WiFi in crowds

### How fast is ESP-NOW?

- Latency: <10ms typical
- Throughput: ~250 packets/second
- Fast enough for real-time control

### Can I use WCBs without ESP-NOW (serial only)?

Yes, but you lose:
- Wireless communication between WCBs
- Maestro control commands
- Kyber support

Serial-to-serial routing still works.

---

## Power Questions

### What voltage does the WCB need?

**5V only.** Do not exceed 5.5V.

### Can I power it from USB?

Yes, USB provides 5V. Good for:
- Programming
- Testing single WCB
- Low-power applications

May not provide enough current for multiple WCBs.

### How much current does a WCB draw?

- Idle: ~100 mA
- Active: ~200 mA
- Peak: ~300 mA

Recommend 500mA minimum power supply per WCB.

### Can I power devices from the WCB?

**Version 1.0:** Yes, from 5V pins on serial headers

**Version 2.x+:** Only if WCB powered from terminal block (not USB)

**Caution:** Don't exceed WCB power supply capacity.

---

## Compatibility Questions

### Does WCB work with Stealth Controller?

Yes! See [Stealth Integration](Stealth-Integration) guide.

### Does WCB work with Marcduino?

Yes! Connect Marcduino to any serial port and send commands normally.

### Does WCB work with Shadow MD?

Yes! Same as Marcduino - any serial port works.

### Does WCB work with Kyber?

Yes! See [Kyber Support](Kyber-Support) for setup.

### Does WCB work with Maestro?

Yes! Two modes:
- Serial commands (any port)
- Kyber integration (Serial1 + Serial2)

### Can I use I2C devices with WCB?

No. WCB is serial-only. Convert I2C to serial using another microcontroller if needed.

---

## Troubleshooting Questions

### My WCB won't boot - what do I check?

1. Verify 5V power present
2. Check polarity (+ and -)
3. Try USB power
4. Check for shorts
5. Verify hardware version set

See [Troubleshooting](Troubleshooting) for details.

### Commands work intermittently - why?

**Common causes:**
- Weak power supply (voltage drops under load)
- ESP-NOW interference
- Loose connections
- Wrong baud rate

Add capacitor at power input and verify stable 5V.

### How do I reset WCB to factory defaults?

```
?WCB_ERASE
```

See [Factory Reset](Factory-Reset) for full procedure.

### Debug mode shows garbled text - why?

Baud rate mismatch. Set serial monitor to 115200 baud.

---

## Advanced Questions

### Can I modify the firmware?

Yes! Firmware is open source. See code on GitHub.

### Can I add more serial ports?

Hardware serial ports are limited by ESP32 (2 hardware UART).
Software serial can be added but:
- Requires code modification
- May affect performance
- Not officially supported

### Can I change the command delimiter?

Yes:
```
?D*    // Change to *
?D&    // Change to &
```

Default is `^`.

### Can I change the command character?

Yes:
```
?CC;    // Change command character to ;
?LF?    // Change local function to ?
```

### How do I backup my WCB configuration?

No automatic backup. Document your settings:
```
?CONFIG    // Shows all settings
```

Save the output, then restore manually if needed.

### Can WCBs work in multiple separate networks?

Yes! Use different MAC octets and passwords for each network:
```
Network 1: ?M211, ?M322, ?EPASSmydroid
Network 2: ?M244, ?M355, ?EPASShisdroid
```

Networks won't interfere with each other.  WCBs can not communicate between networks.

---

## Ordering and Support

### Where can I buy WCBs?

See [Astromech.net Forums](https://astromech.net/forums/showthread.php?44271) for ordering information.

### What comes with a WCB?

- WCB board (programmed and tested)
- Pre-configured settings
- Basic documentation

You need to provide:
- 5V power supply
- Serial cables
- Devices to connect

### Is there a warranty?

Contact seller for warranty information.

### Where can I get help?

1. Check this documentation
2. Post on Astromech.net forums
3. Enable debug mode and share output
4. Include hardware version and what you've tried

---

## Related Topics
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
- [Debug Mode](Debug-Mode)

---

**Navigation:** [← Debug Mode](Debug-Mode) | [Home](Home) | [Factory Reset →](Factory-Reset)