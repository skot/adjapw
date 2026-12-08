# adjapw

An adapter board that goes inside a Bitmain APW3 power supply. It replaces the APW3's output-voltage trim pot with a digitally controlled one, so the PSU output can be set and read back over I2C, and it adds a regulated 12 V auxiliary output.

![Board render, top side](docs/images/board-iso.png)

**Status (2026-12-08): schematic complete, parts placed and labelled, not yet routed. Nothing has been built or tested.**

## What it does

- Sets the APW3 output voltage over I2C, from about 12.1 V to 14.0 V in steps of 10 mV or less.
- Measures the APW3 output voltage and the 12 V auxiliary output, and reports them over I2C.
- Provides a regulated 12 V output sized for 15 A (the final current target is still to be decided).
- Starts the PSU at its lowest setting (about 12.1 V) and falls back to it whenever the board is unpowered or the microcontroller is in reset.

The controller is a WCH CH32X035F8U6, chosen because it is cheap and has the I2C, SPI and ADC this needs.

## How the voltage adjustment works

The stock APW3 trim pot is a two-wire variable resistor at the top of the PSU's feedback divider. Measurements on a real APW3:

| Measurement | Value |
|---|---|
| Pot pads 1 and 2 (joined on the PSU board) | 12.21 V, the output rail |
| Pot pad 3 | 12.08 V |
| Pot resistance in circuit at that setting | 260 Ω |
| Current through the pot | about 0.5 mA |

From this, the output follows roughly `VOUT = 12.08 V + 0.5 mV per ohm`. The stock 1 kΩ pot therefore only reaches about 12.6 V; getting to 14 V needs about 3.8 kΩ.

The board replaces the pot with:

- **A digital pot.** An AD5270BRMZ-20 (20 kΩ, 1024 steps, SPI) in parallel with a fixed 4.7 kΩ resistor gives 50 Ω to 3.8 kΩ, which is 12.1 V to 14.0 V.
- **A hard ceiling.** The fixed 4.7 kΩ resistor limits the output to about 14.4 V at any digipot code, and also if the digipot fails open.
- **Isolation.** The pot terminals sit at the PSU output potential, not at ground, so the digipot runs from an isolated 5 V supply (B0505S-1WR3) behind a digital isolator (ISO7741).
- **A start-up bypass.** A small relay (Omron G6K-2F-Y) shorts the pot through its normally-closed contacts whenever its coil is off. The PSU therefore starts at about 12.1 V, and returns there if the firmware stops. Firmware sets the digipot to its lowest code, then energises the relay to hand over control.

Running the APW3 at 14 V is above what its own pot allowed. The 0.5 mA figure comes from one in-circuit measurement and needs confirming on the first unit before the voltages above are trusted.

## Design overview

| Block | Main parts | Notes |
|---|---|---|
| Controller | CH32X035F8U6 (QFN-20) | I2C target to the host, SPI to the digipot, ADC for both voltages, SWD and UART for debug |
| Voltage sensing | 47 k / 10 k 0.1 % dividers, LM4040 2.5 V reference | 18.8 V full scale; the reference is read on its own ADC channel to correct for the 3.3 V rail |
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
| J1 | 12 V input from the PSU | Two plated 3.0 mm holes for 14 AWG or 12 AWG wire | Left of centre | Square pad (left) = GND, round pad (right) = + |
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
| PA6 | Relay enable: high opens the pot bypass |
| PB0 | Regulator enable, open drain: low turns the 12 V output off |
| PB1 | Status LED |
| PB3 | UART TX for debug |
| PB11 | EN line from the host cable (meaning to be defined) |
| PC16, PC17 | I2C SDA and SCL (AFIO remap 4) |
| PC18, PC19 | SWDIO and SWCLK |

Sourcing note: CH32X035 lots whose lot number has a 0 as the fifth digit from the end have no I2C. Check the lot code when buying.

## Board

![Top](docs/images/board-top.png)
![Bottom](docs/images/board-bottom.png)

- 60 × 40 mm, 4 copper layers.
- Tall parts are on the top. The back carries 48 small passives, diodes and SOT-23 parts, all under 2 mm tall.
- Four non-plated M3 mounting holes: three at the corners and one at the bottom, 10.3 mm from the left edge, because the I2C header occupies that corner.
- 81 fitted parts, plus the two pairs of wire holes (J1 and J5). Every fitted part has an LCSC part number in the schematic. The first run is planned as 5 boards from JLCPCB.

## Where the project stands

Done:

- Schematic, first pass. KiCad's electrical rules check reports no violations.
- All parts chosen, with LCSC numbers and footprints.
- Board outline, mounting holes and connector positions.
- Placement of every part on both sides. The design rules check reports no courtyard or clearance errors.
- 3D models for all fitted parts, and reference labels on the silkscreen.

Not done:

- Routing. There are no tracks, pours or vias yet.
- Functional silkscreen: connector names, polarity marks, I2C pin names, board name and revision.
- Firmware. There is none in this repository yet.
- Any build or test.

Known open items:

- The 12 V output current target is still to be decided. The regulator is sized for 15 A continuous.
- Three footprints were drawn for this project and have not been checked against real parts: the I2C header (J3), the 25 A fuse (F1) and the inductor (L1). The isolated DC/DC (PS1) uses a stock footprint with 0.7 mm holes that needs checking against the part's pins.
- The regulator's loop compensation values are starting values and need checking with TI's LM5148 calculator and on the bench.
- The relay is rated to 70 °C ambient, and the board is estimated to dissipate about 3.5 W at 15 A. Its temperature needs measuring on the first unit.
- The I2C address, register map, the meaning of the host EN line and the regulation behaviour are not defined yet.
- The host connector has no ESD protection, only 100 Ω series resistors.
- The AD5270-20 has the lowest stock of any part on the bill of materials.
- Five silkscreen labels (C21, C22, C23, C4, J5) are plain text rather than the parts' own reference text, so they will not follow if the designators are renumbered.

## Plan

1. Review the placement and add the functional silkscreen labels.
2. Route the board: assign the inner layers, pour the 15 A power paths, keep the regulator's switching loop tight, and route the current-sense lines as a pair.
3. Run the design rules check on the routed board and check the three project footprints against real parts.
4. Generate fabrication and assembly files and order 5 boards from JLCPCB.
5. Write the firmware: I2C target and register map, digipot driver, start-up sequence, watchdog, and voltage calibration.
6. Bring up the first unit: confirm the 0.5 mA slope and the 14.4 V ceiling, check the relay fallback, load-test the 12 V output up to 15 A, and measure temperatures.

## Repository layout

```
boards/adjapw/
  adjapw.kicad_pro     KiCad project
  adjapw.kicad_sch     schematic (one A3 sheet, with design notes on the sheet)
  adjapw.kicad_pcb     board
  adjapw.kicad_sym     project symbols
  adjapw.pretty/       project footprints
  3d/                  3D models used by the project footprints
docs/images/           renders used in this README
```

The files were saved with a KiCad 10 development build (10.99). Older KiCad releases may not open them. The schematic sheet carries the detailed design notes, including the calculations behind the values above.

## Safety

The APW3 is a mains power supply. It contains lethal voltages and capacitors that stay charged after it is unplugged. This board is an unbuilt, untested design that changes how the PSU regulates its output. Use it at your own risk.

## References and credits

- [SynthexBTC/APW3-Module](https://github.com/SynthexBTC/APW3-Module), a similar project.
- [CH32X035 datasheet](https://akizukidenshi.com/goodsaffix/CH32X035.pdf).
- The Molex connector symbol, footprint and 3D model were copied from the bitcrane-v3.1 project.
- The 3D models for the inductor, the 25 A fuse and the I2C header come from the LCSC/EasyEDA library.

## License

Copyright (c) 2026 skot.

The original design files and documentation in this repository are licensed under the [CERN Open Hardware Licence Version 2 — Strongly Reciprocal (CERN-OHL-S-2.0)](LICENSE). Third-party assets retain their applicable licenses and notices.

Source location: <https://github.com/skot/adjapw>.

This design is provided as is, without warranty; see [LICENSE](LICENSE) for the full terms.
