# APRS MAP 2.5.7

[中文说明](README.zh-CN.md)

## Why I built it

I bought my UV-K1 on 7 November 2026 and have been learning amateur radio ever since. This app took me from using the radio to writing for it.

Its most useful trick is giving a GPS-less UV-K1 a position. The radio has no GPS module, but press MENU and a **nearby** station's coordinates become your own. A distant station's fix is useless to you; the radio standing next to you is not. Distance, ordering and your own beacon then work from that position.

It suits any outdoor group that spreads out: convoys, hiking parties, climbing teams, event marshals, search and rescue. Who is ahead, who is behind, how far apart, who fell back. One screen instead of a round of voice checks, and the comment row carries short messages such as "rest area ahead", "lunch stop", "ridge 2 clear".

Thanks to **Armel (F4HWN)** and the firmware contributors for the firmware and overlay-app platform that made this possible.

## APRS MAP 2.5.7

An overlay app for UV-K1 radios running **F4HWN v7.0.0 Fusion** or newer (on the v6 series, use Labs; Labs was merged into Fusion in v7). APRS MAP plots the APRS stations your radio hears: callsign, full coordinates, distance and the comment each one sends. No GPS, phone or external TNC needed.

![Simulated 24-station convoy in APRS MAP](screenshot-convoy-simulator.png)

*Simulator demonstration with 24 stations along a winding mountain road. Live operation shows the stations actually received.*

## What changed since 2.5.1

- **The station list survives a restart.** The table is parked in the app's own asset block when you leave, and read back on the next start, so a slot change or a power cycle no longer empties the screen.
- **`0` clears the table**, for the start of a new net or a new day.
- **The selected station blinks** instead of holding a steady mark: its four corners light for half a second and go dark for half a second, so the pick is obvious at a glance.
- **Mic-E beacons now show their comment.** The comment offset is decoded for Mic-E reports too, so those stations carry the text they actually send instead of a blank second row.
- Internal tidy-up: two timers and two page flags were folded into single counters, and the comment offset is now computed in one place instead of being guessed twice. Code size went from 4096 to 4092 bytes.
- **Callsign charset relaxed (2.5.7).** The `0x20–0x5F` test on the AX.25 source address and the header-byte pre-filter are both gone. A station sending lower case, or any byte outside the textbook set, used to have its whole frame rejected and never reached the map; now the call is kept as sent, and a byte the font has no glyph for is drawn as `.`. Code size 4072 bytes.
- Reception, map projection, distance, ordering and MENU behaviour are unchanged from 2.5.1.

## Features

- **A position without GPS:** adopt a nearby station's coordinates as your own with one key press, then use it for distance, ordering and your own beacon.
- Live AFSK 1200 / AX.25 UI reception from the radio audio, with three software slicers.
- Plain and Mic-E position decoding; timestamped reports also place stations on the map.
- Up to 32 callsign+SSID slots; a repeat refreshes the position, and the oldest entry is evicted when full.
- The table is kept across app restarts, so a station heard an hour ago is still on the map.
- A map that fits the whole group to the screen.
- The selected station blinks; your own position is a steady hollow frame (see *Reading the screen* below).
- Info row: callsign, 0.01-minute coordinates without the slash, and distance with a `K` suffix.
- Comment row: up to 63 characters, shown as sent. Over 32 characters it pages every 2.5 seconds; switching stations returns to page one.
- Your position is loaded from the radio at startup and can be replaced at any time with MENU.
- Up/Down steps through stations by distance, or by arrival order before a position is set.
- Status row: app name, station count, a `MENU SET GPS` hint and the battery icon.

## Reading the screen

Three marks, three shapes. Nothing to memorise and no colour to tell apart:

- **Blinking plus:** the station you have selected. Up/Down moves the selection, and the blink moves with it: half a second lit, half a second dark.
- **Steady plus:** any other station the radio has heard. Its position comes from that station's own APRS position report.
- **Hollow 3×3 frame:** your own position, the coordinate stored in APRS TX. It never blinks and never moves; it is the reference for distance and ordering. The radio has no GPS, so press MENU on a station beside you first, and only then does the frame appear on the map.

The map is the top of the screen. The two text rows below it show the selected station: callsign, full coordinates and distance on the first, and the comment that came with its position report on the second.

## Installation

1. Run **v7.0.0 Fusion** or newer, in normal mode (on the v6 series, use Labs).
2. Tune to your local APRS frequency in FM.
3. Install `APRSMAP-v2.5.7.app` into a free slot with UV Studio.
4. Run **APRS MAP** from the Apps menu.

## Keys

- **Up / Down:** another station, by distance or by arrival order.
- **MENU:** make the selected station's coordinates your own. **This replaces the position already stored in the radio.**
- **0:** empty the station table.
- **EXIT:** leave the app.

## Limitations

- Frames over 160 bytes are dropped, which leaves stack space for the comment store.
- Base-91 compressed positions are not decoded; those stations are not plotted.
- Callsigns are stored as sent, lower case included; a byte the font has no glyph for shows as `.`.
- Comments from base-91 compressed reports are left blank, because the report itself decides where its trailer starts and a guess is worse than an empty row.
- 63 comment characters stored, 31 on the second page.
- Distance uses a `K` suffix, capped at `999K`.
- Stations do not expire; eviction starts only when all 32 slots are full.

## Verification status

Builds at 4,072 bytes of overlay code with 1,224 bytes of assets, a 5,360-byte package, 24 bytes free of the 4,096-byte budget. 2.5.6 was installed and used on a real UV-K1, where receive, display and keys work normally. 2.5.7 only relaxes one validation path in the frame parser and the callsign rendering: it builds, and the earlier injected-frame tests still pass in the UV-K1 bench. A field re-test on the radio is the next step.

## Source and license

The source snapshot here is for reference; building needs the F4HWN tree and an ARM embedded toolchain.

Based on the F4HWN firmware and its APRS RX demodulator. Original notices retained. Apache License 2.0, see `LICENSE`. No endorsement by the original author is implied.
