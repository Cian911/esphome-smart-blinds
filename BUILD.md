# Build Guide

## What you need

- The controller board (below)
- A NEMA 17 stepper motor with a 4-pin JST XH lead
- A USB-C PD charger that supports 20 V
- The printed parts from `models/`

## Ordering the board

Everything is in `hardware/production`:

| File | Use |
| --- | --- |
| `gerbers-rev0.2.zip` | PCB fabrication |
| `bom-rev0.2.csv` | Parts list, with LCSC numbers |
| `cpl-rev0.2.csv` | Component placement |

Check these before you order:

- **U1 must be a CH224A.** The older CH224K has the same footprint but will be destroyed on this board.
- C1, C3, C4, C12, C14 and C15 sit on the 20 V rail and C2 sits on the CH224A supply. Don't swap them for parts rated below 35 V.
- R9 and R10 are 0.10 Ω, 1 W. If you change them, change `rsense` in the config too.

## Printed parts

![Exploded view of the chain gear, motor mount and controller cover](./images/printed-parts.jpg)

| File | Part |
| --- | --- |
| `motor-mount.3mf` | Motor and controller mount |
| `pcb-cover.3mf` | Controller cover |
| `chain-gear-10-pocket.3mf` | Chain gear, 10 pockets at 5.69 mm pitch |
| `smart-blinds-bambu-p1s.3mf` | All three parts as a Bambu Studio project |

These are modified from [Minimalistic Motorized Roller Blinds](https://makerworld.com/en/models/213425-minimalistic-motorized-roller-blinds-nema-17-stepp#profileId-356543) by Lush.

Chain sizes vary, so measure the spacing between the beads on yours before printing the gear.

### Bambu Studio project

`smart-blinds-bambu-p1s.3mf` is set up and sliced for a P1S with a 0.4 mm nozzle and a textured PEI plate. For another printer, change it in Bambu Studio and slice again.

| Plate | Parts | Filament | Time | Weight |
| --- | --- | --- | --- | --- |
| 1 | Motor mount, chain gear | PETG HF | 2 h 16 min | 58 g |
| 2 | Controller cover | Translucent PETG | 46 min | 15 g |

It uses 0.20 mm layers, 4 walls and 25% gyroid infill, with the gear at 100%. Only the mount has supports. Clear them out of the gear slot before fitting the gear.

## Wiring

![Controller with the cover off, showing the motor, printed mount and board](./images/inside-labelled.jpg)

The motor plugs into J2. One coil goes to pins 1 and 2, the other to pins 3 and 4. To find a coil pair, check for a few ohms between two of the wires with a multimeter.

Never plug or unplug the motor while the board is powered, as it can kill the driver.

## Pinout

| GPIO | Function |
| --- | --- |
| 0 | BOOT button (SW2) |
| 1 | Supply voltage sense, 1:11 divider |
| 4 | TMC2209 INDEX |
| 5 | TMC2209 UART RX |
| 6 | TMC2209 DIAG |
| 7 / 15 | TMC2209 STEP / DIR, held low |
| 8 | CH224A CFG1, leave unconfigured |
| 9 / 10 | CH224A SCL / SDA |
| 11 | USB-PD power good, active low |
| 14 | Green LED (D2) |
| 16 | TMC2209 UART TX, through R5 |
| 17 | TMC2209 ENN |
| 19 / 20 | USB D- / D+ |
| 21 | Red LED (D1) |

GPIO8 shares a pin with R12, which selects 20 V at power-up. Driving it from the ESP32 changes the requested voltage.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Motor won't move, "supply is 5.0 V" | The charger doesn't support 20 V PD, or the cable is plugged into a normal USB port |
| "UART READ FAILED" in Driver status | R5, and the soldering on U4 |
| Motor buzzes but doesn't turn | Coil pairs on J2 |
| False stalls | Lower the StallGuard threshold, or raise `stall_ignore_ms` |
| Blind stops short or runs too far | Jog to one end and use the Re-sync button |
| 3.3 V rail is close to 0 V | Solder bridge under L1 |
| ESPHome build runs out of memory | Keep `compile_process_limit: 1` |
