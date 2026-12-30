---
title: tg-purge-graph-history
parent: CLI
review_date: 2027-08-08
---

# tg-purge-graph-history

Purge version history older than a cutoff version.

## Synopsis

```bash
tg-purge-graph-history --before-version VERSION [options]
```

## Description

Collapses version history before the specified version number. For each quad, only the latest row before the cutoff is kept, preserving the graph's state at that point. Dead-end delete markers with no future entries are removed entirely. Version log entries before the cutoff are also deleted. This operation is irreversible.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `--before-version VERSION` | Purge history before this version number (integer) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-g, --named-graph IRI` | _(empty — default graph)_ | Named graph IRI |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Purge history before version 10
tg-purge-graph-history -g urn:graph:source --before-version 10

# Purge the default graph history
tg-purge-graph-history --before-version 5
```

## Output

```
Purged history before v10 for urn:graph:source
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-graph-versions`](tg-list-graph-versions) - Show version history
- [`tg-revert-graph`](tg-revert-graph) - Restore to a previous version
- [`tg-bump-graph-version`](tg-bump-graph-version) - Create a new version
