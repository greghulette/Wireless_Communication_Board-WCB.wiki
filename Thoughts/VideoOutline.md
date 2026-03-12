# WCB Complete Video Guide - Full Outline

## Overview
This document outlines the complete video demonstration guide for the Wireless Communication Board (WCB) project. The guide is structured as individual chapters that can be recorded separately and combined into a comprehensive tutorial.

---

## Chapter 1: Introduction & Overview (3-5 minutes)

### What is the WCB
- Wireless communication between devices
- Serial command routing and bridging
- RC integration capabilities
- Multi-board coordination
    - All Versions are interoperable.  

### Key Features at a Glance
- ESP-NOW wireless (up to 7 WCBs in a network)
- 5 serial ports per board
- Command storage and chaining
- Timer-based sequences
- Maestro servo integration
- Kyber RC support

### What We'll Be Building
- 3-board droid control system
- Multiple Maestro controllers
- RC/Kyber integration
- Mixed device types

### Hardware Versions Overview
- Version 1.0 (LilyGo T7 V1.5)
- Version 2.1, 2.3, 2.4 (Custom boards)
- Version 3.2 (DIY version)
- Pin differences and selection

---

## Chapter 2: Test Bed Setup Explanation (4-6 minutes)

### Physical Layout Overview
- Show complete system diagram
- Explain color coding (yellow=serial, purple=ESP-NOW, red=communication)

### WCB1 (Dome Board)
**Hardware version:** [your version]

**Connected devices:**
- Kyber RC (local configuration)
- Control Board
- MP3 Trigger
- Maestro ID1

**Purpose:** RC input hub with local device control

### WCB2 (Some Place - Central Hub)
**Hardware version:** [your version]

**Connected devices:**
- Maestro ID2
- Direct servo connection
- Servo Controller

**Purpose:** Central servo control and coordination

### WCB3 (Dome Board)
**Hardware version:** [your version]

**Connected devices:**
- Maestro ID3
- Marcduino Clode/Demo
- Servo connection

**Purpose:** Dome control and demo functions

### Network Configuration
- All three boards on same ESP-NOW network
- Wireless mesh topology (all can talk to all)
- Serial connections for local devices
- Power supply setup

### What This Setup Demonstrates
1. Multi-board wireless communication
2. Kyber RC integration (local)
3. Multiple Maestro controllers on different boards
4. Mixed device types (MP3, Marcduino, servos, controllers)
5. Local vs. remote control scenarios
6. Real-world droid control application

### Starting State
- Fresh boards or factory reset
- Ready to configure from scratch

---

## Chapter 3: Initial Configuration (7-9 minutes)

### Factory Reset (Optional)
- `?WCB_ERASE` command
- What gets cleared
- When to use it
- Wait for reboot

### Setting Hardware Versions
- WCB1: `?HW[version]` (e.g., `?HW23`)
- WCB2: `?HW[version]`
- WCB3: `?HW[version]`
- Explain why this matters (pin mappings)
- **Reboot required** - show reboot process

### Assigning Board Numbers
- WCB1: `?WCB1`
- WCB2: `?WCB2`
- WCB3: `?WCB3`
- Show confirmation messages
- **Reboot required**

### Setting System Quantity
- All boards: `?WCBQ3`
- Explains how many boards in the network
- Affects peer discovery

### MAC Address Configuration
- Choose octets for your network (e.g., `0xAA`, `0xBB`)
- All boards: `?M2AA` (second octet)
- All boards: `?M3BB` (third octet)
- Explain why this creates a private network
- Show resulting MAC addresses
- **Reboot required**

### Setting ESP-NOW Password
- Choose secure password
- All boards: `?EPASSyour_password_here`
- Must match on all boards
- Security explanation
- **Reboot required**

### Verify Configuration
- On each board: `?CONFIG`
- Walk through output:
  - Hostname shows correct WCB number
  - Hardware version correct
  - Software version display
  - MAC address matches expected pattern
  - Password stored
  - Serial ports listed (default baud rates)
  - ESP-NOW peers listed

### First Communication Test
- From WCB1: `test message`
- Show it appears on all three boards
- Confirms basic ESP-NOW working

---

## Chapter 4: Serial Port Configuration (8-10 minutes)

### Understanding Your Serial Port Assignments

#### WCB1 Port Map
- Serial1: Maestro ID1 (needs 9600 baud for Pololu protocol) OR Kyber (needs higher baud)
- Serial2: Control Board (determine baud rate)
- Serial3: MP3 Trigger (determine baud rate)
- Serial4: Available
- Serial5: Available

#### WCB2 Port Map
- Serial1: Maestro ID2 (needs 9600 baud)
- Serial2: Servo Controller (determine baud rate)
- Serial3: Direct servo (if applicable)
- Serial4: Available
- Serial5: Available

#### WCB3 Port Map
- Serial1: Maestro ID3 (needs 9600 baud)
- Serial2: Marcduino (determine baud rate)
- Serial3: Direct servo (if applicable)
- Serial4: Available
- Serial5: Available

### Setting Baud Rates

**On WCB1:**
```
?S19600          (or ?MAESTRO_ENABLE if using Maestro on Serial1)
?S2[baud]        (Control Board baud)
?S3[baud]        (MP3 Trigger baud)
```

**On WCB2:**
```
?S19600          (or ?MAESTRO_ENABLE for Maestro)
?S2[baud]        (Servo Controller baud)
```

**On WCB3:**
```
?S19600          (or ?MAESTRO_ENABLE for Maestro)
?S2[baud]        (Marcduino baud)
```

### Broadcast Settings Configuration
- Explain what broadcast means
  - Enabled: commands received by WCB forward to this port
  - Disabled: only direct commands go to this port

**Recommended Settings:**
```
?S10             (Disable broadcast on Maestro ports - prevents echo)
?S21             (Enable if you want Control Board to see all commands)
?S31             (Enable if you want MP3 to see all commands)
```

### Testing Serial Communication

**Test WCB1 Serial1 (Maestro):**
```
;S1[maestro_command]
```
- Show command going to Maestro
- Show servo response

**Test WCB2 Serial2 (Servo Controller):**
```
;S2[controller_command]
```
- Show command execution
- Explain direct serial syntax

**Test broadcast behavior:**
```
test_broadcast
```
- Show which devices respond based on broadcast settings
- Demonstrate isolation with broadcast disabled

### View Configuration
```
?CONFIG
```
- Show all baud rates stored
- Show broadcast settings for each port

---

## Chapter 5: ESP-NOW Wireless Communication (6-8 minutes)

### How ESP-NOW Works
- Peer-to-peer wireless protocol
- No router needed
- Low latency
- Up to 9 WCB boards supported
- MAC-based addressing

### Your Network
- WCB1 ↔ WCB2 ↔ WCB3 (all interconnected)
- Broadcast domain (all boards share messages)
- Password-protected

### Unicast Demonstrations

**From WCB1 to WCB2:**
```
;W2test_to_wcb2
```
- Show message arriving only at WCB2
- Show WCB3 doesn't receive it
- Serial monitor confirms

**From WCB2 to WCB3:**
```
;W3test_to_wcb3
```
- Show selective communication

**From any board to specific target:**
```
;W1command_for_wcb1
```

### Broadcast Demonstrations

**Simple broadcast (no prefix):**
```
broadcast_test
```
- Show all three boards receive simultaneously
- Each board processes based on its configuration

**Broadcast with serial forwarding:**
```
all_boards_message
```
- Show message appearing on serial monitors
- Show which connected devices see it (based on broadcast settings)

### Chaining Unicast and Broadcast
```
;W2message_for_2^broadcast_message^;W3message_for_3
```
- Show command chain execution
- Demonstrates routing flexibility

### Password Security Test
- Change password on one board: `?EPASSwrong_password`
- Try to communicate
- Show rejection in debug mode
- Restore correct password
- Demonstrate importance of matching passwords

### Range Testing (if space permits)
- Move boards apart
- Show maximum reliable distance
- Discuss interference factors
- Note: ESP-NOW typically 200+ meters line of sight

---

## Chapter 6: Command Syntax & Chaining (7-9 minutes)

### Command Delimiter
- View current delimiter: `?CONFIG`
- Default is `^`
- Change if needed: `?D[char]`
- Example changing to `|`: `?D|`

### Basic Command Structure

**Local function (this board only):**
```
?[command]
```
Examples: `?CONFIG`, `?DON`, `?S19600`

**Serial port direct:**
```
;S[port][message]
```
Examples: `;S1test`, `;S2hello`

**Wireless unicast:**
```
;W[board][message]
```
Examples: `;W2test`, `;W3command`

**Wireless broadcast (no prefix):**
```
[message]
```
Example: `test_broadcast`

### Simple Chaining Examples

**Two commands in sequence:**
```
test1^test2
```
- Show both executing
- Show order is preserved

**Three serial ports:**
```
;S1msg1^;S2msg2^;S3msg3
```
- Watch each port receive its message
- Demonstrate parallel routing

### Mixed Command Type Chains

**Local + Serial:**
```
?CONFIG^;S1hello
```
- First shows config
- Then sends to Serial1

**Serial + Wireless:**
```
;S1local_test^;W2remote_test
```
- Local serial command
- Then wireless to WCB2

**Multiple wireless targets:**
```
;W2msg_for_2^;W3msg_for_3^;W1msg_for_1
```
- Show each board receiving its message

**Complex routing example:**
```
;S1local^;W2remote^broadcast^;S3another
```
- Local serial
- Remote wireless
- Broadcast to all
- Another local serial
- Show execution order

### Comment Delimiter
- Use `***` to add notes in commands
- Example:
```
;S1test^***this is ignored^;S2test2
```
- Show comments don't execute
- Useful for documentation

### Practical Examples Using Your Setup

**Trigger servo on WCB2 and WCB3:**
```
;W2[servo_command]^;W3[servo_command]
```

**Sound + Servo:**
```
;S3[mp3_command]^;W2[servo_command]
```
- MP3 on WCB1 plays
- Servo on WCB2 moves

**All Maestros sequence:**
```
;S1[maestro1_cmd]^;W2;S1[maestro2_cmd]^;W3;S1[maestro3_cmd]
```
- Local Maestro ID1
- Remote Maestro ID2 on WCB2
- Remote Maestro ID3 on WCB3

---

## Chapter 7: Stored Commands (7-9 minutes)

### Why Store Commands
- Complex sequences become simple triggers
- Reusable routines
- Shorter command strings
- Documentation and organization
- Can be triggered from RC, serial, or wireless

### Storing a Command

**Simple example:**
```
?CStest1,;S1hello world
```
- Key: `test1`
- Value: `;S1hello world`
- Confirmation message shown

**Complex chain example:**
```
?CSsequence1,;S1cmd1^;W2cmd2^;S3cmd3^;W3cmd4
```
- Entire chain stored under one key

**Using your actual devices:**
```
?CSsound1,;S3play_sound_1
?CSservo_move,;W2[servo_command]
?CSdome_left,;W3;S1[maestro_command]
```

### Listing Stored Commands
```
?CONFIG
```
- Scroll to "Stored Commands" section
- Shows all keys and their values
- Organized list

### Recalling Stored Commands

**Basic recall:**
```
;Ctest1
```
- Executes the stored command
- Same as typing the full command

**From different board:**
- On WCB1: `?CStest,;S1hello`
- On WCB2: `;W1;Ctest`
- WCB1 receives recall command
- Executes its stored command

**Chain with other commands:**
```
;Ctest1^;S2something_else^;Csequence1
```
- Recalls test1, executes it
- Sends to Serial2
- Recalls sequence1, executes it

### Practical Examples

**Store servo routine on WCB2:**
```
?CSmove_routine,;S1[maestro_cmd1]^;T1000,;S1[maestro_cmd2]^;T500,;S1[maestro_cmd3]
```

**Trigger from WCB1:**
```
;W2;Cmove_routine
```
- Shows remote stored command execution

**Store synchronized action:**
```
?CSsync_all,;S1[local_maestro]^;W2;S1[maestro2]^;W3;S1[maestro3]^;S3[mp3_play]
```

**Trigger with one command:**
```
;Csync_all
```
- All three Maestros move
- Sound plays
- Complete choreography from simple trigger

### Erasing Commands

**Erase single command:**
```
?CEtest1
```
- Confirmation shown
- Key removed

**Erase all commands:**
```
?CCLEAR
```
- Warning: removes ALL stored commands
- Use carefully
- Good for fresh start

### Storage Limits
- Maximum 50 stored commands (configurable in code)
- Key length: 15 characters max
- Value length: depends on available NVS space
- Keys stored persistently (survives reboot)

### Best Practices
- Use descriptive key names
- Document complex sequences
- Test before storing
- Keep a backup list of important commands
- Organize by function (servo_, sound_, dome_, etc.)

---

## Chapter 8: Timer Commands (6-8 minutes)

### Timer Syntax
```
;T<milliseconds>,<commands>
```
- Delay in milliseconds (1000ms = 1 second)
- Commands to execute after delay
- Can chain multiple timer groups

### Simple Delay Examples

**2-second delay:**
```
;T2000,test_message
```
- Waits 2 seconds
- Then sends `test_message`
- Show countdown/execution

**Send to specific serial port:**
```
;T1000,;S1delayed_hello
```
- 1 second delay
- Then Serial1 receives message

**Send to specific WCB:**
```
;T3000,;W2delayed_remote
```
- 3 second delay
- Then sends to WCB2

### Multiple Timed Groups

**Sequential delays:**
```
;T1000,cmd1^;T2000,cmd2^;T1500,cmd3
```
- cmd1 executes immediately (1 second after previous, which is start)
- cmd2 executes 2 seconds after cmd1 finishes
- cmd3 executes 1.5 seconds after cmd2 finishes
- Total time: 4.5 seconds

**Servo choreography example:**
```
;T1000,;S1[maestro_pos1]^;T2000,;S1[maestro_pos2]^;T1000,;S1[maestro_home]
```
- Move to position 1
- Wait 2 seconds at that position
- Move to position 2
- Wait 1 second
- Return home

### Combining Timers with Other Commands

**Timer + Serial:**
```
;T1500,;S1delayed_serial^;T1000,;S2another_port
```

**Timer + Wireless:**
```
;T2000,;W2remote_delayed^;T1500,;W3another_remote
```

**Timer + Stored Command:**
```
;T3000,;Cmysequence
```
- 3 second delay
- Then recalls and executes stored command

**Mixed example:**
```
immediate_cmd^;T1000,delayed_cmd^;W2remote^;T2000,;Cstored
```
- immediate_cmd executes right away
- 1 second delay
- delayed_cmd executes
- remote goes to WCB2 immediately
- 2 second delay from previous timer
- stored command recalled and executed

### Practical Demonstrations Using Your Setup

**Servo sequence on multiple boards:**
```
;S1[maestro1_move]^;T1000,;W2;S1[maestro2_move]^;T1500,;W3;S1[maestro3_move]
```
- Maestro ID1 moves (WCB1)
- Wait 1 second
- Maestro ID2 moves (WCB2)
- Wait 1.5 seconds
- Maestro ID3 moves (WCB3)
- Creates wave effect

**Sound + Timed Servo:**
```
;S3[mp3_play]^;T2000,;W2[servo_move]
```
- Sound starts immediately
- 2 seconds later servo moves
- Synchronized audio/movement

**Complete routine with delays:**
```
;S3[sound1]^;T500,;S1[maestro_start]^;T2000,;W2[servo_action]^;T1000,;W3[dome_move]^;T1500,;S1[maestro_home]
```
- Sound effect
- 0.5s later Maestro ID1 starts
- 2s later WCB2 servo acts
- 1s later WCB3 dome moves
- 1.5s later Maestro ID1 returns home
- Total choreographed sequence: 5 seconds

### Stopping Timer Sequences
```
?STOP
```
- Immediately halts any running timer sequence
- Clears pending commands
- Use for emergency stop
- Can be sent from any board
- Good to store as quick-access command

### Timer Limits
- Maximum delay: 1,800,000ms (30 minutes)
- Configurable in code if needed
- System caps excessive delays automatically
- Debug mode shows capping if it occurs

### Best Practices
- Test timing with debug mode on
- Account for servo movement time
- Consider network latency for remote commands
- Store complex sequences for reuse
- Always have a stop command ready

---

## Chapter 9: Maestro Servo Controller Integration (8-10 minutes)

### Maestro Overview
- Pololu Maestro servo controllers
- Serial protocol (9600 or 115200 baud)
- Script-based control
- Multiple servos per controller
- Your setup: 3 Maestros (ID1 on WCB1, ID2 on WCB2, ID3 on WCB3)

### Baud Rate Configuration

**Method 1: Manual baud setting:**
```
?S19600          (or ?S1115200 if Maestro configured for higher)
```

**Method 2: Use helper command:**
```
?MAESTRO_ENABLE
```
- Stores current Serial1 baud
- Sets Serial1 to 115200 (Maestro default)
- Use when temporarily enabling Maestro control

**Restore original baud:**
```
?MAESTRO_DISABLE
```
- Restores Serial1 to saved baud rate
- Use when done with Maestro control

### Maestro Command Syntax
```
;M<maestroID><scriptNumber>
```
- MaestroID: 0-9
  - 0 = broadcast to all Maestros
  - 1-9 = specific Maestro ID
  - 9 = also means local board
- ScriptNumber: 0-127 (script to trigger on Maestro)

### Local Maestro Control

**From WCB1 (trigger local Maestro ID1):**
```
;M1<script>
```
or
```
;M9<script>
```
- Both trigger the Maestro on WCB1
- Script executes immediately
- Show servo movement

**Example scripts:**
```
;M10          (trigger script 0 on Maestro ID1)
;M15          (trigger script 5 on Maestro ID1)
;M915         (also triggers Maestro on local board, script 15)
```

**From WCB2 (trigger local Maestro ID2):**
```
;M2<script>
```
or
```
;M9<script>
```

**From WCB3 (trigger local Maestro ID3):**
```
;M3<script>
```
or
```
;M9<script>
```

### Remote Maestro Control

**From WCB1, control Maestro on WCB2:**
```
;M2<script>
```
- Command sent via ESP-NOW to WCB2
- WCB2's Maestro ID2 executes script
- Show wireless servo control

**From WCB1, control Maestro on WCB3:**
```
;M3<script>
```
- Wireless to WCB3
- Maestro ID3 responds

**From WCB2, control Maestro on WCB1:**
```
;M1<script>
```

**From WCB2, control Maestro on WCB3:**
```
;M3<script>
```

**Any board can control any Maestro remotely**

### Broadcast Maestro Control

**From any board:**
```
;M0<script>
```
- Triggers ALL Maestros simultaneously
- Maestro ID1 on WCB1 executes script
- Maestro ID2 on WCB2 executes script
- Maestro ID3 on WCB3 executes script
- Perfect for synchronized movement

**Example broadcast:**
```
;M03          (all Maestros run script 3)
```
- Show all three servos moving together
- Demonstrates coordination

### Chaining Maestro Commands

**Sequential local and remote:**
```
;M10^;M25^;M37
```
- Local Maestro script 0
- Remote WCB2 Maestro script 5
- Remote WCB3 Maestro script 7
- Executes in order

**With delays for choreography:**
```
;M10^;T1000,;M25^;T1500,;M37
```
- Maestro ID1 moves immediately
- Wait 1 second
- Maestro ID2 moves
- Wait 1.5 seconds
- Maestro ID3 moves
- Creates wave or sequence effect

### Combining with Other Commands

**Maestro + Sound:**
```
;S3[mp3_play]^;M25
```
- Sound plays on WCB1
- Servo moves on WCB2
- Audio/visual synchronization

**Maestro + Timer + Sound:**
```
;M10^;T1000,;S3[mp3_cmd]^;T500,;M25^;T1000,;M37
```
- Complete choreographed sequence
- Multiple boards
- Timed coordination
- Sound effects

### Stored Maestro Sequences

**Store complex routine on WCB1:**
```
?CSwave,;M10^;T500,;M25^;T500,;M37^;T500,;M10
```

**Trigger from any board:**
```
;Cwave                    (if on WCB1)
;W1;Cwave                 (if from WCB2 or WCB3)
```
- Complete sequence executes
- All three Maestros participate

**Store synchronized movement:**
```
?CSall_move,;M03^;T2000,;M08
```
- All Maestros move to position (script 3)
- Wait 2 seconds
- All Maestros return (script 8)

### Practical Demonstrations

**Demo 1: Local Control**
- Connect to WCB1 serial monitor
- Send: `;M10`
- Watch Maestro ID1 servo move
- Send: `;M15`
- Watch different script execute

**Demo 2: Remote Control**
- From WCB1 serial monitor
- Send: `;M25`
- Watch WCB2's Maestro respond
- Emphasize wireless control

**Demo 3: Broadcast Sync**
- From any board
- Send: `;M03`
- Watch all three Maestros move together
- Show perfect synchronization

**Demo 4: Complex Choreography**
```
;M10^;T800,;M25^;T800,;M37^;T800,;M10^;T800,;M25^;T800,;M37
```
- Sequential wave pattern
- Loops through all three Maestros
- Smooth, timed movement

**Demo 5: RC-Triggered Sequence** (preview for next chapter)
- Store command on WCB1
- Trigger via Kyber RC input
- Show remote Maestro response

### Troubleshooting
- If no response: check baud rate matches Maestro config
- If wrong Maestro responds: verify ID numbers
- If delayed response: normal for ESP-NOW + serial processing
- Debug mode shows command routing

---

## Chapter 10: Kyber RC Integration (9-11 minutes)

### What is Kyber
- RC expansion system by Kyber Dynamics
- Translates RC receiver signals to serial commands
- Allows RC control of serial devices
- Integrates with WCB for wireless RC control
- Your setup: Kyber connected to WCB1

### Physical Connection
- Kyber → WCB1 Serial ports (Serial1 and Serial2)
- RC Receiver → Kyber
- Kyber translates RC stick/switch movements to commands
- Commands sent to WCB via serial

### Kyber Configuration Options

**Local Configuration:**
```
?KYBER_LOCAL
```
- Kyber physically connected to THIS board
- Serial1 and Serial2 dedicated to Kyber communication
- Bidirectional bridge established
- Local devices controlled via RC
- Commands also broadcast to other WCBs
- Use on WCB1 (where your Kyber is connected)

**Remote Configuration:**
```
?KYBER_REMOTE
```
- Kyber connected to DIFFERENT board
- Only Serial1 dedicated to Kyber communication
- This board receives wireless Kyber data
- Forwards to local Serial1 (usually Maestro)
- Use on WCB2 and WCB3 to receive from WCB1's Kyber

**Clear Configuration:**
```
?KYBER_CLEAR
```
- Removes Kyber settings
- Returns serial ports to normal operation
- Use when disconnecting Kyber

### Configure Your System

**On WCB1 (where Kyber is connected):**
```
?KYBER_LOCAL
```
- Serial1 and Serial2 now bridge to Kyber
- Status shown in `?CONFIG`

**On WCB2 and WCB3 (receive wireless Kyber data):**
```
?KYBER_REMOTE
```
- Serial1 ready to receive bridged Kyber data
- Maestro can now be controlled via RC on WCB1

**Verify configuration on all boards:**
```
?CONFIG
```
- Shows Kyber location

### Serial Port Behavior with Kyber

**WCB1 with KYBER_LOCAL:**
- Serial1: Kyber bridge (also to Maestro ID1 if connected)
- Serial2: Kyber bridge
- Serial3-5: Normal operation
- Commands from Kyber forward to:
  - Local Serial1 (Maestro ID1)
  - Broadcast via ESP-NOW to WCB2 and WCB3

**WCB2 and WCB3 with KYBER_REMOTE:**
- Serial1: Receives wireless Kyber data
- Serial2-5: Normal operation
- Kyber commands from WCB1 arrive and execute locally

### Direct RC Control Demonstration

**Setup:**
- Kyber programmed with Maestro commands
- RC stick/switch mapped to specific script
- Example: Stick up = script 5, Stick down = script 10

**Test local control (WCB1):**
- Move RC stick up
- Kyber sends command to WCB1
- Maestro ID1 on WCB1 responds
- Show servo movement

**Show serial monitor:**
- See command arriving from Kyber
- See command being processed
- See broadcast to other boards

### Wireless RC Control Demonstration

**Control WCB2's Maestro from RC:**
- Kyber on WCB1 sends command
- WCB1 processes and broadcasts
- WCB2 receives via ESP-NOW
- WCB2's Maestro ID2 executes
- Show remote servo movement

**Control WCB3's Maestro from RC:**
- Same process
- Command routes to WCB3
- Maestro ID3 responds

**Control all Maestros simultaneously:**
- Kyber sends broadcast command (`;M0<script>`)
- All three Maestros respond
- Synchronized RC control

### RC-Triggered Command Sequences

**Store sequence on WCB1:**
```
?CSrc_seq1,;M10^;T1000,;W2;M25^;T1000,;W3;M37^;S3[mp3_play]
```

**Program Kyber to send:**
```
;Crc_seq1
```
when switch is flipped

**Demonstration:**
- Flip RC switch
- WCB1 Maestro moves
- 1 second delay
- WCB2 Maestro moves
- 1 second delay
- WCB3 Maestro moves
- Sound plays
- Complete routine from single RC input

### MP3 Trigger Integration

**Your WCB1 setup:**
- MP3 Trigger on Serial3
- Kyber commands can trigger sounds
- Store sound commands
- Map to RC switches

**Example stored command:**
```
?CSsound1,;S3[mp3_command]
```

**Kyber sends on RC input:**
```
;Csound1
```

**Demonstration:**
- Press RC button
- Sound plays immediately
- Can combine with servo movements

### Control Board Integration

**Your WCB1 setup:**
- Control Board on Serial2 (when not in KYBER_LOCAL mode)
- Note: KYBER_LOCAL dedicates Serial2 to Kyber bridge

**If using Control Board with Kyber:**
- May need to move Control Board to different serial port
- Or use Control Board on different WCB
- Adjust configuration as needed

### Complete Droid Control Example

**Scenario: RC dome rotation with sound**

**Setup:**
1. Kyber programmed to send: `;Cdome_left` on left stick
2. WCB1 stored command:
```
?CSdome_left,;S3[sound_rotate]^;W3;M310^;T2000,;W3;M315
```

**Execution:**
- Move RC stick left
- Sound plays on WCB1 (MP3 Trigger)
- Dome on WCB3 starts rotating (Maestro ID3 script 10)
- 2 seconds later dome stops (script 15)
- All from single RC input

**Demonstrate live:**
- Show RC controller
- Move stick
- Watch sound + dome movement
- Emphasize wireless coordination

### Multi-Board Choreography from RC

**Complex stored sequence:**
```
?CSshow,;M03^;T500,;S3[music_start]^;T1000,;M05^;T2000,;M07^;T1500,;M02^;T1000,;M00
```

**Kyber sends:**
```
;Cshow
```

**Demonstration:**
- RC switch triggers
- All Maestros move (script 3)
- Music starts
- Timed choreography begins
- Multiple servo movements
- Complete "performance" from RC

### Troubleshooting
- If local control works but not remote: check KYBER_REMOTE on receiving boards
- If no response: verify Kyber commands match stored command keys
- If intermittent: check ESP-NOW connection strength
- Debug mode shows all Kyber data flow

### Best Practices
- Store complex sequences rather than sending long commands
- Use descriptive key names (dome_left, sound1, etc.)
- Test individual commands before chaining
- Map frequently-used commands to easy RC inputs
- Keep emergency stop on dedicated switch

---

## Chapter 11: Mixed Device Integration (7-9 minutes)

### Overview
- WCB works with any serial device
- Your setup includes multiple device types
- Each has different command syntax
- WCB routes commands regardless of content

### Device Inventory in Your Setup

**WCB1 Devices:**
- Maestro ID1 (servo controller)
- MP3 Trigger (audio playback)
- Control Board (custom control)
- Kyber (RC interface)

**WCB2 Devices:**
- Maestro ID2 (servo controller)
- Servo Controller (different type)
- Direct Servo connection

**WCB3 Devices:**
- Maestro ID3 (servo controller)
- Marcduino (LED/logic controller)
- Direct Servo connection

### MP3 Trigger (WCB1 Serial3)

**What it is:**
- Audio playback device
- Triggers sound files via serial commands
- Common in droid projects

**Configuration:**
```
?S3[baud_rate]          (set to match MP3 Trigger config)
```

**Command examples:**
```
;S3t01                  (trigger track 1)
;S3t10                  (trigger track 10)
;S3v150                 (set volume to 150)
```

**Broadcast configuration:**
```
?S31                    (enable if you want all boards to trigger sounds)
?S30                    (disable for direct control only)
```

**Demonstration:**
- Direct trigger: `;S3t01`
- Show sound playing
- Remote trigger from WCB2: `;W1;S3t05`
- Show wireless audio control

**Combining with servos:**
```
;S3t01^;W2;M25^;T1000,;W3;M37
```
- Sound starts
- WCB2 servo moves
- 1 second later WCB3 servo moves
- Synchronized audio/movement

**Store common sounds:**
```
?CSscream,;S3t08
?CSwhistle,;S3t12
?CSmusic1,;S3t20
```

### Marcduino (WCB3 Serial2)

**What it is:**
- LED and logic controller
- Common in R2-D2 builds
- Controls dome panels, lights, sounds

**Configuration:**
```
?S2[baud_rate]          (typically 9600 for Marcduino)
```

**Command examples (adjust to your Marcduino):**
```
;S2*ON00                (panel sequence)
;S2*RD01                (random dome movement)
;S2@0T1                 (display text)
```

**Remote control from other boards:**
```
;W3;S2[marcduino_cmd]
```
- From WCB1 or WCB2
- Controls WCB3's Marcduino
- Wireless LED control

**Demonstration:**
- From WCB1: `;W3;S2*ON00`
- Watch WCB3's Marcduino respond
- Show panel movement or LED patterns

**Complex sequence:**
```
?CSshow_lights,;S2*ON00^;T2000,;S2*RD01^;T3000,;S2@0T1
```
- Panel opens
- 2 second delay
- Dome moves randomly
- 3 second delay
- Display text

**Combine with other boards:**
```
;S3t01^;W3;S2*ON00^;T1000,;W2;M25
```
- Sound on WCB1
- Marcduino lights on WCB3
- 1 second delay
- Servo on WCB2
- Complete multi-board effect

### Control Board (WCB1 Serial2)

**What it is:**
- Custom control interface
- Specific to your build
- (Adjust examples to match your actual Control Board commands)

**Configuration:**
```
?S2[baud_rate]
```

**Note on Kyber conflict:**
- KYBER_LOCAL uses Serial2
- If using both Kyber and Control Board:
  - Option 1: Move Control Board to Serial4 or Serial5
  - Option 2: Use Control Board on different WCB
  - Update configuration accordingly

**Example commands (adjust to your board):**
```
;S2[command]
```

**Stored sequences:**
```
?CScontrol1,;S2[specific_command]
```

### Servo Controller (WCB2 Serial2)

**What it is:**
- Servo control board (not Maestro)
- Different command protocol
- (Adjust to your specific controller)

**Configuration:**
```
?S2[baud_rate]
```

**Command examples (adjust to your controller):**
```
;S2[servo_move_command]
;S2[position_command]
```

**Remote control:**
```
;W2;S2[command]
```

**Combine with Maestro:**
```
;W2;S1[maestro_cmd]^;W2;S2[controller_cmd]
```
- Both servo systems on WCB2 work together

### Direct Servo Connections

**WCB2 and WCB3 have direct servos:**
- Connected via servo controller or Maestro
- Commands route through appropriate serial port

**Example on WCB2:**
```
;W2;S1[maestro_to_servo]
```
or
```
;W2;S2[controller_to_servo]
```

### Multi-Device Coordination Examples

**Example 1: Audio + Multiple Servos**
```
;S3t05^;M10^;W2;M25^;W3;M37
```
- Sound on WCB1
- Local servo (Maestro ID1) on WCB1
- Remote servo (Maestro ID2) on WCB2
- Remote servo (Maestro ID3) on WCB3
- All four actions from one command

**Example 2: Timed Multi-Device Sequence**
```
;S3t01^;T500,;W3;S2*ON00^;T1000,;M10^;T1500,;W2;M25^;T1000,;W3;M37
```
- Sound starts
- 0.5s: Marcduino lights (WCB3)
- 1s: Local servo (WCB1)
- 1.5s: Remote servo (WCB2)
- 1s: Remote servo (WCB3)
- Total: 4 second choreographed sequence

**Example 3: RC-Triggered Multi-Device**
- Kyber sends: `;Cbig_show`
- Stored command:
```
?CSbig_show,;S3t20^;W3;S2*ON00^;M03^;T2000,;M05^;T1000,;W3;S2*RD01^;T2000,;M00
```
- Music starts
- Marcduino panels open
- All servos move to position
- 2 second hold
- All servos to second position
- 1 second delay
- Marcduino dome movement
- 2 second delay
- All servos home
- Complete show from RC trigger

**Example 4: Broadcast Coordination**
```
startup_sequence
```
- No prefix = broadcast
- Each board responds based on configuration
- WCB1: triggers local sequence
- WCB2: activates its devices
- WCB3: runs its startup
- Synchronized multi-board initialization

### Device-Specific Tips

**MP3 Trigger:**
- Pre-load sound files in correct slots
- Test volume levels before complex sequences
- Consider fade-in/fade-out commands

**Marcduino:**
- Understand command syntax (*, @, #, etc.)
- Test individual commands before chaining
- Some commands have built-in delays

**Maestro:**
- Pre-program scripts on each controller
- Use script numbers consistently
- Test servo speed and range

**Generic Devices:**
- Identify baud rate requirement
- Understand command termination (CR, LF, none)
- Test with direct serial first
- Then add WCB routing

### Troubleshooting Mixed Devices

**Device doesn't respond:**
- Check baud rate matches device
- Verify correct serial port
- Test with direct USB connection first
- Check command syntax

**Wrong device responds:**
- Verify broadcast settings
- Check if command prefix is correct
- Review serial port assignments

**Intermittent response:**
- Check wiring/connections
- Verify power supply adequate
- Test without other devices (isolate)

**Timing issues:**
- Add delays between commands
- Consider device processing time
- Use debug mode to see timing

---

## Chapter 12: Advanced Configuration (6-8 minutes)

### Debug Mode

**Enable debug:**
```
?DON
```
- Detailed logging enabled
- Shows all command processing
- Displays ESP-NOW send/receive
- Shows serial port activity
- Helps troubleshoot issues

**Debug output includes:**
- Command parsing steps
- Routing decisions
- ESP-NOW messages
- Serial transmission
- Timer execution
- Error messages

**Demonstration:**
- Turn on debug
- Send command: `;W2test`
- Show detailed logging:
  - Command received
  - Parsed as unicast to WCB2
  - ESP-NOW message prepared
  - Sent to WCB2
  - Confirmation

**When to use:**
- Setting up new system
- Troubleshooting communication issues
- Verifying command routing
- Checking timing sequences
- Understanding system behavior

**Disable debug:**
```
?DOFF
```
- Returns to normal logging
- Reduces serial monitor clutter

### Custom Command Identifiers

**Local Function Identifier:**
- Default: `?`
- Used for board configuration commands
- Change if conflicts with device commands

**View current:**
```
?CONFIG
```

**Change identifier:**
```
?LF[new_char]
```

**Example:**
```
?LF!
```
- Now configuration commands use `!` instead of `?`
- `!CONFIG`, `!S19600`, `!DON`, etc.

**Why change:**
- Device uses `?` in its commands
- Personal preference
- Multi-system separation

**Command Character:**
- Default: `;`
- Used for serial/wireless routing
- Change if conflicts

**View current:**
```
?CONFIG
```

**Change character:**
```
?CC[new_char]
```

**Example:**
```
?CC#
```
- Now routing commands use `#` instead of `;`
- `#S1test`, `#W2cmd`, `#M10`, etc.

**Why change:**
- Device uses `;` in its commands
- Preference for different symbol
- Avoid conflicts

**Demonstration:**
- Show current identifiers
- Change both: `?LF!^?CC#`
- Show new syntax: `!CONFIG`, `#S1test`
- Change back: `!LF?^!CC;`
- Verify: `?CONFIG`

### Reading Full Configuration

**Command:**
```
?CONFIG
```

**Output sections:**
1. **Board Identity:**
   - Hostname (Wireless Communication Board X)
   - Hardware version
   - Software version

2. **Serial Settings:**
   - Baud rates for all 5 ports
   - Broadcast enabled/disabled per port
   - Pin assignments (TX/RX for each port)

3. **ESP-NOW Settings:**
   - Current password
   - Station MAC address
   - WCB number
   - System quantity
   - Peer list

4. **Command Settings:**
   - Delimiter character
   - Local function identifier
   - Command character

5. **Stored Commands:**
   - All stored command keys and values
   - Organized list

6. **Kyber Settings:**
   - Location (local/remote/not used)

**Review demonstration:**
- Connect to serial monitor
- Send `?CONFIG`
- Walk through each section
- Explain significance of each setting

### Configuration Backup Strategy

**Manual documentation:**
1. Run `?CONFIG` on each board
2. Copy output to text file
3. Save with board number (WCB1_config.txt)
4. Include date/version

**Key settings to document:**
```
Hardware version: ?HW[version]
WCB number: ?WCB[number]
System quantity: ?WCBQ[qty]
MAC octets: ?M2[oct2], ?M3[oct3]
Password: ?EPASS[password]
Baud rates: ?S1[baud], ?S2[baud], etc.
Broadcasts: ?S10/1, ?S20/1, etc.
Kyber: ?KYBER_LOCAL/REMOTE/CLEAR
```

**Stored commands backup:**
- List all stored commands
- Copy to text file
- Include full command syntax
- Save separately

**Recreating configuration:**
1. Fresh board or after `?WCB_ERASE`
2. Set hardware version first
3. Set board number and reboot
4. Set system quantity
5. Set MAC octets
6. Set password and reboot
7. Set baud rates
8. Set broadcast settings
9. Restore stored commands
10. Set Kyber configuration
11. Verify with `?CONFIG`

**Demonstration:**
- Show saved config file
- Factory reset board: `?WCB_ERASE`
- Restore from documentation
- Verify match with `?CONFIG`

### LED Status Indicators

**Hardware version dependent:**
- Version 1.0: Green LED
- Version 2.x, 3.x: NeoPixel RGB

**Status colors (version 2.x+):**
- **Red**: Boot sequence, serial activity
- **Orange**: Serial output active
- **Green**: ESP-NOW message received
- **Blue (dim)**: Idle/ready state

**Boot sequence:**
- Starts red during initialization
- Changes to blue when ready
- Quick color flashes during activity

**Activity indication:**
- Serial received: Red flash
- Serial sending: Orange flash
- ESP-NOW received: Green flash
- Helps confirm communication

**Troubleshooting with LEDs:**
- No LED: power or hardware issue
- Stuck red: boot problem
- No flashes: no activity detected
- Color patterns show communication type

### NVS Flash Management

**What is NVS:**
- Non-Volatile Storage
- Persistent memory on ESP32
- Survives reboots and power cycles
- Stores all WCB configuration

**What's stored in NVS:**
- Hardware version
- WCB number
- System quantity
- MAC octets
- ESP-NOW password
- Baud rates
- Broadcast settings
- Delimiter character
- Function identifiers
- Stored commands
- Kyber settings

**Complete erase:**
```
?WCB_ERASE
```
- Clears ALL NVS data
- Returns to factory defaults
- Automatic reboot
- Use carefully!

**Warning message shown before erase**

**When to use:**
- Corrupted configuration
- Starting fresh
- Changing board purpose
- Troubleshooting persistent issues
- Before selling/transferring board

**After erase:**
- Board boots with defaults
- Must reconfigure everything
- Restore from backup documentation
- Verify all settings

**Demonstration:**
- Show current config: `?CONFIG`
- Erase: `?WCB_ERASE`
- Watch reboot
- Show default state: `?CONFIG`
- Begin restore process

### Best Practices

1. **Document everything:**
   - Keep config files
   - Note device connections
   - Save command library
   - Date all backups

2. **Test incrementally:**
   - Configure one setting at a time
   - Test before adding complexity
   - Use debug mode liberally
   - Verify each step

3. **Organize stored commands:**
   - Use naming conventions
   - Group by function
   - Document complex chains
   - Keep master list

4. **Regular backups:**
   - Save config monthly
   - Before major changes
   - After adding new commands
   - Version control recommended

5. **Security:**
   - Change default password
   - Use unique MAC octets
   - Document passwords securely
   - Don't share publicly

---

## Chapter 13: Real-World Examples & Troubleshooting (10-12 minutes)

### Example 1: Simple Two-Board Setup

**Scenario:**
- WCB1 with Maestro ID1
- WCB2 with Maestro ID2
- Basic wireless servo control

**Configuration walkthrough:**

**Both boards:**
```
?HW[version]            (set hardware version)
?WCB1 or ?WCB2          (set board numbers)
?WCBQ2                  (2 boards total)
?M2AA                   (shared MAC octet)
?M3BB                   (shared MAC octet)
?EPASSmy_password       (shared password)
?S19600                 (Maestro baud rate)
?S10                    (disable broadcast on Maestro port)
```

**Reboot both boards**

**Test basic communication:**
- From WCB1: `test_message`
- Should appear on WCB2

**Test servo control:**
- From WCB1: `;M10`
- Local Maestro responds
- From WCB1: `;M25`
- Remote Maestro on WCB2 responds

**Store useful command:**
```
?CSsync_move,;M03^;T2000,;M00
```
- Both servos move
- 2 second hold
- Both return home

**Use case:**
- Door panels on droid
- Synchronized opening/closing
- Simple RC trigger

### Example 2: Complete Three-Board Droid System

**Your actual test bed in action**

**Scenario:**
- RC control via Kyber on WCB1
- Three Maestro controllers
- Sound effects (MP3 Trigger)
- LED control (Marcduino)
- Complete droid choreography

**Configuration summary:**
```
WCB1: ?KYBER_LOCAL, Maestro ID1, MP3, Control Board
WCB2: Maestro ID2, Servo Controller
WCB3: ?KYBER_REMOTE, Maestro ID3, Marcduino
```

**Stored Command Library:**

```
?CSdome_left,;S3t15^;W3;M310^;T2000,;W3;M30
?CSdome_right,;S3t15^;W3;M315^;T2000,;W3;M30
?CSpanel_open,;W3;S2*ON00^;T3000,;W3;S2*RD00
?CSbody_wave,;M12^;T500,;W2;M25^;T500,;W3;M37^;T500,;M10
?CSscream_seq,;S3t08^;W3;S2*ON05^;M18^;T1000,;W3;M312
```

**RC Mapping:**
- Left stick: `;Cdome_left`
- Right stick: `;Cdome_right`
- Switch 1: `;Cpanel_open`
- Switch 2: `;Cbody_wave`
- Switch 3: `;Cscream_seq`

**Full Show Routine:**
```
?CSshow_full,;S3t20^;W3;S2*ON00^;Cbody_wave^;T2000,;Cdome_left^;T2000,;Cdome_right^;T1000,;Cpanel_open^;T3000,;W3;S2*RD00^;T2000,;M00^;W2;M20^;W3;M30
```

**Demonstration:**
- Show RC controller
- Trigger individual commands
- Show multi-board response
- Run full show routine
- Emphasize coordination

### Example 3: Troubleshooting Common Issues

#### Issue 1: Boards Not Communicating

**Symptoms:**
- Commands sent but not received
- No response from remote boards
- ESP-NOW seems inactive

**Diagnosis steps:**
1. Check MAC address configuration
   ```
   ?CONFIG
   ```
   - Verify umac_oct2 and umac_oct3 match on all boards
   - Check WCB numbers are unique (1, 2, 3)

2. Check password
   ```
   ?CONFIG
   ```
   - Must be identical on all boards
   - Case sensitive
   - No extra spaces

3. Enable debug mode
   ```
   ?DON
   ```
   - Send test message
   - Look for ESP-NOW send confirmation
   - Check for error messages

4. Verify peer list
   ```
   ?CONFIG
   ```
   - Should show other board MACs
   - Broadcast peer should be present

**Common fixes:**
- Mismatch passwords: `?EPASS[correct_password]` and reboot
- Wrong MAC octets: `?M2XX`, `?M3YY` and reboot
- Wrong WCB number: `?WCB[correct_number]` and reboot
- Wrong system quantity: `?WCBQ[correct_qty]` and reboot

**Demonstration:**
- Intentionally mismatch password on one board
- Show failed communication
- Enable debug to see rejection
- Fix password
- Show successful communication

#### Issue 2: Serial Devices Not Responding

**Symptoms:**
- Command sent but device doesn't respond
- Partial response or garbled data
- Inconsistent behavior

**Diagnosis steps:**
1. Verify baud rate
   ```
   ?CONFIG
   ```
   - Check Serial port baud matches device
   - Common rates: 9600, 57600, 115200

2. Check physical connection
   - TX → RX, RX → TX
   - Ground connected
   - Power supply adequate

3. Test direct serial (bypass WCB routing)
   - Connect device directly to computer
   - Verify device works
   - Note correct baud rate and commands

4. Check broadcast settings
   ```
   ?CONFIG
   ```
   - If enabled, device sees all broadcast commands
   - May cause confusion
   - Disable if not needed: `?S[port]0`

5. Enable debug mode
   ```
   ?DON
   ```
   - Send command: `;S[port]test`
   - Verify command reaches correct serial port
   - Check for transmission errors

**Common fixes:**
- Wrong baud rate: `?S[port][correct_baud]`
- Swapped TX/RX: Check wiring
- Broadcast interference: `?S[port]0` to disable
- Command syntax: Verify device documentation

**Demonstration:**
- Set wrong baud rate on one port
- Show non-response
- Check debug output
- Correct baud rate
- Show successful communication

#### Issue 3: Commands Not Executing

**Symptoms:**
- Command appears received but nothing happens
- Partial command execution
- Unexpected behavior

**Diagnosis steps:**
1. Check command syntax
   - Local function: `?[command]`
   - Serial routing: `;S[port][message]`
   - Wireless: `;W[board][message]`
   - Broadcast: no prefix

2. Verify delimiter
   ```
   ?CONFIG
   ```
   - Default is `^`
   - Must use correct delimiter for chaining
   - Change if needed: `?D[new_delimiter]`

3. Check stored command recall
   - List commands: `?CONFIG`
   - Verify key names match
   - Check for typos

4. Enable debug mode
   ```
   ?DON
   ```
   - See command parsing
   - Identify where execution fails
   - Check for error messages

5. Test components individually
   - Strip complex chain to single command
   - Verify each step works alone
   - Rebuild chain incrementally

**Common fixes:**
- Typo in command: Retype carefully
- Wrong delimiter: Use correct character
- Wrong stored key: `;C[correct_key]`
- Command too long: Break into smaller chains
- Timing issue: Add delays (`;T[ms],`)

**Demonstration:**
- Send command with wrong delimiter: `test1|test2` (using | instead of ^)
- Show single command executes, not both
- Enable debug to see parsing
- Use correct delimiter: `test1^test2`
- Show both execute

#### Issue 4: Intermittent Problems

**Symptoms:**
- Sometimes works, sometimes doesn't
- Unpredictable behavior
- Random failures

**Diagnosis steps:**
1. Check power supply
   - Adequate current for all devices
   - Stable voltage (not brownouts)
   - Check during high activity

2. Check wireless interference
   - Move boards closer together
   - Check for WiFi congestion
   - Try different locations

3. Check command queue overflow
   - Sending too many commands rapidly
   - Queue fills up
   - Commands dropped

4. Check device timing
   - Some devices need processing time
   - Add delays between commands
   - Give time for response

5. Monitor over extended period
   - Enable debug mode
   - Watch for patterns
   - Note when failures occur

**Common fixes:**
- Insufficient power: Upgrade power supply
- Distance too far: Add intermediate board or reduce range
- Too fast: Add `^;T500,` delays between commands
- Queue full: Slow down command rate
- Device timing: Increase delays in sequences

#### Issue 5: Stored Commands Problems

**Symptoms:**
- Stored command doesn't recall
- Wrong command executes
- Command list is empty

**Diagnosis steps:**
1. List all stored commands
   ```
   ?CONFIG
   ```
   - Verify command is actually stored
   - Check key name spelling

2. Check command syntax when storing
   ```
   ?CS[key],[value]
   ```
   - Must have comma separating key and value
   - Key must be 15 characters or less
   - Value should be valid command chain

3. Test stored command immediately after storing
   ```
   ;C[key]
   ```
   - Verify it recalls correctly

4. Check for NVS storage issues
   - Maximum 50 stored commands (default)
   - May be full
   - Clear old commands: `?CE[key]`

**Common fixes:**
- Typo in key: `?CE[old_key]`, then `?CS[correct_key],[value]`
- Key too long: Use shorter key name
- Storage full: `?CCLEAR` or remove unused commands
- Syntax error: Check comma placement

**Demonstration:**
- Store command with typo: `?CStest1;S1hello` (missing comma)
- Show error message
- Correct syntax: `?CStest1,;S1hello`
- Show successful storage
- Recall: `;Ctest1`
- Show execution

### Debug Mode Tips

**What debug mode shows:**
- Command received (source and content)
- Parsing steps (delimiter split, prefix identification)
- Routing decisions (serial port, wireless target)
- ESP-NOW transmission (success/failure)
- Serial transmission
- Timer execution (group delays)
- Error messages

**How to use effectively:**
1. Enable: `?DON`
2. Send single command
3. Watch complete flow
4. Identify where problem occurs
5. Fix specific issue
6. Test again
7. Disable when done: `?DOFF`

**Example debug output walkthrough:**
```
?DON
;W2;S1test
```

Debug shows:
```
Command received from Serial: ;W2;S1test
Parsed as unicast to WCB2
Message content: ;S1test
Preparing ESP-NOW message
Sending to MAC: 02:AA:BB:00:00:02
ESP-NOW send successful
```

On WCB2:
```
ESP-NOW message received
Sender: WCB1
Content: ;S1test
Parsed as serial to port 1
Sending to Serial1: test
```

**Identify normal flow**
**Any deviation indicates problem location**

### General Troubleshooting Workflow

1. **Isolate the problem**
   - Does local command work? (`;S1test`)
   - Does remote work? (`;W2test`)
   - Does chaining work? (`test1^test2`)
   - Does timing work? (`;T1000,test`)

2. **Simplify**
   - Strip complex command to basics
   - Test minimal version
   - Add complexity incrementally

3. **Use debug mode**
   - See actual command flow
   - Identify exact failure point
   - Check error messages

4. **Verify configuration**
   - Run `?CONFIG` on all boards
   - Check matching settings
   - Verify device connections

5. **Document the issue**
   - What were you trying to do
   - What command was sent
   - What happened (or didn't)
   - What debug output showed

6. **Test systematically**
   - Change one variable at a time
   - Verify each change
   - Document what worked

---

## Chapter 14: Tips, Best Practices & Wrap-Up (5-7 minutes)

### Command Organization Strategies

#### Naming Conventions
- Use descriptive, consistent names
- Group by function or location
- Examples:
  ```
  dome_left, dome_right, dome_home
  sound_scream, sound_whistle, sound_music
  servo_wave, servo_sync, servo_home
  light_on, light_off, light_chase
  show_intro, show_main, show_end
  ```

#### Categories
- Motion commands: `move_`, `servo_`, `dome_`
- Audio commands: `sound_`, `music_`, `sfx_`
- Visual commands: `light_`, `panel_`, `led_`
- Sequences: `seq_`, `show_`, `routine_`
- Utility: `home_`, `stop_`, `reset_`

#### Documentation
- Keep external list of all stored commands
- Include full command syntax
- Note which board they're stored on
- Explain what each does
- Update when changes made

#### Master Command File Example
```
=== WCB1 Stored Commands ===
dome_left: ;S3t15^;W3;M310^;T2000,;W3;M30
  - Plays rotation sound
  - Rotates dome left (WCB3 Maestro script 10)
  - Holds 2 seconds
  - Returns to center (script 0)

sound_scream: ;S3t08
  - Plays scream sound (track 8)

servo_wave: ;M12^;T500,;W2;M25^;T500,;W3;M37^;T500,;M10
  - Wave motion across all three boards
  - 500ms between each movement
```

### When to Use Chaining vs. Storage

#### Use Direct Chaining When
- Testing new sequences
- One-time commands
- Adjusting timing on the fly
- Learning command syntax
- Quick iterations

#### Use Stored Commands When
- Frequently used sequences
- Complex multi-board choreography
- RC-triggered actions
- Consistent performance needed
- Command is finalized

#### Hybrid Approach
- Test with direct chaining
- Once perfected, store command
- Use stored command in production
- Update stored command if changes needed

#### Example workflow
```
1. Test: ;S3t01^;T1000,;M10^;T500,;W2;M25
2. Adjust timing: ;S3t01^;T1500,;M10^;T1000,;W2;M25
3. Perfect! Store: ?CSmyshow,;S3t01^;T1500,;M10^;T1000,;W2;M25
4. Use: ;Cmyshow
5. Update if needed: ?CSmyshow,;S3t01^;T2000,;M10^;T1000,;W2;M25
```

### Broadcast vs. Unicast Decisions

#### Use Broadcast When
- All boards should respond
- Coordinated multi-board action
- Emergency stop commands
- System-wide notifications
- Synchronized movements

#### Use Unicast When
- Specific board action
- Targeted device control
- Preventing unwanted responses
- Conserving network bandwidth
- Precise routing needed

#### Examples

**Broadcast scenario:**
```
home_all
```
- All boards return their devices to home position
- Emergency reset
- System initialization

**Unicast scenario:**
```
;W2servo_move
```
- Only WCB2's servo should move
- Doesn't affect other boards
- Precise control

**Mixed scenario:**
```
;S3t01^;M0<script>
```
- Sound plays on local board (WCB1)
- All Maestros execute script (broadcast via ;M0)
- Combines local + broadcast

### Serial Port Broadcast Management

#### Enable Broadcast When
- Device should respond to all incoming commands
- Want device synchronized with system
- Multiple boards control same device type
- Coordinated responses needed

#### Disable Broadcast When
- Device should only respond to direct commands
- Prevent command echo/loops
- Isolate device from general traffic
- Maestro controllers (usually disable to prevent echo)
- Reduce unnecessary device processing

#### Your Setup Recommendations
```
WCB1:
  Serial1 (Maestro): ?S10 (disable - prevent echo)
  Serial2 (Control Board): ?S21 (enable if needs system awareness)
  Serial3 (MP3): ?S30 (disable - direct control only)

WCB2:
  Serial1 (Maestro): ?S10 (disable - prevent echo)
  Serial2 (Servo Controller): ?S20 (disable - direct control)

WCB3:
  Serial1 (Maestro): ?S10 (disable - prevent echo)
  Serial2 (Marcduino): ?S21 (enable if needs system awareness)
```

### Performance Considerations

#### Network Latency
- ESP-NOW typically <10ms
- Add to device processing time
- Factor into timing sequences
- Test actual delays in your setup

#### Command Queue
- Finite queue size (default 20 commands)
- Sending too fast can overflow
- Commands dropped if queue full
- Add small delays between rapid commands

#### Serial Processing
- Devices have processing time
- Some commands take time to execute
- Don't send next command too quickly
- Use timers to pace sequences

#### Power Management
- Multiple devices draw significant current
- Ensure adequate power supply
- Voltage drop can cause issues
- Separate supplies for high-current devices

#### Optimize
- Store frequently-used sequences (faster recall)
- Disable broadcast on ports that don't need it
- Use unicast when broadcast not needed
- Keep command chains reasonable length

### Common Patterns

**Startup Sequence:**
```
?CSstartup,;M00^;W2;M20^;W3;M30^;T1000,;S3t01
```
- All Maestros to home position
- Wait 1 second
- Play startup sound
- Store on all boards
- Execute on boot

**Emergency Stop:**
```
?CSstop_all,;M00^;W2;M20^;W3;M30^;S3v000
```
- All Maestros to safe position
- Mute sound
- Quick access from RC
- Store on all boards

**Status Check:**
```
?CSstatus,?CONFIG
```
- Quick configuration review
- Verify system state
- Troubleshooting helper

**RC Emergency Mapping:**
- Dedicate one RC switch to stop_all
- Quick access in case of issues
- Muscle memory for safety

### Future Features
- Additional serial mapping options
- HTTP client functionality (web control)
- Enhanced Kyber integration
- More sophisticated timing/choreography
- Expanded command storage
- Additional device templates

### Community & Resources

#### GitHub Repository
- Complete source code
- Hardware designs (for DIY versions)
- Detailed documentation
- Issue tracking
- Version history

#### GitHub Wiki
- Command reference
- Setup guides
- Troubleshooting database
- Example configurations
- User contributions

#### Getting Help
- Open GitHub issue for bugs
- Discussion section for questions
- Share your configurations
- Contribute to documentation

#### Contributing
- Report bugs with details
- Suggest features
- Share your use cases
- Help other users
- Contribute code improvements

### Final Demonstration

**Complete System Working Together:**

**Setup:**
- All three boards powered and connected
- RC controller ready
- Multiple devices active
- Camera showing multiple boards

**Demonstration sequence:**

1. **Power up**
   - Show all boards booting
   - LEDs indicate ready state
   - `?CONFIG` on each board confirms setup

2. **Simple communication**
   - Send broadcast: `test_message`
   - Show appearing on all boards

3. **Unicast control**
   - From WCB1: `;W2test_target`
   - Show only WCB2 responds

4. **Local device control**
   - `;S1[maestro_command]`
   - Show servo movement

5. **Remote device control**
   - `;W3;S1[maestro_command]`
   - Show remote servo movement

6. **Stored command**
   - `;Cmyshow`
   - Show complex sequence executing

7. **RC trigger**
   - Flip RC switch
   - Show multi-board choreography
   - Music, servos, lights all coordinated

8. **Emergency stop**
   - RC emergency switch
   - All devices safe position
   - System ready for next command

**Emphasize:**
- Ease of use
- Flexibility
- Reliability
- Scalability
- Real-world application

### Closing Thoughts

#### What We've Covered
- Complete system configuration
- Multi-board communication
- Device integration
- Command storage and chaining
- Timer-based sequences
- RC integration via Kyber
- Troubleshooting strategies
- Best practices

#### Key Takeaways
- WCB provides flexible wireless serial communication
- Easy to configure and use
- Scales from simple to complex projects
- Works with any serial device
- Enables sophisticated droid control
- Active development and community

#### Next Steps
- Download latest firmware from GitHub
- Configure your own system
- Experiment with commands
- Share your projects
- Contribute to community
- Join discussions

#### Thank You
- For watching this comprehensive guide
- For supporting the project
- For your interest in WCB
- Happy building!

### End Screen
- GitHub: [Your GitHub URL]
- Documentation: [Wiki URL]
- Version: 5.5_[date]
- Created by: Greg Hulette

---

## Recording Tips

### Chapter Recording
- Record each chapter separately
- Multiple takes allowed
- Pick best version of each
- Consistent intro/outro

### Visual Aids
- On-screen text for commands
- Highlight serial monitors
- Zoom on hardware when needed
- Split screen for multiple boards

### Audio
- Clear narration
- Explain as you type
- Point out important outputs
- Pause between sections

### Editing
- Speed up long boot times
- Cut mistakes
- Add text overlays for clarity
- Include chapter timestamps

### Test Everything
- Practice demonstrations
- Verify all commands work
- Have backup sequences ready
- Check camera angles

---

## Notes Section

### TODO Items
- [ ] Fill in actual hardware versions for each board
- [ ] Confirm MP3 Trigger baud rate
- [ ] Confirm Marcduino baud rate
- [ ] Confirm Control Board baud rate
- [ ] Verify Maestro script numbers for demos
- [ ] Test all example commands before recording
- [ ] Create visual diagram of test bed
- [ ] Prepare command reference overlay graphic

### Questions to Address
- What is the actual Control Board and what does it do?
- Specific Marcduino commands for your setup?
- What Maestro scripts are pre-programmed?
- Kyber command mappings to RC inputs?
- Specific MP3 track numbers for demos?

### Equipment Checklist
- [ ] 3 WCB boards powered and tested
- [ ] All devices connected and functional
- [ ] RC controller with fresh batteries
- [ ] Camera(s) positioned for multiple angles
- [ ] Lighting adequate for video
- [ ] Computer for serial monitors
- [ ] Backup power supplies
- [ ] Spare cables/connections

---

## Chapter Time Estimates

| Chapter | Topic | Estimated Time |
|---------|-------|----------------|
| 1 | Introduction & Overview | 3-5 min |
| 2 | Test Bed Setup | 4-6 min |
| 3 | Initial Configuration | 7-9 min |
| 4 | Serial Port Configuration | 8-10 min |
| 5 | ESP-NOW Communication | 6-8 min |
| 6 | Command Syntax & Chaining | 7-9 min |
| 7 | Stored Commands | 7-9 min |
| 8 | Timer Commands | 6-8 min |
| 9 | Maestro Integration | 8-10 min |
| 10 | Kyber RC Integration | 9-11 min |
| 11 | Mixed Device Integration | 7-9 min |
| 12 | Advanced Configuration | 6-8 min |
| 13 | Examples & Troubleshooting | 10-12 min |
| 14 | Tips & Wrap-Up | 5-7 min |
| **TOTAL** | | **93-121 minutes** |

**Estimated final video length:** 1.5 - 2 hours