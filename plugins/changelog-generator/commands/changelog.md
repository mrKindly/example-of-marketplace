---
description: Generate a CHANGELOG.md-style entry from git history
argument-hint: [since-ref]
allowed-tools: Bash(git log:*), Bash(git tag:*), Bash(git describe:*), Bash(git rev-list:*), Bash(git branch:*)
---

## Context

- Repository check: !`git rev-parse --is-inside-work-tree 2>&1`
- Current branch: !`git branch --show-current`
- Resolved starting point (arg "$1", else latest tag, else repo root commit): !`REF="$1"; if [ -z "$REF" ]; then REF=$(git describe --tags --abbrev=0 2>/dev/null); fi; if [ -z "$REF" ]; then REF=$(git rev-list --max-parents=0 HEAD | tail -1); fi; echo "$REF"`
- Commits since resolved starting point: !`REF="$1"; if [ -z "$REF" ]; then REF=$(git describe --tags --abbrev=0 2>/dev/null); fi; if [ -z "$REF" ]; then REF=$(git rev-list --max-parents=0 HEAD | tail -1); fi; git log "$REF"..HEAD --no-merges --pretty=format:'%s|%h|%an'`
- Latest existing tag (for entry heading), if any: !`git describe --tags --abbrev=0 2>/dev/null || echo "none"`
- Today's date: !`date +%Y-%m-%d`

## Your task

Using the commit list above (each line is `subject|short-hash|author`), produce a single CHANGELOG.md-style entry in Keep a Changelog format:

1. Heading: `## [Unreleased] - <today's date>` (or propose a version bump heading if the commit subjects suggest one via Conventional Commits prefixes).
2. Group commits under `### Added`, `### Changed`, `### Fixed`, `### Removed` based on Conventional Commit prefixes (`feat:`→Added, `fix:`→Fixed, `refactor:`/`chore:`/`perf:`→Changed, `remove:`/`revert:`→Removed). Put anything that doesn't match a known prefix under `### Changed` verbatim.
3. Each bullet: strip the conventional-commit prefix, capitalize the first letter, end without a period, and append the short hash in parentheses, e.g. `- Add changelog command (a1b2c3d)`.
4. If there are no commits since the resolved starting point, state clearly that there is nothing to release and do not fabricate entries.
5. Print the final Markdown entry in a fenced code block so it can be pasted directly into `CHANGELOG.md`, followed by one short sentence noting which starting ref was used (the tag, the given `$1` ref, or "repository root" if no tags exist).

Do not modify any files — only output the changelog text.
