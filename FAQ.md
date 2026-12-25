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
- Play audio from a SparkFun MP3 Trigger without extra controller code

**No, if you:**
- Have a simple single-controller build
- Already have I2C or other networking working well
- Don't need wireless communication

### How many WCBs do I need?

**Minimum:** 2 (one for dome, one for body)
**Common:** 2-3 (add dome plate if needed)
**Maximum:** 20

### Can I mix different hardware versions?

Yes! All versions are 100% interoperable. You can mix V1.0, V2.1, V2.3, V2.4, V3.1, and V3.2 in the same network.

---

## Setup Questions

### How do I know which hardware version I have?

**Version 1.0:** LilyGo T7 module on PCB
**Version 2.1-2.4:** Integrated ESP32-PICO-MINI-02
**Version 3.1/3.2:** Uses external ESP32-S3-DevKit-1C

Check your board physically or refer to the [Hardware Versions](Hardware-Versions) page.

### What happens if I don't set the hardware version?

**Nothing works.** Pin assignments will be wrong and serial ports won't function. Always run `?HW,xx` (for your version) first. Example: `?HW,24`

### Do all WCBs need the same settings?

**Must match:**
- WCB Quantity (`?WCBQ,x`)
- MAC Octets (`?MAC,2,xx` and `?MAC,3,xx`)
- ESP-NOW Password (`?EPASS,password`)
- Mesh channel (`?WCBCH,x`, default 1)
- WiFi region (`?REGION,cc`, default `01`) — it decides whether channels 12–13 exist
- Channel sync on or off (`?CHSYNC`, default on)

**Must be unique:**
- WCB Number (`?WCB,1`, `?WCB,2`, etc.)

**Can be different:**
- Hardware version (`?HW,x`)
- Baud rates
- Broadcast settings
- Stored commands

### Can I change settings after initial setup?

Yes! All settings can be changed anytime using the `?` commands. Reboot after making changes.

### Can the Config Tool load a board with hundreds or thousands of sequences?

Yes — whatever the board can store, over USB or through a relay, however many sequences that is. Reading a full sequence store takes up to about 20 seconds over USB, or about 30 through a relay; nearly 3,000 short sequences then fill the table in well under a second. Use the current Config Tool (Intellex users: **Update tools**). Through a relay, a very full store also needs the board on 7.1 — see [Management Relay → Large configs come in parts](Management-Relay#large-configs-come-in-parts).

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
- Sound effects that should play everywhere

**Direct (`;W2;S1`):**
- Specific device only
- Different commands to different locations
- Prevents command spam to unintended devices

### How do I know if a command was received?

**Enable debug mode:**
```
?DEBUG,ON
```
Watch serial monitor for confirmation messages. See [Debug Mode](Debug-Mode) for details.

### What's the maximum command length?

- Individual command: ~200 characters
- Stored command value: 3,999 characters on every board, and 32 KB of stored commands in all (firmware 7.0; 6.2.1 and earlier: about 2,000) — 120 KB and up to 1,000 sequences on a board with 8 MB of flash ([the 8 MB store](Stored-Commands#the-8-mb-store), 7.2.1+). A classic ESP32 (HW 1.0 / 2.x) on firmware before 7.1 can run out of memory saving more than about 2,400 characters
- ESP-NOW packet: ~250 bytes (187 characters of command when checksum enabled)
- One line typed or sent to a board: 32,768 characters on USB, 4,096 on S1–S5 — from 7.0 a longer line is dropped whole rather than cut short

---

## Range and Performance

### What's the ESP-NOW range?

**Typical:** 50-100 feet line of sight
**Best case:** 200+ feet outdoor
**Worst case:** 20-30 feet through metal

**Factors affecting range:**
- Metal enclosures reduce range significantly
- WiFi interference
- Walls and obstacles
- Antenna orientation

### Can ESP-NOW interfere with WiFi?

No. ESP-NOW uses 2.4GHz WiFi frequencies but:
- Doesn't require a router
- Low interference even at conventions
- More reliable than standard WiFi in crowds

### Can a WCB use WiFi?

Yes, from firmware 7.0 — and only if you turn it on. A WCB can host its own access point or join an existing network, then offers a command console at `ws://<board>/ws`, so a phone or laptop can reach the whole mesh without a USB cable. WiFi shares the radio with ESP-NOW and always runs on the mesh channel. A board that joins a network needs an access token (`?WIFI,TOKEN,<token>`), the console's login. See [WiFi](WiFi).

### What happens if the network a board joins is on another channel?

With [channel sync](Channel-Sync) on (the default), the board moves the whole mesh to that channel and joins. Boards on firmware without channel sync stay behind, so update them all.

### Can I use channels 12 and 13?

Yes, with a WiFi region that allows them — `?REGION,<cc>` on every board and client device, applied at the next boot. Whether they're legal is your call: they are in Europe and most of the world, but WiFi devices in the US are limited to 1–11. See [Channel Sync → Region](Channel-Sync#region-channels-12-and-13).

### How fast is ESP-NOW?

- Latency: <10ms typical
- Throughput: ~250 packets/second
- Fast enough for real-time control

### Can I use WCBs without ESP-NOW (serial only)?

Yes, but you lose:
- Wireless communication between WCBs
- Maestro routing and control commands
- Kyber remote support

Serial-to-serial routing still works locally.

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

**Version 2.x+:** Only if WCB is powered from the terminal block (not USB)

**Caution:** Don't exceed your power supply capacity.

---

## Compatibility Questions

### Does WCB work with Stealth Controller?

Yes! See [Stealth Integration](Stealth-Integration) guide.

### Does WCB work with Marcduino?

Yes! Connect Marcduino to any serial port and send commands normally.

### Does WCB work with Shadow MD?

Yes! Same as Marcduino — any serial port works.

### Does WCB work with Kyber?

Yes! See [Kyber Support](Kyber-Support) for setup.

### Does WCB work with Pololu Maestro?

Yes! Two modes:
- **Direct control** via `?MAESTRO` + `;M` commands — any port
- **Kyber integration** — routes Kyber's Maestro port to one or more Maestros

### Does WCB work with SparkFun MP3 Trigger?

Yes! The WCB has native MP3 Trigger support. Configure with `?MP3,S<port>:<baud>:V<vol>` and control with `;A,PLAY,n` commands. See [MP3 Trigger](MP3-Trigger) for full details.

### Can I use I2C devices with WCB?

No. WCB is serial-only. Convert I2C to serial using another microcontroller if needed.

---

## Troubleshooting Questions

### My WCB won't boot — what do I check?

1. Verify 5V power present
2. Check polarity (+ and -)
3. Try USB power
4. Check for shorts
5. Verify hardware version is set: `?HW,xx`

See [Troubleshooting](Troubleshooting) for details.

### Commands work intermittently — why?

**Common causes:**
- Weak power supply (voltage drops under load)
- ESP-NOW interference
- Loose connections
- Wrong baud rate

Add a capacitor at the power input and verify stable 5V.

### How do I reset WCB to factory defaults?

```
?ERASE,NVS
```

See [Factory Reset](Factory-Reset) for the full procedure. Always run `?BACKUP` first to save your settings.

### Debug mode shows garbled text — why?

Baud rate mismatch. Set your serial monitor to **115200 baud**.

---

## Advanced Questions

### Can I modify the firmware?

Yes! Firmware is open source. See the [GitHub Repository](https://github.com/greghulette/Wireless_Communication_Board-WCB).

### Can I add more serial ports?

Hardware serial ports are limited by the ESP32 (2 hardware UARTs, S1-S2).
Software serial (S3-S5) can be extended in code but:
- Requires code modification
- May affect performance
- Not officially supported

### Can I change the command delimiter?

Yes:
```
?DELIM,*    // Change to *
?DELIM,&    // Change to &
```

Default is `^`.

### Can I change the command character?

Yes:
```
?CMDCHAR,:    // Change command character to :
?FUNCCHAR,!   // Change local function identifier to !
```

### How do I backup my WCB configuration?

```
?BACKUP
```

This generates a complete restore string with ALL current settings — baud rates, Maestro config, MP3 config, ETM settings, stored commands, WiFi settings (7.0+, passwords included), and a CRC32 checksum. Copy the output and save it with the date and WCB number. To restore, just paste it back into the serial monitor.

### Can WCBs work in multiple separate networks?

Yes! Use different MAC octets and passwords for each network:
```
Network 1: ?WCB,1^?EPASS,mydroid^?MAC,2,22^?MAC,3,33
Network 2: ?WCB,1^?EPASS,hisdroid^?MAC,2,44^?MAC,3,55
```

Networks won't interfere with each other. WCBs cannot communicate between networks.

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
2. Post on [Astromech.net forums](https://astromech.net/forums/showthread.php?44271)
3. Join the [Discord](https://discord.gg/nF2vXW5G9C)
4. Enable debug mode and share output
5. Include hardware version and what you've tried

---

## Related Topics
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
- [Debug Mode](Debug-Mode)
- [Command Reference](Command-Reference)

---

**Navigation:** [← Debug Mode](Debug-Mode) | [Home](Home) | [Factory Reset →](Factory-Reset)
