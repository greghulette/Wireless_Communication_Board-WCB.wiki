# Configuration Guide

Complete guide to configuring your Wireless Communication Board system. This page covers all settings, from basic setup to advanced features.

---

## Table of Contents
- [Configuration Overview](#configuration-overview)
- [Initial Setup](#initial-setup)
- [Network Configuration](#network-configuration)
- [Serial Port Configuration](#serial-port-configuration)
- [Feature Configuration](#feature-configuration)
- [Advanced Settings](#advanced-settings)
- [Configuration Examples](#configuration-examples)
- [Backup & Restore](#backup--restore)
- [Best Practices](#best-practices)

---

## Configuration Overview

### What Gets Configured?

**Essential (Required):**
- Hardware version
- WCB number
- Total WCBs in system
- ESP-NOW password
- MAC address octets

**Optional (Customize as needed):**
- Serial baud rates
- Broadcast settings
- Kyber mode
- PWM mappings
- Stored commands
- Command delimiters

### Configuration Persistence

All settings are stored in NVS (Non-Volatile Storage):
- ✅ Survives reboots
- ✅ Survives firmware updates (if not erasing flash)
- ✅ Can be backed up via `?CONFIG` output
- ✅ Can be reset with `?WCB_ERASE`

### When to Configure

**Initial setup:**
- Set hardware version (REQUIRED!)
- Set WCB identity
- Configure network settings

**After configuration:**
- Reboot to apply changes
- Verify with `?CONFIG`

**When needed:**
- Adjust baud rates for new devices
- Enable features (Kyber, PWM)
- Update stored commands

---

## Initial Setup

### Step 1: Hardware Version (CRITICAL!)

**This MUST be done first!**

Issue one of these commands listed below.  Use the command that matches the HW version you have.

```
?HW1     // Version 1.0 (LilyGo T7)
?HW21    // Version 2.1
?HW23    // Version 2.3
?HW24    // Version 2.4
?HW31    // Version 3.1
```

**Verify:**
```
?CONFIG
```

Should show:
```
HW Version: 2.4
```

> **⚠️ CRITICAL:** Nothing will work until hardware version is set!

---

### Step 2: Board Hostname/Number

**Set WCB number (unique per board):**
```
?WCB1    // First board
?WCB2    // Second board
?WCB3    // Third board
```

**Set total WCBs in system (same on all boards):**
```
?WCBQ3   // If you have 3 boards total
```

**Verify:**
```
?CONFIG
```

Should show:
```
Hostname: Wireless Communication Board 1 (W1)
Number of WCBs in the system: 3
```

---

### Step 3: Reboot

```
?REBOOT
```

Or press physical reset button.

**Why reboot?**
- Hardware version determines pin assignments
- Board identity affects ESP-NOW setup
- Many settings only apply at boot

---

## Network Configuration

### ESP-NOW Password

**Set same password on all boards:**
```
?EPASSyour_password_here
```

**Requirements:**
- 1-39 characters
- No spaces
- Case sensitive
- Must match on all boards in network

**Examples:**
```
?EPASSr2d2network          // Good
?EPASSmy_secure_pass_2024  // Good
?EPASS123                  // Weak but valid
```

**Security tips:**
- Use complex passwords
- Different passwords for different projects
- Document password securely

---

### MAC Address Octets

**Set 2nd and 3rd octets (same on all boards in network):**
```
?M2XX    // 2nd octet (hex: 00-FE)
?M3YY    // 3rd octet (hex: 00-FE)
```

**Valid values:**
- Hexadecimal: 00-09, 0A-0F (case insensitive)
- Avoid FF (reserved)

**Examples:**
```
?M222^?M333    // Good - unlikely to conflict
?M2AB^?M3CD    // Good - random values
?M212^?M334    // Good
?M200^?M300    // Common - may conflict with others
```

**Why this matters:**
- Isolates your network from others
- Prevents cross-talk between different WCB systems
- MAC format: 02:XX:YY:00:00:ZZ (XX = 2nd Octet, YY = 3rd Octet, ZZ = WCB number)

**View your MAC:**
```
?CONFIG
```

Shows:
```
ESP-NOW MAC Address: 02:22:33:00:00:01
```
Your MAC Address will be different that shown here.  

---

### Complete Configuration (Chained)

**Single command (change WCB number for each board):**
```
?WCB1^?WCBQ3^?EPASSr2d2network^?M222^?M333^?REBOOT
```
Benefit of this method is that you can copy this entire line into each serial terminal and just change one character.  It saves time and ensure items are typed identically.


**Verify all boards:**
```
?CONFIG
```

**Test communication:**

From WCB1:

```
;W2Test    // From WCB1 to WCB2
```
If you enable debugging, you will see this being received on WCB2 and being sent out all 5 serial ports.  

---

## Serial Port Configuration

### Baud Rate Configuration

**Set baud rate for specific port:**
```
?S1BAUD    // Serial1
?S2BAUD    // Serial2
?S3BAUD    // Serial3
?S4BAUD    // Serial4
?S5BAUD    // Serial5
```
NOTE: Do not type the word "BAUD".  Use the baudrate value as shown below in the example

**Common baud rates:**
```
?S19600      // Standard Arduino
?S1115200    // High-speed (Maestro, Kyber)
?S257600     // Medium-speed
?S319200     // HCR, Stealth controllers
```

**Valid baud rates:**
- 110, 300, 600, 1200, 2400, 9600, 14400, 19200, 38400, 57600, 115200, 128000, 256000

**Example setup:**
```
?S1115200    // Maestro
?S2115200    // Kyber
?S39600      // Stealth
?S49600      // HCR
?S557600     // Custom device
```

---

### Broadcast Settings

**Enable broadcast on port:**
```
?Sx1    // x = port number (1-5)
```

**Disable broadcast on port:**
```
?Sx0    // x = port number (1-5)
```

**Examples:**
```
?S11    // Enable Serial1 broadcast
?S21    // Enable Serial2 broadcast
?S30    // Disable Serial3 broadcast
```

**When to disable:**
- Port dedicated to specific device
- Device doesn't understand broadcast commands
- Broadcast commands interfere with device
- Reduce serial traffic/spam
- Reserved for special function

**Default:** All ports have broadcast enabled by default

---

### View Serial Configuration

```
?CONFIG
```

Shows:
```
Serial1 Baud Rate: 115200,  Broadcast: Enabled
Serial2 Baud Rate: 9600,    Broadcast: Disabled
Serial3 Baud Rate: 9600,    Broadcast: Enabled
```

---

## Feature Configuration

### Kyber Configuration

**Enable Kyber Local Mode:**
```
?KYBER_LOCAL
```

**Enable Kyber Remote Mode:**
```
?KYBER_REMOTE
```

**Clear Kyber settings:**
```
?KYBER_CLEAR
```

**Requirements:**
- Serial1 baud: 115200 or 57600 (Maestro)
- Serial2 baud: 115200 or 57600 (Kyber Maestro port)
- Reboot required after configuration

**Quick setup:**
```
?S1115200^?S2115200^?KYBER_LOCAL^?REBOOT
```

**Verify:**
```
?CONFIG
```

Shows:
```
Kyber is Local
```

See [Kyber Support](Kyber-Support) for detailed setup and explanation of what they different modes are used for.

---

### Maestro Configuration

**For Maestro on Serial1:**
```
?S1115200    // or ?S157600
```

**Quick enable (switches to 57600):**
```
?MAESTRO_ENABLE
```

**Restore original baud:**
```
?MAESTRO_DISABLE
```

**Requirements:**
- Maestro on Serial1
- Maestro ID matches WCB number
- Maestro set to Pololu Protocol

See [Maestro Control](Maestro-Control) for detailed setup.

---

### PWM Configuration

**Map PWM input to outputs:**
```
?PMSx,outputs...
```

**Examples:**
```
?PMS5,S3              // Serial5 input → Serial3 output
?PMS5,S3,W2S3         // Local output + remote output
?PMS1,S3,W2S3,W3S3    // Local output + Multiple remote outputs
```

**Remove mapping:**
```
?PMRx    // Remove input x mapping
```

**Clear all PWM Mappings:**
```
?PCLEAR
```

**List mappings:**
```
?PLIST
```

**Notes:**
- Automatically reboots after configuration
- Cannot use Serial1/2 if Kyber enabled
- View boot message for port assignments

See [PWM Passthrough](PWM-Passthrough) for detailed setup.

---

## Advanced Settings

### Command Characters

**Change Local Function Identifier:**

If the default character of "?" interferes with a command you want to send to a remote device, you can change the character the WCB uses to process local functions.

```
?LFx    // x = new character
```

Default: `?`

**Examples:**
```
?LF!    // Change to !
!CONFIG // Now uses ! instead of ?
```
Try not to use any character that another controller in your droid uses.

**Change Command Character:**

If the default character of ";" interferes with a command you want to send to a remote device, you can change the character the WCB uses to process commands.


```
?CCx    // x = new character
```

Default: `;`

**Examples:**
```
?CC+   // Change to +
+S1Test // Now uses + instead of ;
```
Try not to use any character that another controller in your droid uses.

---

### Command Delimiter

**Change delimiter:**
```
?Dx    // x = new delimiter
```

Default: `^`

**Examples:**
```
?D&    // Change to &
;S1A&;S2B&;S3C    // Now uses & to chain
```

**Valid delimiters:**
- Most printable characters work
- Tested: & * . - /
- Avoid: , (conflicts with stored commands)
- Do not use any character that another controllers in your droid uses.

---

### Debug Mode

**Enable debug output:**
```
?DON
```

**Disable debug output:**
```
?DOFF
```

**What debug shows:**
- Command parsing
- ESP-NOW messages
- Timer execution
- PWM values
- Serial traffic
- Error messages

**Use for:**
- Troubleshooting
- Understanding system behavior
- Verifying commands execute
- Monitoring communication

---

## Configuration Examples

### Example 1: Single Board Setup

**Scenario:** One WCB with Stealth controller

**Configuration:**
```
?HW24
?WCB1
?WCBQ1
?S19600
?S29600
?REBOOT
```

**Verification:**
```
?CONFIG
```

---

### Example 2: Two-Board Network

**Board 1 (Body):**
```
?HW24
?WCB1
?WCBQ2
?EPASSr2d2network
?M222
?M333
?S39600
?REBOOT
```

**Board 2 (Dome):**
```
?HW21
?WCB2
?WCBQ2
?EPASSr2d2network
?M222
?M333
?S39600
?REBOOT
```

**Test:**
```
;W2Test    // From WCB1
```

---

### Example 3: Kyber Local System

**Single board with Kyber + Maestro:**
```
?HW24
?WCB1
?WCBQ1
?EPASStest
?M222
?M333
?S1115200
?S2115200
?S39600
?KYBER_LOCAL
?REBOOT
```

---

### Example 4: Kyber Remote System

**Board 1 (with Kyber):**
```
?HW24
?WCB1
?WCBQ2
?EPASSr2d2
?M222
?M333
?S2115200
?S39600
?KYBER_REMOTE
?REBOOT
```

**Board 2 (with Maestro):**
```
?HW21
?WCB2
?WCBQ2
?EPASSr2d2
?M222
?M333
?S1115200
?KYBER_REMOTE
?REBOOT
```

---

### Example 5: PWM Distribution

**Board 1 (with RC receiver):**
```
?HW24
?WCB1
?WCBQ2
?EPASSr2d2
?M222
?M333
?PMS5,S3,W2S3
```

**Board 2 (receives PWM):**
```
?HW21
?WCB2
?WCBQ2
?EPASSr2d2
?M222
?M333
```

Note: Board 2 auto-configures from Board 1's PWM command.

---

### Example 6: Multi-Board with Maestros

**Board 1 (Dome):**
```
?HW24^?WCB1^?WCBQ3^?EPASSr2d2^?M222^?M333^?S1115200^?REBOOT
```

**Board 2 (Body):**
```
?HW21^?WCB2^?WCBQ3^?EPASSr2d2^?M222^?M333^?S1115200^?REBOOT
```

**Board 3 (Base):**
```
?HW23^?WCB3^?WCBQ3^?EPASSr2d2^?M222^?M333^?S1115200^?REBOOT
```

**Configure Maestros:**
- Maestro 1: Device ID = 1 (on WCB1)
- Maestro 2: Device ID = 2 (on WCB2)
- Maestro 3: Device ID = 3 (on WCB3)

---

## Backup & Restore

### Creating Configuration Backup

**1. Capture configuration:**
```
?CONFIG
```

**2. Copy output to file:**
- Save output as `wcb1_config.txt`
- Include date and WCB number
- Store safely

**3. Backup stored commands:**
```
?CONFIG
```

Look for:
```
--- Stored Commands ---
Key: 'wave' -> Value: ';M11'
Key: 'test' -> Value: ';S1Hello'
--- End of Stored Commands ---
```

Copy these commands for restoration.

---

### Restoring Configuration

**From backup file, send commands:**

**Example restoration:**
```
?HW24
?WCB1
?WCBQ3
?EPASSr2d2network
?M222
?M333
?S1115200
?S29600
?S39600
?S40
?REBOOT
```

**Restore stored commands:**
```
?CSwave,;M11
?CStest,;S1Hello
```

---

### Cloning Configuration to New Board

**1. Capture from working board:**
```
?CONFIG
```

**2. On new board, set hardware version:**
```
?HW24    // Match your hardware
```

**3. Send settings (change WCB number!):**
```
?WCB2    // DIFFERENT number
?WCBQ3   // Same quantity
?EPASSr2d2network  // Same password
?M222    // Same MAC octets
?M333
?S1115200  // Same baud rates
?S29600
?REBOOT
```

**4. Test communication:**
```
;W2Test    // From original board
```

---

## Best Practices

### Configuration Workflow

**1. Plan first:**
- Document WCB numbers
- Note MAC octets to use
- List baud rates needed
- Plan feature usage

**2. Configure systematically:**
- Hardware version FIRST
- Identity second
- Network settings
- Serial ports
- Features last
- Reboot
- Verify with ?CONFIG

**3. Test incrementally:**
- Test basic functionality
- Test ESP-NOW
- Test serial ports
- Test features
- Full system test

---

### Documentation

**Keep records:**
```
Network: R2-D2 Main System
Password: r2d2_secure_2024
MAC Octets: 0x22, 0x33
Total WCBs: 3

WCB1 (Dome):
  HW: 2.4
  Serial1: 115200 (Maestro)
  Serial3: 9600 (Stealth)

WCB2 (Body):
  HW: 2.1
  Serial1: 115200 (Maestro)
  Serial4: 9600 (HCR)

WCB3 (Base):
  HW: 2.3
  Serial1: 115200 (Maestro)
```

---

### Change Management

**When changing settings:**

1. **Document current state:**
   ```
   ?CONFIG > before_change.txt
   ```

2. **Make ONE change at a time:**
   ```
   ?S1115200    // Change one thing
   ```

3. **Reboot and verify:**
   ```
   ?REBOOT
   ?CONFIG
   ```

4. **Test functionality:**
   ```
   ;S1Test    // Test the change
   ```

5. **Document new state:**
   ```
   ?CONFIG > after_change.txt
   ```

---

### Troubleshooting Configuration Issues

**Settings not persisting:**
- Wait for "Saved..." confirmation
- Don't power off during save
- Check NVS health: `?WCB_ERASE` if corrupted

**Can't communicate between boards:**
- Verify password matches: `?CONFIG`
- Check MAC octets match
- Verify WCB numbers different
- Test range

**Features not working:**
- Verify hardware version set
- Check port conflicts
- View boot message
- Enable debug: `?DON`

**Need fresh start:**
```
?WCB_ERASE    // Factory reset
```

Then reconfigure from scratch.

---

## Quick Reference

### Essential Commands

```
?CONFIG          // View all settings
?HWx             // Set hardware version
?WCBx            // Set board number
?WCBQx           // Set total boards
?EPASSxxx        // Set ESP-NOW password
?M2xx            // Set MAC octet 2
?M3xx            // Set MAC octet 3
?SxBAUD          // Set serial baud
?Sx1/0           // Enable/disable broadcast
?REBOOT          // Reboot board
?DON             // Enable debug
?DOFF            // Disable debug
?WCB_ERASE       // Factory reset
```

### Configuration Order

1. ✅ `?HWx` - Hardware version (REQUIRED!)
2. ✅ `?REBOOT` - Reboot
3. ✅ `?WCBx` - Board number
4. ✅ `?WCBQx` - Total boards
5. ✅ `?EPASSxxx` - Password
6. ✅ `?M2xx` - MAC octet 2
7. ✅ `?M3xx` - MAC octet 3
8. ⬜ `?SxBAUD` - Baud rates (optional)
9. ⬜ Feature configs (Kyber, PWM, etc.)
10. ✅ `?REBOOT` - Final reboot
11. ✅ `?CONFIG` - Verify

---

## Related Topics

- **[Getting Started](Getting-Started)** - Initial setup guide
- **[Command Reference](Command-Reference)** - All commands
- **[Serial Communication](Serial-Communication)** - Serial port details
- **[ESP-NOW Communication](ESP-NOW-Communication)** - Network setup
- **[Kyber Support](Kyber-Support)** - Kyber configuration
- **[PWM Passthrough](PWM-Passthrough)** - PWM setup
- **[Troubleshooting](Troubleshooting)** - Fixing issues

---

**Navigation:** [← Hardware Versions](Hardware-Versions) | [Home](Home) | [Command Reference →](Command-Reference)