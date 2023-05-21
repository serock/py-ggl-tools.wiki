# Binary File Format

The `paramconfig`, `fw_update`, and `bin_update` files contain a binary image preceded by a 32-byte header. 

## Header Format

The following table depicts the layout of the header fields:

| Header Bytes | Field Description |
|:---:|---|
| 0 &ndash; 3 | Unknown |
| 4 &ndash; 7 | Number of bytes in binary image |
| 8 &ndash; 11 | Unknown |
| 12 &ndash; 15 | CRC-32 of image |
| 16 &ndash; 19 | `paramconfig` version (in `paramconfig` file only) |
| 20 &ndash; 23 | Unknown |
| 24 &ndash; 27 | Unknown |
| 28 &ndash; 31 | CRC-32 of header bytes 0 &ndash; 27 |

The known fields are unsigned 32-bit integers represented in little-endian format.<br />
For `bin_upgrade` and `paramconfig` files, the CRC-32 algorithm uses an initial value of `0`.<br />
For `fw_upgrade` files, the CRC-32 algorithm uses an initial value of `0xffffffff`.
