# 05. Raspberry Pi Pico Quick-Prototyping Guide (Zero Custom Hardware)

You can evaluate and develop the entire **ISO-DUART-RP2040** firmware and Linux/RTOS host drivers today using a standard **$4 Raspberry Pi Pico** and off-the-shelf transceiver breakouts.

## 1. Host SPI Wiring (Host SBC/MCU <-> Raspberry Pi Pico)
*If both Host and Pi Pico run at 3.3V logic on the same bench, you can wire directly (or insert an `ISO7762` breakout board for full isolation testing):*

| Host Pin | Raspberry Pi Pico Pin | RP2040 GPIO | Function |
| :--- | :--- | :--- | :--- |
| `HOST_SCK` | **Pin 4** | `GPIO 2` | `SPI0_SCK` (Mode 3) |
| `HOST_MOSI` | **Pin 5** | `GPIO 3` | `SPI0_RX` (MOSI) |
| `HOST_MISO` | **Pin 6** | `GPIO 4` | `SPI0_TX` (MISO) |
| `HOST_CS_N` | **Pin 7** | `GPIO 5` | `SPI0_CSn` + Rising-Edge Reset IRQ |
| `HOST_IRQ_N` | **Pin 9** | `GPIO 6` | Active-Low Interrupt to Host |
| `HOST_RST_N` | **Pin 30** | `RUN` | Optional Hardware Reset |
| `HOST_GND` | **Pin 3 / 8 / 38** | `GND` | Common Ground (non-isolated bench test) |

## 2. Serial Port Wiring on Raspberry Pi Pico
* **UART A (`UART0`)**: `GPIO 0` (Pin 1 = TX), `GPIO 1` (Pin 2 = RX), `GPIO 7` (Pin 10 = RTS), `GPIO 8` (Pin 11 = CTS), `GPIO 13` (Pin 17 = RS-485 Auto-DE).
* **UART B (`UART1`)**: `GPIO 20` (Pin 26 = TX), `GPIO 21` (Pin 27 = RX), `GPIO 22` (Pin 29 = RTS).
  * **Important Pico Board Override**: On a standard Raspberry Pi Pico board, `GPIO 23` (SMPS power-save), `GPIO 24` (VBUS sense), and `GPIO 25` (onboard LED) are used internally. When building with `-DPICO_PROTOTYPE_MODE=1`, remap Port B `CTS_B` to **`GPIO 26`** and `DIR_B` to **`GPIO 27`**.

## 3. Bench Validation Checklist
1. **Loopback Test**: Short `GPIO 0` <-> `GPIO 1` (UART A) and `GPIO 20` <-> `GPIO 21` (UART B) on the Pico.
2. **Linux DKMS Verification**: Connect Pico `SPI0` to a Raspberry Pi 4/5 or Linux SBC, load `iso_duart.ko`, and run `stty -F /dev/ttySC0 921600 parenb parodd cmspar` (Mark parity) to verify zero dropped bytes across 512-byte bursts.
