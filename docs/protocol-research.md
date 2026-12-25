# Protocol research

## The lamp (identified 2026-12-25 from Luke's box photo)

- **LED Magic Color Foldable Lamp** — foldable desk lamp, 4 sections,
  16M colours, 99+ dynamic scene modes, colour temperature 3000K–6500K.
- Box features: App Control, Pickup Control (music sync), Remote Control,
  Magic Color.
- Controlled by the Magic Lantern app (`wl.smartled.rgb`, by fstart /
  Shenzhen ELK Technology) over Bluetooth Low Energy. No account, no cloud.
- Luke uses **all** features: colour, brightness, colour temperature,
  scenes/modes, music sync, timers.

## The protocol is already decoded (open source)

No need to sniff from scratch — these projects already reverse-engineered
the ELK/MELK BLE protocol from the vendor APKs:

- **dave-code-ruiz/elkbledom** (Home Assistant integration, fork of
  Prins81/elkbledom) — `custom_components/elkbledom/models.json` holds the
  command templates; `BTScan.py` actively tests them. Research copy:
  `~/workspace/elkbledom-research`.
- **MikitaLeush/led-control** — Lotus Lantern (`wl.smartled`) frames
  documented with APK citations in `src/protocol.js`; confirmed against
  real hardware. Research copy: `~/workspace/led-control-research`.
- **8none1/elk-bledob** — ELK-BLEDOB protocol doc with raw command bytes.
- **lotus-lantern** (Rust crate) — port of lotuslantern-go, reverse-engineered
  from the stock `wl.smartled` app.

## MELK command set (from elkbledom `models.json`, model "MELK")

- Service write UUID: `0000fff3-0000-1000-8000-00805f9b34fb`
- Read UUID: `0000fff4-0000-1000-8000-00805f9b34fb`
- Frames are 9 bytes: `7E … EF`. Placeholders: `r/g/b` colour 0–255,
  `i` brightness 0–100, `v` effect/speed value, `w/c` colour-temp bytes.

| Command | Frame |
|---|---|
| turn_on | `7E 00 04 01 00 00 00 00 EF` |
| turn_off | `7E 00 04 00 00 00 FF 00 EF` |
| color | `7E 00 05 03 <r> <g> <b> 00 EF` |
| brightness | `7E 04 01 <i> FF 00 FF 00 EF` |
| white | `7E 07 05 01 <i> FF 02 01 …` (see models.json — 8 bytes listed) |
| color_temp | `7E 06 05 02 <w> <c> FF 08 EF` |
| effect | `7E 05 03 <v> 06 FF FF 00 EF` |
| effect_speed | `7E 04 02 <v> FF FF FF 00 EF` |
| query | `7E 00 01 FA 00 00 00 00 EF` |

MELK/MODELX devices need a login first, before full service discovery,
or the device disconnects: send `7E 07 83`, wait 1s, send `7E 04 04`,
wait 1s (BTScan.py).

Effects: `EFFECTS_MELK` (16 effects) for the generic MELK model;
`EFFECTS_MELK_Ox` (13) for MELK-OA10/OF10/OC10/OF21 etc. The MELK-Ox
family uses different frame bytes (`[126, 5, 3, ...]` instead of
`[126, 7, 3, ...]`).

ELK-* units wrap commands 1/3/4 in a stream cipher (see led-control
`src/protocol.js` `lotusEncrypt`, preset key included there). MELK units
do not appear to need it — verify against the real lamp.

## Open question: which controller is in this lamp?

The Bluetooth name decides the exact variant: `MELK-TX`, `MELK-DYDS`,
`MELK-OA10`, `ELK-BLEDOM`, etc. Find it in the Magic Lantern app's device
list, or in Settings → Bluetooth while the lamp is on. One connection at
a time — close Magic Lantern before the new app connects.

## Plan

1. Get the lamp's Bluetooth name from Luke.
2. Pick the matching model from elkbledom's `models.json` (MELK vs MELK-Ox).
3. Android app (Kotlin/Compose, same stack as the Charlotte- app):
   scan → connect → login → on/off, colour, brightness first; then colour
   temperature, effects + speed, timers, music sync.
4. Test every command against the real lamp — the frames above are from
   other people's hardware and may differ on this lamp.
5. Music sync and timers: frames for these are documented in led-control's
   `protocol-notes.md` but were never exercised against hardware — verify
   before trusting them.

## Sources

- https://magiclanternapp.com/
- https://www.elklotus.com/ApkLanding/apps/MagicLantern/index.html
- https://github.com/dave-code-ruiz/elkbledom
- https://github.com/MikitaLeush/led-control
- https://github.com/8none1/elk-bledob
- https://autumncorestudio.com/blog/magic-lantern-app
- https://autumncorestudio.com/blog/elk-bledob-elk-controller-variants
