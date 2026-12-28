---
title: tg-list-schemas
parent: CLI
review_date: 2027-12-24
---

# tg-list-schemas

List schemas.

## Synopsis

```bash
tg-list-schemas [options]
```

## Description

Lists all schemas configured in the workspace. Schemas define the structure of data artifacts used by the execution orchestrator and query formulation service.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--format FORMAT` | `text` | Output format: `text` or `json` |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# List all schemas
tg-list-schemas

# JSON output
tg-list-schemas --format json
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-get-schema`](tg-get-schema) - Retrieve a schema
- [`tg-put-schema`](tg-put-schema) - Create or update a schema
- [`tg-delete-schema`](tg-delete-schema) - Delete a schema
- [`tg-invoke-query-formulation`](tg-invoke-query-formulation) - Formulate a query against a schema
