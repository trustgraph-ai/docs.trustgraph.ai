---
title: tg-get-ontology
parent: CLI
review_date: 2027-06-12
---

# tg-get-ontology

Retrieve a loaded ontology from the config service.

## Synopsis

```bash
tg-get-ontology -i ONTOLOGY_ID [options]
```

## Description

Retrieves an ontology by its identifier from the workspace configuration. By default outputs JSON-LD; can optionally convert to Turtle, RDF/XML, or N-Triples via rdflib.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-i, --ontology-id ID` | Ontology identifier |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-f, --format FORMAT` | `json-ld` | Output format: `json-ld`, `turtle`, `xml`, or `nt` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Retrieve as JSON-LD (default)
tg-get-ontology -i aerospace

# Retrieve as Turtle
tg-get-ontology -i aerospace -f turtle

# Save to file
tg-get-ontology -i aerospace -f turtle > aerospace.ttl
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-put-ontology`](tg-put-ontology) - Load an ontology
- [`tg-delete-ontology`](tg-delete-ontology) - Delete a loaded ontology
- [`tg-list-ontologies`](tg-list-ontologies) - List loaded ontologies
