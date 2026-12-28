---
title: tg-delete-policy-rule
parent: CLI
review_date: 2027-12-24
---

# tg-delete-policy-rule

Delete an execution policy rule.

## Synopsis

```bash
tg-delete-policy-rule KEY [options]
```

## Description

Deletes an execution policy rule by its key from the workspace configuration.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Policy rule key to delete |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Delete a policy rule
tg-delete-policy-rule deny-gl-no-finance

# Delete from a specific workspace
tg-delete-policy-rule deny-large-plan -w production
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-policy-rules`](tg-list-policy-rules) - List policy rules
- [`tg-get-policy-rule`](tg-get-policy-rule) - Retrieve a policy rule
- [`tg-put-policy-rule`](tg-put-policy-rule) - Create or update a policy rule
