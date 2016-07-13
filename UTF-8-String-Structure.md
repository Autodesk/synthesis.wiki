**Format**:
- [EInt7] Byte length
- [.....] UTF-8 Encoded Bytes

The 1-4 byte integer is least significant byte first, with 7 contributing bits and 1 flag bit per byte.
- Read a single byte
- The lowest seven bits (0x7F) of that byte are contributed to the value.
- If the highest bit (0x80) is set and less than four bits have been read then repeat.

Examples:
- 1 -> 0x01
- 128 -> 0x80 0x01
- 255 -> 0xFF 0x01
- 4112 -> 0x90 0x10
- 65535 -> 0xFF 0xFF 0x03

Pseudocode:
```
int value = 0;
for (int len = 0; len < 4; len++) {
	byte chunk = ReadByte();
	value |= (chunk & 0x7F) << (7 * len);
	if ((chunk & 0x80) == 0)
		break;
}
```