---
title: tg-list-ontologies
parent: CLI
review_date: 2027-07-26
---

# tg-list-ontologies

List loaded ontologies and their status.

## Synopsis

```bash
tg-list-ontologies [options]
```

## Description

Lists all ontologies loaded in the current workspace, showing their state (loading, ready, or error), class and property counts, and embedding progress.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-j, --json` | false | Output as JSON |

## Examples

```bash
# List ontologies in default workspace
tg-list-ontologies

# JSON output for scripting
tg-list-ontologies --json
```

## Output

```
aerospace:
  State: ready
  Classes: 12
  Properties: 24
  Embedded: 36/36
medical:
  State: loading
  Classes: 45
  Properties: 89
  Embedded: 67/134
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-put-ontology`](tg-put-ontology) - Load an ontology
- [`tg-get-ontology`](tg-get-ontology) - Retrieve a loaded ontology
- [`tg-delete-ontology`](tg-delete-ontology) - Delete a loaded ontology
- [`tg-invoke-ontology-subset`](tg-invoke-ontology-subset) - Select relevant ontology subset
