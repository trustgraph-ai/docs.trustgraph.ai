---
title: tg-get-capability
parent: CLI
review_date: 2027-12-24
---

# tg-get-capability

Retrieve a capability by key.

## Synopsis

```bash
tg-get-capability KEY [options]
```

## Description

Retrieves and displays a capability definition, showing its key, label, bound action handler, and typed input/output port definitions.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Capability key |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Display a capability
tg-get-capability llm-synthesis

# JSON output
tg-get-capability graph-rag-retrieval --format json
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-capabilities`](tg-list-capabilities) - List capabilities
- [`tg-put-capability`](tg-put-capability) - Create or update a capability
- [`tg-delete-capability`](tg-delete-capability) - Delete a capability
- [`tg-show-actions`](tg-show-actions) - Show registered action handlers
