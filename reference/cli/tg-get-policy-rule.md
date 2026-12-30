---
title: tg-get-policy-rule
parent: CLI
review_date: 2027-06-13
---

# tg-get-policy-rule

Retrieve an execution policy rule by key.

## Synopsis

```bash
tg-get-policy-rule KEY [options]
```

## Description

Retrieves and displays an execution policy rule, showing its key, label, and Turtle rule definition.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Policy rule key |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Display a policy rule
tg-get-policy-rule deny-gl-no-finance

# JSON output
tg-get-policy-rule deny-gl-no-finance --format json
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-policy-rules`](tg-list-policy-rules) - List policy rules
- [`tg-put-policy-rule`](tg-put-policy-rule) - Create or update a policy rule
- [`tg-delete-policy-rule`](tg-delete-policy-rule) - Delete a policy rule
