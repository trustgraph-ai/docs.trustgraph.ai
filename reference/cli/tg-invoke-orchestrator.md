---
title: tg-invoke-orchestrator
parent: CLI
review_date: 2027-07-07
---

# tg-invoke-orchestrator

Invoke the execution orchestrator with a goal.

## Synopsis

```bash
tg-invoke-orchestrator [GOAL] [options]
```

## Description

Sends a goal to the execution orchestrator, which generates (or receives) a plan and dispatches steps to action workers. Artifacts are streamed as each step completes. In `plan-execute` mode the orchestrator calls the planner to build a step graph from the goal; in `execute-plan` mode a pre-built JSON plan is loaded from file; in `execute-workflow` mode a named workflow is executed.

## Options

### Positional Arguments

| Argument | Description |
|----------|-------------|
| `GOAL` | Natural language goal (reads from stdin if omitted) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-r, --run-id ID` | auto-generated | Run identifier |
| `-j, --json` | false | Output as JSON |
| `--operation MODE` | `plan-execute` | Operation mode: `plan-execute`, `execute-plan`, or `execute-workflow` |
| `--plan-file FILE` | | Path to a JSON plan file (required for `execute-plan`) |
| `--workflow NAME` | | Workflow name (required for `execute-workflow`) |
| `-e, --effort LEVEL` | service default | Planner effort level: `low` or `high` |
| `--bindings-file FILE` | | Path to a JSON bindings file for parameterised plans |

## Examples

```bash
# Plan and execute from a goal
tg-invoke-orchestrator "Summarise expenses by quarter from the finance dataset"

# Execute a pre-built plan
tg-invoke-orchestrator --operation execute-plan --plan-file plan.json

# Execute a named workflow with input bindings
tg-invoke-orchestrator --operation execute-workflow --workflow monthly-report \
  --bindings-file bindings.json

# JSON output for scripting
tg-invoke-orchestrator -j "List all suppliers with overdue invoices"
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-planner`](tg-invoke-planner) - Generate an execution plan without running it
- [`tg-invoke-action`](tg-invoke-action) - Invoke a single action handler directly
- [`tg-invoke-policy`](tg-invoke-policy) - Test policy evaluation on a plan or step
- [`tg-invoke-verification`](tg-invoke-verification) - Validate an artifact against a schema
- [`tg-show-actions`](tg-show-actions) - List registered action handlers
