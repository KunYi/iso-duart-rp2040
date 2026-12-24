# Copilot & Workspace Instructions: ISO-DUART-RP2040 (RFC)

You are assisting in prototyping or extending **ISO-DUART-RP2040**, an open RFC architecture for a 4-layer isolated castellated stamp module (and Raspberry Pi Pico prototype) bridging USB/SPI to dual multiprotocol UARTs.

## Mandatory References
- Read `AGENT_SKILL.md` before generating firmware or Linux DKMS / RTOS driver code.
- Hardware pin mappings are defined in `docs/01_HARDWARE_SPEC_AND_PINOUT.md` (Stamp Module) and `docs/05_PICO_PROTOTYPE_GUIDE.md` (Pi Pico).
- SPI Mode 3 + Dummy Byte protocol and register definitions are locked in `docs/02_REGISTER_MAP_AND_PROTOCOL.md`.

## Key Coding Constraints
1. **Native PL022 `SPI0` Slave**: Use hardware `SPI0` (`GPIO 2..5`) in **SPI Mode 3 (`CPOL=1, CPHA=1`)** with a `GPIO 5` rising-edge ISR that pulses `RESETS_RESET_SPI0_BITS` in `resets_hw->reset`.
2. **SPI Read Dummy Byte**: Every SPI read transaction sends `[CmdByte, 0x00]` before clocking in response bytes.
3. **SC16IS752 Compatibility**: Keep registers `0x00`..`0x0F` compliant with Linux `drivers/tty/serial/sc16is7xx.c`. Put 512-byte FIFO counts and THVD4431 PHY mode controls in `0x10`..`0x1F`.
4. **License Headers**: Include `SPDX-License-Identifier: Apache-2.0` on RP2040/RTOS code and `SPDX-License-Identifier: GPL-2.0-only` on Linux kernel driver files.
