# Nikon 1 V3 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Nikon 1 container decryption (`0x20` plaintext spaces + 3-table XOR with 512-entry `T3`), module + package CRC-16 (`0x1021`) verification, bit-for-bit repacking, and **Ghidra 12.2 C decompilation (20627 functions)** for the **Nikon 1 V3** (`V3__0112.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL** — bit-for-bit verified `unpack` / `repack` with module + package CRC-16 regeneration
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `V3__0112.bin` (23.80 MB)
- **SHA-256**: `953dcadc0988d8b974c52d5cf2abba92591e44b83713c3a032b33422b1eea352`
- **Modules**: `ax1250a_11200.bi`, `bx1250b_11200.bi`, `_wma_ver01.00.00`
- **Ghidra 12.2 Decompilation**: **20627 functions** exported (`decompiled/ax1250a_11200.c.gz`).

## Quick Usage

```bash
node open-camera-firmware.mjs info V3__0112.bin
node open-camera-firmware.mjs unpack V3__0112.bin unpacked/
node open-camera-firmware.mjs --brand nikon repack unpacked/ V3__0112_custom.bin
```
