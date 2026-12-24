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

## 2. Host Transport B: Dual-Mode USB 1.1 FS Protocol

Because standard USB CDC-ACM only defines basic `SET_LINE_CODING` (baud, stop bits, parity, data bits) and `SET_CONTROL_LINE_STATE` (DTR, RTS), it cannot natively set `THVD4431` PHY modes (`RS-232`/`485`/`422`), `120R` termination, or query 512B FIFO metrics without risking baud-rate-magic hacks. **ISO-DUART-RP2040** solves this cleanly with two selectable USB personalities:

### Personality 1: Zero-Driver Composite USB (`2x CDC-ACM + WinUSB + HID Control`)
* **Interface 0 & 1**: Standard USB CDC-ACM Port A (`/dev/ttyACM0` / `COMx`).
* **Interface 2 & 3**: Standard USB CDC-ACM Port B (`/dev/ttyACM1` / `COMy`).
* **Interface 4 (Vendor Control via WinUSB / WebUSB — MS OS 2.0 Descriptors)**:
  * Allows driverless user-space tools (`libusb` on Linux/macOS, `WinUSB` on Windows, or browser WebUSB) to read/write any register (`0x00`–`0x1F`) via EP0/EP4 Vendor Control Transfers:
    * `bmRequestType = 0xC0` (Device-to-Host Vendor Read), `bRequest = 0x01`, `wValue = (ch << 8) | reg_addr`, `wIndex = 0`, `wLength = 1..32`
    * `bmRequestType = 0x40` (Host-to-Device Vendor Write), `bRequest = 0x02`, `wValue = (ch << 8) | reg_addr`, `wIndex = 0`, `wLength = 1..32`
* **Interface 5 (Generic USB HID Fallback)**:
  * 64-byte HID Input/Output Feature Reports mirroring the exact same register read/write command structure for locked-down corporate environments where `WinUSB`/`libusb` permissions are restricted.

### Personality 2: Full Custom Vendor USB Class + Linux DKMS Driver (`iso_duart_usb.ko`)
* Enumerates with `bDeviceClass = 0xFF` (Vendor Specific):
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
| **`0x14`** | `PHY_CTRL` | R / W | `0x01` | **`[2:0]` Mode**: `0`=High-Z, `1`=RS-232, `2`=RS-485 Auto-DE, `3`=RS-422, `4`=Loopback<br>**`[3]` `TERM_EN`**: `1`=120R On<br>**`[4]` `SLR_EN`**: `1`=Slew-rate limit<br>**`[5]` `DE_POL`**: `0`=Active-High DE |
| **`0x15`** | `EXT_CFG` | R / W | `0x00` | **`[0]` `UNCLAMP_FIFO`**: `0`=Clamp legacy `TXLVL`/`RXLVL` to 64; `1`=Clamp to 255.<br>**`[1]` `AUTO_HOST_ARB`**: `1`=Automatically arbitrate UART ownership between SPI and USB (default `1`). |
| **`0x16`** | `EXT_STATUS` | R | `0x00` | **`[0]` `STOP15_WARN`**: `1` if unsupported 1.5 stop bits requested.<br>**`[1]` `USB_ACTIVE`**: `1` if USB host is enumerated and active.<br>**`[7:4]` `HW_REV`**: Hardware revision nibble (`0x3`). |
| **`0x17`** | `DE_HOLD_US` | R / W | `0x02` | Post-TX RS-485 `DIR` hold time in microseconds (`0`..`255 us`). |
| **`0x18`** | `USB_PERSONALITY` | R / W (NV) | `0x00` | **`0x00`**: Composite (`2x CDC-ACM + WinUSB + HID Control`)<br>**`0x01`**: Full Custom Vendor USB (`Bulk + EP0/EP3 for Linux DKMS USB TTY Driver`)<br>*(Stored in last sector of QSPI Flash; takes effect after USB re-enumeration/reset).* |
| **`0x1E`** | `DEVICE_ID` | R | `0x52` | Magic ID byte (`0x52` = `'R'`). |
| **`0x1F`** | `FW_VERSION` | R | `0x30` | Firmware version (`0x30` = v3.0). |
