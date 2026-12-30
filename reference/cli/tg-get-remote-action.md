---
title: tg-get-remote-action
parent: CLI
review_date: 2027-06-14
---

# tg-get-remote-action

Retrieve a remote action registration by key.

## Synopsis

```bash
tg-get-remote-action KEY [options]
```

## Description

Retrieves and displays a remote action registration, showing its configuration including endpoint URL, capability binding, and parameter mappings.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Remote action key |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Display a remote action
tg-get-remote-action erp-finance-query

# JSON output
tg-get-remote-action erp-finance-query --format json
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-remote-actions`](tg-list-remote-actions) - List remote actions
- [`tg-put-remote-action`](tg-put-remote-action) - Create or update a remote action
- [`tg-delete-remote-action`](tg-delete-remote-action) - Delete a remote action
