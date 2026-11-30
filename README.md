# Flightsim Control Stack

Custom-built flight simulator stack powered by Mobiflight, designed to augment commercial Saitek hardware with bespoke radio, autopilot, flap, and magneto panels.

<img width="1290" height="711" alt="overview" src="https://github.com/user-attachments/assets/314e3ddd-1841-486c-b5c4-a63c9e52a0b0" />
<img src="https://github.com/user-attachments/assets/1b3b4ec2-23fa-42b7-a414-5470120be660" />
<img src="https://github.com/user-attachments/assets/d884cafe-818c-4bee-b898-5516c0b36a82" />

## TL;DR

- **What it is:** a home-built cockpit stack for Microsoft Flight Simulator 2020 (radios, autopilot, flaps, magnetos/heading/CRS) that mounts on a Saitek yoke. It uses 3D-printed panels, an Arduino Mega and [Mobiflight](https://www.mobiflight.com/).
- **Print:** the frame and faceplates from [Printables](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke).
- **Buy and wire:** the parts listed in [Hardware & Materials](#hardware--materials), all wired to an Arduino Mega 2560 Pro Mini through the Mobiflight boards. Use a separate 5 V 2 A supply, because USB alone can't power the displays.
- **Configure:** flash the Mobiflight firmware onto the Mega and map the controls in Mobiflight. This repo's Mobiflight files are `simulador principal.mcc` and `ProtoBoard-v2.mfmc`.

## Table of Contents

1. [Overview](#overview)
2. [Hardware & Materials](#hardware--materials)
   1. [Core Components](#core-components)
   2. [Radio Stack (Top Left)](#radio-stack-top-left)
   3. [Autopilot (Top Right)](#autopilot-top-right)
   4. [Flaps Panel (Bottom Right)](#flaps-panel-bottom-right)
   5. [Magnetos, Heading, CRS1/CRS2 (Bottom Left)](#magnetos-heading-crs1crs2-bottom-left)
3. [Assembly Notes](#assembly-notes)
4. [Mobiflight Configuration](#mobiflight-configuration)
5. [Contributing](#contributing)
6. [License](#license)

## Overview

The project started with commercial controls:

- [Saitek Yoke + Throttle](https://www.saitek.com/uk/prod-bak/yoke.html)
- [Saitek Rudder](https://www.saitek.com/uk/prod-bak/pedals.html) — original Saitek hardware

To expand the experience, the remainder of the cockpit stack was custom built using 3D-printed parts, off-the-shelf electronics, and Mobiflight to interface with Microsoft Flight Simulator 2020 (FS2020).

### Highlights

- Modular 3D-printed frame that attaches to the Saitek yoke.
- Multiple radio frequencies, autopilot functions, and flap controls with tactile feedback.
- Cost-effective wiring strategy using multiplexers to maximize Arduino Mega inputs/outputs.

## Hardware & Materials

### Core Components

- [Mobiflight](https://www.mobiflight.com/) software to control the entire stack and interface with FS2020.
- 3D-printed frame (split into four printable parts) mounted to the Saitek yoke: [Left Front](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.5tuqt), [Left Back](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.pONZa), [Right Front](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.Qy23x), [Right Back](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.MNprz). Browse the full set on [Printables](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke).
- 1 × [Arduino Mega 2560 Pro Mini](https://pt.aliexpress.com/item/1005006400071265.html)
- 1 × [Prototyping Board](https://shop.mobiflight.com/product/prototyping-board-v2) as the main module
- 1 × [Multiplexer Breakout Board](https://shop.mobiflight.com/product/multiplexer-breakout-board) to connect all ten autopilot buttons (and future expansion)
- 2 × [CD74HC4067 Multiplexer ICs](https://shop.mobiflight.com/product/multiplexer) soldered into the multiplexer board
- 1 × [2A 5V power supply](https://www.mercadolivre.com.br/fonte-de-alimentacao-5v-2a-bivolt-110220v-estabilizada-p4/up/MLBU3122054525?pdp_filters=item_id:MLB4032393781) powering the prototyping board (USB alone cannot drive the LED displays)
- 1 × [P4 connector for the power supply](https://produto.mercadolivre.com.br/MLB-5138088656)
- Numerous [JST XH female–female cables (20 cm)](https://pt.aliexpress.com/item/1005004809377415.html) — mainly 2-pin and 3-pin, but 4–6 pin variants are useful. Combine cables when longer runs are needed.
- Matching [JST XH connectors](https://pt.aliexpress.com/item/1005007080333485.html)
- Plenty of [M3 × 10 mm screws and nuts](https://www.mercadolivre.com.br/kit-parafuso-allen-cilind-c-porca-inox-304-m3-x-10-100/p/MLB40117022) to fasten the front plates
- [M3 threaded inserts](https://produto.mercadolivre.com.br/MLB-3320898843-kit-50-inserto-metalico-de-rosca-m3-impressoes-3d-_JM) installed in the frame for durable mounting points

### Radio Stack (Top Left)

Dual radio inspired by the [Saitek Radio Panel](https://www.saitek.com/uk/prod-bak/radio.html).

<img width="1101" height="715" alt="Radio panel" src="https://github.com/user-attachments/assets/ccdf090a-9e5c-444e-818d-5aced6938e39" />

**Electronics**

- 4 × [Eight-digit, seven-segment LED display modules](https://pt.aliexpress.com/item/1005006236280225.html)
- 2 × [Dual Encoder Bundles](https://shop.mobiflight.com/product/dual-encoder-bundle)
- 2 × [Square normally-open push buttons (momentary)](https://www.eletroaquila.com.br/chave-push-button-na-quadrada-pbs12b-preta-57-17-018pt)
- 2 × [12-position rotary selector switches](https://www.mercadolivre.com.br/chave-seletora-rotativa-12-posicoes-1-polo-de-alta-qualidade/up/MLBU598412146) (locked at seven positions)
- 12 × 1 kΩ 1/8 W resistors — bridging selector contacts to emulate discrete potentiometer steps and read with a single Arduino analog pin

**3D-Printed Parts**

- [Radio faceplate](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke#preview.file.mQWj5)

### Autopilot (Top Right)

<img width="1177" height="797" alt="Autopilot panel" src="https://github.com/user-attachments/assets/eb88b988-aecc-4cb9-89b4-76335c598d93" />

**Electronics**

- 10 × [Square normally-open push buttons (momentary)](https://www.eletroaquila.com.br/chave-push-button-na-quadrada-pbs12b-preta-57-17-018pt)
- 1 × [Dual Encoder Bundle](https://shop.mobiflight.com/product/dual-encoder-bundle)
- 2 × [Eight-digit, seven-segment LED display modules](https://pt.aliexpress.com/item/1005006236280225.html)

**3D-Printed Parts**

- [Autopilot faceplate](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.kJzM7)

### Flaps Panel (Bottom Right)

<img width="1112" height="630" alt="Flaps panel" src="https://github.com/user-attachments/assets/f1d162eb-d78a-4884-9ae8-628905564304" />

**Electronics**

- 1 × 10 kΩ potentiometer (short shaft) for flap axis input
- 1 × [100 nF capacitor](https://www.eletroaquila.com.br/capacitor-ceramico-disco-100kpfx50v-100-000pf-100nf-100nanofarads-0-1uf-104) between signal and ground to filter noise
- 1 × [SG90 180° servo](https://pt.aliexpress.com/item/1005010024696894.html) for the flap position indicator

**3D-Printed Parts**

- [Flap faceplate](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.DedG8)
- [Flap casing mounted behind the faceplate](https://www.printables.com/model/506564-cessna-172-flaps-panel) — designed by CaptainBobSim (check out his [YouTube channel](https://www.youtube.com/@CaptainBobSim))

### Magnetos, Heading, CRS1/CRS2 (Bottom Left)

<img width="851" height="492" alt="Magnetos, heading, and CRS panel" src="https://github.com/user-attachments/assets/3db58682-37e5-4f03-a6f8-d8ea41f237ac" />

**Electronics**

- 2 × [Single Encoder Bundles](https://shop.mobiflight.com/product/single-encoder-bundle) (one each for heading and CRS1/CRS2)
- 1 × Round normally-open push button (momentary)
- 1 × [12-position rotary selector switch](https://www.mercadolivre.com.br/chave-seletora-rotativa-12-posicoes-1-polo-de-alta-qualidade/up/MLBU598412146) locked at four positions
- 3 × 1 kΩ 1/8 W resistors — bridging selector contacts for analog readings via Mobiflight

**3D-Printed Parts**

- [Magnetos faceplate](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke#preview.file.sCE0v)

## Assembly Notes

- Install threaded inserts in the 3D-printed frame before mounting electronics to avoid heat damage.
- Use JST connectors to keep wiring modular; label each cable to simplify troubleshooting.
- When using multiplexers, group related controls on the same board so firmware mapping is easier to maintain.
- Secure LED display modules with standoffs to provide clearance for cabling and airflow.

## Mobiflight Configuration

Mobiflight handles the interface between the Arduino Mega and FS2020. Recommended steps:

1. Flash the Mobiflight firmware onto the Mega 2560 Pro Mini.
2. Map each control (encoders, buttons, potentiometers, servo) to the corresponding FS2020 event or variable.
3. Use the multiplexer breakout board to consolidate inputs; document pin assignments in Mobiflight for future updates.
4. Configure power limits within Mobiflight to prevent brownouts when all displays and servos are active.

## Contributing

Contributions, improvements, and additional panel designs are welcome! Feel free to open an issue or submit a pull request with refinements.

## License

This project is distributed for personal, non-commercial use. Please check individual component licenses (e.g., 3D models) before redistribution.
