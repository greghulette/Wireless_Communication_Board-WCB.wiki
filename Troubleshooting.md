# Troubleshooting

Common issues and solutions for WCB systems.

---

## Quick Diagnostics

**Run these first:**
```
?CONFIG    // Check all settings
?DON       // Enable debug output
```

---

## Power Issues

### No Power / No Boot

**Symptoms:** No LED, no serial output

**Solutions:**
- ✅ Check 5V present at input (multimeter)
- ✅ Verify polarity correct (+ and -)
- ✅ Try USB power (isolated test)
- ✅ Check for shorts with multimeter
- ✅ Verify correct power connector

### Random Resets / Boot Loops

**Symptoms:** WCB boots then immediately restarts

**Solutions:**
- ✅ Upgrade power supply (minimum 500mA)
- ✅ Add 100-1000µF capacitor at power input
- ✅ Shorten/thicken power wires
- ✅ Check voltage under load (should stay >4.7V)
- ✅ Separate WCB power from motor power

### Board Gets Hot

**Symptoms:** WCB or regulator hot to touch

**Solutions:**
- ✅ Reduce input voltage to 5V (if using higher)
- ✅ Check current draw (should be <300mA)
- ✅ Use switching regulator instead of linear
- ✅ Add heatsink to regulator
- ✅ Check for shorts

---

## Communication Issues

### No Serial Response

**Symptoms:** Send command, device doesn't respond

**Solutions:**
- ✅ Verify baud rate matches: `?CONFIG`
- ✅ Check TX→RX, RX→TX wiring (crossed)
- ✅ Test with serial monitor directly to device
- ✅ Enable debug: `?DON`
- ✅ Verify device powered
- ✅ Try different serial port

### Garbled Serial Data

**Symptoms:** Device receives corrupted data

**Solutions:**
- ✅ Match baud rates exactly
- ✅ Reduce baud to 9600
- ✅ Shorten wire length
- ✅ Check ground connection
- ✅ Use hardware serial (Serial1-2) if possible
- ✅ Move wires away from motors/power

### ESP-NOW Not Working

**Symptoms:** WCBs not communicating wirelessly

**Solutions:**
- ✅ All WCBs have matching:
  - `WCBQ` (WCB quantity)
  - `M2` (2nd MAC octet)
  - `M3` (3rd MAC octet)
  - `EPASS` (password)
  - `WCBCH` (mesh channel)
  - `REGION` (WiFi region, if the mesh is on channel 12 or 13)
- ✅ Each WCB has unique number (`WCB1`, `WCB2`, etc.)
- ✅ Reboot all WCBs after configuration
- ✅ Check boot messages for errors — a `[REGION] *** saved mesh channel … is outside region` line means the board runs on channel 1 until its region allows the channel
- ✅ Reduce distance between boards
- ✅ A board with [WiFi](WiFi) on: check `?WIFI` — its radio channel must match the mesh channel
- ✅ A board left on another channel: `?CHSYNC` on the boards that can still hear each other shows who leads and which board is missing; `?CHSYNC,SEARCH` on the leader looks for it now. A board on firmware without channel sync has to be moved by hand (`?WCBCH`, then reboot). See [Channel Sync](Channel-Sync)
- ✅ Firmware 7.0: look for `[MESH] ESP-NOW transmit stalled` on the board's console — if it never says `recovered`, reboot that board (see [Debug Mode](Debug-Mode#mesh--esp-now-transmit-problems))

### Intermittent ESP-NOW

**Symptoms:** Sometimes works, sometimes doesn't

**Solutions:**
- ✅ Check WiFi interference (move away from routers)
- ✅ Verify stable power supply
- ✅ Add capacitor at power input (100-470µF)
- ✅ Check distance (<50ft reliable)
- ✅ Avoid metal enclosures (reduces range)

## Monitoring ESP-NOW Performance

Use `?stats` to monitor ESP-NOW communication reliability. This is helpful for:
- Diagnosing intermittent connection issues
- Verifying network stability during operation
- Troubleshooting distance/interference problems

**What's Normal:**
- Success rates above 95% are generally good
- Occasional failures (1-5%) are normal, especially at distance
- High failure rates (>10%) indicate problems with distance, interference, or configuration

**Includes:**
- Standard ESP-NOW messages (commands, broadcasts)
- Raw data chunks (Kyber bridging, PWM passthrough)

**Troubleshooting High Failure Rates:**
- Check ESP-NOW password matches on all boards
- Verify MAC octets are configured correctly
- Reduce distance between boards
- Check for 2.4GHz interference sources
- Ensure proper power supply to all boards

---

## Configuration Issues

### Settings Not Saving

**Symptoms:** Settings lost after reboot

**Solutions:**
- ✅ Use `?` commands (not `;` commands)
- ✅ Wait for "Saved" confirmation message
- ✅ Reboot after configuration changes
- ✅ Verify NVS not corrupted: `?WCB_ERASE` then reconfigure

### Wrong Hardware Version

**Symptoms:** Pins don't work, serial ports wrong

**Solutions:**
- ✅ Set hardware version: `?HW21` (for your version)
- ✅ Reboot: `?REBOOT`
- ✅ Verify with `?CONFIG`

### Can't Upload Firmware

**Symptoms:** Arduino IDE can't upload

**Solutions:**
- ✅ Install CP2102 driver (see Getting Started)
- ✅ Select correct board: "ESP32 Dev Module"
- ✅ Select correct COM port
- ✅ Try different USB cable
- ✅ Hold BOOT button while uploading (some boards)

---

## Command Issues

### Commands Not Executing

**Symptoms:** Send command, nothing happens

**Solutions:**
- ✅ Enable debug to see if received: `?DON`
- ✅ Check command syntax (see Command Reference)
- ✅ Verify delimiter is `^` (or your custom delimiter)
- ✅ Test command in serial monitor directly
- ✅ Check if broadcast disabled on port

### Stored Commands Not Working

**Symptoms:** `;Ckey` doesn't execute

**Solutions:**
- ✅ List stored commands: `?CONFIG`
- ✅ Verify key exists
- ✅ Check key name matches exactly (case sensitive)
- ✅ Re-store command: `?CSkey,command`
- ✅ Since firmware 6.2.1 a sequence that calls itself (directly or through others) is refused — look for `recalls itself` on the console. See [Stored Commands](Stored-Commands#nested-stored-commands)
- ✅ Downgraded to 6.2.1? It shows no stored sequences at all: 7.0 moved them into its own sequence store, which 6.2.1 can't read — restore them from a `?BACKUP` taken on 7.0

### Broadcasts Not Received

**Symptoms:** Some ports receive, others don't

**Solutions:**
- ✅ Check broadcast enabled: `?CONFIG`
- ✅ Enable broadcast: `?Sx1` (x = port number)
- ✅ Verify baud rates correct
- ✅ Check if Kyber mode blocking ports
- ✅ Test individual sends first: `;S1test`

---

## Hardware-Specific Issues

### Version 1.0 Issues

**LED not working:**
- ✅ Check GPIO 19 connection
- ✅ Verify LED polarity
- ✅ LED is standard LED, not NeoPixel

**ESP32 damaged:**
- ✅ **CRITICAL:** USB port must face label side
- ✅ Wrong orientation destroys ESP32
- ✅ Replace ESP32 if damaged

### Version 2.x+ Issues

**NeoPixel LED not working:**
- ✅ Verify GPIO 19 (or 38 for v3.1)
- ✅ NeoPixel requires 5V power (not just 3.3V)
- ✅ Check data connection
- ✅ Firmware configured correctly

**Serial headers no 5V:**
- ✅ 5V pins isolated from USB on v2.x+
- ✅ Must power via terminal block to use 5V pins

### Version 3.1 Issues

**NeoPixel won't initialize:**
- ✅ Try the retry initialization function
- ✅ Add delay before init
- ✅ Check GPIO 38
- ✅ Verify 5V power connected

---

## Kyber/Maestro Issues

### Kyber Not Communicating

**Symptoms:** Maestro doesn't respond to Kyber

**Solutions:**
- ✅ Enable Kyber mode: `?KYBER_LOCAL` or `?KYBER_REMOTE`
- ✅ Maestro on Serial1, Kyber on Serial2 (from 7.0 the Kyber must be on Serial1 or Serial2, and not on a Maestro's port)
- ✅ Both at 115200 baud
- ✅ TX→RX, RX→TX wiring correct
- ✅ Reboot after enabling Kyber mode

### Maestro Commands Not Working

**Symptoms:** `;M11` doesn't trigger sequence

**Solutions:**
- ✅ Maestro ID must match WCB number
- ✅ Serial1 at 115200 baud: `?S1115200`
- ✅ Maestro configured for UART mode
- ✅ Script exists on Maestro
- ✅ Try Pololu Maestro Control Center directly

---

## Advanced Diagnostics

### Check Boot Messages

Connect serial monitor at 115200 and press reset. Look for:
```
Booting up the Wireless Communication Board X
HW Version: 2.1
Software Version: 5.x
ESP-NOW MAC Address: 02:XX:YY:00:00:0X
```

**Problems in boot:**
- "SET YOUR HARDWARE VERSION" → Run `?HW21`
- No MAC address shown → WiFi not initializing
- Reboot loops → Power or config issue

### Enable Full Debug

```
?DON     // Enable general debug
```

Watch serial output for:
- Command reception
- Command parsing
- ESP-NOW sends/receives
- Serial port activity

### Test Each Subsystem

**Serial ports:**
```
;S1test
;S2test
;S3test
;S4test
;S5test
```

**ESP-NOW:**
```
;W1test    // If you have WCB1
;W2test    // If you have WCB2
```

**Stored commands:**
```
?CStest,hello
;Ctest
```

---

## Still Having Issues?

1. **Check documentation:**
   - [Getting Started](Getting-Started)
   - [Command Reference](Command-Reference)
   - [FAQ](FAQ)

2. **Enable debug and capture output:**
   ```
   ?DON
   ```
   Save serial monitor output

3. **Factory reset and reconfigure:**
   ```
   ?WCB_ERASE
   ```
   See [Factory Reset](Factory-Reset)

4. **Ask for help:**
   - Post on Astromech.net forums
   - Include: Hardware version, debug output, what you've tried

---

## Related Topics
- [Debug Mode](Debug-Mode)
- [Factory Reset](Factory-Reset)
- [FAQ](FAQ)
- [Channel Sync](Channel-Sync) — a board left on another channel
- [WiFi](WiFi) — including a JOIN board whose WiFi stays off after an update

---

**Navigation:** [← Network Design](Network-Design) | [Home](Home) | [Debug Mode →](Debug-Mode)