# epfix

Fix episode and movie names in place. No API, no network.

[![Latest release](https://img.shields.io/github/v/release/ernilambar/epfix?label=release&color=blue)](https://github.com/ernilambar/epfix/releases/latest)
[![CI status](https://img.shields.io/github/actions/workflow/status/ernilambar/epfix/lint.yml?branch=main&label=CI)](https://github.com/ernilambar/epfix/actions/workflows/lint.yml)
[![Supported platforms](https://img.shields.io/badge/platform-macOS%2015%2B-blue?logo=apple)](#install)
[![License](https://img.shields.io/github/license/ernilambar/epfix?label=license&color=blue)](LICENSE)

Renames release names to library names. Prints a plan by default; `--apply`
renames.

## Install

macOS 15+ on Apple silicon.

```sh
brew tap ernilambar/tap && brew trust ernilambar/tap && brew install epfix
```

Upgrade with `brew upgrade epfix`. Or download `epfix-darwin-arm64` from the
[latest release](https://github.com/ernilambar/epfix/releases/latest). To build
from source, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Usage

```sh
epfix ~/Downloads/Show.S04                      # preview
epfix --apply ~/Downloads/Show.S04              # rename
epfix --apply --title "Jack Ryan" ~/Downloads/Show.S04  # force the series name
epfix --apply ~/Downloads/Show.S04E01.1080p.mkv # one file and its sidecars
epfix --movies --apply ~/Downloads/Movies       # rename movies
epfix --movies --apply ~/"Movies/Inception (2010) [720p] [BluRay] [YTS.MX]"
                                                # rename the folder and its file
```

- Episodes (`SxxEyy`, `1x02`) become `Show Name - S04E01`.
- Multi-episode files keep every episode: a dash is a range (`S01E01-E03`,
  `1x01-02`), a dot or repeated `E` is a list (`S01E01.E02`, `S01E01E02`).
  Descending ranges and `1x` runs that change season are skipped.
- With `--movies`, movies become `Movie (2026)` or `Movie`; episodes are left
  alone.
- A folder passed as a path is renamed too: a TV season folder to
  `Show Name - S01` (`Season 01` inside its show folder), a movie folder to
  `Movie (2026)`. Multi-season packs and unmarked folders are left alone.
- Only files directly inside each path are renamed; sidecars follow their video.
- Any conflict aborts before a file moves. There is no undo: review the plan
  before `--apply`.

### Options

| Short | Long        | Description                                                   |
| ----- | ----------- | ------------------------------------------------------------- |
| `-a`  | `--apply`   | Rename files (default: print the plan)                        |
| `-m`  | `--movies`  | Rename movies instead of TV episodes                          |
| `-t`  | `--title`   | Force the title (series name, or movie title with `--movies`) |
| `-s`  | `--season`  | Force the season number, zero or positive (TV mode)           |
| `-V`  | `--version` | Print the version                                             |
| `-h`  | `--help`    | Print help                                                    |

Short flags can be clustered, for example `epfix -am ~/Downloads/Movies` is
the same as `epfix --apply --movies ~/Downloads/Movies`. Run without `-a` first
to preview the plan. Long flags need two dashes: `--title`, not `-title`.

See `epfix --help` for all flags. Exit codes: `0` ok, `1` conflict or rename
failure, `2` usage error.

## License

[MIT](LICENSE) © [Nilambar Sharma](https://www.nilambar.net)
