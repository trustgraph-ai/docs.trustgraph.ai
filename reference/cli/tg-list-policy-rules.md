---
title: tg-list-policy-rules
parent: CLI
review_date: 2027-12-24
---

# tg-list-policy-rules

List execution policy rules.

## Synopsis

```bash
tg-list-policy-rules [options]
```

## Description

Lists all execution policy rules configured in the workspace. Each rule is identified by a key and has an optional human-readable label. Rules are SHACL-based Turtle definitions evaluated at orchestrator policy checkpoints.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# List all policy rules
tg-list-policy-rules

# JSON output for scripting
tg-list-policy-rules --format json
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-get-policy-rule`](tg-get-policy-rule) - Retrieve a policy rule
- [`tg-put-policy-rule`](tg-put-policy-rule) - Create or update a policy rule
- [`tg-delete-policy-rule`](tg-delete-policy-rule) - Delete a policy rule
- [`tg-invoke-policy`](tg-invoke-policy) - Test policy evaluation
