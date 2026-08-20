# [CLAUDE-MARKETPLACE-001] Build and launch a public Claude Code plugin marketplace

| Field | Value |
| --- | --- |
| **Type** | Epic / Story |
| **Priority** | Medium |
| **Component** | DevTools / Community |
| **Labels** | claude-code, plugins, marketplace, developer-tools |
| **Reporter** | Ivan |
| **Assignee** | TBD |
| **Sprint** | TBD |

---

## Summary

Create a public, hosted marketplace repository that lists installable Claude Code plugins (skills, commands, agents, hooks, MCP servers), so any developer can discover and install them with `/plugin marketplace add` and `/plugin install`.

## Background / Context

Claude Code supports distributing plugins via a `marketplace.json` catalog hosted in a git repository (GitHub recommended). This ticket covers standing up that repository from scratch: structure, initial plugin(s), documentation, validation, and public release — not building the plugins' internal logic, which is tracked separately per plugin.

## Goals

- Publish a working, publicly discoverable marketplace repo on GitHub.
- Ship at least one production-quality plugin as a reference/launch offering.
- Make install and update trivially easy for external users (two commands).
- Establish a repeatable process for adding future plugins to the same catalog.

## Non-Goals / Out of Scope

- Building individual plugin *logic* beyond the launch plugin(s) — tracked in separate tickets.
- Private/internal org distribution via Organization settings > Plugins (separate initiative if needed later).
- npm-registry or archive-based plugin hosting (start with relative-path / GitHub sources only).

## Acceptance Criteria

- [ ] Repository exists on GitHub with `.claude-plugin/marketplace.json` at the root.
- [ ] `marketplace.json` includes required fields: unique `name` (kebab-case, not a reserved name), `owner` (name + contact), and a non-empty `plugins` array.
- [ ] At least one plugin is fully defined: its own folder, `.claude-plugin/plugin.json` manifest (name, description, version, author), and working skill/command/agent/hook content.
- [ ] `claude plugin validate .` passes with no errors from the marketplace root.
- [ ] Marketplace installs cleanly via `/plugin marketplace add <owner>/<repo>` and the reference plugin installs via `/plugin install <plugin-name>@<marketplace-name>`.
- [ ] README documents: what the marketplace offers, install instructions, how to contribute a new plugin, versioning/update policy.
- [ ] License file present (e.g., MIT) covering the marketplace and reference plugin(s).
- [ ] Each plugin entry has a clear `description`, `version`, and `author` for discoverability.
- [ ] No secrets, credentials, or internal-only references committed to the public repo.

## Technical Notes

- **Directory layout:**

  ```
  my-marketplace/
    .claude-plugin/
      marketplace.json
    plugins/
      <plugin-name>/
        .claude-plugin/
          plugin.json
        skills/ | commands/ | agents/ | hooks/
    README.md
    LICENSE
  ```

- **Plugin source options:** relative path (`./plugins/x`), `github`, `url`, `git-subdir`, `npm`, or `archive` — default to relative paths for plugins living in this same repo.
- **Versioning:** set `version` in `plugin.json` and bump it on every release so `/plugin update` and auto-update detect changes correctly. Avoid setting `version` in both `plugin.json` and `marketplace.json` (the former wins silently).
- **Reserved names to avoid:** `claude-code-marketplace`, `claude-code-plugins`, `claude-plugins-official`, `claude-plugins-community`, `claude-community`, `anthropic-marketplace`, `anthropic-plugins`, and any name that could be mistaken for an official Anthropic source.
- **Validation command:** `claude plugin validate .` (run from marketplace root) — checks schema errors, duplicate plugin names, and path traversal issues.

## Dependencies

- GitHub repo/org access for hosting.
- At least one plugin's content (skills/commands/agents/hooks) ready or in parallel development.

## Risks

- Reserved/confusing marketplace naming could get the repo flagged as impersonating an official source.
- Relative-path plugin sources break if the marketplace is ever added via a bare `marketplace.json` URL instead of a git source — document this constraint clearly for contributors.

## Definition of Done

- Marketplace repo is public, validated, documented, and at least one plugin installs successfully end-to-end by someone outside the reporter's own machine.
