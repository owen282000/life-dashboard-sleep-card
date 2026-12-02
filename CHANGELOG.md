# Changelog

All notable changes to this card are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2026-12-02

### Added

- Hungarian translation by @P3rz1o in [#11](https://github.com/owen282000/life-dashboard-sleep-card/pull/11)

## [1.1.0] - 2026-11-29

### Added

- `score_entity` shows a sleep score from a sensor of your own as a ring next to the time asleep, colored by band with `score_thresholds` and both in the visual editor, asked for by @palinkas-jo-reggelt in [#8](https://github.com/owen282000/life-dashboard-sleep-card/issues/8)

## [1.0.0] - 2026-11-09

### Added

- First version, asked for by @Av4K100 in [life-dashboard-ha#59](https://github.com/owen282000/life-dashboard-ha/issues/59): a hypnogram of one night with lanes for awake, REM, light and deep, hour ticks in the user's locale and time format, and time asleep with each stage's duration and share
- Hover, touch and keyboard readout per segment, with a text alternative for screen readers
- Reads the Life Dashboard sensor and, on Android, the official Companion app's sleep duration sensor (2026.11.1 or newer)
- Empty states for a missing sensor, an unavailable sensor and a night without stages
- Visual editor in the card picker, built on Home Assistant's own form
