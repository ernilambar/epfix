# AGENTS.md

## Overview

epfix is a Go CLI that renames TV episode files (`Show.S04E01.1080p.mkv` →
`Show - S04E01.mkv`) and, with `--movies`, movie files and folders
(`Movie.2026.1080p.mkv` → `Movie (2026).mkv`) in place, plus a TV season folder
named on the command line. It prints a plan by default and renames only with
`--apply`. One `main` package; standard library plus `github.com/spf13/pflag`.

## Setup

Go 1.27 or newer (`go.mod`). No environment variables, no config files, no
network access. macOS 15 on Apple silicon is the only supported platform: do
not add an amd64 build.

```sh
go mod download
```

## Commands

```sh
go build -ldflags '-macos 15.0' -o epfix .  # build
go test ./...                              # test
go vet ./...                               # lint
gofmt -w .                                 # format
npx prettier@3 --write "**/*.md"             # format Markdown after edits
go test -run='^$' ./...                    # typecheck (compiles package and tests)
```

Case-spelling subtests skip on case-sensitive filesystems (CI runs Linux): run
the suite locally on APFS, or trigger the manual `workflow_dispatch` macOS job.

## Releasing

A `vX.Y.Z` tag runs `.github/workflows/release.yml`, which stamps
`main.version` from the tag and publishes `epfix-darwin-arm64` after the tests
pass on `macos-latest`.

- Add `## X.Y.Z - YYYY-MM-DD` plus bullets at the top of `CHANGELOG.md`, then
  run `npx @nilambar/flatlog@3.4.0 validate`.
- Never hard-code a version in `main.go`, `README.md`, or a badge.
- Never run `git commit`, `git tag`, or `git push`: the user does.
- The release body is the version's `CHANGELOG.md` notes plus a
  `**Full Changelog**` compare link. Add no other release-note text.
- No formula or packaging config belongs here; packaging lives elsewhere.

## Conventions

0. **Personal tool: fix real filenames only.** Change detection or argument
   handling only for a filename or invocation that actually broke, and add it
   to the golden tables first. The data-safety rules below are not
   hypothetical and stay.
1. **Standard library plus `pflag`.** No other dependencies, subpackages, or
   directories; new code belongs in `main.go`, `plan.go`, or `apply.go`.
   Declare each flag in `parseOptions` with the `*P` helpers (long name plus a
   single-letter shorthand).
2. **Planning is read-only.** The `plan*`, `detect*`, and `render*` functions
   never touch the filesystem. Only `applyDir` writes, directly or through
   `applyDirRenames`, and only after `runPlan` has confirmed `opt.apply` and
   zero conflicts.
3. **Conflicts abort; renames are staged.** On any file or folder conflict
   (duplicate target ignoring case, existing target that is not a rename
   source, empty or `/`/`:`-containing name) nothing moves and the exit code is
   `1`. Every rename goes through `applyDir` or `applyDirRenames`, which stage
   sources to temporary names first; never call `os.Rename` directly.
4. **The file-name language is fixed and lives in `plan.go`.** Never
   special-case a filename: extend the golden tables in `plan_test.go`
   (`TestGoldenNames`, `TestGoldenMovieNames`) and do not relax existing
   expected names.
   - `--movies` is a mode, not an extra pass. Movie mode still runs `detect`
     as a skip guard, so an episode is never renamed as a movie.
   - Multi-episode markers render every episode (`E01E02`): a dash is a range,
     a dot lists. A descending range or a `1x` run that changes season is
     skipped, never truncated.
   - A show title taken from the directory goes through `normalizeShow`.
   - Only a directory named on the command line is renamed, never a nested
     one: a movie folder when `detectMovie` accepts it, a season folder to
     `<title> - S<NN>`, or to `Season NN` inside its show folder or with no
     title text. A multi-season range or a folder with no marker is left alone.
   - Output names are fixed (`Title - S04E01`, `Title (2026)`): no template
     flag. `--title` forces the title in both modes; `--season` is rejected
     with `--movies`.
   - Videos are classified solely by `videoExts`, sidecars solely by video
     stem, never by extension.

## Quality gate

Run from the repository root in this order. Every command must exit `0`, and
`gofmt -l .` must print nothing (a dirty format still exits `0`).

```sh
gofmt -l .
npx prettier@3 --check "**/*.md"
go vet ./...
go test ./...
go build -ldflags '-macos 15.0' -o /tmp/epfix-check .
```
