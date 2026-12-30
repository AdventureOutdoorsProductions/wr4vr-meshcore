# WR4VR MeshCore documentation

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 (part updated 2026-12-24) |
| Applies to | Everything under `docs/` |

Start here. This page lists every document in this repository and who it is for.

**New to MeshCore?** Read [Using the mesh](companion/usage.md) first, then pick a companion build from the table below.

**New to GitHub?** You only need to read these pages. Click a link to open it. You don't need a GitHub account to read anything here.

## Markers used in these docs

- **TBD — verify:** a fact that has not yet been checked against an official source, or a club decision that has not been made yet. Don't rely on it until someone checks it.
- **verify** next to a price: a placeholder. Check the seller's page on the day you order.
- Every MeshCore fact comes from an official source listed in [Sources](sources.md).

## What belongs here

This repository is public. Anyone can read it.

| Goes here | Stays out |
|---|---|
| Club designs, standards and build guides | Original design files (CAD source), kept in a private Adventure Outdoors Productions repository |
| Finished files to use: STL files, pictures, diagrams, PDFs | Members' names, contact details and home locations |
| Meeting notes, following the [meeting privacy rules](../meetings/README.md#privacy) | Passwords and private channel keys |

## Network planning

For the planning team.

| Document | What it covers |
|---|---|
| [Coverage plan](network/coverage-plan.md) | The three build phases, counties and backbone diagram |
| [Site selection](network/site-selection.md) | What makes a good repeater site, prediction tools, field testing, host permission |
| [Standard settings](network/standard-settings.md) | Radio preset, transmit power, advert interval, admin passwords |
| [Node families](network/node-families.md) | The types of radio the club plans: repeater and companion families, tiers, shared boards, GPS, and questions for the club (draft for feedback) |
| [Naming conventions](network/naming-conventions.md) | How to name repeaters, sites, channels, kits, files and records |

## Repeaters

For repeater builders and installers.

| Document | What it covers |
|---|---|
| [Backbone hardware standard](repeater/backbone-standard.md) | Which board backbone sites use, and the FCC power limits per board (proposed) |
| [Backbone test builds shopping list](repeater/backbone-test-bom.md) | Parts for the RAK4631 and High Power test repeaters |
| [Bill of materials](repeater/bom.md) | Parts list and estimated costs |
| [Assembly](repeater/assembly.md) | Putting the hardware together |
| [Firmware and configuration](repeater/firmware-and-config.md) | Flashing, configuring and the sign-off checklist |
| [Bench test](repeater/bench-test.md) | Checkpoints to pass before a repeater leaves the bench |
| [Install](repeater/install.md) | Mounting, grounding and surge protection, weatherproofing, host agreement |
| [Troubleshooting](repeater/troubleshooting.md) | Common problems and fixes |
| [Maintenance](repeater/maintenance.md) | Regular checks and firmware updates |

## Companions (your personal device)

For anyone who wants to send and receive messages.

| Document | What it covers |
|---|---|
| [Starter build](companion/starter.md) | Heltec V4 handheld: battery, GPS, 3D-printed case, phone app. Also what to do with parts you already have. |
| [Handheld prototypes shopping list](companion/handheld-prototype-bom.md) | Electronics for the RAK4631 handheld prototypes, with a block diagram |
| [Handheld case designs](companion/handheld-cases.md) | Two proposed 3D-printed cases, with lanyard and car mount options (draft for feedback) |
| [Pocket build](companion/pocket.md) | Seeed T1000-E or RAK WisMesh Tag, ready-made |
| [Standalone build](companion/standalone.md) | LilyGO T-Deck, with its own screen and keyboard |
| [Home base build](companion/home-base.md) | A companion with an attic or rooftop antenna |
| [Using the mesh](companion/usage.md) | Sending messages, channels, etiquette |
| [Troubleshooting](companion/troubleshooting.md) | Common problems and fixes |

## Club events and outreach

| Document | What it covers |
|---|---|
| [Repeater build day plan](build-day/plan.md) | Stations, roles, flow and a checklist for each kit |
| [WR4VR.org MeshCore page draft](website/meshcore-page-draft.md) | Draft text for the club web site |

## Other folders

| Folder | What it holds |
|---|---|
| [`print-files/`](../print-files/) | Ready-to-print 3D files |
| [`inventory/`](../inventory/) | Spreadsheets (CSV) of installed repeaters and candidate sites |
| [`configs/`](../configs/README.md) | Standard configuration files and scripts (placeholder) |
| [`diagrams/`](../diagrams/README.md) | Network and build diagrams (placeholder) |
| [`docs/discussions/`](discussions/README.md) | How the work here came about |
| [Sources](sources.md) | The official MeshCore sources every fact comes from |
