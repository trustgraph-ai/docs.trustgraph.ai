---
title: tg-show-actions
parent: CLI
review_date: 2027-08-26
---

# tg-show-actions

Display registered action handlers and their port definitions.

## Synopsis

```bash
tg-show-actions [ACTION] [options]
```

## Description

Queries the action worker for its registered handlers and displays each handler's name, input ports, and output ports with their artifact types and optional flags. When an action name is given, shows only that handler's detail.

## Options

### Positional Arguments

| Argument | Description |
|----------|-------------|
| `ACTION` | Action name to describe (omit to list all) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-j, --json` | false | Output as JSON |

## Examples

```bash
# List all registered actions
tg-show-actions

# Describe a specific action
tg-show-actions llm-synthesis

# JSON output
tg-show-actions -j
```

## Output

```
llm-synthesis
=============
  Inputs:
    prompt: TextBlobArtifact
    context: TextBlobArtifact (optional)
  Outputs:
    response: TextBlobArtifact

retrieval-graph-rag
===================
  Inputs:
    query: TextBlobArtifact
  Outputs:
    response: TextBlobArtifact
    subgraph: SubgraphArtifact
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-action`](tg-invoke-action) - Invoke an action handler directly
- [`tg-invoke-orchestrator`](tg-invoke-orchestrator) - Run orchestrated workflows
- [`tg-invoke-planner`](tg-invoke-planner) - Generate plans referencing these capabilities
