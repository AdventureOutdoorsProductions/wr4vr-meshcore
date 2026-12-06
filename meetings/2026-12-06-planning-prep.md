# WR4VR MeshCore Mesh — Planning Meeting Prep

2026-12-06 · Prepared by KQ4DLD

## Meeting goals

Leave the meeting with an agreed scope, a placement method, owners for each deliverable, and a target date for the club pitch.

Decisions to leave with:

- [ ] Phase 1 coverage area (which counties, which towns first)
- [ ] Standard repeater hardware: one "club standard" build vs. a few approved options
- [ ] Standard radio settings for the mesh (frequency preset, naming convention, admin passwords)
- [ ] Who owns: web page, repeater build doc, companion build doc, site survey, club pitch
- [ ] Rough budget per repeater and number of Phase 1 repeaters
- [ ] Target date to pitch the club and a tentative build-day month

## Agenda (about 90 minutes)

| # | Topic | Time | Outcome |
| --- | --- | --- | --- |
| 1 | Vision and coverage scope | 15 min | Phase 1 counties and priority towns |
| 2 | Repeater design and placement method | 20 min | Standard build + how we pick sites |
| 3 | WR4VR.org MeshCore page | 10 min | Page outline and owner |
| 4 | Repeater build process package | 15 min | Doc outline and owner |
| 5 | Companion build process package | 10 min | Doc outline and owner |
| 6 | Club pitch and build-day fundraising | 15 min | Pitch date, budget ask, rough timeline |
| 7 | Action items | 5 min | Owners and due dates |

## 1. Coverage scope

Start with a Phase 1 core around Villa Rica (Carroll and Douglas counties), then grow outward in phases rather than designing every county at once.

Possible phasing to react to:

| Phase | Area | Goal |
| --- | --- | --- |
| 1 | Villa Rica core: Carroll + Douglas | Reliable town coverage, 3 to 5 repeaters, prove the build |
| 2 | Ring counties: Paulding, Haralson | Link to Dallas, Hiram, Bremen, Tallapoosa |
| 3 | Outer ring: Polk, Heard, Coweta, south Cobb / west Fulton | Bridge to neighboring meshes |

Questions to discuss:

- Who is the mesh for: club members only, ARES/emergency comms, or the general public? (MeshCore runs license-free under FCC Part 15, so non-hams can join.)
- What does "covered" mean: handheld outdoors, handheld indoors, or fixed home nodes?
- Are there existing MeshCore or Meshtastic groups nearby (Atlanta metro, Carrollton, West Georgia) to link with or coordinate settings with?
- Should we serve events (Field Day, parades, races) with a portable repeater kit?
- Do we want a club room server (shared message board) and where would it live?

## 2. Repeater design and placement

Pick one club-standard repeater build so every kit is identical to build, configure and support; the SenseCAP Solar Node P1 + 5.8 dBi fiberglass antenna already on order can be the prototype.

**Design elements to agree on**

| Element | Options to discuss | Notes |
| --- | --- | --- |
| Radio board | SenseCAP Solar P1, RAK4631 WisBlock, Heltec V3/V4, Heltec T114 | nRF52 boards (RAK, P1, T114) draw far less power than ESP32 boards |
| Power | Solar + battery, or mains with battery backup | Size for several cloudy winter days |
| Antenna | 5.8 dBi fiberglass vs. higher gain | Higher gain = flatter beam; hilltops may not need it |
| Feedline | Short low-loss coax, or radio at the antenna | Loss at 915 MHz adds up fast |
| Enclosure | IP65+ box, vents, UV-rated | Plan for heat in Georgia summers |
| Mounting | Tower, roof, mast, tree | Lightning grounding and surge protection |
| Remote admin | Admin password, remote CLI over LoRa | Avoid site visits for config changes |

**Standard mesh settings** (verify current MeshCore defaults before locking in)

- One radio preset for the whole mesh (US/Canada recommended preset) so all nodes talk
- Naming convention, e.g. `WR4VR-RPT-<town>-<site>`
- Advert interval, flood/hop limits, and a shared admin password policy

**How to pick sites**

1. List candidate high points: water towers, church steeples, member towers, hilltop homes, fire stations, businesses.
2. Run coverage predictions for each (Meshtastic Site Planner, Radio Mobile, or HeyWhatsThat for line of sight).
3. Check repeater-to-repeater line of sight; the backbone links matter more than handheld coverage.
4. Field test with a portable repeater on a mast before committing a permanent install.
5. Get written host permission and record access, power and contact details for each site.

Question: does the club already have tower or site relationships from the 2 m/70 cm repeaters we can reuse?

## 3. WR4VR.org MeshCore page

One landing page on WR4VR.org that links out to the build docs, so the docs can be updated without touching the site.

Proposed sections:

1. What MeshCore is, in two paragraphs (off-grid text messaging over LoRa, no license needed)
2. Coverage map: current repeaters and planned sites
3. Get started: pick a companion device, install the app, join with the club settings
4. Example companion builds (links to the companion build doc)
5. Host or sponsor a repeater: what we need from a site host, how to volunteer
6. Build a repeater (links to the repeater build doc)
7. Club settings: radio preset, channels, naming convention
8. Events and contacts: build days, net/meetup times, who to ask

Questions: who maintains WR4VR.org today, and where should the build docs live (club Google Drive, GitHub, or pages on the site)?

## 4. Repeater build process package

One versioned document per standard build, written so a club member with no MeshCore experience can follow it on build day.

| Section | What it covers |
| --- | --- |
| BOM | Board, antenna, coax/adapters, enclosure, solar panel, battery, charge controller, mount hardware, grounding/surge, labels; part numbers, sources, cost each |
| Assembly | Step-by-step with photos; torque and weatherproofing (self-amalgamating tape, drip loops) |
| Firmware and config | Flash MeshCore repeater firmware, set name, preset, admin password, location, advert interval; a config checklist to sign off |
| Bench test | Power draw, advert heard by a companion, remote admin works |
| Placement and install | Site checklist, antenna height, grounding, host agreement, photos and GPS logged |
| Troubleshooting | Not heard, not repeating, battery draining, can't log in remotely, bad SWR/antenna |
| Maintenance | Inspection schedule, firmware update process, battery replacement, site contact log |

Idea: keep a simple repeater inventory (name, site, host contact, install date, firmware version, last check) so the mesh stays supportable as it grows.

## 5. Companion build process package

Offer two or three tiers so newcomers can start cheap and grow, each with its own short build sheet.

| Tier | Example hardware | Who it suits |
| --- | --- | --- |
| Starter | Heltec V3/V4 in a 3D-printed case, paired to a phone | Lowest cost, tinkerers |
| Pocket | Seeed T1000-E or a RAK WisMesh Tag | Ready-made, rugged, long battery |
| Standalone | LilyGO T-Deck (keyboard + screen) | Works without a phone, good for EmComm |
| Home base | Companion on a rooftop or attic antenna | Fills coverage gaps at members' homes |

Each build sheet covers: BOM with costs and sources, flashing companion firmware, pairing the MeshCore phone app, joining club channels, basic usage (DMs, channels, adverts, path), troubleshooting (can't pair, no contacts heard, battery life), and safety notes.

Question: could the club print cases in-house for the starter tier to bring cost down?

## 6. Club pitch and repeater build day

Pitch the club once the design is drafted and the prototype repeater is on the air, so members see a working node rather than an idea.

**Pitch outline (10 minutes at a club meeting)**

1. The problem it solves: off-grid text messaging for EmComm, events and everyday use
2. Live demo: send a message across the prototype repeater
3. The plan: coverage map, Phase 1 sites, standard build
4. The ask: funding for N repeater kits plus volunteers for build day and installs
5. How members can join: companion builds and hosting a repeater

**Funding ideas to discuss**

- Club treasury line item for Phase 1 kits
- Sponsor-a-repeater: a member, family or local business funds one kit and gets credit on the web page
- Hamfest table or raffle proceeds
- Grants or support from county EMA / CERT if the mesh supports emergency comms

**Build day format**

Stations for assembly, flashing and configuration, bench test, and install prep; each kit leaves labeled, tested and logged in the inventory. Installs follow on scheduled weekends with a two-person team per site.

Question: what is a realistic Phase 1 budget per repeater kit to put in the pitch?

## Action items

Fill in owners and dates before leaving the meeting.

| Action | Owner | Due |
| --- | --- | --- |
| Get the prototype repeater (SenseCAP P1 + 5.8 dBi) on the air and field tested |  |  |
| List candidate high-point sites for Phase 1 |  |  |
| Run coverage predictions for candidate sites |  |  |
| Lock standard radio settings and naming convention |  |  |
| Draft repeater build doc (BOM first) |  |  |
| Draft companion build sheets |  |  |
| Draft WR4VR.org MeshCore page and contact the site maintainer |  |  |
| Build the club pitch and pick a club meeting date |  |  |
| Check for nearby MeshCore groups to coordinate with |  |  |
