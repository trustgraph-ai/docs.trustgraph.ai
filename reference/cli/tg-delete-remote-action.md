---
title: tg-delete-remote-action
parent: CLI
review_date: 2027-12-24
---

# tg-delete-remote-action

Delete a remote action registration.

## Synopsis

```bash
tg-delete-remote-action KEY [options]
```

## Description

Deletes a remote action registration by its key from the workspace configuration.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Remote action key to delete |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Delete a remote action
tg-delete-remote-action erp-finance-query

# Delete from a specific workspace
tg-delete-remote-action web-scraper -w production
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-remote-actions`](tg-list-remote-actions) - List remote actions
- [`tg-get-remote-action`](tg-get-remote-action) - Retrieve a remote action
- [`tg-put-remote-action`](tg-put-remote-action) - Create or update a remote action
