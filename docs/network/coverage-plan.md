# Coverage plan

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | The WR4VR MeshCore repeater network, all phases |

## Purpose

This page explains where the club plans to put repeaters, in what order, and why. It is a plan, not a promise: sites depend on hosts saying yes and on field tests.

## How a MeshCore network works (short version)

- A **companion** is your personal radio. It pairs with your phone (or has its own screen) and sends your messages.
- A **repeater** is a radio left running at a high spot. It passes messages along so they reach people out of direct range.
- Companions do not repeat. In MeshCore, only repeaters (and room servers with `repeat` turned on) pass messages along ([MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 5.2).
- So coverage comes from repeaters at good sites that can hear each other. That chain of repeaters is the **backbone**.

## Phases

| Phase | Area | Counties | Repeaters | Goal |
|---|---|---|---|---|
| 1 | Villa Rica core | Carroll, Douglas | 3 to 5 | Reliable messaging around Villa Rica; prove the build, settings and install process |
| 2 | First ring | Paulding, Haralson | TBD — verify (set after Phase 1 field tests) | Link neighboring counties into the core |
| 3 | Outer ring | Polk, Heard, Coweta, south Cobb / west Fulton | TBD — verify | Connect to the wider west Georgia region |

### Phase 1: Villa Rica core

- Build and install 3 to 5 repeaters around Villa Rica, using the prototype repeater (Seeed SenseCAP Solar Node P1 with a Rokland 5.8 dBi antenna; see the [bill of materials](../repeater/bom.md)).
- Every Phase 1 repeater uses the [standard settings](standard-settings.md).
- Hold a club [repeater build day](../build-day/plan.md).
- Publish the [WR4VR.org MeshCore page](../website/meshcore-page-draft.md).

**Phase 1 is done when** (TBD — verify, the club should agree these):

- [ ] Each installed repeater is in [`inventory/repeaters.csv`](../../inventory/repeaters.csv).
- [ ] Each repeater hears at least one other club repeater (check with the `neighbors` command, see [firmware and configuration](../repeater/firmware-and-config.md)).
- [ ] A drive test shows messages getting through across the core area.
- [ ] Lessons learned are written up before Phase 2 starts.

### Phase 2: Paulding and Haralson

- Add repeaters that link Paulding and Haralson counties back to the Phase 1 core.
- Use the Phase 1 lessons learned to choose the board and antenna.
- Site list: [`inventory/candidate-sites.csv`](../../inventory/candidate-sites.csv).

### Phase 3: outer ring

- Polk, Heard, Coweta, and south Cobb / west Fulton.
- Coordinate with any existing MeshCore groups in those areas so we use the same radio preset and don't duplicate sites. TBD — verify which groups exist.

## Backbone diagram

This shows how the phases connect. Site names are placeholders until sites are confirmed; real names follow [Naming conventions](naming-conventions.md).

```mermaid
flowchart TB
  subgraph P1["Phase 1: Villa Rica core (Carroll + Douglas)"]
    VR1["WR4VR-RPT-VillaRica-1 (TBD)"]
    VR2["WR4VR-RPT-VillaRica-2 (TBD)"]
    CAR["Carroll county site (TBD)"]
    DOU["Douglas county site (TBD)"]
    VR1 --- VR2
    VR1 --- CAR
    VR2 --- DOU
  end

  subgraph P2["Phase 2: first ring"]
    PAU["Paulding site (TBD)"]
    HAR["Haralson site (TBD)"]
  end

  subgraph P3["Phase 3: outer ring"]
    POL["Polk site (TBD)"]
    HEA["Heard site (TBD)"]
    COW["Coweta site (TBD)"]
    COB["South Cobb / west Fulton site (TBD)"]
  end

  DOU --- PAU
  CAR --- HAR
  HAR --- POL
  CAR --- HEA
  DOU --- COW
  PAU --- COB
```

The lines show planned radio links between repeater sites. Which sites can actually hear each other is decided by [field tests](site-selection.md#field-test-method), not by this diagram.

## Open questions

- TBD — verify: how many hops a message can usefully take in practice. The firmware allows up to 64 hops, but the FAQ says real-world limits are lower ([MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 2.5).
- TBD — verify: whether the club will run a room server (a message board that stores messages for people who were offline). The FAQ recommends running it on a separate device from a repeater (section 1.2.5).
- TBD — verify: whether neighboring MeshCore groups already have repeaters we can link with.
