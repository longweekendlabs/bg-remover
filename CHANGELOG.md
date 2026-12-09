# Changelog

All notable changes to BG Remover are listed here, newest first.

## [Unreleased]

## [1.3.0] - 2026-12-09

### Changed
- About shows the new round Long Weekend Labs logo, a link to its page and the issue tracker, and its text is easier to read on the dark theme.
- Linux packages name the Long Weekend Labs GitHub noreply address as maintainer.
- The README is now a product page with screenshots, and feedback goes through GitHub Issues.

### Added
- A Support section in About: the app stays free, and a Buy me a coffee button opens GitHub Sponsors.
- `LICENSE` file: BG Remover is licensed under GPL-3.0, because the PyQt6 toolkit it is built on
  is GPL-licensed.

## [1.2.2] - 2026-03-04

### Added
- Before a model downloads, a dialog shows its name, what it is good at, its download size and
  where it will be saved, instead of a plain yes/no box.
- A progress bar while a model downloads or loads, so the first run no longer looks frozen.

### Changed
- The About dialog shows the Long Weekend Labs logo at the top.

### Fixed
- The window and taskbar icon was missing.
- The GitHub button in the About dialog did nothing on some systems.
- The About dialog showed the wrong copyright year.
- Packaged builds crashed on first processing with a missing package metadata error (a 1.2.1
  regression).

## [1.2.1] - 2026-03-04

### Fixed
- Packaged builds crashed on the first processing job because a library the background removal
  depends on was left out of the build.

## [1.2.0] - 2026-03-04

First public release.

### Added
- Batch background removal with a choice of offline models, downloaded once on first use.
- Before/after preview, drag-and-drop queue and per-model result caching.
- Long Weekend Labs branding, an About dialog, a menu bar and tooltips on every control.
- Follows the Windows dark or light theme.
- Downloads for Linux (AppImage, RPM, DEB, tar.gz) and Windows (installer and portable zip).
