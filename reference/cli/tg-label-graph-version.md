---
title: tg-label-graph-version
parent: CLI
review_date: 2027-12-24
---

# tg-label-graph-version

Set a symbolic name on a graph version.

## Synopsis

```bash
tg-label-graph-version -V VERSION -n NAME [options]
```

## Description

Assigns a symbolic name (label) to a specific version of a named graph. Labels can be used in place of numeric version numbers in commands like `tg-revert-graph` and `tg-diff-graph`.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-V, --version VERSION` | Version number or existing name to label |
| `-n, --name NAME` | Symbolic name to assign to the version |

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
# Label version 3 as "baseline"
tg-label-graph-version -g urn:graph:source -V 3 -n baseline

# Label with a descriptive name
tg-label-graph-version -g urn:graph:source -V 5 -n before-q4-reingestion
```

## Output

```
Labelled default/urn:graph:source v3 as 'baseline'
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-describe-graph-version`](tg-describe-graph-version) - Set a version description
- [`tg-list-graph-versions`](tg-list-graph-versions) - Show version history with labels
- [`tg-revert-graph`](tg-revert-graph) - Restore to a version by number or name
- [`tg-diff-graph`](tg-diff-graph) - Diff versions by number or label
