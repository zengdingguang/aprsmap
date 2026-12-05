# APRS MAP 2.5.1

[中文说明](README.zh-CN.md)

## Why I built it

I bought my UV-K1 on 7 November 2026 and have been learning amateur radio ever since. This app took me from using the radio to writing for it.

Its most useful trick is giving a GPS-less UV-K1 a position. The radio has no GPS module, but press MENU and a **nearby** station's coordinates become your own. A distant station's fix is useless to you; the radio standing next to you is not. Distance, ordering and your own beacon then work from that position.

It suits any outdoor group that spreads out: convoys, hiking parties, climbing teams, event marshals, search and rescue. Who is ahead, who is behind, how far apart, who fell back. One screen instead of a round of voice checks, and the comment row carries short messages such as "rest area ahead", "lunch stop", "ridge 2 clear".

Thanks to **Armel (F4HWN)** and the firmware contributors for the firmware and overlay-app platform that made this possible.

## APRS MAP 2.5.1

An overlay app for UV-K1 radios running F4HWN Fusion / Labs firmware with overlay-app support. APRS MAP plots the APRS stations your radio hears: callsign, full coordinates, distance and the comment each one sends. No GPS, phone or external TNC needed.

![Simulated 24-station convoy in APRS MAP](screenshot-convoy-simulator.png)

*Simulator demonstration with 24 stations along a winding mountain road. Live operation shows the stations actually received.*

## What changed in 2.5.1

- The callsign / coordinate / distance line is now centred on the line instead of starting at the left edge.
- The comment line is centred too, and sits one pixel higher.
- The `MENU SET GPS` legend moved one pixel right, keeping a clear gap to the battery icon.
- A full source review fixed three small robustness issues: a zero divisor in the map-span maths, the southernmost station mark spilling one pixel into the text area, and a compiler attribute on one helper that was being ignored.
- Reception behaviour is unchanged: decoding, selection, comment paging and MENU work exactly as in 2.5.

## Features

- **A position without GPS:** adopt a nearby station's coordinates as your own with one key press, then use it for distance, ordering and your own beacon.
- Live AFSK 1200 / AX.25 UI reception from the radio audio, with three software slicers.
- Plain and Mic-E position decoding; timestamped reports also place stations on the map.
- Up to 32 callsign+SSID slots; a repeat refreshes the position, and the oldest entry is evicted when full.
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

1. Run a Fusion / Labs edition that supports overlay apps, in normal mode.
2. Tune to your local APRS frequency in FM.
3. Install `APRSMAP-v2.5.1.app` into a free slot with UV Studio.
4. Run **APRS MAP** from the Apps menu.

## Keys

- **Up / Down:** another station, by distance or by arrival order.
- **MENU:** make the selected station's coordinates your own. **This replaces the position already stored in the radio.**
- **EXIT:** leave the app.

## Limitations

- Frames over 160 bytes are dropped, which leaves stack space for the comment store.
- Base-91 compressed positions are not decoded.
- Comments come from plain position reports only; Mic-E and timestamped reports place a station but may leave its comment empty.
- 63 comment characters stored, 31 on the second page.
- Distance uses a `K` suffix, capped at `999K`.
- Stations do not expire; eviction starts only when all 32 slots are full.

## Verification status

Builds at exactly 4096 bytes of overlay code. Tested first in UV-K1 app bench v29 with injected comments and simulated stations, then installed and used on a real UV-K1, where receive, display and keys work normally.

## Source and license

The source snapshot here is for reference; building needs the F4HWN tree and an ARM embedded toolchain.

Based on the F4HWN firmware and its APRS RX demodulator. Original notices retained. Apache License 2.0, see `LICENSE`. No endorsement by the original author is implied.
