---
title: tg-put-ontology
parent: CLI
review_date: 2027-12-02
---

# tg-put-ontology

Load an ontology from a file into the ontology config.

## Synopsis

```bash
tg-put-ontology -i ONTOLOGY_ID [FILE] [options]
```

## Description

Loads an ontology from a file (or stdin) into the workspace configuration. Accepts Turtle, RDF/XML, N-Triples, and JSON-LD input formats. Non-JSON-LD formats are automatically converted to JSON-LD via rdflib before storage. The ontology service picks up the config change and parses, embeds, and indexes the ontology for subset selection.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-i, --ontology-id ID` | Ontology identifier |

### Positional Arguments

| Argument | Description |
|----------|-------------|
| `FILE` | Ontology file to load (omit to read from stdin) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-f, --format FORMAT` | Auto-detect from extension | Input format: `turtle`, `xml`, `nt`, or `json-ld` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Format Detection

When `--format` is not specified, the format is detected from the file extension:

| Extension | Format |
|-----------|--------|
| `.ttl`, `.turtle` | Turtle |
| `.rdf`, `.owl`, `.xml` | RDF/XML |
| `.nt`, `.ntriples` | N-Triples |
| `.jsonld`, `.json` | JSON-LD |

When reading from stdin, `--format` is required.

## Examples

```bash
# Load a Turtle ontology
tg-put-ontology -i aerospace ontology.ttl

# Load an OWL/XML ontology
tg-put-ontology -i medical schema.owl

# Pipe JSON-LD from stdin
cat ontology.jsonld | tg-put-ontology -i my-ontology -f json-ld
```

## Output

```
Ontology 'aerospace' loaded (turtle -> json-ld)
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-get-ontology`](tg-get-ontology) - Retrieve a loaded ontology
- [`tg-delete-ontology`](tg-delete-ontology) - Delete a loaded ontology
- [`tg-list-ontologies`](tg-list-ontologies) - List loaded ontologies
