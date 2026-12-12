# adjapw

ADJAPW fits inside a Bitmain APW3 power supply. It replaces the output-voltage trim pot with a digital potentiometer so a host can set and read back the PSU voltage over I2C. A separate buck regulator provides a 12 V auxiliary output.

![ADJAPW v1 assembled board render showing the power and I2C connectors on the left](docs/images/board-iso.png)

**ADJAPW v1 · 2026-12-11** — The six-layer PCB is fully routed. Firmware and hardware testing are still ahead. The voltage range and current rating below are design targets.

## Design targets

- Sets the APW3 output voltage over I2C, from about 12.1 V to 14.0 V in steps of 10 mV or less.
- Measures the APW3 output voltage and the 12 V auxiliary output, and reports them over I2C.
- Provides a regulated 12 V output designed for 15 A continuous, subject to thermal testing.
- Starts the PSU at its lowest setting (about 12.1 V) and falls back to it whenever the board is unpowered or the microcontroller is in reset.

The controller is a WCH CH32X035F8U6, chosen because it is cheap and has the I2C, SPI and ADC this needs.

## How the voltage adjustment works

The stock APW3 trim pot is a two-wire variable resistor at the top of the PSU's feedback divider. The following measurements come from a stock APW3.

| Measurement | Value |
|---|---|
| Pot pads 1 and 2 (joined on the PSU board) | 12.21 V, the output rail |
| Pot pad 3 | 12.08 V |
| Pot resistance in circuit at that setting | 260 Ω |
| Current through the pot | about 0.5 mA |

From this, the output follows roughly `VOUT = 12.08 V + 0.5 mV per ohm`. The stock 1 kΩ pot therefore only reaches about 12.6 V. Getting to 14 V needs about 3.8 kΩ.

The replacement circuit has four main elements.

- **A digital pot.** An AD5270BRMZ-20 (20 kΩ, 1024 steps, SPI) in parallel with a fixed 4.7 kΩ resistor gives 50 Ω to 3.8 kΩ, which is 12.1 V to 14.0 V.
- **A hard ceiling.** The fixed 4.7 kΩ resistor limits the output to about 14.4 V at any digipot code, and also if the digipot fails open.
- **Isolation.** The pot terminals sit at the PSU output potential, not at ground, so the digipot runs from an isolated 5 V supply (B0505S-1WR3) behind a digital isolator (ISO7741).
- **A start-up bypass.** A small relay (Omron G6K-2F-Y) shorts the pot through its normally-closed contacts whenever its coil is off. The PSU therefore starts at about 12.1 V and returns there when the relay drops out. The planned firmware will set the digipot to its lowest code before energising the relay.

Running the APW3 at 14 V is above what its own pot allowed. The 0.5 mA figure comes from one in-circuit measurement and needs confirming on the first unit before the voltages above are trusted.

## Design overview

| Block | Main parts | Notes |
|---|---|---|
| Controller | CH32X035F8U6 (QFN-20) | I2C target to the host, SPI to the digipot, ADC for both voltages, SWD and UART for debug |
| Voltage sensing | 47 k / 10 k 0.1 % dividers, LM4040 2.5 V reference | 18.8 V full scale. A separate ADC channel reads the reference to correct for variation in the 3.3 V rail |
| Digital pot | AD5270BRMZ-20, 4.7 k parallel resistor | Described above |
| Isolation | B0505S-1WR3 DC/DC, ISO7741 isolator, 5.1 V zener clamp | Keeps the digipot supply inside its 5.5 V limit |
| Start-up bypass | Omron G6K-2F-Y (4.5 V coil), AO3400A driver, 1N4148W flyback | Both relay poles in parallel across the pot |
| 12 V regulator | LM5148 synchronous buck controller, 2 × AON6512, 2.2 µH Coilank APS1770, 2.5 mΩ sense resistor | Fixed 12 V, 400 kHz, current limit about 24 A typical |
| Protection | 25 A fuse on the regulator input, 500 mA fuse on the logic supply | The logic stays powered if the regulator fuse opens |
| Logic supplies | 78M05, XC6206P332 | 5 V for the isolated DC/DC, relay coil and 3.3 V regulator |

The 12 V regulator is a plain buck, so it cannot boost. When the PSU is set below about 12.4 V, the 12 V output follows the PSU voltage minus the drop through the regulator.

## Connectors

Positions are given looking at the top of the board.

| Ref | Function | Type | Position | Pins |
|---|---|---|---|---|
| J1 | Adjustable input from the PSU | Two plated 3.0 mm holes for 14 AWG or 12 AWG wire | Left of centre | Square pad (left) = GND, round pad (right) = + |
| J2 | Regulated 12 V output | Molex Mini-Fit Jr 2×3, right angle | Left edge, upper | 1–3 = +12 V, 4–6 = GND |
| J3 | I2C host | HY2.0 4-pin, 2 mm pitch, right angle, locking tab up | Left edge, lower | 1 = GND, 2 = EN, 3 = SCL, 4 = SDA. GND is the pin nearest J1 |
| J4 | Debug | 1×5 header, 2.54 mm | Top right | 1 = 3V3, 2 = SWDIO, 3 = SWCLK, 4 = UART TX, 5 = GND |
| J5 | Wires to the pot pads | Two plated holes, 2.54 mm pitch | Bottom edge, right | 1 = pot pads 1+2, 2 = pot pad 3 |

## Microcontroller pins

| Pin | Use |
|---|---|
| PA0 | PSU output voltage (ADC) |
| PA1 | 2.5 V reference (ADC) |
| PA2 | 12 V auxiliary output voltage (ADC) |
| PA3 | Regulator power-good input |
| PA4, PA5, PA7 | SPI chip select, clock and data to the digipot, through the isolator |
| PA6 | Relay enable (high opens the pot bypass) |
| PB0 | Regulator enable, open drain (low turns the 12 V output off) |
| PB1 | Status LED |
| PB3 | UART TX for debug |
| PB11 | EN line from the host cable (meaning to be defined) |
| PC16, PC17 | I2C SDA and SCL (AFIO remap 4) |
| PC18, PC19 | SWDIO and SWCLK |

Check the CH32X035 lot code when buying. Lots with a 0 as the fifth digit from the end lack I2C.

## Board

| Top | Bottom |
|:---:|:---:|
| [![Top of ADJAPW v1 with the power stage and connectors](docs/images/board-top.png)](docs/images/board-top.png) | [![Bottom of ADJAPW v1 with low-profile components](docs/images/board-bottom.png)](docs/images/board-bottom.png) |

The 60 × 40 mm board has gently rounded (G2) corners and four non-plated M3 mounting holes. The lower-left hole sits 10.3 mm from the left edge to clear J3. The top silkscreen marks **ADJAPW v1**, J1 polarity and the four J3 pins. Both sides omit reference designators.

All 81 fitted parts have LCSC numbers and 3D models. The 48 parts on the back are under 2 mm tall. J1 and J5 are pairs of plated holes for soldered wires.

### Routing and fabrication

The first run is planned for five boards using JLCPCB's base-price six-layer process. The [KiCad project](boards/adjapw/adjapw.kicad_pro) and [custom rules](boards/adjapw/adjapw.kicad_dru) target the following specifications.

| Feature | ADJAPW v1 |
|---|---|
| Board | 1.6 mm FR-4, green solder mask, ENIG finish |
| Copper | 1 oz outer layers, 0.5 oz inner layers |
| Minimum trace width / spacing | 0.09 mm / 0.09 mm |
| Through vias (diameter / drill) | 0.45 / 0.20 mm and 0.60 / 0.30 mm |

**Via-in-pad requirement.** Some vias land directly in surface-mount pads. Specify epoxy-filled, copper-capped vias (POFV) for both drill sizes when ordering.

The top layer carries the regulator's high-current pours. In1 and In4 are reference planes. They keep `GND` and `GND_ISO` separate, as do the outer-layer pours. In2 and In3 carry signals, including the paired Kelvin sense traces from the 2.5 mΩ shunt (R21) to the LM5148 (U5).

## Verification and next steps

KiCad's 2026-12-11 design rule check with zones refilled found **0 errors, 0 unconnected items and 0 schematic mismatches**. All 204 warnings concern silkscreen. Of these, 199 flag line width. The remaining five concern the board edge at J2 and J3, the solder mask at U1 and the spacing between L1 and U2 markings.

### Before ordering

- Review the silkscreen warnings and confirm the via fill on the fabrication quote.
- Check the custom footprints for the I2C header (J3), 25 A fuse (F1) and inductor (L1) against real parts. Verify that the isolated DC/DC module (PS1) fits its footprint's 0.7 mm holes.
- Check the regulator compensation with TI's LM5148 calculator. Review the host connector’s ESD protection. The signal lines have 100 Ω series resistors and no dedicated ESD protection.
- Recheck AD5270-20 availability and generate the fabrication and assembly files.

### Firmware and first build

- Define the I2C address, register map, host EN behaviour and regulation strategy. Implement the digipot driver, relay start-up sequence, watchdog and ADC calibration.
- Verify the measured 0.5 mA feedback current, the predicted 14.4 V ceiling and the relay fallback on the first unit.
- Check loop stability and load-test the 12 V output up to 15 A before setting its continuous rating. Measure the relay temperature in particular. The estimated board dissipation is 3.5 W at 15 A and the relay's ambient limit is 70 °C.

## Repository layout

```
boards/adjapw/
  adjapw.kicad_pro     KiCad project
  adjapw.kicad_sch     schematic (one A3 sheet, with design notes on the sheet)
  adjapw.kicad_pcb     routed six-layer board
  adjapw.kicad_dru     custom fabrication rules
  adjapw.kicad_sym     project symbols
  adjapw.pretty/       project footprints
  3d/                  project-local STEP models
docs/images/           renders used in this README
```

Open the [project](boards/adjapw/adjapw.kicad_pro) with KiCad 10.99 or a compatible build. Older releases may not open these files. Install KiCad's standard 3D model libraries to see the full assembly. The [schematic](boards/adjapw/adjapw.kicad_sch) includes design notes and calculations.

## Safety

The APW3 is a mains power supply. It contains lethal voltages and capacitors that stay charged after it is unplugged. This board is an unbuilt, untested design that changes how the PSU regulates its output. Use it at your own risk.

## References and credits

- [SynthexBTC/APW3-Module](https://github.com/SynthexBTC/APW3-Module), a similar project.
- [CH32X035 datasheet](https://akizukidenshi.com/goodsaffix/CH32X035.pdf).
- The Molex connector symbol, footprint and 3D model were copied from the bitcrane-v3.1 project.
- The LCSC/EasyEDA library supplied the models for the inductor, 25 A fuse, I2C header, CH32X035F8U6 (U1, C42442062) and B0505S-1WR3 (PS1, C5183119).

## License

Copyright (c) 2026 skot.

The original design files and documentation in this repository are licensed under the [CERN Open Hardware Licence Version 2 — Strongly Reciprocal (CERN-OHL-S-2.0)](LICENSE). Third-party assets retain their applicable licenses and notices.

[Source repository](https://github.com/skot/adjapw)

This design is provided as is, without warranty. See [LICENSE](LICENSE) for the full terms.
