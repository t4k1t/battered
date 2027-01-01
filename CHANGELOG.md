# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.10.1] - 2027-01-01

### Changed

- Updated dependencies

## [0.10.0] - 2026-12-10

### Added

- Support overriding config file location via env var

### Changed

- Updated dependencies

## [0.9.2] - 2026-09-18

### Changed

- Updated dependencies

## [0.9.1] - 2026-07-12

### Added

- Check config file permissions

### Changed

- Updated dependencies

## [0.9.0] - 2026-01-18

### Added

- Release script
- Additional template parameters
- `-h|--help` CLI arg
- Rudimentary support for Mac OS

### Fixed

- Fixed some unit tests

### Changed

- Updated dependencies
- Resolved some GH action issues raised by `zizmor`
- Updated documentation and man pages

## [0.8.2] - 2025-06-26

### Added

- man pages
- Automated coverage reporting

## [0.8.1] - 2025-06-20

### Added

- `-V|--version` CLI arg

## [0.8.0] - 2025-05-07

### Added

- Support for monitoring specific battery by serial number
- justfile for development

### Changed

- Updated dependencies
- Use reference for threshold check
- Remove .github-actions from crate
- Spruce up README a little

## [0.7.0] - 2025-04-27

### Added

- Support for action and notification handling power supply connection
- Additional tests for command runner

### Changed

- Updated dependencies

## [0.6.1] - 2025-03-16

### Changed

- Updated dependencies

### Fixed

- Missing LICENSE file

## [0.6.0] - 2025-03-08

### Added

- Tests for config deserialization
- Tests for checking and handling actions
- Support for unlimited threshold actions and notifications
- Implemented templating for notification texts
- Tests for notification templating

### Changed

- Improved config deserialization
- Refactored error handling to use `anyhow`
- Updated dependencies

### Removed

- Unused license from cargo-deny
- Support for explicit low/critical threshold notifications and commands

## [0.5.0] - 2025-02-18

### Added

- Project icon

### Changed

- Renamed project because of naming conflict on crates.io

## [0.4.0] - 2025-02-14

### Added

- Support for optional custom actions on low and critical thresholds

### Changed

- Update dependencies
- Update cargo deny config
- Update README
- Update example config
- Refactor config handling
- Make log messages more consistent

### Fixed

- Removed use of `unwrap`

## [0.3.4] - 2023-08-23

### Added

- README file

### Changed

- Update dependencies
- Update notification text

### Fixed

- Don't panic if notification fails

## [0.3.1] - 2023-02-25

### Added

- Logging

### Changed

- Truncate percentage in notification

## [0.2.0] - 2022-08-25

### Added

- Initial PoC

[unreleased]: https://github.com/t4k1t/battered/compare/v0.10.1...HEAD
[0.10.1]: https://github.com/t4k1t/battered/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/t4k1t/battered/compare/v0.9.2...v0.10.0
[0.9.2]: https://github.com/t4k1t/battered/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/t4k1t/battered/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/t4k1t/battered/compare/v0.8.2...v0.9.0
[0.8.2]: https://github.com/t4k1t/battered/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/t4k1t/battered/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/t4k1t/battered/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/t4k1t/battered/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/t4k1t/battered/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/t4k1t/battered/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/t4k1t/battered/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/t4k1t/battered/compare/v0.3.4...v0.4.0
[0.3.4]: https://github.com/t4k1t/battered/compare/v0.3.1...v0.3.4
[0.3.1]: https://github.com/t4k1t/battered/compare/v0.2.0...v0.3.1
[0.2.0]: https://github.com/t4k1t/battered/releases/tag/v0.2.0
