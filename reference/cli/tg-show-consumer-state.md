---
title: tg-show-consumer-state
parent: CLI
review_date: 2027-08-28
---

# tg-show-consumer-state

Show running state of TrustGraph consumers.

## Synopsis

```bash
tg-show-consumer-state [options]
```

## Description

Queries Prometheus metrics to display the running state of all TrustGraph consumers and their processors. Replaces the former `tg-show-flow-state` command. Each row shows a consumer name, processor name, and whether it is running or stopped.

> **Note:** This command uses `--metrics-url` (not `--url`) and does not accept `--workspace` or `--flow-id`.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `-m, --metrics-url URL` | `http://localhost:8888/api/metrics` | Prometheus metrics endpoint URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Bearer token for authentication |

## Examples

```bash
# Show consumer state with default metrics URL
tg-show-consumer-state

# Point to a custom metrics endpoint
tg-show-consumer-state -m http://trustgraph:8888/api/metrics
```

## Output

```
CONSUMER                                                PROCESSOR                        STATUS
------------------------------------------------------- ------------------------------ --------
chunker-recursive/default                               chunker-recursive               running
document-rag/default                                    document-rag                    running
graph-embeddings-write/default                          graph-embeddings-write          running
kg-extract-definitions/default                          kg-extract-definitions          running
ontology/default                                        ontology                        running
sparql-query/default                                    sparql-query                    running
triples-write-cassandra/default                         triples-write-cassandra         running
```

## Environment Variables

- `TRUSTGRAPH_TOKEN`: Default authentication token

## Related Commands

- [`tg-show-flows`](tg-show-flows) - List configured flows
- [`tg-show-processor-state`](tg-show-processor-state) - Show processing component states
- [`tg-verify-system-status`](tg-verify-system-status) - Comprehensive system health check
