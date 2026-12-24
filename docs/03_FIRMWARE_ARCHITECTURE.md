# 03. RP2040 Firmware Architecture (C / Pico SDK + PL022 SPI0 + TinyUSB)

## 1. Dual-Core Partitioning (Cortex-M0+ @ 133 MHz)
* **Core 0**:
  * Native PL022 `SPI0` Slave ISR & `GPIO 5` (`CS_N`) rising-edge hardware `RESETS` ISR.
  * `TinyUSB` Device Stack (`tud_task()`), presenting the configured `USB_PERSONALITY` (`0x00` = `2x CDC + HID`, `0x01` = `2x CDC + WinUSB`, or `0x02` = `Standalone Custom Vendor USB`).
  * Unified Register File (`0x00`–`0x1F`) & `THVD4431` PHY/Modem GPIO control.
* **Core 1**:
  * Hard-real-time SRAM loop (`__not_in_flash_func`) servicing PL011 `UART0` and `UART1` 32B hardware FIFOs into 512B SPSC ring buffers, RS-485 `DIR` Auto-DE timing, and `MOD_IRQ_N` (`GPIO 6`) assertion.

## 2. `CS_N` Rising-Edge Hardware Reset ISR (SRAM Resident)
```c
// SPDX-License-Identifier: Apache-2.0
// Copyright (c) 2026 KUN-YI CHEN <knuyi.chen@gmail.com>

void __not_in_flash_func(on_cs_rising_irq)(uint gpio, uint32_t events) {
    if (gpio == 5 && (events & GPIO_IRQ_EDGE_RISE)) {
        // Hardware reset PL022 SPI0 via RESETS controller (~150 ns)
        hw_set_bits(&resets_hw->reset, RESETS_RESET_SPI0_BITS);
        hw_clear_bits(&resets_hw->reset, RESETS_RESET_SPI0_BITS);
        while (!(resets_hw->reset_done & RESETS_RESET_SPI0_BITS)) {
            tight_loop_contents();
        }

        // Restore Slave Mode 3 configuration immediately
        spi0_hw->cr0   = saved_cr0;
        spi0_hw->dmacr = saved_dmacr;
        spi0_hw->cr1   = SPI_SSPCR1_MS_BITS | SPI_SSPCR1_SSE_BITS;

        // Reset protocol state & pre-load 0x00 dummy byte for next transaction
        spi_state = 0;
        spi0_hw->dr = 0x00;
    }
}
```

## 3. TinyUSB Multi-Personality Dispatch
On boot, Core 0 reads `USB_PERSONALITY` (`0x18`) from the non-volatile config page in `W25Q16` QSPI Flash and returns the matching USB Configuration & BOS descriptors:
* **`0x00` (`2x CDC-ACM + HID`)**: Uses `tud_cdc_rx_cb()` / `tud_cdc_line_coding_cb()` for data, and `tud_hid_set_report_cb()` / `tud_hid_get_report_cb()` to bridge 64-byte HID reports into `reg_read()` / `reg_write()`.
* **`0x01` (`2x CDC-ACM + WinUSB`)**: Uses `tud_cdc_*` for data, and `tud_vendor_control_xfer_cb()` (with MS OS 2.0 BOS descriptors) for EP0/EP4 register reads and writes.
* **`0x02` (`Standalone Custom Vendor USB`)**: Disables CDC/HID descriptors and exposes dedicated Bulk IN/OUT endpoints (`EP1`, `EP2`) directly pumping the 512-byte SPSC ring buffers, plus `EP3` Interrupt IN sending an 8-byte status snapshot whenever `LSR`, `MSR`, or FIFO watermarks change.
