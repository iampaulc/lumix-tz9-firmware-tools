# Panasonic Lumix DMC-TZ9 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (9,429 functions / 389,383 lines of C)** for the **Panasonic Lumix DMC-TZ9** (v1.10, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `8c9242e0c1f1919154ed367d169659dc`.
  - SHA-256: `ea859a50f782382189cd17edb0a7d170d59ea1044d8c880b4d4273996fe60dcc`.
- **Full C Decompilation Included (`decompiled/tz9_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x77900000`** (`mn10300:LE:32:default`).
  - **9,429 functions** decompiled (**99.98% clean**, **389,383 lines of C**, ~9.41 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/tz9_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77900000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `TZ9__V11.bin` | Official v1.10 firmware image |
| `TZ9_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin tz9_program.elf auto
```
