---
title: tg-invoke-planner
parent: CLI
review_date: 2027-12-24
---

# tg-invoke-planner

Generate an execution plan from a natural language goal.

## Synopsis

```bash
tg-invoke-planner [GOAL] [options]
```

## Description

Sends a goal to the planner service, which generates a multi-step execution plan. The plan describes steps, the capability each step invokes, typed input/output ports, data flow between steps, and reasoning. The plan can be saved to a file and later executed via `tg-invoke-orchestrator --operation execute-plan`.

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
| `-r, --run-id ID` | `run-cli` | Run identifier |
| `-e, --effort LEVEL` | service default | Planner effort level: `low` or `high` |
| `-j, --json` | false | Output as JSON |

## Examples

```bash
# Generate a plan
tg-invoke-planner "Extract entities from the uploaded PDF and build a knowledge graph"

# Save plan to file for later execution
tg-invoke-planner -j "Summarise quarterly expenses" > plan.json

# Pipe goal from stdin
echo "Compare revenue across regions" | tg-invoke-planner
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-orchestrator`](tg-invoke-orchestrator) - Execute a plan or goal end-to-end
- [`tg-invoke-policy`](tg-invoke-policy) - Evaluate policy against a plan
- [`tg-show-actions`](tg-show-actions) - List available capabilities for planning
