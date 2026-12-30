---
title: tg-invoke-action
parent: CLI
review_date: 2027-06-18
---

# tg-invoke-action

Invoke an action worker with a capability and parameters.

## Synopsis

```bash
tg-invoke-action CAPABILITY [options]
```

## Description

Sends a request to the action worker for a specific capability (e.g. `llm-synthesis`, `retrieval-graph-rag`, `chunking`). Inputs are passed as typed artifacts via `-p`, loaded from files via `-i`, or as text shorthand via `-T`. The worker streams typed artifact output as it completes.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `CAPABILITY` (positional) | Capability to invoke (e.g. `llm-synthesis`, `retrieval-graph-rag`) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-j, --json` | false | Output as JSON |
| `-p, --param NAME:TYPE:VALUE` | | Input parameter as `NAME:TYPE:VALUE` where VALUE is JSON (repeatable) |
| `-i, --input NAME:TYPE:FILE` | | Input from file as `NAME:TYPE:FILE` (repeatable) |
| `-T, --text NAME=VALUE` | | Text input shorthand — wraps VALUE as a `TextBlobArtifact` (repeatable) |

## Examples

```bash
# Invoke LLM synthesis with a text prompt
tg-invoke-action llm-synthesis -T question="What are total expenses?"

# Invoke with a typed artifact parameter
tg-invoke-action retrieval-graph-rag \
  -p 'query:TextBlobArtifact:{"text": "What sensors does the rover use?"}'

# Load input artifact from file
tg-invoke-action chunking -i 'document:DocumentReferenceArtifact:doc.json'

# JSON output
tg-invoke-action -j llm-synthesis -T question="Summarise the dataset"
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-show-actions`](tg-show-actions) - List registered action handlers and their ports
- [`tg-invoke-orchestrator`](tg-invoke-orchestrator) - Run a full orchestrated workflow
- [`tg-invoke-planner`](tg-invoke-planner) - Generate a plan referencing capabilities
