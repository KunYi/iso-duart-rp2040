# 06. 3.3V Multiprotocol PHY Selection

## 1. Non-Negotiable Selection Requirements

Each isolated UART port uses **one integrated, software-selectable multiprotocol transceiver**. The same IC must support all three physical layers:

- RS-232
- RS-485
- RS-422

The IC must be powered from the proposed **3.3V isolated rail**. A part that only accepts 5V on its main supply is not acceptable, even if its logic inputs happen to tolerate 3.3V. Parts requiring separate single-protocol RS-232 and RS-485/422 transceivers are also excluded.

This is a selectable-PHY architecture, not a requirement to support all three electrical interfaces simultaneously on the same connector. The RP2040 configures the PHY mode; the active electrical standard is selected per port.

## 2. Candidate Devices

The following devices meet the initial functional screen for integrated RS-232/RS-485/RS-422 support and 3.3V supply operation. They are candidates for datasheet-level design review, not yet schematic-approved parts.

| Device | RS-232 channels | RS-485/422 channels | 3.3V operation | Integrated termination | Initial assessment |
|---|---:|---:|---|---|---|
| TI `THVD4431` | 3T / 5R | 1T / 1R | VCC 3.0–5.5V; logic supports 3.3V | Switchable 120Ω | Strong reference; best alignment with current 3T/5R DB9 and single differential channel |
| TI `THVD4431A` | 3T / 5R | 1T / 1R | VCC 3.0–5.5V; VIO 1.65–5.5V | Switchable 120Ω | Newer TI option; evaluate its separate VIO and updated control/pin requirements |
| MaxLinear `SP339E` | 3T / 5R | 1T / 1R | 3.3V or 5V single supply | Switchable 120Ω | Closest functional alternative to THVD4431; 20Mbps differential mode |
| ADI `MAX3160E` | 2T / 2R | 1T / 1R | 3.0–5.5V | No integrated 120Ω termination specified | Pin-programmable RS-232 or RS-485/422; reduced RS-232 modem-signal coverage |
| ADI `MAX3161E` | 2T / 2R | 1T / 1R | 3.0–5.5V | No integrated 120Ω termination specified | Same functional class as MAX3160E; compare package and pin mapping |
| ADI `MAX3162E` | 2T / 2R | 1T / 1R | 3.0–5.5V | No integrated 120Ω termination specified | RS-232 and RS-485/422 blocks can operate simultaneously; not the same shared-pin mux architecture |
| ADI `LTC2870` | 2T / 2R | 1T / 1R | VCC 3.0–5.5V; VL 1.7–VCC | Integrated selectable 120Ω RS-485 and 5kΩ RS-232 termination | Pin-configurable shared-I/O multiprotocol device; promising alternative |
| ADI `LTC2871` | 2T / 2R | 1T / 1R | VCC 3.0–5.5V; VL 1.7–VCC | Integrated selectable termination | Independent RS-232 and RS-485/422 paths; more suitable when separate signal groups are acceptable |

### Interpretation

- `THVD4431`, `THVD4431A`, and `SP339E` provide 3T/5R RS-232 coverage, matching all eight conventional DB9 signal functions (3 outputs, 5 inputs) used by the current logical interface.
- `MAX3160E` / `MAX3161E` are genuinely multiprotocol and 3.3V powered, but their 2T/2R RS-232 interface does not preserve the project's full 3T/5R modem-signal set.
- `MAX3162E` and `LTC2871` integrate both interface types but expose separate functional paths; they are not automatically drop-in replacements for a shared connector and software-switched signal map.
- `LTC2870` is the more relevant LTC candidate for a shared-I/O, pin-configurable interface.

## 3. Recommended Shortlist

For the current ISO-DUART signal model, prioritize:

1. **TI THVD4431A / THVD4431** — baseline and continuity option; 3T/5R RS-232, RS-485/422, 3.0V minimum VCC, integrated 120Ω termination. Confirm exact VIO and pinout differences between A and non-A revisions before layout.
2. **MaxLinear SP339E** — closest alternate with 3T/5R RS-232, 1T/1R RS-485/422, 3.3V single-supply operation, and switchable termination.
3. **ADI LTC2870** — retain as an alternate shared-I/O multiprotocol architecture; review its external inductor/boost implementation and its 2T/2R RS-232 limitation.

`MAX3160E` and `MAX3161E` remain valid multiprotocol devices, but are secondary candidates because they do not preserve the full 3T/5R RS-232 modem-signal coverage. `MAX3162E` and `LTC2871` are conditional candidates because their independent/simultaneous signal paths may not match the project's single shared connector topology.

## 4. 3.3V Power and Logic-Domain Rules

The production module currently defines `ISO_3V3_A` and `ISO_3V3_B`. Candidate qualification must distinguish:

1. **PHY main supply (`VCC`)**: must support 3.3V operation. A 3.3V logic input rating alone does not qualify a 5V-only PHY.
2. **Logic supply (`VIO` / `VL`, if present)**: must accept the RP2040-side isolated logic level used by the design. For a 3.3V design, 3.3V must be within the recommended operating range, not merely an absolute maximum.
3. **RS-232 charge pump**: must generate compliant bipolar line levels from the 3.3V supply without an external 5V rail.
4. **RS-485/RS-422 output levels**: verify differential output guarantees at VCC = 3.0V or 3.3V under the intended termination/load. Do not infer 5V performance from a headline maximum data rate.

The isolated DC-DC output remains 3.3V in this architecture. Do not silently add a 5V field rail to accommodate a candidate.

## 5. Interface and Isolation Consequences

The existing GPIO table in `01_HARDWARE_SPEC_AND_PINOUT.md` describes the THVD4431 signal model. It is not a generic pin-compatible interface:

- THVD4431-family devices use `MODE`, `DIR`, `TERM`, and `SLR` controls with device-specific logic pin assignments.
- SP339E uses its own signal names, mode controls, and pin assignments.
- MAX316x parts use their own mode, half/full-duplex, shutdown, and slew-rate controls.
- LTC2870/LTC2871 use their own mode/control pins and, for LTC2871, independent RS-232 and RS-485/422 signal groups.

Before schematic capture, create a candidate-specific pin translation table covering every logic input/output, mode strap, driver enable, receiver enable, termination control, shutdown pin, and unused pin. Then recalculate:

- Digital isolator forward/reverse channel count.
- RP2040 GPIO allocation.
- Isolated supply current and DC-DC power budget.
- External termination/bias network.
- DB9 signal availability and connector routing.
- Firmware mode truth table and unsupported-control behavior.

Do not assume the current 12-channel isolator budget or `L1`–`L8` pin mapping is valid for every candidate.

## 6. RS-232 DB9 Signal Coverage

The current full-modem logical target is 3 drivers / 5 receivers:

| DB9 pin | DTE signal | Direction at DTE | Required PHY direction |
|---:|---|---|---|
| 1 | DCD | Input | Receiver |
| 2 | RXD | Input | Receiver |
| 3 | TXD | Output | Driver |
| 4 | DTR | Output | Driver |
| 5 | Signal Ground | — | Ground |
| 6 | DSR | Input | Receiver |
| 7 | RTS | Output | Driver |
| 8 | CTS | Input | Receiver |
| 9 | RI | Input | Receiver |

Devices with only 2T/2R RS-232 support cannot implement the full DB9 modem-signal set without extra hardware, which is not permitted by the single-IC PHY requirement. Such devices may only be retained as a reduced-feature alternative if the product requirements are explicitly changed; they are not equivalent replacements for the current full-modem design.

## 7. Explicitly Excluded

- RS-232-only transceivers (for example MAX3232E, MAX3243E, SP3232E).
- RS-485-only / RS-422-only transceivers (for example MAX485-class devices).
- Any design that combines separate RS-232 and RS-485/422 chips or external analog switches to emulate a multiprotocol PHY.
- Any device whose main supply cannot operate from the 3.3V isolated rail.

These are excluded regardless of price, availability, or individual electrical performance because they violate the project's core architecture.

## 8. Qualification Before BOM Freeze

For each shortlisted exact orderable part number, record:

- Current lifecycle status, temperature grade, package, and orderable suffix.
- Recommended VCC/VIO/VL range and guaranteed operation at 3.3V.
- RS-232 and RS-485/422 data-rate guarantees at 3.3V.
- RS-232 output swing under the specified 3kΩ load.
- RS-485/422 differential output under the specified bus load.
- ESD ratings and fault protection.
- Termination resistance, tolerance, enable mechanism, and whether external bias is required.
- Power-up default state and safe behavior during RP2040 reset.
- Exact control truth table and pin-level compatibility with the isolation network.

No candidate is schematic-approved until the above review and a bench validation are complete.

## 9. Primary References

- TI [THVD4431](https://www.ti.com/product/THVD4431) and [THVD4431A](https://www.ti.com/product/THVD4431A) product pages and datasheets.
- MaxLinear [SP339](https://www.maxlinear.com/product/interface/serial-transceivers/multiprotocol/dual-protocol/sp339) product page and datasheet.
- Analog Devices [MAX3160E](https://www.analog.com/en/products/max3160e.html), [MAX3161E](https://www.analog.com/en/products/max3161e.html), and [MAX3162E](https://www.analog.com/en/products/max3162e.html) product pages and datasheet.
- Analog Devices [LTC2870](https://www.analog.com/en/products/ltc2870.html) and [LTC2871](https://www.analog.com/en/products/ltc2871.html) product pages and datasheet.
