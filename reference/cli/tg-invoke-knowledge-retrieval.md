---
title: tg-invoke-knowledge-retrieval
parent: CLI
review_date: 2027-07-01
---

# tg-invoke-knowledge-retrieval

Retrieve a ranked subgraph from the knowledge graph.

## Synopsis

```bash
tg-invoke-knowledge-retrieval [QUERY] [options]
```

## Description

Retrieves a ranked subgraph from the knowledge graph using concepts, entity URIs, or a natural language query. When given a query, automatically calls concept extraction first, then resolves concepts to entities via embedding search, and traverses the graph to collect scored edges. Part of the composable GraphRAG pipeline. Supports text, Turtle, and JSON-LD output formats.

## Options

### Positional Arguments

| Argument | Description |
|----------|-------------|
| `QUERY` | Query text (auto-extracts concepts unless `-c` or `-e` given) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-j, --json` | false | Output as JSON |
| `-T, --turtle` | false | Output as Turtle RDF |
| `-L, --jsonld` | false | Output as JSON-LD |
| `-c, --concept CONCEPT` | (none) | Concept to search for — skips extraction (repeatable) |
| `-e, --entity URI` | (none) | Entity URI to traverse from — skips embedding (repeatable) |
| `--entity-limit LIMIT` | `50` | Max entities from embedding search |
| `--edge-limit LIMIT` | `25` | Max edges returned |
| `--max-hops HOPS` | `2` | Max traversal hops |

## Examples

```bash
# Query with auto concept extraction
tg-invoke-knowledge-retrieval "What sensors does the Mars Rover use?"

# Provide concepts directly
tg-invoke-knowledge-retrieval -c "Mars Rover" -c "sensors"

# Traverse from known entity URIs
tg-invoke-knowledge-retrieval -e "http://example.org/MarsRover" --max-hops 3

# Turtle output for downstream processing
tg-invoke-knowledge-retrieval -T "spacecraft propulsion systems" > subgraph.ttl
```

## Output

Default text output shows scored edges with labels:

```
Concepts: Mars Rover, sensors
Seed entities: 3
Edges: 12

    1. [0.9231] Mars Rover
       -- hasSensor -->
       Spectrometer
       (concept: sensors)

    2. [0.8745] Mars Rover
       -- hasSensor -->
       Thermal Camera
       (concept: sensors)
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-concept-extraction`](tg-invoke-concept-extraction) - Extract concepts from text
- [`tg-invoke-graph-rag`](tg-invoke-graph-rag) - Full graph RAG pipeline
- [`tg-invoke-multihop-rag`](tg-invoke-multihop-rag) - Multi-hop RAG queries
- [`tg-invoke-graph-embeddings`](tg-invoke-graph-embeddings) - Search graph entities by similarity
