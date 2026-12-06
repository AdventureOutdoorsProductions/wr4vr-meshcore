# Standalone companion build

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | LilyGO T-Deck (and T-Deck Plus) |
| Costs checked | Not yet. Every price below is a placeholder. |

## Who this is for

A handheld with its own screen and keyboard. You can send messages **without a phone**. Good for go-kits and for members who don't want to depend on a phone.

## Bill of materials

| Ref | Part | Example product | Qty | Est. cost | Source | Notes |
|---|---|---|---|---|---|---|
| C1 | Handheld | LilyGO T-Deck or T-Deck Plus, 915 MHz version | 1 | $TBD (verify) | LilyGO, or a reseller. TBD — add product page link. | Buy the 915 MHz version. |
| C2 | Battery | LiPo cell with protection, if not included | 1 | $TBD (verify) | — | TBD — verify what is included. |
| C3 | Antenna | 915 MHz antenna, if not included | 1 | $TBD (verify) | — | TBD — verify. |
| C4 | microSD card (optional) | 16 or 32 GB, formatted FAT32 | 1 | $TBD (verify) | — | MeshCore FAQ section 4.5 says 16 and 32 GB cards work, formatted FAT32. TBD — verify what it is used for (maps). |
| C5 | USB cable | Data cable | 1 | $TBD (verify) | — | |

**Estimated total:** $TBD (verify).

## About T-Deck firmware

The MeshCore FAQ (section 1.1) says the T-Deck firmware is free to download and most features cost nothing. A paid registration key from the developer (Ripple Radios) unlocks deeper map zoom and remote repeater administration over the air. **You don't need the registration to send messages.**

A T-Deck user guide is linked from the MeshCore FAQ, section 4.1.

## 1. Flash the firmware

From the MeshCore FAQ, section 4.2:

1. **On the T-Deck**, make sure it is turned off.
2. **On the laptop**, connect the USB cable to the T-Deck.
3. **On the T-Deck**, press and keep holding the trackball.
4. **On the T-Deck**, turn it on while still holding the trackball.
5. **On the laptop**, wait for the USB connection sound, then release the trackball. The T-Deck is now in flashing mode.
6. **In Chrome**, open the MeshCore flasher: <https://meshcore.io/flasher>, select the T-Deck, and flash the firmware.

> **TBD — verify:** Which firmware entry to choose in the flasher for standalone use (with the screen and keyboard). The MeshCore source also has "companion radio" builds for the T-Deck that pair with a phone instead. Confirm on the flasher and write the exact choice here.

## 2. Set up

1. **On the T-Deck**, set your name.
2. **On the T-Deck**, set the radio preset to **USA/Canada (Recommended)** ([Standard settings](../network/standard-settings.md#radio-preset)). TBD — verify where this setting is on the T-Deck menu.

## 3. Join the club channels

Follow [Using the mesh: channels](usage.md#channels).

The T-Deck enters channel keys in **base64**, not hex (MeshCore FAQ section 4.6). For example, the default Public channel key is `izOH6cXN6mrJ5e26oRXNcg==` on the T-Deck (the third character is a capital letter O, not zero). The T-Deck keyboard has no `=` key: tap the text box to open the on-screen keyboard.

## Done when

- [ ] The T-Deck shows the club repeaters (if in range)
- [ ] Radio preset is USA/Canada (Recommended)
- [ ] You sent a test message on the club channel and someone heard it
