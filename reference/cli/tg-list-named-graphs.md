---
title: tg-list-named-graphs
parent: CLI
review_date: 2027-12-24
---

# tg-list-named-graphs

List named graphs and their current versions in a collection.

## Synopsis

```bash
tg-list-named-graphs [options]
```

## Description

Lists all named graphs in a collection, showing each graph's IRI and its current version number. The default graph (empty IRI) is shown as `(default)`.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# List named graphs in default collection
tg-list-named-graphs

# List in a specific collection, JSON output
tg-list-named-graphs -C my-collection --format json
```

## Output

```
(default)           v3
urn:graph:source    v5
urn:graph:external  v1
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-graph-versions`](tg-list-graph-versions) - Show version history for a specific graph
- [`tg-bump-graph-version`](tg-bump-graph-version) - Create a new version
- [`tg-show-graph`](tg-show-graph) - Dump graph triples
