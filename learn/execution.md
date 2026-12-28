---
title: Execution orchestration
nav_order: 4
parent: Learn about TrustGraph
---

# Execution orchestration

TrustGraph's existing agent loop handles single-turn question
answering well. But real-world tasks rarely fit into one step —
they need data from multiple sources, transformations, policy
checks, and synthesis. The execution orchestrator is the layer that
makes multi-step workflows possible.

## The problem

Consider a question like: "Compare Q3 contractor spend against
budget across UK engineering teams and draft a summary for finance."

Answering this requires several things to happen, some in parallel:

- Query an ERP system for spend data
- Query the knowledge graph for team structure
- Retrieve budget policy guidelines from documents
- Join the structured data with the graph data
- Redact sensitive salary information
- Synthesise an executive summary

No single retrieval strategy handles this. You need a pipeline —
with typed data flowing between steps, policy enforcement at key
checkpoints, and structured output at the end.

## How it works

The execution orchestrator decomposes a natural-language goal into
a directed acyclic graph (DAG) of steps, then executes them
concurrently.

Three services cooperate:

**The orchestrator** is the entry point. It receives a goal (or an
inline plan, or a stored workflow name), calls the planner, executes
the resulting DAG, and streams terminal output back to the caller.

**The planner** takes a goal and the capability registry, and uses an
LLM to produce a step DAG. Each step names a capability, declares its
dependencies, and specifies typed input/output ports. The planner
understands what each capability can do and how artifacts flow between
them.

**The action worker** dispatches individual steps to capability
handlers. It manages invocation lifecycle, streaming I/O, and artifact
transforms. TrustGraph ships with 13+ built-in handlers covering
document decoding, chunking, extraction, retrieval (graph-rag,
doc-rag, embeddings, SPARQL, triples), text completion, prompt
templates, query formulation, and MCP tool calls. Remote action
handlers extend the system to external services.

## Typed artifacts

Steps communicate through typed artifacts — not raw text. Each port
on a step has a declared type:

| Artifact type | What it carries |
|---|---|
| **TextBlobArtifact** | Free-form text (questions, summaries, prompts) |
| **TabularArtifact** | Structured rows and columns |
| **SubgraphArtifact** | Knowledge graph triples in JSON-LD |
| **QuerySpecArtifact** | A structured query (select, join, filter) |
| **GeoJsonArtifact** | Geospatial features |
| **DocumentReferenceArtifact** | Pointer to a librarian document |
| **ExtractionArtifact** | Extracted triples, entity contexts, and provenance |

Type contracts mean the planner can reason about compatibility —
it won't wire a TabularArtifact into a port that expects text — and
the verification service validates output structure before delivery.

## Policy enforcement

The execution policy engine evaluates SHACL rules at key checkpoints
in the pipeline:

- **Plan preflight** — can this user run this plan at all?
- **Step ingress** — should this step receive these inputs?
- **Step egress** — should this step's output proceed?
- **Artifact egress** — should this specific artifact be delivered?

Verdicts are ALLOW, DENY, or FILTER. A FILTER verdict includes
redaction directives — the policy can mask, truncate, or remove
fields from artifacts before they reach downstream steps or the
caller. Policy rules are authored in Turtle using the
`tg-exec-pol:` ontology.

Every policy decision generates explain triples for a full audit
trail of what was allowed, denied, or redacted.

## Execution modes

The orchestrator supports three modes:

**Plan-execute** (the default) — give it a natural-language goal and
it generates and runs the plan end to end.

**Execute-plan** — provide a JSON plan directly, bypassing the
planner. Useful for testing, replaying known plans, or integrating
with external planners.

**Execute-workflow** — name a stored workflow loaded from workspace
configuration. Workflows are reusable, parameterised plans with
declared inputs and outputs.

## Streaming

Execution is fully streaming. Action handlers emit chunked output as
work progresses — artifact transforms apply to each chunk, and
terminal output starts arriving before the full pipeline completes.
This matters for interactive use: you see results building up, not
a long wait followed by a wall of text.

## When to use it

The execution orchestrator is designed for tasks that go beyond
single-step retrieval:

- **Multi-source queries** that combine knowledge graph data,
  structured data, and document content
- **Data pipelines** that need transformation, joining, and synthesis
- **Policy-sensitive workflows** where certain data must be redacted
  or access-controlled
- **Repeatable workflows** that can be stored, parameterised, and
  reused
- **Tasks involving external services** via MCP tools or remote
  actions

For simple question answering against a single data source, the
existing agent loop and direct RAG invocations remain the right
choice — no need for orchestration overhead.

## Next

[Explainability](explainability) — how TrustGraph traces answers
back to their sources.
