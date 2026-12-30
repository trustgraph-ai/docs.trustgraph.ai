---
title: tg-delete-ontology
parent: CLI
review_date: 2027-05-24
---

# tg-delete-ontology

Delete a loaded ontology from the config service.

## Synopsis

```bash
tg-delete-ontology -i ONTOLOGY_ID [options]
```

## Description

Deletes an ontology by its identifier from the workspace configuration. The ontology service removes the ontology from its in-memory state and vector store on the next config update.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-i, --ontology-id ID` | Ontology identifier |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Delete an ontology
tg-delete-ontology -i aerospace

# Delete from a specific workspace
tg-delete-ontology -i medical -w production
```

## Output

```
Ontology 'aerospace' deleted
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-put-ontology`](tg-put-ontology) - Load an ontology
- [`tg-get-ontology`](tg-get-ontology) - Retrieve a loaded ontology
- [`tg-list-ontologies`](tg-list-ontologies) - List loaded ontologies
