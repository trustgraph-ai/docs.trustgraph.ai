---
title: tg-bump-graph-version
parent: CLI
review_date: 2027-12-24
---

# tg-bump-graph-version

Create a new version for a named graph.

## Synopsis

```bash
tg-bump-graph-version -g NAMED_GRAPH [options]
```

## Description

Increments the version number of a named graph by one. Versioning is zero-cost — no data is copied. The new version records the current state of the graph so that future mutations can be diffed against it.

## Options

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-g, --named-graph IRI` | _(empty — default graph)_ | Named graph IRI |
| `-d, --description TEXT` | | Description for this version |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Bump the default graph version
tg-bump-graph-version

# Bump a named graph with a description
tg-bump-graph-version -g urn:graph:source -d "After Q4 data ingestion"

# Bump in a specific collection
tg-bump-graph-version -g urn:graph:source -C my-collection
```

## Output

```
default/urn:graph:source bumped to v4
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-graph-versions`](tg-list-graph-versions) - Show version history
- [`tg-describe-graph-version`](tg-describe-graph-version) - Set a description on a version
- [`tg-label-graph-version`](tg-label-graph-version) - Assign a symbolic name to a version
- [`tg-revert-graph`](tg-revert-graph) - Restore a graph to a previous version
