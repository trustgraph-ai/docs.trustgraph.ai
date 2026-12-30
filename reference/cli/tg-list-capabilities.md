---
title: tg-list-capabilities
parent: CLI
review_date: 2027-07-19
---

# tg-list-capabilities

List capabilities.

## Synopsis

```bash
tg-list-capabilities [options]
```

## Description

Lists all capability definitions configured in the workspace. Capabilities describe what the execution orchestrator's action workers can do, including their typed input and output ports.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# List all capabilities
tg-list-capabilities

# JSON output
tg-list-capabilities --format json
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-get-capability`](tg-get-capability) - Retrieve a capability
- [`tg-put-capability`](tg-put-capability) - Create or update a capability
- [`tg-delete-capability`](tg-delete-capability) - Delete a capability
- [`tg-show-actions`](tg-show-actions) - Show registered action handlers
