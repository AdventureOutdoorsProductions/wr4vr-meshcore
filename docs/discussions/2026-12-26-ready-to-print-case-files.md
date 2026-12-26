# Ready-to-print case files for the club

| | |
|---|---|
| Started | 2026-12-26 |
| Last updated | 2026-12-26 |
| Repo and part path | wr4vr-meshcore/print-files/heltec-v4-h1-plus-case/ |
| Status | Open |
| PRs | [10](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/pull/10) |
| Thread | Give club ready-to-print case files (WR4VR MeshCore project) |

## What started it

The Starter build sheet sent members to a designer's page with 13 case files. Chris asked for one place in the repo with only the front, rear and buttons, under names we choose.

## Context at the time

- One Heltec V4 handheld was built with these parts and closes flush.
- A V3 front had been used by accident earlier, because the V3 files don't say "v3" in their names.
- Claude could not open the Printables page, so Chris sent a screenshot of its license and the three files.

## What we considered

| Idea or option | Outcome | Why |
|---|---|---|
| Warn about file names in the build sheet | Dropped | It leaves the reader to find the right file |
| Host the three files here, renamed | Chosen | The license (CC BY-NC-SA 4.0) allows it with credit and no commercial use |
| Separate files for customizing | Dropped | The same front and rear files work: members add text in the slicer |
| Call the folder `heltec-v4-case` | Changed to `heltec-v4-h1-plus-case` | Leaves the plain name free for a case of our own design |
| Our own case design | Separate work | This one then stays as a second option. The club has not decided on either |

## Where we landed

The [H1+ case folder](../../print-files/heltec-v4-h1-plus-case/README.md) holds three files, the credit and the license. The [Starter build](../companion/starter.md) links straight to each file.

## Open questions and parked ideas

- Print a set from these copies and check that it closes flush and both buttons press. Then they become `v1.0.0`.
- The club still has to choose its standard case.

## What it produced

- [H1+ case folder](../../print-files/heltec-v4-h1-plus-case/README.md) and [idea brief](../../print-files/heltec-v4-h1-plus-case/idea-brief.md)
- [Starter build](../companion/starter.md) v0.3

## Related records

- [Hand over the exact files](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/docs/discussions/2026-12-26-hand-over-the-exact-files.md): the first half of this discussion, with its transcript, and the rule that came from it
- [Heltec V4 handheld as the Starter build sheet](2026-12-23-heltec-v4-starter-build-sheet.md)

## Looking back

None yet.

## Transcript

Picks up where the related record above ends. Messages about other work and personal plans are left out and marked.

**Claude**, 2026-12-26 15:49 ET

> Engineering-standards PR 28 is merged, so the new file rule is in effect.
>
> **Next step for the case files:** in your web browser, open the [case's Printables page](https://www.printables.com/model/1326866-h1-enhanced-h1-case-for-heltec-v3heltec-v4-by-muzi), scroll to the **License** section, and send me a screenshot or what it says here. I expect "Attribution, NonCommercial, ShareAlike". If it says anything else, we stop before adding files.
>
> [redacted: unrelated pull request]

**Chris**, 2026-12-26 15:52 ET

> reminder that the one I started with was a remix, so I have copy/pasted the license info and the original part

**Claude**, 2026-12-26 15:52 ET

> Good reminder. Since it's a remix, I'll check both licenses and make sure both designers get credit.
>
> The license text didn't come through, though; I only got your one sentence. Could you paste it again here in the project chat, along with the link to the original? A screenshot works too.

**Chris**, 2026-12-26 15:53 ET

> [attached: screenshot of the Printables page. The H1+ is under Creative Commons 4.0 International, Attribution, Noncommercial, Share Alike. The original, "H1 - Case for Heltec V3 running Meshtastic" by muzi.works, is listed as Attribution, Noncommercial, Share Alike.]

**Claude**, 2026-12-26 15:53 ET

> That's just what I needed. The remix and the muzi.works original both show Attribution, Noncommercial, Share Alike. We can share the three files with the club for free, as long as we credit both designers and keep the same license on them.
>
> Next I'll bring you the steps for getting me the three original files.

**Claude**, 2026-12-26 15:53 ET

> **Next step for the case files:** attach these three original STL files to a message here in the project chat. If they aren't on your computer, download them in your web browser from the [Printables files page](https://www.printables.com/model/1326866-h1-enhanced-h1-case-for-heltec-v3heltec-v4-by-muzi/files).
> - **V4 Case Front H1+ Bendable Antenna**
> - **V4 Case Rear H1+ Bendable Antenna**
> - **Buttons V1.2**
>
> Please send the untouched originals, not your personalized copies or the deeper lid. I'll rename them, check that the front is the 25 mm V4 one, and open the pull request.

**Chris**, 2026-12-26 15:54 ET

> ok, sure, we can keep this muzi one as a second option to the "club" one that we design (I would say it would have similar design elements as the other one you designed, just fitting the Heltec V4 with GPS and that 3,000mAh battery, with same antenna

**Claude**, 2026-12-26 15:55 ET

> Got it. The muzi-based case goes in now as the one members can print, and becomes the second option once our own design is ready.
>
> I made one naming change so the two never get mixed up. These files now start with `heltec-v4-h1-plus-case`, which leaves `heltec-v4-case` free for ours. I still need the three original files from my last message.

**Chris**, 2026-12-26 15:58 ET

> here are the original v4 front and rear for bendable antenna and the v12 buttons I used
>
> [attached: v4-case-front-h1-bendable-antenna.stl, v4-case-rear-h1-bendable-antenna.stl, buttons-v12.stl]

**Claude**, 2026-12-26 15:59 ET

> Got all three, thank you. I'll check that the front is the 25 mm V4 one, rename the files, and open the pull request for your review. They stay out of our own case design, so that one remains ours.
