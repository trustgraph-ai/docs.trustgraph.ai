---
title: tg-put-capability
parent: CLI
review_date: 2027-12-24
---

# tg-put-capability

Create or update a capability.

## Synopsis

```bash
tg-put-capability KEY -f FILE [options]
```

## Description

Loads a capability definition from a JSON file. Capabilities describe what the execution orchestrator's action workers can do, including the bound action handler and typed input/output port contracts that the planner uses to compose execution plans.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Capability key |
| `-f, --file FILE` | Path to a JSON capability definition file |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Load a capability
tg-put-capability llm-synthesis -f capabilities/llm-synthesis.json

# Load into a specific workspace
tg-put-capability graph-rag-retrieval -f capabilities/graph-rag.json -w production
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-capabilities`](tg-list-capabilities) - List capabilities
- [`tg-get-capability`](tg-get-capability) - Retrieve a capability
- [`tg-delete-capability`](tg-delete-capability) - Delete a capability
