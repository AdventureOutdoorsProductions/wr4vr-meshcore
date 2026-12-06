# Repeater install

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Installing any WR4VR club repeater at a host site |

## Purpose

How to mount a repeater safely, protect it from lightning and weather, and agree terms with the site host.

**Safety first.** If any step needs climbing, roof work or work near power lines, stop and get help from someone qualified. No repeater is worth a fall.

## Before you go

- [ ] The repeater passed every [bench test](bench-test.md) checkpoint.
- [ ] The site passed [site selection](../network/site-selection.md), including a field test.
- [ ] The [host agreement](#host-agreement) is done.
- [ ] Weather is dry, with no storms forecast.
- [ ] At least two people are going. Never install alone.

## Mounting

1. **At the site**, confirm the mounting spot agreed with the host.
2. **At the site**, fix the mount (clamp or bracket) firmly. It must not move in wind.
3. **At the site**, mount the antenna **vertical**. TBD — verify the Rokland antenna's recommended orientation and mounting hardware from its product page.
4. **At the site**, keep the antenna clear of metal objects and other antennas. TBD — verify a recommended spacing.
5. **At the site**, for solar: point the panel south with no shade during the middle of the day. TBD — verify the Solar Node P1 panel tilt guidance from Seeed.
6. **At the site**, connect the antenna before powering on.
7. **At the site**, secure cables with UV-rated (black) cable ties, with a **drip loop** (a downward U-bend) before any connector or entry point, so rain runs off instead of into it.

## Grounding and surge protection

Lightning and static build-up can destroy a repeater and damage the host's property. Ground every outdoor install.

> **TBD — verify:** These are general principles, not a design. Before Phase 1 installs, have a qualified club member (or an electrician) review the club's grounding approach against the National Electrical Code (Article 810 covers antenna systems) and local code, and write the result here.

- Fit a coax surge arrestor between the antenna and the radio, close to where the cable enters a building or enclosure, and ground it.
- Bond the mast or mount and the surge arrestor to the building's grounding system, using a short, direct ground wire. Don't create a separate, unbonded ground rod.
- Keep ground wire runs short and straight; avoid sharp bends.
- On a tower or shared structure, follow the owner's grounding rules.

## Weatherproofing

- Wrap every outdoor coax connector: first a layer of self-amalgamating (self-fusing) tape, stretched as you wrap, then UV-rated electrical tape over it.
- Wrap from bottom to top, so each layer overlaps like roof shingles.
- Use drip loops before connectors and cable entries.
- Check that the repeater enclosure's seals and cable glands are closed. TBD — verify the P1's rated weather protection.

## After the install

1. **In the MeshCore app**, check the repeater appears and messages get through it.
2. **In the MeshCore app**, using Remote Management, run `neighbors` on the repeater's command line to see which other repeaters it hears. Write them down.
3. **On the GitHub website**, update the repeater's row in [`inventory/repeaters.csv`](../../inventory/repeaters.csv): site code, county, host role, install date, last check. No host names or addresses.
4. **On a phone or camera**, take photos of the install for the club's records (not for this public repository unless they show nothing private).

## Host agreement

Agree these points with the host in writing before install (an email reply is fine). See also the [host permission checklist](../network/site-selection.md#host-permission-checklist).

> **TBD — verify:** The club should turn this into a one-page agreement, reviewed by club officers. This list is a starting point, not legal advice.

| Topic | What to agree |
|---|---|
| What | One small LoRa radio and antenna, low power, licence-free under FCC Part 15, owned by the WR4VR club |
| Where | Exact mounting spot (photo or sketch) |
| Power | Solar (no host power needed), or which outlet, and the expected power use (TBD — verify) |
| Access | Who may visit, how much notice, any keys or escorts |
| Contacts | A club contact for problems (use the club's contact, not a personal one, in public documents) |
| Removal | The host can ask for removal at any time; the club removes it within an agreed time |
| Liability | Insurance and damage responsibilities. TBD — verify the club's position. |
| Privacy | Whether the host may be named publicly. Default: not named. |
| Review | Check in with the host once a year |
