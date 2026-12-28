---
title: Execution orchestration
nav_order: 13
parent: Quickstart
---

# Execution orchestration

So far you've been invoking individual operations — load documents,
query the graph, run a diff. The execution orchestrator turns a
natural-language question into a multi-step plan and runs it
automatically, chaining actions together and flowing typed artifacts
between them.

This walkthrough uses a demo ERP service as a remote action to show
the full pipeline: register the service, load table schemas, define
capabilities, and let the orchestrator plan and execute a query
end-to-end.

## Architecture overview

```
                       ┌──────────────────────────────────────┐
                       │           Orchestrator               │
                       │                                      │
question ─────────────►│  plan ──► execute steps ──► collect  │──► results
                       │   │            │                     │
                       └───┼────────────┼─────────────────────┘
                           │            │
                           ▼            ▼
                     ┌──────────┐ ┌────────────────────────┐
                     │ Planner  │ │    Action Workers       │
                     │          │ │                         │
                     └──────────┘ │  Built-in actions       │
                           ▲      │  (query-formulation,    │
                           │      │   query-spec-join ...)  │
                    ┌────────────┐│                         │
                    │ Capability ││  Remote action services  │
                    │ Registry   ││  (e.g. ERP service)     │
                    └────────────┘└─────────────────────────┘
```

- **Orchestrator** — receives a question, sends it to the planner,
  executes the resulting steps in dependency order, returns results.
- **Planner** — examines registered capabilities and produces a
  multi-step plan (a DAG of steps).
- **Action workers** — execute individual steps. Some are built-in,
  others are remote services that run in their own container.
- **Capability registry** — describes what each action can do,
  including typed input and output ports.

## Deploy the demo ERP service

The demo ERP service is a containerised service exposing eight
financial tables (departments, cost centres, projects, workforce
budget, procurement, invoices, general ledger, headcount). To deploy
it, add `action-demo-erp` to your input configuration template, or
add this to your Docker Compose file:

```yaml
demo-erp:
  command:
  - python
  - service.py
  - --pubsub-backend
  - pulsar
  - --pulsar-host
  - pulsar://pulsar:6650
  - --log-level
  - INFO
  - --topic
  - demo-erp
  deploy:
    resources:
      limits:
        cpus: '0.5'
        memory: 256M
      reservations:
        cpus: '0.1'
        memory: 256M
  expose:
  - '8000'
  image: docker.io/trustgraph/demo-erp-service:0.11.0
  restart: on-failure:100
```

## Register the remote action

Tell TrustGraph about the ERP service's pub/sub queues and its
input/output types:

```sh
echo '{
  "request-topic": "request:tg:demo-erp",
  "response-topic": "response:tg:demo-erp",
  "inputs": { "query": {"artifact-type": "QuerySpecArtifact"} },
  "outputs": { "results": {"artifact-type": "TabularArtifact"} }
}' | tg-put-config-item --type remote-action --key erp-finance --stdin
```

## Smoke-test the action

Before wiring up the full pipeline, verify the service works with a
hand-crafted query:

```sh
cat > /tmp/query.json << 'EOF'
{
  "version": "1",
  "type": "select",
  "table": "workforce_budget",
  "columns": [
    "line_id", "cost_centre", "fiscal_period", "description",
    "budget_amount", "variance"
  ],
  "filters": [
    { "column": "variance", "op": "gt", "value": 6000 }
  ]
}
EOF

tg-invoke-action erp-finance -i query:QuerySpecArtifact:/tmp/query.json
```

You should see matching rows from the workforce budget table.

## Load table schemas

The planner needs to understand the available tables to formulate
queries. Load the schemas:

```sh
for table in cost_centres departments general_ledger headcount \
             invoices_ap procurement projects workforce_budget; do
  cat schemas/${table}.json | \
    tg-put-config-item --type schema --key ${table} --stdin
done
```

## Register capabilities

Capabilities tell the planner what actions are available and how to
use them. Register the ERP query capability and the built-in query
helpers:

```sh
# ERP query execution
echo '{
  "name": "erp-finance-query",
  "action": "erp-finance",
  "type": "tool",
  "description": "Execute a QuerySpecArtifact against the ERP finance dataset and return matching rows as a TabularArtifact.",
  "inputs": [
    { "port": "query", "artifact_type": "QuerySpecArtifact" }
  ],
  "outputs": [
    { "port": "results", "artifact_type": "TabularArtifact" }
  ]
}' | tg-put-config-item --type planner-capability \
     --key erp-finance-query --stdin

# Natural language → query spec
echo '{
  "name": "query-formulation",
  "action": "query-formulation",
  "type": "tool",
  "description": "Translate a natural language question into a structured QuerySpecArtifact for a single named schema.",
  "inputs": [
    {"port": "question", "artifact_type": "TextBlobArtifact"},
    {"port": "schema-name", "artifact_type": "TextBlobArtifact"}
  ],
  "outputs": [
    {"port": "query-spec", "artifact_type": "QuerySpecArtifact"}
  ]
}' | tg-put-config-item --type planner-capability \
     --key query-formulation --stdin

# Join two query specs
echo '{
  "name": "query-spec-join",
  "action": "query-spec-join",
  "type": "adapter",
  "description": "Join two QuerySpecArtifacts into a single join-type QuerySpec using foreign key relationships.",
  "inputs": [
    {"port": "left", "artifact_type": "QuerySpecArtifact"},
    {"port": "right", "artifact_type": "QuerySpecArtifact"}
  ],
  "outputs": [
    {"port": "query-spec", "artifact_type": "QuerySpecArtifact"}
  ]
}' | tg-put-config-item --type planner-capability \
     --key query-spec-join --stdin

# Add aggregation to a query spec
echo '{
  "name": "query-spec-summarise",
  "action": "query-spec-summarise",
  "type": "adapter",
  "description": "Add GROUP BY and aggregate functions to an existing QuerySpecArtifact.",
  "inputs": [
    {"port": "query-spec", "artifact_type": "QuerySpecArtifact"},
    {"port": "goal", "artifact_type": "TextBlobArtifact"}
  ],
  "outputs": [
    {"port": "query-spec", "artifact_type": "QuerySpecArtifact"}
  ]
}' | tg-put-config-item --type planner-capability \
     --key query-spec-summarise --stdin
```

## Run the planner

With capabilities registered, the planner can reason about data
sources and produce a plan:

```sh
tg-invoke-planner \
  'Query the ERP to find which projects are over budget or at risk'
```

The planner produces a multi-step DAG — for example, two
`query-formulation` steps against different schemas, a join, a
summarisation, and a final ERP query:

```
Plan: plan-57b56e3c
Steps: 5

+------+----------------------+------------+-----------------------------------+
| Step | Capability           | Depends On | Params                            |
+------+----------------------+------------+-----------------------------------+
| 1    | query-formulation    | -          | question=...; schema-name=projects|
| 2    | query-formulation    | -          | question=...; schema-name=...     |
| 3    | query-spec-join      | 1, 2       | left=ref:1:...; right=ref:2:...   |
| 4    | query-spec-summarise | 3          | query-spec=ref:3:...; goal=...    |
| 5    | erp-finance-query    | 4          | query=ref:4:query-spec            |
+------+----------------------+------------+-----------------------------------+
```

## Run end-to-end

The orchestrator ties planning and execution together:

```sh
tg-invoke-orchestrator \
  'Query the ERP to find which projects are over budget or at risk'
```

Output:

```
Run:  65323828-2c6b-487b-9315-d1354e13e5f2
Plan: plan-7235c62a
Artifacts: 1

--- 5/results (TabularArtifact) ---
+------------+--------------------+-------------+----------+---------+----------+
| proj_id    | proj_name          | status      | actual   | budget  | variance |
+------------+--------------------+-------------+----------+---------+----------+
| PROJ-ALPHA | Platform Migration | OVER_BUDGET | 1640000  | 1280000 | 90000    |
| PROJ-DELTA | DC Consolidation   | AT_RISK     | 550000   | 500000  | 25000    |
+------------+--------------------+-------------+----------+---------+----------+
```

From a single natural-language question, the orchestrator planned a
multi-table join with aggregation, executed it against the ERP
service, and returned structured results.

## Try more questions

```sh
# Unapproved budget lines
tg-invoke-orchestrator \
  'Find all unapproved budget lines in the ERP finance data'

# Emergency purchase orders
tg-invoke-orchestrator \
  'Show me any emergency purchase orders in the ERP system'

# Delayed projects
tg-invoke-orchestrator \
  'List all ERP projects that are behind schedule or have missed milestones'
```

Each question produces a different plan tailored to the data sources
and the question's intent.

## Next

[Execution policies](execution-policies) — control who can access
what with SHACL-based policy rules.
