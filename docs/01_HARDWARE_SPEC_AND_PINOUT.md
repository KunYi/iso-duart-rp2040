# 01. Hardware Specification, UART-Side Isolation & Pinout (Proposed)

> **Status**: RFC Hardware Specification (Pre-Layout). Suitable for carrier board planning and BOM review.

## 1. Architectural Rationale: Isolation Between RP2040 and Multiprotocol Transceivers
In **ISO-DUART-RP2040**, the **RP2040 resides on the Host Primary Side (`GND_HOST`)**, while the galvanic isolation barrier sits **between the RP2040 UART/GPIO pins and the `THVD4431` multiprotocol transceivers**:

```text
[Host Primary Domain: VCC_3V3 / GND_HOST]  │  [Isolated Field Domains: ISO_3V3_A/B / GND_ISO_A/B]
                                           │
Host SPI / USB ──► RP2040 (U1) ────────────┼──► Digital Isolators (Port A) ──► Multiprotocol PHY #A ──► Bus A
                   + QSPI Flash (U2)       │    + Isolated DC-DC A (PS1)
                                           │
                                           ├──► Digital Isolators (Port B) ──► Multiprotocol PHY #B ──► Bus B
                                           │    + Isolated DC-DC B (PS2)
```

### Why This Topology Excels
1. **Direct Host USB Connectivity**: Industrial PCs and Linux gateways can plug directly into `USB_DP`/`USB_DM` on the stamp module without needing an external USB isolator IC.
2. **Direct High-Speed Host SPI**: Host MCUs connect directly to RP2040 `SPI0` without isolator propagation delay skewing 20 MHz SPI clock edges.
3. **True 3-Way Isolation (Host <-> Port A <-> Port B)**: Using two independent isolated DC-DC converters (`PS1`, `PS2`) and two isolator banks isolates Port A and Port B from each other as well as from the Host.

---

## 2. Proposed Bill of Materials (BOM)
| Designator | Part Number | Package | Function | Domain |
| :--- | :--- | :--- | :--- | :--- |
| **U1** | `RP2040` | QFN-56 (7x7mm) | Dual-Core Cortex-M0+ USB/SPI Protocol & 512B FIFO Engine | Primary (`VCC_3V3`) |
| **U2** | `W25Q16JVUXIQ` | USON-8 (2x3mm) | 16-Mbit QSPI Flash for RP2040 Firmware | Primary (`VCC_3V3`) |
| **Y1** | `ABM8-12.000MHZ` | SMD-3225 | 12.000 MHz Crystal Oscillator (±10 ppm) | Primary (`VCC_3V3`) |
| **U3, U4** | `2x TI ISO7762DWR` (or `ISO7760`+`ISO7762`) | SOIC-16 / QSOP-16 | 12-Channel Digital Isolation for Port A (`8 Fwd / 4 Rev`) | Barrier (`HOST` <-> `ISO_A`) |
| **U5, U6** | `2x TI ISO7762DWR` (or `ISO7760`+`ISO7762`) | SOIC-16 / QSOP-16 | 12-Channel Digital Isolation for Port B (`8 Fwd / 4 Rev`) | Barrier (`HOST` <-> `ISO_B`) |
| **PS1, PS2** | `2x TI UCC12050` or `Mornsun B0303S-1WR3` | SOIC-16 / SIP-4 | Dual Isolated DC-DC Converters (`3.3V` -> `ISO_3V3_A` & `ISO_3V3_B`) | Barrier (`HOST` <-> `ISO_A/B`) |
| **U7, U8** | `2x 3.3V-compatible multiprotocol transceivers` | Device-dependent | One selectable RS-232 / RS-485 / RS-422 PHY per isolated port; device-specific termination and control | Isolated (`ISO_3V3_A/B`) |

> **BOM status:** U7/U8 are intentionally not frozen to a single manufacturer or footprint. Select only from the integrated multiprotocol candidates in `docs/06_MULTIPROTOCOL_PHY_SELECTION.md`. All three protocols must be supported by the same IC. The IC must support 3.3V operation; a logic-only 3.3V pin is not sufficient if its main supply cannot be powered from the proposed isolated 3.3V rail.

---

## 3. 4-Layer PCB Stackup & Isolation Layout Rules
* **Layer 1 (Top Signal)**: `RP2040`, `W25Q16`, `Y1`, primary side of digital isolators, Host SPI & USB 90-ohm differential pair.
* **Layer 2 (GND Plane)**: Split into three isolated ground islands: **`GND_HOST`**, **`GND_ISO_A`**, and **`GND_ISO_B`**, separated by **>= 4.0 mm** copper keepout moats.
* **Layer 3 (Power Plane)**: Split into **`VCC_3V3`**, **`ISO_3V3_A`**, and **`ISO_3V3_B`**.
* **Layer 4 (Bottom Signal)**: Secondary side of isolators, `THVD4431` #A/#B charge pump capacitors (`0.1 uF / 16V`), and castellated edge pads.

---

## 4. Internal Netlist Connections

### A. Host Primary Side (`Host Stamp Pins` <-> `RP2040`)
| Signal | Direction | Host Stamp Pin | RP2040 Pin (`SPI0` / `USB`) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `SPI_SCK` | Host -> Mod | `H_SCK` | **GPIO 2** (`SPI0_SCK`) | Native PL022 Slave SCK (Mode 3) |
| `SPI_MOSI` | Host -> Mod | `H_MOSI` | **GPIO 3** (`SPI0_RX`) | Native PL022 Slave MOSI |
| `SPI_MISO` | Mod -> Host | `H_MISO` | **GPIO 4** (`SPI0_TX`) | Native PL022 Slave MISO (weak pull-down) |
| `SPI_CS_N` | Host -> Mod | `H_CS_N` | **GPIO 5** (`SPI0_CSn`) | Hardware CSn + **Rising-Edge GPIO IRQ** |
| `MOD_IRQ_N` | Mod -> Host | `H_IRQ_N` | **GPIO 6** | Active-low interrupt output to Host |
| `MOD_RST_N` | Host -> Mod | `H_RST_N` | **RUN** | Hardware reset input (10kR pull-up to `VCC_3V3`) |
| `USB_DP` | Bidir | `H_USB_DP` | **USB_DP** (via 27R) | Direct Host USB 1.1 FS D+ (Primary domain) |
| `USB_DM` | Bidir | `H_USB_DM` | **USB_DM** (via 27R) | Direct Host USB 1.1 FS D- (Primary domain) |

### B. RP2040 <-> Isolated Transceivers (`RP2040` <-> `Digital Isolators` <-> Multiprotocol PHYs)
Each port uses **12 isolated channels** (8 RP2040->Transceiver outputs + 4 Transceiver->RP2040 inputs):

| Function | Direction | Port A GPIO | Port B GPIO | PHY Signal (THVD4431 reference mapping only) | Electrical Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TXD` | RP -> ISO -> PHY | **GPIO 0** (`UART0_TX`) | **GPIO 20** (`UART1_TX`) | Pin 3 (`L3`) | RS-232 TXD / RS-485 DI / RS-422 TXD |
| `RXD` | PHY -> ISO -> RP | **GPIO 1** (`UART0_RX`) | **GPIO 21** (`UART1_RX`) | Pin 2 (`L2`) | RS-232 RXD / RS-485 RO / RS-422 RXD |
| `RTS` | RP -> ISO -> PHY | **GPIO 7** (`UART0_RTS`) | **GPIO 22** (`UART1_RTS`) | Pin 4 (`L4`) | Hardware RTS output (RS-232 mode) |
| `CTS` | PHY -> ISO -> RP | **GPIO 8** (`UART0_CTS`) | **GPIO 23** (`UART1_CTS`) | Pin 1 (`L1`) | Hardware CTS input (10kR pull-up on RP side) |
| `DTR` | RP -> ISO -> PHY | **GPIO 9** | **GPIO 17** | Pin 6 (`L6`) | Emulated DTR output |
| `DSR` | PHY -> ISO -> RP | **GPIO 10** | **GPIO 18** | Pin 5 (`L5`) | Emulated DSR input (Edge IRQ) |
| `DCD` | PHY -> ISO -> RP | **GPIO 11** | **GPIO 19** | Pin 7 (`L7`) | Emulated DCD input (Edge IRQ) |
| `RI` | PHY -> ISO -> RP | **GPIO 12** | **GPIO 24** | Pin 8 (`L8`) | Emulated RI input (Edge IRQ) |
| `DIR` | RP -> ISO -> PHY | **GPIO 13** | **GPIO 25** | Pin 12 (`DIR`) | `1`=Driver Enable (RS-485 Auto-DE / RS-422), `0`=RX Enable |
| `MODE0` | RP -> ISO -> PHY | **GPIO 14** | **GPIO 26** | Pin 14 (`MODE0`) | PHY mode select bit 0 (`MODE2` Pin 13 tied to `GND_ISO`) |
| `MODE1` | RP -> ISO -> PHY | **GPIO 15** | **GPIO 27** | Pin 15 (`MODE1`) | PHY mode select bit 1 |
| `TERM` | RP -> ISO -> PHY | **GPIO 16** | **GPIO 28** | Pin 17 (`TERM`) | `1`=Enable internal 120R termination |

* **GPIO 29**: Shared `SLR` (Pin 11) slew-rate limit control.

> **Important:** The signal-to-GPIO allocation above is a logical interface budget, not a universal pin mapping. The listed `L1`–`L8`, `DIR`, `MODE0/1`, `TERM`, and `SLR` pin numbers are the THVD4431 reference mapping. SP339, MAX316x, and LTC287x use different pin names, mode straps, driver enables, termination controls, and sometimes different RS-232/RS-485 channel counts. Do not route a PCB from this table until the selected IC's datasheet pin map and truth table have been reconciled. The isolator channel count and GPIO assignment must be recalculated for the selected candidate.

---

## 5. Castellated Stamp Module Edge Pinout (34 Pins Total)
* **Left Edge (`GND_HOST`, 12 Pins)**: `VCC_3V3` (x2), `GND_HOST` (x2), `H_CS_N`, `H_SCK`, `H_MOSI`, `H_MISO`, `H_IRQ_N`, `H_RST_N`, `H_USB_DP`, `H_USB_DM`.
* **Right Edge (`GND_ISO_A` & `GND_ISO_B`, 18 Pins = 9 per Port)**:
  * `P_1` (`R1`): RS-232 `TXD` / RS-485 `DATA- (B)` / RS-422 `TX- (Z)`
  * `P_2` (`R2`): RS-232 `RTS` / RS-485 `DATA+ (A)` / RS-422 `TX+ (Y)`
  * `P_3` (`R3`): RS-232 `RXD` / RS-422 `RX+ (A)`
  * `P_4` (`R4`): RS-232 `CTS` / RS-422 `RX- (B)`
  * `P_5`..`P_8` (`R5`..`R8`): RS-232 `DSR`, `DTR`, `DCD`, `RI`
  * `P_9`: `GND_ISO_A` (for Port A) / `GND_ISO_B` (for Port B)
* **Auxiliary Edge (`GND_HOST`, 4 Pins)**: `USB_BOOT`, `SWDIO`, `SWCLK`, `GND_HOST`.
