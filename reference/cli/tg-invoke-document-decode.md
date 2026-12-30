---
title: tg-invoke-document-decode
parent: CLI
review_date: 2027-06-23
---

# tg-invoke-document-decode

Decode a document via the docling service.

## Synopsis

```bash
tg-invoke-document-decode DOCUMENT_ID [options]
```

## Description

Sends a librarian document ID to the document decoder service (docling), which converts the document (PDF, DOCX, etc.) into structured sections. Each section is stored as a new librarian document and returned with its section type, page number, and document ID.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `DOCUMENT_ID` (positional) | Librarian document ID to decode |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |
| `-m, --mode MODE` | `page` | Decoding mode: `page` or `hybrid` |

## Examples

```bash
# Decode a document in page mode
tg-invoke-document-decode doc-abc123

# Decode in hybrid mode
tg-invoke-document-decode -m hybrid doc-abc123
```

## Output

```
Decoded 4 section(s):
  text (page 1): doc-abc123-s0
  table (page 2): doc-abc123-s1
  text (page 2): doc-abc123-s2
  text (page 3): doc-abc123-s3
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-chunk`](tg-invoke-chunk) - Chunk decoded sections
- [`tg-invoke-extraction`](tg-invoke-extraction) - Extract knowledge from decoded text
- [`tg-add-library-document`](tg-add-library-document) - Add a document to the library
- [`tg-get-document-content`](tg-get-document-content) - Retrieve section content by ID
