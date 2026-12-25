# Technical Specifications

Complete technical specifications for all WCB hardware versions.

---

## Hardware Specifications

### Version 1.0 (LilyGo T7 V1.5)

**Processor:**
- ESP32-WROOM-32 module
- Dual-core Xtensa 32-bit LX6, up to 240MHz
- 520KB SRAM
- 4MB Flash

**Connectivity:**
- 5 serial ports (2 hardware, 3 software)
- ESP-NOW wireless (2.4GHz)
- WiFi 802.11 b/g/n (optional, off by default: an access point or a network join from firmware 7.0 — see [WiFi](WiFi))

**Power:**
- Input: 5V (USB or terminal block)
- Consumption: 80-250mA @ 5V
- Onboard regulator: AMS1117-3.3 (800mA)

**Physical:**
- Dimensions: 51.0 × 25.4 mm
- Weight: ~8g
- Mounting: 4× M2.5/M3 holes

### Version 2.1/2.3/2.4 (Custom Boards)

**Processor:**
- ESP32-PICO-MINI-02 module (integrated)
- Dual-core Xtensa 32-bit LX6, up to 240MHz
- 520KB SRAM
- 4MB Flash

**Connectivity:**
- 5 serial ports (2 hardware, 3 software)
- ESP-NOW wireless (2.4GHz)
- WiFi 802.11 b/g/n (optional, off by default: an access point or a network join from firmware 7.0 — see [WiFi](WiFi))

**Power:**
- Input: 5V (USB or terminal block)
- Consumption: 100-300mA @ 5V (with NeoPixel)
- Onboard regulator: 3.3V LDO

**Physical:**
- See [Dimensions](Dimensions) page
- NeoPixel status LED (WS2812B)

**Pin differences** between versions: See [Pin Maps](Pin-Maps)

### Version 3.1 (DIY)

**Processor:**
- ESP32-S3-DevKitC-1 module
- Dual-core Xtensa 32-bit LX7, up to 240MHz
- 512KB SRAM
- 8MB Flash

**Connectivity:**
- 5 serial ports (2 hardware, 3 software)
- ESP-NOW wireless (2.4GHz)
- WiFi 802.11 b/g/n (optional, off by default: an access point or a network join from firmware 7.0 — see [WiFi](WiFi))

**Power:**
- Input: 5V (USB or external)
- Consumption: 100-300mA @ 5V
- Varies by dev board used

**Physical:**
- Depends on ESP32-S3 dev board chosen
- External NeoPixel required

---

## Serial Port Specifications

### Hardware Serial (Serial1 & Serial2)

**Characteristics:**
- Hardware UART controllers
- Maximum baud: 256000 (practical: 115200)
- Full-duplex
- Low CPU overhead
- Most reliable

**Best for:**
- Kyber/Maestro (115200) — the Kyber port must be Serial1 or Serial2 (7.0)
- High-speed devices
- Critical communications

### Software Serial (Serial3, Serial4, Serial5)

**Characteristics:**
- Software-based UART emulation
- Maximum baud: 57600 (practical)
- Full-duplex
- Higher CPU overhead
- Adequate for most uses

**Best for:**
- Standard controllers (9600-19200)
- MP3 triggers
- Panel controllers
- Most droid devices

### Supported Baud Rates

| Baud Rate | Serial1-2 | Serial3-5 | Common Use |
|-----------|-----------|-----------|------------|
| 110 | ✅ | ✅ | Legacy |
| 300 | ✅ | ✅ | Legacy |
| 1200 | ✅ | ✅ | Uncommon |
| 2400 | ✅ | ✅ | Uncommon |
| 9600 | ✅ | ✅ | **Default, Most devices** |
| 19200 | ✅ | ✅ | Fast devices |
| 38400 | ✅ | ✅ | Fast devices |
| 57600 | ✅ | ✅ | **Max for software serial** |
| 115200 | ✅ | ⚠️ | **Maestro, Kyber** |
| 128000 | ✅ | ❌ | Uncommon |
| 256000 | ✅ | ❌ | Very uncommon |

---

## ESP-NOW Specifications

### Protocol

**Type:** Connectionless wireless protocol
**Frequency:** 2.4GHz (WiFi channels 1–11; 12–13 under a [region](Channel-Sync#region-channels-12-and-13) that allows them; never 14)
**Standard:** Espressif proprietary
**Security:** Password-protected addressing

### Performance

**Range:**
- Typical: 50-100 feet indoors
- Best case: 200+ feet line of sight
- Through metal: 20-30 feet

**Speed:**
- Latency: <10ms typical
- Throughput: ~250 packets/second
- Packet size: 250 bytes maximum

**Reliability:**
- Automatic retry on failure
- Broadcast and unicast supported
- Minimal interference with WiFi

### Network

**Topology:** Fully meshed (any-to-any)
**Maximum nodes:** 20 WCBs
**Addressing:** MAC-based with password
**Isolation:** Via MAC octets and password

---

## Memory Specifications

### RAM

**Total:** 520KB SRAM
**Available:** ~290KB for application
**Stack:** ~16KB per FreeRTOS task
**Heap:** Dynamic allocation

### Flash

**Total:** 4MB (v1.0, v2.x) or 8MB (v3.1)
**Firmware:** ~800KB
**NVS (settings):** 20KB partition
**Sequence store:** 128KB `spiffs` partition, holding up to 32KB of stored sequences (firmware 7.0+). On a board with 8MB of flash or more, from 7.2.1: the 4MB `wcbfs` partition, up to 120KB and 1,000 sequences ([the 8 MB store](Stored-Commands#the-8-mb-store))
**OTA (updates):** Partition available

### NVS Storage Limits

**Per entry:**
- Namespace: 15 characters max
- Key: 15 characters max
- String value: Variable (practical: 1800 bytes)

**Total entries:** Limited by the 20KB partition — `?NVS` shows how full it is

**Stored in NVS:**
- Hardware version
- WCB number and quantity
- MAC octets
- ESP-NOW password
- Baud rates (5 ports)
- Broadcast settings (5 ports)
- Stored commands (firmware 6.2.1 and earlier — 7.0 keeps them in the sequence store, up to 3,999 characters each)
- Kyber configuration
- Command delimiter
- Function identifiers

---

## Software Specifications

### Firmware

**Version:** 5.1 (as of documentation)
**Language:** C++ (Arduino framework)
**IDE:** Arduino IDE 2.x
**Board support:** ESP32 by Espressif v3.1+

**Key libraries:**
- ESPSoftwareSerial v8.1.0
- Adafruit NeoPixel v1.12.4
- FreeRTOS (built-in)
- ESP-NOW (built-in)

### FreeRTOS

**Tasks:**
- Serial command processing
- Kyber local bridging (if enabled)
- Kyber remote bridging (if enabled)
- Timer command processing

**Queues:**
- Command queue: 20 items
- Item size: Command pointer + source ID

### Command Processing

**Queue size:** 20 commands
**Command length:** 200 characters max
**Delimiter:** `^` (configurable)
**Processing:** Asynchronous via FreeRTOS

**Supported command types:**
- Local function (`?` prefix)
- Serial/WCB routing (`;` prefix)
- Broadcast (no prefix)
- Stored command recall (`;C`)
- Maestro control (`;M`)
- Timer groups (`;T`)

---

## Environmental Specifications

### Operating Conditions

**Temperature:**
- Operating: 0°C to 85°C (32°F to 185°F)
- Storage: -40°C to 125°C (-40°F to 257°F)

**Humidity:**
- 10% to 90% non-condensing

**Altitude:**
- Up to 2000m (6600ft)

### Protection

**IP Rating:** None (open PCB)
**ESD:** Basic (handle with care)
**Overcurrent:** USB input typically fused
**Reverse polarity:** Not protected (use keyed connectors)

---

## Compliance

### Certifications

**FCC:** ESP32 module certified
**CE:** ESP32 module certified
**RoHS:** Compliant

**Note:** End product may require additional certification depending on application.

### Open Source

**License:** GPL-3.0
**Repository:** GitHub - greghulette/Wireless_Communication_Board-WCB
**Contributions:** Community contributions welcome

---

## Performance Metrics

### Measured Performance

**Command latency:**
- Local serial: <1ms
- ESP-NOW: <10ms
- Total (WCB to remote WCB's serial): <15ms

**Throughput:**
- Serial commands: Limited by baud rate
- ESP-NOW: ~250 commands/second
- Practical: 50-100 commands/second (typical use)

**Reliability:**
- Serial: >99.9% (with correct wiring)
- ESP-NOW: >99% (within range)
- Stored commands: 100% (NVS persistence)

---

## Comparison Chart

| Feature | V1.0 | V2.1-2.4 | V3.1 |
|---------|------|----------|------|
| **Processor** | ESP32 | ESP32 | ESP32-S3 |
| **Flash** | 4MB | 4MB | 8MB |
| **Form Factor** | Module on PCB | Integrated | Dev Board |
| **Status LED** | Standard | NeoPixel | NeoPixel |
| **USB** | Micro USB | Varies | USB-C |
| **Serial Ports** | 5 | 5 | 5 |
| **ESP-NOW** | ✅ | ✅ | ✅ |
| **Power Input** | 5V | 5V | 5V |
| **Interoperable** | ✅ | ✅ | ✅ |

---

## Related Topics
- [Pin Maps](Pin-Maps)
- [Dimensions](Dimensions)
- [Power](Power-Requirements)
- [Getting Started](Getting-Started)

---

**Navigation:** [← Factory Reset](Factory-Reset) | [Home](Home) | [Change Log →](Changelog)