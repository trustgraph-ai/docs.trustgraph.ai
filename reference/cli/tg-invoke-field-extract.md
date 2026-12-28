---
title: tg-invoke-field-extract
parent: CLI
review_date: 2027-12-02
---

# tg-invoke-field-extract

Extract fields from text using a span-extraction model.

## Synopsis

```bash
tg-invoke-field-extract -s STATE -F FIELDS [options]
```

## Description

Sends text and field instructions to the field-extraction service, which uses BIO span tagging via ONNX Runtime to extract verbatim text spans from the input. Each field has a natural language instruction describing what to extract, and the model identifies exact substrings that match — no LLM generation is involved, so extracted values are always faithful to the source text. Multiple fields are extracted in a single request.

## Options

### Required Arguments

| Option | Description |
|--------|-------------|
| `-s, --state STATE` | Input state as a JSON string or `@filename` (`@-` for stdin) |
| `-F, --fields FIELDS` | Fields specification as a JSON string or `@filename` — a map of field names to instruction strings |

### Optional Arguments

| Option | Default | Description |
|--------|---------|-------------|
| `-u, --url URL` | `$TRUSTGRAPH_URL` or `http://localhost:8888/` | API URL |
| `-t, --token TOKEN` | `$TRUSTGRAPH_TOKEN` | Authentication token |
| `-w, --workspace WORKSPACE` | `$TRUSTGRAPH_WORKSPACE` or `default` | Workspace identifier |
| `-f, --flow-id FLOW` | `default` | Flow ID |

## Examples

```bash
# Extract invoice fields from text
tg-invoke-field-extract \
  -s '"Invoice INV-2291 from Acme Corp to Globex, issued 3 March 2025. Total due: $1,240.50."' \
  -F '{"invoice_number": "The invoice number.", "companies": "Every company mentioned.", "total": "The total amount due.", "date": "The date issued."}'

# Load state and fields from files
tg-invoke-field-extract -s @document.json -F @fields.json
```

## Output

```
Model: tasksource/UltraBERT-150M-clairic-extraction

invoice_number:
  INV-2291

companies:
  Acme Corp
  Globex

total:
  $1,240.50

date:
  3 March 2025
```

Each field returns a list of extracted spans. Multiple spans appear when the text contains several matches (e.g. multiple company names).

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL
- `TRUSTGRAPH_TOKEN`: Default authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier

## Related Commands

- [`tg-invoke-decision-scoring`](tg-invoke-decision-scoring) - Structured decision scoring
- [`tg-invoke-cloze`](tg-invoke-cloze) - Cloze model classification
- [`tg-invoke-llm`](tg-invoke-llm) - Direct LLM text completion
