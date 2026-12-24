# AI Agent Development Skill & Engineering Invariants (RFC v2)

This document defines the architectural rules, non-negotiable hardware/software invariants, and verification criteria for AI Agents or developers implementing prototypes (on Raspberry Pi Pico) or production builds (on the 4-layer isolated stamp module) of **ISO-DUART-RP2040**.

---

## 1. Core Architectural Invariants (DO NOT VIOLATE)

### Invariant 1: Native PL022 `SPI0` Slave + `CS_N` Rising-Edge Hardware Reset
* **Rule**: Use RP2040's built-in ARM PL022 **`SPI0`** peripheral (`GPIO 2 = SCK`, `GPIO 3 = RX/MOSI`, `GPIO 4 = TX/MISO`, `GPIO 5 = CSn`) in Slave mode (`SPI_SSPCR1_MS_BITS`).
* **Mandatory Mode Constraint (`CPHA = 1`)**: PL022 Slave **MUST** operate in **SPI Mode 3 (`CPOL=1, CPHA=1`)** or **SPI Mode 1 (`CPOL=0, CPHA=1`)**. Never use Mode 0 (`CPHA=0`) for multi-byte bursts, because PL022 hardware requires `CS_N` to toggle between every byte when `CPHA=0`.
* **Mandatory `CS_N` De-assertion Reset**: Because PL022 does not reset its internal shift register when `CS_N` goes High, `GPIO 5` (`SPI0_CSn`) **MUST** have a high-priority `GPIO_IRQ_EDGE_RISE` ISR executing out of SRAM (`__not_in_flash_func`) that pulses `RESETS_RESET_SPI0_BITS` in `resets_hw->reset` and restores `CR0`, `DMACR`, and `CR1`.
* **Inter-Frame Gap**: Host drivers (Linux DKMS and RTOS) must enforce a minimum **>= 2 us** delay (`cs_change_delay`) between consecutive `CS_N` assertions to allow the `SPI0` hardware reset ISR to complete.

### Invariant 2: 1-Byte Dummy Turnaround on SPI Read Transactions
* **Rule**: Because PL022 uses an 8-deep TX FIFO that cannot be populated until the host's Command Header byte is received and decoded, **all SPI Read frames MUST include 1 Dummy Byte (`0x00`) immediately after Byte 0 (Command Header)**:
  * **Read Frame**: `[Byte 0: Read Cmd (R/W#=1)]` -> `[Byte 1: 0x00 Dummy]` -> `[Byte 2..N+1: Data Bytes 0..N-1]`
  * **Write Frame (No Dummy Needed)**: `[Byte 0: Write Cmd (R/W#=0)]` -> `[Byte 1..N: Data Bytes 0..N-1]`

### Invariant 3: SC16IS752 Base Register Compatibility (`0x00`–`0x0F`) & Extensions (`0x10`–`0x1F`)
* **Rule**: Addresses `0x00` through `0x0F` must preserve exact bit definitions and side effects of the NXP SC16IS752 so the forked Linux `sc16is7xx` DKMS driver operates cleanly.
* **Extension Boundary**: All custom features (512-byte 16-bit FIFO counts, PHY mode switching, 120-ohm termination, slew-rate control, firmware version) **MUST** reside exclusively in extended register addresses `0x10` through `0x1F`.

### Invariant 4: Dual-Core Lock-Free Ring Buffer Ownership
* **Rule**:
  * **Core 0** owns the native `SPI0` Slave ISR/DMA handlers, `GPIO 5` CS-rising reset ISR, USB CDC-ACM stack (if active), register file state, and THVD4431 mode/GPIO control.
  * **Core 1** owns the hard-real-time PL011 UART0 & UART1 hardware FIFO servicing, 512-byte software ring buffer head/tail updates, RS-485 `DIR` (Auto-DE) turn-around, and `MOD_IRQ_N` assertion.
* **Synchronization**: Use single-producer single-consumer (SPSC) lock-free ring buffers with `volatile` indices and `__dmb()` memory barriers. Never disable global interrupts across cores or use blocking mutexes inside Core 1's UART service loop.

### Invariant 5: PL011 Stick Parity for Mark / Space
* **Rule**: Configure RP2040 PL011 `UARTLCR_H` directly for Mark/Space parity:
  * **Mark Parity (fixed 1)**: `SPS = 1, PEN = 1, EPS = 0` (`UARTLCR_H` bits `[7, 2, 1] = [1, 0, 1]`).
  * **Space Parity (fixed 0)**: `SPS = 1, PEN = 1, EPS = 1` (`UARTLCR_H` bits `[7, 2, 1] = [1, 1, 1]`).
* **Unsupported Feature Guard**: Stop bit `1.5` is **not supported** by PL011 hardware. If requested by host LCR, clamp to `2` stop bits and set `STOP15_WARN` in `EXT_STATUS` (`0x16`).

### Invariant 6: RS-485 Auto-DE Turn-Around Safety
* **Rule**: In RS-485 Half-Duplex mode (`PHY_MODE == 0x02`), `DIR` (GPIO 13 for Port A, GPIO 25 for Port B) must remain HIGH until the last stop bit has physically shifted out of the PL011 shift register (`(uart_get_hw(uart)->fr & UART_UARTFR_BUSY_BITS) == 0`), NOT merely when the TX FIFO becomes empty (`TXFE`).

---

## 2. Prototyping vs. Production Adaptation Rule
* When generating code for **Raspberry Pi Pico prototyping** (`docs/05_PICO_PROTOTYPE_GUIDE.md`), allow a compile-time macro (`#define PICO_PROTOTYPE_MODE 1`) that:
  1. Maps `LED_BUILTIN` (`GPIO 25`) to heartbeat/SPI activity instead of Port B `DIR_B` (or remaps `DIR_B` to `GPIO 26`/`27`).
  2. Gracefully ignores missing `THVD4431` mode pins if simple MAX3232/MAX485 transceivers are wired on a breadboard.

---

## 3. Licensing & Attribution Compliance
* Preserve copyright and attribution headers referencing **KUN-YI CHEN** and the **ISO-DUART-RP2040** RFC proposal in all generated source files (`Apache-2.0` for firmware/RTOS code, `GPL-2.0-only` for Linux kernel DKMS code, `CC-BY-4.0` for documentation).
