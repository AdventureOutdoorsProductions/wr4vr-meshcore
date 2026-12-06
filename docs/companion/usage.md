# Using the mesh

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Every member using a companion on the WR4VR mesh |

## What MeshCore is

MeshCore is free, open-source software for sending text messages over small, low-power LoRa radios, with no cell service or internet. It runs licence-free in the 915 MHz band under FCC Part 15, so **you don't need a ham licence** to use it.

- Your **companion** is your personal radio. Most pair with a phone app; the T-Deck has its own screen.
- **Repeaters** are club radios at high sites that pass your message along to people out of your direct range.
- Only repeaters pass messages along. Companions don't ([MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 5.2).

Need a companion? See the build sheets: [Starter](starter.md), [Pocket](pocket.md), [Standalone](standalone.md), [Home base](home-base.md).

## Apps

| App | Link |
|---|---|
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.liamcottle.meshcore.android) |
| iPhone and iPad | [App Store](https://apps.apple.com/us/app/meshcore/id6742354151?platform=iphone) |
| Web browser (for USB companions) | <https://app.meshcore.nz> |

These links are from the [MeshCore README](https://github.com/meshcore-dev/MeshCore). The MeshCore FAQ (section 1.1) says the phone apps are "freemium": messaging is free; some advanced features may need a paid unlock.

## Radio settings

Use the preset **USA/Canada (Recommended)**. See [Standard settings](../network/standard-settings.md#radio-preset). If your radio is on a different preset, you won't hear anyone.

## Adverts: letting others find you

An **advert** announces your name and public key so others can message you. Companions only send an advert when you tap the advert button ([MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 2.4). There are two kinds:

- **Zero hop:** heard only by radios in your direct range.
- **Flood:** passed along by every repeater that hears it.

Send a flood advert when you first join, or when you've moved to a new area. Don't send them over and over; every flood advert uses airtime across the whole mesh.

## Channels

A **channel** is a group chat. Everyone with the channel's key can read it.

| Channel | Who can read it | How to join |
|---|---|---|
| Public | Anyone using MeshCore | Already in the app by default. TBD — verify. |
| WR4VR club channel (proposed name `WR4VR`, see [Naming conventions](../network/naming-conventions.md#channels)) | Club members | TBD — verify. The club will decide the name and share the key in person, by QR code, at meetings. |
| Test channel | Anyone testing | TBD — verify whether the club wants a separate test channel. |

**Joining by QR code:** a MeshCore channel QR code holds a link in the form `meshcore://channel/add?name=<name>&secret=<secret>` ([MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), section 7.5). Scan it with the MeshCore app. TBD — verify the exact app steps and add screenshots.

**The Public channel key:** the FAQ (section 5.6) gives the default Public channel key as `8b3387e9c5cdea6ac9e5edbaa115cd72` (hex, for the phone apps). The T-Deck uses the same key in base64: `izOH6cXN6mrJ5e26oRXNcg==`.

> **This repository is public.** Never post a private channel key here, in a GitHub issue, or on the club web site. Anyone who has the key can read the channel.

Channel messages always flood across the mesh (FAQ section 5.5), so keep them short and don't send them too often.

## Direct messages

You can message one person directly once you have their contact (from their advert). The app remembers the path that worked and uses it next time. If that path stops working, the message fails after 3 tries and the app falls back to flooding, unless you turned that off (FAQ section 5.3).

## Etiquette

- Keep messages short. Everyone shares the same airtime.
- Don't use the mesh for emergencies instead of 911. It is a best-effort hobby network with no guarantee of delivery.
- Be courteous. The Public channel is open to everyone, not just club members.
- Don't send flood adverts on a timer.
- Never share someone else's location or details without asking.

## Getting help

- [Companion troubleshooting](troubleshooting.md)
- Ask at a club meeting or on the club's MeshCore channel. TBD — verify the club's support contact.
- Club web site: [wr4vr.org](https://wr4vr.org)
