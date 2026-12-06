# Pocket companion build

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Seeed SenseCAP T1000-E or RAK WisMesh Tag, paired with a phone |
| Costs checked | Not yet. Every price below is a placeholder. |

## Who this is for

A small, ready-made tracker-style device that fits in a pocket or on a keyring. No case to print, no soldering. You type messages in the MeshCore app on your phone.

## Bill of materials

| Ref | Part | Example product | Qty | Est. cost | Source | Notes |
|---|---|---|---|---|---|---|
| C1 | Pocket device | Seeed SenseCAP Card Tracker T1000-E **or** RAK WisMesh Tag | 1 | $TBD (verify) | Seeed Studio or RAKwireless, or a reseller. TBD — add product page links. | Buy the 915 MHz / US version if there is a choice. MeshCore has companion firmware for both (see [Sources](../sources.md)). Battery and antenna are built in. TBD — verify. |
| C2 | Charging cable | The cable that matches the device | 1 | Included? TBD (verify) | — | TBD — verify whether the T1000-E's magnetic charging cable carries data for flashing. |
| — | Phone | Android or iPhone with the MeshCore app | 1 | — | — | |

**Estimated total:** $TBD (verify).

## 1. Flash the firmware

1. **On a laptop**, connect the device with its cable.
2. **In Chrome**, open the MeshCore flasher: <https://meshcore.io/flasher>.
3. **In the flasher**, select your device (T1000-E or WisMesh Tag).
4. **In the flasher**, choose **Companion** firmware, the **Bluetooth (BLE)** version.
5. **In the flasher**, flash and wait for it to finish.

TBD — verify whether either device needs a button held to enter flashing mode, and add the steps here.

## 2. Install the app and pair

1. **On your phone**, install the MeshCore app ([Android](https://play.google.com/store/apps/details?id=com.liamcottle.meshcore.android), [iPhone](https://apps.apple.com/us/app/meshcore/id6742354151?platform=iphone)).
2. **In the MeshCore app**, connect to the device over Bluetooth.
3. **When asked for a pairing code**, enter the default `123456` (MeshCore FAQ section 6.5).
4. **In the MeshCore app**, set your name and choose **USA/Canada (Recommended)** ([Standard settings](../network/standard-settings.md#radio-preset)).

## 3. Join the club channels

Follow [Using the mesh: channels](usage.md#channels).

## Done when

- [ ] The device stays connected in the app
- [ ] Radio preset is USA/Canada (Recommended)
- [ ] You sent a test message on the club channel and someone heard it
