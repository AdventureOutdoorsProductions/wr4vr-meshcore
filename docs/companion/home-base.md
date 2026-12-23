# Home base companion build

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 (part updated 2026-12-23) |
| Applies to | Any companion board connected to a fixed attic or rooftop antenna |
| Costs checked | Not yet. Every price below is a placeholder. |

## Who this is for

Members who want reliable mesh access at home. A companion radio indoors, connected by cable to an antenna in the attic or on the roof. Height makes a big difference at 915 MHz.

A home base is still a **companion**: it does not repeat messages for others. If your home is a good high site, consider [hosting a repeater](../network/site-selection.md) too.

## Bill of materials

| Ref | Part | Example product | Qty | Est. cost | Source | Notes |
|---|---|---|---|---|---|---|
| C1 | Radio board | Heltec V3/V4, or RAK4631 WisBlock kit | 1 | $TBD (verify) | See [Starter build](starter.md) | Must have an antenna connector you can attach a cable to. TBD — verify the connector type. |
| C2 | Antenna | 915 MHz antenna for attic or outdoor use, for example the Rokland 5.8 dBi fiberglass antenna used on club repeaters | 1 | $TBD (verify) | Rokland. TBD — add link. | |
| C3 | Coax cable | Low-loss coax, as short as possible, with the right connectors | 1 | $TBD (verify) | TBD | Long or thin cable loses much of the signal at 915 MHz. TBD — verify a recommended cable type and maximum length. |
| C4 | Adapter | Connector adapter, if needed | 1 | $TBD (verify) | TBD | |
| C5 | Surge arrestor and grounding | For **outdoor** antennas only | 1 | $TBD (verify) | TBD | See [Install: grounding](../repeater/install.md#grounding-and-surge-protection). |
| C6 | Power | USB power supply | 1 | $TBD (verify) | — | |

**Estimated total:** $TBD (verify).

## 1. Flash and pair

Follow steps 2 and 3 of the [Starter build](starter.md) (flash Companion BLE firmware, pair with the app, set the USA/Canada preset).

The radio can also connect over Wi-Fi. The MeshCore FAQ (section 7.6) says you must compile that firmware yourself, but in `companion-v1.19.0` the Heltec V3 and V4 Bluetooth firmware already includes Wi-Fi, off until a network name is saved ([source](../sources.md#facts-checked-against-the-meshcore-source-code)). That is an advanced option and not covered here. Never commit a Wi-Fi password to this repository.

## 2. Install the antenna

1. **In the attic or on the roof**, mount the antenna vertically, as high as you can safely reach, away from metal ducts and wiring.
2. **On the roof**: follow [Install: safety, grounding and weatherproofing](../repeater/install.md). Outdoor antennas must be grounded.
3. **Indoors**, run the coax to the radio. Connect the antenna **before** powering on the radio.

## 3. Join the club channels

Follow [Using the mesh: channels](usage.md#channels).

## Done when

- [ ] You can see more club repeaters than with the radio's own small antenna
- [ ] Outdoor antenna (if any) is grounded and weatherproofed
- [ ] You sent a test message on the club channel and someone heard it
