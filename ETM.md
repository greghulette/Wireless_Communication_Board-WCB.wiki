# ETM — Ensured Transmission Mode

Ensured Transmission Mode (ETM) adds guaranteed delivery, automatic retry, heartbeat monitoring, and network statistics to all WCB ESP-NOW communications. When enabled, every wireless command is confirmed as delivered — and automatically retried if it isn't.

---

## Table of Contents
- [Overview](#overview)
- [How ETM Works](#how-etm-works)
- [Configuration](#configuration)
- [Heartbeat Monitoring](#heartbeat-monitoring)
- [Network Characterization](#network-characterization)
- [Checksum Verification](#checksum-verification)
- [Statistics](#statistics)
- [Packet Fragmentation](#packet-fragmentation)
- [Usage Examples](#usage-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Legacy Commands](#legacy-commands)

---

## Overview

### What is ETM?

Without ETM, WCB sends ESP-NOW messages in a fire-and-forget fashion — fast, but with no confirmation that messages arrived. ETM changes this by adding:

- **ACK (Acknowledgment):** The receiving WCB sends back a confirmation for every message
- **Retry:** If no ACK arrives within the timeout window, the sender retransmits automatically
- **Heartbeat:** WCBs periodically announce themselves; boards that go silent are marked offline
- **Statistics:** Track delivery rates, retries, and failures per board

### When to Use ETM

**Use ETM when:**
- ✅ Reliability is critical (missed Maestro command = wrong movement)
- ✅ You want to know if a board goes offline unexpectedly
- ✅ You're running complex multi-board choreography
- ✅ You want per-board delivery statistics

**ETM is less useful when:**
- ⚠️ You need absolute minimum latency for high-frequency updates
- ⚠️ All boards are very close with strong signal (fire-and-forget works fine)

### Important Requirements

> **⚠️ All WCBs in the network must have the same ETM state — all ON or all OFF.** A board with ETM ON cannot communicate properly with a board with ETM OFF.

> **⚠️ All WCBs must have matching CHKSM settings.** A board with CHKSM ON will reject all packets from a board with CHKSM OFF.

> **⚠️ [WDP discovery](WDP-Discovery) and [channel sync](Channel-Sync) ride ETM.** With ETM off there are no adverts, and a board neither follows the mesh to another channel nor searches for a missing board.

---

## How ETM Works

### Send Flow

```
Sender                          Receiver
  │                                │
  ├── Send command ──────────────> │
  │                                ├── Process command
  │   <── ACK ─────────────────── │
  │                                │
  ✅ Delivered
```

### Retry Flow (No ACK)

```
Sender                          Receiver
  │                                │
  ├── Send command ──────────────> │  (lost in transit)
  │                                │
  │   [Wait timeout]               │
  │                                │
  ├── Retry: Send command ───────> │
  │                                ├── Process command
  │   <── ACK ─────────────────── │
  │                                │
  ✅ Delivered (1 retry)
```

### Sequence Numbers

Each ETM message includes a sequence number. The receiver:
- Tracks the last sequence number from each sender
- Sends ACK with the sequence number it received
- Ignores duplicate packets (in case retry arrives after original)
- Forgets a sender's history when that board announces it has rebooted, so a rebooted board's first commands aren't mistaken for duplicates (7.0)
- **Doesn't acknowledge a command it can't queue (7.0).** If its command queue is full, the receiver leaves the command unacknowledged so the sender retries it, rather than acknowledging it and dropping it. If every retry meets a full queue, the sender reports the failure. `?STATS` on the receiver counts these: `ETM: N command(s) refused unacknowledged - the command queue was full`

### Latency Impact

ETM adds the ACK round-trip to each transmission:
- Typical network: +5-15ms per message
- With retries: +timeout value per retry attempt

Use `?ETM,CHAR` to measure your actual network latency and get a recommended timeout.

---

## Configuration

### Basic Enable/Disable

**Enable ETM (run on all boards):**
```
?ETM,ON
```

**Disable ETM (run on all boards):**
```
?ETM,OFF
```

### ACK Timeout

How long the sender waits for an ACK before retrying:

```
?ETM,TIMEOUT,ms
```

**Default:** 500ms
**Recommended:** Run `?ETM,CHAR` first to get the ideal value for your network

```
?ETM,TIMEOUT,300    // Wait 300ms before retry
?ETM,TIMEOUT,500    // Default — 500ms
```

> **📝 Tip:** Setting timeout too low causes unnecessary retries on a healthy network. Setting it too high makes failures slow to detect. Always run `?ETM,CHAR` to tune this.

---

## Heartbeat Monitoring

ETM boards periodically broadcast heartbeat packets to announce they're alive. This lets every board know the status of every other board.

### Heartbeat Commands

| Command | Description | Default |
|---------|-------------|---------|
| `?ETM,HB,sec` | Heartbeat interval in seconds | 10 |
| `?ETM,MISS,count` | Missed heartbeats before board marked offline | 5 |
| `?ETM,BOOT,sec` | Random window at boot to stagger first heartbeats | 2 |

```
?ETM,HB,10          // Send heartbeat every 10 seconds
?ETM,MISS,5         // Mark offline after 5 missed heartbeats (55 seconds)
?ETM,BOOT,2         // Random boot window up to 2 seconds
```

### How Heartbeat Works

1. Each board sends a heartbeat at the configured interval
2. All other boards reset that board's "missed" counter
3. If a board misses `?ETM,MISS,count` consecutive heartbeats, it's marked offline — after (heartbeat interval + 1 s) × count, so (10 + 1) × 5 = 55 seconds by default
4. When a board comes back online, it's automatically marked online again
5. The `?STATS` command shows last-seen time and online status for each board

### Boot Window

The `?ETM,BOOT` random window staggers heartbeats after boot, preventing all boards from transmitting simultaneously when the system powers on. This helps the network converge faster.

---

## Network Characterization

Before enabling ETM in production, run the characterization test to measure your network's actual latency and get a recommended timeout:

```
?ETM,CHAR
```

> **⚠️ ETM must be ON before running `?ETM,CHAR`.**

> **📝 Note:** ETM debug is automatically disabled during characterization for accurate timing and restored when the test completes.

### What Characterization Does

1. Sends a configurable number of test messages to each peer in the network
2. Measures round-trip ACK times
3. Calculates min/average/max latency
4. Recommends a timeout value based on actual results

### Characterization Settings

| Command | Description | Default |
|---------|-------------|---------|
| `?ETM,COUNT,n` | Messages per phase (10-200) | 20 |
| `?ETM,DELAY,ms` | Delay between messages | 100ms |

```
?ETM,COUNT,50       // Send 50 messages per board for better statistics
?ETM,DELAY,50       // 50ms between messages
```

### Recommended Setup Sequence

```
// Step 1: Enable ETM on all boards
?ETM,ON

// Step 2: Run characterization (from any board)
?ETM,CHAR

// Step 3: Note the recommended timeout from the output
// Step 4: Apply the recommended value
?ETM,TIMEOUT,xxx

// Step 5: Confirm checksum state (ON by default; all boards must match)
?ETM,CHKSM,ON
```

---

## Checksum Verification

ETM can append a CRC32 checksum to every packet, catching any data corruption in transit:

```
?ETM,CHKSM,ON       // Enable checksum (default — must match across all boards)
?ETM,CHKSM,OFF      // Disable checksum
```

> **⚠️ All boards must match.** A board with CHKSM ON will reject all packets from a board with CHKSM OFF, and vice versa. Checksum is **ON by default**, so turning it off means turning it off on every board in the network — and on any third-party device using `WCB_Client`, whose `setChecksum()` also defaults to ON.

> **⚠️ Command length limit reduced.** Enabling checksum reduces the maximum ESP-NOW command from 200 to 188 characters (12 bytes used for the checksum field).

### When to Turn Checksum Off

Checksum is ON by default and there is rarely a reason to change it.

**Keep checksum on when:**
- ✅ Operating in high RF noise environments (near motors, high-power electronics)
- ✅ You're seeing unexplained command failures that ETM alone doesn't catch
- ✅ You want maximum data integrity assurance

**Turn checksum off only when:**
- ✅ You need the full 200-character command length
- ✅ Operating in a clean RF environment where ETM retries are already rare

Turn it off on **every** board at once. A half-converted network is not a degraded
network — it is a silent, total blackout in both directions.

---

## Statistics

ETM tracks delivery statistics for all unicast transmissions.

### View Statistics

```
?STATS
```

**Example output:**
```
-- ESP-NOW Statistics (Since Last Reboot) ---
Unicast Command Messages:
  Transmission Attempts: 54, Delivered: 54, Failed: 0
  Delivery Success Rate: 100.00%

--------------- ETM Per-Board Statistics ---------------
WCB2: Sent: 27, ACKd: 27, Retries: 0, Failed: 0, Online (last seen 2s ago)
WCB3: Sent: 27, ACKd: 27, Retries: 0, Failed: 0, Online (last seen 6s ago)
--------------------------------------------------------
--- End of ESP-NOW Statistics ---
```

More lines appear only when their count isn't zero:

| Line | Meaning |
|---|---|
| `ESP-NOW: N frame(s) not sent - the radio's queue stayed full` | Frames given up because the radio stayed busy — see [Debug Mode → `[MESH]`](Debug-Mode#mesh--esp-now-transmit-problems) |
| `ESP-NOW since boot: N frame(s) accepted and never completed; transmit wedged N time(s), N cleared without a reboot` | Frames the radio took and never sent, and the transmit wedges they caused — counted since boot, not since `?STATS,RESET`. See [Debug Mode → `[MESH]`](Debug-Mode#mesh--esp-now-transmit-problems) |
| `ETM: N command(s) refused unacknowledged - the command queue was full` | Commands this board left unacknowledged so their senders would retry |
| `USB/S0 input: N RX overflow(s) - bytes were lost` | Bytes lost on the USB console's input |

### Collecting Statistics From Other Nodes

Each board only measures its **own** links. To see the whole mesh in one place, other nodes
send their numbers to a board of your choosing, which lists them alongside its own:

```
?STATS,RPT,<from>,<sent>,<ackd>,<retries>,<failed>,<unguaranteed>,<bcast>,<recv>
```

You rarely type this — a node sends it for you. NaviCore does so every 30 seconds when
**Mesh Stats** is enabled on its General tab, pointed at the board you want to collect on.
Each node reports only its own counters, so the collecting board builds up the fleet picture
without anyone calculating a summary.

They appear in `?STATS` under their own heading:

```
------------- Reported by Other Nodes -------------
WCB20: Sent: 412, ACKd: 408, Retries: 11, Failed: 3, Unguaranteed: 0, Bcast: 96, Recv: 530  (12s ago)
---------------------------------------------------
```

The age in brackets is how long ago that node last reported — a row that stops updating
means the node stopped reporting, not that its links went quiet.

Reported rows are held in RAM only: they clear on reboot and on `?STATS,RESET`. Nothing is
written to flash, so a node can report as often as it likes.

> **Note:** because this is a `?` command it is handled entirely on the receiving board — a
> report is never echoed to that board's serial ports and never re-broadcast to the mesh.

### Reset Statistics

```
?STATS,RESET
```

Or power-cycle the board. This clears both this board's own counters and any rows other
nodes have reported.

### Interpreting Statistics

| Metric | Healthy Value | Investigate If |
|--------|--------------|----------------|
| Delivery Success Rate | 100% | < 99.9% |
| Retries | 0 | > 1% of sends |
| Failed | 0 | Any failures |
| Board Status | Online | Offline |

If you see retries or failures:
- Check wireless signal strength (boards may be too far apart)
- Look for RF interference (WiFi, other 2.4GHz devices)
- Verify MAC octets and password match on all boards: `?CONFIG`
- Consider increasing `?ETM,TIMEOUT` if retries are frequent

---

## Packet Fragmentation

ESP-NOW packets are limited to ~250 bytes total. The WCB packet structure uses most of this for headers (password, sender ID, target ID, flags), leaving ~200 characters for the command payload.

When ETM and checksum are both enabled:
- 12 bytes are reserved for the checksum field
- Maximum command length drops from 200 to **188 characters**

### Large Commands

For commands longer than the limit:
- Use [Stored Commands](Stored-Commands) to store the sequence and recall with a short key
- Break the sequence into multiple stored commands that call each other
- Remove `***` comments from stored sequences to reclaim characters

---

## Usage Examples

### Example 1: Basic ETM Setup (Two Boards)

**Both boards:**
```
?ETM,ON
?ETM,CHAR           // Run characterization, note recommended timeout
?ETM,TIMEOUT,300    // Apply recommended value
```

**Verify:**
```
?STATS              // Should show 100% delivery
```

---

### Example 2: Full ETM + Checksum Setup

**All boards:**
```
?ETM,ON^?ETM,CHKSM,ON^?ETM,TIMEOUT,300^?ETM,HB,10^?ETM,MISS,3
```

**Run characterization:**
```
?ETM,CHAR
```

---

### Example 3: Monitoring Board Status

**Check which boards are online:**
```
?STATS
```

**Output shows:**
```
WCB2: Online (last seen 3s ago)
WCB3: Offline (last seen 45s ago)   ← Something's wrong with WCB3
```

---

### Example 4: Tuning for a Convention Environment

At conventions, WiFi congestion increases. Increase the timeout to tolerate higher latency:

```
?ETM,TIMEOUT,750    // More forgiving timeout
?ETM,CHAR           // Re-characterize in the actual venue
```

---

## Best Practices

### Setup Order

1. Configure all WCBs with matching network settings first
2. Enable ETM on **all boards at the same time** — not one at a time
3. Run `?ETM,CHAR` to get accurate timeout recommendation
4. Apply timeout with `?ETM,TIMEOUT,xxx`
5. Enable checksum if needed: `?ETM,CHKSM,ON`
6. Run `?STATS` to verify 100% delivery

### Timeout Tuning

- **Too low:** Unnecessary retries, increased traffic, potential command duplication (if original arrives after retry)
- **Too high:** Slow failure detection, long wait when a board truly goes offline
- **Right value:** ~2-3x your measured average round-trip time from `?ETM,CHAR`

### Heartbeat Intervals

- **Short intervals (5s):** Faster offline detection, slightly more background traffic
- **Long intervals (30s):** Less background traffic, slower offline detection
- For most droid builds, **10 seconds** is the right balance

### Chaining ETM Config

On multi-board systems, chain all ETM settings for easy copy-paste to every board:
```
?ETM,ON^?ETM,TIMEOUT,300^?ETM,HB,10^?ETM,MISS,3^?ETM,CHKSM,ON
```

Only the WCB number differs between boards — everything else is identical.

---

## Troubleshooting

### ETM Not Working After Enable

**Symptom:** No change in behavior after `?ETM,ON`

**Solutions:**
- ✅ Verify `?CONFIG` shows ETM as enabled
- ✅ Reboot may be required: `?REBOOT`
- ✅ Confirm all boards have ETM ON — one board with ETM OFF causes issues

### Frequent Retries

**Symptom:** `?STATS` shows many retries but few failures

**Solutions:**
- ✅ Timeout is too low — run `?ETM,CHAR` and apply recommended value
- ✅ Boards may be at the edge of range — move closer or reposition antennas
- ✅ Check for interference sources (WiFi routers, other ESP-NOW devices)

### All Packets Failing

**Symptom:** 0% delivery, all messages marked failed

**Solutions:**
- ✅ Check CHKSM setting — one board ON, other OFF = all rejected
- ✅ Verify MAC octets match: `?CONFIG` on all boards
- ✅ Verify ESP-NOW password matches: `?CONFIG` on all boards
- ✅ Confirm ETM is ON on all boards — mixed ON/OFF breaks communication

### Board Shows Offline in Stats

**Symptom:** `?STATS` shows a board as "Offline"

**Solutions:**
- ✅ Check that board is powered on
- ✅ Verify ETM is enabled on that board
- ✅ Check wireless range — may be too far
- ✅ Adjust `?ETM,MISS` and `?ETM,HB` for earlier detection if needed
- ✅ Check that board's ESP-NOW password and MAC octets match

### Characterization Fails

**Symptom:** `?ETM,CHAR` produces errors or no output

**Solutions:**
- ✅ ETM must be ON before running `?ETM,CHAR`
- ✅ Must have at least one other WCB in the network
- ✅ All WCBs must be online (check `?STATS`)
- ✅ `[ETM CHAR] Not enough memory to run: it needs N bytes in one block, the largest free is N.` — a run needs about 3.6 KB in one piece, taken only while it lasts. Try again in a moment, or reboot the board

---

## Legacy Commands

The following older command formats are still supported but the comma-separated formats shown above are preferred for new configurations.

| Legacy | Current Equivalent | Example |
|--------|-------------------|---------|
| `?ETMON` | `?ETM,ON` | — |
| `?ETMOFF` | `?ETM,OFF` | — |
| `?ETMTIMEOUTms` | `?ETM,TIMEOUT,ms` | `?ETMTIMEOUT300` |
| `?ETMHBsec` | `?ETM,HB,sec` | `?ETMHB10` |
| `?ETMMISScount` | `?ETM,MISS,count` | `?ETMMISS3` |
| `?ETMBOOTsec` | `?ETM,BOOT,sec` | `?ETMBOOT2` |
| `?ETMCHARCOUNTn` | `?ETM,COUNT,n` | `?ETMCHARCOUNT20` |
| `?ETMCHARDELAYms` | `?ETM,DELAY,ms` | `?ETMCHARDELAY100` |
| `?ETMCHAR` | `?ETM,CHAR` | — |
| `?STATSRESET` | `?STATS,RESET` | — |

---

## Related Topics

- **[ESP-NOW Communication](ESP-NOW-Communication)** — Wireless network basics
- **[Checksum](Checksum)** — CRC32 command-level checksum (separate from ETM packet checksum)
- **[Command Reference](Command-Reference)** — Full ETM command listing
- **[Configuration Guide](Configuration-Guide)** — Complete setup workflow
- **[Network Design](Network-Design)** — Planning multi-board systems

---

**Navigation:** [← Checksum](Checksum) | [Home](Home) | [ESP-NOW Communication →](ESP-NOW-Communication)
