# 02. Host Protocols (SPI Mode 3 & Dual-Mode USB) & Register Map

## 1. Host Transport A: Native PL022 `SPI0` Slave (Mode 3 + Dummy Turnaround)
* **Required SPI Mode**: **Mode 3 (`CPOL=1, CPHA=1`)** (or Mode 1 `CPOL=0, CPHA=1`), MSB First, up to **20 MHz**.
* **Inter-Transaction Delay**: Host must keep `SPI_CS_N` HIGH for **>= 2 us** between transactions so RP2040's `GPIO 5` rising-edge ISR can execute a hardware `RESETS` pulse on `SPI0`.

### Wire Formats
* **SPI Write (No Dummy Byte)**: `[Byte 0: Write Cmd (R/W#=0)] [Byte 1..N: Data_0..N-1]`
* **SPI Read (1 Dummy Turnaround Byte)**: `[Byte 0: Read Cmd (R/W#=1)] [Byte 1: 0x00 Dummy] [Byte 2..N+1: Data_0..N-1]`

### Command Header Byte (Byte 0)
| Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`R/W#`** | **`A4`** | **`A3`** | **`A2`** | **`A1`** | **`A0`** | **`CH`** | **`0`** |

---

## 2. Host Transport B: USB 1.1 FS Protocol (Two Architectural Options)

Standard USB CDC-ACM only defines basic `SET_LINE_CODING` (baud, stop bits, parity, data bits) and `SET_CONTROL_LINE_STATE` (DTR, RTS) and cannot natively set multiprotocol PHY modes (`RS-232`/`485`/`422`) or device-specific termination. **ISO-DUART-RP2040** supports two selectable USB architectures via `USB_PERSONALITY` (`0x18`):

### Option 1: Zero-Driver Composite USB (`2x CDC-ACM + HID` OR `2x CDC-ACM + WinUSB`)
Keeps standard OS-built-in **USB CDC-ACM** interfaces for serial data (`Interface 0/1` = Port A `/dev/ttyACM0` or `COMx`; `Interface 2/3` = Port B `/dev/ttyACM1` or `COMy`), plus **one** sideband control interface (`Interface 4`) so **no custom kernel driver is required**:
* **`USB_PERSONALITY = 0x00` (`2x CDC-ACM + USB HID`)** *(Default)*:
  * Adds a 64-byte **USB HID Generic** interface (`Interface 4`). User-space CLI/libraries (`hidapi` on Windows/Linux/macOS) send 64-byte HID Output/Feature Reports (`[Cmd(R/W), Ch, RegAddr, Len, Data...]`) to read/write registers `0x00`–`0x1F` with zero driver prompts on any OS.
* **`USB_PERSONALITY = 0x01` (`2x CDC-ACM + WinUSB / WebUSB`)**:
  * Replaces HID on `Interface 4` with a **Vendor Control Interface** annotated with **MS OS 2.0 Descriptors** (auto-binding `WinUSB.sys` on Windows 8/10/11 and accessible via `libusb` / browser `WebUSB` on Linux/macOS):
    * Vendor Read: `bmRequestType = 0xC0`, `bRequest = 0x01`, `wValue = (ch << 8) | reg_addr`, `wLength = 1..32`
    * Vendor Write: `bmRequestType = 0x40`, `bRequest = 0x02`, `wValue = (ch << 8) | reg_addr`, `wLength = 1..32`

### Option 2: Standalone Custom USB Driver (`USB_PERSONALITY = 0x02`, Vendor-Specific Class `0xFF`)
Replaces CDC-ACM completely with a dedicated Vendor-Specific USB device paired with a full **Linux DKMS USB TTY Driver (`iso_duart_usb.ko`)**:
* **EP0 Control**: Direct register read/write (`0x00`–`0x1F`) + atomic port configuration (`SET_PORT_CONFIG` struct setting baud, framing, Mark/Space parity, PHY mode, and 120R termination in one USB transaction).
* **EP1 OUT / EP1 IN (Bulk, 64B packets)**: Channel A high-throughput TX/RX stream (up to 512B buffered).
* **EP2 OUT / EP2 IN (Bulk, 64B packets)**: Channel B high-throughput TX/RX stream.
* **EP3 IN (Interrupt, 8B packet)**: Asynchronous `LSR` / `MSR` / FIFO watermark status notification (replaces hardware `H_IRQ_N` over USB).

---

## 3. Unified Register Map (`0x00` – `0x1F`)

### Standard SC16IS752-Compatible Registers (`0x00` – `0x0F`)
* `0x00` `RHR`/`THR` (512B FIFO backed), `0x01` `IER`, `0x02` `IIR`/`FCR`, `0x03` `LCR` (Bit 5 = Stick Parity for Mark/Space), `0x04` `MCR` (`DTR`/`RTS`), `0x05` `LSR`, `0x06` `MSR` (`CTS`/`DSR`/`RI`/`DCD`), `0x07` `SPR`, `0x08` `TXLVL`, `0x09` `RXLVL`, `0x0A`–`0x0C` `IO*`, `0x0E` `IOCONTROL`, `0x0F` `EFCR` (`AUTO_RS485`), and `0x00`/`0x01` (`LCR[7]=1`) `DLL`/`DLH`.

### Vendor Extended Registers (`0x10` – `0x1F`)
| Addr | Name | Access | Default | Bitfield Definition |
| :--- | :--- | :---: | :--- | :--- |
| **`0x10`** | `RXLVL_16L` | R | `0x00` | Low byte of 16-bit RX FIFO count (`0`..`512`). Reading `0x10` latches `RXLVL_16H`. |
| **`0x11`** | `RXLVL_16H` | R | `0x00` | High byte of latched 16-bit RX FIFO count (`0x00`..`0x02`). |
| **`0x12`** | `TXLVL_16L` | R | `0x00` | Low byte of 16-bit TX FIFO free space (`0`..`512`). Reading `0x12` latches `TXLVL_16H`. |
| **`0x13`** | `TXLVL_16H` | R | `0x02` | High byte of latched 16-bit TX FIFO free space (`512` = `0x0200`). |
| **`0x14`** | `PHY_CTRL` | R / W | `0x01` | **`[2:0]` Mode**: `0`=High-Z, `1`=RS-232, `2`=RS-485 Auto-DE, `3`=RS-422, `4`=Loopback. **`[3]` `TERM_EN`** requests the device-supported termination state; availability and electrical value are PHY-dependent. **`[4]` `SLR_EN`** requests slew-rate limiting where supported. **`[5]` `DE_POL`** selects DE polarity where applicable. Firmware must reject or report unsupported controls for the selected PHY. |
| **`0x15`** | `EXT_CFG` | R / W | `0x00` | **`[0]` `UNCLAMP_FIFO`**: `0`=Clamp legacy `TXLVL`/`RXLVL` to 64; `1`=Clamp to 255.<br>**`[1]` `AUTO_HOST_ARB`**: `1`=Automatically arbitrate UART ownership between SPI and USB (default `1`). |
| **`0x16`** | `EXT_STATUS` | R | `0x00` | **`[0]` `STOP15_WARN`**: `1` if unsupported 1.5 stop bits requested.<br>**`[1]` `USB_ACTIVE`**: `1` if USB host is enumerated and active.<br>**`[7:4]` `HW_REV`**: Hardware revision nibble (`0x3`). |
| **`0x17`** | `DE_HOLD_US` | R / W | `0x02` | Post-TX RS-485 `DIR` hold time in microseconds (`0`..`255 us`). |
| **`0x18`** | `USB_PERSONALITY` | R / W (NV) | `0x00` | **`0x00`**: Zero-Driver Composite (`2x CDC-ACM + USB HID`)<br>**`0x01`**: Zero-Driver Composite (`2x CDC-ACM + WinUSB / WebUSB`)<br>**`0x02`**: Standalone Custom Vendor USB (`Bulk + EP0/EP3 for Linux DKMS USB TTY Driver`)<br>*(Stored in last sector of QSPI Flash; takes effect after USB re-enumeration/reset).* |
| **`0x1E`** | `DEVICE_ID` | R | `0x52` | Magic ID byte (`0x52` = `'R'`). |
| **`0x1F`** | `FW_VERSION` | R | `0x31` | Firmware version (`0x31` = v3.1). |
