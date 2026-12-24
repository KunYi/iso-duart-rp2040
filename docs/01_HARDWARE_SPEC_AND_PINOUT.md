# 01. Hardware Specification, 4-Layer PCB Stackup & Pinout (Proposed)

> **Status**: RFC Hardware Specification (Pre-Layout). Suitable for carrier board planning and BOM review.

## 1. Module Architecture & BOM Summary
The production target is a **connectorless 4-layer SMD Castellated Stamp Module** (1.27 mm pitch half-holes). External connectors (DB9, RJ45, or 3.81 mm Euro-style terminal blocks) and surge TVS diodes reside on the carrier board.

### Proposed Bill of Materials (BOM)
| Designator | Part Number | Package | Function | Domain |
| :--- | :--- | :--- | :--- | :--- |
| **U1** | `RP2040` | QFN-56 (7x7mm) | Dual-Core Cortex-M0+ Protocol & FIFO Bridge | Isolated (`ISO_3V3`) |
| **U2** | `W25Q16JVUXIQ` | USON-8 (2x3mm) | 16-Mbit QSPI Flash for RP2040 Firmware | Isolated (`ISO_3V3`) |
| **Y1** | `ABM8-12.000MHZ` | SMD-3225 | 12.000 MHz Crystal Oscillator (±10 ppm) | Isolated (`ISO_3V3`) |
| **U3** | `TI ISO7762DWR` | SOIC-16 Wide | 6-Channel Digital Isolator (4 Fwd / 2 Rev, 100 Mbps, 5kVrms) | Barrier (`HOST` <-> `ISO`) |
| **PS1** | `TI UCC12050` or `Mornsun B0303S-1WR3` | SOIC-16 / SIP-4 | Isolated DC-DC Converter (`3.3V` -> `ISO_3V3`, >= 1W / 300mA) | Barrier (`HOST` <-> `ISO`) |
| **U4, U5** | `TI THVD4431RGER` (or `THVD4431A`) | VQFN-40 (6x6mm) | Dual Multiprotocol Transceivers (RS-232 3T/5R, RS-485/422, 120R Term) | Isolated (`ISO_3V3`) |

---

## 2. 4-Layer PCB Stackup & Isolation Layout Rules

### Recommended 4-Layer Stackup
* **Layer 1 (Top Signal)**: Component placement (`U1`–`U5`, `PS1`), high-speed SPI routing (`<= 20 MHz`), QSPI Flash lines (keep `< 15 mm`), USB differential pair (`90 ohm` diff impedance).
* **Layer 2 (GND Plane)**: Split into two non-overlapping copper pours: **`GND_HOST`** (left side) and **`GND_ISO`** (right side), separated by a strict **>= 4.0 mm (up to 6.0 mm)** copper keepout moat across all 4 layers.
* **Layer 3 (Power Plane)**: Split into **`VCC_3V3`** (left) and **`ISO_3V3`** (right), respecting the exact same isolation moat boundary.
* **Layer 4 (Bottom Signal)**: UART0/UART1 bus routing from RP2040 to `THVD4431` #A/#B, Modem GPIO lines, and bottom castellated solder pads.

---

## 3. Internal Netlist Connections

### A. Isolation Barrier (`HOST` <-> `ISO7762` <-> `RP2040 Native SPI0`)
| Signal | Direction | Host Stamp Pin | ISO7762 Primary | ISO7762 Secondary | RP2040 Pin (`SPI0` Mux) | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SPI_SCK` | Host -> Mod | `H_SCK` | Pin 2 (`INA`) | Pin 15 (`OUTA`) | **GPIO 2** (`SPI0_SCK`) | 22R series damping resistor on `OUTA` |
| `SPI_MOSI` | Host -> Mod | `H_MOSI` | Pin 3 (`INB`) | Pin 14 (`OUTB`) | **GPIO 3** (`SPI0_RX`) | Native PL022 Slave MOSI input |
| `SPI_CS_N` | Host -> Mod | `H_CS_N` | Pin 4 (`INC`) | Pin 13 (`OUTC`) | **GPIO 5** (`SPI0_CSn`) | Hardware CSn + **Rising-Edge GPIO IRQ** |
| `MOD_RST_N` | Host -> Mod | `H_RST_N` | Pin 5 (`IND`) | Pin 12 (`OUTD`) | **RUN** | 10kR pull-up to `ISO_3V3` on `RUN` |
| `SPI_MISO` | Mod -> Host | `H_MISO` | Pin 6 (`OUTE`) | Pin 11 (`INE`) | **GPIO 4** (`SPI0_TX`) | Native PL022 Slave MISO output (weak pull-down) |
| `MOD_IRQ_N` | Mod -> Host | `H_IRQ_N` | Pin 7 (`OUTF`) | Pin 10 (`INF`) | **GPIO 6** | Active-low interrupt output |

### B. RP2040 <-> Port A (`U4: THVD4431 #A`) & Port B (`U5: THVD4431 #B`)
| Function | Port A GPIO | Port B GPIO | THVD4431 Pin | Electrical Notes |
| :--- | :--- | :--- | :--- | :--- |
| `TXD` | **GPIO 0** (`UART0_TX`) | **GPIO 20** (`UART1_TX`) | Pin 3 (`L3`) | RS-232 TXD / RS-485 DI / RS-422 TXD |
| `RXD` | **GPIO 1** (`UART0_RX`) | **GPIO 21** (`UART1_RX`) | Pin 2 (`L2`) | RS-232 RXD / RS-485 RO / RS-422 RXD |
| `RTS` | **GPIO 7** (`UART0_RTS`) | **GPIO 22** (`UART1_RTS`) | Pin 4 (`L4`) | Hardware RTS output (RS-232 mode) |
| `CTS` | **GPIO 8** (`UART0_CTS`) | **GPIO 23** (`UART1_CTS`) | Pin 1 (`L1`) | Hardware CTS input (10kR pull-up) |
| `DTR` | **GPIO 9** | **GPIO 17** | Pin 6 (`L6`) | Emulated DTR output |
| `DSR` | **GPIO 10** | **GPIO 18** | Pin 5 (`L5`) | Emulated DSR input (Edge IRQ) |
| `DCD` | **GPIO 11** | **GPIO 19** | Pin 7 (`L7`) | Emulated DCD input (Edge IRQ) |
| `RI` | **GPIO 12** | **GPIO 24** | Pin 8 (`L8`) | Emulated RI input (Edge IRQ) |
| `DIR` | **GPIO 13** | **GPIO 25** | Pin 12 (`DIR`) | `1`=Driver Enable (RS-485 Auto-DE / RS-422), `0`=RX Enable |
| `MODE0` | **GPIO 14** | **GPIO 26** | Pin 14 (`MODE0`) | PHY mode select bit 0 (`MODE2` Pin 13 tied to `GND_ISO`) |
| `MODE1` | **GPIO 15** | **GPIO 27** | Pin 15 (`MODE1`) | PHY mode select bit 1 |
| `TERM` | **GPIO 16** | **GPIO 28** | Pin 17 (`TERM`) | `1`=Enable internal 120R termination |

* **GPIO 29**: Shared `SLR` (Pin 11) slew-rate limit control across both transceivers.

---

## 4. Castellated Stamp Module Edge Pinout (32 Pins Total)
* **Left Edge (`GND_HOST`, 8 Pins)**: `VCC_3V3`, `GND_HOST`, `H_CS_N`, `H_SCK`, `H_MOSI`, `H_MISO`, `H_IRQ_N`, `H_RST_N`.
* **Right Edge (`GND_ISO`, 18 Pins = 9 per Port)**:
  * `P_1` (`R1`): RS-232 `TXD` / RS-485 `DATA- (B)` / RS-422 `TX- (Z)`
  * `P_2` (`R2`): RS-232 `RTS` / RS-485 `DATA+ (A)` / RS-422 `TX+ (Y)`
  * `P_3` (`R3`): RS-232 `RXD` / RS-422 `RX+ (A)`
  * `P_4` (`R4`): RS-232 `CTS` / RS-422 `RX- (B)`
  * `P_5`..`P_8` (`R5`..`R8`): RS-232 `DSR`, `DTR`, `DCD`, `RI`
  * `P_9`: `GND_ISO`
* **Auxiliary Edge (`GND_ISO`, 6 Pins)**: `ISO_3V3_OUT`, `GND_ISO`, `USB_DP`, `USB_DM`, `SWDIO`, `SWCLK`.
