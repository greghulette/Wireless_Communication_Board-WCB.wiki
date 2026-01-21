#  Checksum Verification

**Format:** `?CHK[checksum]`

**Example:** `?D%^?LF?^?CC;^?S19600^?CHK1A2B3C4D`

### Description
The `?CHK` command validates the integrity of command chains using CRC32 checksums. When the WCB encounters `?CHK` in a command chain, it calculates the checksum of all commands **before** it and compares against the provided value.

### How It Works
1. Parse and execute commands in the chain sequentially
2. When `?CHK` is reached, calculate CRC32 of all previous commands in the chain
3. Compare calculated checksum with provided value
4. **Match**: ✓ Print "Checksum VERIFIED" and continue processing remaining commands
5. **Mismatch**: ✗ Print "Checksum FAILED" and **abort** - remaining commands are discarded

### Use Cases
- **Configuration scripts**: Verify long command chains weren't corrupted during copy/paste
- **Stored commands**: Validate complex sequences before execution
- **Remote updates**: Ensure commands transmitted over unreliable channels arrived intact
- **Backup restoration**: Automatically included by `?BACKUP` to protect against data corruption

### Example Usage

**Simple verification:**
```
?S19600^?S211520^?S39600^?CHK4B8F21A3
```

**With commands after checksum:**
```
?HW24^?M200^?CHK12345678^?REBOOT
```
If checksum passes, the `?REBOOT` command executes. If it fails, the reboot is skipped.

### Calculating Checksums

**Online:**
- Visit [crccalc.com](https://crccalc.com)
- Copy your command chain **without** the `^?CHK` portion
- Select "CRC-32" algorithm
- Use the generated 8-character hex value
- Use the value in the CRC-32/ISO-HDLC row

**Python:**
```python
import binascii
commands = "?HW24^?M200^?M301^?D%"  # Your commands without ^?CHK
checksum = binascii.crc32(commands.encode()) & 0xFFFFFFFF
print(f"^?CHK{checksum:08X}")
```

**Linux/Mac Terminal:**
```bash
echo -n "?HW24^?M200^?M301" | crc32
```

### Important Notes
⚠️ **Critical rules:**
- Checksum is calculated on the **exact text** before `?CHK` - character-for-character match required
- Include delimiters in your calculation (e.g., `^` characters)
- Do NOT include the `?CHK` command itself in the calculation
- Checksums are case-insensitive hex (8 characters: 0-9, A-F)
- If checksum fails, **all remaining commands in the chain are discarded** as a safety measure

### When to Use
✅ **Use checksums when:**
- Pasting long configuration chains
- Storing critical command sequences
- Transmitting commands over potentially unreliable connections
- You want to detect accidental modifications

❌ **Skip checksums when:**
- Testing single commands interactively
- Commands are short and easy to verify visually
- Performance is critical (minimal overhead, but adds parsing time)

### Related Commands
- `?BACKUP` - Automatically generates command chains with checksums
- `?CS` - Store command sequences (can include `?CHK` for validation)
- `?CONFIG` - View current configuration

### Technical Details
- **Algorithm**: CRC32 (IEEE 802.3 polynomial: 0xEDB88320)
- **Same as**: ZIP files, Ethernet frames, PNG images
- **Output**: 32-bit value displayed as 8-character hexadecimal


---
**Navigation:** [← PWM Passthrough](PWM-Passthrough) | [Home](Home) | [Kyber Support →](Kyber-Support)