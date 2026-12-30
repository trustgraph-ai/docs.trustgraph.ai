---
title: tg-invoke-policy
parent: CLI
review_date: 2027-07-09
---

# tg-invoke-policy

Evaluate an execution policy rule against a plan, step, or artifact.

## Synopsis

```bash
tg-invoke-policy [options]
```

## Description

Sends a plan, step, or artifact to the policy engine for evaluation. The engine constructs an RDF graph of the execution context (including user identity from the auth token), applies SHACL policy rules, and returns an ALLOW, DENY, or FILTER verdict. User context is supplied by the authentication token — use `tg-mint-token` to create tokens with specific user context for testing.

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-r, --run-id ID` | `run-cli` | Run identifier |
| `-s, --step-id ID` | `step-cli` | Step identifier |
| `-e, --evaluation-type TYPE` | `step-egress` | Evaluation checkpoint: `plan-preflight`, `step-ingress`, `step-egress`, or `artifact-egress` |
| `-j, --json` | false | Output as JSON |
| `--plan JSON` | | Plan JSON string for evaluation context |
| `--step JSON` | | Step JSON string for evaluation context |
| `--artifact JSON` | | Artifact JSON string for evaluation context |

## Examples

```bash
# Evaluate step-egress policy with a step definition
tg-invoke-policy --step '{"capability": "retrieval-graph-rag", "action": "query"}'

# Evaluate artifact-egress with a specific artifact
tg-invoke-policy -e artifact-egress \
  --artifact '{"artifact-type": "TabularArtifact", "columns": ["name", "salary"]}'

# Plan-level preflight check
tg-invoke-policy -e plan-preflight --plan @plan.json

# JSON output for scripting
tg-invoke-policy -j -e step-egress --step @step.json
```

## Output

```
Evaluation: step-egress
Verdict: ALLOW
Attestations: 2
```

When the verdict is FILTER, redaction directives are included describing which fields to mask, truncate, or remove.

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-orchestrator`](tg-invoke-orchestrator) - Run orchestrated workflows with policy enforcement
- [`tg-list-policy-rules`](tg-list-policy-rules) - List configured policy rules
- [`tg-put-policy-rule`](tg-put-policy-rule) - Load a policy rule from Turtle
- [`tg-mint-token`](tg-mint-token) - Mint a token with custom user context for testing
