# Heltec V4 handheld as the Starter build sheet

| | |
|---|---|
| Started | 2026-12-23 |
| Last updated | 2026-12-24 |
| Repo and part path | wr4vr-meshcore/docs/companion/ |
| Status | Open |
| PRs | [PR 7](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/pull/7) |
| Thread | Claude Code in the cloud, picked up from the Claude chat "MeshCore companion build" |

## What started it

Chris built, fixed and tested a Heltec V4 handheld, and asked for the existing Starter page to be updated so any club member can build the same one, including members who already own a V4 or other parts.

## Context at the time

- One Heltec V4.3 handheld built and working: it pairs with the phone app and exchanged direct messages with a second companion. The case closes flush.
- The Starter page was a v0.1 outline with the case, connectors and battery all marked TBD.
- Latest MeshCore companion release tag: `companion-v1.19.0`.
- Limits: Claude could not open the Printables or Heltec sites from this session, and no photos were attached yet.
- Not known: whether the GPS gets a fix after gluing, the case license, and most prices.

## What we considered

| Idea or option | Outcome | Why |
|---|---|---|
| A second page for the V4 handheld | Dropped | Chris: update the existing page, don't make a second one |
| H1+ bendable-antenna case, `v4-` files for both halves | Chosen by Chris, proposed to the club | Fits and closes flush. A V3 front is 2 mm too shallow. |
| Name devices by role, not board model | Chosen by Chris, proposed to the club | Changes the suggested pattern in [Naming conventions](../network/naming-conventions.md#members-own-companions), which used the device model |
| Regular SMA as the club's standard antenna connector | Proposed to the club | RP-SMA looks alike but doesn't make contact |
| PETG V0 for club cases, PC for ones kept in vehicles | Proposed to the club | The first case was matte PLA, which softens at about 140 °F |
| Which companion firmware to recommend | Bluetooth (BLE) | In `companion-v1.19.0` the V4's Bluetooth firmware already includes Wi-Fi, which explains the IP address on the screen |
| Keep `123456` as the pairing code | Dropped for radios with a screen | The source code makes a new code at each start and shows it on the screen |

## Where we landed

The [Starter build](../companion/starter.md) is now a full build sheet in the Build Sheets standard's order. Bench results are labelled as bench results, apart from official MeshCore facts. Club choices are listed as proposals, not decisions.

## Open questions and parked ideas

- Club to decide: case, SMA connector, case material and role-based names ([proposals](../companion/starter.md#proposals-for-the-club)).
- Photos: board in the case, glue points, battery socket polarity, finished unit.
- Case license: answered 2026-12-26, see [Ready-to-print case files](2026-12-26-ready-to-print-case-files.md).
- The V4 screw length on the model page. A search summary says M3 x 14; the bench found 14 mm barely catches and 16 mm fits.
- GPS fix after gluing.
- Prices and buy links, and the exact antenna cable.
- A club transmit power value for companions.

## What it produced

- [Starter build](../companion/starter.md) v0.2
- New entries in [Companion troubleshooting](../companion/troubleshooting.md)
- New checked facts and a bench results table in [Sources](../sources.md)
- Corrections in [Home base build](../companion/home-base.md) and [Naming conventions](../network/naming-conventions.md)

## Related records

- [Shopping list for the club handheld prototypes](2026-12-24-club-handheld-shopping-list.md), a different handheld (RAK4631)

## Looking back

None yet.

## Transcript

The bench work was discussed in a separate Claude chat, which is not available to this session.

**Chris**, 2026-12-23 17:35 ET

> [redacted: handover block. It is not posted publicly ([AI Sessions and Handover](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/ai-sessions-and-handover.md) rule 3) and it names unrelated private work. Its goal, bench facts, decisions and open items are in the sections above and in the Starter build.]

**Claude**, 2026-12-23, after 17:35 ET

> Preflight done. I read this repo's CLAUDE.md, the Build Sheets, Documentation, Photo Intake and Knowledge Preservation standards, and `starter.md`. No open PRs conflict. **Next step:** I'll check the open facts (firmware option, case license, parts), then draft the page.
>
> `starter.md` still says "TBD" for the case, connector and battery, and `node-families.md` calls Starter a "use what you have" page. Your decisions fit both.

**Claude**, 2026-12-23, when the PR opened

> The Starter page is now a full Heltec V4 build sheet, ready for your review: [wr4vr-meshcore PR 7](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/pull/7). It includes a table for members who already own a V4, a V3, a battery, an antenna or a case. The case, SMA, material and naming choices are listed as proposals for the club.
>
> **What I found while checking**
> - **Firmware:** recommend the Bluetooth version. In the current MeshCore release (v1.19.0), the V4's Bluetooth firmware also has Wi-Fi built in, so its screen always shows an IP line.
> - **Pairing code:** our page said `123456`, which is wrong for a radio with a screen. The V4 shows a new code each time it starts. I fixed this on the Starter and troubleshooting pages.
> - **Screw length:** a search summary of the case page says M3 x 14 for the V4. You found 14 mm barely catches, so the sheet says 16 and flags the difference.
> - **Naming by role:** this contradicted the naming page, so I updated its suggested pattern to names like `Sam-Handheld`. I also removed the example there that used a real call sign.
>
> **Still open**
> - **Photos:** none reached this session, so the page has a marked gap.
> - **Case license:** Printables is blocked from here, so I couldn't read it.
> - **Prices:** only the board has one, about $27 at Rokland. It came from a search result and is marked "verify".
> - **GPS:** the fix after gluing is marked as not tested.
> - **Step order:** I worked out the assembly order from your notes, so check it against how you built yours.
>
> **Your next step:** in this Claude Code session, attach your photos of the board in the case, the glue points and the finished front. Leave out the back of the case and any computer screens. I'll strip the location data and add them to the same PR.
>
> Should I watch PR 7 for comments and respond to them?

**Chris**, 2026-12-23, before 18:11 ET

> Watch PR 7

Claude then posted short status notes while the PR waited: no changes, no comments.

**Chris**, 2026-12-24 19:21 ET, on the PR

> good to go
