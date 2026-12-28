---
title: Graph versioning
nav_order: 12
parent: Quickstart
---

# Graph versioning

So far you've loaded data and queried it. But knowledge changes —
documents get updated, new information arrives, old facts become
obsolete. Graph versioning lets you track those changes, compare
snapshots, and ask questions about what changed.

## How versioning works

Each named graph has a **current version** — the live, editable
version that receives writes. When you bump the version, the current
state is permanently snapshotted: its triples and embeddings are
frozen and can no longer be changed. A new version opens as the
current version, ready for the next round of edits.

Previous versions remain queryable — you can point Graph RAG, diff,
and other read operations at any historical version.

## Load a first version

For this walkthrough, we'll load two snapshots of the same knowledge
and compare them. Start by loading your first dataset into a named
graph:

```sh
tg-sync-knowledge \
  -i urn:doc:snapshot-1 -g urn:graph:my-data \
  my-ontology.ttl data-v1.ttl
```

`tg-sync-knowledge` is a declarative sync — it computes the
difference between the current graph state and the input files, and
applies only the necessary additions and deletions. It also keeps
vector embeddings in step with the triples.

Check that triples loaded:

```sh
tg-show-graph -g urn:graph:my-data | wc -l
```

## Bump the version and load updated data

Freeze the current state as version 1, then load an updated dataset:

```sh
tg-bump-graph-version -g urn:graph:my-data
# default/urn:graph:my-data bumped to v2

tg-sync-knowledge \
  -i urn:doc:snapshot-2 -g urn:graph:my-data \
  my-ontology.ttl data-v2.ttl
```

Now version 1 holds the original data and version 2 holds the
update. You can still query version 1:

```sh
tg-show-graph -g urn:graph:my-data --version 1 | wc -l
```

## Compare versions

See the raw diff — which triples were added and removed:

```sh
tg-diff-graph --v1 1 --v2 2 -g urn:graph:my-data
```

## Version-aware Graph RAG

The same question asked against different versions returns different
answers, reflecting the state of the knowledge graph at each point in
time:

```sh
# Ask against version 1
tg-invoke-graph-rag -g urn:graph:my-data \
  -q "Summarise the current state" --version 1

# Ask against version 2
tg-invoke-graph-rag -g urn:graph:my-data \
  -q "Summarise the current state" --version 2
```

## Diff RAG — ask about the changes

Diff RAG uses the difference between two versions to drive a
natural-language synthesis of what changed:

```sh
tg-invoke-graph-diff-rag \
  --v1 1 --v2 2 -g urn:graph:my-data \
  -q "What are the key differences between the two versions?"
```

This is more useful than a raw triple diff — it produces a
human-readable summary of the changes, grounded in the actual graph
data.

## Label your versions

Numeric version numbers work, but labels are easier to remember:

```sh
tg-label-graph-version -g urn:graph:my-data -V 1 -n baseline
tg-label-graph-version -g urn:graph:my-data -V 2 -n updated

# Labels work anywhere a version number does
tg-invoke-graph-diff-rag \
  --v1 baseline --v2 updated -g urn:graph:my-data \
  -q "What changed?"
```

## Other versioning operations

- `tg-list-graph-versions` — show version history with timestamps and
  labels
- `tg-describe-graph-version` — add a description to a version
- `tg-revert-graph` — restore a graph to a previous version
  (non-destructive — creates a new version with the delta)
- `tg-purge-graph-history` — collapse old history to free storage
- `tg-list-named-graphs` — list all named graphs and their current
  versions

## Next

[Execution orchestration](execution) — turn natural-language
questions into multi-step plans that run automatically.
