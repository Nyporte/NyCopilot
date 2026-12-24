# Changelog

What's new in each version of NyCopilot. Versions follow [Semantic Versioning](https://semver.org);
how releases are made is in [docs/RELEASING.md](docs/RELEASING.md).

## Unreleased

## 0.6.0 — 2026-12-23

- **Tidy the menu bar.** Settings → Menu Bar puts an arrow in the menu bar: ⌘-drag the icons you
  rarely need left of it, and a click on the arrow hides them (or shows them again). They can hide
  again on their own after a few seconds, stay hidden across restarts, and can have a shortcut.
  It's off until you turn it on.
- **Hidden icons in a bar.** With Settings → Menu Bar → Show hidden icons in a bar, the arrow opens
  the hidden icons in a row under the menu bar instead of making room for them in it. Click one to
  open its menu; the icons show in the menu bar while it's open and hide again when it closes.
- **A clock for another time zone.** Settings → Clock puts the date and time of any city in the
  menu bar, "Tue 4 Nov 14:05 · Tokyo", with the date, 12 or 24 hours, seconds, and the zone's name
  as you like. Click it to see more zones with their times; click one to show it instead. It
  changes right on the minute or second, catches up when the Mac wakes or changes time zone, and
  never hides behind Menu Bar's arrow.
- **Screen translation settles.** Holding F2 no longer takes every highlight down and reads the
  screen again, over and over: NyCopilot could see its own overlay in the screen it watched, when
  it had started before its menu bar icon was up. Pointing at a block shows its translation again.

### New

- A menu bar clock for any time zone, with more zones a click away (#15)
- Show hidden icons in a bar under the menu bar (#16)
- Hide menu bar icons behind an arrow (#14)

### Fixed

- Snooze alarms, quit crash, capture and GIF lifecycle, Ask follow-ups, inbox undo (#18)
- Menu Bar off and on puts the arrow back where it was (#17)
- Screen translation leaves its own overlay out, so it settles (#13)

## 0.5.0 — 2026-11-03

- **F4 asks AI.** Ask AI joins the other one-press keys: F1 captures, F2 translates, F3 jots, F4
  asks. With ⌥⌘ letters it stays ⌥⌘A, and a shortcut you set yourself stays yours.
- **Mouse speed and acceleration.** Settings → Mouse makes a mouse faster than System Settings
  allows (up to 8×), sets how much acceleration it has, or turns acceleration off: drag, or type
  the number. The trackpad is left alone, and mice go back to System Settings when it's off or
  NyCopilot quits.
- **Reverse the scroll wheel.** A mouse wheel can scroll the Windows way while the trackpad keeps
  natural scrolling.
- **Smooth scrolling.** Each wheel click glides, like Mos, over a distance and time you choose,
  with ⇧ for sideways and ⌥ for faster; games and remote desktops can be left as they are.

### New

- Set mouse speed and acceleration, and reverse or smooth the scroll wheel (#11)
- F4 asks AI, and a new opening picture for the README (#10)

## 0.4.1 — 2026-11-01

- **No more stuck recording indicator.** When the disk is nearly full, macOS's screen capture service
  could keep a scrolling capture or GIF recording running after it ended, with its indicator on.
  NyCopilot now restarts the service and ends it.
- **Smaller GIFs.** Recordings with movement in several places come out smaller, and white stays
  pure white.

### Fixed

- Restart the capture service when a stream won't stop (#6)

### Faster

- Leave unchanged pixels transparent (#4)

## 0.4.0 — 2026-11-01

The first public release.

- **Ten languages.** English, 简体中文, 繁體中文, 日本語, 한국어, Español, Français, Deutsch,
  Português (Brasil), and Русский, with a language picker in Settings → General.
- **A steadier capture.** The crosshair is there from the first moment of F1 and stays put, whatever
  app is behind it; the app you were in never flickers when the capture ends.
- **A toolbar that answers the pointer.** Icons brighten under the pointer and dim when pressed,
  and the OCR button lights up when the selection has text in it.
- **F2 translates.** Capture, translate, and the Inbox are now F1, F2, and F3: one press each. (With
  ⌥⌘ letters, Translate stays ⌥⌘T.)
- **Translate's favorites follow your Mac.** On a Mac in another language, Tab steps between
  English and yours from the start.

### New

- F2 translates by default (#1)
- Send Feedback opens a bug report with the versions filled in

