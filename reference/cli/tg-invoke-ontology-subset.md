---
title: tg-invoke-ontology-subset
parent: CLI
review_date: 2027-07-06
---

# tg-invoke-ontology-subset

Select relevant ontology subset for given text.

## Synopsis

```bash
tg-invoke-ontology-subset TEXT [options]
```

## Description

Queries the ontology service to retrieve the ontology classes, object properties, and datatype properties most relevant to the given text. The service uses vector similarity search over embedded ontology elements, with dependency resolution to include related classes and properties. Useful for inspecting which parts of the ontology the system would use for a given query or document chunk.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `TEXT` (positional) | Text to match against ontology elements |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-k, --top-k K` | `10` | Number of top ontology elements to retrieve |
| `-s, --similarity-threshold THRESHOLD` | `0.3` | Minimum similarity threshold for matching |
| `-j, --json` | false | Output as JSON |

## Examples

```bash
# Find relevant ontology elements for a question
tg-invoke-ontology-subset "What sensors are used on the spacecraft?"

# With custom thresholds and JSON output
tg-invoke-ontology-subset -k 20 -s 0.5 -j "aircraft engine performance"
```

## Output

```
Ontology: aerospace
Namespace: http://example.org/aerospace#

Classes (3):
  Spacecraft
  Sensor
  Instrument

Object Properties (2):
  hasSensor
  hasInstrument

Datatype Properties (1):
  sensorRange
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-list-ontologies`](tg-list-ontologies) - List loaded ontologies and their status
- [`tg-invoke-nl-sparql`](tg-invoke-nl-sparql) - Translate natural language to SPARQL
- [`tg-put-ontology`](tg-put-ontology) - Load an ontology
