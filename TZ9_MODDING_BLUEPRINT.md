# Panasonic Lumix DMC-TZ9 - Reverse Engineering & Modding Blueprint

- **Firmware**: `TZ9__V11.bin` (v1.10, 10290688 bytes)
- **MD5**: `8c9242e0c1f1919154ed367d169659dc` (verified)
- **SHA-256**: `ea859a50f782382189cd17edb0a7d170d59ea1044d8c880b4d4273996fe60dcc`
- **SDRAM VMA**: `0x77900000`
- **Ghidra 12.2 C**: **9,429 functions** (99.98% clean, 389,383 lines, 9.41 MB)

## Partitions (14)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x458000` (4448 KB) | `0x00010000` |
| `02` | `storage` | `0x45c600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x45c600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x45e600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x460600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x463600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x468600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x478600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x4a0600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x6e0600` | `0x280000` (2560 KB) | `0x00888000` |
| `11` | `ninsho_fc1` | `0x960600` | `0x4000` (16 KB) | `0x01234000` |
| `12` | `ninsho_fc2` | `0x964600` | `0x1c000` (112 KB) | `0x01238000` |
| `13` | `frame_pack` | `0x980600` | `0x50000` (320 KB) | `0x01254000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: TZ9 v1.10 ===
Partitions: 14
Program VMA (detected): 0x77900000
Free Code Cave (0xFF) : 0x42b494..0x457fff (178.9 KB)
  DMC-          -> 0xff10:"DMC-TZ9", 0x29cca4:"DMC-GF1"
  .upd          -> 0x2d6607:"A:\\TZ9e.upd", 0x2d6612:"A:\\TZ9.upd"
  .AHX          -> 0x2d661b:"\\TZ9.AHX", 0x2d6625:"\\TZ9E.AHX"
  FIRMWARE.BIN  -> 0x2ad119:"B:\\FIRMWARE.BIN", 0x2ad129:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2ad0fb:"wB:\\ROMDATA.BIN", 0x2ad10a:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x280d33:"wB:\\SETUP.ADJ", 0x280d41:"A:\\SETUP.ADJ"
  .RW2          -> 0x2b1636:".RW2", 0x2d6728:".RW2"
  .RAW          -> 0x2b163c:".RAW", 0x2d6722:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xf6f58
```
