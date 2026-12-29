# 🪟 esphome-smart-blinds

![Controller board mounted below the stepper motor, with the green status LED lit](./images/mounted-controller.jpg)

A custom USB-C powered controller that motorises a chain-driven roller blind, running [ESPHome](https://esphome.io) and controlled from Home Assistant.

The board has an ESP32-S3, a TMC2209 stepper driver and a CH224A USB-PD chip, so one USB-C charger powers everything. A NEMA 17 motor turns a 3D printed gear that pulls the blind's existing chain.

This repo has the ESPHome config, the KiCad project, the production files and the printable parts.

### 🎬 Watch the build

[![Watch the build video on YouTube](./images/video-thumbnail.jpg)](https://www.youtube.com/watch?v=3yNz7yBt0UM)

---

## ✨ Features

- Shows up in Home Assistant as a normal blind, with open, close, stop and position.
- Top and bottom stops are set from Home Assistant and saved on the device.
- Position is restored after a reboot or power cut.
- Quiet StealthChop operation over UART.
- StallGuard stops the motor if the blind jams.
- Driver faults (overtemperature, shorts, open load, low supply) are reported to Home Assistant.
- Status LEDs: green while moving, red on a fault.
- Requests 20 V over USB-PD and won't move the motor below 8 V.
- The button on the board toggles the blind without Home Assistant.
- Fault simulation, for testing alerts and automations without breaking anything.

---

## 🛒 Pre-order a Board

Don't want to have the board made yourself? You can pre-order the board from the [KeenOnTech shop](https://keenontech.myshopify.com/):

| Version | Price | What you get |
| --- | --- | --- |
| Assembled | €59 | 1 × fully soldered board |
| Bare PCB | €15 | 1 × unpopulated board, you supply and solder the parts |

These are pre-orders, so nothing is in stock yet. Boards are expected to ship by the end of March 2027, and you pay in full when you order. You can cancel for a full refund at any time before your board ships.

Shipping is extra and available to Ireland and the EU. The motor, charger, cables and 3D printed parts are not included.

---

## 📦 Installation

1. Copy `smart-blinds.yaml` into your ESPHome config folder.
2. Add the values from `secrets.example.yaml` to your `secrets.yaml`.
3. Connect the board over USB-C and flash it:

```bash
esphome run smart-blinds.yaml
```

If the board isn't detected, hold `SW2` (boot), tap `SW1` (reset), then release `SW2`. Once it's on your Wi-Fi, updates work over the air.

The config needs ESPHome `2026.11.0` or newer. The TMC2209 support comes from [slimcdk/esphome-custom-components](https://github.com/slimcdk/esphome-custom-components), which ESPHome downloads for you.

---

## ⚡ First Run

1. Press **JOG UP** and then **JOG STOP** when the blind is fully open.
2. Press **Set TOP stop here**.
3. Press **JOG DOWN** and then **JOG STOP** when it's fully closed.
4. Press **Set BOTTOM stop here**.

Jogging ignores the saved stops, so keep a finger on **JOG STOP**.

The position is a count of motor steps and nothing measures the blind itself. If it drifts, jog to one end and press the matching **Re-sync** button.

---

## ⚙️ Configuration Options

Set in the `substitutions` block of `smart-blinds.yaml`:

| Option | Default | Description |
| --- | --- | --- |
| `name` | `smart-blinds` | Device name |
| `friendly_name` | `Smart Blinds` | Name shown in Home Assistant |
| `run_current` | `1150mA` | Motor current, keep it within your motor's rating |
| `ch224_addr` | `0x22` | CH224A I²C address (`0x22` or `0x23`) |
| `motor_min_volts` | `8.0` | Minimum supply voltage before the motor will move |
| `stall_ignore_ms` | `1000` | Time to ignore stalls after a move starts |
| `red_flash_ms` | `300` | Red LED flash cycle |

These can be changed from Home Assistant:

| Entity | Default | Description |
| --- | --- | --- |
| Top stop (open) | `4780` | Fully open position in steps |
| Bottom stop (closed) | `0` | Fully closed position in steps |
| StallGuard threshold | `10` | Higher is more sensitive |
| Green flash period | `1500 ms` | Green LED flash cycle while moving |
| LED flashing | On | Turn off to keep both LEDs dark |
| PD voltage request | `20 V` | Voltage requested from the charger |

### Tuning StallGuard

Watch **StallGuard result** during a normal lift and note the lowest value. A stall triggers when the result drops below twice the threshold, so pick a threshold well under half of that number. Mine reads between 46 and 130, and a threshold of 10 works well.

---

## 🔧 Hardware

![Assembled rev 0.2 controller board](./images/controller-pcb.jpg)

| Part | Used for |
| --- | --- |
| ESP32-S3-WROOM-1-N8 | Wi-Fi and control |
| TMC2209-LA-T | Stepper driver |
| CH224A | USB-PD, requests 20 V |
| AP63203 | 3.3 V supply |
| NEMA 17 stepper | Turns the chain gear |

See [BUILD.md](./BUILD.md) for ordering the board, wiring, printed parts and troubleshooting.

| Folder | Contents |
| --- | --- |
| [`hardware/kicad`](./hardware/kicad) | KiCad 10 project |
| [`hardware/production`](./hardware/production) | Gerbers, BOM and placement files |
| [`hardware/schematic-rev0.2.pdf`](./hardware/schematic-rev0.2.pdf) | Schematic |
| [`models`](./models) | 3D printable parts |

---

## 🙏 Credits

- [Minimalistic Motorized Roller Blinds](https://makerworld.com/en/models/213425-minimalistic-motorized-roller-blinds-nema-17-stepp#profileId-356543) by Lush, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The printed parts in [`models`](./models) are a modified version of this design.
- [esphome-custom-components](https://github.com/slimcdk/esphome-custom-components) by slimcdk for the TMC2209 component.

---

## 📄 License

Copyright (c) 2026 Cian Gallagher

Licensed under [CC BY-NC-SA 4.0](./LICENSE). You can use, share and adapt this project for non-commercial purposes, as long as you give credit and share your changes under the same license.
