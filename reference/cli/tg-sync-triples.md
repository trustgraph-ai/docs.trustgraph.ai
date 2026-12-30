---
title: tg-sync-triples
parent: CLI
review_date: 2027-09-16
---

# tg-sync-triples

Sync triples to a named graph via diff-load.

## Synopsis

```bash
tg-sync-triples -g NAMED_GRAPH [FILE ...] [options]
```

## Description

Reads triples from one or more RDF files (Turtle by default), partitions them by subject, and sends chunked sync requests. Only triples that differ from the current graph state are written, creating a new graph version.

Two modes are available:

- **sync** (default): inserts new triples and deletes absent triples — the graph will exactly match the input.
- **additive**: inserts new triples only; existing triples are left alone.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-g, --named-graph IRI` | Named graph IRI |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `--mode MODE` | `sync` | Sync mode: `sync` or `additive` |
| `--chunk-size N` | `500` | Distinct subjects per sync chunk |
| `-F, --format FORMAT` | `turtle` | Input RDF format: `turtle`, `nt`, `xml`, `n3`, `json-ld`, or `trig` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

### Positional Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `FILES` | stdin | One or more RDF files to load |

## Examples

```bash
# Sync a Turtle file (full replacement)
tg-sync-triples -g urn:graph:source data.ttl

# Additive sync — only add new triples
tg-sync-triples -g urn:graph:source --mode additive data.ttl

# Sync multiple files in N-Triples format
tg-sync-triples -g urn:graph:source -F nt a.nt b.nt

# Pipe from stdin
cat data.ttl | tg-sync-triples -g urn:graph:source
```

## Output

```
Parsed 1200 triples from data.ttl
Chunk 1/3: 400 triples [*..http://example.org/M)
Chunk 2/3: 500 triples [http://example.org/M..http://example.org/Z)
Chunk 3/3: 300 triples [http://example.org/Z..*)
Sync complete: 1200 input triples, 3 chunks, mode=sync
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-sync-knowledge`](tg-sync-knowledge) - Sync triples and entity contexts together
- [`tg-diff-graph`](tg-diff-graph) - Show changes between graph versions
- [`tg-write-triples`](tg-write-triples) - Write triples directly (no diff)
- [`tg-load-turtle`](tg-load-turtle) - Import Turtle files via the loading pipeline
