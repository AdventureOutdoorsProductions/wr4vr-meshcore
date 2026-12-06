# Site selection

| | |
|---|---|
| Status | Draft v0.1 |
| Last reviewed | 2026-12-06 |
| Applies to | Choosing and approving every repeater site |

## Purpose

A repeater is only as good as its site. This page explains what makes a good site, how to predict coverage on a computer, how to test it in the field, and what to agree with the site host before installing anything.

## Steps at a glance

1. Find candidate sites, give each a [site code](naming-conventions.md#site-codes), and add each one to [`inventory/candidate-sites.csv`](../../inventory/candidate-sites.csv).
2. Score each site against the criteria below.
3. Run a coverage prediction for the best sites.
4. Field-test the top sites with a real radio.
5. Get the host's permission, using the checklist at the end.
6. Install, following [Install](../repeater/install.md).

## Candidate site criteria

Score each site 0 (poor), 1 (okay) or 2 (good) on each line.

| Criterion | What "good" looks like | Why it matters |
|---|---|---|
| Height | High above the surrounding ground: a hilltop, tower, tall building or tall tree line | LoRa at 915 MHz needs a clear line of sight; height clears trees and houses |
| Clear view | Few trees, hills or buildings in the directions we need | Leaves and buildings absorb 915 MHz signals |
| Links to other repeaters | Can see at least one other planned or installed club repeater | Repeaters that can't hear each other form islands |
| Covers people | Covers where members live, work and drive | Coverage nobody uses is wasted |
| Sun (solar sites) | Mostly unshaded, facing south | The Solar Node P1 runs on sun and battery |
| Power (mains sites) | Outlet close by, if not solar | |
| Access | We can reach it safely to install and service it | Repeaters need firmware updates and battery checks |
| Host | A willing, stable host (club member, business, church, public agency) | Moving a repeater is a lot of work |
| Safety | No climbing near power lines; roof access is safe | See [Install](../repeater/install.md) |
| Low interference | Not right next to other 900 MHz transmitters | Nearby transmitters can deafen a receiver |

Record the total score in the `notes` column of [`candidate-sites.csv`](../../inventory/candidate-sites.csv).

## Coverage prediction tools

Prediction tools draw an estimated coverage map from terrain data. They give you a starting point; they don't replace a field test.

| Tool | What it does | Notes |
|---|---|---|
| TBD — verify | Radio coverage prediction from terrain data | Ask the MeshCore and ham community which tool fits 915 MHz LoRa best; record the choice here |
| TBD — verify | Line-of-sight (path profile) between two points | Useful for checking a repeater-to-repeater link |

> **TBD — verify:** No coverage tool is named in the official MeshCore sources read for these docs. The club should pick one, test it against a field test, and record the decision (tool name, link, settings used) here.

When you run a prediction, use these inputs:

- Frequency, bandwidth and spreading factor from [Standard settings](standard-settings.md).
- Antenna height above ground (measured on site, not guessed).
- Antenna gain: 5.8 dBi for the Rokland prototype antenna (from the product listing; TBD — verify on the product page).
- Transmit power: see [Standard settings](standard-settings.md).

Save a screenshot of each prediction in [`diagrams/`](../../diagrams/README.md), named as in [Naming conventions](naming-conventions.md#files-in-this-repository) (for example `villarica-1-prediction.png`).

## Field test method

Do this before asking a host for a long-term install.

**What you need:**

- A repeater flashed and configured with the [standard settings](standard-settings.md) (a bench-tested spare is fine).
- A temporary mount at the planned height (a painter's pole or mast). Never power the radio without its antenna connected.
- A companion with the MeshCore phone app.
- A second person with a companion, driving or parked at test points.

**Steps:**

1. **At the candidate site**, put the test repeater at the planned height and power it on.
2. **In the MeshCore app on your phone**, send a flood advert from your companion and check that the repeater shows up.
3. **At each test point** (pick 5 to 10 places that matter: members' homes, main roads, the next repeater site), the second person sends a message on the test channel.
4. **In a notes app or on paper**, record for each test point: place, time, whether the message got through, and the signal readings (SNR and RSSI) the app shows.
5. **From the test repeater**, check which other repeaters it can hear (the `neighbors` command; see [firmware and configuration](../repeater/firmware-and-config.md)).
6. **Back home**, add the results to the site's row in [`candidate-sites.csv`](../../inventory/candidate-sites.csv).

> **TBD — verify:** What SNR value counts as a good link for the USA/Canada preset. Agree a pass mark after the first few field tests and write it here.

## Host permission checklist

Before installing anything, agree these points with the site host. Write them down; an email the host replies to is fine. Use the [Install](../repeater/install.md#host-agreement) host agreement section as the template.

- [ ] The host owns the site or has authority to approve the install.
- [ ] Exact mounting location agreed (photo or sketch).
- [ ] Power source agreed (solar, or which outlet).
- [ ] Access agreed: who may visit, how much notice, any keys or escorts.
- [ ] Insurance or liability questions answered. TBD — verify whether the club has coverage for equipment on hosted sites.
- [ ] Who to call if there is a problem, on both sides (use club contact details, not personal ones, in any public document).
- [ ] How the host can ask for removal, and how much notice the club needs.
- [ ] Whether the host wants to be named publicly. Default: do **not** name hosts in this public repository. Use a site code in [`inventory/repeaters.csv`](../../inventory/repeaters.csv).
- [ ] Grounding and surge protection approach agreed (see [Install](../repeater/install.md)).

## Privacy

This repository is public. Never put a host's name, phone number, email or street address in it. Use a [site code](naming-conventions.md#site-codes) (for example `VillaRica-1`) and keep host contact details in the club's private records.
