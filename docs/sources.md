# Sources

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 (part updated 2026-12-26) |
| Applies to | Every document in this repository |

## Purpose

Every MeshCore fact in these docs (firmware, radio settings, commands) comes from an official MeshCore source. This page lists those sources so you can check a fact yourself. When MeshCore changes, update the docs from these sources, not from memory.

## Official MeshCore sources

| Short name | What it is | Link |
|---|---|---|
| MeshCore README | The official MeshCore project page on GitHub | <https://github.com/meshcore-dev/MeshCore> |
| MeshCore FAQ | Frequently asked questions, kept in the MeshCore repo | <https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md> |
| MeshCore CLI reference | Every repeater and room server command | <https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md> |
| MeshCore radio presets | How the app's radio presets are published | <https://github.com/meshcore-dev/MeshCore/blob/main/docs/radio_presets.md> |
| MeshCore website | The official home page, listed as "Main Website" in the FAQ | <https://meshcore.io> |
| MeshCore docs site | The new documentation site that replaces the GitHub wiki | <https://docs.meshcore.io> |
| MeshCore flasher | Web page that installs firmware on a device | <https://meshcore.io/flasher> (the FAQ also names <https://flasher.meshcore.io>) |
| MeshCore config tool | Web page that sets up a repeater over USB | <https://config.meshcore.io> |
| MeshCore web app | Browser companion app | <https://app.meshcore.nz> |
| MeshCore Android app | Phone companion app | <https://play.google.com/store/apps/details?id=com.liamcottle.meshcore.android> |
| MeshCore iOS app | Phone companion app | <https://apps.apple.com/us/app/meshcore/id6742354151?platform=iphone> |

These were read from the MeshCore GitHub repository on 2026-12-06 (latest release tags at that time: `companion-v1.19.0`, `repeater-v1.19.0`, `room-server-v1.19.0`).

**Official home page:** `meshcore.io`. The MeshCore FAQ in the core team's repository lists it as the main website, and the README and FAQ link only to `meshcore.io` addresses for the flasher, docs and config tool (checked 2026-12-26). Don't use `meshcore.co.uk`: neither one links to it.

> **TBD — verify:** `meshcore.io`, `docs.meshcore.io` and the flasher could not be opened while these docs were written. The links above are copied from the MeshCore README and FAQ. Open each one in a browser and confirm it works before the club relies on it.

## Facts checked against the MeshCore source code

Where the FAQ and the CLI reference disagree, the firmware source code decides.

| Fact | Source says | Where |
|---|---|---|
| Repeater flood advert interval default | 47 hours | CLI reference, and `examples/simple_repeater/MyMesh.cpp` in the MeshCore repo. The FAQ (section 2.4) says 12 hours; that text is out of date. |
| RAK WisMesh High Power ("1 W") Booster kit support | The official flasher lists "RAK WisMesh 1W Booster (3401 + 13302)" with Repeater firmware; `repeater-v1.19.0` includes `RAK_3401_repeater`; the firmware turns on the SKY66122 amplifier and defaults to `LORA_TX_POWER=22` (about 30 dBm out). Checked 2026-12-07. | Flasher `config.json`; `variants/rak3401/` in the MeshCore repo |
| SenseCAP Solar Node P1 support | The firmware has a `sensecap_solar` board with repeater and companion builds. Its board file links to Seeed's Solar Node wiki page. | `variants/sensecap_solar/` and `boards/seeed_sensecap_solar.json` in the MeshCore repo |
| Heltec V3 and V4 Bluetooth companion firmware includes Wi-Fi | In `companion-v1.19.0` both builds set `ENABLE_WIFI_INTERFACE`. Wi-Fi only starts when a network name is saved, and the home screen shows an `IP:` line either way. The FAQ (section 7.6) still says Wi-Fi needs a self-compiled build. Checked 2026-12-23. | `variants/heltec_v3/platformio.ini`, `variants/heltec_v4/platformio.ini`, `examples/companion_radio/main.cpp`, `src/helpers/ui/companion-new/UITask.cpp` |
| Bluetooth pairing code on radios with a screen | Random at each start, shown as `Pin:` on the screen, unless a fixed code is saved. `123456` applies when there is no screen. The FAQ (section 6.5) gives only `123456`. Checked 2026-12-23 in `companion-v1.19.0`. | `examples/companion_radio/main.cpp` |
| Heltec V4 default transmit power | `LORA_TX_POWER=10`, for about 22 dBm out, which matches the FAQ (section 7.7). Checked 2026-12-23 in `companion-v1.19.0`. | `variants/heltec_v4/platformio.ini` |

## Club bench results

Results from a club builder's own bench. They are **not** official MeshCore or manufacturer facts, and pages that use them say so.

| Date | What was tested | Used in |
|---|---|---|
| 2026-12-23 | One Heltec V4.3 handheld: case fit, screw length, antenna socket, assembly method, pairing and direct messages | [Starter build](companion/starter.md) |

## How to mark something not yet verified

Anything in these docs that has not been checked against an official source, or measured by the club, is marked:

> **TBD — verify:** what needs checking.

Prices are always placeholders, marked **verify**. Check the seller's page on the day you order.
