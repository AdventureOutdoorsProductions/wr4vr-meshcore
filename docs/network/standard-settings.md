# Standard settings

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Every WR4VR club repeater, and every companion that joins the club mesh |

## Purpose

Every radio in a MeshCore mesh must use the same radio settings, or they can't hear each other. This page is the single list of club settings. If a setting changes, change it here first, then on every repeater.

Each value says where it came from. Values marked **TBD — verify** are proposals the club has not yet confirmed.

## Radio preset

| Setting | Club value | Source |
|---|---|---|
| Preset name (in the app) | USA/Canada (Recommended) | [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 2.3 |
| Frequency | 910.525 MHz | Same |
| Bandwidth | 62.5 kHz | Same |
| Spreading factor | 7 | Same |
| Coding rate | 5 | Same |

The FAQ (section 2.3) says: "USA/Canada (Recommended) preset is 910.525MHz, SF7, BW62.5, CR5."

> **TBD — verify:** The presets are published by the MeshCore app server and can change ([MeshCore radio presets](https://github.com/meshcore-dev/MeshCore/blob/main/docs/radio_presets.md)). Before each build day, open the MeshCore app, look at the USA/Canada preset, and confirm it still matches this table. Also check what other MeshCore groups in west Georgia and metro Atlanta use, so our mesh can link with theirs.

On a repeater, set the preset with one command, then reboot (the CLI reference says the radio setting "Requires reboot to apply"):

```
set radio 910.525,62.5,7,5
```

On a companion, pick **USA/Canada (Recommended)** in the app's radio settings.

## Transmit power

| Setting | Club value | Source |
|---|---|---|
| Transmit power (`set tx`) | TBD — verify | [MeshCore CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md): range 1 to 22 dBm, default "varies by board" |

> **TBD — verify:** Pick a club value for each board that, with the antenna gain, stays within FCC Part 15 limits. The CLI reference warns that `set tx` controls only the LoRa chip and that "some nodes have an additional power amplifier stage which increases the total output." Check each board's manual.

## Naming convention

### Repeaters

```
WR4VR-RPT-<town>-<site>
```

| Part | Meaning | Example |
|---|---|---|
| `WR4VR` | Club call sign, so people know it is a club repeater | `WR4VR` |
| `RPT` | Role: repeater | `RPT` |
| `<town>` | Nearest town, no spaces, capital letter at the start of each word | `VillaRica`, `Carrollton`, `Douglasville` |
| `<site>` | Short site code, unique within the town. Not the host's name. | `1`, `2`, `N` (north), `WT` (water tower) |

Examples: `WR4VR-RPT-VillaRica-1`, `WR4VR-RPT-Carrollton-WT`.

**Length limit:** an advertised name can be at most 23 bytes when the repeater also sends its location, and 31 bytes without location ([MeshCore CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md), `set name`). Longer names are cut off. Keep names to **23 characters or fewer**, letters, digits and hyphens only (no emoji).

`WR4VR-RPT-` is already 10 characters, so `<town>-<site>` gets 13 at most. TBD — verify: agree short forms for long town names (for example `Douglasville` is 12 characters, so `WR4VR-RPT-Douglasville-1` is 24 and too long; use something like `Dougvl`).

### Companions

Companion names are up to each member. Suggested: your call sign or first name, plus a device hint, for example `KQ4DLD-T1000`. TBD — verify: whether the club wants a suggested format.

## Location

- Set each repeater's latitude and longitude so it shows on the map. Commands: `set lat <degrees>` and `set lon <degrees>`.
- TBD — verify: whether to publish the exact location, or round it (for example to 3 decimal places, roughly 100 m) to protect hosts' privacy. Default until decided: round it.

## Advert interval

An **advert** is a radio's announcement of its name, location and public key, so others can find it ([MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 2.4).

| Setting | Command | Firmware default | Club value |
|---|---|---|---|
| Flood advert (repeated across the mesh) | `set flood.advert.interval <hours>` | 47 hours (range 3 to 168) | TBD — verify (proposed: leave at default) |
| Zero-hop advert (heard by nearby radios only) | `set advert.interval <minutes>` | 2 minutes on a new node, then 0 (off) once configured (range 60 to 240) | TBD — verify (proposed: 60, so neighbors stay listed) |

Defaults are from the [MeshCore CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md) and the firmware source. The FAQ says 12 hours for the flood advert; that is out of date (see [Sources](../sources.md)).

> **Note:** The CLI reference says a zero-hop interval below 60 minutes is reset to 0 (off) as soon as any setting is saved. To keep zero-hop adverts on, set a value from 60 to 240.

Flood adverts use airtime across the whole mesh, so don't make the interval short.

## Admin password policy

- Every new repeater ships with the admin password `password` ([MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 3.3, and the CLI reference). **Change it before the repeater leaves the bench.**
- Change it with: `password <new_password>`. The reply shows the new password so you can check it.
- Each repeater gets its **own** strong password. Don't reuse one password across all repeaters.
- **Never put a repeater password in this repository, a GitHub issue, a chat or the club web site.** This repository is public.
- Store passwords in the club's password manager. TBD — verify which one, and who has access (at least two club admins, so access isn't lost if one person is away).
- Guest and read-only passwords (`set guest.password`, `set ro.password`) are blank by default on a repeater. TBD — verify whether the club wants them set.

## Other repeater settings

Leave these at the firmware default unless the club decides otherwise. Record any change here.

| Setting | Command | Default (CLI reference) | Club value |
|---|---|---|---|
| Repeat | `set repeat on` | `on` | `on` |
| Path hash size | `set path.hash.mode` | `0` (1-byte) | TBD — verify. The FAQ (section 3.9.6) asks communities to agree together when to move to 2- or 3-byte paths. |
| Flood hop limit | `set flood.max` | 64 | Default |
| Owner info | `set owner.info <text>` | blank | TBD — verify. Proposed: `WR4VR club repeater - wr4vr.org` (no personal details) |
