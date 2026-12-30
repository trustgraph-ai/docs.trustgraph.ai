---
title: tg-invoke-query-formulation
parent: CLI
review_date: 2027-07-10
---

# tg-invoke-query-formulation

Translate a natural language question to a QuerySpec.

## Synopsis

```bash
tg-invoke-query-formulation [QUESTION] -s SCHEMA_NAME [options]
```

## Description

Sends a natural language question and a schema name to the query formulation service. The service translates the question into a structured `QuerySpec` — a typed query object describing table selections, column projections, filters, ordering, joins, and limits. The QuerySpec can be used by downstream action handlers (e.g. `query-spec-join`, `query-spec-summarise`) in an orchestrated workflow.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-s, --schema-name NAME` | Schema name to formulate query against |

### Positional Arguments

| Argument | Description |
|----------|-------------|
| `QUESTION` | Natural language question (reads from stdin if omitted) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-j, --json` | false | Output raw JSON response |

## Examples

```bash
# Formulate a query against a schema
tg-invoke-query-formulation -s finance "What are total expenses by quarter?"

# JSON output for scripting
tg-invoke-query-formulation -j -s inventory "List items with stock below 10"
```

## Output

```
Type: select
Table: expenses
Columns: quarter, total_amount
Filters:
Order:
  total_amount desc
Limit: 100
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-orchestrator`](tg-invoke-orchestrator) - Run workflows that include query formulation
- [`tg-invoke-action`](tg-invoke-action) - Invoke query-spec-join or query-spec-summarise handlers
- [`tg-list-schemas`](tg-list-schemas) - List available schemas
