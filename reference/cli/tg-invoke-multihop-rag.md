---
title: tg-invoke-multihop-rag
parent: CLI
review_date: 2027-12-24
---

# tg-invoke-multihop-rag

Answer a question using multi-hop RAG.

## Synopsis

```bash
tg-invoke-multihop-rag -q QUESTION [options]
```

## Description

Sends a question to the multi-hop RAG service, which performs iterative retrieval across multiple graph traversals to answer complex questions requiring reasoning over chains of facts. Each hop follows entity relationships, retrieves relevant context, and uses reflection-based iteration control to decide whether further hops are needed. Supports streaming output and optional provenance event display showing the retrieval reasoning process.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-q, --question QUESTION` | Question to answer |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-d, --doc-limit LIMIT` | `0` | Documents selected into the prompt (0 = service default) |
| `--fetch-limit LIMIT` | `0` | Candidate documents fetched before reranking (0 = derived from doc-limit) |
| `--max-hops HOPS` | `0` | Maximum retrieval hops (0 = service default; >= 2 enables iterative reflection) |
| `--total-doc-limit LIMIT` | `0` | Maximum total unique documents across all hops (0 = service default) |
| `--no-streaming` | false | Disable streaming (use non-streaming REST mode) |
| `-x, --explainable` | false | Show provenance events inline (implies streaming) |
| `--debug` | false | Show debug output |
| `--show-usage` | false | Show token usage and model on stderr |

## Examples

```bash
# Simple multi-hop question
tg-invoke-multihop-rag -q "Who founded the company that acquired Acme Corp?"

# With explicit hop limit and provenance
tg-invoke-multihop-rag -q "What sensors are on spacecraft built by NASA contractors?" \
  --max-hops 3 -x

# Non-streaming with token usage
tg-invoke-multihop-rag -q "Trace the supply chain for component X" \
  --no-streaming --show-usage
```

## Provenance Events

When `--explainable` is enabled, the following provenance events are displayed inline on stderr:

- **Question**: The query being processed at each hop
- **Grounding**: Concepts extracted for retrieval
- **Exploration**: Chunks retrieved and candidate entities found
- **Focus**: Entity selection and path narrowing decisions
- **Synthesis**: Final answer generation with source attribution

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-graph-rag`](tg-invoke-graph-rag) - Single-hop graph RAG queries
- [`tg-invoke-document-rag`](tg-invoke-document-rag) - Document-based RAG queries
- [`tg-invoke-graph-diff-rag`](tg-invoke-graph-diff-rag) - Explain changes between graph versions
- [`tg-invoke-concept-extraction`](tg-invoke-concept-extraction) - Extract concepts from text
- [`tg-invoke-knowledge-retrieval`](tg-invoke-knowledge-retrieval) - Retrieve a ranked subgraph
