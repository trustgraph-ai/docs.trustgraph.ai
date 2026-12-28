---
title: tg-delete-schema
parent: CLI
review_date: 2027-12-24
---

# tg-delete-schema

Delete a schema.

## Synopsis

```bash
tg-delete-schema KEY [options]
```

## Description

Deletes a schema definition by its key from the workspace configuration.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Schema key to delete |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Delete a schema
tg-delete-schema finance-transactions

# Delete from a specific workspace
tg-delete-schema employee-records -w production
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-schemas`](tg-list-schemas) - List schemas
- [`tg-get-schema`](tg-get-schema) - Retrieve a schema
- [`tg-put-schema`](tg-put-schema) - Create or update a schema
