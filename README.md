# example-of-marketplace

A public Claude Code plugin marketplace. It hosts a `.claude-plugin/marketplace.json`
catalog of installable [Claude Code](https://claude.com/claude-code) plugins
(skills, commands, agents, hooks) that anyone can add with two commands.

## Plugins

| Plugin | Description | Docs |
| --- | --- | --- |
| [`changelog-generator`](plugins/changelog-generator/README.md) | Summarizes git commits since the last tag (or a given ref) into a CHANGELOG.md-style entry via `/changelog`. | [README](plugins/changelog-generator/README.md) |

## Installation

```
/plugin marketplace add mrKindly/example-of-marketplace
/plugin install changelog-generator@example-of-marketplace
```

Update an installed plugin at any time with:

```
/plugin update changelog-generator@example-of-marketplace
```

## Important: relative-path plugin sources

Plugins in this marketplace are declared with relative-path sources, e.g.
`"source": "./plugins/changelog-generator"` in `marketplace.json`. These
paths only resolve when the marketplace is added via its **git repository**
(`/plugin marketplace add mrKindly/example-of-marketplace`, or an equivalent
git URL). Adding a bare `marketplace.json` file URL directly (instead of the
repo) will break plugin installation, since there is no repo checkout to
resolve the relative path against. Always add this marketplace by its GitHub
repo reference.

## Contributing a new plugin

1. Create a new folder under `plugins/<plugin-name>/` with:
   - `.claude-plugin/plugin.json` — manifest with `name`, `version`,
     `description`, and `author`.
   - `commands/`, `skills/`, `agents/`, and/or `hooks/` — the plugin's actual
     content.
2. Add an entry for it to the root `.claude-plugin/marketplace.json`
   `plugins` array, with `"source": "./plugins/<plugin-name>"` and a clear
   `description`, `version`-free `author`, and `category`.
3. Run `claude plugin validate .` from the repository root and fix any
   reported errors (schema errors, duplicate plugin names, path traversal
   issues).
4. Open a pull request.

## Versioning & update policy

- Each plugin sets its own `version` (semver) in its `plugin.json`. Bump it
  on every release so `/plugin update` and auto-update can detect changes.
- Do not also set `version` in `marketplace.json` — if both are present,
  `plugin.json`'s value wins silently, which is confusing. Set it in
  `plugin.json` only.
- Marketplace-level changes (adding/removing plugins) don't require a
  marketplace version bump — the `marketplace.json` schema has no top-level
  `version` field. Just merge the change to the default branch.

## License

MIT — see [LICENSE](LICENSE). Covers this marketplace and its reference
plugin(s).
