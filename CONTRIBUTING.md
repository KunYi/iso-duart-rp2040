# Contributing to ISO-DUART-RP2040 (RFC & Open Architecture)

Thank you for your interest in **ISO-DUART-RP2040**! Because this repository is currently in the **RFC (Request for Comments) and community validation phase**, the most valuable contributions are:

1. **Use-Case & Demand Validation**: Open an [Interest Check Issue](.github/ISSUE_TEMPLATE/interest-check.yml) describing your host OS/MCU, preferred host bus (SPI vs. USB), serial protocols, and whether you would use a Pi Pico prototype or a 4-layer SMD stamp module.
2. **Specification & Register Map Review**: Open an [RFC Feedback Issue](.github/ISSUE_TEMPLATE/spec-feedback.yml) if you spot edge cases in our UART-side isolation topology, native PL022 `SPI0` Mode 3 framing, USB Composite (`2x CDC + HID` or `2x CDC + WinUSB`) control plane, or `0x00`–`0x1F` register layout.
3. **Prototype Pull Requests**: If you prototype the firmware on a Raspberry Pi Pico or adapt the `sc16is7xx` / custom USB Linux DKMS drivers, PRs are welcome!

## Licensing of Contributions
By submitting a pull request, you agree that your contribution will be licensed under the same component license as the files you modify (`CC-BY-4.0` for docs, `Apache-2.0` for firmware/RTOS code, `GPL-2.0-only` for Linux kernel DKMS code), with attribution preserved in `NOTICE`.
