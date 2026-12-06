# Repeater maintenance

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Installed WR4VR club repeaters |

## Purpose

Regular checks keep the mesh running. Each repeater has a named club maintainer (recorded in the club's private records, not here).

## Schedule

The intervals below are proposals. TBD — verify with the club after Phase 1.

| How often | Check | Where |
|---|---|---|
| Monthly | Repeater appears in the app; battery voltage looks normal; `neighbors` still lists the expected repeaters | MeshCore app, Remote Management |
| Every 3 months | Firmware version vs the latest MeshCore release; update if the club has approved the new version | MeshCore app and [Sources](../sources.md) |
| Every 6 months, and after big storms | Site visit: mount tight, antenna upright, tape and seals intact, panel clean, ground connections tight | At the site |
| Yearly | Check in with the host | Phone or email |

After every check, update the `last check` column in [`inventory/repeaters.csv`](../../inventory/repeaters.csv).

## Firmware updates

**Rule: test first.** Update one bench repeater to the new version and run the [bench test](bench-test.md) before updating installed repeaters. Then update one installed repeater, wait a few days, then the rest.

The MeshCore FAQ describes over-the-air updates. Follow the FAQ steps exactly; summary only below.

### nRF52 boards (Solar Node P1, RAK4631, Heltec T114)

From the [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 7.1:

1. **On your phone**, install Nordic's **nRF Device Firmware Update** app.
2. **On the flasher site**, download the **ZIP** version of the repeater firmware for the board.
3. **In the MeshCore app**, log in remotely to the repeater with admin rights.
4. **In the app's Command Line tab**, type `start ota` and check for `OK`.
5. **In the nRF DFU app**, select the ZIP file and the repeater, and upload. Follow the FAQ for the recommended settings.

The FAQ strongly recommends the OTAFIX bootloader for nRF52 boards (sections 7.1 and 7.3), which lowers the chance of a failed update. TBD — verify whether it is available for, and safe on, the Solar Node P1.

### ESP32 boards (Heltec V3, V4)

From the MeshCore FAQ, section 7.2: download the **non-merged** firmware file, run `start ota` from Remote Management, connect to the `MeshCore OTA` Wi-Fi hotspot the repeater starts, and upload the file at `http://192.168.4.1/update`.

### After any update

- [ ] `ver` shows the new version
- [ ] `get radio`, `get name` unchanged
- [ ] Repeater appears in the app and repeats messages
- [ ] `firmware version` updated in [`inventory/repeaters.csv`](../../inventory/repeaters.csv)

## Retiring a repeater

1. **At the site**, remove the repeater, antenna and any hardware, and leave the site as you found it.
2. **On the GitHub website**, mark the repeater as retired in the `notes` column of [`inventory/repeaters.csv`](../../inventory/repeaters.csv) (don't delete the row; the history is useful).
3. **In the password manager**, archive its admin password.
