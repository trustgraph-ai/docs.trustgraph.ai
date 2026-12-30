---
title: tg-invoke-verification
parent: CLI
review_date: 2027-07-16
---

# tg-invoke-verification

Validate an artifact against an expected type schema.

## Synopsis

```bash
tg-invoke-verification EXPECTED_TYPE [ARTIFACT_FILE] [options]
```

## Description

Sends an artifact payload to the verification service, which validates it against the expected artifact type schema. Returns a PASS or FAIL result with a tier level and any violations found. Used to test that action outputs conform to their declared port contracts before passing artifacts downstream in the orchestrator.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `EXPECTED_TYPE` (positional) | Expected artifact type (e.g. `TabularArtifact`, `SubgraphArtifact`) |

### Positional Arguments

| Argument | Description |
|----------|-------------|
| `ARTIFACT_FILE` | Path to JSON artifact file (reads from stdin if omitted) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-r, --run-id ID` | `run-cli` | Run identifier |
| `-s, --step-id ID` | `step-cli` | Step identifier |
| `-j, --json` | false | Output as JSON |

## Examples

```bash
# Validate an artifact from file
tg-invoke-verification TabularArtifact output.json

# Validate from stdin
cat artifact.json | tg-invoke-verification SubgraphArtifact

# JSON output
tg-invoke-verification -j TabularArtifact output.json
```

## Output

```
Result: PASS (tier 2)
No violations.
```

On failure:

```
Result: FAIL (tier 1)
Violations: 2

  [ERROR] columns: required field missing
  [WARNING] rows: expected array, got object
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-orchestrator`](tg-invoke-orchestrator) - Run workflows with verification enabled
- [`tg-invoke-action`](tg-invoke-action) - Invoke an action and inspect its output
- [`tg-show-actions`](tg-show-actions) - View expected port types for each handler
