# 03. RP2040 Firmware Architecture (C / Pico SDK + PL022 SPI0 + TinyUSB)

## 1. Dual-Core Partitioning (Cortex-M0+ @ 133 MHz)
* **Core 0**:
  * Native PL022 `SPI0` Slave ISR & `GPIO 5` (`CS_N`) rising-edge hardware `RESETS` ISR.
  * `TinyUSB` Device Stack (`tud_task()`), dynamically presenting either **Composite (`2x CDC + WinUSB + HID`)** or **Custom Vendor USB (`Bulk + Interrupt + EP0`)** based on `USB_PERSONALITY` (`0x18`).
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

## 3. TinyUSB Dual-Personality Dispatch
* On boot, Core 0 reads `USB_PERSONALITY` from the non-volatile config page in `W25Q16` QSPI Flash:
  * If `0x00` (**Composite Mode**): Registers `tud_cdc_rx_cb()` / `tud_cdc_line_coding_cb()` for data, plus `tud_vendor_control_xfer_cb()` (MS OS 2.0 WinUSB) and `tud_hid_set_report_cb()` (HID fallback) to route register `0x00`–`0x1F` accesses into the exact same `reg_read()` / `reg_write()` engine used by `SPI0`.
  * If `0x01` (**Custom Vendor USB Mode**): Registers vendor Bulk endpoints (`EP1`, `EP2`) directly pumping the 512-byte SPSC ring buffers, plus `EP3` Interrupt IN sending an 8-byte status snapshot whenever `LSR`, `MSR`, or FIFO watermarks change.
