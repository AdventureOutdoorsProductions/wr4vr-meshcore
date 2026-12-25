# Handheld prototypes: shopping list

| | |
|---|---|
| Status | Draft v0.1. The [Handheld family](../network/node-families.md#c1-handheld) is itself a draft; the club has not decided it. |
| Last reviewed | 2026-12-24 |
| Applies to | Prototypes of the C1 Handheld DIY kit: RAK4631, GPS, screen, battery, whip antenna |
| Firmware checked | `companion-v1.19.0` source (released 2026-12-03) |
| Costs checked | 2026-12-24, on the seller pages linked below, before shipping and tax. Check price and stock again on the day you order. |

## Purpose

The electronics for one handheld, and what to order for two. Nothing here has been built yet. The aim is to get two working on the bench, then choose a case.

![Block diagram of the handheld](../../diagrams/builds/c1-handheld-prototype.svg)

## Shopping list

| Ref | Part | Make / model | Per handheld | For two | Unit cost | Where | Notes |
|---|---|---|---|---|---|---|---|
| H1 | Board kit with screen | RAK **WisBlock Meshtastic Starter Kit**: base **RAK19007**, RAK4631 core, **RAK1921 OLED, "OLED Soldered"**, **900 MHz** | 1 | 2 | $30.99 | [RAK store](https://store.rakwireless.com/products/wisblock-meshtastic-starter-kit) | Includes a Bluetooth antenna, a small LoRa antenna and a USB cable. Ships with Meshtastic; you flash MeshCore. |
| H2 | GPS module | RAK **RAK12501** (Quectel L76K) | 1 | 2 | $8.90 | [RAK store](https://store.rakwireless.com/products/wisblock-rak12501-gnss-module) | GPS antenna included. Goes in slot A. |
| H3 | Antenna pigtail | RAK MHF to SMA cable: **MHF-1 to SMA female, 100 mm** | 1 | 2 | $5.00 | [RAK store](https://store.rakwireless.com/products/mhf-to-sma-connector) | The same page sells RP-SMA and MHF-4 versions. Don't pick those. |
| H4 | Whip antenna | Rokland **MESHTAC 2.5 dBi**, **915 MHz**, SMA male, 7.8 in | 1 | 2 | $11.97 | [Rokland](https://store.rokland.com/products/2-5-dbi-sma-male-915-mhz-soft-flexible-whip-antenna-for-t-beam-t-echo-other-lora) | Pick 915, not 868. |
| H5 | Battery | EEMB **LP103454**, 3.7 V 2,000 mAh LiPo, protected, JST PH 2.0, RAK polarity | 1 | 2 | $16.95 | [ameriDroid](https://ameridroid.com/products/eemb-3-7v-2000mah-lipo-battery-lp103454-jst-ph-20-rak-wismesh-compatible) | About 10.3 x 34.5 x 56 mm. Check polarity before plugging in. |

| | Total |
|---|---|
| **One handheld** | **$73.81** |
| **Two handhelds** | **$147.62** |

That is inside the draft cost target of $60 to $120, before the case, switch and button.

**Why not RAK's kit with GPS already in it?** The same kit with screen and GPS is $47.99. Buying the GPS separately comes to $39.89. The bundle's only extra is a motion sensor that this build doesn't use.

**US seller for H1 and H2:** Rokland lists the plain kit at [$34.97](https://store.rokland.com/products/rak-wireless-wisblock-meshtastic-starter-kit?currency=USD), the GPS at [$13.97](https://store.rokland.com/products/rak-wireless-l76k-rak12501-compact-gnss-module-with-uart-ideal-for-low-power-tracking) and the screen at [$8.97](https://store.rokland.com/collections/vendors/products/rak-wireless-wisblock-oled-display-rak1921-pid-110004). That adds about $18 per handheld and you may have to solder the screen. Its page doesn't say which base board is in the kit, so ask first.

## Choices the draft leaves open

| Choice | Used here | Why |
|---|---|---|
| Antenna connector | Regular **SMA** | RAK's own page says its kit antenna connects through an **RP-SMA** pigtail. RP-SMA screws onto SMA but the center doesn't connect, so H3 replaces it. |
| Screen | Yes | It costs $1 more in the kit and shows the Bluetooth pairing code. |
| Battery | 2,000 mAh flat LiPo with the RAK plug | Meets the draft's "about 2,000 mAh or more". Cells with a JST SH 1.25 plug (the Heltec V4 kind) don't fit the RAK base. |
| Case | Not chosen | Published cases found so far don't match this exact mix of screen, GPS and flat battery. [Batpack](https://www.printables.com/model/1006075-batpack-case-for-rak-19007-meshtastic-kit) takes the screen and GPS but an 18650 cell. [PocketMesh R2](https://www.printables.com/model/712598-pocketmesh-r2-case-for-meshtastic-rak19007) takes GPS and a flat cell up to size 103450, which is shorter than H5, and its license bars changed versions. A case designed around the measured parts is the likely answer. |

## Bench checks

| # | Check | Expect | Why it matters |
|---|---|---|---|
| 1 | Battery plug against the **+** mark on the base, before first connection | Red lands on + | The seller warns that RAK bases have no reverse-polarity protection |
| 2 | GPS in slot A, outdoors, with MeshCore Companion (Bluetooth) firmware | A position in the app | The firmware source has a driver for serial modules like the RAK12501. Not yet proven on our bench. |
| 3 | Battery current with GPS on, then off | TBD — verify | See below |
| 4 | Screen lights up and shows a `Pin:` number | A new number at each start | Used for phone pairing |

**GPS may drain the battery even when switched off.** In the `companion-v1.19.0` RAK4631 build, turning GPS off stops the firmware listening to a RAK12501 but doesn't cut its power. Only one repeater build has the power switching option. RAK lists 18 mA for the module while tracking, so by calculation the GPS alone would empty 2,000 mAh in about 4.5 days. Check 3 decides whether the RAK12501 stays the club's GPS standard for handhelds.

**Button.** The firmware reads a screen button on `AIN1` (header J11) and turns on the chip's own pull-up (`variants/rak4631/RAK4631Board.cpp`), so a plain push button from `AIN1` to ground should work with no extra resistor. TBD — verify on the bench.

## Safety

- **Connect the LoRa antenna before any power, every time.** USB and battery both count as power.
- Never plug in a battery until its polarity is checked. Don't charge a loose cell unattended, and retire a swollen or dented one.
- The firmware's default is 22 dBm. The club's proposed value for 22 dBm boards is **21** ([power limits](../repeater/backbone-standard.md#power-limits-fcc-part-15)).
