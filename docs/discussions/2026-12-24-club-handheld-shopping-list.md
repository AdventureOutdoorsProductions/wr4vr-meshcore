# Shopping list for the club handheld prototypes

| | |
|---|---|
| Started | 2026-12-24 |
| Last updated | 2026-12-24 |
| Repo and part path | wr4vr-meshcore/docs/companion/ |
| Status | Open |
| PRs | This PR |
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
