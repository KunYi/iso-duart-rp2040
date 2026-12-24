# 05. Raspberry Pi Pico Quick-Prototyping Guide (Zero Custom Hardware)

You can evaluate and develop the entire **ISO-DUART-RP2040** firmware (both **Host SPI** and **Host USB**) and Linux/RTOS host drivers today using a standard **$4 Raspberry Pi Pico** and off-the-shelf transceiver breakouts.

## 1. Host Bus Wiring Options
* **USB Host Testing**: Simply plug a Micro-USB cable from your Linux PC, Windows PC, or Raspberry Pi into the Pi Pico's onboard USB port. All USB modes (`2x CDC+HID`, `2x CDC+WinUSB`, and `Standalone Custom USB`) work out of the box!
* **SPI Host Testing** (Wire to Linux SBC or MCU dev board):
  * `GPIO 2` (Pin 4) -> `HOST_SCK` (SPI Mode 3)
  * `GPIO 3` (Pin 5) -> `HOST_MOSI`
  * `GPIO 4` (Pin 6) -> `HOST_MISO`
  * `GPIO 5` (Pin 7) -> `HOST_CS_N` (Rising-Edge Reset IRQ)
  * `GPIO 6` (Pin 9) -> `HOST_IRQ_N`
  * `RUN` (Pin 30) -> `HOST_RST_N` (Optional)
  * `GND` (Pin 3 / 8 / 38) -> `HOST_GND`

## 2. Serial Port & Isolator Wiring on Raspberry Pi Pico
* **UART A (`UART0`)**: `GPIO 0` (Pin 1 = TX), `GPIO 1` (Pin 2 = RX), `GPIO 7` (Pin 10 = RTS), `GPIO 8` (Pin 11 = CTS), `GPIO 13` (Pin 17 = RS-485 Auto-DE).
* **UART B (`UART1`)**: `GPIO 20` (Pin 26 = TX), `GPIO 21` (Pin 27 = RX), `GPIO 22` (Pin 29 = RTS).
  * **Important Pico Board Override**: On a standard Raspberry Pi Pico board, `GPIO 23` (SMPS power-save), `GPIO 24` (VBUS sense), and `GPIO 25` (onboard LED) are used internally. When building with `-DPICO_PROTOTYPE_MODE=1`, remap Port B `CTS_B` to **`GPIO 26`** and `DIR_B` to **`GPIO 27`**.
* **Testing Galvanic Isolation on Bench**: Insert an `ISO7762` + `B0303S-1WR3` breakout board between the Pico's UART/Control GPIOs (`GPIO 0, 1, 7..16`) and a supported 3.3V multiprotocol transceiver evaluation board. Do not substitute a single-protocol `MAX485` board for the integrated RS-232/RS-485/RS-422 PHY used by the production design.
