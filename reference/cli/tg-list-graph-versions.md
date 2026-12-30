---
title: tg-list-graph-versions
parent: CLI
review_date: 2027-07-23
---

# tg-list-graph-versions

Show version history for a named graph.

## Synopsis

```bash
tg-list-graph-versions -g NAMED_GRAPH [options]
```

## Description

Lists all versions of a named graph with timestamps, symbolic labels, and descriptions, newest first.

## Options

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
# List versions of a named graph
tg-list-graph-versions -g urn:graph:source

# JSON output for scripting
tg-list-graph-versions -g urn:graph:source --format json
```

## Output

```
v5  2026-12-20T14:30:00Z  [latest]  After Q4 reingestion
v4  2026-12-15T09:00:00Z
v3  2026-12-01T11:22:00Z  [baseline]  Baseline after initial ingestion
v2  2026-11-20T16:45:00Z
v1  2026-11-15T08:00:00Z
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-bump-graph-version`](tg-bump-graph-version) - Create a new version
- [`tg-describe-graph-version`](tg-describe-graph-version) - Set a version description
- [`tg-label-graph-version`](tg-label-graph-version) - Assign a symbolic name
- [`tg-diff-graph`](tg-diff-graph) - Show changes between versions
- [`tg-list-named-graphs`](tg-list-named-graphs) - List all named graphs
