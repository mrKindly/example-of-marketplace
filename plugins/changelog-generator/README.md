# Changelog Generator

A Claude Code plugin that drafts a [Keep a Changelog](https://keepachangelog.com/)-style
entry from your git history, so you can paste it straight into `CHANGELOG.md`.

## Command: `/changelog`

Summarizes commits since a starting point and groups them into `Added` /
`Changed` / `Fixed` / `Removed` sections based on Conventional Commit
prefixes (`feat:`, `fix:`, `refactor:`, `chore:`, `perf:`, `remove:`,
`revert:`).

**Usage**

```
/changelog
```
Uses the most recent git tag as the starting point. If the repo has no tags
yet, falls back to the repository's root commit.

```
/changelog v1.2.0
```
Summarizes everything since the given ref (tag, branch, or commit).

**Example output**

```
## [Unreleased] - 2026-08-20

### Added
- Add changelog command (a1b2c3d)

### Fixed
- Fix off-by-one in date formatting (4e5f6a7)
```

The command is read-only: it only runs `git log`, `git tag`, `git describe`,
`git rev-list`, and `git branch` — it never modifies files.

## Requirements

- Must be run inside a git repository.

## Author

mrKindly ([github.com/mrKindly](https://github.com/mrKindly))

## Version

1.0.0
