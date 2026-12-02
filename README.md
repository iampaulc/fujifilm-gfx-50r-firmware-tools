# Fujifilm GFX-50R — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm GFX-50R** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `GXUP0002.DAT` (v3.17, 53.54 MB)
- **SHA-256**: `fdee77287b64f789da8e1b552caa3ccb45f8f2409adafc9e05811932d0871296`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb71000` | `0xd55ab0` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x4b025c.bin` | `0x4b025c` | 32-bit | `0x1664000` | `0x1670fe0` | 1 | `decompiled/stream_01_0x4b025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info GXUP0002.DAT
node open-camera-firmware.mjs unpack GXUP0002.DAT unpacked/
```
