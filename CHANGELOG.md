# Changelog

All notable changes to Peak Pro Control ([puffco.magikh0e.com](https://puffco.magikh0e.com/)).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the app uses
[Semantic Versioning](https://semver.org/): **major** for changes that break saved profiles or
how the app is used, **minor** for new features, **patch** for fixes and polish. The version
shown in the app comes from `VERSION` in `js/version.js`.

## [Unreleased]

## [1.3.1] - 2026-12-18

### Fixed

- After you press Stop, the heat button no longer comes back ready to tap in the same spot. It
  reads "Stopped" (or "Finished" when a cycle ends on its own) and ignores taps while the device
  cools down and for 3 seconds after, so a second tap meant for Stop can't start a new cycle.

## [1.3.0] - 2026-11-16

### Added

- The start screen links to the demo ("No Peak Pro nearby? Try the demo"), and so does the
  message shown in browsers without Bluetooth, since the demo works there too. In the demo, the
  start screen says so and links back to the real app.

## [1.2.1] - 2026-11-16

### Added

- Caryophyllene oxide on the dab temperature guide's boiling points: about 535°F (280°C), an
  estimate from Russ Hudson's *The Big Book of Terps*.

### Fixed

- Caryophyllene's boiling point on the dab temperature guide and the help page is now 495°F
  (257°C), its boiling point at normal air pressure. The 266°F (130°C) that many cannabis charts
  repeat is its boiling point close to a vacuum.
- Humulene on the dab temperature guide moves from 388°F (198°C) to about 529°F (276°C), a
  calculated estimate. It weighs the same as caryophyllene, and measurements under vacuum put its
  normal boiling point far above the figures in common charts.

## [1.2.0] - 2026-11-16

### Added

- A Help & FAQ page: what you need, connecting and pairing for the first time, what each part of
  the app does, what to do with each connection error, the big five terpenes and their boiling
  points, and answers to common questions. The app links to it from the start screen, from
  connection errors and from the footer.
- The dab temperature guide links to the help page and to Tropical Roots Maui's terpene guide.

### Fixed

- Saving a profile whose light is an animation no longer replaces the animation with steady
  white. The light color is now written only when you change it.

## [1.1.0] - 2026-11-16

### Added

- The version shows as a badge next to the device name at the top of the page, linking to this
  changelog.

## [1.0.0] - 2026-11-16

The first numbered release. Connecting, pairing, live state and every control below have been
confirmed on a real Peak Pro (firmware build `5652c02`) from Chrome on Windows 11.

### Added

- Connect to a Peak Pro over Web Bluetooth from Chrome or Edge, with step-by-step help when the
  connection or pairing fails, and a "Copy technical details" button for reports.
- Heat from the browser: pick one of the four profiles, start and stop a heat cycle, add
  temperature or time during a session, and watch the live temperature on the ring.
- **Profiles:** edit each profile's name, temperature, time, boost and light color, and save it
  to the device.
- **Library:** 12 profile templates and 4 sets of four, with temperatures from the Cape Cod
  Cannabis and Leafly dabbing guides; favorites; a builder that spreads four profiles between a
  low and a high temperature; and My profiles, saved in the browser with backup and restore.
  When a load replaces a profile on the device, the old one is kept in My profiles.
- **Device:** rename the device, set light brightness, stealth mode and ready mode, turn the
  mood light on or off in any color, and turn the device off.
- **Stats:** dab counts, battery and charging, heating time, and device details.
- **Protocol log:** every Bluetooth exchange, with copy and clear.
- °F or °C throughout, remembered in the browser.
- A dab temperature guide page: dab styles with their temperatures, and terpene boiling points.
- Demo mode (`?demo`) that runs the real app against a simulated Peak Pro, plus modes that
  reproduce pairing failures.
- A version number at the bottom of the page linking to this changelog. The "report a problem"
  link fills the version into the bug form.

[Unreleased]: https://github.com/magikh0e/puffco-peak-control/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/magikh0e/puffco-peak-control/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/magikh0e/puffco-peak-control/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/magikh0e/puffco-peak-control/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/magikh0e/puffco-peak-control/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/magikh0e/puffco-peak-control/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/magikh0e/puffco-peak-control/releases/tag/v1.0.0
