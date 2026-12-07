# Repeater bill of materials

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | WR4VR club repeaters, Phase 1 prototype |
| Costs checked | Not yet. Every price below is a placeholder. |

## Purpose

Everything needed to build one club repeater. Use this list to order parts for a build day or a single repeater.

**Prices are placeholders marked "verify".** Check the seller's page on the day you order, then update the price and the "Costs checked" date above.

## Prototype repeater (solar)

This is the build the club is testing first.

| Ref | Part | Example product | Qty | Est. cost | Source | Notes |
|---|---|---|---|---|---|---|
| R1 | Solar repeater node | Seeed SenseCAP Solar Node P1 | 1 | $TBD (verify) | Seeed Studio, or an authorized reseller. TBD — add exact product page link. | MeshCore has repeater firmware for this board (listed as "SenseCAP Solar" in the firmware; see [Sources](../sources.md)). TBD — verify the flasher shows the same name. |
| R2 | Battery | TBD — verify | TBD — verify | $TBD (verify) | TBD | TBD — verify whether the P1 ships with a battery, and which cell type and count it needs. Follow the [safety notes](#safety) below. |
| R3 | Antenna | Rokland 5.8 dBi 915 MHz fiberglass antenna | 1 | $TBD (verify) | Rokland. TBD — add exact product page link. | Outdoor-rated. TBD — verify the connector type. |
| R4 | Antenna cable (jumper) | TBD — verify | 1 | $TBD (verify) | TBD | Connector on each end must match R1 and R3. TBD — verify both connector types. Keep it as short as possible; long cable loses signal. |
| R5 | Mount | TBD — verify (pole clamp or bracket) | 1 | $TBD (verify) | TBD | Depends on the site. See [Install](install.md). |
| R6 | Lightning / surge arrestor | TBD — verify (coax surge protector rated for 915 MHz) | 1 | $TBD (verify) | TBD | See [Install](install.md#grounding-and-surge-protection). |
| R7 | Ground wire and clamp | TBD — verify | 1 set | $TBD (verify) | Hardware store | See [Install](install.md#grounding-and-surge-protection). |
| R8 | Weatherproofing | Self-amalgamating (self-fusing) tape, UV-rated electrical tape | 1 roll each | $TBD (verify) | Hardware store | For outdoor connectors. See [Install](install.md#weatherproofing). |
| R9 | UV-rated cable ties | — | 10 | $TBD (verify) | Hardware store | Black (UV-resistant), not clear. |
| R10 | Asset label | Weatherproof label | 1 | $TBD (verify) | — | Repeater name, "WR4VR", and wr4vr.org. No personal details. |

**Estimated total per repeater:** $TBD (verify). Add up the "Est. cost" column once prices are checked.

## Tools (shared, not per repeater)

| Tool | Notes |
|---|---|
| USB cable that matches the board's USB port | Must be a **data** cable, not charge-only. TBD — verify the port type on the P1. |
| Laptop with the Chrome browser | For the [MeshCore flasher](https://meshcore.io/flasher), which uses a USB serial connection from the browser. The MeshCore FAQ names Chrome (section 3.1). |
| Phone with the MeshCore app and a companion | For testing. See [companion builds](../companion/). |
| Multimeter | For checking battery voltage. |
| Wrenches, screwdrivers | For the mount. |

## Alternative boards

These boards also have MeshCore repeater firmware (checked in the MeshCore source code; see [Sources](../sources.md)). They need their own enclosure, power and antenna, so each needs its own BOM before the club uses it.

| Board | MeshCore repeater firmware | Notes |
|---|---|---|
| RAK4631 WisBlock (on a WisBlock base board) | Yes (`rak4631`) | Low power. Needs a base board, enclosure, solar charger and battery. TBD — verify a full kit. |
| Heltec V3 | Yes (`heltec_v3`) | ESP32 based. Uses more power than nRF52 boards; better on mains power than solar. TBD — verify. |
| Heltec V4 | Yes (`heltec_v4`) | See the MeshCore FAQ section 7.7 for its transmit power setting. |
| Heltec T114 | Yes (`heltec_t114`) | nRF52 based, low power. |
| RAK WisMesh High Power Booster kit (RAK3401 + RAK13302) | Yes (`rak3401`; flasher name "RAK WisMesh 1W Booster (3401 + 13302)") | Sold as "1 W", but its FCC grant allows about 24.6 dBm, and the firmware default is 1 W. Read the [Backbone hardware standard](backbone-standard.md) before buying or flashing one. |

> **TBD — verify:** Which alternative board, if any, the club standardizes on after Phase 1. Record the decision in a decision record.

## Safety

- **Never power a radio without its antenna connected.** It can damage the radio.
- Lithium batteries: use cells with protection, never charge them unattended on the bench, and don't use damaged or swollen cells.
- Stay within FCC Part 15 limits. See [Standard settings](../network/standard-settings.md#transmit-power).
