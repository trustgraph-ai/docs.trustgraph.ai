---
title: tg-invoke-graph-diff-rag
parent: CLI
review_date: 2027-06-28
---

# tg-invoke-graph-diff-rag

Explain changes between two graph versions using RAG.

## Synopsis

```bash
tg-invoke-graph-diff-rag -g NAMED_GRAPH --v1 V1 --v2 V2 [options]
```

## Description

Sends the diff between two graph versions to an LLM to generate a natural language explanation of what changed. The service computes the added and removed triples between the two versions, then uses the LLM to summarise the changes in context of the query. Supports streaming output.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-g, --named-graph IRI` | Named graph IRI |
| `--v1 VERSION` | First version (older) — number or label |
| `--v2 VERSION` | Second version (newer) — number or label |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-q, --query QUERY` | `What changed?` | Question about the changes |
| `--triple-limit LIMIT` | `0` | Max triples per side sent to the LLM (0 = service default) |
| `--no-streaming` | false | Disable streaming output |
| `--show-usage` | false | Show token usage after response |

## Examples

```bash
# Default "What changed?" summary
tg-invoke-graph-diff-rag -g urn:graph:source --v1 1 --v2 3

# Ask a specific question about the changes
tg-invoke-graph-diff-rag -g urn:graph:source --v1 baseline --v2 latest \
  -q "Were any relationships removed?"

# Using semantic version labels
tg-invoke-graph-diff-rag -g urn:graph:source --v1 before-q4 --v2 after-q4 \
  --show-usage
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-diff-graph`](tg-diff-graph) - Show raw triple diff between versions
- [`tg-invoke-graph-rag`](tg-invoke-graph-rag) - Graph-based RAG queries
- [`tg-invoke-multihop-rag`](tg-invoke-multihop-rag) - Multi-hop RAG queries
- [`tg-list-graph-versions`](tg-list-graph-versions) - List graph versions
