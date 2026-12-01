# fujifilm-gfx-50r-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm GFX-50R** (`GXUP0002.DAT`, v3.17).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **GFX-50R** |
| **Processor** | Unknown |
| **Firmware File** | `GXUP0002.DAT` (v3.17, 53.54 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `fdee77287b64f789da8e1b552caa3ccb45f8f2409adafc9e05811932d0871296` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb71000` | `0xd55ab0` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x4b025c.bin` | `0x4b025c` | 32-bit | `0x1664000` | `0x1670fe0` | 1 | `decompiled/stream_01_0x4b025c.c.gz` |

## Usage

Inspect or unpack your own official `GXUP0002.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info GXUP0002.DAT
node open-camera-firmware.mjs unpack GXUP0002.DAT unpacked/
```
