# Factory Reset

Complete guide to resetting WCB to factory defaults.

---

## Quick Reset

### Reset All Settings (Recommended)

```
?WCB_ERASE
```

**This clears:**
- WCB number
- WCB quantity
- MAC octets
- ESP-NOW password
- Baud rates
- Broadcast settings
- Stored commands (from 7.0 they live in a store of their own, and are cleared with the settings)
- Kyber settings
- WiFi settings, passwords and the access token included (7.0+)
- Mesh channel, WiFi region and the channel sync setting — back to channel 1, region `01`, channel sync on
- All other NVS data

**Automatically reboots** after 2 seconds.

---

## Full Flash Erase (Advanced)

Use this if `?WCB_ERASE` doesn't work or you have corruption.

### Using Arduino IDE

1. **Open Arduino IDE**
2. **Select your board:**
   - Tools → Board → ESP32 Dev Module (v2.1-2.4)
   - Tools → Board → ESP32S3 Dev Module (v3.1)
3. **Enable flash erase:**
   - Tools → Erase All Flash Before Sketch Upload → **Enabled**
4. **Upload firmware:**
   - Sketch → Upload
5. **Disable flash erase** (prevent erasing on future uploads):
   - Tools → Erase All Flash Before Sketch Upload → **Disabled**

### Using esptool.py

```bash
esptool.py --port /dev/ttyUSB0 erase_flash
```

**Then upload firmware again.**

---

## After Reset

### Minimum Required Configuration

**Step 1: Set hardware version**
```
?HW21    // Your version: 1, 21, 23, 24, or 31
```

**Step 2: Set WCB number**
```
?WCB1    // Your board number: 1-20
```

**Step 3: Set WCB quantity**
```
?WCBQ2   // Total WCBs in system
```

**Step 4: Set MAC octets**
```
?M222    // 2nd octet
?M333    // 3rd octet
```

**Step 5: Set ESP-NOW password**
```
?EPASSmypassword
```

**Step 6: Reboot**
```
?REBOOT
```

### Quick Configuration (Chained)

```
?HW21^?WCB1^?WCBQ2^?M222^?M333^?EPASSmypassword^?REBOOT
```

Change values for your setup, then reboot.

---

## Selective Resets

### Clear Only Stored Commands

```
?CCLEAR
```

### Clear Only Kyber Settings

```
?KYBER_CLEAR
```

### Turn Off WiFi Only (7.0+)

```
?WIFI,OFF
?REBOOT
```

### Reset Single Setting

Just reconfigure that setting:
```
?S19600       // Reset Serial1 baud to 9600
?S11          // Re-enable Serial1 broadcast
?M200         // Reset 2nd MAC octet to 0x00
```

---

## When to Reset

### Good Reasons to Reset

**Problem solving:**
- Settings corrupted
- Unknown configuration
- Testing fresh setup
- Selling/transferring WCB

**Upgrading:**
- Major firmware updates
- Changing network topology
- Repurposing WCB for different droid

### Bad Reasons to Reset

**Don't reset for:**
- Simple setting changes (just reconfigure)
- Testing commands (use debug mode)
- Baud rate issues (just change baud rate)

---

## Backup Before Reset

### Save Current Configuration

```
?CONFIG
```

**Copy and save the output.** Include:
- Hardware version
- WCB number and quantity
- MAC octets
- ESP-NOW password
- Baud rates
- Broadcast settings
- Stored commands

### Document Stored Commands

```
?CONFIG
```

**Copy all stored commands** (shown as `Key: 'name' -> Value: 'command'`)

After reset, restore with:
```
?CSname,command
```

---

## Troubleshooting Reset Issues

### Reset Command Doesn't Work

**If `?WCB_ERASE` fails:**
1. Try uploading firmware with flash erase enabled
2. Use esptool.py to erase flash
3. Check USB connection
4. Verify board responds to any commands

### Settings Still Present After Reset

**If settings persist:**
- Verify you used `?WCB_ERASE` (not `?CCLEAR`)
- Check that WCB rebooted
- Do full flash erase via Arduino IDE
- May need to upload firmware again

### WCB Won't Boot After Reset

**If WCB doesn't boot after reset:**
1. Verify 5V power present
2. Set hardware version: `?HW21`
3. Upload firmware again
4. Check for hardware damage

---

## Post-Reset Checklist

After reset and reconfiguration:

- ✅ Set hardware version (`?HW21`)
- ✅ Set WCB number (`?WCB1`)
- ✅ Set WCB quantity (`?WCBQ2`)
- ✅ Set MAC octets (`?M2`, `?M3`)
- ✅ Set ESP-NOW password (`?EPASS`)
- ✅ Set baud rates if not using defaults
- ✅ Configure broadcast settings if needed
- ✅ Restore stored commands
- ✅ Configure Kyber if needed
- ✅ Reboot (`?REBOOT`)
- ✅ Test with `?CONFIG`
- ✅ Test basic communication

---

## Related Topics
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
- [Configuration Guide](Configuration-Guide)

---

**Navigation:** [← FAQ](FAQ) | [Home](Home) | [Technical Specifications →](Technical-Specifications)