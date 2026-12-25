# Naming conventions

| | |
|---|---|
| Status | Draft v0.1, proposed. Club to confirm. |
| Last reviewed | 2026-12-06 (part updated 2026-12-23) |
| Applies to | Every named thing in the WR4VR mesh: radios, sites, channels, kits, files and records |

## Purpose

Names are how people find things on the map, in the app, in the inventory and in this repository. If everyone follows the same pattern, a member can tell what a radio is, who runs it and roughly where it is, just from its name.

This page is the single home for naming rules. Other docs link here.

## Rules that apply to every name

1. **Never put personal details in a name.** No host names, street addresses, phone numbers or last names. Radio names are broadcast over the air and shown on public maps, and this repository is public.
2. **Letters, digits and hyphens only.** No spaces, emoji or special characters. MeshCore counts names in bytes, and emoji take several bytes each ([MeshCore CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md), `set name`).
3. **Hyphens separate the parts.** Inside a part, run words together with a capital letter at the start of each word (`VillaRica`, not `Villa-Rica` or `villa_rica`).
4. **Never reuse a name.** When a repeater is retired or moved to a new site, its old name stays retired. The [inventory](../../inventory/repeaters.csv) keeps the history.
5. **Dates are always `YYYY-MM-DD`** (for example `2027-03-14`). They sort correctly and nobody confuses month and day.
6. **Pick the name before you build.** Write it on the kit checklist and the inventory first, then type it into the radio.

## Quick reference

| Thing | Pattern | Example |
|---|---|---|
| Club repeater | `WR4VR-RPT-<town>-<site>` | `WR4VR-RPT-VillaRica-1` |
| Club room server (if the club runs one) | `WR4VR-BBS-<town>-<site>` | `WR4VR-BBS-VillaRica-1` |
| Club test or spare radio | `WR4VR-TST-<nn>` | `WR4VR-TST-01` |
| Club-owned companion (demo or loaner) | `WR4VR-CMP-<nn>` | `WR4VR-CMP-03` |
| Member's own companion | `<callsign or first name>-<role>` (suggested) | `Sam-Handheld` |
| Site code | `<town>-<site>` | `VillaRica-1` |
| Club channel | `WR4VR` or `WR4VR-<purpose>` | `WR4VR-Test` |
| Build day kit | `KIT-<YYYY>-<nn>` | `KIT-2027-04` |
| Password manager entry | The radio's exact name | `WR4VR-RPT-VillaRica-1` |
| Files in this repository | lowercase, hyphens, site code or board first | `villarica-1-prediction.png` |

Each one is explained below.

## Club radios

### Pattern

```
WR4VR-<role>-<town>-<site>
```

| Part | Meaning | Rules | Examples |
|---|---|---|---|
| `WR4VR` | Club call sign, so anyone can see it's a club radio | Always exactly `WR4VR` | `WR4VR` |
| `<role>` | What the radio does | Always 3 capital letters, from the [role table](#role-codes) | `RPT` |
| `<town>` | Nearest town | **9 characters or fewer.** Use the [town code table](#town-codes). | `VillaRica`, `Carrolltn` |
| `<site>` | Which site in that town | **3 characters or fewer.** Unique within the town. Never the host's name. | `1`, `2`, `N`, `WT` |

### Why these limits

MeshCore allows an advertised name of up to **23 bytes** when the radio also sends its location, and 31 bytes without location. A longer name is cut off ([MeshCore CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md), `set name`). Club repeaters send their location, so 23 is the limit:

| Part | Characters |
|---|---|
| `WR4VR-` | 6 |
| `RPT-` | 4 |
| `<town>` | up to 9 |
| `-` | 1 |
| `<site>` | up to 3 |
| **Total** | **up to 23** |

**Check:** count the characters of the full name before you type it into the radio. It must be **23 or fewer**.

### Role codes

| Code | Role | MeshCore firmware type |
|---|---|---|
| `RPT` | Repeater | Repeater |
| `BBS` | Room server (a message board that stores posts for people who were offline; the MeshCore FAQ calls it "a simple BBS server", section 1.2.5) | Room Server |
| `TST` | Club test or spare radio, any firmware, used on the bench or for field tests | Any |
| `CMP` | Club-owned companion (demo unit or loaner) | Companion |

Test radios and club companions don't belong to a town, so they use a 2-digit number instead: `WR4VR-TST-01`, `WR4VR-CMP-01`.

Need a new role? Add a 3-letter code to this table first, in a pull request.

### Site part

- Use a number for the first sites in a town: `1`, `2`, `3`.
- Or use a short letter code when it helps people picture the spot: `N` (north side), `WT` (water tower), `HS` (high school). Don't use a host's name or initials.
- Once used, a site code is never given to a different site in that town.

### Town codes

Use the town's full name when it fits in 9 characters. When it doesn't, use the short form below. **These codes are proposed; the club should confirm them.** Add new towns here before using them.

| Town | Code | Notes |
|---|---|---|
| Villa Rica | `VillaRica` | Phase 1. Villa Rica straddles Carroll and Douglas counties; record the actual county in the inventory. |
| Carrollton | `Carrolltn` | Phase 1 |
| Temple | `Temple` | Phase 1 |
| Bowdon | `Bowdon` | Phase 1 |
| Whitesburg | `Whitesbrg` | Phase 1 |
| Douglasville | `Douglasvl` | Phase 1 |
| Lithia Springs | `LithiaSpr` | Phase 1 |
| Dallas | `Dallas` | Phase 2 |
| Hiram | `Hiram` | Phase 2 |
| Bremen | `Bremen` | Phase 2 |
| Buchanan | `Buchanan` | Phase 2 |
| Tallapoosa | `Tallapoos` | Phase 2 |
| Cedartown | `Cedartown` | Phase 3 |
| Rockmart | `Rockmart` | Phase 3 |
| Franklin | `Franklin` | Phase 3 |
| Newnan | `Newnan` | Phase 3 |
| Austell | `Austell` | Phase 3 |
| Powder Springs | `PowderSpr` | Phase 3 |
| Mableton | `Mableton` | Phase 3 |

TBD — verify: which towns the club actually needs codes for, and which county each candidate site is in. The town is the **nearest town to the site**, not where the host lives.

### Examples

| Name | Length | OK? |
|---|---|---|
| `WR4VR-RPT-VillaRica-1` | 21 | Yes |
| `WR4VR-RPT-Carrolltn-WT` | 22 | Yes |
| `WR4VR-RPT-Douglasvl-2` | 21 | Yes |
| `WR4VR-BBS-VillaRica-1` | 21 | Yes |
| `WR4VR-TST-01` | 12 | Yes |
| `WR4VR-RPT-Douglasville-1` | 24 | **No**: town is longer than 9 characters; use `Douglasvl` |
| `WR4VR-RPT-VillaRica-Smith` | 25 | **No**: too long, and uses a person's name |
| `WR4VR Repeater 1` | — | **No**: spaces, and no town or site |

## Members' own companions

Your companion's name is shown to everyone on the mesh, so it is up to you. Suggested pattern:

```
<callsign or first name>-<role>
```

Examples: `Sam-Handheld`, `Sam-Pocket`, `Sam-Home`.

- Name the radio for its **role** (what it is for), not its board model. The name still makes sense after you swap the board.
- Using your call sign helps other club members recognize you. You don't need a ham licence to use MeshCore, so a first name or nickname is fine.
- Don't use your full name, address or anything that pins down where you live.
- Don't start your name with `WR4VR-`. That prefix is reserved for club radios.

TBD — verify: whether the club wants to recommend this format.

## Site codes

A **site code** identifies a location in the inventory and in files, without naming the host or giving the address.

```
<town>-<site>
```

- It is the end of the repeater's name: site `VillaRica-1` gets repeater `WR4VR-RPT-VillaRica-1`.
- Give a candidate site its code as soon as you add it to [`candidate-sites.csv`](../../inventory/candidate-sites.csv). If it becomes a repeater site, the code doesn't change.
- If a candidate site is dropped, its code isn't reused.
- Host details (name, contact, address) live only in the club's private records, filed under the site code.

## Channels

Channel names are seen by everyone who joins the channel.

| Channel | Name | Purpose |
|---|---|---|
| Main club channel | `WR4VR` | Everyday club chat |
| Test channel | `WR4VR-Test` | Testing radios, field tests and build days, so test messages stay off the main channel |
| Net channel (if the club runs nets) | `WR4VR-Net` | Scheduled check-in nets |

- The default **Public** channel keeps its MeshCore name. Don't rename it.
- Private channel **keys** are never written in this repository (see [Using the mesh](../companion/usage.md#channels)). Names are fine.
- TBD — verify: which channels the club creates, and whether MeshCore limits channel name length.

## Build day kits

```
KIT-<YYYY>-<nn>
```

Example: `KIT-2027-04` is the fourth kit at the 2027 build day. Write the kit number on the box and on its [kit checklist](../build-day/plan.md#kit-checklist). The kit number is only for the day; once the repeater is named, the repeater name is what matters.

## Physical labels

Every club radio carries a weatherproof label with:

- The radio's name, for example `WR4VR-RPT-VillaRica-1`
- `WR4VR club equipment`
- `wr4vr.org`

No personal phone numbers or emails on the label.

## Password manager entries

- Title each entry with the radio's exact name, for example `WR4VR-RPT-VillaRica-1`, so it is easy to find.
- Retired radios: move the entry to an archive folder; don't delete it.
- Passwords never go in this repository. See [Standard settings](standard-settings.md#admin-password-policy).

## Files in this repository

Repository files and folders are **lowercase**, with hyphens between words, following the [AOP naming conventions](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/naming-conventions.md).

| File | Pattern | Example | Folder |
|---|---|---|---|
| Coverage prediction image | `<site-code>-prediction.png` | `villarica-1-prediction.png` | [`diagrams/`](../../diagrams/README.md) |
| Field test results | `<site-code>-fieldtest-<YYYY-MM-DD>.csv` | `carrolltn-wt-fieldtest-2027-02-20.csv` | [`inventory/`](../../inventory/README.md) TBD — verify folder |
| Repeater command list | `<board>-<role>.txt` | `sensecap-solar-repeater.txt` | [`configs/`](../../configs/README.md) |
| Photo (when one is committed) | `<site-code or radio name>-<YYYY-MM-DD>-<nn>.jpg` | `villarica-1-2027-03-14-01.jpg` | Next to the doc that uses it |
| Doc pages | short topic, lowercase, hyphens | `site-selection.md` | `docs/` |

## Git branches and commits

Follow the [AOP naming conventions](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/naming-conventions.md):

- Branches: `<type>/<short-topic>`, for example `docs/naming-conventions` or `fix/standard-settings-preset`.
- Commit messages: Conventional Commits, for example `docs(network): add town codes for Paulding`.

## Changing a convention

1. **On the GitHub website**, open a pull request that changes this page.
2. Explain why in the pull request description.
3. Once merged, rename existing radios only if the old names cause real confusion. Renaming a repeater means everyone sees a "new" radio on their map.
