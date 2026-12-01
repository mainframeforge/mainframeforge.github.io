# Changelog

All notable changes to this file will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add the latest tag update GitHub workflow (#57).

### Changed

- Sync issue and pull request templates with the latest standard (#57).

### Removed

- Remove default docs label from issues templates (#69).
- Remove the compliance protocols section from the README.md (#57).

## [0.2.0] - 2026-05-04

### Added

- Implement mirror grid entrance animation (#26).
- Implement release issue template (#28).
- Implement `Coming soon...` animated placeholder (#30).
- Integrate Google Analytics 4 tracking scripts (#41).
- Implement Cloudflare Worker proxy script for secure Discord webhooks (#42).
- Implement client side session based notification trigger (#43).
- Implement persistent session tracking and interaction analytics (#47).

### Changed

- Refactored Pull Request template verification (#31).
- Standardize UI assets, templates, and syntax across codebase (#34).
- Standardize issue templates and contribution guidelines (#38).
- Implement dynamic links logic (#37).
- Enforce Google Style single quote string standards across worker proxy (#43).

## [0.1.3] - 2026-02-05

### Added

- Implement viewport layering and z-index stack (#20).
- Initialize kinetic grid canvas rendering context and event loops (#22).
- Implement axial-proximity aperture scanning logic (#22).
- Implement elastic spring physics for cursor tracking (#22).

### Changed

- Refactored `home.js` handshake logic to use `async/await` pattern (#16).
- Refactored `home.css` to act as a clean global style base (#18).
- Migrate script architecture to ES6 modules (#22).

### Removed

- Legacy `.system-card` DOM structure from the home page (#18).
- Security handshake/redirect sequence from `js/home.js` (#18).

### Fixed

- Pass event object handlers in `main.js` core listener (#22).

## [0.1.2] - 2026-01-22

### Added

- Dynamic experience metric calculation (#10).
- SEO configuration (robots/sitemap) (#12).
- Metadata sanitization (#12).

### Changed

- Updated `links.html` metadata and short bio to reflect years of experience.
- Updated cursor position to reflect real spacing when typing.

## [0.1.1] - 2026-01-14

### Added

- Custom domain configuration (`CNAME`) for `mainframeforge.com`.
- Repository governance templates (Issue/PR).
- Security policy (`SECURITY.md`) for vulnerability reporting.

### Fixed
- Restored missing text lines in v0.1.0 release notes section.

## [0.1.0] - 2026-01-01

### Added

- Initial project scaffolding and directory structure.
- Infrastructure branding assets.
- Client-side system boot simulation (`home.js`).
- Developer profile aggregation page (`links.html`).
- Codebase adherence to Google Style Guides (HTML/CSS/JS).
- JSDoc type definitions for core logic.

[Unreleased]: https://github.com/mainframeforge/mainframeforge.github.io/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/mainframeforge/mainframeforge.github.io/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/mainframeforge/mainframeforge.github.io/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/mainframeforge/mainframeforge.github.io/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/mainframeforge/mainframeforge.github.io/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/mainframeforge/mainframeforge.github.io/releases/tag/v0.1.0
