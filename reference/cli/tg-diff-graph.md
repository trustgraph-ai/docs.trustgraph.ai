---
title: tg-diff-graph
parent: CLI
review_date: 2027-12-24
---

# tg-diff-graph

Show added and removed triples between two graph versions.

## Synopsis

```bash
tg-diff-graph --v1 VERSION --v2 VERSION [options]
```

## Description

Computes the diff between two versions of a named graph, showing which triples were added and which were removed. Version arguments accept numeric version numbers or symbolic labels.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `--v1 VERSION` | First version (older) — number or label |
| `--v2 VERSION` | Second version (newer) — number or label |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-g, --named-graph IRI` | _(empty — default graph)_ | Named graph IRI |
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Diff between version 1 and 3
tg-diff-graph -g urn:graph:source --v1 1 --v2 3

# Diff using labels, JSON output
tg-diff-graph -g urn:graph:source --v1 baseline --v2 latest --format json
```

## Output

```
Added (5):
  + http://example.org/Mars http://example.org/hasMoon http://example.org/Phobos
  + http://example.org/Mars http://example.org/hasMoon http://example.org/Deimos

Removed (2):
  - http://example.org/Mars http://example.org/hasStatus "unexplored"
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-graph-diff-rag`](tg-invoke-graph-diff-rag) - Explain changes in natural language
- [`tg-revert-graph`](tg-revert-graph) - Restore to a previous version
- [`tg-list-graph-versions`](tg-list-graph-versions) - Show version history
- [`tg-sync-triples`](tg-sync-triples) - Sync triples via diff-load
