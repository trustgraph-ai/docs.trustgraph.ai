---
title: tg-invoke-nl-sparql
parent: CLI
review_date: 2027-07-05
---

# tg-invoke-nl-sparql

Translate a natural language question to a SPARQL query.

## Synopsis

```bash
tg-invoke-nl-sparql QUESTION [options]
```

## Description

Sends a natural language question to the NL-to-SPARQL translation service. The service retrieves the relevant ontology subset for schema context, extracts entity mentions from the question, resolves them to knowledge graph URIs via typed graph embeddings, and generates a SPARQL query using an LLM. Returns both the generated SPARQL and the resolved entity mappings with confidence scores.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `QUESTION` (positional) | Natural language question to translate to SPARQL |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-c, --collection COLLECTION` | `default` | Collection identifier |
| `-l, --limit LIMIT` | `10` | Result limit hint for the generated query |
| `-j, --json` | false | Output as JSON |

## Examples

```bash
# Translate a question to SPARQL
tg-invoke-nl-sparql "What sensors does the Mars Rover use?"

# With a specific collection and JSON output
tg-invoke-nl-sparql -c aerospace -j "Which aircraft have a range over 5000km?"
```

## Output

```
Resolved entities:
  Mars Rover -> http://example.org/MarsRover [Spacecraft] (score: 0.923)

Generated SPARQL:
SELECT ?sensor ?label WHERE {
  <http://example.org/MarsRover> <http://example.org/hasSensor> ?sensor .
  ?sensor <http://www.w3.org/2000/01/rdf-schema#label> ?label .
} LIMIT 10
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-sparql-nl-query`](tg-invoke-sparql-nl-query) - Translate and execute in one step
- [`tg-invoke-sparql-query`](tg-invoke-sparql-query) - Execute a SPARQL query directly
- [`tg-invoke-ontology-subset`](tg-invoke-ontology-subset) - Select relevant ontology subset
