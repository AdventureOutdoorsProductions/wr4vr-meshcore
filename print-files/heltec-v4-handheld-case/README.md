# Heltec V4 handheld case

A 3D-printed case for the Heltec WiFi LoRa 32 **V4** with GPS, a 3,000 mAh flat battery and a whip antenna. Pictures and options: [Handheld case designs](../../docs/companion/handheld-cases.md).

**Status:** Untested. This is a first test version, and its fit is not proven. The club has not chosen a standard case. To build a handheld now, use the [Starter build](../../docs/companion/starter.md) and its [H1+ case](../heltec-v4-h1-plus-case/README.md).

![Heltec V4 case from six angles](../../docs/companion/img/case-heltec-v4.jpg)

## Print these five files

| Part | File | Supports | Time and filament (estimate) |
|---|---|---|---|
| Front half | [heltec-v4-handheld-case-v0.1.0-front.stl](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-handheld-case/release/heltec-v4-handheld-case-v0.1.0-front.stl) | None | 2 h, 22 g |
| Back half | [heltec-v4-handheld-case-v0.1.0-back.stl](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-handheld-case/release/heltec-v4-handheld-case-v0.1.0-back.stl) | None | 2 h, 20 g |
| Divider | [heltec-v4-handheld-case-v0.1.0-divider.stl](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-handheld-case/release/heltec-v4-handheld-case-v0.1.0-divider.stl) | None | 40 min, 5 g |
| Button | [heltec-v4-handheld-case-v0.1.0-button.stl](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-handheld-case/release/heltec-v4-handheld-case-v0.1.0-button.stl) | None | 6 min, 1 g |
| Antenna shroud | [heltec-v4-handheld-case-v0.1.0-shroud.stl](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-handheld-case/release/heltec-v4-handheld-case-v0.1.0-shroud.stl) | **On** | 1 h 10 min, 13 g |

You don't need a GitHub account.

## How to make it

- **Material:** flame-retardant PETG (PETG V0) recommended.
- **Settings:** 0.4 mm nozzle, 0.2 mm layers, 3 perimeters, 15% infill.
- **Position:** print each file the way it opens. Don't stand the shroud up: lying down, its layers run along its height, so it is stronger.
- Your slicer may warn about long bridges on the front and floating bridge anchors on the back. They should print without supports.

## Hardware

| Qty | Part | Details |
|---|---|---|
| 2 | M3 x 16 socket head cap screw | Head 5.5 mm wide and 3.0 mm tall, flat underside, 2.5 mm hex. A countersunk head doesn't fit |
| 2 | ruthex M3 standard heat-set insert | 4.6 mm outside, 5.7 mm long. The hole is 4.0 mm wide and 7.0 mm deep |
| 1 | Rocker switch, 13.5 x 8.5 mm body | About 19 mm of room behind the outside face. TBD — verify |

## Assembly

1. Press the two inserts into the posts in the front half, flush with the end of each post.
2. Lay the front half face down. Drop in the button, then the board with its screen down and USB-C at the opening.
3. In the back half, fit the switch, antenna connector and shroud, GPS (antenna up) and battery.
4. Lay the divider over the battery and connect the cables.
5. Hook the front half over the bottom edge, swing it shut, and fit the two screws. Snug is enough.

Never force the case shut on the battery. Don't power the radio until its antenna is on. Read the [safety notes](../../docs/companion/starter.md#safety) first.

## Source and license

Own design, © 2026 Adventure Outdoors Productions. It is under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0), not this repository's MIT license. You may print, change, share or sell it if you give credit.

## Locations

| Place | Link or path |
|---|---|
| GitHub | this folder. The CAD source is kept in a private Adventure Outdoors Productions repository |

## Versions

| Version | Date | Change |
|---|---|---|
| v0.1.0 | 2026-12-30 | First test files shared |
