# Changelog

## Unreleased
- Added: Clustered short flags such as `-am`
- Changed: Long flags require two dashes (`--title`, not `-title`)
- Fixed: A TV sample file blocked the whole run
- Fixed: Movies with all-digit titles such as `300` were skipped
- Fixed: Release-site tags were kept in TV names

## 0.1.3 - 2026-11-24
- Added: Short flags for arguments
- Added: Multi-episode ranges such as `S01E01-E03` and `1x01-02`
- Changed: Drop unused args
- Fixed: `--movies` renamed episode files and folders
- Fixed: Two folders renamed to one target could partly apply

## 0.1.2 - 2026-11-14
- Added: Rename movie folders named as path arguments in `--movies` mode
- Added: Rename TV season folders named as path arguments to `Show Name - S01`

## 0.1.1 - 2026-11-14
- Added: `--movies` mode
- Added: Accept video files as path arguments
- Fixed: Movie detection false positives

## 0.1.0 - 2026-11-13
- Initial release
