# Changelog

Format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.0.0] - 2026-12-08

- **[BREAKING]** Removed `--drive_dir`, `--source_dir`, and `--crate_matcher`, the other names of `--drive`, `--source`, and `--crates`.
  - **Upgrading:** Use `--drive` (or `-d`), `--source` (or `-s`), and `--crates` (or `-c`).
- **Feature:** Export a library other than the home one with `--source`, its `_Serato_` folder or the drive it's on.
- **Feature:** `--delete_unused_tracks` deletes the other files in the drive's Tracks folder, such as tracks no exported crate uses.
- **Feature:** Options take hyphens or underscores between words, either way, such as `--root-crate` or `--root_crate`.
- **Fix:** The drive keeps its History and the rest of its `_Serato_` folder, your crate order, and which crates are collapsed.
- **Fix:** Tracks that share a filename are all exported, rather than only the first, and a track that crates list under paths differing only in case is copied once.
- **Fix:** Stems files named with their separation's version are copied with their track, rather than failing the export.
- **Fix:** An export with a library file it can't read fails before writing anything to the drive.
- **Performance:** Exporting again is much faster when few tracks have changed.
- Require serato-tools 7.1.0 or newer.

## [1.2.2] - 2026-11-24

- Fix: Crate matchers now match a crate's name without its file extension, so a pattern that includes `.crate` or `.scrate` no longer matches anything.
- Require serato-tools 6.0.0 or newer.

## [1.2.1] - 2026-11-03

- Require serato-tools 5.3.0 or newer.

## [1.2.0] - 2026-11-03

- Remove the startup check that the installed serato-tools is the latest release. It made a network call on every run, needed `requests` without declaring it, and stopped the command from running whenever serato-tools published a new release.
- Require serato-tools 5.2.0 or newer.
- The package's Homepage link points at this repo, instead of serato-tools on PyPI.

## [1.1.2] - 2026-02-26

- Require serato-tools 3.7.0 or newer.

## [1.1.1] - 2025-12-06

- Require serato-tools 3.6.2 or newer.

## [1.1.0] - 2025-05-17

- Exit at startup, telling you to upgrade, when the installed serato-tools isn't its latest release.

## [1.0.3] - 2025-05-15

- Initial release: the `serato_usb_export` command, which runs serato-tools' USB export.

[2.0.0]: https://github.com/bvandrc/serato-usb-export/compare/v1.2.2...v2.0.0
[1.2.2]: https://github.com/bvandrc/serato-usb-export/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/bvandrc/serato-usb-export/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/bvandrc/serato-usb-export/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/bvandrc/serato-usb-export/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/bvandrc/serato-usb-export/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/bvandrc/serato-usb-export/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/bvandrc/serato-usb-export/releases/tag/v1.0.3
