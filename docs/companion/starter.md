# Starter companion build

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Heltec V3 or Heltec V4 companion, paired with a phone |
| Costs checked | Not yet. Every price below is a placeholder. |

## Who this is for

The cheapest way onto the mesh. A small radio board in a 3D-printed case, paired with your phone over Bluetooth. You type messages in the MeshCore app on your phone.

## Bill of materials

| Ref | Part | Example product | Qty | Est. cost | Source | Notes |
|---|---|---|---|---|---|---|
| C1 | Radio board | Heltec WiFi LoRa 32 V3 **or** V4, 915 MHz version | 1 | $TBD (verify) | Heltec, or a reseller. TBD — add product page link. | Buy the **915 MHz** (US) version. MeshCore has companion firmware for both (see [Sources](../sources.md)). |
| C2 | Antenna | The antenna supplied with the board, or a better 915 MHz antenna | 1 | $TBD (verify) | — | TBD — verify the connector type for each board. |
| C3 | Case | 3D-printed case for the board | 1 | $TBD (verify) | Club printer or a member's printer | TBD — verify which case design the club uses, and link its file in [`configs/`](../../configs/README.md) or the club's shared folder. |
| C4 | Battery (optional) | LiPo cell with protection and the board's battery connector | 1 | $TBD (verify) | — | TBD — verify the connector and a safe cell size. Without it, run from USB power. |
| C5 | USB cable | Data cable matching the board's port | 1 | $TBD (verify) | — | Must carry data, not charge-only. |
| — | Phone | Android or iPhone with the MeshCore app | 1 | — | You already have one | See [apps](#3-install-the-app-and-pair) |

**Estimated total:** $TBD (verify).

**Heltec V4 note:** the MeshCore FAQ (section 7.7) has a table of transmit power settings for the V4 and warns that "incorrect power settings can permanently damage your radio hardware." Check it before changing the V4's power.

## 1. Assemble

1. **On the bench**, connect the antenna to the board **before** powering it on. Never run the radio without its antenna.
2. **On the bench**, fit the board (and battery, if used) into the case.

## 2. Flash the firmware

1. **On a laptop**, plug the board in with the data cable.
2. **In Chrome**, open the MeshCore flasher: <https://meshcore.io/flasher>.
3. **In the flasher**, select your board (Heltec V3 or Heltec V4).
4. **In the flasher**, choose **Companion** firmware, the **Bluetooth (BLE)** version. The USB-only version won't show up on your phone (MeshCore FAQ section 6.4).
5. **In the flasher**, flash and wait for it to finish. Pick the board's serial port when Chrome asks.

TBD — verify the flasher's exact names for these choices, and add screenshots after the first build day.

## 3. Install the app and pair

1. **On your phone**, install the MeshCore app:
   - Android: [Google Play](https://play.google.com/store/apps/details?id=com.liamcottle.meshcore.android)
   - iPhone: [App Store](https://apps.apple.com/us/app/meshcore/id6742354151?platform=iphone)
2. **In the MeshCore app**, connect to your board over Bluetooth.
3. **When asked for a pairing code**, enter the default code `123456` (MeshCore FAQ section 6.5). If the board's screen shows a different code, use that one. TBD — verify on a Heltec V3 and V4.
4. **In the MeshCore app**, set your name (suggestions in [Naming conventions](../network/naming-conventions.md#members-own-companions)), and choose the radio preset **USA/Canada (Recommended)** ([Standard settings](../network/standard-settings.md#radio-preset)).

## 4. Join the club channels

Follow [Using the mesh: channels](usage.md#channels).

## Done when

- [ ] Your board shows up and stays connected in the app
- [ ] Radio preset is USA/Canada (Recommended)
- [ ] You can see at least one WR4VR repeater (if you're in range)
- [ ] You sent a test message on the club channel and someone heard it
