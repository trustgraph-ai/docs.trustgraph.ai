---
title: tg-invoke-sparql-nl-query
parent: CLI
review_date: 2027-12-02
---

# tg-invoke-sparql-nl-query

Answer a natural language question via SPARQL.

## Synopsis

```bash
tg-invoke-sparql-nl-query QUESTION [options]
```

## Description

Chains NL-to-SPARQL translation with SPARQL execution to answer a natural language question end-to-end. The service translates the question to SPARQL (with ontology-aware entity resolution), executes the generated query, and returns both the SPARQL and its results. If SPARQL execution fails, the generated query and resolved entities are still returned.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `QUESTION` (positional) | Natural language question to answer |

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
# Ask a question and get results
tg-invoke-sparql-nl-query "What sensors does the Mars Rover use?"

# JSON output for scripting
tg-invoke-sparql-nl-query -j "List all aircraft manufacturers"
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

?sensor               ?label
----------------------------------------------
http://example.org/s1  Spectrometer
http://example.org/s2  Thermal Camera
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-nl-sparql`](tg-invoke-nl-sparql) - Translate only (without executing)
- [`tg-invoke-sparql-query`](tg-invoke-sparql-query) - Execute a SPARQL query directly
- [`tg-invoke-ontology-subset`](tg-invoke-ontology-subset) - Select relevant ontology subset
