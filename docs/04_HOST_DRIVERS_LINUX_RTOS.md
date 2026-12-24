# 04. Host Driver Integration: Linux DKMS (SPI & USB), HID/WinUSB CLI & RTOS

## 1. Host Option A: Embedded Linux SPI DKMS Driver (`iso-duart-spi-dkms`, GPL-2.0-only)
Fork `drivers/tty/serial/sc16is7xx.c` and package via DKMS (`iso_duart_spi.ko`):
1. **SPI Mode 3 & Device Tree**: Add `"custom,iso-duart-rp2040"` to `sc16is7xx_dt_ids[]`, set `spi->mode |= SPI_MODE_3;`, and configure `spi-cpol; spi-cpha;` in Device Tree.
2. **1-Byte Read Turnaround & >= 2 us Inter-Frame Delay**: Update `sc16is7xx_regmap_read()` to send `[CmdByte, 0x00]` before clocking in RX data, and set `.delay.value = 2; .delay.unit = SPI_DELAY_UNIT_USECS;` on `spi_transfer`.
3. **Extended Registers (`0x10`–`0x1F`) & `sysfs`**: Expose `/sys/class/tty/ttySCx/phy_mode` (`highz`, `rs232`, `rs485`, `rs422`, `loopback`), `term_resistor`, and `slew_limit`, plus hook `TIOCSRS485` to `PHY_CTRL` (`0x14`). The driver must apply the selected PHY's supported mode/control truth table; do not assume every candidate implements internal termination or an identical DE interface.

## 2. Host Option B1: Zero-Driver USB Composite (`2x CDC-ACM + HID` or `2x CDC-ACM + WinUSB`)
* **Data Plane**: Standard OS serial ports (`/dev/ttyACM0`, `/dev/ttyACM1` on Linux; `COMx`, `COMy` on Windows) require **zero driver installation**.
* **Control Plane (`iso-duart-ctl`, Apache-2.0)**: Cross-platform C/Python utility using `hidapi` (for `0x00` HID mode) or `libusb` / `WinUSB` (for `0x01` WinUSB mode) to configure `PHY_CTRL` (`0x14`), `DE_HOLD_US` (`0x17`), or switch `USB_PERSONALITY` (`0x18`):
  ```bash
  # Example CLI commands via HID or WinUSB sideband interface:
  iso-duart-ctl --port 0 --phy rs485 --term 1 --de-hold 5
  iso-duart-ctl --port 1 --phy rs232 --parity mark
  ```

## 3. Host Option B2: Standalone Custom Linux USB TTY DKMS Driver (`iso-duart-usb-dkms`, GPL-2.0-only)
When `USB_PERSONALITY` is set to `0x02`, Linux loads `iso_duart_usb.ko` (built on `usb_serial` / `tty_driver`):
* Registers `/dev/ttyISO0` and `/dev/ttyISO1` with full `termios` support (`CMSPAR` Mark/Space parity, up to `921,600 bps`), `TIOCSRS485` ioctl, `TIOCMGET`/`TIOCMSET` modem control (`DTR`/`DSR`/`RTS`/`CTS`/`DCD`/`RI`), and `/sys/class/tty/ttyISOx/phy_mode` attributes—matching the exact user-space API of the SPI DKMS driver.

## 4. Host Option C: MCU + RTOS SPI Library (e.g., Eclipse ThreadX, Apache-2.0)
* Configure MCU SPI Master in **SPI Mode 3 (`CPOL=1, CPHA=1`)** with `>= 2 us` `CS_N` high gap between frames.
* Send `[0x80 | (reg << 2) | (ch << 1), 0x00]` followed by `N` dummy bytes to burst-read up to 512 bytes from `RHR` (`0x00`) in one DMA transfer.
