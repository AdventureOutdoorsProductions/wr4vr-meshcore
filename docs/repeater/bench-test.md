# Repeater bench test

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Every WR4VR club repeater, before it leaves the bench |

## Purpose

Prove a repeater works on the bench before anyone climbs a ladder. Run the checkpoints in order. **Don't move past a failed checkpoint.**

## Setup

- The repeater has passed the [firmware and configuration sign-off](firmware-and-config.md#sign-off-checklist).
- Its antenna is connected.
- You have **two** companions on the club radio preset, with the MeshCore app. They should be far enough apart, or one shielded, so they can't hear each other directly. TBD — verify a simple way to do this on a bench.
- A laptop with Chrome, for the console.

## Checkpoints

### CP0: Powers on and keeps settings

**Do** (on the bench): power-cycle the repeater, connect the console, and run `get radio` and `get name`.

- **Expect:** the club preset and the repeater's name, unchanged after the power cycle.
- **Fail:** default values (for example the firmware default radio `869.618,62.5,8,5`).
- **Recover:** repeat Part 3 of [firmware and configuration](firmware-and-config.md), then rerun CP0.

### CP1: Repeater is heard

**Do** (in the console): send a flood advert with `advert`. Then **in the MeshCore app** on companion 1, look for the repeater in your contacts or map.

- **Expect:** the repeater appears with its club name.
- **Fail:** it never appears.
- **Recover:** check the companion is on the same radio preset; check the antenna; rerun CP1.

### CP2: Messages are repeated

**Do** (in the MeshCore app): send a message on the test channel from companion 1 to companion 2.

- **Expect:** companion 2 receives it, and the app shows it came through the repeater (one hop).
- **Fail:** not received, or received directly without the repeater.
- **Recover:** check `get repeat` shows `on`; separate the companions further; rerun CP2.

### CP3: Remote admin login works

**Do** (in the MeshCore app): use Remote Management to log in to the repeater with its new admin password.

- **Expect:** login succeeds.
- **Fail:** login fails with the new password, or succeeds with `password`.
- **Recover:** connect over USB and set the password again with `password <new_password>`; rerun CP3.

### CP4: Power check

**Do** (in the app's repeater status, or on the multimeter): read the battery voltage. If solar, put the panel in sunlight and check it is charging.

- **Expect:** battery voltage in the normal range for the cell type, and charging in sun. TBD — verify the normal range for the P1's battery.
- **Fail:** low voltage, or no charging.
- **Recover:** check the battery and panel connections; rerun CP4.

### CP5: 24-hour soak

**Do** (on the bench): leave the repeater running for 24 hours. Then check it still responds and run `ver` and `clock`.

- **Expect:** still running, clock correct, no resets.
- **Fail:** unresponsive, or the clock is wrong after a reset.
- **Recover:** see [Troubleshooting](troubleshooting.md); rerun CP5.

## Results

Copy this table into the repeater's notes (or the build sheet) and fill it in.

| Checkpoint | Result | Date | Tested by | Notes |
|---|---|---|---|---|
| CP0 | Pass / Fail / Not run | | | |
| CP1 | | | | |
| CP2 | | | | |
| CP3 | | | | |
| CP4 | | | | |
| CP5 | | | | |

When every checkpoint passes, the repeater is ready for [install](install.md).
