# Shopping list for the club handheld prototypes

| | |
|---|---|
| Started | 2026-12-24 |
| Last updated | 2026-12-24 |
| Repo and part path | wr4vr-meshcore/docs/companion/ |
| Status | Open |
| PRs | [PR 8](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/pull/8), and a follow-up PR correcting the button note |
| Thread | Build shopping list for club handheld |

## What started it

Chris wants to order electronics for a couple of prototypes of the club standard handheld, and asked for a shopping list per handheld.

## Context at the time

- The [Handheld family](../network/node-families.md#c1-handheld) is a draft: RAK4631 kit, RAK12501 GPS, SMA whip, about 2,000 mAh. The club has not decided it.
- A Heltec V4 handheld was built on 2026-12-23. Its build sheet is in an open PR for the Starter page.
- Not known: whether the RAK12501 gets a fix with MeshCore on our bench, real battery life, and which case fits.

## What we considered

| Idea or option | Outcome | Why |
|---|---|---|
| RAK4631 kit as "the club standard handheld" | Chosen, as Claude's reading of the request | It is the DIY kit in the node families draft, and none has been built |
| More Heltec V4 handhelds | Not listed here | The Starter page covers them, and the draft proposes no club kits on ESP32 boards |
| RAK bundle with GPS and motion sensor | Dropped | $8.10 more for a sensor the build doesn't use |
| Kit's own antenna cable | Replaced | RAK's page describes it as RP-SMA; the open Starter PR proposes regular SMA |
| Order a case, switch and button now | Parked | No published case found matches the parts |

## Where we landed

A list of five parts per handheld, $73.81 before shipping, in the [shopping list](../companion/handheld-prototype-bom.md). The case waits until the parts are measured.

## Open questions and parked ideas

- Case design, on/off switch and screen button.
- Whether the RAK12501's constant power draw rules it out as the handheld GPS standard.

## What it produced

- [Handheld prototypes: shopping list](../companion/handheld-prototype-bom.md)
- [Block diagram](../../diagrams/builds/c1-handheld-prototype.svg)

## Related records

None yet.

## Looking back

None yet.

## Transcript

**Chris**, 2026-12-24 15:16 ET

> was going to order some electronics to build out a couple prototypes of the club standard handheld.  Can you generate a shopping list per handheld?

**Claude**, 2026-12-24, after 15:16 ET

> Each handheld needs five parts, about **$74** before shipping, or about **$148** for two. I took "club standard handheld" to mean the draft RAK4631 Handheld, not the Heltec V4 you built yesterday. If you meant the Heltec, tell me before you order.
>
> | Part | Per handheld | For two | Price each |
> |---|---|---|---|
> | [RAK WisBlock starter kit](https://store.rakwireless.com/products/wisblock-meshtastic-starter-kit): RAK19007 base, "OLED Soldered", 900 MHz | 1 | 2 | $30.99 |
> | [RAK12501 GPS](https://store.rakwireless.com/products/wisblock-rak12501-gnss-module), antenna included | 1 | 2 | $8.90 |
> | [RAK antenna pigtail](https://store.rakwireless.com/products/mhf-to-sma-connector): MHF-1 to **SMA female**, 100 mm | 1 | 2 | $5.00 |
> | [Rokland 915 MHz whip](https://store.rokland.com/products/2-5-dbi-sma-male-915-mhz-soft-flexible-whip-antenna-for-t-beam-t-echo-other-lora), SMA male | 1 | 2 | $11.97 |
> | [EEMB 2,000 mAh LiPo](https://ameridroid.com/products/eemb-3-7v-2000mah-lipo-battery-lp103454-jst-ph-20-rak-wismesh-compatible) with the RAK plug | 1 | 2 | $16.95 |
>
> I read these prices from the seller pages, but I couldn't confirm stock on every part.
>
> **What I chose where the draft was open**
> - **Pigtail:** RAK's page says the kit's own cable is RP-SMA, which won't make contact with a regular SMA whip.
> - **Battery:** The RAK base takes a JST PH 2.0 plug. Your 3,000 mAh cells only work if theirs matches in size and polarity. Check the new cells against the + mark too, because the seller says RAK bases have no reverse-polarity protection.
> - **Case, switch and button:** Hold off on these. I found no published case that fits this mix of parts, so I recommend we design one once you can measure them.
>
> **One risk:** in the current MeshCore firmware, turning GPS off doesn't cut power to this GPS module. By my math, it alone could drain the battery in about 4.5 days, so measure that on the first unit.
>
> The block diagram is attached. The full list and bench checks are in [PR 8](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/pull/8) for your review. Nothing has been built or tested yet.

**Chris**, 2026-12-24 19:21 ET (comment on PR 8, then merged)

> good to go
