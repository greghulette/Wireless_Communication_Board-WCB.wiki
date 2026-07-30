# Network Design

Planning and designing multi-WCB systems for droids and robotics projects.

---

## Network Topologies

### Single WCB (Simplest)
```
[Controller] ──Serial──> [WCB1] ──Serial──> [Devices]
```
**Use case:** Small projects, single location

### Two WCB (Dome + Body)
```
[Body WCB1] <──ESP-NOW──> [Dome WCB2]
     │                          │
   Serial                     Serial
     │                          │
  Devices                    Devices
```
**Use case:** Most droid builds

### Three WCB (Full Droid)
```
        [Dome WCB2]
             │
         ESP-NOW
             │
    [Dome Plate WCB3] <──ESP-NOW──> [Body WCB1]
             │                            │
          Devices                      Devices
```
**Use case:** Complex droids with dome plate electronics

### Maximum (20 WCBs)
All WCBs communicate in a fully meshed network - any WCB can talk to any other WCB directly.

---

## Planning Your Network

### Step 1: Map Your Devices

**Example Droid:**

| Location | Device | Connection |
|----------|--------|------------|
| Body | Stealth Controller | Serial (9600) |
| Body | Maestro (ID 1) | Serial (115200) |
| Body | MP3 Trigger | Serial (9600) |
| Dome | Dome Controller | Serial (9600) |
| Dome | Maestro (ID 2) | Serial (115200) |
| Dome Plate | Kyber + Maestro | Serial (115200) |

### Step 2: Assign WCB Numbers

| WCB | Location | Devices Connected |
|-----|----------|-------------------|
| WCB1 | Body | Stealth (S1), Maestro 1 (S2), MP3 (S3) |
| WCB2 | Dome | Dome Controller (S1), Maestro 2 (S2) |
| WCB3 | Dome Plate | Kyber (S1+S2 if local) |

### Step 3: Configure Network Settings

**All WCBs must match:**
- `?M222` (2nd MAC octet)
- `?M333` (3rd MAC octet)
- `?EPASSyourpassword`

**Each WCB unique:**
- `?WCB1`, `?WCB2`, `?WCB3` (board number)
- `?HW1`, `?HW21`, etc. (hardware version)

**Set per board, but no longer critical:**
- `?WCBQ3` (3 WCBs in system)

> **📝 `?WCBQ` is a floor, not a ceiling.** It sets which peers get registered at boot. With [WDP](WDP-Discovery) auto-join — on by default — a board heard on the mesh joins automatically and is remembered across reboots. Mismatched quantities no longer break communication, and **adding a fourth board doesn't mean revisiting the first three.** Set it to your real board count anyway so a freshly-flashed board isn't peerless before the first advert arrives.

---

## Growing the Network

Adding a board used to mean touching every other board. It doesn't anymore:

1. Configure the new board with the shared MAC octets and password, and a unique number.
2. Power it on.

It advertises, the existing boards hear it, and after two adverts they add it as a peer and remember it. Confirm with:

```
?WDP,LIST           // who's out there
?PEERSLIVE          // how many peers this board actually has
?WDP,POLL           // force everyone to advertise now, if you're impatient
```

If a board doesn't appear, check auto-join is on (`?WDP,AUTOJOIN,ON`) and that [ETM](ETM) is enabled — WDP adverts ride ETM.

**Removing a board** is the deliberate step, because learned peers are permanent and never age out:

```
?WDP,FORGET,<id>    // on each board that learned it
```

> **💡 Peer table limit ~20.** On a mesh you rearrange often, prune with `?WDP,FORGET` rather than letting learned peers accumulate.

---

## Common Configurations

### Configuration 1: Basic Dome + Body

**WCB1 (Body):**
```
?HW21^?WCB1^?WCBQ2^?M211^?M322^?EPASSmydroid^?S19600^?S29600^?REBOOT
```

**WCB2 (Dome):**
```
?HW23^?WCB2^?WCBQ2^?M211^?M322^?EPASSmydroid^?S19600^?REBOOT
```

### Configuration 2: With Kyber Local

**WCB3 (Dome Plate with Kyber):**
```
?HW24^?WCB3^?WCBQ3^?M211^?M322^?EPASSmydroid^?S1115200^?S2115200^?KYBER_LOCAL^?REBOOT
```

### Configuration 3: With Kyber Remote

**WCB2 (Dome with Maestro only):**
```
?HW23^?WCB2^?WCBQ2^?M211^?M322^?EPASSmydroid^?S1115200^?KYBER_REMOTE^?REBOOT
```

---

## Port Assignment Best Practices

### Serial Port Priorities

1. **Serial1 & Serial2** (Hardware serial - fastest, most reliable)
   - Kyber/Maestro communication
   - High-speed devices
   - Critical communications

2. **Serial3-5** (Software serial - adequate for most devices)
   - Standard controllers (9600-19200 baud)
   - MP3 triggers
   - Panel controllers

### Recommended Assignments

**Body WCB:**
- Serial1: Maestro (115200) or Controller (9600)
- Serial2: Secondary controller
- Serial3: MP3 Trigger
- Serial4: Utility/Future
- Serial5: Utility/Future

**Dome WCB:**
- Serial1: Maestro (115200) or Dome Controller
- Serial2: Dome Panel Controller
- Serial3: Holo Controllers
- Serial4: Utility
- Serial5: Utility

**Dome Plate WCB (Kyber):**
- Serial1: Maestro (115200) - **Required**
- Serial2: Kyber (115200) - **Required**
- Serial3: Additional controller
- Serial4-5: Utility

---

## Network Security

### Isolation from Other Systems

**Use unique octets:**
```
System A: ?M211^?M322
System B: ?M244^?M355
```

**Use different passwords:**
```
System A: ?EPASSmydroid
System B: ?EPASShisdroid
```

### Why This Matters
- Multiple droids at events won't interfere
- Commands stay within your network
- No cross-talk between systems

---

## Bandwidth Considerations

### ESP-NOW Limits
- Max packet size: 250 bytes
- Throughput: ~250 packets/second (practical)
- Latency: <10ms typical

### Practical Limits
- **Serial commands:** No practical limit (typically <50 bytes)
- **Chained commands:** Keep under 200 characters
- **Simultaneous WCBs:** All 20 can communicate without issues
- **Serial + ESP-NOW:** No conflicts, runs concurrently

### Performance Tips
- Use stored commands for complex sequences
- Chain commands when possible (reduces overhead)
- Disable broadcast on unused ports
- Use direct addressing when possible (`;W2;S1` vs broadcast)

---

## Example Network Diagrams

### Two WCB System
```
┌─────────────────┐          ┌─────────────────┐
│   Body WCB1     │◄───────►│   Dome WCB2     │
├─────────────────┤ ESP-NOW  ├─────────────────┤
│ S1: Stealth     │          │ S1: Maestro 2   │
│ S2: Maestro 1   │          │ S2: Dome Ctrl   │
│ S3: MP3         │          │ S3: Holos       │
└─────────────────┘          └─────────────────┘
```

### Three WCB System with Kyber
```
                 ┌─────────────────┐
                 │   Dome WCB2     │
                 ├─────────────────┤
                 │ S1: Dome Ctrl   │
                 │ S2: Panel Ctrl  │
                 └────────┬────────┘
                      ESP-NOW
                          │
    ┌────────────────────┼────────────────────┐
    │                    │                    │
┌───┴───────────┐ ┌──────┴────────┐ ┌────────┴────────┐
│  Body WCB1    │ │ Dome Plt WCB3 │ │  (Future WCB4)  │
├───────────────┤ ├───────────────┤ └─────────────────┘
│ S1: Stealth   │ │ S1: Maestro 3 │
│ S2: Maestro 1 │ │ S2: Kyber     │
│ S3: MP3       │ │ (Kyber Local) │
└───────────────┘ └───────────────┘
```

---

## Troubleshooting Network Issues

**WCBs not communicating:**
- ✅ All have the same `M2`, `M3`, `EPASS`
- ✅ Each has a unique WCB number
- ✅ Power cycled after configuration
- ✅ Check boot messages for errors
- ✅ Run `?WDP,LIST` — if boards can hear each other, they'll be listed
- ✅ Confirm [ETM](ETM) is on; WDP discovery needs it

**Intermittent communication:**
- ✅ Check WiFi interference (move away from 2.4GHz sources)
- ✅ Verify power supply stable (use clean 5V)
- ✅ Check distance (<50ft typically reliable)
- ✅ Metal enclosures can reduce range

**Wrong WCB receiving commands:**
- ✅ Verify WCB numbers match expectations
- ✅ Check stored commands for correct addressing
- ✅ Use `?CONFIG` on each board to verify settings

---

## Related Topics
- [Getting Started](Getting-Started)
- [ESP-NOW Communication](ESP-NOW-Communication)
- [Serial Communication](Serial-Communication)

---

**Navigation:** [← Stealth Integration](Stealth-Integration) | [Home](Home) | [Troubleshooting →](Troubleshooting)