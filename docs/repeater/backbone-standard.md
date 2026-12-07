# Backbone repeater hardware standard

| | |
|---|---|
| Status | **Test first.** On 2026-12-07 Chris chose to buy one High Power kit and test it against a P1 before the club picks a standard. See [Decision](#decision). |
| Last reviewed | 2026-12-07 |
| Applies to | WR4VR **backbone** repeaters: the high sites that link towns and counties together |
| Firmware checked | `repeater-v1.19.0` (released 2026-12-03) |

## Purpose

A **backbone** repeater links to other backbone repeaters across long distances, so the mesh reaches from county to county ([Coverage plan](../network/coverage-plan.md)). This page says which board the club uses for backbone sites, and the power limits for each board.

This page is not legal advice. The FCC limits below are what the club found in public sources. The club decides how it reads them.

## Summary

| Question | Answer |
|---|---|
| Can the RAK WisMesh High Power ("1 W") Booster kit run MeshCore? | **Yes.** It is in the official MeshCore flasher with Repeater firmware, and MeshCore turns on its amplifier. See [Gate check](#gate-check-can-it-run-meshcore). |
| Can the club run it at 1 W under FCC Part 15? | **No.** Its FCC grant allows about 290 mW (24.6 dBm). On the club's 62.5 kHz preset, a cautious reading of the rules caps every board at about 21 dBm. See [Power limits](#power-limits-fcc-part-15). |
| Backbone board until the test is done | A **standard 22 dBm nRF52840 board**: the Seeed SenseCAP Solar Node P1 (the club prototype), or a RAK4631 WisBlock. |
| Where the "1 W" kit fits | An approved **upgrade path**, only if the club moves to a 500 kHz preset or decides to run under Part 97 (ham rules). |
| What actually adds range | Site height, a clear view between backbone sites, a good antenna (up to 6 dBi), and short, low-loss cable. |

## Gate check: can it run MeshCore?

The club's rule: if official MeshCore firmware can't run on a board, the club doesn't buy it. Checked on 2026-12-07 against official sources only (see [Sources](../sources.md)):

| Check | Result | Where |
|---|---|---|
| Listed in the official flasher | Yes, as **"RAK WisMesh 1W Booster (3401 + 13302)"**, with Companion (Bluetooth and USB), **Repeater** and Room Server firmware | <https://flasher.meshcore.io> (its device list, `config.json`) |
| Repeater firmware in the official release | Yes: `RAK_3401_repeater-v1.19.0-a292187.uf2` and `.zip` in the `repeater-v1.19.0` release. Also in v1.18.0 and v1.17.1. | [MeshCore releases](https://github.com/meshcore-dev/MeshCore/releases) |
| Board support in the source | Yes: `variants/rak3401/` with a `RAK_3401_repeater` build | MeshCore repo |
| Amplifier turned on by the firmware | Yes. The firmware keeps the 5 V boost on (pin IO2) and turns on the SKY66122 front end (pin IO3). The SX1262 switches it between send and receive in hardware (DIO2). | `variants/rak3401/RAK3401Board.cpp` and `variant.h` |
| Default transmit power | `LORA_TX_POWER=22`. **That gives about 30 dBm (1 W) out**, which is above the FCC grant. Set `set tx` lower before the radio goes on air. See [Power limits](#power-limits-fcc-part-15). | `variants/rak3401/platformio.ini` |

**Result: gate passed.** The kit can run MeshCore as a repeater.

## Power limits (FCC Part 15)

### How `set tx` maps to real output

`set tx` sets the LoRa chip only. The MeshCore CLI reference warns that a board with an amplifier puts out more. On the RAK13302 the amplifier adds about 8 dB (RAK13302 datasheet, board VD):

| `set tx` (dBm) | Output (dBm) | Output (mW) | Peak current at 5 V |
|---|---|---|---|
| 22 (firmware default) | 30.0 | 1,000 | 1,000 mA |
| 19 | 27.0 | 500 | 740 mA |
| 16 | 24.0 | 250 | 560 mA |
| 13 | 21.0 | 125 | 410 mA |
| 10 | 18.0 | 63 | 300 mA |

### The two limits that apply

Where the "1 W" number comes from: 15.247(b)(2) and (b)(3) allow up to 1 W conducted in 902 to 928 MHz, but only for a frequency hopper with at least 50 channels, or a digital system at least 500 kHz wide (15.247(a)). Two more limits then apply to our radios:

1. **The FCC grant for the RAK13302** (FCC ID 2AF6B-13302) allows about **290 mW (24.6 dBm)** conducted. RAK's store page says about 24.5 dBm. A radio has to be certified and used within its grant under Part 15 (15.201, 15.21), so 1 W (30 dBm) is not allowed. Highest grant-compliant setting: **`set tx 16`** (24 dBm).
2. **The bandwidth question.** FCC rule 15.247 says a digital system in 902 to 928 MHz needs a bandwidth of at least 500 kHz, and caps power density at 8 dBm in any 3 kHz. The club preset uses 62.5 kHz. People read this two ways:
   - Cautious reading: the power density cap applies. At 62.5 kHz that works out to about **21 dBm (125 mW)** conducted, for **every** board, not only the 1 W kit.
   - Strict reading: a 62.5 kHz signal isn't covered by 15.247 at all, so only the much lower limits of 15.249 apply.

   This is the open "500 kHz" debate in the US mesh community. See the [NodakMesh write-up](https://nodakmesh.org/blog/fcc-15-247-500khz-lora) and MeshCore issue #945.

Antenna gain: these limits assume an antenna of **6 dBi or less**. With a higher-gain antenna, lower `set tx` by 1 dB for every dB over 6 dBi.

### Proposed club power values (until the club decides the bandwidth question)

| Board | Preset | Club `set tx` | About this much out |
|---|---|---|---|
| RAK High Power Booster kit (RAK3401 + RAK13302) | USA 62.5 kHz | **13** | 21 dBm (125 mW) |
| RAK High Power Booster kit | A 500 kHz preset, if adopted | **16** | 24 dBm (250 mW), inside the grant |
| SenseCAP P1, RAK4631 and other 22 dBm boards | USA 62.5 kHz | **21** | 21 dBm. TBD — verify each board has no extra amplifier. |

So on the club preset, the "1 W" kit transmits about as strongly as a plain 22 dBm board, while drawing about three times the current. That is why this page proposes a standard 22 dBm board for the backbone.

## Proposed standard

### Backbone board: Seeed SenseCAP Solar Node P1

- Same board as the club prototype, so build days, spares, firmware and training stay the same. See the [BOM](bom.md).
- nRF52840 + SX1262: low power, which suits solar sites.
- Built-in solar and enclosure, so there is less to build and less to fail.
- Backbone sites differ from local sites only in **where** and **how high** the radio goes, and in the antenna and battery reserve.

**Alternative:** RAK4631 WisBlock on a RAK19007 base. Also low power and in the flasher, but it needs its own enclosure, battery and solar charger. Use it if the P1 is out of stock or a site needs a custom build.

### Upgrade path: RAK WisMesh High Power Booster kit

Use it only if the club decides either:

- to move the club mesh to a **500 kHz** preset (then `set tx 16`, inside the grant), or
- to run backbone links under **Part 97** (ham rules). Part 97 allows 1 W: 33 cm is a ham band, spread spectrum is capped at 10 W PEP (97.313(j)), and an equipment grant doesn't limit a ham station. But Part 97 also requires:
  - no messages encoded to obscure their meaning (97.113(a)(4), 97.311(a)). MeshCore encrypts direct and channel messages, and a repeater forwards them without decrypting them.
  - contacts only with other amateur stations (97.111). Unlicensed club-mesh users can't use a Part 97 link.
  - station ID at least every 10 minutes during a communication (97.119). MeshCore packets don't carry a call sign.

  So a Part 97 link fits only a closed, unencrypted, licensed-only backbone, and needs its own club decision.

If the club does use this kit:

| Item | Requirement | Why |
|---|---|---|
| Model | **900 MHz** (US915) variant | The 800 MHz variant is for Europe |
| Power variant | **External 5 V** (label code 002), fed by the [tower power design](#tower-power-design-high-power-kit) below | A user on the RAK forum saw output drop badly while the onboard solar charger was charging. Feeding 5 V from a separate charger fixed it. The power option can't be changed after purchase. |
| Antenna | Connected **before** the first power-up, every time | The IPEX output can be damaged with no load |
| Battery | Must stay above about 3.7 V under load | Amplifier output collapses below that |
| `set tx` | Never leave it at the default 22 | Default is 1 W, outside the grant |

## Tower power design (High Power kit)

Backbone repeaters may live on towers that are hard to reach, so the power system has to run for years and recover by itself after a long dark spell.

### How the kit is powered

- **One 5 V input runs everything.** On the External 5V kit, RAK says the 5 V input powers the RAK13302 amplifier **and** the base board, the RAK3401 core and the other modules. It also charges a battery plugged into the base board.
- **You don't supply 3.3 V.** The RAK19007 base board makes the 3.3 V rail for the RAK3401 from its own regulator.
- The MeshCore firmware keeps the base board's switched rail on (pin IO2) and turns on the amplifier (pin IO3).
- Load: about 12 mA receiving at 5 V. At `set tx 13`, about 410 mA peaks while sending (1,000 mA at full power). The 5 V supply must hold steady through those peaks.

### Proposed design: 12 V LiFePO4 system with a 5 V industrial converter

```
Solar panel 12 V, 20 W
   -> Victron SmartSolar MPPT 75/10 (charge controller)
        -> 12.8 V LiFePO4 battery, 12 Ah, BMS with low-temperature charge cut-off  [fuse]
        -> controller LOAD output (low-voltage disconnect)  [fuse]
             -> Mean Well DDR-15G-5 (9-36 V in, 5 V 3 A out)
                  -> RAK13302 external 5 V input
```

| Choice | Why |
|---|---|
| LiFePO4 battery, not 18650 or LiPo cells | Safer in summer heat in a sealed box on a tower, thousands of cycles, and its BMS can stop charging below freezing (Li-ion must not charge below 0 °C). |
| Name-brand MPPT controller with a load output | Charges the battery correctly, and the **load output switches the radio off** when the battery runs low and **back on automatically** when the sun has recharged it. That is the brownout plan: a clean power-off, then a clean reboot, with no site visit. Bluetooth lets you check the battery history from the ground. |
| Industrial 12 V to 5 V converter | Rated -40 to +85 °C, 3 A (7 x the 410 mA peak), and its output stays at 5 V whatever the battery voltage. Hobby 5 V boost boards and solar "power manager" boards don't say what they do when cold, when empty or when restarting, so the club doesn't use them on towers. |
| No LiPo on the base board | One battery system only. TBD — verify on the bench that the kit runs with no base-board battery. |
| Fuses at the battery and on the load | Protect the wiring and battery from a short. |

Settings (TBD — verify on the bench): load output off at about 12.0 V and back on at about 13.0 V. Use the controller's LiFePO4 charge profile and its low-temperature charge cut-off.

### Power budget (estimate, TBD — verify on the bench)

| Item | Per day |
|---|---|
| Radio at `set tx 13`, busy repeater | about 3 Wh |
| Charge controller and converter idle draw | about 7 Wh |
| **Total** | **about 10 Wh** |
| Battery 12.8 V x 12 Ah, 80 % usable | about 120 Wh: **about 12 days** with no sun |
| 20 W panel, about 3 sun hours on a Georgia winter day, after losses | about 40 Wh in, 4 x the load |

The same design suits any backbone radio: a standard 22 dBm board can run from the same 5 V supply through its USB-C port.

## Decision

**2026-12-07, Chris:** buy **one** High Power kit and test it side by side with a SenseCAP P1 before the club picks the backbone standard. Until the test is done, new backbone sites use the P1.

### Side-by-side test (proposed)

| Item | Plan |
|---|---|
| Kit to buy | RAK WisMesh High Power Booster kit, **900 MHz**, **external 5 V** (label code 002) |
| Radios | High Power kit at `set tx 13` (about 21 dBm) against a 22 dBm board at `set tx 21`: a DIY RAK4631 build (or a P1). Same USA 62.5 kHz preset. Parts: [test builds shopping list](backbone-test-bom.md). |
| Setup | Same site, same antenna model and cable, swapped onto the mast one at a time, a week each. TBD — verify the site. |
| Measure | SNR and RSSI both ways to at least two distant repeaters, number of neighbors heard, and battery voltage at dawn |
| Pass for the kit | Clearly better links in both directions (TBD — verify the margin, proposed 3 dB) at the same legal output, with enough solar to hold the battery |
| If it passes | Write a decision record making the kit the backbone board, and add its BOM |
| If it doesn't | P1 stays the backbone board. Keep the kit for a 500 kHz or Part 97 trial. |

Also open: whether the club moves to a 500 kHz preset, and whether any links run under Part 97. Both change the numbers above.

## Sources

- MeshCore flasher device list: <https://flasher.meshcore.io> (checked 2026-12-07)
- MeshCore releases: <https://github.com/meshcore-dev/MeshCore/releases> (`repeater-v1.19.0`)
- MeshCore source, `variants/rak3401/`: <https://github.com/meshcore-dev/MeshCore>
- RAK13302 datasheet (board VD): <https://docs.rakwireless.com/product-categories/wisblock/rak13302/datasheet-vd/>
- RAK store, High Power Booster kit (FCC grant note, power variants): <https://store.rakwireless.com/products/meshtastic-1w-lora-booster-kit-rak3401>
- Rokland on the FCC limit (290 mW): <https://store.rokland.com/blogs/news/the-latest-on-the-rakwireless-1-watt-booster>
- RAK forum, output drop during solar charging: <https://forum.rakwireless.com/t/poor-tx-with-rak-1w-kit-and-solar-charging/16717>
- NodakMesh on FCC 15.247 and 500 kHz: <https://nodakmesh.org/blog/fcc-15-247-500khz-lora>
