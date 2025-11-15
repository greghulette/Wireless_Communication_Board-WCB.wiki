# Power

Power supply specifications, current requirements, and power management for all WCB hardware versions. Proper power design ensures reliable operation and prevents damage to components.

---

## Table of Contents
- [Overview](#overview)
- [Power Specifications](#power-specifications)
- [Current Requirements](#current-requirements)
- [Power Supply Options](#power-supply-options)
- [Power Distribution](#power-distribution)
- [Protection and Safety](#protection-and-safety)
- [Power Management](#power-management)
- [Troubleshooting](#troubleshooting)

---

## Overview

### Key Points

- ✅ **ESP32 operates at 3.3V** (regulated onboard)
- ✅ **Input voltage** varies by board (USB or external)
- ✅ **Low power consumption** in normal operation
- ✅ **Shared power** with connected devices requires planning
- ⚠️ **Proper voltage critical** - over/under voltage can damage board

### Power Sources

The WCB can be powered via:
1. **USB** - 5V from computer or USB power adapter
2. **External regulated 5V** - Vin pin or connector
3. **Battery** - Via voltage regulator to 5V
4. **Shared system power** - From main robot/project power bus

---

## Power Specifications

### Version 1.0 (LilyGo T7 V1.5)

**ESP32 Module:**
- Core voltage: 3.3V (regulated onboard)
- Onboard regulator: AMS1117-3.3 or similar
- Regulator input: 4.5V - 12V (typical 5V)

**Input Options:**
- **USB-C:** 5V, 500 mA minimum
- **Vin Pin:** 5V regulated (recommended)
- **Battery Input:** 3.7V - 12V (through regulator)

**Onboard Regulator:**
- Type: Linear LDO
- Output: 3.3V @ 800 mA (typical)
- Dropout: ~1.2V
- Heat dissipation: Increases with voltage difference

**Power Consumption:**
- Idle: ~80 mA @ 5V
- Active WiFi: ~120-180 mA @ 5V
- Peak (WiFi TX): ~250 mA @ 5V
- Deep Sleep: <10 mA @ 5V (if implemented)

### Version 2.1, 2.3, 2.4 (Custom Boards)

**ESP32 Module:**
- Core voltage: 3.3V (regulated onboard)
- Regulator type: Depends on board design
- Typical: AMS1117, LM1117, AP2112 (SOT-23)

**Input Options:**
- **USB:** 5V (if USB connector present)
- **Vin/Power Connector:** Per board design
- **Typical:** 5V regulated input recommended

**NeoPixel LED:**
- Voltage: 5V (direct) or 3.3V (level shifted)
- Current per LED: ~20 mA (typical)
- Current max brightness: ~60 mA (white, full brightness)

**Power Consumption:**
- Base (no NeoPixel): ~80-180 mA @ 5V
- With NeoPixel (low): +20 mA
- With NeoPixel (full): +60 mA
- Total typical: ~100-240 mA @ 5V

### Version 3.1 (DIY Version)

**Depends on ESP32 Board Choice:**

**Common Development Boards:**
- **ESP32 DevKit:** 5V via USB or Vin, 3.3V regulated
- **NodeMCU-32S:** 5V via USB or Vin, 3.3V regulated
- **ESP32-WROOM:** Direct 3.3V or 5V with regulator

**External NeoPixel:**
- Voltage: 5V preferred (brighter, more reliable)
- Current: 20-60 mA per pixel
- Power directly from 5V source (not ESP32 pin)

**Total Power:**
- ESP32 board: 80-250 mA @ 5V
- External NeoPixel: 20-60 mA @ 5V
- Total: ~100-300 mA @ 5V

---

## Current Requirements

### Base WCB Current Draw

**Idle (WiFi connected, no activity):**
- ESP32: ~80 mA
- NeoPixel (low brightness): ~20 mA
- **Total: ~100 mA @ 5V**

**Active (WiFi transmitting, processing commands):**
- ESP32: ~180 mA
- NeoPixel (low brightness): ~20 mA
- **Total: ~200 mA @ 5V**

**Peak (WiFi burst, full LED brightness):**
- ESP32: ~250 mA
- NeoPixel (full white): ~60 mA
- **Total: ~310 mA @ 5V**

### Connected Devices

**Add current for each connected device:**

**Serial Devices (powered by WCB - not typical):**
- Small microcontroller: 20-50 mA
- Arduino Nano: ~50 mA
- **Note:** Most serial devices have separate power

**Typical Setup (WCB only):**
- **Continuous:** ~150 mA @ 5V
- **Peak:** ~350 mA @ 5V
- **Recommended supply:** 500 mA minimum

### Power Budget Example

**Multi-Board System:**
- 3x WCB: 3 × 200 mA = 600 mA
- Connected devices: Separately powered
- **Total WCB requirement:** ~600 mA @ 5V
- **Recommended supply:** 1A @ 5V (headroom)

---

## Power Supply Options

### USB Power

**USB 2.0 (Computer Port):**
- Voltage: 5V ± 5%
- Current limit: 500 mA
- **Suitable for:** Single WCB with low LED brightness

**USB 3.0 (Computer Port):**
- Voltage: 5V ± 5%
- Current limit: 900 mA
- **Suitable for:** Single WCB, moderate use

**USB Wall Adapter:**
- Voltage: 5V (regulated)
- Current: 1A - 2.4A (typical)
- **Suitable for:** Multiple WCBs or high current
- **Recommendation:** Use quality adapters (UL/CE listed)

**USB Power Bank:**
- Voltage: 5V
- Current: 1A - 2.1A (varies by model)
- **Suitable for:** Portable/mobile applications
- **Note:** Some power banks auto-shutoff at low current

### Regulated 5V Supply

**Bench Power Supply:**
- Voltage: 5.0V (set precisely)
- Current limit: 500 mA - 1A
- **Suitable for:** Development and testing
- **Benefits:** Overcurrent protection, voltage accuracy

**Switching Regulator (Buck):**
- Input: 7V - 36V (typical)
- Output: 5V regulated
- Current: 1A - 5A (depending on module)
- **Suitable for:** Vehicle/robot integration
- **Examples:** LM2596, MP1584, XL4015

**Linear Regulator:**
- Input: 6V - 12V
- Output: 5V
- Current: <1A (heat limited)
- **Suitable for:** Low-noise applications
- **Examples:** LM7805, AMS1117-5.0
- **Note:** High power dissipation as heat

### Battery Power

**Single Cell LiPo (3.7V):**
- ❌ **Not suitable directly** (below minimum)
- ✅ Use boost converter to 5V
- Example: TPS61088, MT3608

**2S LiPo (7.4V):**
- ✅ Use buck converter to 5V
- Recommended: LM2596 or similar
- Efficient, low heat

**Alkaline/NiMH Batteries:**
- 4× AA (6V): Use regulator to 5V
- 4× AAA (6V): Use regulator to 5V  
- **Note:** Voltage drops as batteries drain

**USB Power Bank:**
- ✅ Already 5V regulated
- ✅ Built-in protection
- ✅ Rechargeable
- **Best for portable applications**

### Shared Robot Power Bus

**12V System:**
- Use 12V → 5V buck converter
- Isolate WCB power from motor noise
- Add filtering capacitors

**24V System:**
- Use 24V → 5V buck converter
- Higher efficiency than linear
- Ensure converter rated for input voltage

**Recommendations:**
- Dedicated regulator per WCB (noise isolation)
- Quality buck converter (Murata, Recom, Pololu)
- Input/output capacitors per datasheet

---

## Power Distribution

### Single WCB

**Simplest:**
```
USB Power → WCB USB Connector
```

**With External Power:**
```
5V Supply → Vin Pin → WCB → 3.3V regulated internally
```

### Multiple WCBs

**Shared 5V Supply:**
```
5V PSU (2A+) → Distribution Block → WCB1
                                  → WCB2
                                  → WCB3
```

**Individual Regulators:**
```
12V Bus → Buck Reg 1 (5V) → WCB1
       → Buck Reg 2 (5V) → WCB2
       → Buck Reg 3 (5V) → WCB3
```

**Benefits of individual regulators:**
- Noise isolation
- Independent current limits
- Fault isolation

### Wiring Recommendations

**Wire Gauge:**
- <6 inches: 22-24 AWG
- 6-24 inches: 20-22 AWG
- 24-60 inches: 18-20 AWG
- >60 inches: 16-18 AWG

**Connectors:**
- JST-XH (2-pin): Good for board connections
- Screw terminals: Good for field wiring
- Anderson Powerpole: Good for high current

**Polarity Protection:**
- Use keyed connectors (JST-XH)
- Add diode (1N4001 or better) for reverse protection
- Mark polarity clearly on wiring

---

## Protection and Safety

### Overcurrent Protection

**Fuse:**
- Type: Fast-blow or slow-blow
- Rating: 500 mA (single WCB) to 2A (multiple)
- Position: In positive wire, near source

**Polyfuse (PTC Resettable):**
- Rating: 500 mA or 1A
- Benefits: Auto-reset, no replacement
- Limitations: Slower than fuse

**Current-Limiting Supply:**
- Set limit on bench supply
- Use current-limited USB adapter
- Prevents catastrophic failure

### Reverse Polarity Protection

**Diode Method:**
```
+5V ──┬──|>|── Vin
      │ 1N5819 Schottky
     GND
```
- Use Schottky diode (low voltage drop)
- Rating: 1A minimum
- Voltage drop: ~0.3V

**MOSFET Method:**
- P-channel MOSFET in high side
- No voltage drop
- More complex circuit

### Voltage Protection

**Overvoltage:**
- Use regulated supply (not unregulated)
- Check voltage with multimeter before connecting
- Maximum safe input: Check board regulator datasheet

**Undervoltage:**
- ESP32 brownout: ~2.7V (typically)
- May cause boot loops or instability
- Ensure 5V supply holds under load

### ESD Protection

**Handling:**
- Touch grounded metal before handling board
- Use ESD strap when available
- Store in anti-static bag

**Installation:**
- Avoid static-prone materials (foam, plastic)
- Ground enclosure if metal
- Conformal coating for harsh environments

---

## Power Management

### Reducing Power Consumption

**Lower LED Brightness:**
```
// In firmware, adjust brightness value
statusLED->setBrightness(10);  // Lower = less power
```

**Disable Unused Features:**
- Disable unused serial ports
- Disable PWM if not needed
- Minimize ESP-NOW broadcast frequency

**WiFi Power Saving:**
- Not typically implemented
- Deep sleep modes available but not configured
- Contact developer for custom low-power firmware

### Heat Management

**Onboard Regulator Heat:**
- Linear regulators dissipate: (Vin - 3.3V) × Current
- 12V input, 200mA: (12-3.3) × 0.2 = 1.74W heat
- Use heatsink if >1W dissipation
- Better: Use 5V input (less heat)

**Thermal Considerations:**
- Max operating temp: 85°C (typical ESP32)
- Ensure adequate ventilation
- Don't enclose in sealed box without cooling
- Monitor regulator temperature during testing

### Power-On Sequencing

**Recommended Startup:**
1. Apply 5V power
2. WCB boots (2-3 seconds)
3. Serial ports initialize
4. ESP-NOW ready
5. LED indicates status

**No Special Requirements:**
- WCB can be powered anytime
- Safe to hot-plug USB
- Safe to apply power with devices connected

---

## Troubleshooting

### WCB Won't Boot

**Symptom:** No LED, no serial output

**Check:**
- ✅ Verify 5V present at Vin
- ✅ Check polarity (+ and -)
- ✅ Measure 3.3V at ESP32 Vin pin
- ✅ Check for shorts (multimeter continuity)
- ✅ Try different power source
- ✅ Try USB power (isolated test)

### Random Resets / Boot Loops

**Symptom:** WCB boots, then resets repeatedly

**Causes:**
- Voltage drop under load (weak power supply)
- Brownout detection triggered (<2.7V)
- Insufficient current capacity
- Noisy power (motor interference)

**Solutions:**
- ✅ Use higher current power supply (1A minimum)
- ✅ Add bulk capacitor (100-1000µF) at WCB input
- ✅ Shorten/thicken power wires
- ✅ Separate WCB power from motor power
- ✅ Check voltage under load with multimeter

### LED Too Dim or Not Working

**Symptom:** NeoPixel dim, wrong color, or off

**Check:**
- ✅ NeoPixel requires 5V (not 3.3V) on some boards
- ✅ Data pin connection secure
- ✅ Firmware configured for correct pin
- ✅ Try full brightness test

**Version 3.1 External LED:**
- ✅ Power LED from 5V, not 3.3V
- ✅ Keep data wire <300mm
- ✅ Add 330-470Ω resistor in data line
- ✅ Add 100µF capacitor across LED power

### Device Gets Hot

**Symptom:** WCB or regulator hot to touch

**Causes:**
- Input voltage too high (excessive for linear regulator)
- Overcurrent condition
- Shorted component
- Insufficient cooling

**Solutions:**
- ✅ Measure current draw (should be <300mA typically)
- ✅ Lower input voltage to 5V
- ✅ Use switching regulator instead of linear
- ✅ Add heatsink to regulator
- ✅ Improve ventilation
- ✅ Check for shorts with multimeter

### ESP-NOW Unreliable

**Symptom:** Wireless communication drops

**Check:**
- ✅ Power supply voltage stable under load
- ✅ No voltage dips during WiFi transmission
- ✅ Add capacitor (100-470µF) at WCB power input
- ✅ Use shorter, thicker power wires
- ✅ Measure voltage during transmission (should stay >4.7V)

---

## Power Connection Options

### Version 1.0 Power Connections

![Version 1.0 Power Options](Images/PowerOptions.png)

**Power Input Options:**
- **5V Terminal Block** - Screw terminal for external 5V power
- **5V Serial Header Pins** - Available on all 5 serial ports
- **USB Connector** - Micro USB for programming and power

### Version 2.x+ Power Connections

![Version 2.x Power Options](Images/PowerV2.1.png)

**Power Input Options:**
- **5V Terminal Block** - Screw terminal for external 5V power
- **5V Serial Header Pins** - Available on all 5 serial ports (isolated from USB)
- **USB Connector** - USB-C or Micro USB for programming and power

**Important Note for Version 2.x+:**
The 5V pins on the serial headers are NOT connected to the USB 5V output. They are only connected to the 5V terminal block. If you need to power external devices from the serial header 5V pins, you must power the WCB via the 5V terminal block, not USB.

---

## Power Supply Recommendations

### Budget Options

**USB Wall Adapter:**
- Anker PowerPort (5V 2.4A)
- AmazonBasics USB adapter (5V 2A)
- **Cost:** $5-15
- **Suitable for:** 1-3 WCBs

**Buck Converter Modules:**
- LM2596 modules (ebay/AliExpress)
- MP1584 modules (compact)
- **Cost:** $1-5 each
- **Suitable for:** Robot integration, 7-36V input

### Quality Options

**Bench Supply (Development):**
- Tekpower TP3005T (0-30V, 0-5A)
- **Cost:** $50-80
- **Benefits:** Precision, current limiting, testing

**Switching Regulators:**
- Pololu D24V50F5 (5V 5A)
- Murata OKI-78SR-5 (5V 1.5A)
- **Cost:** $10-25
- **Benefits:** Efficient, reliable, wide input

**Power Distribution:**
- Blue Sea Systems fuse block
- **Cost:** $20-40
- **Benefits:** Multiple outputs, fused, marine grade

### Portable/Mobile

**USB Power Banks:**
- Anker PowerCore 10000 (10000mAh)
- RAVPower 20000mAh
- **Cost:** $20-40
- **Runtime:** Hours to days (depending on capacity)

**LiPo Battery + Buck:**
- 2S or 3S LiPo + buck converter to 5V
- Add LiPo alarm/checker
- Use LiPo-safe charging and storage

---

## Related Topics

- **[Hardware Setup](Hardware-Setup)** - Physical installation
- **[Dimensions](Dimensions)** - Enclosure planning
- **[Pin Maps](Pin-Maps)** - GPIO specifications
- **[Getting Started](Getting-Started)** - Initial setup
- **[Troubleshooting](Troubleshooting)** - Common issues

---

**Navigation:** [← Dimensions](Dimensions) | [Home](Home) | [Hardware Setup →](Hardware-Setup)