# ISO-DUART-RP2040 (RFC Proposal): Isolated USB/SPI to Dual Multiprotocol UART Bridge

[![Project Status: RFC / Proposal](https://img.shields.io/badge/Status-RFC%20%2F%20Open%20Proposal-orange.svg)](#5-project-status--roadmap)
[![Docs License: CC BY 4.0](https://img.shields.io/badge/Docs-CC%20BY%204.0-lightgrey.svg)](LICENSES/CC-BY-4.0.txt)
[![Code License: Apache 2.0 | GPL v2](https://img.shields.io/badge/Code-Apache%202.0%20%7C%20GPL--2.0-blue.svg)](LICENSE)
[![Target MCU: RP2040 / Pi Pico](https://img.shields.io/badge/Platform-RP2040%20%7C%20Raspberry%20Pi%20Pico-red.svg)](#3-two-ways-to-build-pi-pico-prototype-or-isolated-stamp-module)

> **📢 Request for Comments (RFC) & Community Interest Gauge**
> This repository is currently published as an **open engineering proposal and AI-Agent-ready specification**. We have **not** yet fabricated custom PCB hardware—we are sharing this architecture openly to gather feedback, validate real-world industrial demand, and connect with potential early adopters or collaborators before committing to hardware manufacturing.
>
> **Open Usage with Attribution**: You are completely free to use, prototype, fork, or commercialize this idea—all we ask is that you **keep attribution to the original concept and repository (`NOTICE`)**.

---

## 1. Why This Proposal Exists (The Problem with Legacy Bridge ICs)

Industrial embedded systems (both **Embedded Linux SoCs/x86 IPCs** and **MCU + RTOS** controllers) frequently require multiple isolated serial ports capable of switching between **RS-232**, **RS-485**, and **RS-422**. Traditional designs rely on dedicated SPI bridge chips like the **NXP SC16IS752** or fixed USB-UART bridges, which suffer from severe bottlenecks in modern industrial protocols (Modbus RTU, IEC 60870-5-101/104, DNP3, BACnet MS/TP):

| Feature / Metric | Legacy NXP SC16IS752 | **ISO-DUART-RP2040 Proposal** | Advantage |
| :--- | :--- | :--- | :--- |
| **Host Bus Flexibility** | SPI / I2C only | **Both SPI (<=20 MHz) AND Direct USB 1.1 FS** | Works on MCUs (SPI) and IPCs/Linux boxes (USB) with native galvanic isolation |
| **Per-Channel FIFO** | 64 Bytes (overflows in `< 0.7 ms` at 921.6 kbps) | **512 Bytes TX + 512 Bytes RX** | **8x deeper buffer**; absorbs Linux/RTOS scheduling jitter |
| **Parity Modes** | None, Odd, Even | None, Odd, Even, **Mark (Stick 1)**, **Space (Stick 0)** | Native PL011 `SPS` hardware stick parity for legacy industrial buses |
| **PHY Switching** | External jumpers / discrete transceivers | **Software-selectable RS-232 / RS-485 / RS-422** | One 3.3V-compatible multiprotocol transceiver per isolated port; no single-protocol PHY substitution |
| **BOM Cost** | High (~$4–$7 USD per chip) | **Low** (~$0.80 RP2040 + Flash + Isolators + Transceivers) | Significant cost reduction at scale |
| **Prototyping** | Requires custom PCB immediately | **Works on an off-the-shelf Raspberry Pi Pico ($4)** | Instant evaluation with zero custom hardware |

---

## 2. System Architecture (UART-Side Galvanic Isolation)

Placing the **2.5kV–3kV galvanic isolation barrier between the RP2040 and the `THVD4431` transceivers** (rather than between the Host and RP2040) unlocks two major engineering advantages:
1. **Direct Host USB & SPI in Primary Domain (`GND_HOST`)**: Legacy x86 industrial PCs, Raspberry Pi gateways, or Linux SBCs can connect directly to the module via **USB** (`USB_DP`/`USB_DM`) without needing an expensive external USB isolator chip, while embedded MCUs can connect directly via **SPI** (`SPI0`).
2. **Optional Port-to-Port Isolation**: Each serial port (`Port A` and `Port B`) has its own dedicated digital isolator group and isolated DC-DC rail (`ISO_3V3_A` / `ISO_3V3_B`), preventing ground loops not only between Host and Field, but also **between Port A and Port B**.

```mermaid
flowchart LR
    subgraph HOST["Host Primary Domain (GND_HOST)"]
        MCU["MCU + RTOS<br/>(SPI Master)"]
        IPC["Linux SoC / x86 IPC<br/>(SPI or Direct USB)"]
        RP["RP2040 Bridge MCU<br/>- Native PL022 SPI0 Slave (Mode 3)<br/>- USB Composite (CDC+HID or CDC+WinUSB) or Custom USB<br/>- Dual 512B Ring Buffers<br/>- PL011 UART0 & UART1"]
    end

    subgraph ISO["Galvanic Isolation Barrier (2.5kV - 3kV)"]
        ISO_A["Digital Isolators #A<br/>(TX, RX, RTS, CTS, Modem, Mode)<br/>+ Isolated DC-DC A"]
        ISO_B["Digital Isolators #B<br/>(TX, RX, RTS, CTS, Modem, Mode)<br/>+ Isolated DC-DC B"]
    end

    subgraph FIELD["Isolated Field Bus Domains (GND_ISO_A / GND_ISO_B)"]
        PHY_A["3.3V Multiprotocol PHY #A<br/>RS-232 / 485 / 422"]
        PHY_B["3.3V Multiprotocol PHY #B<br/>RS-232 / 485 / 422"]
    end

    MCU <-->|"SPI Mode 3 (<=20MHz)<br/>+ IRQ_N + RST_N"| RP
    IPC <-->|"Direct USB 1.1 FS<br/>or SPI Mode 3"| RP
    RP <-->|"UART0 + Ctrl"| ISO_A
    RP <-->|"UART1 + Ctrl"| ISO_B
    ISO_A <--> PHY_A
    ISO_B <--> PHY_B
```

**PHY selection constraint:** each isolated port uses one integrated, software-selectable RS-232/RS-485/RS-422 transceiver. The selected device must operate from the 3.3V isolated rail as its main supply; 3.3V logic tolerance alone does not qualify. RS-232-only, RS-485-only, RS-422-only devices and multi-chip discrete combinations are out of scope. See [Multiprotocol PHY Selection](docs/06_MULTIPROTOCOL_PHY_SELECTION.md).

### Dual USB Software Architecture (Zero-Driver Composite vs. Full Custom USB Driver)
Standard USB CDC-ACM only carries basic line coding (baud, stop bits, parity, DTR/RTS) and cannot natively configure `THVD4431` PHY modes (`RS-232`/`485`/`422`), `120-ohm` termination, or `Mark/Space` parity. To fit both zero-driver deployments and full Linux TTY integration without endpoint bloat, the RP2040 USB stack supports **two selectable approaches** (`USB_PERSONALITY` register `0x18`):

1. **Approach 1: Zero-Driver Composite USB (`2x CDC-ACM + HID` OR `2x CDC-ACM + WinUSB`)**
   * Keeps the standard built-in OS **USB CDC-ACM** interfaces (`/dev/ttyACM0` & `/dev/ttyACM1` on Linux, `COMx` on Windows) for serial data transfer, paired with **one** sideband control interface—either **USB HID** (`0x00`, universal across Windows/Linux/macOS via `hidapi`) or **WinUSB / WebUSB** (`0x01`, via MS OS 2.0 descriptors)—to read/write registers `0x00`–`0x1F` (PHY mode, 120R termination, 512B FIFO stats) **without installing any custom kernel driver**.
2. **Approach 2: Standalone Custom USB Driver (`0x02`, Vendor-Specific Class + Linux DKMS `iso_duart_usb.ko`)**
   * Replaces CDC-ACM with a dedicated vendor-specific USB interface (`bDeviceClass = 0xFF`) featuring Bulk IN/OUT data pipes, Interrupt IN status notifications, and EP0 register control.
   * Paired with our **Linux DKMS USB TTY driver**, it registers `/dev/ttyISO0` & `/dev/ttyISO1` with native `sysfs` nodes (`phy_mode`, `term_resistor`, `slew_limit`), native `TIOCSRS485` ioctl, and full `CMSPAR` (Mark/Space parity) support.

---

## 3. Two Ways to Build: Pi Pico Prototype vs. Isolated Stamp Module

* **Option A: Off-the-Shelf Raspberry Pi Pico Prototyping (`docs/05_PICO_PROTOTYPE_GUIDE.md`)**
  * Flash the proposed firmware onto a standard **$4 Raspberry Pi Pico**.
  * Test both **Host SPI** (`GPIO 2..5`) and **Direct Host USB** (Pico's onboard Micro-USB/USB-C port) immediately on your bench.
* **Option B: Production 4-Layer Isolated Castellated Stamp Module (`docs/01_HARDWARE_SPEC_AND_PINOUT.md`)**
  * Connectorless SMD stamp module integrating `RP2040`, digital isolators, dual isolated DC-DC supplies, and two 3.3V-compatible multiprotocol transceivers—ready to drop onto any industrial carrier board.

---

## 4. Repository Structure (AI-Agent Ready)

```text
iso-duart-rp2040/
├── README.md                          # RFC overview, Mermaid architecture, and dual USB/SPI design
├── CONTRIBUTING.md                    # Community feedback & prototype contribution guidelines
├── LICENSE                            # Multi-license summary (CC-BY-4.0 / Apache-2.0 / GPL-2.0)
├── NOTICE                             # Attribution notice for derivative works
├── AGENT_SKILL.md                     # Master AI Agent engineering invariants & constraints
├── .gitignore                         # Build & kernel module ignore patterns
├── .github/
│   ├── copilot-instructions.md        # Workspace rules for AI coding assistants
│   └── ISSUE_TEMPLATE/                # English templates for community interest & spec feedback
├── LICENSES/                          # Full text of CC-BY-4.0, Apache-2.0, and GPL-2.0
└── docs/
    ├── 01_HARDWARE_SPEC_AND_PINOUT.md # 4-Layer Stamp Module BOM, UART-side isolation & edge pinout
    ├── 02_REGISTER_MAP_AND_PROTOCOL.md# SPI Mode 3 + Dummy Byte & USB Control Endpoint register map
    ├── 03_FIRMWARE_ARCHITECTURE.md    # RP2040 Dual-Core + PL022 SPI0 + TinyUSB Composite/Vendor stack
    ├── 04_HOST_DRIVERS_LINUX_RTOS.md  # Linux DKMS (SPI + USB drivers), HID/WinUSB CLI & ThreadX guide
    └── 05_PICO_PROTOTYPE_GUIDE.md     # Breadboard / Raspberry Pi Pico quick-evaluation wiring
```

---

## 5. Project Status & Roadmap

* [x] **Phase 1: Architecture & RFC Specification** *(Current Stage)* — Complete UART-side isolation topology, SPI Mode 3 + Dummy Byte protocol, Dual-Mode USB architecture (`CDC + HID` / `CDC + WinUSB` & Custom USB DKMS), register map, and AI Agent development kit published.
* [ ] **Phase 2: Community Validation & Interest Check** — Gathering feedback via GitHub Issues on target host buses (SPI vs. USB), port-to-port isolation needs, and Pi Pico prototype testing.
* [ ] **Phase 3: Pi Pico Firmware & Linux DKMS Proof-of-Concept** *(Triggered by community/commercial interest)* — Release reference RP2040 C firmware (`TinyUSB` + `PL022`) and `iso-duart-dkms` packages.
* [ ] **Phase 4: 4-Layer Isolated Stamp Module Hardware** *(Future Commercialization)* — EVT/DVT hardware run of the castellated stamp module.

### How You Can Help / Show Interest
1. **Star this repository** to signal interest.
2. Open an issue using **[Interest & Use-Case Check](.github/ISSUE_TEMPLATE/interest-check.yml)** to share your host platform (Linux / RTOS / Windows), preferred bus (SPI vs. USB), and application requirements.
3. Fork the repo and use `AGENT_SKILL.md` with your AI coding assistant to prototype the firmware on a Raspberry Pi Pico!
