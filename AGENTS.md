# AGENTS.md - Developer Guide for AI Coding Assistants

This guide is for AI coding assistants working on zeroclaw-container.

## Project Overview

A container image that builds zeroclaw from source with OpenTelemetry support
and adds DevOps and automation tooling, published to
`ghcr.io/markis/zeroclaw-container`.

## Layout

- `Containerfile` - the image.
- `containers/patches/` - patches applied during the build.
- `docs/renovate-setup.md` - how Renovate and `update-checksums.yml` keep
  checksums current.

## Build, Test, and Lint Commands

```bash
mise install          # tools pinned in .config/mise.toml
hk check --all        # every check CI runs
hk fix --all          # apply automatic fixes where a step supports them
```

The checks in `.config/hk.pkl` are: `hadolint`, `actionlint`. The pre-commit
hook runs the linters without changing files.

## Notes

Keep downloads checksum-pinned. `.hadolint.yaml` fails only on errors.

## Git Workflow

- Main branch: `main`, protected by a ruleset; changes land through
  squash-merged pull requests.
- Commit messages and pull request titles follow Conventional Commits (`feat:`,
  `fix:`, `chore:`, `ci:`, `docs:`).
- CI (`.github/workflows/check.yml`) runs the same hk steps through the shared
  markis/.github hk-check workflow; the status check is `check / hk`.
- Renovate (`.github/renovate.json5`, shared presets from
  markis/renovate-config) opens dependency and tool-version updates.
