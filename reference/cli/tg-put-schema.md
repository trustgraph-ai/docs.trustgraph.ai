---
title: tg-put-schema
parent: CLI
review_date: 2027-08-16
---

# tg-put-schema

Create or update a schema.

## Synopsis

```bash
tg-put-schema KEY -f FILE [options]
```

## Description

Loads a schema definition from a JSON file. Schemas define the structure of data artifacts — table names, column definitions, and types — used by the query formulation service and execution orchestrator.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `KEY` (positional) | Schema key |
| `-f, --file FILE` | Path to a JSON schema definition file |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Load a schema
tg-put-schema finance-transactions -f schemas/finance.json

# Load into a specific workspace
tg-put-schema employee-records -f schemas/hr.json -w production
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-schemas`](tg-list-schemas) - List schemas
- [`tg-get-schema`](tg-get-schema) - Retrieve a schema
- [`tg-delete-schema`](tg-delete-schema) - Delete a schema
