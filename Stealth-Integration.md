# Stealth Controller Integration

Quick guide for integrating the WCB with the Stealth Controller.

---

## Quick Setup

### 1. Fix Delimiter Conflict

The Stealth uses `:` to parse strings, which conflicts with many droid commands. Fix this in `config.txt`:

```
auxdelim=&
```

Now use `&` instead of `:` in Stealth config commands.

### 2. Configure Button/Gesture Commands

**Format:**
```
b=<button>,5,<string#>    // Button sends string via serial
g=<gesture>,5,<string#>   // Gesture sends string via serial
a=<command>               // Define the actual string to send
```

**Example:**
```
b=3,5,1          // Button 3 sends string #1
g=454,5,2        // Gesture 454 (left-left) sends string #2

a=;W2;S1:PP100   // String 1
a=;W2;S2:SE00    // String 2
```

---

## Example Configuration

### Basic Setup

```
auxdelim=&

# Buttons
b=1,5,1
b=2,5,2
b=3,5,3
b=4,5,4

# Gestures
g=4,5,5          # Up
g=6,5,6          # Down
g=2,5,7          # Left
g=8,5,8          # Right
g=454,5,9        # Left-Left
g=656,5,10       # Down-Down

# Commands (WCB2 controlling dome)
a=;W2;S1:PP100   # Panel sequence
a=;W2;S1:PH      # Panel home
a=;W2;S2:SE00    # Sound
a=;W2;S1:PS1     # Panel set 1
a=;W2;S1:PS2     # Panel set 2
a=:DP01          # Broadcast dome panel
a=;M21           # Maestro 2, sequence 1
a=;M22           # Maestro 2, sequence 2
a=;cwave         # Stored command
a=;cscream       # Stored command
```

### Using Stored Commands

Store complex sequences in WCB, call from Stealth:

**In WCB:**
```
?CSwave,;M11^;S5<SH1,M1>^;W2;S1:PP100
?CSscream,;M15^;S5<SH2,M1>^:DP05
```

**In Stealth config.txt:**
```
b=3,5,1
a=;cwave         // Just call the stored command
```

---

## Common Patterns

### Direct Serial Commands
```
a=;S1:PP100      // Local serial
a=;W2;S3:SE01    // Remote serial
```

### Broadcast Commands
```
a=:DP01          // All dome panels
a=#0P1500        // All Maestros (if using serial)
```

### Maestro Integration
```
a=;M11           // Maestro 1, sequence 1
a=;M02           // All Maestros, sequence 2
```

### Chained Commands
```
a=;M11^;S5<SH1,M1>^:DP01
```

---

## Troubleshooting

**Commands not working:**
- ✅ Check `auxdelim=&` is set
- ✅ Verify WCB is connected to Stealth serial port
- ✅ Check baud rate matches (default 9600)
- ✅ Test command directly in WCB serial monitor

**Partial commands received:**
- ✅ Don't use `:` in commands (conflicts with auxdelim)
- ✅ Use stored commands for complex sequences
- ✅ Verify command length <200 characters

**Wrong device responds:**
- ✅ Check WCB numbers match (`;W2` = WCB2)
- ✅ Verify serial port numbers (`;S1` = Serial1)

---

## Related Topics
- [Stored Commands](Stored-Commands)
- [Serial Communication](Serial-Communication)
- [Maestro Support](Maestro-Support)

---

**Navigation:** [← Code Examples](Code-Examples) | [Home](Home) | [Network Design →](Network-Design)