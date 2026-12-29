# Node families (first draft for club feedback)

| | |
|---|---|
| Status | **Draft v0.1 for discussion.** Nothing here is decided. It is a first stab for the club to pull apart. |
| Last reviewed | 2026-12-07 (part updated 2026-12-26) |
| Applies to | Every kind of MeshCore radio the club plans, builds, kits or recommends |
| Firmware checked | MeshCore v1.19.0 (released 2026-12-03) |

## Purpose

The club will need several kinds of radios: big tower repeaters, easier-to-reach repeaters, members' home repeaters, radios in cars, and the personal devices people carry. This page sorts them into a small set of **node families**, so that:

- everyone uses the same names for the same things,
- the club buys and stocks as few different boards as possible (economies of scale, spares, kits),
- docs, build days and support only have to cover a short list of builds,
- each family has clear **tiers** (a better antenna, better power, or an amplifier) instead of a new board.

Questions for the club are numbered **Q1, Q2, ...** so feedback can point at them. They are collected in [Questions for the club](#questions-for-the-club).

## The big idea: one radio core, few boards

**Proposal:** every club-recommended node uses the same radio core, a **Nordic nRF52840** processor with a **Semtech SX1262** LoRa radio. Families differ in antenna, power, enclosure and GPS, not in the core.

Why this core:

| Reason | Detail |
|---|---|
| Low power | nRF52840 boards idle at a small fraction of what ESP32 boards draw, which is what makes solar repeaters and long-lasting handhelds work. TBD — verify with bench current measurements on our own builds. |
| Already the backbone choice | The [backbone standard](../repeater/backbone-standard.md) already picked nRF52840 + SX1262 (SenseCAP P1 or RAK4631). |
| One way to flash | nRF52840 boards update by drag-and-drop (UF2) or the web flasher, the same steps for every family. |
| Broad MeshCore support | The MeshCore FAQ (sections 1.2.1 and 7.3) lists many nRF52840 boards: RAK4631, Heltec T114, Seeed T1000-E, Wio Tracker L1, RAK WisMesh Tag, Seeed XIAO nRF52840. |

**The one DIY board:** a **RAK4631 WisBlock** core on a WisBlock base board. It is modular: the same core takes a GPS module, sits on a solar-ready base, and fits RAK's enclosures. One board to stock, one build to teach, and it covers repeaters, handhelds and home bases.

**Ready-made exceptions:** where a ready-made device is smaller, cheaper or tougher than anything a member could build (pocket devices, tags, the solar node), the club recommends it rather than a DIY kit. They still use the nRF52840 core, so firmware steps and power behaviour match.

**ESP32 boards (Heltec V3/V4, T-Deck):** still welcome on the mesh, and the current [Starter build](../companion/starter.md) uses them. The proposal is that the club doesn't build **kits** on them, because they draw more power. **Q1:** does the club agree to make nRF52840 the kit standard?

## Proposed families at a glance

Names are proposals. See [Naming](#naming-what-we-call-these) for the reasoning and alternatives.

### Infrastructure (repeaters)

| # | Proposed name | Was (gut name) | One-line job | Who owns it | Cost target |
|---|---|---|---|---|---|
| R1 | **Backbone repeater** | Core backbone repeater | Links towns and counties from towers and other high sites that are hard to reach | Club | about $500 |
| R2 | **Community repeater** | Secondary backbone repeater | Fills coverage between backbone sites, at places the club can reach and fix easily | Club | about $250 |
| R3 | **Home repeater** | Personal stationary repeater | A member's own fixed repeater at home or on their land, extending local coverage | Member | about $100 to $200 |
| R4 | **Canopy repeater** *(proposed addition)* | — | A fixed repeater hoisted into a treetop on a rope, built to be lowered for service | Member or club | about $100 to $250 |
| R5 | **Roving repeater** | Personal mobile repeater | A repeater in a vehicle or on a tripod, for events, outings, search and emergencies | Member or club | about $100 to $200 |

### Personal (companions)

| # | Proposed name | Was (gut name) | One-line job | Cost target |
|---|---|---|---|---|
| C1 | **Handheld** | Handheld companion | Walkie-talkie style: best on-foot range, good battery, pairs with your phone (screen optional) | about $60 to $120 |
| C2 | **Pocket** | Pocket companion | Small enough for a pocket or keyring; pairs with your phone | about $40 to $80 |
| C3 | **Tag** | Gear/equipment companion | A tiny, long-life device on gear, a pack or a vehicle, so you can find it | about $25 to $50 |
| C4 | **Home base** *(proposed addition)* | — | A companion at home on an attic or roof antenna; doesn't repeat | about $60 to $150 plus antenna |

All cost targets are **targets for discussion, not quotes**. Check real prices on the day of ordering. **Q2:** are these the right targets?

## Family details

Every family is described with the same attributes, so gaps are easy to spot:

| Attribute | What it answers |
|---|---|
| Job | What the node is for |
| Owner and access | Who pays, who maintains it, how easy it is to reach |
| Board | Which board, from the shared core |
| Firmware role | Repeater, Companion (Bluetooth or USB), Room Server |
| Radio power | `set tx` (see [backbone standard](../repeater/backbone-standard.md#power-limits-fcc-part-15)) |
| Antenna | Type and mounting |
| Power | Mains, USB, battery, solar |
| Enclosure | Rating and mounting |
| GPS | Yes or no, and which module |
| Location in adverts | Fixed (typed in), live (GPS), or none |
| Tiers | What the Good / Better / Best upgrades are |
| Kit-able | Can the club bundle it for a build day? |

### R1 Backbone repeater

| Attribute | Proposal |
|---|---|
| Job | Long links between backbone sites: towers, tall buildings, hilltops |
| Owner and access | Club-owned. Hard to reach: a climber, a host appointment, or a lift. Visits are rare and costly, so **reliability beats cost**. |
| Board | SenseCAP Solar Node P1 (interim) or RAK4631 on a RAK19007 base. RAK High Power kit only after the side-by-side test ([backbone standard](../repeater/backbone-standard.md#decision)). |
| Firmware role | Repeater |
| Radio power | `set tx 21` on the USA 62.5 kHz preset |
| Antenna | Rokland 5.8 dBi (6 dBi or less), N-type, low-loss coax, surge arrestor |
| Power | **Tower power design:** solar panel, Victron SmartSolar 75/10 MPPT (its load output disconnects on low battery), 12.8 V 12 Ah LiFePO4 with low-temperature charge cutoff, Mean Well DDR-15G-5 (DIN-rail 12 V to 5 V converter). TBD — verify against the backbone test shopping list. |
| Enclosure | IP65 or better, UV-rated, vented, with a grounded mast bracket |
| GPS | **No.** Location is typed in once (`set lat` / `set lon`, MeshCore FAQ section 3.2) |
| Location in adverts | Fixed |
| Tiers | Good: P1 as-is with a better antenna. Better: RAK4631 build on the tower power system (days of reserve, cold-safe charging). Best: the same, plus the High Power kit **only if** the club adopts a 500 kHz preset or Part 97 links |
| Kit-able | Partly. Electronics can be pre-built and bench-tested at a build day; installs are a separate crew job |

### R2 Community repeater

| Attribute | Proposal |
|---|---|
| Job | Fill gaps between backbone sites and give towns good street-level coverage |
| Owner and access | Club-owned, at sites the club can reach in an afternoon with a ladder: a church roof, a member's tall tree line, a fire station, a water tower fence. **Q3:** does the club want R2 to be club-owned, or member-hosted and club-supported? |
| Board | Same as R1: RAK4631 on RAK19007, or SenseCAP P1 |
| Firmware role | Repeater (a few can run Room Server for local message boards) |
| Radio power | `set tx 21` |
| Antenna | Same antenna as R1 where possible, so spares are shared |
| Power | Good: the P1's own solar and cells. Better: a smaller version of the tower design, 12 V LiFePO4 with an MPPT and a 12 V to 5 V converter. Because the site is easy to reach, budget converters (for example DROK buck modules) are acceptable here; R1 uses rated industrial parts because a failure there costs a tower climb. Mains-powered sites can use a quality 5 V supply with a small backup battery. |
| Enclosure | IP65, same family of boxes as R1 |
| GPS | No |
| Location in adverts | Fixed |
| Tiers | Good: P1. Better: RAK4631 with 12 V battery and MPPT. Best: Better plus a mast-mounted antenna and N-type surge arrestor |
| Kit-able | **Yes.** This is the most natural build-day kit |

### R3 Home repeater

| Attribute | Proposal |
|---|---|
| Job | A member's own repeater at home, a farm or a cabin. Extends coverage where members live. |
| Owner and access | Member-owned and member-maintained. Easy access. |
| Board | SenseCAP Solar Node P1 (ready-made, solar, no build), or the R2 RAK4631 kit |
| Firmware role | Repeater |
| Radio power | `set tx 21`, same as club repeaters |
| Antenna | Good: the P1's own antenna. Better: an external 5.8 dBi antenna on a short mast |
| Power | Solar (P1) or USB from the house |
| Enclosure | The P1's own enclosure, or the R2 box |
| GPS | **No.** Location typed in, and **rounded** so it doesn't pin down a member's house. **Q4:** should the club set a rounding rule (for example 2 decimal places, about 1 km)? |
| Location in adverts | Fixed, rounded |
| Tiers | Good: P1 on a pole. Better: P1 with external antenna higher up. Best: R2 build with 12 V battery |
| Kit-able | Yes (as a "buy a P1, here's the mount" recipe, or the R2 kit) |
| Rules | Must use the club's [standard settings](standard-settings.md) and register in the inventory so the planning team can see coverage. **Q5:** does a member repeater need club sign-off, or just the settings? |

### R4 Canopy repeater (proposed addition)

Suggested by a club member: a repeater pulled up into a treetop on a rope or cable. It sits between a Home repeater (fixed, stays put) and a Roving repeater (self-contained, built to be handled). Trees are often the highest point a member has, and a hoisted unit needs no roof work, no mast and no tower.

**Why a separate family and not a Home variant:** the electronics are the same as R3, but almost everything a builder or kit has to get right is different: the shape, the hoist, the solar layout, how it is serviced and how it is protected. Those are exactly the things a family's build sheet and kit cover. **Q12:** does the club agree it is its own family, or would it rather treat "canopy" as a mounting option for Home and Community repeaters?

| Attribute | Proposal |
|---|---|
| Job | Get a repeater high at a home, farm, camp or park where a tree is the tallest thing around |
| Owner and access | Usually member-owned (Home), sometimes club-owned at a Community site. Reached from the ground by lowering it on its rope, **not** by climbing |
| Board | Same as R3: RAK4631 on RAK19007, or a SenseCAP P1 adapted to hang |
| Firmware role | Repeater |
| Radio power | `set tx 21` |
| Antenna | Vertical, hanging below or standing above the body, clear of branches. Built into the unit so there is no coax running down the trunk |
| Shape | Tall and narrow, so it rises through branches without snagging. Top lifting eye, a bottom tether point, the antenna on the long axis |
| Hoist | A throw line or arborist rope over a high, healthy branch, ideally through a pulley on a tree-friendly sling, with the line tied off at the base. Lowering it for service takes minutes. A light bottom tether stops it spinning and swinging into branches |
| Solar | Canopy light comes from changing directions, so panels face **several ways** (for example three or four small panels around the body) instead of one panel facing south. Size the battery for several cloudy, shaded days. Check summer (leaves on) and winter (leaves off) |
| Power | Self-contained: built-in cells, or the **Community-level** option (small 12 V LiFePO4, MPPT and a 12 V to 5 V converter) with no cable to the ground. Budget converters such as DROK buck modules are fine here |
| Hardening | **Community grade, not Backbone grade.** It can be lowered and fixed in minutes, so it doesn't need the industrial parts and extra reserve that a tower site needs |
| Enclosure | IP65, UV-rated, a light colour to limit heat, sealed against insects, and hard to chew (squirrels) |
| GPS | No. Location typed in once and rounded, as for R3 |
| Location in adverts | Fixed, rounded |
| Tiers | Good: P1 on a hoist line. Better: purpose-built canopy body with multi-direction solar. Best: Better plus a pulley sling, bottom tether and a bigger battery |
| Kit-able | Yes, once a body design is proven. A good candidate for a 3D-printed or PVC-pipe body |

Things a Canopy build sheet must cover:

| Topic | Proposal |
|---|---|
| Service | Always lower it on its rope; nobody climbs to fix it. Check the rope and sling at every service visit, since ropes wear and UV-age |
| Sway | Wind swings the unit. Tether the bottom, hang it clear of branches, and expect a slightly varying signal on windy days |
| Leaves | Wet leaves soak up 915 MHz signal. Get the antenna **above** the canopy if the tree allows, not inside it |
| Tree health | No nails, screws or wire wrapped around branches. Use wide slings that don't cut bark, and pick a healthy branch |
| Permission | Written permission from the landowner, and follow park or public land rules. Never on utility poles or near power lines |
| Lightning | Tall trees attract strikes. Keep the unit self-contained with no metal path to the ground or the house, use non-conductive rope, and accept that a strike may destroy it. Keep the cost low for that reason |
| Safety | Never throw a line near overhead power lines. Stand clear when raising or lowering. TBD — verify a safe working load for the rope and sling |

### R5 Roving repeater

| Attribute | Proposal |
|---|---|
| Job | A repeater that goes where it's needed: in a vehicle, or on a tripod or a mast at a field day, public-service event, search or emergency |
| Owner and access | Member-owned, plus one or two club-owned go-kits |
| Board | RAK4631 on a RAK19007 base, with the club's standard GPS module. Ready-made car repeaters (for example a magnet-mount unit) are fine if they run official MeshCore firmware |
| Firmware role | Repeater |
| Radio power | `set tx 21` |
| Antenna | Magnet-mount 915 MHz antenna on the roof (vehicle), or a 5.8 dBi on a tripod mast (go-kit) |
| Power | Vehicle 12 V through a fused, automotive-rated 12 V to 5 V converter (car electrical systems have voltage spikes), plus a small battery so it survives engine start. Go-kit: a 12 V battery box |
| Enclosure | Weather-resistant box; nothing loose in the cabin |
| GPS | **Yes, the only repeater family with GPS.** Firmware commands: `gps on`, `gps advert share` (live location in adverts) or `gps setloc` (save the current spot once parked) |
| Location in adverts | Live or set-on-arrival |
| Tiers | Good: magnet-mount repeater, no GPS. Better: RAK4631 + GPS + roof antenna. Best: go-kit with tripod mast, 12 V battery and both antennas |
| Kit-able | Yes, as a club go-kit |
| **Caution** | A repeater that moves can **break routes**. Other radios learn paths through it, and those paths stop working when it drives away (MeshCore FAQ section 5.3). **Proposal:** R5 repeats when **parked or deployed**, and acts as a companion while driving. **Q6:** does the club agree? This is why the proposed name is "roving" rather than "mobile". |

### C1 Handheld

| Attribute | Proposal |
|---|---|
| Job | Best on-foot range. Hiking, events, emergencies. Pairs with your phone. |
| Board | Ready-made: Seeed Wio Tracker L1 or L1 Pro (nRF52840 + SX1262 + GPS, small screen). DIY kit: RAK4631 on a RAK19003 or RAK19007 base with the standard GPS module, in a handheld enclosure |
| Firmware role | Companion (Bluetooth) |
| Antenna | A good external whip on SMA, not the stubby one supplied |
| Power | 18650 or flat LiPo pack, about 2,000 mAh or more. TBD — verify a cell size per enclosure |
| GPS | Yes, the standard module |
| Tiers | Good: ready-made Wio Tracker L1. Better: L1 Pro or RAK kit with a better antenna and bigger battery. Best: **standalone**, with its own screen and keyboard so it works without a phone (LilyGO T-Deck Plus has GPS built in; ESP32, so shorter battery life) |
| Kit-able | **Yes** (RAK kit) |

### C2 Pocket

| Attribute | Proposal |
|---|---|
| Job | Always with you; good enough range for town; pairs with your phone |
| Board | Ready-made: Seeed SenseCAP T1000-E (card size, GPS built in) or RAK WisMesh Tag. Both are in the MeshCore FAQ (section 7.3). Note: the T1000-E uses a different LoRa chip (LR1110), still nRF52840 |
| Firmware role | Companion (Bluetooth) |
| Antenna | Built in |
| Power | Built-in battery |
| GPS | Yes, built in (TBD — verify the WisMesh Tag's GPS) |
| Tiers | One tier. If you want more range, step up to a Handheld |
| Kit-able | No (buy ready-made). The club could do group orders |

### C3 Tag

| Attribute | Proposal |
|---|---|
| Job | Find gear: a pack, a trailer, a dog collar, a kayak, the club go-kit |
| Board | Ready-made: Seeed SenseCAP T1000-E is the most likely fit (card size, GPS, long battery) |
| Firmware role | **Open question.** MeshCore has Companion, Repeater, Room Server and Sensor firmware, but no dedicated "tracker" role. TBD — verify on the bench whether a T1000-E companion with GPS keeps advertising its location when no phone is connected, and how often. |
| Power | Built-in battery; the goal is weeks between charges |
| GPS | Yes |
| Tiers | One tier |
| Kit-able | No |
| **Caution** | If MeshCore can't do this well today, the club should say so honestly rather than recommend something that disappoints. **Q7:** is gear tracking important enough to keep as a family, or should it wait until MeshCore supports it well? |

### C4 Home base (proposed addition)

Already documented as the [Home base build](../companion/home-base.md). It was missing from the first list, so it is proposed here as its own family.

| Attribute | Proposal |
|---|---|
| Job | Reliable mesh access at home, using an attic or roof antenna. Doesn't repeat. |
| Board | RAK4631 kit (same as C1 DIY, without GPS), or any companion with an antenna connector |
| Firmware role | Companion (Bluetooth, or USB to a computer) |
| Antenna | The same 5.8 dBi antenna as club repeaters, on short low-loss coax |
| Power | USB from the house |
| GPS | No |
| Tiers | Good: attic antenna. Better: roof antenna with grounding and surge arrestor. Next step: turn it into an R3 Home repeater |

## Shared parts across families

This is where economies of scale come from. The fewer rows in this table, the better.

| Part | Used by | Proposal |
|---|---|---|
| RAK4631 WisBlock core | R1 to R5, C1, C4 | The one DIY board. Stock spares. |
| WisBlock base | R1 to R5 (RAK19007), C1 (RAK19003 or RAK19007) | Two base boards at most. TBD — verify whether one base can serve all |
| SenseCAP Solar Node P1 | R1 (interim), R2, R3 | The ready-made repeater |
| GPS module | R5, C1 | **One standard module.** See [GPS standard](#gps-standard) |
| Repeater antenna (Rokland 5.8 dBi) | R1, R2, R3, R5 go-kit, C4 | One antenna model, one connector plan, shared spares |
| Coax, N-type arrestor, grounding | R1, R2, R3 (Better), C4 (roof) | One cable type and arrestor model |
| 12 V LiFePO4 + MPPT + 5 V converter | R1 (industrial parts), R2 (budget parts allowed) | Same wiring diagram, two parts grades |
| Enclosure | R1, R2, R5 go-kit | One box size if it fits the battery. TBD — verify |

## GPS standard

**Rule:** GPS only where the node moves: **R5 Roving repeater** and **all companions** (C1, C2, C3). Fixed repeaters (R1 to R4) get their location typed in once.

**Proposed standard module: Quectel L76K** (GPS + GLONASS + BeiDou), because the same module turns up across the shared core:

| Where | Module |
|---|---|
| RAK4631 builds (R5, C1 DIY) | RAK12501 WisBlock GNSS (Quectel L76K) |
| Seeed Wio Tracker L1 (C1 ready-made) | Quectel L76K, built in. TBD — verify |
| Heltec T114 (if the club ever adds it) | Optional L76K GNSS add-on. TBD — verify |

**Fallback:** RAK12500 WisBlock GNSS (u-blox ZOE-M8Q), RAK's long-standing GPS module.

**Must check before this becomes the standard:** that MeshCore's RAK4631 Repeater and Companion firmware read the RAK12501 (and the RAK12500 as fallback). TBD — verify on the bench with `gps` and `gps advert share`. Pocket and Tag devices have GPS built in, so they don't need the module.

## Tiers: what actually improves a node

Proposed upgrade order for any family, cheapest gain first:

1. **Height.** Getting the antenna higher beats everything else at 915 MHz.
2. **Antenna.** A good 5.8 dBi antenna on short, low-loss coax. Keep to 6 dBi or less to stay inside the FCC limits ([backbone standard](../repeater/backbone-standard.md#power-limits-fcc-part-15)).
3. **Power.** More battery and better charging means fewer outages, especially in winter.
4. **Amplifier, last and probably not at all.** On the club's USA 62.5 kHz preset, a cautious reading of the FCC rules caps every board at about 21 dBm, so an amplifier adds current draw but little legal range. Amplifier tiers stay **on hold** until the backbone side-by-side test is done and the club decides the 500 kHz question.

## Possible missing or redundant families

Proposals for the club to accept or reject:

| Candidate | Proposal | Why |
|---|---|---|
| **Home base companion** | Add (C4 above) | Already has a build sheet; many members will want it |
| **Room server (message board)** | Not a family; a firmware role any R1 or R2 can run | Same hardware as a repeater |
| **Gateway / observer** (a radio wired to a computer, for a live map or Home Assistant) | Add later as a sixth infrastructure type, only if the club wants a public map. **Q8:** does the club want one? | Different job: it watches the mesh rather than extending it |
| **Starter (Heltec V3/V4)** | Keep as a "use what you have" page, not a kit family | ESP32 board, higher power; many members already own one |
| **Standalone (T-Deck)** | Fold into Handheld as the "Best" tier | Same job as a handheld, just without the phone |
| **Tree-hoisted repeater** | Add as R4 Canopy repeater (or a mounting option, see Q12) | Same electronics as Home, but a different shape, hoist, solar layout and service method |
| **Mobile vs portable repeater** | Merge into one R5 Roving family | Same hardware; the difference is only where it's set up |
| **Backbone vs Community** | Keep both | Same hardware, but different reliability and power standards because access is so different |

## Naming: what we call these

Goals for the names: plain English, one or two words, understood by non-hams, and they sort sensibly.

| Proposed | Alternatives to vote on | Reasoning |
|---|---|---|
| Backbone repeater | Tower repeater, Core repeater | "Backbone" is already used in the [coverage plan](coverage-plan.md) |
| Community repeater | Town repeater, Fill-in repeater, Secondary repeater | Says what it serves, not how it ranks; "secondary" undersells it |
| Home repeater | Member repeater, Personal repeater | "Home" says where it lives; ownership is in the inventory |
| Canopy repeater | Tree repeater, Treetop repeater, Hoist repeater | Says where it lives; short; doesn't sound like a vehicle |
| Roving repeater | Mobile repeater, Portable repeater, Go-kit repeater | Covers vehicle and tripod; avoids implying it should repeat while driving |
| Handheld | Field companion, Walkie | Matches what hams already call a handheld radio |
| Pocket | — | Already used in the docs |
| Tag | Tracker, Gear tag | Short; "tracker" may promise more than MeshCore delivers today |
| Home base | Base station | Already used in the docs |

**Radio names don't change.** The family lives in the [inventory](../../inventory/README.md) as a new column, not in the radio's on-air name, because the [naming convention](naming-conventions.md#why-these-limits) only has 23 characters to spend. Every club repeater stays `WR4VR-RPT-<town>-<site>`.

**Q9:** pick names, or suggest better ones.

## Diagram symbols

Each family gets one symbol, so mesh diagrams read like a blueprint everyone understands. A rough first pass is in the [node family stencil](../../diagrams/stencil/README.md): hexagons for repeaters, circles for companions, colour for who owns it, a two-letter family code, and a "G" badge for GPS. It comes as SVG files plus a draw.io (diagrams.net) library, which is free for every member and exports to Visio.

![Node family symbols](../../diagrams/stencil/preview.png)

**Q11:** do the symbols make sense? Final symbols get drawn once the names are agreed.

## Questions for the club

| # | Question | Draft answer |
|---|---|---|
| Q1 | Make nRF52840 + SX1262 the kit standard, with RAK4631 as the one DIY board? | Yes |
| Q2 | Are the cost targets right? | Discuss |
| Q3 | Is a Community repeater club-owned, or member-hosted and club-supported? | Club-owned, member-hosted |
| Q4 | A rounding rule for members' home repeater locations? | 2 decimal places |
| Q5 | Does a member's Home repeater need club sign-off? | No; standard settings and an inventory entry are enough |
| Q6 | Roving repeaters repeat only when parked or deployed? | Yes |
| Q7 | Keep Tag as a family, or wait for better MeshCore support? | Keep, marked "experimental" until bench-tested |
| Q8 | Does the club want a gateway / observer for a public map? | Later, after Phase 1 |
| Q9 | Family names? | As proposed above |
| Q10 | Any family missing, or any that should go? | Open |
| Q11 | Do the diagram symbols make sense? | Discuss once names settle |
| Q12 | Is the Canopy repeater its own family, or a mounting option for Home and Community repeaters? | Its own family |

## How to give feedback

There will be two ways to answer, with the same numbered questions in both:

- **GitHub Discussions** in this repository, for members with a GitHub account.
- **A Google Form**, for everyone else. You won't need a GitHub account.

> **TBD — verify:** neither is open yet. The links go here when they are.

## Next steps after feedback

1. Record the club's answers in the meeting minutes.
2. Bench-test the open items: GPS module on RAK4631, Tag behaviour without a phone, idle current per board.
3. Turn each agreed family into a build sheet and kit checklist (repeaters under `docs/repeater/`, companions under `docs/companion/`).
4. Add a `family` column to `inventory/repeaters.csv`.
5. Record the board and GPS standards as a club decision.
