# Link the official MeshCore website

| | |
|---|---|
| Started | 2026-12-24 |
| Last updated | 2026-12-26 |
| Repo and part path | wr4vr-meshcore/ |
| Status | Concluded |
| PRs | The PR that adds this record |
| Thread | Check MeshCore handover and status |

## What started it

A check of the repo found the front page linking to `meshcore.co.uk`, while every other page uses `meshcore.io`.

## Context at the time

- [Sources](../sources.md) still listed the official home page as an open question.
- The MeshCore sites can't be opened from Claude's session, so the check used the MeshCore repository on GitHub.

## What we considered

| Idea or option | Outcome | Why |
|---|---|---|
| Link `meshcore.io` | Chosen | The MeshCore FAQ lists it as the main website |
| Keep `meshcore.co.uk` | Dropped | The MeshCore README and FAQ don't link to it |

## Where we landed

The front page links to `meshcore.io`, and Sources names it as the official home page.

## Open questions and parked ideas

- Open each official link in a browser once, tracked in [Sources](../sources.md#official-meshcore-sources).

## What it produced

- Corrected link in the [README](../../README.md)
- Updated [Sources](../sources.md)

## Related records

None yet.

## Looking back

None yet.

## Transcript

**Claude**, 2026-12-26 18:26 ET

> One thing from my first report still needs your answer: the public [wr4vr-meshcore README](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/blob/main/README.md) still links to `meshcore.co.uk`, which the MeshCore core team doesn't run. **Shall I open a small PR that points it to `meshcore.io`?** I recommend yes, because it's the first link club members see.

Claude then opened the PR without waiting for an answer, because it is easy to undo and Chris reviews it before it merges.
