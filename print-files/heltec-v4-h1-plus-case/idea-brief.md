# Idea brief: Ready-to-print Heltec V4 case files for the club

| | |
|---|---|
| Status | Approved (Chris, 2026-12-26). Customizing section and the H1+ folder name added after approval |
| Date | 2026-12-26 |
| Size | Small |
| Idea issue | None yet. |

## The idea

One folder in the public `wr4vr-meshcore` repo holds the three files a member needs to print the Starter (Heltec V4) case: front, rear and buttons, under names we choose. The build sheet links straight to them.

## Why

The designer's page has 13 files covering several versions, and the V3 files don't say "v3". Picking the wrong front has already cost a print and a redesign. Giving members the right three files removes the choice, so no warning is needed.

## Goals

- Exactly three files to download, with no GitHub account needed.
- Names that say what the part is and which board it fits.
- One named starting file each for customizing the front and the rear.
- Clear credit to both designers, and their license followed.

## Non-goals

- Changing the case. The files are exact copies with new names.
- V3 or other antenna versions.
- The personalized copies with names and phone numbers. Those never go in the repo.
- Making this the club's official case. That stays a proposal until the club decides.

## Done when

- [ ] The three files match the designer's originals exactly
- [ ] The front measures 25 mm tall
- [ ] Someone signed out of GitHub can download all three from the build sheet
- [ ] A set printed from the repo's own files closes flush on a V4 with the battery in, and both buttons press
- [ ] The README shows the credit, the license and the original file names

## Approach

**Location:** `wr4vr-meshcore/print-files/heltec-v4-h1-plus-case/`, with a README and a `release/` folder that holds only the three files. `configs/README.md` currently reserves a spot for these, so that line changes to point here.

| Our file name | Designer's file |
|---|---|
| `heltec-v4-h1-plus-case-v0.1.0-front.stl` | V4 Case Front H1+ Bendable Antenna |
| `heltec-v4-h1-plus-case-v0.1.0-rear.stl` | V4 Case Rear H1+ Bendable Antenna |
| `heltec-v4-h1-plus-case-v0.1.0-buttons.stl` | Buttons V1.2 |

The names follow our file naming standard. The version is ours, so we can tell members if a file ever changes. They start at `v0.1.0` and become `v1.0.0` once a set printed from these copies fits.

**What members will read:** "Print these three files." Then, for anyone who wants their name or call sign on it:

| To customize | Start with |
|---|---|
| The front | `heltec-v4-h1-plus-case-v0.1.0-front.stl` |
| The rear | `heltec-v4-h1-plus-case-v0.1.0-rear.stl` |

These are the same files members print, so there is still nothing to choose between. A member adds text to one in their slicer. The designer's page lists only STL files, no editable CAD. The license allows customized copies; anyone who shares one has to credit the designers, say what changed and keep the same license.

**License:** Creative Commons Attribution-NonCommercial-ShareAlike (CC BY-NC-SA). It allows us to copy, rename and share the files if we credit the designers, keep the same license and don't use them commercially.

| Design | Designer | Where the license was read |
|---|---|---|
| H1+ case ([Printables 1326866](https://www.printables.com/model/1326866-h1-enhanced-h1-case-for-heltec-v3heltec-v4-by-muzi)) | vascosim | The Printables page, from a screenshot Chris sent on 2026-12-26: CC BY-NC-SA 4.0 |
| Original H1 case it was made from | muzi.works | [Designer's MakerWorld page](https://makerworld.com/en/models/160873): CC BY-NC-SA 4.0 |

**Credit in the README:** both designers by name, links to both models and the license, "files renamed, not changed", and a note that neither designer endorses the club. It also says this folder is **not** under the repo's MIT license.

**Our own standard had to change first** (merged 2026-12-26 in [engineering-standards PR 28](https://github.com/AdventureOutdoorsProductions/engineering-standards/pull/28)). [Design and Output Files](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/output-files.md) rule 6 said never to put a non-commercial file in a public repo, and it named `wr4vr-meshcore`. Proposed new wording:

> Never put an unverified file in a public repo. A non-commercial (NC) file may go in a public repo only when its license allows sharing, the use is non-commercial, Chris has approved it, and the folder's README gives the credit and the license.

**Build sheet changes:** the Files row, the parts list and step 1 link to our three files. The "names start with `v4-`" checks go away. The 25 mm height check stays as a quick confirmation.

**Order of work:**

1. Pull request for the standard. Chris merges it.
2. Chris checks the license on the Printables page and supplies the three original files.
3. Pull request with the files, README and build sheet changes, plus a one-line pull request for the output index.

## Risks and safety

- **No selling.** Members can print the case for themselves and each other. The club shouldn't sell printed cases, including as a fundraiser, without asking the designers.
- **License differs on the Printables page.** Then the files don't go in. The closest alternative is direct links to the designer's three files, or asking the designer for permission.
- **LiPo battery:** a wrong or badly printed half can squeeze the battery. The flush-close check and the build sheet's safety section cover this.

## Rough budget and parts

No purchases. Filament for one test print.

## Open questions

- **Which screw does the page call for?** It says M3 x 14 for the V4, but the bench found that 14 mm barely catches and 16 mm fits. Recommended: keep M3 x 16, as the build sheet says now.
