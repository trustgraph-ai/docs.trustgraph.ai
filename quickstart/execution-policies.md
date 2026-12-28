---
title: Execution policies
nav_order: 14
parent: Quickstart
---

# Execution policies

The orchestrator runs whatever plan the planner produces. But in
practice you need guardrails — who can query which tables, what data
is too sensitive to return, which operations require specific roles.
Execution policies provide this control.

This walkthrough builds on the
[execution orchestration](execution) quickstart — you'll need the ERP
service, schemas, and capabilities already set up.

## How policies work

Policies are SHACL-based rules evaluated at defined points in the
execution pipeline. Each rule inspects the execution context — the
step or plan being evaluated and the user's context — and produces a
verdict: allow or deny.

```
request ──► Policy Engine ──► verdict
                │
                ├── Plan Preflight  (before a plan starts)
                ├── Step Ingress    (before each step executes)
                └── ...
                │
          ┌─────┴──────┐
          │ SHACL Rules │
          │             │
          │  inspect:   │
          │  - inputs   │
          │  - user ctx │
          │  - roles    │
          └─────────────┘
```

A rule that produces no validation result means the operation is
allowed. A result with a `Deny` verdict blocks it, and the message
is returned to the caller.

## Write a step-level policy

Let's block access to the `general_ledger` table unless the user
holds the `finance` role. This rule fires at **step-ingress** — just
before a step executes:

```sh
echo '
@prefix sh:          <http://www.w3.org/ns/shacl#> .
@prefix rdfs:        <http://www.w3.org/2000/01/rdf-schema#> .
@prefix tg-exec:     <https://trustgraph.ai/ontology/exec/> .
@prefix tg-exec-pol: <https://trustgraph.ai/ontology/exec-pol/> .
@prefix tg-uc:       <https://trustgraph.ai/ns/user-context/> .
@prefix eval:        <urn:tg:eval:> .

tg-exec-pol:DenyGeneralLedgerWithoutFinanceRole a sh:NodeShape ;
    rdfs:label "Block general_ledger access without finance role" ;
    sh:order 10 ;
    sh:target [
        a sh:SPARQLTarget ;
        sh:select """
            SELECT $this
            WHERE {
                $this a tg-exec:Step .
                $this tg-exec-pol:evaluationType tg-exec-pol:StepIngress .
            }
        """
    ] ;
    sh:rule [
        a sh:SPARQLRule ;
        sh:construct """
            CONSTRUCT {
                [ a sh:ValidationResult ;
                  tg-exec-pol:verdict tg-exec-pol:Deny ;
                  tg-exec-pol:disclosure tg-exec-pol:Transparent ;
                  sh:resultMessage
                    "Access to general_ledger requires the finance role" ]
            }
            WHERE {
                $this tg-exec:input ?p .
                ?p tg-exec:inputKey "schema-name" ;
                   tg-exec:artifact ?a .
                ?a a tg-exec:TextBlobArtifact ;
                   tg-exec:text "general_ledger" .
                FILTER NOT EXISTS {
                    eval:context tg-uc:role "finance" .
                }
            }
        """
    ] .
' | \
  jq -Rs '{ "label": "Block general_ledger without finance role", "rule": . }' | \
  tg-put-config-item \
    --type execution-policy-rule --key deny-gl-step-ingress --stdin
```

Key points about this rule:

- The **target** selects `tg-exec:Step` nodes at the `StepIngress`
  evaluation point.
- The SPARQL rule checks whether the step's `schema-name` input is
  `general_ledger`.
- `FILTER NOT EXISTS` checks the user context for the `finance` role.
  If the role is present, the WHERE clause doesn't match, so no deny
  verdict is produced.
- `Transparent` disclosure means the denial message is returned to
  the caller.

## Test the step-level policy

Create a test step definition and evaluate the policy against it:

```sh
echo '{
  "step-id": "test-1",
  "capability": "query-formulation",
  "inputs": {
    "schema-name": {
      "artifact-type": "TextBlobArtifact",
      "artifact": {"text": "general_ledger"}
    }
  }
}' > /tmp/test-step.json

# Without a token — should be denied
tg-invoke-policy -e step-ingress --step /tmp/test-step.json
```

The policy denies the request: `Access to general_ledger requires
the finance role`.

## Mint a token with the required role

Create a signed token carrying the `finance` role:

```sh
token=$(
  tg-mint-token -w default --self --user-context '{"roles": ["finance"]}'
)

# With the token — should be allowed
tg-invoke-policy -e step-ingress --step /tmp/test-step.json -t ${token}
```

This time the policy allows the request — the `finance` role is
present in the user context.

## Add a plan-level policy

Step-ingress policies catch individual steps, but sometimes you want
to reject an entire plan before any steps run. The **plan-preflight**
evaluation point inspects the complete plan:

```sh
echo '
@prefix sh:          <http://www.w3.org/ns/shacl#> .
@prefix rdfs:        <http://www.w3.org/2000/01/rdf-schema#> .
@prefix tg-exec:     <https://trustgraph.ai/ontology/exec/> .
@prefix tg-exec-pol: <https://trustgraph.ai/ontology/exec-pol/> .
@prefix tg-uc:       <https://trustgraph.ai/ns/user-context/> .
@prefix eval:        <urn:tg:eval:> .

tg-exec-pol:DenyPlanWithGeneralLedgerWithoutFinanceRole a sh:NodeShape ;
    rdfs:label "Block plans accessing general_ledger without finance role" ;
    sh:order 10 ;
    sh:target [
        a sh:SPARQLTarget ;
        sh:select """
            SELECT $this
            WHERE {
                $this a tg-exec:ExecutionPlan .
                $this tg-exec-pol:evaluationType tg-exec-pol:PlanPreflight .
            }
        """
    ] ;
    sh:rule [
        a sh:SPARQLRule ;
        sh:construct """
            CONSTRUCT {
                [ a sh:ValidationResult ;
                  tg-exec-pol:verdict tg-exec-pol:Deny ;
                  tg-exec-pol:disclosure tg-exec-pol:Transparent ;
                  sh:resultMessage
                    "Plan accesses general_ledger which requires the finance role" ]
            }
            WHERE {
                $this tg-exec:hasStep ?step .
                ?step tg-exec:input ?p .
                ?p tg-exec:inputKey "schema-name" ;
                   tg-exec:artifact ?a .
                ?a a tg-exec:TextBlobArtifact ;
                   tg-exec:text "general_ledger" .
                FILTER NOT EXISTS {
                    eval:context tg-uc:role "finance" .
                }
            }
        """
    ] .
' | \
  jq -Rs '{ "label": "Block plans accessing general_ledger without finance role", "rule": . }' | \
  tg-put-config-item \
    --type execution-policy-rule --key deny-gl-plan-preflight --stdin
```

The difference: this targets `tg-exec:ExecutionPlan` at
`PlanPreflight` and traverses from the plan to its steps via
`tg-exec:hasStep`. If **any** step accesses `general_ledger` without
the role, the entire plan is denied before anything runs.

## Test through the orchestrator

The orchestrator enforces policies automatically. Without a token,
a question that touches the general ledger is denied:

```sh
# Denied — no finance role
tg-invoke-orchestrator \
  'Show all general ledger entries with audit flags'
```

With a token, it executes:

```sh
# Allowed — finance role present
tg-invoke-orchestrator --token ${token} \
  'Show all general ledger entries with audit flags'
```

The orchestrator plans the query, the plan-preflight policy checks
the user's roles, and with the `finance` token the query executes
and returns results.

## Next

[What next?](what-next) — you've completed the quickstart. Here's
where to go from here.
