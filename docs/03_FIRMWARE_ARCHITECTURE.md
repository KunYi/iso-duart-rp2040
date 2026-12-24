# 03. RP2040 Firmware Architecture (C / Pico SDK + Native PL022 SPI0)

## 1. Dual-Core Partitioning (Cortex-M0+ @ 133 MHz)
* **Core 0**: Native PL022 `SPI0` Slave ISR, `GPIO 5` (`CS_N`) rising-edge hardware `RESETS` ISR, Register File (`0x00`–`0x1F`), `THVD4431` PHY/Modem GPIO control, and optional USB CDC-ACM diagnostic console.
* **Core 1**: Hard-real-time SRAM loop (`__not_in_flash_func`) servicing PL011 `UART0` and `UART1` 32B hardware FIFOs into 512B SPSC ring buffers, RS-485 `DIR` Auto-DE timing, and `MOD_IRQ_N` (`GPIO 6`) assertion.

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

## 3. PL011 Stick Parity Helper (Mark / Space)
```c
void duart_apply_line_format(uart_inst_t *uart, uint8_t lcr, uint8_t *ext_status) {
    uint32_t wlen = (lcr & 0x03) << UART_UARTLCR_H_WLEN_LSB;
    uint32_t stp2 = (lcr & 0x04) ? UART_UARTLCR_H_STP2_BITS : 0;
    uint32_t pen  = (lcr & 0x08) ? UART_UARTLCR_H_PEN_BITS  : 0;
    uint32_t eps  = (lcr & 0x10) ? UART_UARTLCR_H_EPS_BITS  : 0;
    uint32_t sps  = (lcr & 0x20) ? UART_UARTLCR_H_SPS_BITS  : 0;
    uint32_t brk  = (lcr & 0x40) ? UART_UARTLCR_H_BRK_BITS  : 0;

    if (((lcr & 0x03) == 0x00) && (lcr & 0x04)) {
        *ext_status |= 0x01; // STOP15_WARN (clamped to 2 stop bits)
    } else {
        *ext_status &= ~0x01;
    }

    uart_get_hw(uart)->lcr_h = wlen | stp2 | pen | eps | sps | brk | UART_UARTLCR_H_FEN_BITS;
}
```
