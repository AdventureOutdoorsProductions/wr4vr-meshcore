# Repeater firmware and configuration

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Every WR4VR club repeater |
| Firmware checked | `repeater-v1.19.0` was the latest MeshCore repeater release on 2026-12-06. TBD — verify the latest version on the day you flash. |

## Purpose

How to install MeshCore repeater firmware, set the club's standard settings, and sign the repeater off as ready for the bench test.

All commands on this page are from the [MeshCore CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md). All club values are from [Standard settings](../network/standard-settings.md).

## What you need

- The assembled repeater, with its antenna connected.
- A laptop with the **Chrome** browser. The MeshCore FAQ names Chrome for the flasher (section 3.1).
- A USB **data** cable for the board.
- The new admin password for this repeater, from the club's password manager. Never write it in this repository.

## Part 1: Flash the firmware

The MeshCore README gives these steps: launch the flasher, select a supported device, then flash one of the firmware types (Companion, Repeater or Room Server).

1. **On the laptop**, plug the repeater into a USB port with the data cable.
2. **In Chrome**, open the MeshCore flasher: <https://meshcore.io/flasher>.
3. **In the flasher**, select the device. For the prototype, choose the SenseCAP Solar entry. TBD — verify the exact name the flasher shows.
4. **In the flasher**, choose the **Repeater** firmware type, and the latest version.
5. **In the flasher**, start flashing. When Chrome asks which serial port to use, choose the one that appeared when you plugged in the repeater.
6. **In the flasher**, wait until it says flashing is complete. Don't unplug the cable while it is working.
7. **In a notebook or the build sheet**, write down the firmware version you flashed.

> **TBD — verify:** The flasher's exact screens and button names. Add screenshots after the first flash. Some nRF52 boards (like the P1) may need to be put into bootloader mode first; follow what the flasher says.

**Linux users:** if the flasher shows `Failed to execute 'open' on 'SerialPort'`, see the [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 6.8.

## Part 2: Connect to the repeater's command line

The MeshCore FAQ (section 3.1) lists these ways to configure a repeater. Use option A or B on the bench.

| Option | Where | Notes |
|---|---|---|
| A. Web config tool | **In Chrome**, open <https://config.meshcore.io> and connect over USB | Has forms for name, frequency, location and passwords |
| B. Flasher console | **In Chrome**, on the flasher, use the **console** feature over USB | Type the commands below |
| C. Phone app, over the air | **In the MeshCore app**, use Remote Management to log in to the repeater | Good for later changes once installed. The FAQ (section 1.1) says the apps may charge to unlock the wait timer for remote management. |

You can't connect to a repeater over Bluetooth (MeshCore FAQ section 6.3).

## Part 3: Set the club standard settings

Type each command, press Enter, and check the reply before the next one. Replace the parts in `<angle brackets>`.

1. **In the console**, check the firmware version:

   ```
   ver
   ```

2. **In the console**, set the radio preset (USA/Canada):

   ```
   set radio 910.525,62.5,7,5
   ```

3. **In the console**, set the repeater's name (see the [naming convention](../network/standard-settings.md#naming-convention)):

   ```
   set name WR4VR-RPT-<town>-<site>
   ```

4. **In the console**, set the location (decimal degrees; west longitudes are negative):

   ```
   set lat <latitude>
   ```

5. **In the console**:

   ```
   set lon <longitude>
   ```

6. **In the console**, set the transmit power. TBD — verify the club value for this board first:

   ```
   set tx <dbm>
   ```

7. **In the console**, set the zero-hop advert interval (club value TBD — verify; proposed 60 minutes):

   ```
   set advert.interval 60
   ```

8. **In the console**, change the admin password from the default `password`. Read the reply to check it:

   ```
   password <new_password>
   ```

9. **In the password manager**, save the new password against the repeater's name. Do this now, before you forget it.
10. **In the console**, reboot so the radio setting takes effect (no reply is sent):

    ```
    reboot
    ```

11. **In the console**, after it restarts, reconnect and check the settings stuck:

    ```
    get radio
    ```

12. **In the console**:

    ```
    get name
    ```

13. **In the console**, check the clock. If it is wrong, sync it from the app later with `clock sync`:

    ```
    clock
    ```

## Sign-off checklist

Tick each item before the repeater goes to the [bench test](bench-test.md).

- [ ] Firmware type is **Repeater** (`get role` confirms)
- [ ] Firmware version recorded: ________
- [ ] `get radio` shows `910.525,62.5,7,5` (or the current club preset)
- [ ] Name follows `WR4VR-RPT-<town>-<site>` and is 23 characters or fewer
- [ ] Latitude and longitude set (rounded per club policy)
- [ ] Transmit power set to the club value for this board
- [ ] Advert interval set to the club value
- [ ] Admin password changed from `password` and saved in the club password manager
- [ ] Password **not** written anywhere public
- [ ] Repeat is on (`get repeat` shows `on`)
- [ ] Row added to [`inventory/repeaters.csv`](../../inventory/repeaters.csv) (name, board, firmware version)
- [ ] Signed off by: ________ Date: ________
