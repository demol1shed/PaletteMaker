# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- "HEX list" in the share sheet ignored the lowercase and `#` settings.
- Shared PNG cards ignored the lowercase and `#` settings.

## [0.5.0] - 2026-11-20

### Added
- Bottom navigation shell with a color harmony screen.
- Settings tab: appearance, palette defaults, sharing and export options, and an About section.
- Persistent app settings and a HEX output style (case, leading `#`).
- Adobe swatch export (`.ase` and `.aco`).
- Localization, export/share, accessibility, HEIC/AVIF support and CI.

### Changed
- Relicensed under Apache-2.0; third-party notices ship with the binaries.

### Fixed
- Empty dark toast shown above the navigation bar on the Settings tab.
- EXIF preview rotation, duplicate clipboard toast and easy-to-miss image load errors.

[Unreleased]: https://github.com/demol1shed/PaletteMaker/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/demol1shed/PaletteMaker/compare/v0.3.0...v0.5.0
