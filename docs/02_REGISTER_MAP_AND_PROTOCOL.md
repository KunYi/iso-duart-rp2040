# 02. SPI Frame Protocol & Register Map Specification

## 1. SPI Physical Layer & Framing
* **Required SPI Mode**: **Mode 3 (`CPOL=1, CPHA=1`)** (or Mode 1 `CPOL=0, CPHA=1`), MSB First. *Mandatory so RP2040 PL022 hardware supports continuous multi-byte bursts under a single `CS_N` low assertion.*
* **Clock Rate**: Up to **20 MHz** (10–16 MHz recommended).
* **Inter-Transaction Delay**: Host must keep `SPI_CS_N` HIGH for **>= 2 us** between transactions so RP2040's `GPIO 5` rising-edge ISR can execute a hardware `RESETS` pulse on `SPI0` and re-arm the slave peripheral.

### Transaction Wire Formats
* **SPI Write Transaction (No Dummy Byte)**:
  ```text
  MOSI: [Byte 0: Write Cmd (R/W#=0)] [Byte 1: Data_0] [Byte 2: Data_1] ... [Byte N: Data_N-1]
  MISO: [          0x00            ] [     0x00     ] [     0x00     ] ... [      0x00      ]
  ```
* **SPI Read Transaction (1 Dummy Turnaround Byte)**:
  ```text
  MOSI: [Byte 0: Read Cmd (R/W#=1) ] [Byte 1: 0x00 (Dummy)] [Byte 2: 0x00] ... [Byte N+1: 0x00]
  MISO: [          0x00            ] [    0x00 (Wait)     ] [   Data_0   ] ... [   Data_N-1   ]
  ```

### Command Header Byte (Byte 0)
| Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`R/W#`** | **`A4`** | **`A3`** | **`A2`** | **`A1`** | **`A0`** | **`CH`** | **`0`** |

* Addresses `0x00`–`0x0F` (`Bit 2 == 0`) match the NXP SC16IS752 register layout.
* Setting `Bit 2 = 1` selects extended vendor registers `0x10`–`0x1F` (`RegAddr = (Header >> 2) & 0x1F`, `Channel = (Header >> 1) & 0x01`).

---

## 2. Standard SC16IS752-Compatible Registers (`0x00` – `0x0F`)
* `0x00` `RHR`/`THR` (512B FIFO backed), `0x01` `IER`, `0x02` `IIR`/`FCR`, `0x03` `LCR` (includes Stick Parity Bit 5 for Mark/Space), `0x04` `MCR` (`DTR`/`RTS`), `0x05` `LSR`, `0x06` `MSR` (`CTS`/`DSR`/`RI`/`DCD`), `0x07` `SPR`, `0x08` `TXLVL`, `0x09` `RXLVL`, `0x0A`–`0x0C` `IO*`, `0x0E` `IOCONTROL`, `0x0F` `EFCR` (`AUTO_RS485`), and `0x00`/`0x01` (`LCR[7]=1`) `DLL`/`DLH`.

---

## 3. Vendor Extended Registers (`0x10` – `0x1F`)

| Addr | Name | Access | Default | Bitfield Definition |
| :--- | :--- | :---: | :--- | :--- |
| **`0x10`** | `RXLVL_16L` | R | `0x00` | Low byte of 16-bit RX FIFO count (`0`..`512`). Reading `0x10` latches `RXLVL_16H` (`0x11`). |
| **`0x11`** | `RXLVL_16H` | R | `0x00` | High byte of latched 16-bit RX FIFO count (`0x00`..`0x02`). |
| **`0x12`** | `TXLVL_16L` | R | `0x00` | Low byte of 16-bit TX FIFO free space (`0`..`512`). Reading `0x12` latches `TXLVL_16H` (`0x13`). |
| **`0x13`** | `TXLVL_16H` | R | `0x02` | High byte of latched 16-bit TX FIFO free space (defaults to `512` = `0x0200`). |
| **`0x14`** | `PHY_CTRL` | R / W | `0x01` | **`[2:0]` Mode**: `0`=High-Z, `1`=RS-232, `2`=RS-485 Auto-DE, `3`=RS-422, `4`=Loopback<br>**`[3]` `TERM_EN`**: `1`=120R On<br>**`[4]` `SLR_EN`**: `1`=Slew-rate limit<br>**`[5]` `DE_POL`**: `0`=Active-High DE |
| **`0x15`** | `EXT_CFG` | R / W | `0x00` | **`[0]` `UNCLAMP_FIFO`**: `0`=Clamp legacy `TXLVL`/`RXLVL` to 64; `1`=Clamp to 255.<br>**`[1]` `USB_BRIDGE_EN`**: `1`=Route USB CDC-ACM to UARTs (debug mode). |
| **`0x16`** | `EXT_STATUS` | R | `0x00` | **`[0]` `STOP15_WARN`**: `1` if unsupported 1.5 stop bits requested.<br>**`[1]` `USB_CONNECTED`**: `1` if USB active.<br>**`[7:4]` `HW_REV`**: Hardware revision nibble. |
| **`0x17`** | `DE_HOLD_US` | R / W | `0x02` | Post-TX RS-485 `DIR` hold time in microseconds (`0`..`255 us`). |
| **`0x1E`** | `DEVICE_ID` | R | `0x52` | Magic ID byte (`0x52` = `'R'`). |
| **`0x1F`** | `FW_VERSION` | R | `0x20` | Firmware version (`0x20` = v2.0). |
