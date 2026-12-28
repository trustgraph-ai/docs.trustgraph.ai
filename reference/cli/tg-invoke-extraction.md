---
title: tg-invoke-extraction
parent: CLI
review_date: 2027-12-24
---

# tg-invoke-extraction

Invoke a knowledge extraction service on text.

## Synopsis

```bash
tg-invoke-extraction -k KIND [TEXT] [options]
```

## Description

Sends text to one of the extraction services (definitions, relationships, or ontology) and returns the extracted triples, entity contexts, and provenance triples. The extraction kind determines which pipeline processes the text. Use `--ontology-ids` to restrict which ontologies provide context for the extraction.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-k, --kind KIND` | Extraction type: `definitions`, `relationships`, or `ontology` |

### Positional Arguments

| Argument | Description |
|----------|-------------|
| `TEXT` | Text to extract from (reads from stdin if omitted) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-d, --document-id ID` | | Source document ID for provenance tracking |
| `-o, --ontology-ids ID [ID ...]` | all | Restrict to these ontology IDs |

## Examples

```bash
# Extract definitions from text
tg-invoke-extraction -k definitions "The Mars Rover is a robotic spacecraft."

# Extract relationships with ontology scope
tg-invoke-extraction -k relationships -o aerospace \
  "The rover uses a spectrometer to analyse soil samples."

# Pipe text from a file
cat document.txt | tg-invoke-extraction -k definitions -d doc-001
```

## Output

```
Extracted 3 triple(s):
  (http://example.org/MarsRover, http://www.w3.org/1999/02/22-rdf-syntax-ns#type, http://example.org/Spacecraft)
  (http://example.org/MarsRover, http://www.w3.org/2000/01/rdf-schema#label, Mars Rover)
  (http://example.org/MarsRover, http://www.w3.org/2000/01/rdf-schema#comment, A robotic spacecraft...)

1 entity context(s):
  http://example.org/MarsRover: The Mars Rover is a robotic spacecraft designed...

3 provenance triple(s)
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-chunk`](tg-invoke-chunk) - Chunk a document before extraction
- [`tg-invoke-document-decode`](tg-invoke-document-decode) - Decode a document before extraction
- [`tg-list-ontologies`](tg-list-ontologies) - List available ontology IDs
- [`tg-invoke-action`](tg-invoke-action) - Invoke the extraction action handler
