---
title: tg-write-triples
parent: CLI
review_date: 2027-12-24
---

# tg-write-triples

Write triples to a named graph.

## Synopsis

```bash
tg-write-triples -g NAMED_GRAPH < data.nt
```

## Description

Reads triples from stdin in N-Triples format (one triple per line) and writes them to the specified named graph. Each line should follow N-Triples syntax: `<subject> <predicate> <object> .`

Supports IRIs (`<http://...>`), string literals (`"value"`), language-tagged literals (`"value"@en`), and datatype literals (`"42"^^<http://www.w3.org/2001/XMLSchema#integer>`). Lines starting with `#` and blank lines are ignored.

## Options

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
# Write a single triple
echo '<http://ex.org/s> <http://ex.org/p> "value" .' | \
  tg-write-triples -g urn:graph:source

# Write from an N-Triples file
cat data.nt | tg-write-triples -g urn:graph:source -C my-collection

# Write multiple triples
tg-write-triples -g urn:graph:source <<EOF
<http://ex.org/Mars> <http://ex.org/hasMoon> <http://ex.org/Phobos> .
<http://ex.org/Mars> <http://ex.org/hasMoon> <http://ex.org/Deimos> .
EOF
```

## Output

```
Wrote 2 triples to urn:graph:source
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-delete-triples`](tg-delete-triples) - Delete triples by pattern
- [`tg-sync-triples`](tg-sync-triples) - Sync triples via diff-load
- [`tg-load-turtle`](tg-load-turtle) - Import triples from Turtle files
- [`tg-show-graph`](tg-show-graph) - Dump graph triples
