# Copilot & Workspace Instructions: ISO-DUART-RP2040

You are assisting in prototyping or extending **ISO-DUART-RP2040**, an open RFC architecture for a 4-layer isolated castellated stamp module (and Raspberry Pi Pico prototype) bridging Host USB/SPI to dual multiprotocol UARTs.

## Mandatory References
- Read `AGENT_SKILL.md` before generating firmware, user-space tools, or Linux DKMS / RTOS driver code.
- Hardware pin mappings and UART-side isolation topology are defined in `docs/01_HARDWARE_SPEC_AND_PINOUT.md` (Stamp Module) and `docs/05_PICO_PROTOTYPE_GUIDE.md` (Pi Pico).
- SPI Mode 3 + Dummy Byte protocol, USB Control Endpoint commands, and register definitions are locked in `docs/02_REGISTER_MAP_AND_PROTOCOL.md`.

## Key Coding Constraints
1. **UART-Side Isolation**: RP2040 sits in `GND_HOST` domain (direct SPI & USB to host); digital isolators sit between RP2040 and `THVD4431` transceivers.
2. **Native PL022 `SPI0` Slave**: Use hardware `SPI0` (`GPIO 2..5`) in **SPI Mode 3 (`CPOL=1, CPHA=1`)** with a `GPIO 5` rising-edge ISR pulsing `RESETS_RESET_SPI0_BITS` in `resets_hw->reset`, plus 1 dummy byte on SPI reads.
3. **USB Personalities**: Support `2x CDC-ACM + HID` (`0x00`), `2x CDC-ACM + WinUSB` (`0x01`), or `Standalone Custom Vendor USB` (`0x02`, for Linux DKMS TTY driver).
4. **License Headers**: Include `SPDX-License-Identifier: Apache-2.0` on RP2040/RTOS/CLI code and `SPDX-License-Identifier: GPL-2.0-only` on Linux kernel driver files.
