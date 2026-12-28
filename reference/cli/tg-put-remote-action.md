---
title: tg-put-remote-action
parent: CLI
review_date: 2027-12-24
---

# tg-put-remote-action

Create or update a remote action registration.

## Synopsis

```bash
tg-put-remote-action KEY -f FILE [options]
```

## Description

Loads a remote action registration from a JSON configuration file. Remote actions define external services that the execution orchestrator can invoke, including endpoint URL, capability binding, and parameter mappings.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Remote action key |
| `-f, --file FILE` | Path to a JSON configuration file |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Register a remote action
tg-put-remote-action erp-finance-query -f actions/erp-finance.json

# Register in a specific workspace
tg-put-remote-action web-scraper -f actions/web.json -w production
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-remote-actions`](tg-list-remote-actions) - List remote actions
- [`tg-get-remote-action`](tg-get-remote-action) - Retrieve a remote action
- [`tg-delete-remote-action`](tg-delete-remote-action) - Delete a remote action
