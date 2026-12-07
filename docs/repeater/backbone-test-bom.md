# Backbone test builds: shopping list

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-07 |
| Applies to | The two DIY repeaters for the [side-by-side test](backbone-standard.md#side-by-side-test-proposed) |
| Costs checked | 2026-12-07, on the seller pages linked below. Prices change; check again on the day you order. |

## Purpose

Parts to build two solar repeaters from components, so the club can compare them at the same site:

- **Build A, standard 22 dBm:** RAK4631 WisBlock. This is the club's DIY version of a plain 22 dBm board.
- **Build B, High Power:** RAK WisMesh High Power Booster kit (RAK3401 + RAK13302), run at `set tx 13` (about 21 dBm). See [why](backbone-standard.md#power-limits-fcc-part-15).

Both boards are in the official MeshCore flasher with Repeater firmware. Enclosures are 3D printed (or bought), so they aren't priced here.

## Build A: RAK4631 (22 dBm)

| Ref | Part | Make / model | Qty | Est. cost | Where | Notes |
|---|---|---|---|---|---|---|
| A1 | Board kit | RAK **WisBlock Meshtastic Starter Kit**, RAK10722: base **RAK19007**, core **RAK4631**, **900 MHz (US915)**, no add-on modules | 1 | $29.99 | [RAK store](https://store.rakwireless.com/products/wisblock-meshtastic-starter-kit) (also [Rokland](https://store.rokland.com/products/rak-wireless-wisblock-meshtastic-starter-kit?currency=USD), $34.97) | Ships with Meshtastic; you flash MeshCore. Pick the RAK19007 base, 900 MHz, no OLED. Includes USB-C cable, IPEX-to-SMA cable and a small antenna for the bench. |
| A2 | Battery holder | 1 x 18650 holder with JST PH 2.0 lead | 1 | $9.97 | [Rokland](https://store.rokland.com/collections/all/products/batter-holder-for-18650-with-jst-ph-2-0-connector) | Was sold out on 2026-12-07. **Check polarity before plugging in** (red = +). Battery limit on the RAK19007: 4.3 V max. |
| A3 | Battery cell | 18650 Li-ion, name brand, protected or from a trusted seller (for example Samsung 35E or Molicel P28A) | 1 | about $6 (verify) | A trusted battery seller | Avoid cheap no-name cells. |
| A4 | Solar panel | RAK solar panel, 5 V, 380 mA (about 1.9 W), 140 x 90 mm, JST ZHR-2 1.5 mm plug, SKU 920433 | 1 | $14.97 | [Rokland](https://store.rokland.com/collections/price-0-50/products/rakwireless-solar-panel-with-jst-1-5-connector-large-5-5-x-3-5-inch-sku-920433) | Plugs straight into the RAK19007 solar port. TBD — verify: its open-circuit voltage is listed as 6.1 V, but the RAK19007 datasheet says the solar input must not exceed 5.5 V. Check with RAK before relying on it. |
| A5 | Antenna pigtail | IPEX (U.FL) to **N-female bulkhead**, 8 in | 1 | $6.27 | [Rokland](https://store.rokland.com/collections/all/products/uflipex-ipx-mini-pci-to-n-female-bulkhead-pigtail-cable-extension-rg178) | Goes through the enclosure wall. Has an O-ring. |

## Build B: RAK High Power Booster kit

| Ref | Part | Make / model | Qty | Est. cost | Where | Notes |
|---|---|---|---|---|---|---|
| B1 | Board kit | RAK **WisMesh High Power Booster Starter Kit** (RAK10724): RAK19007 + RAK3401 + RAK13302. Variant: **External 5V Powered / 900 MHz** | 1 | $39.00 | [RAK store](https://store.rakwireless.com/products/meshtastic-1w-lora-booster-kit-rak3401) (Rokland SKU 116257, $49.97, was sold out) | The power option **can't be changed** after purchase. Includes the 5 V supply cable, IPEX-to-SMA cable and SMA antenna. MeshCore's default for this board is 1 W: set `set tx 13` before it goes on the air. |
| B2 | Solar charger, 5 V out | Waveshare **Solar Power Manager (C)**: MPPT, 6 to 24 V solar in, holds 3 x 18650, regulated **5 V / 3 A** out | 1 | about $20 (verify) | [Waveshare](https://www.waveshare.com/solar-power-manager-c.htm) | Feeds the kit's external 5 V input. Use its **screw-terminal** 5 V output, not the fast-charge USB ports. Keeps charging off the RAK board, which avoids the TX drop one user saw. |
| B3 | Battery cells | 18650 Li-ion, high-drain, name brand, all the **same model and charge** | 3 | about $18 (verify) | A trusted battery seller | The amplifier draws about 410 mA at 5 V when sending at `set tx 13`. |
| B4 | Solar panel | 12 V nominal, **10 W** panel (open-circuit voltage under 24 V) | 1 | about $25 (verify) | Any solar seller | Set B2's MPPT switch to 18 V. Don't use a panel over 24 V open-circuit. |
| B5 | Antenna pigtail | IPEX (U.FL) to N-female bulkhead, 8 in | 1 | $6.27 | [Rokland](https://store.rokland.com/collections/all/products/uflipex-ipx-mini-pci-to-n-female-bulkhead-pigtail-cable-extension-rg178) | Same as A5. |

TBD — verify on the bench: whether the RAK19007 base also needs its own LiPo when the kit runs from external 5 V. RAK's pages don't agree on this.

## Shared: antennas and outdoor parts

| Ref | Part | Make / model | Qty | Est. cost | Where | Notes |
|---|---|---|---|---|---|---|
| S1 | Antenna | Rokland **5.8 dBi** 915 MHz omni, white fiberglass, about 31 in, **N-male**, U-bolts and bracket included | 2 | $44.97 each | [Rokland](https://store.rokland.com/collections/all-active-products/products/5-8-dbi-n-male-omni-outdoor-915-mhz-antenna-large-profile-32-height-for-helium-rak-miner-2-nebra-indoor-bobcat) | One per build, the same model as the hilltop P1 antenna, so all three test alike. Under the 6 dBi limit. |
| S2 | Jumper, antenna to box | N-male to N-male, low-loss (LMR-240 or better), about 3 ft | 2 | about $20 each (verify) | Rokland or a coax seller | Lets the antenna sit on the mast above the box and panel. Skip it if the antenna screws straight onto the bulkhead. |
| S3 | Weatherproofing | Self-amalgamating tape (for example RokTape) and UV-rated electrical tape | 1 roll each | about $15 (verify) | Rokland or a hardware store | Wrap every outdoor N connector. |
| S4 | Enclosure hardware | PG7 cable glands (solar leads), M12 vent plug, silica gel packs | 1 set per build | about $15 (verify) | Hardware or electronics seller | For the printed or bought enclosures. |
| S5 | Box mounting | Stainless hose clamps or U-bolts sized to the mast | 2 per build | about $10 (verify) | Hardware store | The antenna's own U-bolts fit masts up to 1.5 in. |
| S6 | Surge arrestor and ground | N-type 915 MHz coax arrestor, ground wire and clamp | 1 set per site | $TBD (verify) | See [BOM R6 and R7](bom.md) | Only needed when a build stays up at a site. See [Install](install.md#grounding-and-surge-protection). |

## Enclosures

Printed in ASA or PETG (outdoor rated; not PLA), light coloured, with the N bulkhead on the **bottom** or side so water can't pool on it. Build B needs a bigger box for the 3 cells and the charger. TBD — verify: enclosure models, kept in the fabrication files.

## Rough total

| Build | About |
|---|---|
| A (RAK4631) without antenna | $67 |
| B (High Power) without antenna | $108 |
| Shared antennas, jumpers and outdoor parts | $185 |
| **All of it** | **about $360**, plus filament and shipping. Every "verify" price is an estimate. |

## Safety

- **Connect the antenna before you power up, every time**, especially on Build B. The amplifier can be damaged with nothing on its output.
- Lithium cells: match cells before putting them in parallel, never charge unattended on the bench, and retire any damaged or swollen cell.
- Li-ion cells shouldn't charge below freezing. TBD — verify: whether the B2 charger stops charging when cold.
- Keep people at least 20 cm from a transmitting antenna.
