---
title: tg-sync-knowledge
parent: CLI
review_date: 2027-12-24
---

# tg-sync-knowledge

Sync triples and entity contexts to a named graph via diff-load.

## Synopsis

```bash
tg-sync-knowledge -g NAMED_GRAPH -i DOCUMENT_ID [FILE ...] [options]
```

## Description

Two-phase operation: first syncs triples to the graph store (identical to `tg-sync-triples`), then extracts and loads entity contexts for every entity whose triples were touched. Entity contexts are built from predicate-filtered property values (labels, comments, descriptions) attached to each subject in the input.

Sync modes:

- **sync** (default): inserts new triples and deletes absent triples.
- **additive**: inserts new triples only.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-g, --named-graph IRI` | Named graph IRI |
| `-i, --document-id ID` | Document ID for entity context metadata |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `--mode MODE` | `sync` | Sync mode: `sync` or `additive` |
| `--chunk-size N` | `500` | Distinct subjects per sync chunk |
| `-F, --format FORMAT` | `turtle` | Input RDF format: `turtle`, `nt`, `xml`, `n3`, `json-ld`, or `trig` |
| `--context-predicate IRI` | _(defaults below)_ | Predicate IRI for entity context extraction (repeatable; overrides defaults) |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

### Positional Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `FILES` | stdin | One or more RDF files to load |

### Default Context Predicates

When `--context-predicate` is not specified, entity contexts are extracted from values of these predicates:

- `rdfs:label`
- `rdfs:comment`
- `schema:description`
- `dcterms:description`
- `skos:prefLabel`
- `skos:altLabel`

## Examples

```bash
# Sync triples and entity contexts from a Turtle file
tg-sync-knowledge -g urn:graph:source -i doc-001 data.ttl

# Additive sync with custom context predicates
tg-sync-knowledge -g urn:graph:source -i doc-002 --mode additive \
  --context-predicate http://www.w3.org/2000/01/rdf-schema#label \
  --context-predicate http://www.w3.org/2000/01/rdf-schema#comment \
  data.ttl

# Sync multiple files
tg-sync-knowledge -g urn:graph:source -i doc-003 a.ttl b.ttl
```

## Output

```
Parsed 1200 triples from data.ttl
Chunk 1/3: 400 triples [*..http://example.org/M)
Chunk 2/3: 500 triples [http://example.org/M..http://example.org/Z)
Chunk 3/3: 300 triples [http://example.org/Z..*)
Triple sync complete: 1200 input triples, 3 chunks, mode=sync
Loading 85 entity contexts...
Entity contexts loaded. Total: 85
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-sync-triples`](tg-sync-triples) - Sync triples only (without entity contexts)
- [`tg-diff-graph`](tg-diff-graph) - Show changes between graph versions
- [`tg-write-triples`](tg-write-triples) - Write triples directly (no diff)
- [`tg-invoke-graph-diff-rag`](tg-invoke-graph-diff-rag) - Explain graph changes in natural language
