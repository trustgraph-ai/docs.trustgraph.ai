---
title: tg-invoke-chunk
parent: CLI
review_date: 2027-06-20
---

# tg-invoke-chunk

Invoke the chunker service on a librarian document.

## Synopsis

```bash
tg-invoke-chunk DOCUMENT_ID [options]
```

## Description

Sends a librarian document ID to the chunker service, which splits the document into chunks and stores each chunk as a new librarian document. Returns the chunk references with index, document ID, character offset, and character length.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `DOCUMENT_ID` (positional) | Librarian document ID to chunk |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-z, --chunk-size SIZE` | `0` (service default) | Chunk size in tokens |
| `-v, --chunk-overlap OVERLAP` | `0` (service default) | Overlap between chunks in tokens |

## Examples

```bash
# Chunk a document with service defaults
tg-invoke-chunk doc-abc123

# Chunk with custom size and overlap
tg-invoke-chunk -z 512 -v 64 doc-abc123
```

## Output

```
Created 5 chunk(s):
  chunk 0: doc-abc123-c0 (offset=0, length=1842)
  chunk 1: doc-abc123-c1 (offset=1780, length=1856)
  chunk 2: doc-abc123-c2 (offset=3574, length=1801)
  chunk 3: doc-abc123-c3 (offset=5312, length=1823)
  chunk 4: doc-abc123-c4 (offset=7073, length=946)
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-document-decode`](tg-invoke-document-decode) - Decode a document before chunking
- [`tg-invoke-extraction`](tg-invoke-extraction) - Extract knowledge from text
- [`tg-invoke-action`](tg-invoke-action) - Invoke the chunking action handler
- [`tg-get-document-content`](tg-get-document-content) - Retrieve chunk content by ID
