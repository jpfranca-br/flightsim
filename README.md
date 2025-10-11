# flightsim
Flightsim using Mobiflight

<img width="1290" height="711" alt="overview" src="https://github.com/user-attachments/assets/314e3ddd-1841-486c-b5c4-a63c9e52a0b0" />

I started with

* [Saitek Yoke + Throttle](https://www.saitek.com/uk/prod-bak/yoke.html)
* [Saitek Rudder](https://www.saitek.com/uk/prod-bak/pedals.html) - original Saitek

And then decided to create the other instruments. I used:

## Main / Control

* Fantastic Software by [Mobliflight](https://www.mobiflight.com/) to control it all and interface with FS2020.
* 3d printed frame attached to the Saitek Yoke - Split into 4 parts for printing - [Left Front](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.5tuqt), [Left Back](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.pONZa), [Right Front](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.Qy23x), [Right Back](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.MNprz)
check all files at [Printables](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke)
* 1 x [Arduino Mega 2560 Pro Mini](https://pt.aliexpress.com/item/1005006400071265.html)
* 1 x [Prototyping Board](https://shop.mobiflight.com/product/prototyping-board-v2) as the main module
* 1 x [Multiplexer Breakout Board](https://shop.mobiflight.com/product/multiplexer-breakout-board) to connect all 10 autopilot buttons (and future needs)
* 2 x [CD74HC4067 Multiplexer IC](https://shop.mobiflight.com/product/multiplexer) soldered into multiplexer board
* 1 x [2A 5V power supply](https://www.mercadolivre.com.br/fonte-de-alimentacao-5v-2a-bivolt-110220v-estabilizada-p4/up/MLBU3122054525?pdp_filters=item_id:MLB4032393781) connected to the prototyping board (since the LED displays would draw too much current from the USB port)
* 1 x [P4 connector for power supply](https://produto.mercadolivre.com.br/MLB-5138088656)
* Lots x [JST XH female-female cables - reverse side, 20 cm, needs 2p and 3p mainly but also 4p 5p 6p](https://pt.aliexpress.com/item/1005004809377415.html) . Sometimes we have to join 2 of them to form a longer one. I`m not good at crimping.
* Lots x [JST XH connector - see cables comment](https://pt.aliexpress.com/item/1005007080333485.html)
* Lots x [M3 x 10 allen and/or philips screws and nuts to fix the frontplates to the frame](https://www.mercadolivre.com.br/kit-parafuso-allen-cilind-c-porca-inox-304-m3-x-10-100/p/MLB40117022)
* Lots x [M3 insert on the frame holes](https://produto.mercadolivre.com.br/MLB-3320898843-kit-50-inserto-metalico-de-rosca-m3-impressoes-3d-_JM)


* 2 x [Dual Encoder Bundle](https://shop.mobiflight.com/product/dual-encoder-bundle) (1 for autopilot altitude and 2 for radios frequency control) *
* 2 x [Single Encoder Bundle](https://shop.mobiflight.com/product/single-encoder-bundle) (1 for heading and 1 for crs1 / crs2) *
* 2 x [Square NO Push Buttons (no latch)](https://www.eletroaquila.com.br/chave-push-button-na-quadrada-pbs12b-preta-57-17-018pt) (10 for autopilot and 2 for radio)
* 3 x [12 position rotary selector switch](https://www.mercadolivre.com.br/chave-seletora-rotativa-12-posicoes-1-polo-de-alta-qualidade/up/MLBU598412146) (2 for radios, locking at 7 positions and 1 for magnetos, locking at 4 positions) **

* 4 x [8 digit 7 segment LED display modules](https://pt.aliexpress.com/item/1005006236280225.html) (2 for autopilot and 4 for radio)

## Autopilot

<img width="1177" height="797" alt="right - top - autopilot" src="https://github.com/user-attachments/assets/eb88b988-aecc-4cb9-89b4-76335c598d93" />

### Electronics
* 10 x [Square NO Push Buttons (no latch)](https://www.eletroaquila.com.br/chave-push-button-na-quadrada-pbs12b-preta-57-17-018pt)
* 1 x [Dual Encoder Bundle](https://shop.mobiflight.com/product/dual-encoder-bundle)
* 2 x [8 digit 7 segment LED display modules](https://pt.aliexpress.com/item/1005006236280225.html)

### 3d Printed

* 1 x [Faceplate for autopilot](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.kJzM7)

## Flaps

<img width="1112" height="630" alt="right - bottom - flaps" src="https://github.com/user-attachments/assets/f1d162eb-d78a-4884-9ae8-628905564304" />

### Electronics

* 1 x 10k pot (short axis) for the flap axis
* 1 x [100nF capacitor](https://www.eletroaquila.com.br/capacitor-ceramico-disco-100kpfx50v-100-000pf-100nf-100nanofarads-0-1uf-104) between signal and ground as high band filter
* 1 x [SG90 180degrees servo](https://pt.aliexpress.com/item/1005010024696894.html) for flap indicator

### 3d Printed

* 1 x [Faceplate for flap](https://www.printables.com/model/1441278-flight-simulator-stack-for-saitek-yoke/files#preview.file.DedG8)
* 1 x [Flap casing mounted behind the faceplate](https://www.printables.com/model/506564-cessna-172-flaps-panel) (designed by CaptainBobSim, follow his [Youtube channel](https://www.youtube.com/@CaptainBobSim)!)

## Misc


<img width="1101" height="715" alt="painel 2" src="https://github.com/user-attachments/assets/ccdf090a-9e5c-444e-818d-5aced6938e39" />
<img width="851" height="492" alt="left - bottom - magnetos hdg crs2 crs2" src="https://github.com/user-attachments/assets/3db58682-37e5-4f03-a6f8-d8ea41f237ac" />

* in fact i bought only the board and soldered decoder, JST XH 2.54mm headers and 3d printed the knobs
** instead of using lots of digital pins for the outputs of the selector, i put 1kohm resistors between their contacts, transforming it in a potentiometer with fixed values and then using only 1 analog pin for each)

