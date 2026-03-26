# claude-plugins

Community Claude Code plugins by mstoliarov.

## Install marketplace

Add to `~/.claude/plugins/known_marketplaces.json`:

```json
"mstoliarov-plugins": {
  "source": { "source": "github", "repo": "mstoliarov/claude-plugins" },
  "installLocation": "~/.claude/plugins/marketplaces/mstoliarov-plugins",
  "lastUpdated": "2026-01-01T00:00:00.000Z"
}
```

Then install plugins:

```
/plugin install statusbar@mstoliarov-plugins
```

## Plugins

| Plugin | Description |
|--------|-------------|
| `statusbar` | Real-time status bar for Claude Code — context, usage, cost, RAM |
