# Inventory

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Club repeater and site records |

Spreadsheets (CSV files) that track club repeaters and candidate sites. Open them on the GitHub website to view them as a table, or in Excel or Google Sheets to edit.

**This repository is public.** Never add host names, phone numbers, email addresses, street addresses or passwords. Use site codes; keep host details in the club's private records.

## `repeaters.csv`

One row per club repeater, including retired ones (mark them retired in `notes`; don't delete the row).

| Column | What to enter | Example |
|---|---|---|
| name | Repeater name, per [Naming conventions](../docs/network/naming-conventions.md#club-radios) | `WR4VR-RPT-VillaRica-1` |
| site | [Site code](../docs/network/naming-conventions.md#site-codes), not the host's name or address | `VillaRica-1` |
| county | County | `Carroll` |
| host role | Type of host, not their name | `club member`, `business`, `church`, `public agency` |
| install date | Date installed, `YYYY-MM-DD` | `2027-03-14` |
| board | Hardware | `SenseCAP Solar Node P1` |
| firmware version | From the `ver` command | TBD — verify format |
| last check | Date of last maintenance check, `YYYY-MM-DD` | |
| notes | Anything else | `retired 2028-01-10` |

## `candidate-sites.csv`

One row per site being considered. See [Site selection](../docs/network/site-selection.md).

| Column | What to enter |
|---|---|
| site code | [Site code](../docs/network/naming-conventions.md#site-codes), for example `Carrolltn-WT` |
| town | Nearest town |
| county | County |
| site type | `tower`, `rooftop`, `hilltop`, `tree line`, other |
| height above ground (ft) | Measured, not guessed |
| power | `solar` or `mains` |
| criteria score | Total from the [site criteria](../docs/network/site-selection.md#candidate-site-criteria) |
| prediction done | `yes` or `no`; save the prediction image in [`diagrams/`](../diagrams/README.md) |
| field test date | `YYYY-MM-DD` |
| field test result | Short summary, for example `6 of 8 test points OK` |
| host status | `not asked`, `asked`, `agreed`, `declined` |
| notes | Anything else |
