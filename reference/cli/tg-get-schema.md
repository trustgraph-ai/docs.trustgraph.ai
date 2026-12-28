---
title: tg-get-schema
parent: CLI
review_date: 2027-12-24
---

# tg-get-schema

Retrieve a schema by key.

## Synopsis

```bash
tg-get-schema KEY [options]
```

## Description

Retrieves and displays a schema definition, showing its structure including table names, column definitions, and types.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Schema key |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Display a schema
tg-get-schema finance-transactions

# JSON output
tg-get-schema finance-transactions --format json
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-schemas`](tg-list-schemas) - List schemas
- [`tg-put-schema`](tg-put-schema) - Create or update a schema
- [`tg-delete-schema`](tg-delete-schema) - Delete a schema
