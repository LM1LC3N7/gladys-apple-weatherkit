# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for Apple WeatherKit (no logo on the cover)

## [0.1.3] - 2026-12-02

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-24

### Fixed

- The User-Agent gives the real version (it said 0.1.0 whatever the release).

## [0.1.1] - 2026-11-11

### Added

- Apple WeatherKit as the weather provider of Gladys: current conditions, 24
  hours, 8 days and the official alerts of a chosen country, in metric or US
  units, with the user's own Apple Developer key (.p8, ES256 token).
- One copy per location, read at most once per refresh interval (15 minutes
  by default), a monthly budget of calls, pauses after 429 and errors, all
  kept in `/data` across restarts.
- Credentials refused twice in a row are no longer sent; "Test WeatherKit"
  checks them and lifts the refusal.

[Unreleased]: https://github.com/LM1LC3N7/gladys-apple-weatherkit/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-apple-weatherkit/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-apple-weatherkit/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-apple-weatherkit/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-apple-weatherkit/releases/tag/v0.1.1
