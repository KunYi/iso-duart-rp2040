# ISO-DUART-RP2040 (RFC Proposal): Isolated USB/SPI to Dual Multiprotocol UART Bridge

[![Project Status: RFC / Proposal](https://img.shields.io/badge/Status-RFC%20%2F%20Open%20Proposal-orange.svg)](#5-project-status--roadmap)
[![Docs License: CC BY 4.0](https://img.shields.io/badge/Docs-CC%20BY%204.0-lightgrey.svg)](LICENSES/CC-BY-4.0.txt)
[![Code License: Apache 2.0 | GPL v2](https://img.shields.io/badge/Code-Apache%202.0%20%7C%20GPL--2.0-blue.svg)](LICENSE)
[![Target MCU: RP2040 / Pi Pico](https://img.shields.io/badge/Platform-RP2040%20%7C%20Raspberry%20Pi%20Pico-red.svg)](#3-two-ways-to-build-pi-pico-prototype-vs-isolated-stamp-module)

> **📢 Request for Comments (RFC) & Community Interest Gauge**
> This repository is currently published as an **open engineering proposal and AI-Agent-ready specification**. We have **not** yet fabricated custom PCB hardware—we are sharing this architecture openly to gather feedback, validate real-world industrial demand, and connect with potential early adopters or collaborators before committing to hardware manufacturing.
>
> **Open Usage with Attribution**: You are completely free to use, prototype, fork, or commercialize this idea—all we ask is that you **keep attribution to the original concept and repository (`NOTICE`)**.

---

## 1. Why This Proposal Exists (The Problem with Legacy Bridge ICs)

Industrial embedded systems (both **Embedded Linux SoCs** and **MCU + RTOS** controllers) frequently require multiple serial ports capable of switching between **RS-232**, **RS-485**, and **RS-422**. Traditional designs rely on dedicated bridge chips like the **NXP SC16IS752**, which suffer from several bottlenecks in modern industrial protocols (Modbus RTU, IEC 60870-5-101/104, DNP3, BACnet MS/TP):

| Feature / Metric | Legacy NXP SC16IS752 | **ISO-DUART-RP2040 Proposal** | Advantage |
| :--- | :--- | :--- | :--- |
| **Per-Channel FIFO** | 64 Bytes (overflows in `< 0.7 ms` at 921.6 kbps) | **512 Bytes TX + 512 Bytes RX** | **8x deeper buffer**; absorbs Linux/RTOS scheduling jitter |
| **Max SPI Clock** | 4 MHz | **16 – 20 MHz** (Native PL022 Mode 3) | **4x–5x faster** burst draining |
| **Parity Modes** | None, Odd, Even | None, Odd, Even, **Mark (Stick 1)**, **Space (Stick 0)** | Native PL011 `SPS` hardware stick parity for legacy industrial buses |
| **PHY Switching** | External jumpers / discrete transceivers | **Software-selectable RS-232 / RS-485 / RS-422 + 120Ω Term** | Zero hardware jumpers via `TI THVD4431` |
| **BOM Cost** | High (~$4–$7 USD per chip) | **Low** (~$0.80 RP2040 + Flash + Transceivers) | Significant cost reduction at scale |
| **Prototyping** | Requires custom PCB immediately | **Works on an off-the-shelf Raspberry Pi Pico ($4)** | Instant evaluation with zero custom hardware |

---

## 2. System Architecture

```mermaid
flowchart LR
    subgraph HOST["Host Domain (GND_HOST)"]
        MCU["Linux SoC (DKMS)<br/>or MCU + RTOS"]
    end

    subgraph ISO["Galvanic Isolation Barrier (2.5kV - 3kV)"]
        DIG_ISO["TI ISO7762<br/>6-Ch Digital Isolator<br/>(SCK, MOSI, MISO, CS, IRQ, RST)"]
        DC_ISO["Isolated DC-DC<br/>3.3V -> ISO_3V3"]
    end

    subgraph STAMP["Isolated Module Domain (GND_ISO)"]
        RP["RP2040 MCU<br/>- Native PL022 SPI0 Slave (Mode 3)<br/>- CS Rising-Edge RESETS ISR<br/>- Dual 512B Ring Buffers<br/>- PL011 UART0 & UART1"]
        USB["Isolated USB 1.1<br/>(Debug / DFU / CDC)"]
        PHY_A["TI THVD4431 #A<br/>RS-232 / 485 / 422<br/>+ 120R Term"]
        PHY_B["TI THVD4431 #B<br/>RS-232 / 485 / 422<br/>+ 120R Term"]
    end

    MCU <-->|"SPI Mode 3 (<=20MHz)<br/>+ IRQ_N + RST_N"| DIG_ISO
    DIG_ISO <--> RP
    DC_ISO -.->|"ISO_3V3"| RP
    USB <--> RP
    RP <-->|"UART0 + Modem + Mode Pins"| PHY_A
    RP <-->|"UART1 + Modem + Mode Pins"| PHY_B
```

### Key Technical Innovations
1. **Native PL022 `SPI0` Slave without Bit-Slip**: Uses RP2040's hardware `SPI0` in **SPI Mode 3 (`CPOL=1, CPHA=1`)** for continuous multi-byte bursts, paired with a **`GPIO 5` (`CS_N`) rising-edge ISR** that pulses `RESETS_RESET_SPI0_BITS` (~150 ns) to prevent PL022 shift-register desync, plus a **1-byte Dummy turnaround** on SPI reads.
2. **Dual-OS Ready**:
   * **Embedded Linux**: Forked `sc16is7xx` **DKMS driver** exposing `/dev/ttySC0` and `/dev/ttySC1` with `sysfs` nodes (`phy_mode`, `term_resistor`, `slew_limit`) and standard `TIOCSRS485` ioctl support.
   * **MCU + RTOS (e.g., Eclipse ThreadX)**: Lightweight C library using 16-bit FIFO level registers (`0x10`–`0x13`) to DMA-burst up to 512 bytes in one transaction.

---

## 3. Two Ways to Build: Pi Pico Prototype vs. Isolated Stamp Module

You do **not** need a custom 4-layer PCB to start experimenting with this architecture:

* **Option A: Off-the-Shelf Raspberry Pi Pico Prototyping (`docs/05_PICO_PROTOTYPE_GUIDE.md`)**
  * Flash the proposed firmware onto a standard **$4 Raspberry Pi Pico**.
  * Wire `GPIO 2..5` (`SPI0`) directly to your Linux SBC (Raspberry Pi / BeagleBone / i.MX) or MCU dev board, and attach external MAX3232 / MAX485 / THVD4431 breakout boards.
* **Option B: Production 4-Layer Isolated Castellated Stamp Module (`docs/01_HARDWARE_SPEC_AND_PINOUT.md`)**
  * Connectorless 32-pin SMD stamp module integrating `ISO7762`, isolated DC-DC, `RP2040`, and dual `THVD4431` transceivers—ready to drop onto any industrial carrier board.

---

## 4. Repository Structure (AI-Agent Ready)

```text
iso-duart-rp2040/
├── README.md                          # RFC overview, comparison, and Mermaid architecture
├── CONTRIBUTING.md                    # Community feedback & prototype contribution guidelines
├── LICENSE                            # Multi-license summary (CC-BY-4.0 / Apache-2.0 / GPL-2.0)
├── NOTICE                             # Attribution notice for derivative works
├── AGENT_SKILL.md                     # Master AI Agent engineering invariants & constraints
├── .gitignore                         # Build & kernel module ignore patterns
├── .github/
│   ├── copilot-instructions.md        # Workspace rules for AI coding assistants
│   └── ISSUE_TEMPLATE/                # Templates for community interest & spec feedback
├── LICENSES/                          # Full text of CC-BY-4.0, Apache-2.0, and GPL-2.0
└── docs/
    ├── 01_HARDWARE_SPEC_AND_PINOUT.md # 4-Layer Stamp Module BOM, stackup & 32-pin edge pinout
    ├── 02_REGISTER_MAP_AND_PROTOCOL.md# SPI Mode 3 + Dummy Byte framing & 0x00..0x1F register map
    ├── 03_FIRMWARE_ARCHITECTURE.md    # RP2040 Dual-Core + PL022 SPI0 + CS-High RESETS ISR
    ├── 04_HOST_DRIVERS_LINUX_RTOS.md  # Linux DKMS (sc16is7xx fork) & Eclipse ThreadX integration
    └── 05_PICO_PROTOTYPE_GUIDE.md     # Breadboard / Raspberry Pi Pico quick-evaluation wiring
```

---

## 5. Project Status & Roadmap

* [x] **Phase 1: Architecture & RFC Specification** *(Current Stage)* — Complete hardware pinout, SPI Mode 3 + Dummy Byte protocol, register map, and AI Agent development kit published.
* [ ] **Phase 2: Community Validation & Interest Check** — Gathering feedback via GitHub Issues/Discussions on target host platforms, isolation voltage needs, and Pi Pico prototype testing.
* [ ] **Phase 3: Pi Pico Firmware & Linux DKMS Proof-of-Concept** *(Triggered by community/commercial interest)* — Release reference RP2040 C firmware and `iso-duart-dkms` package.
* [ ] **Phase 4: 4-Layer Isolated Stamp Module Hardware** *(Future Commercialization)* — EVT/DVT hardware run of the 32-pin castellated module.

### How You Can Help / Show Interest
If you would use this module or want to collaborate on firmware/hardware:
1. **Star this repository** to signal interest.
2. Open an issue using **[Interest & Use-Case Check](.github/ISSUE_TEMPLATE/interest-check.yml)** to tell us your host platform (Linux / RTOS), target baud rates, and desired features.
3. Fork the repo and use `AGENT_SKILL.md` with your AI coding assistant to prototype the firmware on a Raspberry Pi Pico!
