# Android Lamp Controller

A replacement Android app for the Magic Lantern smart LED lamp controller
(`wl.smartled.rgb`, by fstart / Shenzhen ELK Technology).

## What it replaces

Magic Lantern controls addressable RGBIC LED strips and lamps over
Bluetooth Low Energy — no account, no cloud, local Bluetooth only. Features
in the original app:

- Colour wheel + RGB sliders, brightness, colour temperature
- Dynamic modes and preset scenes
- Music rhythm sync (phone mic / audio source)
- On/off timers and schedules
- Pixel settings and line-sequence settings
- Multiple lamps from one Bluetooth device list

## The hard part

The lamp speaks ELK's proprietary BLE protocol (controllers such as
MELK-TX). This app has to speak the same protocol to the same lamp, so the
first job is working out what the original app sends over Bluetooth —
see `docs/protocol-research.md`.

## Status

Early. Repo created 2026-12-25. Lamp model and feature scope still to
confirm with Luke.
