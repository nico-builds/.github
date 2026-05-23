# nico.builds

Cursor SDK tools for GitHub — keep repos lean and well documented.

## Products

| Product | Action | App |
|---------|--------|-----|
| **PruneKit** | [prunekit-cleanup-action](https://github.com/nico-builds/prunekit-cleanup-action) | [prunekit-app](https://github.com/nico-builds/prunekit-app) |
| **DocVault** | [docvault-docs-action](https://github.com/nico-builds/docvault-docs-action) | [docvault-app](https://github.com/nico-builds/docvault-app) |

**PruneKit** — prune dead code, merge redundant docs, keep GitHub repos lean.

**DocVault** — audit codebases and generate documentation with an optional single-page HTML UI.

## Quick start

**PruneKit** (cleanup audit):

```yaml
- uses: nico-builds/prunekit-cleanup-action@v1
  with:
    cursor-api-key: ${{ secrets.CURSOR_API_KEY }}
    mode: dry-run
```

**DocVault** (documentation generator):

```yaml
- uses: nico-builds/docvault-docs-action@v1
  with:
    cursor-api-key: ${{ secrets.CURSOR_API_KEY }}
    mode: write
    ui: 'true'
```

Requires a [Cursor API key](https://cursor.com/dashboard/integrations).

## Marketplace

- [PruneKit on GitHub Marketplace](https://github.com/marketplace) *(App listing pending)*
- [DocVault on GitHub Marketplace](https://github.com/marketplace) *(App listing pending)*

## Contact

- PruneKit: [prunekit-app/issues](https://github.com/nico-builds/prunekit-app/issues)
- DocVault: [docvault-app/issues](https://github.com/nico-builds/docvault-app/issues)
