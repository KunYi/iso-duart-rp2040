# AI Agent Development Skill & Engineering Invariants

This document defines the architectural rules, non-negotiable hardware/software invariants, and verification criteria for AI Agents or developers implementing prototypes (on Raspberry Pi Pico) or production builds (on the 4-layer isolated stamp module) of **ISO-DUART-RP2040**.

---

## 1. Core Architectural Invariants (DO NOT VIOLATE)

### Invariant 1: Galvanic Isolation Between RP2040 and Multiprotocol PHYs
* **Rule**: The galvanic isolation barrier (digital isolators + isolated DC-DC converters) **MUST** sit between the **RP2040 (`GND_HOST` domain)** and the selected **3.3V-compatible multiprotocol transceivers (`GND_ISO_A` / `GND_ISO_B` domains)**.
* **Reason**: Placing RP2040 on the primary host side allows both **Host SPI** (`GPIO 2..5`) and **Host USB 1.1 FS** (`USB_DP`/`USB_DM`) to connect directly to the host processor/IPC without requiring external USB isolators, while also enabling full port-to-port isolation between Channel A and Channel B.

* **PHY selection invariant**: each port must use one integrated device that supports all three physical-layer modes—RS-232, RS-485, and RS-422—and is electrically compatible with the 3.3V design. Do not replace it with a single-protocol transceiver or a multi-chip collection of single-protocol PHYs. See `docs/06_MULTIPROTOCOL_PHY_SELECTION.md`.

### Invariant 2: Native PL022 `SPI0` Slave + `CS_N` Rising-Edge Hardware Reset
* **Rule**: Use RP2040's built-in ARM PL022 **`SPI0`** peripheral (`GPIO 2 = SCK`, `GPIO 3 = RX/MOSI`, `GPIO 4 = TX/MISO`, `GPIO 5 = CSn`) in Slave mode (`SPI_SSPCR1_MS_BITS`).
* **Mandatory Mode Constraint (`CPHA = 1`)**: PL022 Slave **MUST** operate in **SPI Mode 3 (`CPOL=1, CPHA=1`)** or **SPI Mode 1 (`CPOL=0, CPHA=1`)** so continuous multi-byte bursts work under a single `CS_N` assertion.
* **Mandatory `CS_N` De-assertion Reset**: `GPIO 5` (`SPI0_CSn`) **MUST** have a high-priority `GPIO_IRQ_EDGE_RISE` ISR executing out of SRAM (`__not_in_flash_func`) that pulses `RESETS_RESET_SPI0_BITS` in `resets_hw->reset` (~150 ns) and restores `CR0`, `DMACR`, and `CR1`.
* **Inter-Frame Gap**: Host SPI drivers must enforce **>= 2 us** `CS_N` high gap between transactions.

### Invariant 3: 1-Byte Dummy Turnaround on SPI Read Transactions
* **Rule**: All SPI Read frames **MUST** include 1 Dummy Byte (`0x00`) immediately after Byte 0 (Command Header):
  * **Read Frame**: `[Byte 0: Read Cmd (R/W#=1)]` -> `[Byte 1: 0x00 Dummy]` -> `[Byte 2..N+1: Data Bytes 0..N-1]`
  * **Write Frame**: `[Byte 0: Write Cmd (R/W#=0)]` -> `[Byte 1..N: Data Bytes 0..N-1]`

### Invariant 4: Dual USB Architecture (`TinyUSB`) — Driverless Composite vs. Custom USB Driver
* **Rule**: When USB is active, RP2040 firmware supports two distinct USB architectures selected via `USB_PERSONALITY` (`0x18`) in non-volatile flash (keeping endpoint usage compact within RP2040's 16-endpoint hardware limit):
  1. **Zero-Driver Composite Mode (`0x00`: `2x CDC-ACM + HID` OR `0x01`: `2x CDC-ACM + WinUSB`)**:
     * Retains standard OS-built-in **USB CDC-ACM** interfaces for Channel A & B serial streams so no kernel driver is needed for data transfer.
     * Adds **only ONE** sideband control interface—either **USB HID** (`0x00`, default, works cross-platform via `hidapi`) or **WinUSB / WebUSB** (`0x01`, via MS OS 2.0 Descriptors, works via `libusb`/`WinUSB`)—to read/write registers `0x00`–`0x1F` (PHY mode, 120R termination, Mark/Space parity, 512B FIFO stats). Never bundle HID and WinUSB together simultaneously.
  2. **Standalone Custom USB Driver Mode (`0x02`: `Vendor-Specific Class 0xFF`)**:
     * Replaces CDC-ACM entirely with a dedicated Vendor-Specific USB interface (`bDeviceClass = 0xFF`) with Bulk IN/OUT endpoints for Channel A & B, an Interrupt IN status endpoint, and EP0 Vendor Control transfers mapped directly to registers `0x00`–`0x1F`, paired with the custom Linux DKMS USB TTY driver (`iso_duart_usb.ko`).

### Invariant 5: SC16IS752 Base Register Compatibility (`0x00`–`0x0F`) & Extensions (`0x10`–`0x1F`)
* **Rule**: Keep `0x00`–`0x0F` compatible with SC16IS752; place all custom 512-byte FIFO counts, THVD4431 PHY controls, and USB personality settings in `0x10`–`0x1F`.

### Invariant 6: Dual-Core Lock-Free Ring Buffer Ownership & PL011 Hardware Rules
* **Rule**:
  * **Core 0** owns `SPI0` Slave, `GPIO 5` CS-rising reset ISR, `TinyUSB` task loop, register file (`0x00`–`0x1F`), and multiprotocol PHY control pins.
  * **Core 1** owns hard-real-time PL011 `UART0` & `UART1` FIFO servicing, 512B SPSC lock-free ring buffers, RS-485 `DIR` (Auto-DE) turn-around (`UARTFR_BUSY == 0` + `DE_HOLD_US`), and `MOD_IRQ_N` (`GPIO 6`).
  * **Mark/Space Parity**: Configure PL011 `UARTLCR_H` `SPS` (bit 7) directly. Clamp unsupported `1.5` stop bits to `2` stop bits and set `STOP15_WARN` (`0x16[0]`).

---

## 2. Licensing & Attribution Compliance
* Preserve copyright and attribution headers referencing **KUN-YI CHEN** and the **ISO-DUART-RP2040** RFC proposal in all generated source files (`Apache-2.0` for firmware/RTOS/user-space tools, `GPL-2.0-only` for Linux kernel DKMS code, `CC-BY-4.0` for documentation).
