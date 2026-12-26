# Companion troubleshooting

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-23 |
| Applies to | Every companion build |

## Purpose

Common problems with companions and what to try. Try one fix at a time, then test again. Answers marked FAQ are from the [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md). Answers marked **Bench** are a club builder's own results, not an official source.

## My companion doesn't show up in Bluetooth

1. Check you flashed the **Bluetooth (BLE)** companion firmware, not the USB-only one (FAQ 6.4).
2. **On your phone**, make sure Bluetooth is on and the MeshCore app is allowed to use it.
3. **On the device**, restart it.

## It asks for a Bluetooth pairing code

- **Radio with a screen (such as a Heltec V3 or V4):** enter the `Pin:` number on its screen. It changes each time the radio starts, unless a fixed one has been set ([source](../sources.md#facts-checked-against-the-meshcore-source-code)).
- **Radio without a screen:** the default code is `123456` (FAQ 6.5).

## It paired before, but won't connect now

1. **In your phone's Bluetooth settings**, remove (forget) the device.
2. **In the MeshCore app**, connect again and re-pair.

## My Heltec V3 keeps dropping its Bluetooth connection

The FAQ (section 6.6) says the Heltec V3 has a very small Bluetooth antenna with a range of only a few feet. Keep your phone close to it. The FAQ describes a hardware modification; only try it if you're comfortable soldering.

## My Heltec shows an IP address

That is normal on the Bluetooth firmware, which also has Wi-Fi built in. Wi-Fi stays off until a network name is saved on the radio ([source](../sources.md#facts-checked-against-the-meshcore-source-code)). Leave the screen out of photos you share if it shows a real address.

## My Heltec V4 hears little or nothing, even up close

**Disconnect USB and the battery first.** Then check, on the bench:

1. The antenna cable is on the **LoRa** socket, at the end opposite the USB-C port, between the 868 and 915 marks. The other gold socket is for 2.4 GHz (Bench).
2. The antenna and its connector have one center **pin** and one center **socket**. SMA and RP-SMA screw together but don't make contact (Bench).

## My Heltec V4 case won't close flush

All from the bench. See the [Starter build](starter.md#4-assemble).

1. Clear glue strings and support crumbs off the rim. This caused the gap at the USB-C end on the first unit.
2. If the gap springs back open, **stop**. Something is pushing on the battery. Find it before you close the case.
3. Measure the case front. It should be 25 mm tall. A 23 mm front is the V3 part.
4. Check the screw is M3 x 16. A 12 mm screw never reaches the threads, and an 18 mm one bottoms out.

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
