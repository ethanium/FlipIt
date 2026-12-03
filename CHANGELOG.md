# Changelog

Notable changes to FlipIt, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions are the release tags (`v1.3`). Entries were written afterwards from the commit history.

## [Unreleased]

### Changed

- World times are ordered from east to west.
- Updated city names in `TimeZoneCities.txt` (upstream pull request #46).

### Added

- Contributor documentation: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md`, this changelog, and `docs/` guides for architecture, development, testing and deployment, with decision records in `docs/decisions/`.

## [v1.3] - 2021-02-06

### Added

- Option to show or hide the DST indicator on world times screens.
- Painting errors are written to `Errors.txt` in the settings folder.

### Changed

- Fonts converted from OTF to TTF for better `PrivateFontCollection` support.
- The screensaver exits on any mouse movement (#13).
- The world times screen goes back to the slightly lighter background.

### Fixed

- Renaming cities.

## [v1.2] - 2021-01-27

Betas: `v1.2-beta` to `v1.2-beta4` (2021-01-19 to 2021-01-24).

### Added

- Control of 12/24 hour display and of what appears on each screen.
- Editable locations, saved through a new INI file class that does not use P/Invoke.
- Embedded font.
- Settings dialog: better city search, an owner-drawn screens list, and the version number.

### Changed

- Current time painting reworked, with size scaling; the world times screen is positioned more accurately.
- Code refactored into classes.

## [v1.1] - 2020-10-17

### Added

- Secondary screens show the time in cities around the world, in two display formats.

### Changed

- Updated to .NET Framework 4.8.

## 2016-01 to 2016-02

- First version: a flip clock screensaver inspired by Fliqlo, with font size based on screen height, 12-hour time and AM/PM indicators.

[Unreleased]: https://github.com/ethanium/FlipIt/compare/v1.3...HEAD
[v1.3]: https://github.com/ethanium/FlipIt/compare/v1.2...v1.3
[v1.2]: https://github.com/ethanium/FlipIt/compare/v1.1...v1.2
[v1.1]: https://github.com/ethanium/FlipIt/releases/tag/v1.1
