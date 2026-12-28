---
title: tg-revert-graph
parent: CLI
review_date: 2027-12-24
---

# tg-revert-graph

Restore a named graph to a previous version.

## Synopsis

```bash
tg-revert-graph -V VERSION [options]
```

## Description

Non-destructive revert: creates a new version containing the delta needed to restore the graph to its state at the target version. The original version history is preserved — the revert itself is recorded as a new version.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-V, --version VERSION` | Target version number or symbolic name to revert to |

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
# Revert to version 3
tg-revert-graph -g urn:graph:source -V 3

# Revert using a symbolic label
tg-revert-graph -g urn:graph:source -V baseline
```

## Output

```
Reverted default/urn:graph:source to v3 (now v6)
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-diff-graph`](tg-diff-graph) - Preview changes between versions before reverting
- [`tg-list-graph-versions`](tg-list-graph-versions) - Show version history
- [`tg-bump-graph-version`](tg-bump-graph-version) - Create a new version
- [`tg-label-graph-version`](tg-label-graph-version) - Label a version for easy reference
