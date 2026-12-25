# Protocol research

## What we know (2026-12-25)

- Original app: Magic Lantern, package `wl.smartled.rgb`, developer fstart.
- Vendor: Shenzhen ELK Technology ("Lotus Lamp" / ELK Lotus platform).
- Transport: Bluetooth Low Energy, direct from phone. No router, no
  account, no cloud step.
- Compatible hardware: addressable RGBIC controllers — 3/4/5-channel RGBIC
  strips, multi-output RGBIC, pixel strings, curtain lights, firework
  lights. A plain RGB strip (one colour at a time) does NOT use this app;
  it needs LotusLamp X or Lotus Lantern.
- Bluetooth controller models mentioned: MELK-TX.
- Features to replicate: colour, brightness, colour temperature, dynamic
  modes/scenes, music sync, timers, pixel settings, line sequence.

## Sources

- https://magiclanternapp.com/
- https://www.elklotus.com/ApkLanding/apps/MagicLantern/index.html
- APKPure listing for wl.smartled.rgb (v6.11.06+, ~34 MB)

## How to learn the protocol

1. Pair the lamp with the original app, then capture the BLE traffic
   (Android HCI snoop log: Developer options > Enable Bluetooth HCI snoop
   log, or nRF Connect / Wireshark on a rooted setup).
2. Change one control at a time (e.g. brightness 50% -> 51%) and diff the
   packets to map commands: power, colour, brightness, mode, speed, timer.
3. Re-implement the GATT writes in Kotlin (Android BluetoothLeScanner +
   BluetoothGatt) and test against the real lamp.

## Open questions

- Which lamp/strip does Luke actually have (model? plain RGB or RGBIC?) —
  a plain RGB lamp uses a different app/protocol entirely.
- Which features does he actually use? (colour/brightness only, or
  scenes, music sync, timers too?)
- Bluetooth only, or does his lamp also do Wi-Fi?
