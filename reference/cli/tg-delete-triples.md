---
title: tg-delete-triples
parent: CLI
review_date: 2027-05-29
---

# tg-delete-triples

Delete triples from a named graph by pattern.

## Synopsis

```bash
tg-delete-triples [-s SUBJECT] [-p PREDICATE] [-o OBJECT] [options]
```

## Description

Deletes triples from a named graph that match the given subject, predicate, and/or object pattern. At least one of `-s`, `-p`, or `-o` must be specified. Omitted fields act as wildcards — for example, specifying only `-s` deletes all triples with that subject regardless of predicate or object.

## Options

### Pattern Arguments (at least one required)

| Option | Description |
|--------|-------------|
| `-s, --subject TERM` | Subject filter (auto-detected as IRI or literal) |
| `-p, --predicate TERM` | Predicate filter |
| `-o, --object TERM` | Object filter (IRI or literal) |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-g, --named-graph IRI` | _(empty — default graph)_ | Named graph IRI |
| `-u, --api-url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-C, --collection COLLECTION` | `default` | Collection identifier |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |

## Examples

```bash
# Delete all triples about an entity
tg-delete-triples -g urn:graph:source -s "http://example.org/entity"

# Delete all label triples
tg-delete-triples -g urn:graph:source \
  -p "http://www.w3.org/2000/01/rdf-schema#label"

# Delete a specific triple
tg-delete-triples -g urn:graph:source \
  -s "http://example.org/entity" \
  -p "http://example.org/name" \
  -o "Old Name"
```

## Output

```
Delete operation completed
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-write-triples`](tg-write-triples) - Write triples to a named graph
- [`tg-sync-triples`](tg-sync-triples) - Sync triples via diff-load
- [`tg-query-graph`](tg-query-graph) - Query triples by pattern
- [`tg-show-graph`](tg-show-graph) - Dump graph triples
