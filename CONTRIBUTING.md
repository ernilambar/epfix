# Contributing

epfix is a Go CLI: one `main` package in the repository root, no subpackages.
Its only third-party dependency is `github.com/spf13/pflag`, which parses
POSIX/GNU-style flags and allows clustered short flags such as `-am`.

## Requirements

Go 1.27+, macOS 15+ on Apple silicon.

## Setup

```sh
go mod download
go build -ldflags '-macos 15.0' -o epfix .
```

## Quality gate

Run from the repository root. Every command must exit `0`, and `gofmt -l .`
must print nothing.

```sh
gofmt -l .
go vet ./...
go test ./...
go build -ldflags '-macos 15.0' -o /tmp/epfix-check .
```

CI (`.github/workflows/lint.yml`) runs the same format, vet, and test checks,
plus a darwin/arm64 cross-build.

## Guidelines

- Planning is read-only. Only `applyDir` writes, and only after `runPlan`
  confirms `--apply` and zero conflicts.
- Any conflict aborts the whole run with exit code `1`; nothing moves.
- All renames go through `applyDir`, which stages sources to temporary names,
  so chains and case-only renames cannot collide.
- The filename language lives in `plan.go`. Do not special-case individual
  filenames: add cases to the golden tables in `plan_test.go` instead, and do
  not relax existing expected names.
- Keep changes surgical and preserve existing comments and conventions.

## Releases

`main.version` is stamped from the git tag; never hard-code a version. A release
adds an entry to `CHANGELOG.md` (validated with
`npx @nilambar/flatlog@3.2.0 validate`) and pushes a `vX.Y.Z` tag. Packaging and
distribution live outside this repository.
