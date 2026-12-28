---
title: tg-list-remote-actions
parent: CLI
review_date: 2027-12-24
---

# tg-list-remote-actions

List remote action registrations.

## Synopsis

```bash
tg-list-remote-actions [options]
```

## Description

Lists all remote action registrations configured in the workspace. Remote actions define external services that the execution orchestrator can invoke as action steps.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# List all remote actions
tg-list-remote-actions

# JSON output
tg-list-remote-actions --format json
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-get-remote-action`](tg-get-remote-action) - Retrieve a remote action
- [`tg-put-remote-action`](tg-put-remote-action) - Create or update a remote action
- [`tg-delete-remote-action`](tg-delete-remote-action) - Delete a remote action
- [`tg-invoke-action`](tg-invoke-action) - Invoke an action handler
