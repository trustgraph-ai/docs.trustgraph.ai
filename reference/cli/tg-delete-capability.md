---
title: tg-delete-capability
parent: CLI
review_date: 2027-05-19
---

# tg-delete-capability

Delete a capability.

## Synopsis

```bash
tg-delete-capability KEY [options]
```

## Description

Deletes a capability definition by its key from the workspace configuration.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Capability key to delete |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Delete a capability
tg-delete-capability llm-synthesis

# Delete from a specific workspace
tg-delete-capability graph-rag-retrieval -w production
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-capabilities`](tg-list-capabilities) - List capabilities
- [`tg-get-capability`](tg-get-capability) - Retrieve a capability
- [`tg-put-capability`](tg-put-capability) - Create or update a capability
