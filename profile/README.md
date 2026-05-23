# nico.builds

**PruneKit** — prune dead code, merge redundant docs, keep GitHub repos lean.

## Products

| Product | Link | Description |
|---------|------|-------------|
| **PruneKit Action** | [prunekit-cleanup-action](https://github.com/nico-builds/prunekit-cleanup-action) | Free GitHub Action for CI cleanup audits |
| **PruneKit App** | [prunekit-app](https://github.com/nico-builds/prunekit-app) | GitHub App — PR comments, Marketplace listing |

## Quick start

```yaml
- uses: nico-builds/prunekit-cleanup-action@v1
  with:
    cursor-api-key: ${{ secrets.CURSOR_API_KEY }}
    mode: dry-run
```

Requires a [Cursor API key](https://cursor.com/dashboard/integrations).

## Marketplace

- [PruneKit on GitHub Marketplace](https://github.com/marketplace) *(App listing pending)*

## Contact

- Issues: [prunekit-app/issues](https://github.com/nico-builds/prunekit-app/issues)
