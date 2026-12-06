# Repeater build day plan

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | WR4VR club repeater build day (Phase 1) |
| Date and venue | TBD — verify |

## Goal

Build, flash, configure and bench-test Phase 1 repeaters as a club, and help members set up their own companions. Everyone leaves knowing how a repeater is built.

## Before the day

| When | Task | Owner |
|---|---|---|
| 4 weeks before | Set the date and venue (tables, power outlets, Wi-Fi for the flasher) | TBD |
| 4 weeks before | Order repeater kits from the [BOM](../repeater/bom.md); check prices | TBD |
| 3 weeks before | Confirm sites and names for each repeater ([Naming conventions](../network/naming-conventions.md)) | TBD |
| 2 weeks before | Check the current USA/Canada preset in the app still matches [Standard settings](../network/standard-settings.md#radio-preset) | TBD |
| 2 weeks before | Check the latest MeshCore repeater firmware version; agree which version to flash | TBD |
| 1 week before | Do a full dry run on one kit, start to finish; fix these docs where they were wrong | TBD |
| 1 week before | Generate admin passwords for each repeater in the club password manager | TBD |
| 1 week before | Print this page's kit checklist, one per kit | TBD |
| Day before | Charge batteries, test laptops with Chrome and the flasher | TBD |

## Stations

| Station | What happens | Equipment | Docs |
|---|---|---|---|
| 1. Welcome | Sign in, hand out a kit and its checklist, quick talk on what MeshCore is | Name tags, kits, printed checklists | [Using the mesh](../companion/usage.md) |
| 2. Assembly | Put the repeater hardware together | Tools, bench mats | [Assembly](../repeater/assembly.md) |
| 3. Flash and configure | Flash repeater firmware, set club settings, change the admin password | Laptops with Chrome, data cables | [Firmware and configuration](../repeater/firmware-and-config.md) |
| 4. Bench test | Run checkpoints CP0 to CP4 (CP5, the 24-hour soak, happens after the day) | Two test companions, phones | [Bench test](../repeater/bench-test.md) |
| 5. Companion help desk | Help members flash and pair their own companions and join club channels | Laptops, spare cables, channel QR code | [Companion builds](../README.md#companions-your-personal-device) |
| 6. Records | Add each repeater to the inventory; collect checklists | Laptop | [`inventory/repeaters.csv`](../../inventory/repeaters.csv) |

## Roles

| Role | Number | What they do |
|---|---|---|
| Lead | 1 | Runs the day, keeps time, makes calls on problems |
| Station helper | 1 per station | Knows their station's doc well; guides builders |
| Password keeper | 1 | Only person who enters admin passwords; keeps them off screens and paper left lying around |
| Records keeper | 1 | Updates the inventory and collects signed checklists |
| Photographer (optional) | 1 | Takes photos for the club, with permission. No passwords or private details in shot. |

## Flow

```mermaid
flowchart LR
  A["1. Welcome<br/>get kit + checklist"] --> B["2. Assembly"]
  B --> C["3. Flash and configure"]
  C --> D["4. Bench test<br/>CP0 to CP4"]
  D -->|pass| E["6. Records"]
  D -->|fail| F["Troubleshooting<br/>with the lead"]
  F --> C
  E --> G["Soak test CP5<br/>after the day"]
```

Members who only want a companion go straight from Welcome to station 5.

## Kit checklist

Print one per repeater kit. The builder and the station helpers tick each line.

**Repeater name:** `WR4VR-RPT-_________-___` (23 characters or fewer)  **Kit number:** `KIT-____-__`

### Station 1: Welcome
- [ ] All parts present (check against the [BOM](../repeater/bom.md))
- [ ] Builder has read the safety notes

### Station 2: Assembly
- [ ] Antenna connected before power-on
- [ ] Battery fitted correctly (if used)
- [ ] Enclosure closed, seals seated

### Station 3: Flash and configure
- [ ] Repeater firmware flashed. Version: ________
- [ ] `set radio 910.525,62.5,7,5` (or current club preset), then `reboot`
- [ ] Name set and checked (`get name`)
- [ ] Latitude and longitude set
- [ ] Transmit power set to club value
- [ ] Advert interval set to club value
- [ ] Admin password changed by the password keeper and saved in the password manager
- [ ] [Sign-off checklist](../repeater/firmware-and-config.md#sign-off-checklist) complete

### Station 4: Bench test
- [ ] CP0 Powers on and keeps settings
- [ ] CP1 Repeater is heard
- [ ] CP2 Messages are repeated
- [ ] CP3 Remote admin login works
- [ ] CP4 Power check
- [ ] CP5 24-hour soak scheduled. Who: ________

### Station 6: Records
- [ ] Row added to [`inventory/repeaters.csv`](../../inventory/repeaters.csv)
- [ ] Checklist collected

**Builder:** ________ **Signed off by:** ________ **Date:** ________

## After the day

- Run the 24-hour soak (CP5) on every repeater.
- Fix every doc that was wrong or unclear on the day (open a pull request).
- Write up lessons learned for Phase 2.
- Schedule installs, following [Install](../repeater/install.md).
