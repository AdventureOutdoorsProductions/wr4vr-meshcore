# Repeater troubleshooting

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | WR4VR club repeaters |

## Purpose

Common repeater problems and what to try. Work down each list in order; change **one thing at a time**, then test again.

Commands are from the [MeshCore CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md). Answers marked FAQ are from the [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md).

## The flasher can't find or open the device

1. **On the laptop**, try a different USB cable. Many cables are charge-only and carry no data.
2. **In Chrome**, close any other tab or program that might be using the serial port (another flasher tab, a serial monitor).
3. **On Linux**, see FAQ section 6.8 (`Failed to execute 'open' on 'SerialPort'`).
4. **On the board**, put it into bootloader mode if the flasher asks you to. TBD — verify the method for the Solar Node P1.

## Nobody can hear the repeater

1. **In the console**, run `get radio`. It must match [Standard settings](../network/standard-settings.md#radio-preset). If you changed it, did you `reboot`? The radio setting needs a reboot.
2. **In the MeshCore app**, check your companion uses the same preset.
3. **At the repeater**, check the antenna is connected and the cable is not damaged.
4. **In the console**, run `get repeat`. It must be `on`.
5. **In the console**, send `advert` and look for the repeater again in the app.

## The repeater hears others, but messages don't get through

1. **In the console**, run `neighbors` to see which repeaters it hears, and the signal (SNR) of each.
2. The repeater may be "deaf" (not receiving). FAQ section 3.7 suggests `set agc.reset.interval 4`. TBD — verify on a club repeater before using it widely.
3. Check `set flood.max` has not been lowered from the default (64).
4. If repeaters run different firmware versions, see FAQ section 3.9: firmware older than 1.14 drops 2- and 3-byte path packets.

## Can't log in remotely

1. **In the MeshCore app**, check you are using the repeater's own admin password (from the club password manager).
2. If nobody has the password, connect over USB (see Part 2 of [firmware and configuration](firmware-and-config.md)) and set a new one with `password <new_password>`. TBD — verify that the USB console works without the old password.
3. Remote management over the air may need an unlock in the app (FAQ section 1.1).

## The clock is wrong

1. **In the console**, run `clock` to see the time in UTC.
2. **In the MeshCore app**, logged in to the repeater, run `clock sync` to set it from your phone.

## Battery runs flat (solar repeaters)

1. **At the site**, check the panel isn't shaded and is clean.
2. **In the app**, check the battery voltage trend over a few days.
3. TBD — verify whether `powersaving on` (repeater only, default off) is safe for club repeaters, and its effect on message delivery.

## Still stuck

- Ask in the club's MeshCore channel. TBD — verify the club's support channel.
- MeshCore community: the MeshCore Discord, linked from the MeshCore FAQ.
- Write the problem and the fix in this page, so the next person doesn't have to rediscover it.

## Last resort: factory reset

`erase` (serial console only) wipes the repeater. The CLI reference warns: **"This is destructive!"** You'll have to redo [firmware and configuration](firmware-and-config.md) from Part 3.
