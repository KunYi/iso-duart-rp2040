# 04. Host Driver Integration: Linux DKMS & MCU RTOS

## 1. Embedded Linux DKMS Driver (`iso-duart-dkms`, GPL-2.0-only)
Fork `drivers/tty/serial/sc16is7xx.c` and package via DKMS (`iso_duart.ko`):
1. **SPI Mode 3 & Device Tree**: Add `"custom,iso-duart-rp2040"` to `sc16is7xx_dt_ids[]`, set `spi->mode |= SPI_MODE_3;`, and configure `spi-cpol; spi-cpha;` in Device Tree.
2. **1-Byte Read Turnaround & >= 2 us Inter-Frame Delay**: Update `sc16is7xx_regmap_read()` to send `[CmdByte, 0x00]` before clocking in RX data, and set `.delay.value = 2; .delay.unit = SPI_DELAY_UNIT_USECS;` on `spi_transfer`.
3. **Extended Registers (`0x10`–`0x1F`) & `sysfs`**: Expose `/sys/class/tty/ttySCx/phy_mode` (`highz`, `rs232`, `rs485`, `rs422`, `loopback`), `term_resistor`, and `slew_limit`, plus hook `TIOCSRS485` to `PHY_CTRL` (`0x14`).

## 2. MCU + RTOS Library (e.g., Eclipse ThreadX, Apache-2.0)
* Configure MCU SPI Master in **SPI Mode 3 (`CPOL=1, CPHA=1`)** with `>= 2 us` `CS_N` high gap between frames.
* Send `[0x80 | (reg << 2) | (ch << 1), 0x00]` followed by `N` dummy bytes to burst-read up to 512 bytes from `RHR` (`0x00`) in one DMA transfer.
