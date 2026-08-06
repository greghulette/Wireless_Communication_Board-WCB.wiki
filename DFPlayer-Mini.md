# DFPlayer Mini

Native control of a **DFRobot DFPlayer Mini** (and the YX5300 / MH2024K clones that share its protocol) wired to a WCB serial port. It is the alternate sound board to the [MP3 Trigger](MP3-Trigger) — cheap, current, and in most parts bins.

A WCB can host a DFPlayer **and** an MP3 Trigger at the same time, on different ports. They are independent: `?DFP` / `;D` for one, `?MP3` / `;A` for the other.

---

## Two things that differ from the MP3 Trigger

Both of these bite people who assume the two boards behave alike.

1. **Baud is fixed at 9600.** The module offers nothing else, so `?DFP` rejects any other value. Because 9600 is slow, *any* port works — including the SoftwareSerial ones (S3–S5), which the MP3 Trigger can't use above 9600.
2. **Volume runs the other way.** A DFPlayer is **`0` = silent … `30` = loudest**. An MP3 Trigger is `0` = loudest … `64` = inaudible. Copying a volume number from one config to the other gives you the opposite of what you wanted.

---

## Wiring

| DFPlayer pin | Connect to |
|---|---|
| `VCC` | 5 V (it draws real current when the amp is loud — don't hang it off a weak rail) |
| `GND` | Ground, shared with the WCB |
| `RX` | WCB serial **TX** for that port — **through a 1 kΩ resistor**, which the module's datasheet asks for to cut noise |
| `TX` | WCB serial **RX** for that port (only needed for finish callbacks and `;D,STATUS`) |
| `SPK_1` / `SPK_2` | A small speaker directly, **or** `DAC_R`/`DAC_L` into an external amp — not both |

> The onboard amp is mono and about 3 W. For anything louder, take `DAC_R`/`DAC_L` to a proper amplifier and leave `SPK_1/2` unconnected.

---

## SD card layout

The DFPlayer addresses files three ways. **Use folders.**

```
/01/001.mp3      → ;D,FOLDER,1,1
/01/002.mp3      → ;D,FOLDER,1,2
/02/001.mp3      → ;D,FOLDER,2,1
/MP3/0001.mp3    → ;D,MP3FOLDER,1
```

- **`;D,FOLDER,f,t`** — folder `1`–`99`, track `1`–`255`. Stable: adding files later doesn't move anything.
- **`;D,MP3FOLDER,n`** — the reserved `/MP3` folder, files named `0001.mp3`–`9999.mp3`.
- **`;D,PLAY,n`** — the card's *internal write order*, not the filenames you see. Adding a file reshuffles it. Convenient for a quick test, unreliable for a saved config.

Format the card **FAT32**. Copy folders on in the order you want them numbered; some card readers write files in an order that surprises `;D,PLAY`.

---

## Configuration

```
?DFP,S2                   // DFPlayer on Serial2 — 9600 baud, volume 20
?DFP,S2:9600:V20          // the same thing, fully spelled out
?DFP,S3:V25               // Serial3, baud implied, volume 25
?DFP,LIST                 // show the current configuration
?DFP,CLEAR                // remove it and release the port
```

| Command | Description |
|---------|-------------|
| `?DFP,S<port>[:<baud>][:V<vol>]` | Configure — port `1`–`5`, baud (optional, must be 9600), default volume `0`–`30` |
| `?DFP,REMOTE,W<n>` | This board has no DFPlayer; route its `;D` commands to WCB *n* |
| `?DFP,REMOTE,OFF` | Stop routing to a remote host |
| `?DFP,ONERR,<key>` | Run stored command `<key>` when the module reports an error |
| `?DFP,ONERR,CLEAR` | Remove the error callback |
| `?DFP,LIST` | Show the current configuration |
| `?DFP,CLEAR` | Remove the configuration and restore the port |

The chosen port is **reserved** — broadcast input and output are disabled on it, because the DFPlayer's 10-byte binary frames and broadcast text would corrupt each other. `?DFP,CLEAR` gives the port back.

Configuration is saved to NVS and survives a reboot, and it is included in a config backup.

---

## Playing sound

Full syntax in [Command Reference](Command-Reference#dfplayer-commands). The common ones:

```
;D,FOLDER,1,2             // play /01/002.mp3
;D,PLAY,5                 // play the 5th file by card order
;D,STOP                   // stop
;D,VOL,20                 // volume 20 of 30
;D,VOLUP                  // louder (step 2)
;D,PAUSE  /  ;D,RESUME
;D,LOOP,3                 // repeat track 3 forever
;D,RANDOM
```

**Finish callbacks** work the same as `;A`:

```
;D,FOLDER,1,2,ONFIN,nextmove     // run stored command 'nextmove' when the track ends
```

They need the DFPlayer's **TX** wired back to the WCB's RX.

---

## Multi-board

A `;D` command issued on a board with no DFPlayer is automatically forwarded to the board that has one — the same single-owner capability routing `;A` and `;H` use. A WCB hosting a DFPlayer advertises the **DFPlayer** capability over [WDP](Network-Design), and its neighbours learn and persist the route on first sight.

You can also address one explicitly:

```
;W2;D,PLAY,5              // play track 5 on WCB2's DFPlayer
```

A [NaviCore](https://github.com/greghulette/NaviCore/wiki) controller can drive a DFPlayer either way: wired to one of its own aux ports, or by sending `;D` to the WCB that hosts one.

---

## Troubleshooting

| Symptom | Cause |
|---------|-------|
| Nothing at all, no response | Baud isn't 9600, or TX/RX are swapped. `?DFP,LIST` to confirm the port |
| First sound after power-on is lost | The module ignores commands for **~1.5–3 s** after power-up. Delay any boot sound past that |
| Plays the wrong file | `;D,PLAY,n` follows card write order, not filenames. Use `;D,FOLDER,f,t` |
| Loud hiss or crackle | Missing the **1 kΩ** resistor on the module's RX line, or a shared/noisy 5 V rail |
| Volume jumps on the first play | The module boots at its own default until a `;D,VOL` lands. Set a default volume in `?DFP` |
| `RANDOM`, `EQ`, or `LOOPFOLDER` do nothing | A clone that doesn't implement those opcodes. Everything else still works |
| Card not recognised | Format FAT32. Cards above 32 GB are unreliable in these modules |

`?HELP,DFP` prints the full command list on the console.
