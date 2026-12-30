# UBC AeroDesign Flight Controller SoM

Flight-controller SoM for UBC AeroDesign. STM32H757, for ArduPilot, 55 × 40 mm, 8 layers, Altium. Plugs into a carrier and a payload board through two Hirose DF17 connectors.

**Status:** Rev A arrived Dec 2026, in bring-up.

**Measured / not tested:** powers up from USB with the 3V3 LED on (photo below); no measurements published yet for the rails, sensors or ArduPilot.

**Code:** none. Firmware will be written by the UBC AeroDesign firmware team; my part is the hardware and bring-up support.

<table>
  <tr>
    <td width="33%" align="center"><img src="photos/front.jpg" alt="Photo of an assembled Rev A module standing on a bench, a second one behind it"><br><sub>Rev A, top side</sub></td>
    <td width="33%" align="center"><img src="photos/powered.jpg" alt="Photo of a Rev A module on a USB-C cable with the 3V3 and PK2 LEDs lit"><br><sub>On USB power, 3V3 LED on</sub></td>
    <td width="33%" align="center"><img src="photos/back.jpg" alt="Photo of the bottom side: two DF17 connectors, microSD socket and contour-line silkscreen"><br><sub>Rev A, bottom side</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="renders/gallery/top-angle.jpg" alt="Top side at an angle: STM32H757, USB-C, SWD header"><br><sub>Top side (render)</sub></td>
    <td width="33%" align="center"><img src="renders/gallery/bottom-angle.jpg" alt="Bottom side at an angle"><br><sub>Bottom: DF17 connectors, microSD (render)</sub></td>
    <td width="33%" align="center"><img src="renders/gallery/layers.jpg" alt="Exploded view of the copper layers"><br><sub>Copper layers, exploded</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="renders/gallery/top.jpg" alt="Top side, straight on"><br><sub>Top, straight on (render)</sub></td>
    <td width="33%" align="center"><img src="renders/gallery/bottom.jpg" alt="Bottom side, straight on"><br><sub>Bottom, straight on (render)</sub></td>
    <td width="33%" align="center"><img src="renders/gallery/signal-layers.jpg" alt="The four signal layers overlaid"><br><sub>Signal layers overlaid</sub></td>
  </tr>
</table>

<p align="center">
  <b><a href="FC_SoM_RevA_Schematic.pdf">Schematic (PDF)</a></b> &nbsp;·&nbsp;
  <b><a href="jlcpcb/">JLCPCB files</a></b> &nbsp;·&nbsp;
  <b><a href="mechanical/FC_SoM_RevA.step">STEP model</a></b> &nbsp;·&nbsp;
  <b><a href="altium/">Altium project</a></b> &nbsp;·&nbsp;
  <b><a href="docs/ai-workflow/">AI-assisted design workflow</a></b>
</p>

<p align="center"><sub>Top row: photos, December 2026. The rest: rendered in Blender from this repo's STEP model and fabrication Gerbers. Not AI-generated.</sub></p>

## How AI was used

I set the requirements, architecture, parts and limits, and signed off every result. Claude (Anthropic) generated the pin map, helped plan every via and routing lane, and read the board file after each chunk, and I reviewed each step; a teammate also checked the pin map by hand before the order. I ran Altium and its DRC. The layout was planned for three weeks and took about four days (my estimate; design days with pauses between them): the speed came from that planning, not from "AI routing". Plan-versus-built pictures and the AI's mistakes are on the **[AI-assisted design workflow page](docs/ai-workflow/)**.

<p align="center"><img src="docs/ai-workflow/img/09-bga-fanout-plan.png" alt="BGA fanout plan for all 265 balls with the released drill hits overlaid" width="60%"></p>

## At a glance

| | |
|---|---|
| Revision | Rev A |
| Board | 55 × 40 mm, 8 layers, ENIG, black mask, white silkscreen |
| Processor | STM32H757XIH6, Cortex-M7 at 400 MHz, 2 MB flash |
| Firmware | ArduPilot (ChibiOS), by the team's firmware developers; not started |
| Sensors | 2 IMUs, 2 barometers, magnetometer |
| Storage | 32 KB FRAM (parameters), microSD (logs), 8 KB EEPROM (board ID) |
| Power | 5 V from the carrier or USB-C, eFuse with a 1.1 A limit |
| I/O | 16 PWM, 8 UARTs + USB, 4 I2C, 2 CAN, 5 ADC |
| Assembly | 151 parts (60 top, 91 bottom), 22 test pads |

## Hardware

### Processor
- STM32H757XIH6 (not the `A` suffix), TFBGA-265.
- Core supply from the internal SMPS in direct mode, so the maximum clock is 400 MHz.
- 25 MHz HSE crystal. The Cortex-M4 core is unused.

### Sensors

| Function | Part | Bus |
|---|---|---|
| IMU 1 | ST LSM6DSV32X | SPI1 |
| IMU 2 | TDK ICM-42688-P | SPI5 |
| Barometer 1 | Infineon DPS368 | SPI1 |
| Barometer 2 | TE MS5611 | SPI5 |
| Magnetometer | ST LIS2MDL (optional) | SPI1, CS on PJ2 |

Each SPI bus carries one IMU and one barometer, so a single bus failure leaves a complete IMU and barometer pair. The magnetometer also sits on SPI1; R30 (10k) pulls its CS high so it stays deselected until the MCU drives it.

### Storage
- Parameters: Infineon FM25V02A, 32 KB FRAM on SPI2.
- Logs: microSD (Hirose DM3), 4-bit SDMMC1.
- Board ID: ST M24C64 EEPROM on I2C4, 0x50, write-protected by default. ArduPilot has no driver for it.

### Power
- Two 5 V inputs, carrier (J4) and USB-C VBUS, through a TI TPS2116 priority mux. The carrier has priority.
- TI TPS259474A eFuse with a 1.1 A current limit. The carrier input is accepted from 4.19 V (rising, drops out at 3.81 V) up to 5.46 V.
- TI TLV62569 buck for the 3.3 V main rail, TI TPS7A20 LDO for a separate 3.3 V sensor rail.

### Interfaces

| Ref | Connector | Side | Function |
|---|---|---|---|
| J4 | Hirose DF17, 80-pin | Bottom | Carrier: power, PWM, serial, I2C, CAN, ADC, GPIO |
| J5 | Hirose DF17, 60-pin | Bottom | Payload: SPI6, UART, I2C, CAN2, GPIO, power |
| J2 | USB-C (USB 2.0 FS) | Top | MAVLink, DFU, power |
| J3 | 2 × 3, 1.27 mm header | Top | SWD (custom pinout) |
| J1 | microSD | Bottom | Logging |

Mounting: 4 × M3 holes (3.2 mm, non-plated) on a 48.4 × 33.4 mm pattern.

I/O available through J4 and J5:
- 16 PWM outputs on TIM4, TIM1, TIM8 and TIM5. CH1–4 support DShot; bidirectional DShot on CH1 and CH3.
- 8 UARTs plus USB: telemetry (with RTS/CTS), companion, GPS 1, GPS 2, ELRS/CRSF, ESC telemetry (RX only), payload, debug.
- 4 I2C buses: internal (EEPROM), GNSS, airspeed/power monitor, payload. Pull-ups are on the module.
- 2 CAN buses with TI TCAN3414 transceivers on the module. Termination is on the carrier.
- 5 ADC inputs with RC filters on the module. Voltage dividers are on the carrier.
- SBUS input, safety switch and LED, buzzer, arming output, 6 GPIO.

## Firmware

No firmware is written yet. Hardware notes for the ArduPilot port:

- `define SMPS_PWR` is required. A build without it misconfigures the core supply.
- Board ID `AP_HW_UBC_FCSOM` is a placeholder until allocated in `Tools/AP_Bootloader/board_types.txt`.
- Board forward is the top edge (J5 side), marked by the X arrow on the top silkscreen.
- IMU rotation from the datasheets and footprints: `ROTATION_ROLL_180_YAW_90` for both IMUs. Confirm with a motion test.
- The LSM6DSV32X must have I2C disabled (`IF_CFG`) before any other traffic on SPI1.

## Manufacturing (JLCPCB)

These files were exported on 30 Nov 2026 from the final board and checked against the PCB file. The BOM, the CPL and the PCB list the same 151 parts.

| File | Upload as |
|---|---|
| [`jlcpcb/FC_SoM_RevA_Gerbers.zip`](jlcpcb/FC_SoM_RevA_Gerbers.zip) | Gerber files (15 Gerber layers and 3 Excellon drill files) |
| [`jlcpcb/FC_SoM_RevA_BOM_JLCPCB.csv`](jlcpcb/FC_SoM_RevA_BOM_JLCPCB.csv) | BOM |
| [`jlcpcb/FC_SoM_RevA_CPL_JLCPCB.csv`](jlcpcb/FC_SoM_RevA_CPL_JLCPCB.csv) | CPL (pick and place) |

| Order setting | Value |
|---|---|
| Layers | 8 |
| Layer sequence | L1 `.GTL`, L2 `.G1`, L3 `.G2`, L4 `.G3`, L5 `.G4`, L6 `.G5`, L7 `.G6`, L8 `.GBL` (files are already in stack order) |
| Stack-up | Any JLCPCB 8-layer stack-up. No impedance control is needed (USB full speed only). The stack in the Altium file is not one JLCPCB builds. |
| Thickness | 1.6 mm (JLCPCB default) |
| Surface finish | ENIG |
| Via covering | Epoxy filled and capped. About 200 vias sit in pads; free on 6+ layer boards. |
| Mask / silkscreen | Black / white |
| Assembly | Standard PCBA, both sides. The board is under 70 × 70 mm, so JLCPCB adds 5 mm edge rails. |
| Inspection | X-ray for the BGA |

After uploading the BOM, 22 lines have no LCSC number: ICs, connectors, inductors, switches, R18 and R27. Their Comment column holds the exact manufacturer part number, so match them in JLCPCB's BOM tool. Then check every rotation in the placement preview, particularly U1, J1, J2, J4 and J5.

## Repository layout

```
FC_SoM_RevA_Schematic.pdf   Schematic (18 sheets) and PCB layer prints, 23 pages
jlcpcb/                     Gerber and drill zip, BOM, CPL: the JLCPCB upload set
mechanical/                 STEP model of the assembled board
altium/                     Altium Designer project: schematic sheets, PCB, ActiveBOM, OutJob
photos/                     Photos of the assembled Rev A boards
renders/                    Product renders (Blender, from the Altium STEP and Gerbers)
docs/ai-workflow/           How Claude was used for reviews, fanout planning, routing and schematic re-layout, with plan-versus-built pictures
```

## Status

Rev A, built by JLCPCB, arrived in December 2026 and is in bring-up. No measurements published yet. Altium DRC clean (0 violations, 30 Nov 2026). Manufacturing files exported 30 Nov 2026, after the magnetometer moved from I2C4 to SPI1. Renders made on 30 Nov 2026 from the same export.
