---
title: tg-describe-graph-version
parent: CLI
review_date: 2027-12-24
---

# tg-describe-graph-version

Set a description on a graph version.

## Synopsis

```bash
tg-describe-graph-version -V VERSION -d DESCRIPTION [options]
```

## Description

Attaches a human-readable description to a specific version of a named graph. Useful for annotating versions with context about what changed or why.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-V, --version VERSION` | Version number or symbolic name to describe |
| `-d, --description TEXT` | Description text for the version |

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
# Describe a version by number
tg-describe-graph-version -g urn:graph:source -V 3 \
  -d "Baseline after initial ingestion"

# Describe by symbolic name
tg-describe-graph-version -V baseline -d "Before Q4 reingestion"
```

## Output

```
Described default/urn:graph:source v3: 'Baseline after initial ingestion'
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-label-graph-version`](tg-label-graph-version) - Assign a symbolic name to a version
- [`tg-list-graph-versions`](tg-list-graph-versions) - Show version history
- [`tg-bump-graph-version`](tg-bump-graph-version) - Create a new version
