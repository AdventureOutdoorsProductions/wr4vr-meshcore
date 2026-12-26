# Starter companion build

| | |
|---|---|
| Makes | A handheld MeshCore companion: a Heltec V4 board, GPS and battery in a 3D-printed case, paired with your phone |
| Status | Draft v0.3. Used once: one unit built and working. |
| Version | Sheet v0.3, for the Heltec WiFi LoRa 32 **V4** (tested on a V4.3). V3 owners: see [Parts you may already have](#parts-you-may-already-have). |
| Time | TBD — verify on the next build. Allow extra for printing the case. |
| Files | Case: [front](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-front.stl), [rear](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-rear.stl) and [buttons](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-buttons.stl). [Credit and license](../../print-files/heltec-v4-h1-plus-case/README.md#source-and-license) |
| Last used | 2026-12-23, one Heltec V4.3 handheld |
| Costs checked | Not yet. Every price below is a placeholder. |

**Who this is for:** anyone who wants a low-cost way onto the mesh, especially members who already own a Heltec V4. You type messages in the MeshCore app on your phone; the radio connects to the phone over Bluetooth.

**Where the facts come from:**

- **Bench** means a club builder's own result from the one unit built on 2026-12-23. It is not an official MeshCore or Heltec statement.
- MeshCore facts come from the official sources in [Sources](../sources.md).
- **TBD — verify** means nobody has checked it yet.

**What the bench unit has proven:** it pairs with the phone app, it exchanged direct messages with a second companion, and the case closes flush with everything inside. **Not tested yet:** a GPS fix after the GPS was glued in.

## Safety

| Hazard | Prevention while working |
|---|---|
| Radio powered without an antenna | Connect the LoRa antenna **before** any power, every time. USB and battery both count as power. |
| LiPo battery: fire if shorted, crushed, punctured or connected backwards | Use a **protected** cell. Check polarity before the first connection. Unplug it and take it out before gluing. Never force the case shut on it, and never charge it unattended. Stop using a swollen or dented cell. |
| Shorting the battery plug | Measure through a JST test lead. Never poke meter probes into the tiny plug. |
| Hot glue and hot nozzle | Battery out of the case first. Small drops. Keep fingers clear until it cools. |
| Fumes that corrode electronics | Don't use acid-cure silicone (the kind that smells of vinegar) near the board. |
| Too much transmit power | Leave the V4's power at the app's default of 10 dBm or lower. See [Transmit power](#transmit-power). |
| Heat in a parked car | Don't leave the radio in a hot car. Matte PLA softens at about 140 °F (bench note), and heat is bad for the battery too. |

PPE: safety glasses when trimming supports or glue.

## Preflight

| # | Check (what, and exactly where) | Expected | If not |
|---|---|---|---|
| 1 | **On the bench**, the battery | Protected 3.7 V LiPo pouch, flat, no dents or swelling | **STOP.** Use another cell. |
| 2 | **On the bench**, battery polarity: plug the battery into a JST test lead and measure the lead with a meter | The battery's + lands on the + side of the board's battery socket | **STOP.** Don't plug it in. Get a battery or lead with the right polarity. |
| 3 | **On the bench**, the antenna and the cable connector it screws onto | One has a center **pin**, the other a center **socket** | **STOP.** Pin to pin or socket to socket is an SMA and RP-SMA mix. They screw together but don't make contact. |
| 4 | **On the bench**, the board's label or order page | 915 MHz version | **STOP.** Other versions are for other regions. |
| 5 | **In the slicer**, the height of the case front, lying flat | **25 mm** | **Fix.** Use the front file from the parts list. |
| 6 | **On the bench**, the screw | M3 x **16** socket head | **Fix.** Other lengths don't work (see [Parts list](#parts-list)). |
| 7 | **On the bench**, the USB cable | A USB-C **data** cable | **Fix.** A charge-only cable can't flash firmware. |

TBD — verify: which side of the board's battery socket is +. Add a photo.

Building more than one? Finish and test one end to end first.

## Parts list

| Ref | Part | Example product | Qty | Est. cost | Source | Notes |
|---|---|---|---|---|---|---|
| C1 | Radio board | Heltec WiFi LoRa 32 **V4**, 915 MHz | 1 | about $27 (verify) | [Rokland](https://store.rokland.com/products/heltec-wifi-lora-32v4-esp32s3-sx1262-lora-node-meshtastic-lorawan) | Bench unit is a V4.3. Price from a search result on 2026-12-23. |
| C2 | LoRa antenna | 915 MHz, bendable, regular SMA | 1 | $TBD (verify) | TBD | Must be made for 915 MHz. See [Proposals for the club](#proposals-for-the-club). |
| C3 | Antenna cable (pigtail) | Board's small LoRa socket to an SMA case connector | 1 | $TBD (verify) | TBD | Rokland lists the board socket as IPEX 1.0. TBD — verify the exact cable and length used. |
| C4 | Battery | 3000 mAh **protected** LiPo pouch, 3.7 V | 1 | $TBD (verify) | TBD | Rokland lists the board's battery socket as SH1.25, 2-pin. Check polarity before first use. |
| C5 | GPS (optional) | L76K module with the 8-pin GNSS plug | 1 | $TBD (verify) | TBD | Plugs into the V4's 8-pin GNSS socket. |
| C6 | Case | [front](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-front.stl), [rear](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-rear.stl) and [buttons](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-buttons.stl) | 1 | $TBD (verify) | Club or member's printer | Print all three. [Credit and license](../../print-files/heltec-v4-h1-plus-case/README.md#source-and-license). |
| C7 | Case screw | M3 x 16 socket head | 1 | $TBD (verify) | Hardware store | Bench: 12 mm never reaches the threads, 14 mm barely catches, 18 mm bottoms out. The original H1 page's M3 x 12 is too short here. TBD — verify: a search summary of the H1+ page says M3 x 14 for the V4, which disagrees with the bench. |
| C8 | Battery cushion | 3M 5925 foam tape | 1 strip | $TBD (verify) | TBD | Leave the liner on the side facing the battery. |
| C9 | USB cable | USB-C data cable | 1 | $TBD (verify) | — | Not charge-only. |
| — | Phone | Android or iPhone with the MeshCore app | 1 | — | You already have one | See [Install the app and pair](#3-install-the-app-and-pair) |

**Estimated total:** $TBD (verify).

**Tools:** 3D printer, hot glue gun, multimeter, JST test lead that fits the battery plug, hex key for the M3 screw.

### Parts you may already have

| You have | What to do |
|---|---|
| Heltec V4 board | Use it. Check that it is the 915 MHz version. |
| Heltec V4, no battery or GPS | You can still get on the mesh: do steps 2, 3 and 5 on USB power, with the antenna connected. Add the rest later. |
| Heltec V3 board | MeshCore has Bluetooth companion firmware for it, so steps 2, 3 and 5 work. The case, screw and assembly steps here are for the V4 only. |
| A V3 case front | Don't pair it with a V4 back. It snaps on, but it is 2 mm too shallow. |
| An antenna from another radio | Use it only if it is made for 915 MHz **and** passes the pin-and-socket check (Preflight 3). A Wi-Fi antenna won't do. |
| A battery from another project | Use it only if it is protected, undamaged, fits the case and passes the polarity check (Preflight 2). |
| M3 x 12 or M3 x 14 screws | Get an M3 x 16. |
| A PLA case | Fine to use. Keep it out of hot cars. |

## Steps

### 1. Print the case

1. **In a browser**, download the [front](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-front.stl), [rear](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-rear.stl) and [buttons](https://github.com/AdventureOutdoorsProductions/wr4vr-meshcore/raw/main/print-files/heltec-v4-h1-plus-case/release/heltec-v4-h1-plus-case-v0.1.0-buttons.stl). To add your name or call sign, start with that same front or rear file and add the text in your slicer.
2. **In the slicer**, lay the front and rear down on their flat outside faces. They open standing on edge. The front should now be **25 mm** tall.
3. **On the printer**, print all three parts. The bench unit is matte PLA; see [Proposals for the club](#proposals-for-the-club) for tougher materials.
4. **On the bench**, remove all support material, especially crumbs on the rim.

### 2. Flash the firmware

1. **On the bench**, connect the antenna cable to the board's **LoRa** socket: the one at the end **opposite the USB-C port**, between the **868** and **915** marks.
   - Don't use the other gold socket, near pin 45. It is for 2.4 GHz, and does nothing without modifying the board.
2. **On the bench**, screw the antenna onto the cable.
3. **On a laptop**, plug the board in with the data cable.
4. **In Chrome**, open the MeshCore flasher: <https://meshcore.io/flasher>.
5. **In the flasher**, select your board (Heltec V4, or Heltec V3).
6. **In the flasher**, choose **Companion** firmware, the **Bluetooth (BLE)** version.
7. **In the flasher**, flash and wait for it to finish. Pick the board's serial port when Chrome asks.

TBD — verify the flasher's exact names for these choices, and add screenshots.

**Why Bluetooth, when the screen also shows a Wi-Fi address?** In MeshCore `companion-v1.19.0`, the V4's Bluetooth firmware also has Wi-Fi built in, and its home screen always has an `IP:` line. Wi-Fi stays off until a network name is saved on the radio, so you can ignore that line. You don't need the separate Wi-Fi version. The USB-only version won't show up on your phone (MeshCore FAQ section 6.4).

### 3. Install the app and pair

1. **On your phone**, install the MeshCore app:
   - Android: [Google Play](https://play.google.com/store/apps/details?id=com.liamcottle.meshcore.android)
   - iPhone: [App Store](https://apps.apple.com/us/app/meshcore/id6742354151?platform=iphone)
2. **In the MeshCore app**, connect to your board over Bluetooth.
3. **When asked for a pairing code**, enter the `Pin:` number on the radio's screen. With a screen, the radio makes a new code each time it starts, unless a fixed one has been set (`companion-v1.19.0`). The FAQ's `123456` is for radios without a screen.
4. **In the MeshCore app**, set your name. Name the radio for its **role**, not its board, for example `Sam-Handheld` ([Naming conventions](../network/naming-conventions.md#members-own-companions)).
5. **In the MeshCore app**, choose the radio preset **USA/Canada (Recommended)** ([Standard settings](../network/standard-settings.md#radio-preset)).
6. **In the MeshCore app**, send a direct message to a second companion and get a reply. Do this **before** you glue anything.

#### Transmit power

The V4 has an amplifier, so the number in the app is not what comes out. From the MeshCore FAQ (section 7.7):

| App setting | V4 output |
|---|---|
| **10 dBm (the firmware's default)** | 22 dBm |
| 22 dBm | 28 dBm |

The FAQ warns that "incorrect power settings can permanently damage your radio hardware." Leave it at 10 or lower. TBD — verify: the club has not set a value for companions, and a cautious reading of the FCC rules is about 21 dBm on this preset ([power limits](../repeater/backbone-standard.md#power-limits-fcc-part-15)).

### 4. Assemble

All of this happens **on the bench**. The glue points, cushion, screw and rim check are bench results. TBD — verify the exact order of steps on the next build.

1. Unplug USB. If the battery is connected, unplug it and take it **out** of the case.
2. If you have a GPS, plug it into the board's 8-pin GNSS socket.
3. Place the board, GPS and antenna connector in the case. Check that the USB-C port, buttons and screen line up with their openings.
4. Add **small** drops of hot glue:
   - at the edges of the GPS
   - at the board corners by the USB-C end
   - at the end opposite the USB-C port, as a backstop

   Keep glue off the antenna sockets, buttons, screen and USB-C port. Never glue the battery.
5. Let the glue cool, then remove every glue string.
6. Stick 3M 5925 foam tape to the **side wall of the case**. Leave the liner **on** the side facing the battery, so the battery is cushioned but never stuck.
7. Check that the antenna is connected.
8. Lay the battery in place, clear of the screw and sharp edges, then plug it in.
9. Clear any glue strings and support crumbs off the rim.
10. Close the case by hand. It should sit flush with no force. **If a gap springs back open, stop** and find what is pushing on the battery.
11. Fit the M3 x 16 screw and tighten it **by hand**.

TBD — photos of the board in the case, the glue points and the finished unit.

### 5. Join the club channels

Follow [Using the mesh: channels](usage.md#channels).

## Pro Tips

- A gap at the USB-C end is probably debris. On the bench unit it was glue strings and support crumbs on the rim.
- Check the 25 mm front height in the slicer. A V3 front snaps onto a V4 back, so a good snap doesn't prove you have the right part.
- Look into both antenna connectors before you order an adapter. SMA and RP-SMA look the same from the outside.

## Checkpoints

| Stage | Expect | Fail | Recover |
|---|---|---|---|
| 1. Print | Front is 25 mm tall, rim is clean | Front is 23 mm | Print the front file from step 1 |
| 2. Flash | Radio restarts and shows its name and a `Pin:` | Flasher can't connect, or no `Pin:` | Try a data cable and Chrome. Flash the Bluetooth version. |
| 3. Pair | App stays connected, preset is USA/Canada (Recommended), and a direct message gets a reply | No reply from a nearby radio | Check the preset, the LoRa socket and the pin-and-socket match |
| 4. Assemble | Case is flush all round and stays shut before the screw goes in | Gap at the USB-C end, or it springs open | Stop. Clear the rim, then find what is pushing on the battery. |
| 4. GPS (if fitted) | A fix, outdoors with a clear view of the sky | No fix | TBD — verify: not yet tested on the bench unit after gluing |
| 5. Channels | Someone hears your test message on the club channel | Nobody hears it | [Companion troubleshooting](troubleshooting.md) |

## Proposals for the club

These came out of the first build. The club has **not** decided them.

| Proposal | Why |
|---|---|
| Use the [H1+ case](../../print-files/heltec-v4-h1-plus-case/README.md) as the Starter case for now | The bench unit fits and closes flush with a 3000 mAh battery and GPS. A case of our own design may come later (TBD — verify); this one would then stay as a second option. |
| Use **regular SMA** as the club's standard antenna connector | RP-SMA looks the same but doesn't make contact, so one standard avoids dead radios and lets members share antennas |
| Print club cases in **PETG V0**, and in **PC** for radios kept in vehicles | Matte PLA, used for the first case, softens at about 140 °F |
| Name radios by **role**, not board model | The name still makes sense after a board swap |

TBD — verify the heat ratings of the exact PETG V0 and PC filaments before the club chooses.
