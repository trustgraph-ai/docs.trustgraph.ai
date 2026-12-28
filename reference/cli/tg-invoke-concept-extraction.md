---
title: tg-invoke-concept-extraction
parent: CLI
review_date: 2027-12-24
---

# tg-invoke-concept-extraction

Extract concepts from a natural language query.

## Synopsis

```bash
tg-invoke-concept-extraction [QUERY] [options]
```

## Description

Sends text to the concept extraction service, which identifies the key concepts mentioned in the query. These concepts are used by downstream services such as knowledge retrieval to find relevant entities in the knowledge graph. Part of the composable GraphRAG pipeline.

## Options

### Positional Arguments

| Argument | Description |
|----------|-------------|
| `QUERY` | Query text to extract concepts from (reads from stdin if omitted) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-j, --json` | false | Output as JSON |

## Examples

```bash
# Extract concepts from a question
tg-invoke-concept-extraction "What sensors does the Mars Rover use?"

# From stdin with JSON output
echo "How does photosynthesis affect coral reef ecosystems?" | tg-invoke-concept-extraction -j
```

## Output

```
Concepts (3):
  1. Mars Rover
  2. sensors
  3. spacecraft instrumentation
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-knowledge-retrieval`](tg-invoke-knowledge-retrieval) - Retrieve a ranked subgraph from concepts
- [`tg-invoke-graph-rag`](tg-invoke-graph-rag) - Full graph RAG pipeline
- [`tg-invoke-multihop-rag`](tg-invoke-multihop-rag) - Multi-hop RAG queries
