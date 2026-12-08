# Changelog

## 1.0.2 — 2026-12-09
- Add an 8 ms vibration on touch key-down and physical key actions.
- Keep D-pad/stick navigation silent to the vibration motor.
- Respect Android touch-feedback settings and tolerate missing vibrator hardware.
- Include the earlier game-screen status-bar removal.


## 1.0.1 — 2026-12-04
- Remove the remote-keyboard status strip from the editor/game display.
- Keep an empty, zero-height IME anchor with no touch region/insets while the cross-screen overlay is active.
- Preserve the normal on-screen keyboard fallback.

## 1.0.0 — initial standalone source
- Extracted the original keyboard from Thor Tools 1.28 into package `dev.gbppimentel.thorkeyboard`.
- Added a dedicated setup activity, height control and optional minimal accessibility overlay host.
- Added an Open Wayfinder shortcut and documentation links to Wayfinder and Thor Tools.
- Retained opposite-screen routing, top split/bottom normal layouts, touch previews, controller controls, Shift/Caps and local sounds.
- Standalone package compiled/inspected locally; no standalone runtime/device verification claimed.
