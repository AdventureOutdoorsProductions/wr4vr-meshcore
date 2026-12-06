# Companion troubleshooting

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Every companion build |

## Purpose

Common problems with companions and what to try. Try one fix at a time, then test again. Answers marked FAQ are from the [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md).

## My companion doesn't show up in Bluetooth

1. Check you flashed the **Bluetooth (BLE)** companion firmware, not the USB-only one (FAQ 6.4).
2. **On your phone**, make sure Bluetooth is on and the MeshCore app is allowed to use it.
3. **On the device**, restart it.

## It asks for a Bluetooth pairing code

The default code is `123456` (FAQ 6.5). If the device has a screen showing a different code, use that.

## It paired before, but won't connect now

1. **In your phone's Bluetooth settings**, remove (forget) the device.
2. **In the MeshCore app**, connect again and re-pair.

## My Heltec V3 keeps dropping its Bluetooth connection

The FAQ (section 6.6) says the Heltec V3 has a very small Bluetooth antenna with a range of only a few feet. Keep your phone close to it. The FAQ describes a hardware modification; only try it if you're comfortable soldering.

## My device seems corrupted

The FAQ (section 6.7) has steps to export your settings, factory reset, and re-pair. Export first so you don't lose your contacts and channels.

## I can't hear anyone

1. **In the MeshCore app**, check the radio preset is **USA/Canada (Recommended)** ([Standard settings](../network/standard-settings.md#radio-preset)).
2. **On the device**, check the antenna is connected.
3. Move higher or outdoors. Walls, hills and trees block 915 MHz.
4. Send a flood advert, then wait a few minutes.
5. Check the club's repeater map or list for coverage near you. TBD — verify where the club will publish coverage.

## My messages don't get through

1. A **channel** message floods; if nobody in range has a repeater path to the other person, it can't arrive.
2. A **direct** message uses a remembered path. If that path is broken it fails after 3 tries, then floods (FAQ 5.3). Try again after sending a flood advert.

## The flasher won't connect

- Use a USB **data** cable, not a charge-only one.
- Use the **Chrome** browser.
- On Linux, see FAQ 6.8.
- T-Deck: put it in flashing mode first (see [Standalone build](standalone.md#1-flash-the-firmware)).

## Still stuck

Ask at a club meeting or on the club's MeshCore channel (TBD — verify). When you find a fix, add it to this page.
