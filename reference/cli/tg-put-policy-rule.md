---
title: tg-put-policy-rule
parent: CLI
review_date: 2027-12-24
---

# tg-put-policy-rule

Create or update an execution policy rule.

## Synopsis

```bash
tg-put-policy-rule KEY -f FILE [options]
tg-put-policy-rule KEY -r RULE [options]
```

## Description

Loads an execution policy rule from a Turtle file or inline string. Policy rules are SHACL shapes evaluated by the execution policy engine at orchestrator checkpoints. Either `--file` or `--rule` must be provided (mutually exclusive).

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Policy rule key |
| `-f, --file FILE` | Path to a Turtle file containing the rule |
| `-r, --rule RULE` | Inline Turtle rule string |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-l, --label LABEL` | (empty) | Human-readable label for the rule |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Load a rule from a Turtle file
tg-put-policy-rule deny-gl-no-finance -l "Block GL access for non-finance" -f rules/deny-gl.ttl

# Provide a rule inline
tg-put-policy-rule deny-large-plan -l "Block plans over 10 steps" \
  -r '@prefix sh: <http://www.w3.org/ns/shacl#> . ...'
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-policy-rules`](tg-list-policy-rules) - List policy rules
- [`tg-get-policy-rule`](tg-get-policy-rule) - Retrieve a policy rule
- [`tg-delete-policy-rule`](tg-delete-policy-rule) - Delete a policy rule
- [`tg-invoke-policy`](tg-invoke-policy) - Test policy evaluation
