---
title: TrustGraph
nav_order: 1
parent: Releases
review_date: 2027-07-17
---

# Changelog

## v3.2 (2026-12-24)

### Major Features
- **Execution Orchestrator** (#1212, #1221, #1294, #1307, #1314):
  Full workflow execution engine for composing multi-step pipelines of
  actions (retrieval, extraction, synthesis, remote calls) into
  declarative plans:
  - Orchestrator service receives a plan (or invokes the planner to
    generate one), dispatches steps to action workers, streams
    intermediate artifacts between steps, and collects final outputs
  - Action worker with 13+ built-in handlers: document-decode,
    chunking, extraction, text-completion, prompt, image-to-text,
    retrieval (graph-rag, doc-rag, embeddings, SPARQL, triples,
    concepts), query-formulation, query-spec-join,
    query-spec-summarise, MCP tool, and remote action
  - Typed artifact ports (DocumentArtifact, SubgraphArtifact,
    QuerySpecArtifact, GeoJsonArtifact, ExtractionArtifact, etc.)
    with JSON-LD serialisation for inter-step data exchange
  - Streaming execution pipeline — action handlers stream chunked
    output through artifact transforms as work progresses
  - Parameterised plans with `input:` bindings for reusable workflows,
    explicit plan inputs/outputs, and `plan-execute` execution mode
  - Planner service generates step graphs from natural language goals
    using capability metadata and typed port contracts
  - Gateway dispatch, REST API, WebSocket client, Python SDK, and
    dedicated CLIs: `tg-invoke-orchestrator`, `tg-invoke-action`,
    `tg-invoke-planner`, `tg-invoke-query-formulation`,
    `tg-invoke-chunk`, `tg-invoke-extraction`,
    `tg-invoke-document-decode`, `tg-show-actions`
- **Execution Policy Engine** (#1296, #1396, #1411–#1416): SHACL-based
  policy enforcement at orchestrator checkpoints:
  - Policy rules authored in Turtle with the `tg-exec-pol:` ontology,
    evaluated by constructing an RDF graph of execution context
    (plan, step, artifacts, user identity) and running SHACL validation
  - Step-egress checkpoint (phase 1: ALLOW/DENY), artifact-egress
    checkpoint (phase 2: ALLOW/DENY/FILTER), and step-ingress
    checkpoint with inline policy and literal parameter enrichment
  - FILTER verdict with redaction directives — policy can mask,
    truncate, or remove fields from artifacts before they reach
    downstream steps
  - Disclosure model: policy decisions generate explain triples for
    full audit trail of what was allowed, denied, or redacted
  - Per-workspace node-determination cache isolation
  - CRUD CLIs: `tg-list-policy-rules`, `tg-get-policy-rule`,
    `tg-put-policy-rule`, `tg-delete-policy-rule`; test CLI:
    `tg-invoke-policy`
- **Graph Versioning** (#1241, #1245, #1248, #1256, #1268, #1272):
  Append-only version history for the knowledge graph with diff-based
  sync and version-aware retrieval:
  - Each graph mutation creates a version record with timestamp,
    description, and semantic label
  - `tg-sync-triples` diff-load utility: compares a local Turtle/NQuads
    file against the current graph state and applies only the
    additions and deletions, creating a new version
  - `tg-sync-knowledge` with predicate-filtered entity contexts
  - Graph-diff RAG service: explains what changed between two graph
    versions using natural language
  - Graph RAG pipeline gains version awareness — queries can target
    a specific graph version
  - `GRAPH <iri>` SPARQL clause filters by named graph
  - Purge handler for version history cleanup
  - CLIs: `tg-bump-graph-version`, `tg-list-graph-versions`,
    `tg-describe-graph-version`, `tg-label-graph-version`,
    `tg-revert-graph`, `tg-diff-graph`, `tg-purge-graph-history`,
    `tg-list-named-graphs`, `tg-delete-triples`, `tg-write-triples`,
    `tg-sync-triples`, `tg-sync-knowledge`
- **Execution Explainability** (#1219, #1321, #1330, #1331, #1339,
  #1340, #1432): Three-tier explainability framework for the execution
  layer:
  - Plan-level explain: orchestrator emits plan structure and step
    progress as explain artifacts
  - Action-level explain: framework-level explain port injection in
    action workers — every handler automatically produces explain
    output describing its inputs, outputs, and decisions
  - Detail-level explain (Tier 3): full action detail protocol with
    signal discriminator, agent latency/token/error data exposure,
    and CLI stream buffering
  - Unified explain port as `ExplainArtifact` across all tiers
- **Verification Service** (#1419): Wired into the orchestrator to
  validate action outputs against expected schemas and constraints
  before passing artifacts downstream
- **Multi-Hop RAG** (#1267, #1367): Iterative multi-hop retrieval
  orchestration that follows entity relationships across multiple
  graph traversals to answer complex questions requiring reasoning
  over chains of facts, with reflection-based iteration control
- **Composable GraphRAG** (#1209, #1211): Decomposed the monolithic
  GraphRAG service into composable sub-services — concept extraction,
  knowledge retrieval (with graph traversal), and synthesis — enabling
  mix-and-match retrieval pipelines and independent scaling.
  New CLIs: `tg-invoke-concept-extraction`,
  `tg-invoke-knowledge-retrieval`
- **Reflection Prompt Handling** (#1342): Validation and handling for
  reflection prompts, enabling iterative self-correction in multi-hop
  and agent workflows

### Security Fixes
- **SSRF mitigation** in web remote-action fetch operation (#1439,
  #1441)
- **Capability-gated triples service**: read/write operations now
  require matching capability (#1298)
- **Capability-gated passthrough services**: each `thru/` service
  requires its own per-service capability (#1282)
- **Document-stream workspace authorisation**: document-stream
  requests are now authorised against the target workspace (#1280)
- **User-context stripping on all gateway routes**: caller-supplied
  user-context is stripped on every gateway route, not just a
  subset (#1278)

### Bug Fixes

**SPARQL engine** (batched): Extensive fixes to the SPARQL algebra
evaluator:
- Propagate outer solution bindings into `EXISTS` / `NOT EXISTS`
  patterns; clear EXISTS cache per solution (#1365, #1391)
- Handle `AskQuery` properly instead of returning `True`
  unconditionally (#1388)
- Enforce per-solution disjointness in `MINUS`; unbound compatibility
  in joins (#1403)
- Correct aggregates without `GROUP BY` and default `GROUP_CONCAT`
  separator (#1305)
- Honour `DISTINCT` in `SUM`, `AVG`, and `GROUP_CONCAT`; skip
  unbound rows in `SAMPLE` (#1424)
- Numeric ordering in `MIN`/`MAX`; ignore unbound values in
  `COUNT(?var)` (#1402)
- Enforce variable consistency for repeated variables in BGP triple
  patterns (#1377)
- Fix `LANGMATCHES` subtag boundary, `SUBSTR` negative length, and
  `langString DATATYPE` (#1404)
- Expand `REPLACE` group references with SPARQL rules (#1250, #1251)
- Emit valid `xsd:dateTime` offset with colon in `NOW()` (#1454)
- Keep datatype of numbers computed in SPARQL expressions; read
  exponent doubles as numbers (#1447, #1448)
- Do not drop rows silently at the query limit (#1460)
- `GRAPH ?var` enumerates named graphs and binds variable (#1246)

**Chunking** (batched): Multiple chunking pipeline fixes:
- Track recursive chunk offsets and add chunker invariant tests (#1443)
- Handle special token literals, empty multibyte slices, and invalid
  bounds in token chunker (#1436)
- Trim carried-over overlap so recursive chunks stay within
  `chunk_size` (#1395)
- Keep token chunks on character boundaries and report `char_offset`
  (#1378)
- Compute exact document `char_offset` in recursive chunker (#1336,
  #1359)

**Execution layer** (batched):
- Key orchestrator merge buffers by from-port so `apply_input_transform`
  finds virtual port values (#1383)
- Merge all streamed tabular chunks in `LlmSynthesisHandler` (#1352)
- Reject unknown tabular-redact methods (#1348)
- Finalize all seen output ports in orchestrator step completion (#1392)
- Serialize plan outputs and fix delivery tracking (#1429)
- Register fan-out correlation before emitting subagent requests in
  `SupervisorPattern` (#1421)
- Canonical artifact dicts for policy evaluation (#1450)
- Support raw text input in `ChunkerClient.chunk_stream` (#1394)
- Serialize `UserContext` to JSON string in `RemoteActionHandler` (#1380)
- Isolate `NodeDeterminationCache` per workspace in triples-policy
  service (#1422)

**Agent**:
- Preserve line breaks and indentation in ReAct Final Answer (#1465)
- Return `__parse_error__` Action on streaming ReAct parse errors (#1364)
- Ignore braces inside JSON strings when finding the end of a ReAct
  Final Answer (#1228)
- Keep the space between words when a streamed thought is split (#1254)

**Gateway & API**:
- Prevent mux worker head-of-line blocking and `UnboundLocalError`
  (#1312)
- Surface connection-closed errors instead of hanging (#1276, #1347)
- Notify pending waiters on clean WebSocket close (#1358)
- Scope `CoreExport`/`CoreImport` queues by workspace (#1382)
- Encode triples_query terms as wire Term dicts in `AsyncSocketClient`
  and `AsyncFlow` (#1406, #1409)
- Keep `metadata.root` through rows import (#1349); keep `chunk_id`
  and root through embeddings import/export (#1333)
- Register `text-load` and `document-load` in flow service registry
  (#1369)
- Fix `serialize_processing_metadata` document_id check (#1387)
- Encode agent errors with `type`, not the missing `code` (#1239)
- Send metadata envelope in `AsyncBulkClient.import_triples` and
  `import_entity_contexts` (#1401)
- Extract vector from list returned by `FlowInstance.embeddings` in
  REST query helpers (#1355)
- Raise queued exceptions in `ActionSession.receive` and
  `RemoteActionSession.receive` (#1353)
- Handle queue waiters in `RequestResponseClient.close` and response
  loop errors (#1345)

**Storage & query**:
- Prevent cross-workspace and collection name collisions in Milvus
  (#1384)
- Do not delete vectors of other collections sharing a name prefix
  (#1236)
- Scope Cassandra rows partition cache by workspace (#1357)
- Clean up `graph_versions` and `graph_version_log` in
  `delete_collection` (#1385)
- Stop inverting Milvus COSINE similarity scores (#1374)
- Require decimal dimension suffix in Qdrant row-embeddings
  `find_collection` and deletion (#1354, #1370)
- Give each workspace/collection its own FTS5 keyword-index table
  (#1334)
- Apply limit after `order_by` sorting in rows-query instead of
  truncating first (#1390)
- Fix `not_in` filter operator parsing in Cassandra `_matches_filters`
  (#1372)

**Retrieval**:
- Register config handler with `self.config_key` in `nlp_query` and
  `structured_diag` (#1381)
- NL-SPARQL: send error response on exception in `on_message` (#1356)
- Compare `Term` types against schema constants in graph-diff-rag
  (#1324)
- Set `message_type=chunk` on non-streaming `DocumentRagResponse` and
  `end_of_session=True` on errors (#1373)

**CLI**:
- Make bulk loads finish: bounded retries, resume, and no keepalive
  drops (#1316)
- Stream Turtle files in `tg-load-turtle` instead of parsing them
  whole (#1302)
- Honour `has_header: false` in `tg-load-structured-data` CSV parsing
  (#1327)
- Fix `tg-save-doc-embeds` payload keys and synchronous main
  entrypoint (#1386)
- Fix `load_doc_embeds` payload keys and `--collection` override
  (#1368)
- Decode UCHAR escapes in N-Triples IRIs (#1260)
- Read `datatype` and `language` from wire keys `dt` and `ln` when
  exporting triples (#1262)
- Decode string escapes and keep non-http IRIs in `tg-write-triples`
  (#1244)
- Preserve `Uri` and `Literal` term types in `import_workspace`
  library metadata (#1393)
- Update `tg-verify-system-status` to use `tg_processor_info` metric
  name (#1435)
- Update metrics naming and replace `tg-show-flow-state` with
  `tg-show-consumer-state` (#1433)

**LLM providers**:
- Apply `response_format` and schema in Bedrock Anthropic requests
  (#1375)
- Apply response schema in Claude and VertexAI streaming requests
  (#1332, #1326)
- Apply response schema in Azure OpenAI and TGI streaming requests
  (#1328)
- Apply response schema in Cohere requests (#1344)
- Default to `claude-sonnet-4-6` and reuse `default_model` in CLI
  (#1452)
- Default vLLM to an instruction-tuned model; call the chat endpoint
  (#1398, #1431)
- Guard against `None` token counts during Google AI Studio streaming
  (#1407)
- Handle empty text response in non-streaming `PromptClient.prompt`
  (#1408)
- Support json and jsonl templates when `streaming=True` (#1376)

**Other**:
- Use deterministic UUIDv5 point IDs for Qdrant graph and document
  embeddings (#1453)
- Key row-embeddings deduplication by `(index_name, text)` (#1366)
- Scope `LibraryTableStore.list_children` by workspace (#1363)
- Scope pattern deletion to `named_graph` when `g` is unset (#1362)
- Yield final empty chunk when streaming a 0-byte document (#1361)
- Parse nested triple JSON string and handle BLANK terms in
  `deserialize_term` (#1405)
- Fall back to default URI in `TripleConverter` when element URI is
  empty (#1350)
- Preserve `enabled` and `must_change_password` on partial
  user/workspace updates (#1389)
- Recreate `BytesIO` stream on each S3 `put_object` retry (#1423)
- Read `Identity.default_workspace` instead of nonexistent
  `Identity.workspace` (#1425)
- Validate `%PDF-` header before decoding PDF blobs (#1225)
- Handle fetch_blob errors gracefully and clean up Mistral temp
  files (#1313)
- Replace bare `except` clauses with specific exceptions (#1311)
- Validate JSONL items and required fields in `kg-extract-agent`
  (#1371)
- Embed batch of texts instead of list of lists in HF embeddings
  (#1323)
- Support semantic labels in diff v1/v2 arguments (#1273)
- Apply `controlled-by` before type defaults (#1240)
- Preserve literal language in `to_value` for language filtering
  (#1346)
- Follow agent traces through `PatternDecision` in explainability
  (#1231)
- Make `ActionResponse.is_final` session-level, not per-port (#1343)

### Improvements
- **Performance: event-driven SenderPool**: replace polling sleeps
  with event-driven wakeup in `SenderPool`, reducing idle CPU and
  latency (#1430)
- **Performance: concurrent librarian reads**: allow concurrent
  `stream-document` reads on RabbitMQ; avoid redundant S3 HEAD in
  `stream_document` (#1445, #1455)
- **Performance: bounded document-RAG chunk fetches**: limit concurrent
  chunk fetches in `Query.get_docs` (#1446)
- **OpenDesign Router provider**: new text-completion provider for the
  OpenDesign Router API (#1418)
- **AssetFeed embeddings and reranker processors**: new processors for
  AssetFeed-based embedding and reranking pipelines (#1287)
- **Ontology catalog integration**: `tg-put-ontology` can load
  ontologies directly from the ohi.dev catalog (#1230)
- **`is_null` / `is_not_null` filter operators** for structured data
  queries (#1252)
- **Ontology-scoped extraction**: extraction pipeline gains
  `ontology_ids` parameter to select which ontologies provide context
  (#1320)
- **Source grounding evaluation harness**: reproducible GraphRAG source
  coverage evaluation tool under `dev-tools/` (#1213)
- **Container layer reordering**: heavy downloads precede wheel
  installs for faster rebuilds (#1223)

### Breaking Changes
- **Major version bump to 3.x**: inter-package dependency bounds
  updated from `2.x` to `3.x`; existing `2.x` deployments must
  upgrade all packages together (#1210, #1259, #1300)
- **Removed Pinecone, Neo4j, Memgraph, and FalkorDB stores** (#1283):
  storage backends consolidated to Cassandra, Qdrant, and Milvus.
  All corresponding query services, storage writers, and tests removed
- **Removed legacy `KnowledgeGraph` class and `GRAPH_WILDCARD`
  sentinel** (#1247); sync KG code removed, entity resolver
  simplified, `async_` prefix dropped (#1288)
- **Triples query response key renamed** from `response` to `triples`
  (#1285) — SDK and CLI consumers must update
- **`tg-show-flow-state` renamed** to `tg-show-consumer-state` (#1433)
  with updated metrics naming
- **Execution plan `params` renamed to `inputs`** with plan reasoning
  field (#1457, #1470)
- **Execution mode `auto` renamed to `plan-execute`** (#1310)

### Infrastructure & Technical
- Execution ontologies: `tg-exec.ttl` (537 lines) and
  `tg-exec-pol.ttl` (384 lines) define the execution and policy
  vocabularies in OWL/SHACL
- Extensive tech specs added: execution core, execution streaming,
  execution policy/verification, graph versioning, graph-diff RAG,
  graph-diff load, query-spec artifact, distributed explainability,
  execution explainability
- PEP 440 version translation for PyPI packages (#1216); pre-release
  version support in inter-package dependencies (#1217)
- Execution config CRUD CLIs for schemas, capabilities, and remote
  actions: `tg-{list,get,put,delete}-schema`,
  `tg-{list,get,put,delete}-capability`,
  `tg-{list,get,put,delete}-remote-action`
- `ohi-sdk` added as a CLI dependency for ontology catalog integration

## v2.11 (2026-12-02)

### Major Features
- **Ontology Service** (#1204): Dedicated service for ontology
  lifecycle management, replacing the per-extractor inline ontology
  loading and embedding:
  - Parses JSON-LD ontologies via rdflib, extracting OWL classes,
    object properties, and datatype properties with labels, comments,
    domain/range, subclass hierarchy, inverse properties, and
    functional property markers
  - Embeds all ontology elements into an in-memory vector store with
    automatic embedding dimension detection from the active flow
  - Subset selection via vector similarity search with configurable
    `top-k` and `similarity-threshold`, plus dependency resolution
    that pulls in parent classes, domain/range classes, inverse
    properties, and related properties for selected classes
  - Bypass mode returns the full ontology when total elements fall
    below a configurable threshold
  - Per-workspace state with async readiness events — consumers block
    until ontology embedding completes
  - Ontology extraction refactored to delegate subset selection to the
    ontology service over pub/sub instead of managing its own loaders,
    embedders, and vector stores per flow
  - New CLI tools: `tg-put-ontology` (loads Turtle, RDF/XML,
    N-Triples, or JSON-LD with auto-conversion), `tg-get-ontology`
    (retrieves with format conversion), `tg-delete-ontology`,
    `tg-list-ontologies`, `tg-invoke-ontology-subset`
  - Gateway dispatch, REST API, WebSocket client, and Python SDK
    methods (`ontology_subset`, `ontology_list`)
- **NL-to-SPARQL Translation** (#1204): New `nl-sparql` service that
  translates natural language questions to SPARQL queries with
  ontology-aware entity resolution:
  - Retrieves relevant ontology subset for schema context
  - LLM-based entity mention extraction with type hints from the
    ontology class hierarchy
  - Entity resolution via typed graph embeddings — mentions are
    embedded and matched against the knowledge graph with optional
    `rdf_type` filtering to constrain matches to the expected class
  - LLM SPARQL generation with full ontology context (classes, object
    properties, datatype properties, namespace) and resolved entity
    URIs
  - Returns generated SPARQL and resolved entity mappings with
    confidence scores
  - New `tg-invoke-nl-sparql` CLI command with `--json` output
  - Gateway dispatch, REST API, WebSocket client, and Python SDK
    method (`nl_to_sparql`)
- **SPARQL NL Query Orchestration** (#1204): New `sparql-nl-query`
  service that chains NL-to-SPARQL translation with SPARQL execution
  for end-to-end natural language querying:
  - Translates the question via the `nl-sparql` service, then executes
    the generated SPARQL via the existing SPARQL query service
  - Returns the generated SPARQL, resolved entities, query type,
    variable bindings, and ASK results in a single response
  - Error propagation preserves partial results — if SPARQL execution
    fails, the generated query and resolved entities are still returned
  - New `tg-invoke-sparql-nl-query` CLI command with tabular and
    `--json` output
  - Gateway dispatch, REST API, WebSocket client, and Python SDK
    method (`sparql_nl_query`)
- **Field Extraction with Span Models** (#1182): New `trustgraph-span`
  package for fast, verbatim field extraction using BIO span tagging
  via ONNX Runtime, without requiring an LLM:
  - Loads a quantized span-extraction model (default:
    `tasksource/UltraBERT-150M-clairic-extraction`) from HuggingFace
    Hub at startup
  - Instruction-based extraction: each field has a natural language
    instruction describing what to extract; all fields are batched
    into a single ONNX forward pass
  - BIO (Begin/Inside/Outside) tagging identifies exact text spans —
    extracted values are verbatim substrings of the input, eliminating
    hallucination
  - Supports multiple spans per field (e.g. extracting all company
    names from a document)
  - Configurable model repository and max token sequence length via
    flow parameters
  - New `tg-invoke-field-extract` CLI command accepting JSON state
    and field specifications
  - Gateway dispatch, REST API, WebSocket client, and Python SDK
    method (`field_extraction`)

### Security
- **User Context Stripping** (#1279): The gateway WebSocket mux now
  strips any caller-supplied `user-context` from request payloads
  before setting it from the signed identity, preventing privilege
  escalation via forged roles or authorities
- **Document Stream Workspace Auth** (#1281): The document-stream
  endpoint now authorises against the resolved workspace via the
  operation registry, with proper audit annotation, instead of reading
  the workspace from the raw query string

### Bug Fixes
- **ReAct Args JSON Parsing** (#1203): Braces inside JSON string
  values (e.g. `{"query": "find {x}"}`) no longer break the Args
  parser in both the batch and streaming ReAct parsers; a new
  `scan_braces` function tracks brace depth while respecting string
  boundaries and escape sequences
- **Config Queue Overrides** (#1199): Config request and response
  queue overrides are now properly wired through `AsyncProcessor`,
  gateway config receiver, flow service, and bootstrapper — previously
  the overrides were defined in the config service but ignored
  everywhere else, causing misrouted requests in custom deployments
- **Kafka Backend Fixes** (#1201): Multiple fixes to the async Kafka
  backend: topic creation before producer/consumer start, consumer
  partition assignment polling, per-message offset acknowledgement
  (was committing the entire consumer position), negative acknowledge
  via partition seek, notify consumer offset reset respecting
  `initial_position`, increased session/heartbeat timeouts, and
  robust topic existence checking
- **Serialization Union Types** (#1206): `dict_to_dataclass` now
  correctly handles `list[T | None]` union item types by unwrapping
  the `Optional` before attempting dataclass conversion
- **Claude Temperature** (#1192): Removed temperature parameter from
  Claude API calls to avoid API errors
- **Duplicate Function** (#1198): Removed duplicate `_LANGTAG` regex
  and `valid_language_tag` function in the N-Quads CLI module

### Improvements
- **Decision Scoring Parameter** (#1182): Decision scoring service
  model parameter renamed from `--model-repo` to `--model` with
  `ParameterSpec` registration, aligning with the field extraction
  service convention

### Breaking Changes
- **Ontology extraction refactored**: The ontology extractor no longer
  manages its own ontology loaders, embedders, or vector stores per
  flow — it delegates to the new ontology service. Deployments must
  wire the `ontology` service
- **Decision scoring CLI**: `--model-repo` renamed to `--model`
- **Legacy ontology query code removed**: The
  `trustgraph.query.ontology` package (~5,500 lines) has been removed,
  including `query_service`, `sparql_generator`, `cypher_generator`,
  `answer_generator`, `backend_router`, `cache`, `error_handling`,
  `monitoring`, `multi_language`, `ontology_matcher`,
  `query_explanation`, `query_optimizer`, and `question_analyzer`

### Infrastructure / Technical
- **Python 3.14** (#1190): Base container images upgraded from Fedora
  42 / Python 3.13 to Fedora 45 / Python 3.14; pulsar-client bumped
  from 3.11.0 to 3.13.0
- **IAM Capabilities**: Reader role gains `field-extraction`,
  `ontology`, `nl-sparql`, and `sparql-nl-query:read` capabilities
- **Testing** (#1205): Unit tests for ontology service (data classes,
  dependency resolution, element text generation, handlers, parser,
  subset selection), NL-to-SPARQL translation, SPARQL NL query
  orchestration, ReAct args brace parsing, async processor config
  queue wiring, document stream workspace auth, and user context
  stripping
- **Tech Specs**: New specifications for the field extraction service
  and ontology service
- **README** (#1138, #1139, #1140, #1146, #1148, #1168, #1169, #1170,
  #1175): Revised branding to "Semantic Agent Governance Platform",
  added ontology section, updated TypeScript libraries table, added
  Docker Pulls badge, removed video embed

---

## v2.10 (2026-10-25)

### Major Features
- **SHACL-AF Policy-Based Query Filtering** (#1141, #1144, #1147,
  #1149, #1151): Fine-grained access control on graph queries using
  SHACL-AF policies stored in `urn:graph:policy`:
  - `PolicyFilter` loads SHACL-AF `NodeShape` policies with
    `sh:prefixes` namespace resolution, hydrates candidate nodes, and
    runs each policy's SPARQL SELECT target in precedence order
  - Tri-state determination model: Allowed, Filtered, or Violation
  - `sh:SPARQLRule` CONSTRUCT execution parses `sh:ValidationResult`
    for severity, message, and `tg-pol:blocks` — determination is now
    a generic IRI with a blocks boolean rather than hard-coded strings
  - Enforcement mode: policies present in `urn:graph:policy` require
    `user_context`; no policies = open mode
  - `triples-query-policy` service wraps any triples query backend
    with per-node policy evaluation, streaming triples through the
    filter instead of batch processing
  - Structured `policy.evaluation` audit events with `request_id`
    correlation, published to `notify:tg:policy-events`
  - Admin-minted user context tokens via `tg-mint-token` CLI for
    testing and service-to-service auth
  - User context threaded through REST API, gateway translators,
    `TriplesClient`, SPARQL service, and GraphRAG
  - LRU+TTL query cache (30s, 256 entries) and compiled SPARQL cache
    (64 entries) for policy evaluation performance
  - Includes AeroSentinel and Bletchley Park test datasets with policy
    rules and multi-persona verification
- **Guided Graph Traversal** (#1150): Optional parameters to steer
  GraphRAG traversal with fine-grained control:
  - Grounding seeds bypass LLM concept extraction; graph seeds bypass
    grounding and entity lookup entirely
  - Language filtering restricts traversal to edges with matching
    language tags
  - Per-hop traversal instructions: type, relationship, and named graph
    restrictions applied before reranking so the cross-encoder only
    scores eligible edges
  - Full stack: schema (`TraversalStep` dataclass), translator, core
    logic, processor, Python API, socket client, and CLI
    (`--grounding-seeds`, `--graph-seeds`, `--languages`,
    `--traversal-instructions`)
- **Cloze Model Classification** (#1171, #1173, #1174): New service
  that auto-trains a masked language model (DistilBERT) from labeled
  examples stored in config and serves single-label classification with
  confidence scores:
  - Supports multiple independent model instances per workspace,
    stratified train/test splitting, and configurable minimum accuracy
    thresholds
  - New `trustgraph-cloze` package with FlowProcessor-based service
  - Gateway dispatch, REST API, WebSocket client, and CLI tools
    (`tg-invoke-cloze`, `tg-list-cloze-models`)
- **Decision Scoring with Laya** (#1172, #1174, #1179, #1180): Fast,
  structured decision-making service (~35ms per call) with three output
  types evaluated in a single request:
  - Choice: select from a list of options with per-option probabilities
  - Score: probability distribution over ordered levels (e.g.
    low/medium/high/critical)
  - Noul: binary yes/no confidence score
  - Auto-routes by input language (English/multilingual)
  - New `trustgraph-laya` package, initially backed by PyTorch, then
    migrated to ONNX Runtime inference against
    `onnx-community/laya-multilingual-ONNX`, dropping ~2GB of
    dependencies
  - Gateway dispatch, REST API, WebSocket client, and CLI tool
    (`tg-invoke-decision-scoring`)
- **Embedding Search Attributes** (#1136): Optional metadata attributes
  (rdf_type, generic key-value pairs) stored alongside graph, document,
  and row embeddings in Qdrant, enabling payload-based filtering
  alongside vector similarity search:
  - Primary use case: filter graph embedding queries by RDF type to
    return entities of a specific kind
  - Row embeddings refactored to use payload-based schema filtering
    instead of per-schema Qdrant collections
  - Full stack: schemas, ontology extraction, embeddings processors,
    Qdrant read/write, query services, REST API, Python clients, CLI,
    and wire translators
- **List Models** (#1160): Query available models from any
  text-completion backend with normalised metadata:
  - Multiplexed onto the text-completion request/response channel via
    an `operation` field (defaults to `"completion"` for backward
    compatibility)
  - Returns `ModelInfo` with id, name, context limits, modalities,
    pricing, and local runtime metadata
  - Implemented across all 12 LLM backends
  - New `tg-list-models` CLI command with table and `--json` output

### Performance
- **SPARQL BGP Query Cache** (#1178): Per-BGP query cache eliminates
  redundant triple-store round trips when multiple intermediate
  solutions resolve to the same (s, p, o) query — ~70% reduction in
  triple-store calls for typical join patterns
- **Policy Filter Caching and Parallelism** (#1162): Node determination
  cache, parallel policy evaluation, and parallel hydration for the
  SHACL-AF policy filter
- **ONNX Runtime for Decision Scoring** (#1180): Replaced torch-based
  Laya inference with direct ONNX Runtime, reducing container
  dependencies by ~2GB and enabling the service to run in the standard
  flow container

### Improvements
- **Schema Refactoring** (#1135): Flattened `schema/services/` and
  `schema/knowledge/` directories into domain-based modules
  (`llm.py`, `embeddings.py`, `triples.py`, `structured.py`, etc.)
  for easier navigation
- **Literal Datatype/Language Simplification** (#1143): `datatype` and
  `language` fields moved directly onto the `Literal` type, removing
  `o_datatype` and `o_language` from `Triple`
- **Named Graph Loading** (#1142): `tg-load-knowledge` gains `--graph`
  flag for loading triples into a specific named graph
- **TriG Format Support** (#1153): `tg-load-knowledge` now accepts
  TriG files, preserving named graph structure on import
- **Container Restructuring** (#1179): Renamed `trustgraph-hf` to
  `trustgraph-torch` to reflect its role as the torch-dependent
  services container; `trustgraph-laya` extracted as a separate
  package
- **Resilient Loki Handler** (#1176): Replaced `python-logging-loki`
  with a custom Loki log handler featuring graceful degradation —
  logs are emitted to stderr when Loki is unavailable, with periodic
  recovery attempts and no message loss on transient failures

### Bug Fixes
- **RDF Type in Knowledge Loading** (#1177): `tg-load-knowledge` now
  extracts `rdf:type` triples and passes them through the entity
  context pipeline for type-aware embeddings
- **Claude Temperature** (#1165, #1166): Fixed temperature parameter
  handling for Claude — use `messages.create(stream=True)` for
  streaming and pass temperature via `extra_body` for Anthropic SDK
  v1.x compatibility
- **VertexAI/Google AI Studio Model Listing** (#1164): Fixed async
  model listing and metadata derivation for VertexAI and Google AI
  Studio backends
- **GraphRAG Label Fallback** (#1159): Fixed label resolution to fall
  back gracefully when `rdfs:label` is missing; removed IRI heuristic
  name extraction; added named graph parameter support
- **Policy Filter Hardening** (#1156, #1157, #1158, #1161): Fixed
  error propagation and cache reuse in the policy response translator;
  handled `URIRef` graph context from rdflib `Dataset.quads()`; fixed
  streaming vs batch processing; hardened SPARQL evaluation and caching
- **Ontology Types and Properties** (#1155): Added `rdfs:label` and
  `rdfs:comment` to ontology type and property extraction
- **User Context Propagation** (#1154): Fixed `user_context`
  propagation from the SPARQL service to triples queries
- **IAM Mint-Token Routing** (#1152): Fixed routing of `mint-token`
  through `/api/v1/iam`; resolved user lookup by username/self; fixed
  WebSocket `user_context` key
- **Ontology Definition Parsing** (#1128): Fixed `eval()` usage in
  ontology definition parsing

### Breaking Changes
- **Schema directory restructure**: `schema/services/` and
  `schema/knowledge/` flattened into domain modules — imports from the
  old paths will break
- **Literal fields**: `o_datatype` and `o_language` removed from
  `Triple`; use `Literal.datatype` and `Literal.language` instead
- **Container rename**: `trustgraph-hf` container and package renamed
  to `trustgraph-torch`; update any container references or
  docker-compose configurations

### Infrastructure / Technical
- **Testing** (#1145): Mock signatures updated for `user_context`
  parameter across test suite
- **Cleanup** (#1134): Removed stale test scripts, legacy docs, and
  root directory clutter
- **Tech Specs**: New specifications for policy filtering, embedding
  search attributes, guided graph traversal, user context, model
  listing, cloze model service, and decision scoring service

---

## v2.9 (2026-09-16)

### Major Features
- **Langchain Removal** (#1122, #1123): Removed the `langchain`
  dependency from `trustgraph-flow` and `trustgraph-embeddings-hf`,
  replacing thin wrappers with direct library usage:
  - Token chunker uses `tiktoken` encode/decode directly instead of
    `langchain.TokenTextSplitter`
  - Recursive chunker reimplemented natively with the same separator
    hierarchy (`\n\n`, `\n`, ` `, `""`)
  - PDF decoder uses `pypdf.PdfReader` instead of
    `langchain_community.PyPDFLoader`
  - HuggingFace embeddings use `sentence_transformers.SentenceTransformer`
    instead of `langchain_huggingface.HuggingFaceEmbeddings`
  - Removes ~15 transitive dependencies from flow and HF container images
- **Named Graph Support for Bulk API** (#1125, #1127): Bulk triple
  import and export now carry the optional `g` (named graph) field,
  enabling catalog graph loading via WebSocket:
  - `Triple` dataclass gains `g: str = ""` field
  - Sync and async bulk clients propagate the graph URI
  - Graph URI sent as plain string (not Term dict) for Cassandra
    compatibility

### Improvements
- **Pre-loaded Default Models** (#1117): Flow and Docling container
  images now pre-load default models at build time, eliminating
  first-request download latency
- **Configurable Timeouts** (#1108): Prompt and librarian client
  timeouts are now configurable via environment variables
- **MCP Streamable HTTP** (#1105): MCP client updated to support
  streamable HTTP transport contracts

### Bug Fixes
- **SPARQL Bool/Int Evaluation** (#1126): `BIND` evaluation now checks
  `bool` before `int`/`float` in `isinstance`, preventing Python's
  `bool ⊂ int` subclass relationship from coercing booleans to integers
- **N-Quads Datatype/Language Preservation** (#1111): `parse_nquads`
  now preserves datatype URIs and language tags on literal objects
- **Language Tag Validation** (#1107): Language tags are validated
  before being emitted, preventing malformed RDF output
- **CLI Exception Handling** (#1115): Document embeddings tools now
  catch the correct exception types instead of silently swallowing errors
- **REST Triples Query** (#1096): REST triples query response aligned
  with the explainability response format
- **Bare Except in Token Costs** (#1097): Replaced bare `except:` in
  show token costs with specific exception type
- **Requires-Python Alignment** (#1110): `requires-python` constraint
  aligned with MCP SDK dependency minimum

### Breaking Changes
- **Langchain removed**: Any code importing langchain via trustgraph
  packages must migrate to the underlying libraries directly
  (`tiktoken`, `pypdf`, `sentence-transformers`)
- **`trustgraph-unstructured` dropped** (#1119): The
  `trustgraph-unstructured` package has been removed; use the Docling
  decoder (`trustgraph-docling`) instead

### Infrastructure / Technical
- **CI Workflow** (#1120, #1121): Container manifest creation now runs
  per-container instead of waiting for all builds; top-level permissions
  widened for reusable workflow inheritance
- **Gateway Request Keys** (#1109): Typed `aiohttp` request keys
  replace string-based dictionary access for audit annotations
- **Test Updates** (#1118, #1124): MCP transport compatibility test
  updated to remove SDK internal assertions; PDF decoder tests updated
  for `pypdf` migration
- **README Updates** (#1098, #1099, #1100, #1101): README revised for
  branding, clarity, RDF/OWL details, and video link

---

## v2.8 (2026-08-24)

### Major Features
- **Async Pub/Sub Infrastructure** (#1065, #1067, #1069, #1070, #1071):
  Complete migration from thread-per-consumer pub/sub to an async
  architecture, removing the scaling bottleneck that limited deployments
  to ~50 workspaces:
  - Thread-per-consumer model replaced with async receive/send pools
    using `pulsar.asyncio.Client`, eliminating thread exhaustion at
    scale (40+ workspaces × 4 flows = 480+ threads reduced to a
    configurable pool)
  - Async backends for all three fabrics: Pulsar, RabbitMQ
    (`aio-pika`), and Kafka (`aiokafka`)
  - API gateway and reverse gateway fully migrated to async
    infrastructure
  - ~7,600 lines of synchronous pub/sub code removed
- **Hybrid Retrieval for Document RAG** (#1030): BM25 keyword search
  combined with vector similarity using Reciprocal Rank Fusion (RRF):
  - Pluggable `KeywordIndexService` with SQLite FTS5 backend
  - Per-(workspace, collection) scoping
  - Text sanitisation for BM25 indexing
  - Graceful degradation when keyword path is unavailable
- **LLM-Native Structured Output** (#1037): JSON schema enforcement
  threaded from prompt definitions through the text-completion service
  to LLM backends' native structured output APIs:
  - Runtime schema compatibility checker with per-prompt eligibility
  - Supported across OpenAI (+ vLLM variant), Ollama, Claude, Mistral,
    Llamafile, LM Studio, Azure OpenAI, Azure serverless, TGI,
    VertexAI Gemini, Google AI Studio, and Bedrock
- **Image-to-Text Service** (#1038): Full-stack pluggable image
  description service:
  - Schema, base class, and OpenAI vision backend
  - Gateway dispatch with sync/async REST and WebSocket clients
  - `tg-describe-image` CLI tool
  - IAM capability integration
- **Docling Document Decoder** (#1054): Alternative document processing
  backend powered by IBM's Docling library:
  - New `trustgraph-docling` package supporting PDF, DOCX, XLSX, PPTX,
    HTML, Markdown, and CSV
  - Page mode (default) and hybrid chunking modes
  - Drop-in replacement for the `unstructured`-based decoder
- **Structured Audit Events** (#1027): Complete audit event pipeline
  for every gateway request and IAM decision:
  - `AuditEvent` dataclass with `AuditPublisher` utility
  - Request ID and client IP correlation across gateway and IAM events
  - Non-persistent pub/sub delivery with consumer-side storage and
    retention
- **Comprehensive Metrics Refactor** (#1075): Structured observability
  across infrastructure, service, and application layers:
  - `tg_` namespace prefix on all metrics
  - Infrastructure metrics: chunker, metering, LLM, image-to-text,
    tool services
  - Service metrics: `DownstreamMetrics` in `RequestResponseClient`,
    embeddings/reranker/query services, store writes across 10 backends
  - Application metrics: agent orchestration, gateway dispatcher,
    gateway auth, config receiver, knowledge extraction pipeline, IAM
    service
- **Gateway Passthrough** (#1079): Generic passthrough path for
  enterprise services not part of the core platform:
  - `PassthroughRequest`/`PassthroughResponse` schema with opaque JSON
    payload
  - Dynamic registry lookup and dispatcher integration
  - Enables enterprise extensions (e.g. attestation engine) without
    modifying core code
- **RDF Multilingual Support** (#1046): Full preservation of RDF
  literal language tags and XSD datatypes through ingestion and query:
  - `Triple` dataclass gains `o_datatype` and `o_language` fields
  - Wire format gains `"dt"` and `"ln"` keys for literal terms
  - Enables `FILTER(LANG())` SPARQL queries and correct multilingual
    dataset handling

### Improvements
- **Config Startup Performance** (#1058, #1062, #1063): Parallelised
  per-workspace config fetches with `asyncio.gather`, increased
  per-request timeout from 10s to 60s, and added `getkeys-all-ws`
  operation to avoid oversized responses exceeding Pulsar's max message
  size. Resolves 10+ minute startup times with 50+ workspaces
- **Structured Data Batching** (#1055): Row import batching (default 40
  rows) reducing embeddings service calls; schema `indexes` split into
  `query-indexes` (exact-match) and `vector-indexes` (semantic search);
  `row_id` added as clustering column to prevent overwrites
- **Reranker Text Truncation** (#1089): Long text labels (5000+ chars)
  truncated to configurable `max_reranker_text_length` (default 240
  chars) for scoring, preventing reranker timeouts while preserving
  full labels for selected edges
- **Configurable Chunk Fetch Timeout** (#1031): Chunk fetch timeout
  from librarian now configurable with processor accepting default and
  override values
- **Metrics Cardinality** (#1059, #1074): Removed workspace/flow labels
  from infrastructure histogram metrics to eliminate unbounded
  time-series growth; wired consumer/producer metrics into async pools
  with eager label initialisation
- **Non-ASCII Entity Names** (#1036): Unicode-aware `\w` patterns in
  ontology URI normalisation preserve CJK and other non-ASCII
  characters, preventing entity name collisions for non-English content
- **MCP SDK v2 Compatibility** (#1083): Updated for breaking changes
  from MCP v1 to v2: `FastMCP` → `MCPServer`, updated import paths,
  host/port moved to `run()`, streamable HTTP client rename
- **Default API Port** (#1078): Default API port changed from 8088 to
  8888
- **VertexAI Region Default** (#1090): VertexAI region defaults to
  `global` (from `us-central1`) for Gemini model compatibility;
  override via `VERTEXAI_REGION` environment variable or `--region`
  flag
- **Template Discovery** (#1092): Template discovery refactored from
  maintaining a separate `template-index` list to filtering config keys
  by `template.` prefix, eliminating redundant state
- **Workspace Name Sanitisation** (#1053): Workspace names sanitised
  for use as Cassandra keyspace identifiers

### Bug Fixes
- **Producer Reconnection** (#1057): Producer send loop reconnects
  after failure instead of setting to `None`, preventing
  `AttributeError` masking the original error
- **JWT Signing Key Retry** (#1032): `_verify_jwt()` lazily retries
  the signing key fetch on demand, enabling self-healing when IAM
  becomes available after gateway startup
- **Cassandra Collection Deletion** (#1077): Three delete paths
  migrated to `async_scan` for proper pagination, preventing truncated
  deletes on collections larger than `fetch_size` (5000)
- **Row Query Filtering** (#1056): Multi-field GraphQL queries now
  apply all filters post-index lookup and apply limit after filtering
- **Extraction Metrics** (#1076): Shared extraction metrics moved to
  `extract_metrics.py` to prevent `DuplicateTimeseries`; fixed
  `tg-dump-queues` message loss (`asyncio.wait_for` → `asyncio.wait`);
  added null guards in prompt manager and text-completion client
- **Passthrough Routing** (#1084): Strip `thru/` prefix for flow
  interface lookup; fix `TypeError` in `_make_impl_wrapper` for `None`
  impl; add `SparqlClientSpec` with `query()` convenience method
- **NLTK Import Blocker** (#1088): Pinned `nltk>=3.10.2` to avoid
  `inisec.py` meta-path import hook blocking stdlib imports
- **VertexAI Container Build** (#1081): Replaced unpinned
  `google-cloud-aiplatform` with `google-genai` in Containerfile
- **Docling Container Build** (#1093): Disabled `torch.compile` JIT
  via `TORCH_COMPILE_DISABLE=1` to remove C++ compiler dependency
- **Literal Object Indexing** (#1041): Cassandra `quads_by_entity`
  table now indexes literal objects (e.g. `rdfs:label` values),
  making `tg-query-graph -o <literal>` return results
- **Bare Excepts** (#1039): Replaced bare `except:` clauses with
  specific exception types in the API layer
- **System Health Check** (#1061): `tg-verify-system-status` uses
  UI URL for all checks, removing unused `--api-url` and
  `--pulsar-url` parameters

### Breaking Changes
- **Async pub/sub migration**: Entire synchronous pub/sub layer
  removed. `Publisher` → `backend.create_producer()`,
  `RequestResponse` base class removed, sync `add()` methods replaced
  with async `register()`. All custom processors must migrate to async
  infrastructure
- **API port**: Default port changed from 8088 to 8888. Existing
  configurations using the default will need updating
- **VertexAI region**: Default region changed from `us-central1` to
  `global`. Override with `VERTEXAI_REGION` if needed
- **Knowledge manager**: Librarian changed from single shared client
  to per-workspace clients. `KnowledgeResponse.ids` changed from
  `list[str]` to `Optional[list[str]]`
- **System health CLI**: `--api-url` and `--pulsar-url` parameters
  removed from `tg-verify-system-status`
- **RDF round-trip**: Existing ingested data with language tags or
  datatypes requires re-ingestion. Existing literal objects require
  re-ingestion to be queryable by object value

### Infrastructure / Technical
- **Tech Specs**: New specifications for async receive pool
  architecture, LLM structured output, and audit events
- **Testing** (#1050, #1068, #1076, #1082): Async migration test
  updates across 6 test files, removed duplicate `--concurrency`
  argparse declarations from 19 subclasses, comprehensive metrics
  tests, audit event tests, Docling decoder tests, and knowledge
  bundle round-trip tests

---

## v2.6 (2026-07-17)

### Major Features
- **Cross-Encoder Reranking for GraphRAG** (#1005, #1016, #1021):
  Replaced the three-prompt LLM edge scoring pipeline
  (`kg-edge-scoring`, `kg-edge-reasoning`, `kg-edge-selection`) with a
  FlashRank cross-encoder reranker service:
  - New `hop_and_filter()` method performs iterative graph traversal
    with per-hop semantic scoring
  - Direction-aware reranker text: traversal direction determines which
    triple components are scored, avoiding duplicate evaluations
  - Schema predicates (`rdfs:domain`, `owl:inverseOf`, etc.) and
    unlabeled IRIs filtered from traversal
  - Safety cap `max-reranker-input` (default 350) exposed through
    schema, REST API, WebSocket client, and CLI
  - New `tg-invoke-reranker` CLI tool
- **Cross-Encoder Reranking for Document-RAG** (#1011, #1014):
  FlashRank cross-encoder reranker wired into Document-RAG with
  two-limit control:
  - Over-fetch a `fetch_limit` candidate pool from the vector store,
    rerank with the cross-encoder, keep the top `doc_limit` chunks
  - MMR (Maximal Marginal Relevance) diversity selection added as an
    optional post-reranking step to reduce redundant chunks
  - Both limits caller-controlled through schema, translators, client
    SDKs, and `--fetch-limit` CLI flag
  - Reranking is a no-op when no reranker role is wired, preserving
    backward compatibility
- **Workspace Export/Import Bundles** (#1019, #1024): Portable `.tgx`
  bundles for migrating workspaces between TrustGraph deployments:
  - New `tg-export-workspace` / `tg-import-workspace` CLI commands
    producing gzipped tar archives
  - Exports workspace config as per-key JSON files with a
    `manifest.json`, per-collection triples as N-Quads, and full
    document library (metadata + content)
  - Streamed export via tempfile for flat memory usage
  - Options: `--config-only`, `--triples-limit`, `-f/--flow-id`,
    `--overwrite`, `--workspace` (rename on import), `--dry-run`,
    `--process` (re-run embeddings on import)
  - Import is additive for knowledge, skip-existing for config
- **OpenAI Processor API Variants** (#1007, #1009, #1010, #1012):
  Single OpenAI-compatible processor now covers multiple providers via
  `--variant` flag:
  - Variant profiles: `openai`, `deepseek`, `qwen`, `mistral`, `llama`,
    `dashscope` (Alibaba Cloud DashScope API), and `glm` (Zhipu AI)
  - Each variant encapsulates provider-specific differences: output
    token parameter names, thinking/reasoning toggle location,
    temperature rules, and thinking output extraction
  - New `--thinking` flag (`off`/`low`/`medium`/`high`) for
    reasoning-capable models
  - All API calls route through variant methods, replacing direct
    httpx bypass
- **RDF Language Tags and Datatypes** (#1047): Full preservation of
  RDF literal language tags and XSD datatypes through the entire
  ingestion and query pipeline:
  - `Triple` dataclass gains `o_datatype` and `o_language` fields
  - Wire format gains `"dt"` and `"ln"` keys for literal terms
  - `TriplesClient.query_gen()` preserves `Term` objects directly
    instead of coercing through `Uri`/`Literal` str subclasses
  - Enables `FILTER(LANG())` SPARQL queries and correct multilingual
    dataset handling
- **Fine-Grained IAM Capabilities** (#996): Coarse gateway
  capabilities split into per-operation variants for enterprise
  access control:
  - `graph:read` → `triples:read`, `sparql:read`, `graph-rag:read`,
    `graph-embeddings:read`
  - `graph:write` → `triples:write`, `graph-embeddings:write`,
    `entity-contexts:write`
  - `documents:read` → `documents:read`, `document-rag:read`,
    `document-embeddings:read`, `entity-contexts:read`
  - `documents:write` → `documents:write`, `document-embeddings:write`
  - `rows:read` → `rows:read`, `nlp-query:read`,
    `structured-query:read`, `row-embeddings:read`
  - Enterprise IAM schema extensions: `IamRequest` gains `group_id`,
    `member_type`, `member_id`, `group`, and `grant` fields for
    group/grant management
  - OSS role definitions expanded to include all new names — no
    behavioral change for OSS deployments
- **Global Username Lookup and JWT Mapping** (#1001): Fixed the
  Cassandra user table and JWT claims to match the intended global
  user model:
  - `iam_users_by_username` PRIMARY KEY drops `workspace`, so login
    looks up username globally instead of per-workspace
  - `-w` now overrides the JWT session workspace rather than selecting
    which user registry to search
  - `UserRecord.workspace` renamed to `default_workspace` throughout:
    JWT claim, `IamResponse` field, WebSocket auth-ok frame, wire key,
    and CLI output

### Improvements
- **Guided macOS Installer** (#1003): Interactive `install_trustgraph.sh`
  script detecting hardware, recommending LLM mode (OpenAI vs Ollama),
  installing prerequisites via Homebrew, setting up a Python venv,
  generating a deployment, starting Docker Compose, and health-checking
  the API gateway
- **Configurable Bootstrapper Timeouts** (#999): `DefaultFlowStart`
  and `WorkspaceInit` request timeouts now exposed as constructor
  parameters (`list_timeout`, `start_timeout`, `iam_timeout`) via the
  `params:` mechanism, enabling tuning in high-latency environments

### Bug Fixes
- **JWT Signing Key Retry** (#1033): If the API gateway started before
  IAM was ready and exhausted startup retries, `_signing_public_pem`
  stayed `None` permanently causing all JWT auth to return 401;
  `_verify_jwt()` now lazily retries the fetch on demand
- **Literal Object Indexing** (#1042): The Cassandra `quads_by_entity`
  table skipped insertion for literal objects (e.g. `rdfs:label`
  values), making `tg-query-graph -o <literal>` return no results;
  removed the `otype` guard from insert and delete methods
- **Missing Time Field in Library API** (#1028): `get_documents` and
  `list_children` crashed with `KeyError` when a document or processing
  record had no stored `time` field; changed to optional access
- **Mux Authorisation Workspace** (#1000): The gateway mux extracted
  the authorisation workspace from the inner request body instead of
  the envelope, causing spurious `access-denied` errors when the CLI's
  default workspace string differed; workspace-scoped operations now
  resolve workspace from the envelope only
- **list-my-workspaces Permissions** (#1002): `list-my-workspaces` was
  incorrectly gated on a specific permission grant despite having
  `AUTHENTICATED` scope; removed the erroneous permission check

### Breaking Changes
- **GraphRAG pipeline**: The three `kg-edge-*` LLM prompt services are
  removed; the `edge_score_limit` parameter is removed. Deployments
  must wire the new reranker service
- **RDF round-trip**: Existing ingested data loses language/datatype
  metadata — re-ingestion required to backfill language tags and
  datatypes
- **JWT claim rename**: `"workspace"` → `"default_workspace"` in JWT
  claims, wire protocol, and Cassandra schema. Re-login and schema
  migration required
- **Fine-grained capabilities**: Any custom policy configs using
  hardcoded coarse capability strings (`graph:read`, `graph:write`,
  `documents:read`, `documents:write`, `rows:read`) must be updated
  to the new fine-grained names

### Infrastructure / Technical
- **Testing** (#1008, #1013): Variant wiring added to text-completion
  and streaming integration test mocks

---

## v2.5 (2026-06-10)

### Major Features
- **MCP Server Authentication and Query Tools** (#984): End-to-end
  Bearer token authentication for the MCP server, replacing the broken
  `GATEWAY_SECRET` approach (token was sent as a query parameter,
  silently ignored by the gateway):
  - Each MCP caller gets a dedicated WebSocket authenticated via the
    gateway's in-band first-frame protocol, with `whoami` verification
    on first connect
  - New `sparql_query` tool for SPARQL SELECT/ASK/CONSTRUCT/DESCRIBE
  - New `graphql_query` tool for structured data (rows) GraphQL queries
  - `embeddings` tool now accepts a list of texts (was single string)
  - `triples_query` migrated to Term wire format with compact keys,
    plus collection and graph parameters
  - All tools accept an optional `workspace` parameter
- **Comprehensive SPARQL 1.1 Function and Operator Support** (#945,
  #946, #947): Major expansion and rewrite of the SPARQL query engine:
  - 30+ built-in functions: string (SUBSTR, STRBEFORE, STRAFTER,
    REPLACE, ENCODE_FOR_URI), numeric (FLOOR, CEIL, ROUND, ABS),
    date/time (YEAR, MONTH, DAY, HOURS, MINUTES, SECONDS, NOW, TZ),
    hash (MD5, SHA1, SHA256, SHA512), term constructors (IRI/URI,
    BNODE, UUID, STRUUID), and others (LANGMATCHES, RAND,
    EXISTS/NOT EXISTS)
  - MINUS set-difference algebra operator
  - Streaming evaluation via async generators — results stream
    incrementally, Slice terminates early, and full result set
    materialisation is avoided for streamable operators (Project,
    Filter, Union, Extend)
  - Bind join optimisation for VALUES/ToMultiSet joins — the small side
    is iterated and used to seed selective queries on the large side,
    turning wildcard BGP queries into selective ones
  - `TriplesClient.query_gen()` async generator wrapping the streaming
    callback API via an `asyncio.Queue` bridge
  - Fixed LIMIT propagation into child algebra nodes that was starving
    OPTIONAL and other operators of results
  - Fixed FILTER IN/NOT IN handling for both rdflib representations
- **Complete Knowledge Core Storage** (#973): Knowledge cores now
  preserve the full provenance chain on round-trip:
  - Named graph field preserved through Cassandra storage (7-element
    tuple), so provenance triples retain their graph URIs
  - Source material (library documents) streamed alongside triples and
    embeddings during core download/upload, preserving the document
    hierarchy across instances
- **Data Store Replication and TLS Configuration** (#975, #976):
  Production-readiness improvements for Cassandra and Qdrant:
  - Centralised `qdrant_config.py` helper with environment variable
    fallback for `QDRANT_URL`, `QDRANT_API_KEY`,
    `QDRANT_REPLICATION_FACTOR`, `QDRANT_SHARD_NUMBER`
  - All 6 Qdrant processors updated; writers pass replication factor
    and shard number to `create_collection`
  - Fixed hardcoded Cassandra `replication_factor=1` to respect
    `CASSANDRA_REPLICATION_FACTOR`
  - Cassandra TLS upgraded from deprecated `PROTOCOL_TLSv1_2` to
    `ssl.create_default_context()`
  - Replication parameters now correctly wired through the YAML/params
    path for both Cassandra and Qdrant
- **Reverse Gateway IAM Integration** (#940): The reverse gateway now
  authenticates requests through the same IAM path as the API gateway
  — token validation, workspace resolution, and permissions work
  identically regardless of which direction initiated the connection

### Improvements
- **Librarian Object-Store Environment Variables** (#974): The
  librarian reads `OBJECT_STORE_ENDPOINT`, `OBJECT_STORE_ACCESS_KEY`,
  `OBJECT_STORE_SECRET_KEY`, `OBJECT_STORE_REGION`, and
  `OBJECT_STORE_USE_SSL` from the environment when not set via params,
  enabling K8s Secrets to supply credentials without them appearing in
  `launch.yaml`
- **List My Workspaces** (#961): New `list-my-workspaces` operation so
  non-admin users can discover which workspaces they have access to;
  IAM service fully documented in OpenAPI and AsyncAPI specs
- **Bundled Sample Documents** (#956): `tg-load-sample-documents`
  replaced URL-based PDF downloads with seven curated, locally bundled
  documents, removing the dependency on external URLs
- **Instance Tag ID** (#971): Added an instance tag identifier for
  deployment tracking

### Bug Fixes
- **Structured Data Query and Auth** (#978): Fixed 401 errors when
  loading structured data with IAM enabled; replaced single-page
  `async_execute` with streaming `async_scan` to prevent OOM on large
  datasets; added missing filter operators (`not`, `startsWith`,
  `endsWith`, `not_in`); reverted top-level indexes array support
  until schema redesign
- **Workspace Routing in Bulk Clients** (#970): Bulk WebSocket clients
  (sync and async) were not forwarding the workspace parameter,
  causing all bulk operations to hit the default workspace
- **Large Document Handling** (#969): Paginated heavy Cassandra reads
  (triples, graph/document embeddings) using synchronous
  `session.execute()` in `run_in_executor` with `fetch_size` paging;
  fixed document stream endpoint to use workspace-scoped librarian
  queues; added decoder error handling for PDF/OCR/unstructured
  processors
- **WebSocket Auth Workspace Override** (#966, #972): Fixed
  `AsyncSocketClient` unconditionally adopting the auth-ok response
  workspace, clobbering explicitly requested workspaces; fixed
  `authorise()` being called for AUTHENTICATED/PUBLIC sentinels in the
  WebSocket mux, breaking `whoami` over WebSocket
- **CLI Workspace Routing** (#964): Several CLI commands
  (`show-flows`, `show-flow-blueprints`, `show-parameter-types`,
  `set-prompt --system`, `load-structured-data`) silently ignored the
  `-w` flag for workspace routing
- **Library Client Tenancy** (#951): Updated `library_client` to use
  `workspace` parameter instead of removed `user` parameter
- **OntoRAG Query Imports** (#950): Replaced broken relative imports
  with correct absolute imports in the ontology query package
- **Metric Label Parsing** (#948): Safely parse metric labels to
  prevent crashes on malformed labels
- **PDF Decoder Input Validation** (#977): Reject invalid input to the
  PDF decoder instead of failing silently
- **Bare Excepts** (#955): Replaced bare `except:` clauses in socket
  client and prompt manager with specific exception types to avoid
  swallowing interrupts

### Infrastructure / Technical
- **Testing** (#967, #976, #979): Fixed HuggingFace embeddings test
  patching, added replication parameter tests for Cassandra and Qdrant,
  updated row query tests for paged async interface

---

## v2.4 (2026-05-21)

### Major Features
- **Workspace-Based Multi-Tenancy** (#840): `workspace` replaces `user`
  as the isolation boundary for config, flows, library, and knowledge
  data:
  - All API schemas, CLI tools, and SDK methods drop the `user` field;
    workspace provides the same separation at the trusted
    `flow.workspace` layer instead of client-supplied message fields
  - Config, librarian, knowledge, and collection management operations
    scoped by workspace
  - Flow service uses closure-based topic cleanup on flow stop, with
    template analysis to distinguish per-flow, per-blueprint,
    per-workspace, and global topics — fixes a bug where stopping a flow
    could destroy the global librarian exchange
  - RabbitMQ backend adds heartbeat and blocked-connection timeout to
    catch dead connections
  - Data ownership model and IAM tech specs document the
    workspace/collection/flow hierarchy
- **IAM Service and Gateway Authentication** (#849, #851, #853, #855):
  Full identity and access management layer with authentication,
  authorisation, and capability-based access control:
  - JWT-based authentication with Ed25519 signing keys and API key
    support
  - Pluggable IAM regime via an authenticate/authorise contract,
    allowing alternative IAM implementations
  - Gateway auth middleware enforces capabilities on every request
  - Self-service user management: password changes, API key
    creation/revocation
  - Workspace CRUD with optional workspace filters
  - Mux service routing for workspace-scoped request dispatch
  - Bootstrap mode and token can be sourced from environment variables
  - New CLI tools: `tg-bootstrap-iam`, `tg-login`, `tg-create-user`,
    `tg-list-users`, `tg-disable-user`, `tg-enable-user`,
    `tg-delete-user`, `tg-change-password`, `tg-reset-password`,
    `tg-create-api-key`, `tg-list-api-keys`, `tg-revoke-api-key`,
    `tg-create-workspace`, `tg-list-workspaces`
- **Pluggable Bootstrap Framework** (#847, #863): Generic, long-running
  bootstrap processor that converges a deployment to its configured
  initial state, replacing the previous one-shot `tg-init-trustgraph`
  container:
  - Ordered initialisers with per-initialiser completion state stored in
    a reserved `__system__` workspace
  - Core initialisers: PulsarTopology, TemplateSeed, WorkspaceInit,
    DefaultFlowStart
  - Adaptive cadence: ~5s on gate failure, ~15s while converging, ~300s
    in steady state
  - Failure isolation — one initialiser's exception does not block others
  - Enterprise/third-party initialisers plug in via fully-qualified
    dotted class paths with no core code change
- **No-Auth IAM Regime** (#933): Lightweight `no-auth-svc` that permits
  all access unconditionally — no database, no bootstrap, no signing
  keys. Deploy in place of `iam-svc` for development, demos, and
  single-user setups. The gateway uses a new `authenticate-anonymous`
  operation to stay regime-agnostic: `iam-svc` rejects anonymous auth,
  `no-auth-svc` grants it with a configurable default user and workspace
- **Per-Workspace Queue Routing** (#862, #865): Workspace identity
  determined by queue infrastructure instead of message body fields,
  closing a privilege-escalation vector where a caller could spoof
  workspace in the request payload:
  - New `WorkspaceProcessor` base class discovers workspaces from config,
    creates per-workspace consumers, and manages consumer lifecycle on
    workspace create/delete events
  - Per-flow librarian clients via `LibrarianSpec`, giving each flow its
    own librarian tied to workspace-scoped request/response queues
  - Per-workspace response producers for config, flow, librarian, and
    knowledge services

### Improvements
- **Async-Safe Cassandra and Qdrant I/O** (#916): All Cassandra triples
  services rewritten with async methods and `asyncio.Lock` replacing
  `threading.local`; all six Qdrant services wrapped in
  `asyncio.to_thread`; rows services protected with locks against
  concurrent mutation
- **Ontology Selector and Domain/Range Enforcement** (#929, #848):
  Aligned similarity threshold defaults, added bypass mode for small
  ontologies, and enforced domain/range constraints in `TripleConverter`
  with subclass hierarchy support
- **Document Embeddings Core Lifecycle** (#913): Full list/get/put/
  delete/load operations for document embeddings cores across schema,
  translator, Cassandra table store, knowledge manager, gateway, REST
  API, socket client, and CLI (`tg-get-de-core`, `tg-put-de-core`)
- **Gateway Timeout Propagation** (#931): The `--timeout` flag is now
  propagated to per-service dispatchers instead of being ignored in
  favour of a hard-coded 120s value
- **Configurable Cassandra Replication Factor** (#887): New
  `CASSANDRA_REPLICATION_FACTOR` environment variable and
  `--cassandra-replication-factor` CLI argument threaded through all
  table store constructors
- **API Gateway Error Reporting** (#845): Connection failures return
  502 Bad Gateway naming the upstream URL; other exceptions include the
  message in the body and log with stack traces
- **CLI Auth Migration** (#913): `get_kg_core` and `put_kg_core` CLI
  tools migrated to `Api`/`SocketClient` with first-frame auth;
  ~600 lines of dead raw websocket code removed

### Bug Fixes
- **Pulsar Message Loss on Flow Restart** (#938): `consumer.close()`
  replaces `consumer.unsubscribe()` so the subscription cursor survives
  restarts; subscription cleanup moved to `delete_topic()` where it
  belongs
- **Stale Producers on Flow Stop** (#930): `Flow.stop()` now explicitly
  stops all producers, preventing orphaned connections to non-persistent
  Pulsar topics that caused 120s timeouts after flow restart
- **IAM Bootstrap Atomicity** (#935): Fixed half-done bootstrap state by
  using signing key existence (the last thing written) as the completion
  check, and running pre-service initialisers before opening pub/sub
  connections
- **Cassandra Pagination** (#921): `async_execute` only materialised the
  first result page; fixed to iterate all pages via `asyncio.to_thread`
- **Library API Round-Trip** (#928): Fixed 5 cascading bugs preventing
  `get_documents` → `update_document` from working (missing title
  tolerance, attribute access, datetime serialisation, empty response
  handling, dual ID keys)
- **Ontology Extractor Silent Failure** (#842): Read `.objects` (plural)
  instead of `.object` from JSONL `PromptResult`, fixing a v2.3
  regression where ontology extraction silently produced zero triples
- **API Gateway Dispatcher Eviction** (#841): Cached dispatchers are
  now evicted and stopped when their flow stops, preventing stale
  bindings that caused responses to be silently dropped after flow
  restart
- **SPARQL Empty Query** (#934): Guard against empty or whitespace-only
  LLM output in the SPARQL generator, preventing `IndexError`
- **Pulsar Log Noise** (#936): Reverted consumer receive timeout to
  2000ms (100ms generated ~200 WARN lines/sec with no benefit) and set
  the Pulsar C++ client logger to Error level
- **Workspace Initialisation Race** (#867): Config registration now runs
  before the IAM table write, preventing a stuck state when `iam-svc`
  starts before `config-svc`
- **Document-RAG Workspace** (#866): Fixed workspace routing in
  document-RAG; OpenAI text-completion processor now sets a placeholder
  token when none is configured
- **SPARQL Workspace Parameter** (#915): Removed spurious workspace
  parameter threading through the SPARQL algebra evaluator — workspace
  isolation is handled by pub/sub topic routing
- **OpenAI Rate Limit Handling** (#925): Fail fast on unrecoverable
  `RateLimitError` codes instead of retrying indefinitely
- **Publisher Resource Leak** (#886): Wrapped `pub.start()`/`pub.send()`
  in try/finally to guarantee cleanup on error
- **Flow-svc ConfigClient Restart** (#843): UUID-based subscription
  names prevent Pulsar `ConsumerBusy` on restart (v2.3 regression)
- **Bootstrap Circular Dependency** (#863): `TemplateSeed` and
  `WorkspaceInit` now run pre-gate to break the dependency cycle
- **Bare Excepts in NLTK** (#896): Replaced bare `except:` with
  specific exception types
- **Container Vulnerability Updates** (#861): Updated packages with
  known vulnerabilities in container builds

### Breaking Changes
- **User field removed**: All API schemas, CLI tools, and SDK methods
  drop the `user` field — use `workspace` for tenant isolation
- **CLI arguments**: All `tg-*` commands replace `--user` with
  `--workspace`
- **Python SDK**: `user` kwargs removed from all method signatures in
  flow, socket client, async client, explainability, and library modules
- **`tg-init-trustgraph` removed**: Replaced by the bootstrap processor
  framework
- **Authentication required**: API gateway now enforces authentication
  by default via the IAM regime; use `no-auth-svc` for unauthenticated
  access

### Infrastructure / Technical
- **Tech Specs**: New specifications for IAM protocol, capabilities
  model, bootstrap framework, no-auth regime, and data ownership model
- **Testing** (#848, #852, #916, #923, #929): Async-safe I/O tests,
  domain/range validation tests, websocket smoke test, ontology selector
  bypass tests, and upstream warning suppression

---

## v2.3 (2026-04-23)

### Major Features
- **Processor Groups** (#808, #810): Dev-time wrapper and runtime support
  for grouping related processors into managed units:
  - New `proc-group` dev tool with group definitions for control,
    embeddings, ingest, llm, rag, and storage tiers
  - Better logging and concurrency within the group runtime, with
    async Cassandra table helpers to reduce contention in storage and
    query paths
  - Processor groups are now the standard deployment shape produced by
    the configuration builder for TrustGraph 2.3: a small number of
    groupings replace the previous one-container-per-processor layout,
    saving roughly 1.5–2.5 GB of memory per installation
- **RabbitMQ Available in Configuration Builder** (#827, #779): RabbitMQ
  is now a selectable pub/sub fabric in the configuration builder for
  TrustGraph 2.3 deployments. Choosing RabbitMQ over Pulsar saves up to
  1 GB of memory per installation, in addition to the savings from
  processor groups above
- **Flow Service Lifecycle Management** (#822): Reliability and scalability
  upgrade for the pub/sub layer. Flow-scoped queue lifecycle is now owned
  by a dedicated flow service, decoupled from the config service:
  - Active flow keys restructured so queues are created and torn down in
    step with flow start/stop
  - RabbitMQ and Pulsar backends extended with lifecycle hooks; consumers,
    producers, and subscribers now bind through a shared backend interface
  - Eliminates queue leakage and stale bindings across flow restarts,
    improving stability under churn and scaling to many concurrent flows
- **Kafka Pub/Sub Backend** (#830, #833, #834) *(experimental, not for
  production use)*: Third fabric alongside Pulsar and RabbitMQ,
  demonstrating further independence from any single messaging system.
  Topics map 1:1 to Kafka topics, subscriptions map to consumer groups,
  response/notify uses unique consumer groups with correlation-ID
  filtering, and topic lifecycle is managed via `AdminClient` with
  class-based retention. Requires significant integration testing before
  production consideration.
- **Multi-architecture Container Builds** (#798, #801, #802, #805):
  All containers now published as multi-arch manifests covering both
  `amd64` and `arm64`, with ARM builds running on native ARM runners
  for speed. HuggingFace processor moved to Python 3.12 to unblock
  ARM64 support.

### Improvements
- **Reliable RabbitMQ Messaging** (#827, #779): RabbitMQ backend
  refactored to use one fanout exchange per topic instead of a shared
  topic exchange, eliminating cross-topic interference and fixing a
  request/response race condition. Chunker flow-API drift also
  resolved. RabbitMQ is now suitable as a robust production backend.
- **Agent Explainability Instrumentation** (#795, #796): Deeper
  instrumentation across the agent orchestrator and ReAct pattern,
  with envelope field naming unified across agent, GraphRAG, and
  DocumentRAG. New `provenance` helper module centralises RDF
  namespace and URI construction, and TrustGraph ontology published
  as a Turtle file (`specs/ontology/trustgraph.ttl`)
- **LLM Token Usage Exposure** (#782): Input/output token counts now
  propagate from all LLM providers through the prompt client, flow API,
  and socket clients to callers, enabling per-request cost tracking in
  agent, GraphRAG, DocumentRAG, and prompt services
- **Standardised LLM Rate-Limiting** (#835): Consistent rate-limit and
  exception handling across Cohere, Mistral, OpenAI, and vLLM providers,
  backed by a shared contract test suite
- **Domain and Range Validation** (#825): Triple extraction now validates
  extracted edges against ontology domain/range constraints, rejecting
  triples that violate the schema
- **S3 Retry with Backoff** (#829): Librarian blob operations retry with
  exponential backoff on transient S3 errors, improving resilience of
  large-document and multipart workflows
- **Deferred Optional SDK Imports** (#828, #831): Provider modules defer
  optional SDK imports to runtime, so a missing optional dependency no
  longer prevents the rest of the platform from starting
- **SPARQL CLI Error Reporting** (#794): `tg-invoke-sparql-query`
  surfaces service-side errors to the CLI instead of masking them
- **Pulsar Healthcheck Removed** (#809): `tg-verify-system-health` no
  longer requires Pulsar, matching the move to pluggable fabrics

### Bug Fixes
- **Flow-svc ConfigClient Restart** (#843): ConfigClient subscriptions
  now use unique UUID-based names, avoiding Pulsar `ConsumerBusy` errors
  when flow-svc restarts
- **API Gateway Dispatcher Eviction** (#841): Cached dispatchers are
  evicted when their flow stops, preventing stale references after flow
  lifecycle transitions
- **Ontology Extractor PromptResult** (#842): Read `.objects` (plural)
  rather than `.object` from `PromptResult`, fixing silent extraction
  failures
- **Library Queue Lifecycle** (#838): Library service queue setup/teardown
  corrected to match the new flow lifecycle model
- **Schema Migration Tail** (#777): Fixed trailing issues in the
  Metadata/EntityEmbeddings schema migration with regression tests to
  prevent reoccurrence
- **Deprecated datetime/asyncio APIs** (#816, #819): Replaced
  `datetime.utcnow()` with timezone-aware `datetime.now(timezone.utc)`
  and `asyncio.iscoroutinefunction` with `inspect.iscoroutinefunction`
  to remove deprecation warnings on recent Python versions
- **Deferred Import Test Patching** (#831): Fixed module-level names so
  tests can patch provider modules that use deferred imports
- **Prometheus Registry Pollution** (#806): Test suite no longer leaks
  metric registrations across tests; default metric registration removed
  to keep unit tests hermetic

### Infrastructure / Technical
- **Tech Specs Reorganisation** (#836): Tech-specs directory restructured
  for clarity; new specs added for flow-service queue lifecycle and
  active flow key restructure (#822)
- **Type Hints and Docstrings** (#803, #812, #817): Public functions in
  `trustgraph/base` fully type-hinted; docstrings added to public classes
- **Base Helper Module Tests** (#797): New unit test coverage for base
  helper modules
- **CI Pipeline Fixes** (#799, #800, #805): Qemu setup repaired, ARM
  container builds moved to ARM runners, multi-platform manifest build
  pipeline stabilised

---

## v2.2 (2026-04-07)

### Major Features
- **Agent Orchestrator** (#739, #743, #744, #745, #746, #747, #748, #750):
  Multi-pattern agent orchestrator with LLM-based meta-routing to select the
  appropriate execution pattern per request:
  - **Plan-then-Execute**: LLM generates a plan of steps, executes each
    sequentially, and synthesises results
  - **Supervisor**: Decomposes a question into sub-agent goals, fans out
    to parallel sub-agents, aggregates findings into a synthesis
  - **ReAct**: Existing iterative reasoning pattern (unchanged)
  - Full explainability provenance for all patterns with new RDF types
    (Decomposition, Finding, Plan, StepResult, Synthesis) and predicates
    (`tg:subagentGoal`, `tg:planStep`)
  - Analysis split into Analysis+ToolUse and Observation for finer-grained
    DAG provenance; `message_id` wired on all streaming answer chunks
  - CLI support for pattern selection:
    `tg-invoke-agent -p supervisor|plan-then-execute|react`
- **RabbitMQ Pub/Sub Backend** (#751, #752, #765): Pub/sub abstraction
  decoupled from Pulsar with RabbitMQ as an alternative backend,
  demonstrating independence from any single messaging fabric. RabbitMQ
  was selected for its significantly lower resource requirements compared
  to Pulsar. Support for additional fabrics such as Kafka is planned for
  a subsequent release.
  - Selectable via `PUBSUB_BACKEND=rabbitmq` environment variable
  - Topic exchange architecture with shared and exclusive consumer queues
  - Translator rename: `to_pulsar`/`from_pulsar` → `encode`/`decode`
    across 55+ files
  - Queue naming format changed to `CLASS:TOPICSPACE:TOPIC`
  - Subscriber resilience: automatic consumer recreation after connection
    failure
  - Thread-safe consumer model with dedicated thread pools for pika
- **SPARQL Query Service** (#754, #755): Backend-agnostic SPARQL 1.1 query
  service:
  - Parses SPARQL queries using rdflib, decomposes into triple pattern
    lookups via existing pub/sub interface
  - Supports BGP, JOIN, OPTIONAL, UNION, FILTER, BIND, VALUES, GROUP BY,
    ORDER BY, LIMIT/OFFSET, DISTINCT, and aggregates
  - Batching and streaming support for large result sets
  - Gateway integration, Python SDK method (`FlowInstance.sparql_query`),
    and CLI command (`tg-invoke-sparql-query`)
- **Universal Document Decoder** (#705): Multi-format document processing
  using the `unstructured` library:
  - Supports DOCX, XLSX, PPTX, HTML, Markdown, CSV, RTF, ODT, EPUB and
    more through a single service
  - Tables preserved as HTML markup; images stored in librarian
  - Configurable section grouping strategies (whole-document, heading,
    element-type, count, size)
  - All decoders now share the `document-decoder` ident for
    interchangeability

### Improvements
- **Inline Explainability Triples** (#763): Provenance triples now included
  directly in explain messages from GraphRAG, DocumentRAG, and Agent
  services, eliminating follow-up knowledge graph queries for
  explainability details
- **Config Push Notify Pattern** (#760): Replaced stateful pub/sub config
  broadcast with lightweight notify signal containing only version number
  and affected config types
- **Persistent WebSocket Connections** (#723): Single persistent connection
  with request multiplexing replaces per-request WebSocket connections,
  eliminating repeated TCP+WS handshakes. CLI tools converted to
  concurrent WebSocket requests
- **Auto-pull Ollama Models** (#757): Ollama provider automatically pulls
  missing models on first use
- **MCP Gateway Auth** (#721): `GATEWAY_SECRET` environment variable
  support for MCP server to API gateway authentication
- **Chunk Content ID in Explain Traces** (#708): `tg-show-explain-trace`
  now displays chunk URIs with `--show-provenance` for easy source text
  retrieval via `tg-get-document-content`
- **Prompt Queue Monitoring** (#737): New `tg-monitor-prompts` CLI tool
  for subscribing to prompt request/response queues with correlation and
  timing summaries

### Bug Fixes
- **Dispatcher Race Condition** (#715): Fixed duplicate dispatcher creation
  under concurrent coroutines causing dropped responses and permanent UI
  spinners
- **WebSocket Error Responses** (#726): Fixed missing request IDs in
  websocket multiplexer error responses causing client hangs on failed
  requests
- **OpenAI Compatibility** (#727): Use `max_completion_tokens` instead of
  deprecated `max_tokens` for newer OpenAI/Azure models; added
  `AZURE_API_VERSION` environment variable override
- **Missing Auth Header** (#724): Fixed `verify_system_status` processor
  check not including authorization header when gateway auth is enabled
- **Gateway Text Load** (#729): Accept raw UTF-8 text in `text-load`
  endpoint
- **Stray Log Messages** (#706): Removed spurious warnings from librarian
  responses arriving on shared response queues
- **Consumer Poll Timeout**: Reduced consumer poll timeout from 2000ms to
  100ms for improved responsiveness

### Breaking Changes
- **Pub/sub queue naming**: Queue format changed from topic-based to
  `CLASS:TOPICSPACE:TOPIC`; translator methods renamed from
  `to_pulsar`/`from_pulsar` to `encode`/`decode`
- **Agent schema**: Orchestration fields added (correlation, sub-agents,
  plan steps); legacy response fields (`answer`, `thought`,
  `observation`) removed
- **Config push schema**: `ConfigPush` now contains a `types` list instead
  of the full config dict; `state` queue class replaced by `flow` class

### Infrastructure / Technical
- **Testing** (#745, #749, #750): 96+ orchestrator tests covering
  aggregation, provenance, routing, explainability parsing, DAG structure,
  and callback message IDs
- **CLA Workflow** (#716, #722): Contributor License Agreement process
  via GitHub action
- **Pulsar Check Skipped** (#753): `tg-verify-system-status` no longer
  requires Pulsar when using alternative pub/sub backends

---

## v2.1 (2026-03-17)

### Major Features
- **Explainability & Provenance** (#655, #661, #677, #682, #688, #689, #693,
  #694, #697, #698): End-to-end explainability across the entire pipeline:
  - **Extract-time provenance**: Document processing now emits PROV-O triples
    tracing the lineage from documents through pages, chunks, and extracted
    edges using `prov:wasDerivedFrom` relationships
  - **Query-time explainability**: GraphRAG, DocumentRAG, and Agent queries
    record full reasoning traces (question, grounding, exploration, focus,
    synthesis stages) into a dedicated `urn:graph:retrieval` named graph
  - **Named graphs**: Knowledge is now stored across named graphs — default
    graph for facts, `urn:graph:source` for extraction provenance,
    `urn:graph:retrieval` for query-time explainability
  - **Subgraph provenance**: Extracted subgraphs are tracked with provenance
    linking edges back to their source chunks and documents
  - New CLI tools: `tg-list-explain-traces`, `tg-show-explain-trace`,
    `tg-show-extraction-provenance`
  - Explainability modes added to `tg-invoke-graph-rag`,
    `tg-invoke-document-rag`, and `tg-invoke-agent` with inline provenance
    event display
- **Value to Term Schema Redesign** (#622): Breaking redesign of the core
  wire format from `Value` (`{"v": ..., "e": true}`) to typed `Term` format:
  - IRIs: `{"t": "i", "i": "http://..."}`
  - Literals: `{"t": "l", "v": "text", "d": "datatype", "l": "lang"}`
  - Quoted triples (RDF-star): `{"t": "r", "r": {"s": ..., "p": ..., "o": ...}}`
  - Blank nodes: `{"t": "b", "d": "identifier"}`
  - Updated all processing pipelines, Cassandra indexes, serialization,
    and tests
- **Tool Services** (#655, #656, #658): Dynamically pluggable tool
  implementations for agent frameworks:
  - Base class for creating custom tool services
  - Tool service client for the ReAct agent to discover and invoke tools
    at runtime
  - Tools can be deployed independently and registered dynamically
- **Batch Embeddings** (#668, #669, #670, #671, #672, #681): Embeddings
  service redesigned for batch processing:
  - `embed()` now accepts a list of texts instead of a single text
  - Updated all embeddings providers (FastEmbed, Ollama, etc.)
  - Embeddings API now returns similarity scores
  - New CLI tools: `tg-invoke-embeddings`, `tg-invoke-graph-embeddings`,
    `tg-invoke-document-embeddings`, `tg-invoke-row-embeddings`

### Improvements
- **Incremental / Large Document Loading** (#659, #660): Multipart upload
  support for large documents:
  - S3 multipart upload with streaming retrieval
  - Upload session tracking in Cassandra with 24-hour TTL
  - New REST endpoint `GET /api/v1/document-stream` for streaming document
    content
  - New CLI tool: `tg-get-document-content`
- **Entity-Centric Graph** (#633): Redesigned graph schema for entity-centric
  storage and querying
- **Structured Data Enhancements** (#645, #646): Multi-index table support
  for structured data, removing need for manual Cassandra table modifications:
  - Row embeddings APIs exposed through gateway
  - New `row-embeddings-query` tool type for semantic search on structured
    data indexes
- **Streaming Triples** (#676): Streaming triple queries with configurable
  batch sizes for lower time-to-first-result and reduced memory overhead:
  - `tg-show-graph` updated with `--limit`, `--batch-size`, `--graph` filter,
    and `--show-graph` options
- **Graph Query CLI** (#679): New `tg-query-graph` tool for selective pattern
  matching on the triple store (by subject, predicate, object, graph) with
  auto-detection of value types
- **RDF-star Support in Turtle Export** (#676): `tg-graph-to-turtle` now
  handles quoted triples and named graph filtering
- **Enhanced GraphRAG Pipeline** (#691, #697): 4-stage GraphRAG pipeline
  with query concurrency and DocumentRAG grounding
- **Prompts JSONL Format** (#619): Support for JSONL format in prompt
  definitions
- **Entity Context Enhancement** (#629): Entity term now output alongside
  its definition in entity contexts
- **Terminology Rename** (#682): Clarified naming throughout — "provenance"
  callbacks/IDs renamed to "explain" for clarity

### Bug Fixes
- **Cassandra Schema and Graph Filter Semantics** (#680): Fixed Cassandra
  schema for named graph support and corrected graph filter semantics
- **Subscriber Queue Clogging** (#642): Fixed unexpected messages causing
  subscriber queue clogging
- **Google AI Studio** (#641, #639, #640): Fixed Google AI Studio integration,
  moved to VertexAI package to simplify dependencies
- **VertexAI SDK Migration** (#632): Migrated from deprecated Google GenAI
  library to the `google-genai` SDK
- **LLM Metrics** (#631): Fixed metric label issues across LLM providers
- **Azure LLM Model** (#657): Fixed model parameter usage in Azure LLM
  integration
- **Ontology URI Issue** (#637): Fixed ontology URI handling
- **Entity/Triple Batch Size Limits** (#635): Added batch size limits to
  prevent oversized requests
- **Pipeline Metadata ID Overwrite** (#686): Fixed metadata `id` field being
  overwritten at each processing stage
- **Null Embeddings Protection** (#627): Added guard against null embeddings
- **Graph Embeddings Service Identifier** (#648): Fixed mismatching
  `ge-query` / `graph-embeddings-query` service identifiers
- **Rate Limiting** (#638): Use `ClientError` and status code to correctly
  detect 429 rate-limit errors
- **Mistral SDK** (#687): Locked `mistralai` to `<2.0.0` to avoid a breaking
  change
- **KG Extraction** (#695): Removed `schema:subjectOf` edges from knowledge
  graph extraction

### Breaking Changes
- **Value to Term wire format**: All API clients must update to the new Term
  format (see Major Features above)
- **`tg-invoke-objects-query` renamed** to `tg-invoke-rows-query`; gateway
  service key changed from `objects` to `rows`
- **`tg-load-pdf` and `tg-load-text` removed**: Document loading is now
  handled through the library/processing pipeline
- **Metadata field**: `metadata.metadata` (subgraph) replaced by
  `metadata.root` (simple value) in export/import serialization
- **Embeddings fields**: `vectors` (plural) became `vector` (singular);
  document embeddings now reference `chunk_id` instead of inline `chunk` text
- **Graph store**: Only Cassandra is currently implemented as a graph store
  backend. Neo4j and Memgraph support is not available in this release.
- **Vector store**: Only Qdrant is currently implemented as a vector store
  backend. Milvus support is not available in this release.

### Infrastructure / Technical
- **Tech Specs**: Added technical specifications for agent explainability,
  tool services, graph contexts, extraction dataflow, and structured data
  multi-index
- **Testing** (#647, #663, #666, #696): Updated and expanded test suite for
  new Term schema, explainability, provenance, and embeddings interfaces

---

## v1.8 (2026-01-19)

### Major Features
- **API Documentation** (#612, #613, #614): Comprehensive API specifications
  and documentation:
  - REST API OpenAPI specification with full endpoint coverage
  - WebSocket AsyncAPI specification for real-time interactions
  - Python API documentation with auto-generation tooling
  - Removed legacy hand-written API documentation in favor of generated specs
- **Messaging Fabric Plugins** (#592): Plugin architecture for messaging fabric
  enabling alternative messaging backends:
  - Technology-neutral schema expressions for transport abstraction
  - Backend abstraction layer for pub/sub operations
  - Enables future support for messaging systems beyond Pulsar
  - Schema strictness improvements uncovered and fixed incorrect schema usage

### Improvements
- **Generic S3 Storage Support** (#594): Librarian blob storage refactored for
  S3-compatible stores:
  - MinIO-specific options changed to generic S3 parameters
  - Added region and SSL configuration options
  - Integrated with Garage - the configuration portal delivers integrated
    Garage
- **Storage Management Cleanup** (#595): Addressed legacy issues in storage
  management:
  - Removed legacy storage management code
  - Fixed deletion of last collection edge case
  - Storage processors now ignore data for deleted collections
- **URL Normalization** (#617): Gateway URLs now work with or without trailing
  slashes

### Bug Fixes
- **Configuration Fixes** (#616, #609, #611, #610): Multiple config-related
  fixes:
  - Fixed flows/flow key issue in config service
  - Fixed config inconsistency issues
  - Fixed flow loading problems
  - Fixed load-doc command issues
- **Streaming Fixes** (#607, #608, #602, #599): Resolved streaming-related
  issues:
  - Fixed non-streaming RAG problems
  - Fixed agent streaming tool failure
  - Fixed various streaming API issues
- **Schema Fixes** (#598, #596): Schema message improvements:
  - Fixed doc embedding schema messages
  - Fixed optionality in objects-query schema
- **Collection Management** (#597): Fixed collection existence test logic
- **Dependencies** (#606): Added missing trustgraph-base dependency

### Testing
- **Streaming Tests** (#600, #601): Added comprehensive streaming tests and
  fixed async test warnings

---

## v1.7 (2025-12-23)

### Major Features
- **Multi-Tenant Support** (#583): Basic multi-tenant infrastructure enabling
  isolated deployments:
  - Collection management migrated to config service from librarian
  - Fixed parameter name mismatches for queue customization
  - Collection storage now uses config service with push-based distribution
  - Fixed AsyncProcessor and Config Service parameter handling
  - Services can now use tenant-specific queues and configurations
- **Python API Refactor** (#577): Comprehensive Python API client enhancement
  with feature parity and streaming support:
  - Streaming interfaces for all LLM services (agent, GraphRAG, DocumentRAG,
    text completion, prompts)
  - WebSocket transport for persistent connections and multiplexing
  - Async/await support across all interfaces (REST, WebSocket, bulk, metrics)
  - Bulk import/export for triples, graph embeddings, and document embeddings
  - 60x latency improvement for streaming operations (500ms vs 30s first token)
  - Type-safe interfaces with full backward compatibility
  - CLI utilities updated to use new streaming API
- **Improved Ontology Extraction** (#576): Enhanced ontology-based knowledge
  extraction:
  - Entity normalizer for consistent entity naming
  - Simplified parser for improved extraction accuracy
  - Triple converter for better schema adherence
  - Enhanced prompt engineering for ontology extraction

### Improvements
- **System Monitoring** (#579): System startup tracker for deployment
  verification with CLI tool `tg-verify-system-status`
- **Logging Enhancements** (#586, #588): Production-grade logging infrastructure:
  - Loki logging integration for centralized log aggregation
  - Service ID added to log entries instead of module name
  - Enhanced logging strategy with structured output
- **Metrics** (#589): Added model information to metering metrics for better
  cost tracking and analysis
- **Gateway Configuration** (#584): Gateway queue overrides for flexible
  deployment topologies

### Infrastructure / Technical
- **Tech Specs**: Added comprehensive technical specifications:
  - Multi-tenant support architecture
  - Python API refactor design
  - Ontology extraction phase 2
  - Enhanced logging strategy
- **Testing**: Added comprehensive Python API client tests with streaming
  validation

---

## v1.6 (2025-12-04)

### Major Features
- **Streaming LLM Responses** (#566, #567): Comprehensive streaming support
  for LLM text completion enabling real-time token-by-token delivery:
  - Infrastructure with streaming flag in schemas, Gateway API
    (REST/WebSocket), Python API, and CLI tools.
  - Full streaming implementation across all LLM providers including
    Azure, Azure OpenAI, Bedrock, Claude, Cohere, Google AI Studio, Llamafile,
    LM Studio, Mistral, Ollama, OpenAI, TGI, Vertex AI, and vLLM
  - Backward compatible with existing non-streaming clients
  - Support for WebSocket streaming
  - Reduces time-to-first-token and improved UX for long responses
- **Streaming RAG Responses** (#568): Extended streaming support to GraphRAG
  and DocumentRAG services:
  - Token-by-token responses for knowledge graph and document retrieval queries
  - Consistent streaming UX across all TrustGraph services
  - Leverages existing PromptClient streaming infrastructure
  - Gateway support via WebSocket for real-time client applications
- **Streaming Agent Interactions** (#570): Enhanced agent framework with
  streaming support:
  - Real-time streaming of ReAct agent thought/observation/answer chunks
  - Incremental response delivery for multi-step agent workflows
  - Streaming parser for agent responses with robust error handling

### Improvements
- **Enhanced Integration Tests** (#568, #570): Comprehensive test coverage for
  streaming functionality

### Bug Fixes
- **AWS Bedrock Model Invocation** (#572): Fixed compatibility issues with
  newer Bedrock model invocation API including proper streaming support
- **Minio Library Compatibility** (#565): Fixed incompatible library change in
  Minio client for blob storage operations
- **Streaming Agent Interactions** (#570): Fixed race conditions and message
  ordering issues in streaming agent responses

### Infrastructure / Technical
- **CLI Improvements**: Enhanced CLI tools with streaming output:
  - `tg-dump-queues`: New utility for developer queue diagnostics

### Templates
  - Updates to Bedrock and Claude models to support latest models

---

## v1.5 (2025-11-23)

### New Features
- **OntoRAG: Ontology-Based Knowledge Extraction** (#523): New processor
  `kg-extract-ontology` that uses ontology objects from config to guide triple
  extraction. Includes entity contexts and integrates with ontology extractor
  from workbench.
- **MCP Authentication** (#557): Added MCP auth token header support for the
  simple authentication case.
- **Dynamic Embeddings Model Selection** (#556): Embeddings model can now be
  selected dynamically rather than being fixed.

### Bug Fixes
- **Collection deletion batch error** (#559): Fixed batch error during
  collection deletion by reducing batch size.
- **Fix hard-coded vector size** (#555): Vector store now lazy-creates
  collections with different collections for different dimension lengths.
- **Fix AgentStep schema error** (#557): Agent step argument values are now
  converted to strings to fix schema errors.
- **Remove unnecessary OpenAI parameters** (#561): Removed parameters from
  OpenAI invocation that were causing compatibility issues with
  OpenAI-compatible services.

### Infrastructure / Technical
- **Python 3.13 Support** (#553): Upgraded to Python 3.13, switched from
  cassandra-driver to scylla-driver (cassandra-driver doesn't work with
  Python 3.13).
- **Vector Store Lifecycle Tech Spec** (#555): Added technical specification
  for vector store lifecycle.
- **OntoRAG Tech Spec** (#523, #558): Added technical specification for
  ontology-based knowledge extraction and query.

### Testing
- **Ontology extraction tests** (#560): Added tests for ontology extraction.
- **Dynamic embeddings tests** (#556): Added tests for dynamic embeddings
  model selection.
- **MCP auth and agent step parsing tests** (#557): Added tests for MCP
  authentication and agent step parsing.
- **OpenAI invocation tests** (#561): Updated tests for OpenAI parameter
  changes.

---

## v1.4 (2025-10-06)

### New Features
- **Flow Configurable Parameters** (#526, #530, #531, #532, #533, #541):
  Major enhancements to flow parameter system:
  - Flow configurable parameters with dynamic settings
  - LLM dynamic settings using llm-model and llm-rag-model parameters
  - Temperature parameter support for all LLMs
  - Flow creation uses parameter defaults in API and CLI
  - Advanced parameter mode with controlled-by relationships
  - New CLI tools: tg-show-parameter-types
  - Dynamic chunking parameters
- **Structured Data Diagnosis Service** (#518, #519):
  - New structured data diagnosis service plumbed into API gateway
  - Added XML, JSON, CSV detection capabilities
  - Type detector with schema selection
- **Enhanced Collection Management** (#520, #522, #542, #544):
  - Collection metadata management and deletion capabilities
  - Librarian services integrated with collection manager
  - Collection tracking across all processors
  - Explicit collection creation/deletion (removed implicit creation)
  - Fixed collection management synchronization issues
- **User/Collection Isolation** (#509, #510):
  - Neo4j user/collection separation
  - Memgraph user/collection processing

### Improvements
- **Cassandra Performance** (#521):
  - Refactored Cassandra knowledge graph for single table
  - Multi-table implementation for performance enhancement
  - Added Cassandra collection table
- **GraphRAG Optimizations** (#527): Implemented GraphRAG optimizations with
  updated tests
- **Vector Store Enhancements** (#512): Vector stores now create collections
  on query
- **Build System** (#515): Parallel container builds
- **Logging** (#528, #543): Reduced excessive request/response logging and
  log spam

### Bug Fixes
- **Collection Management** (#544): Fixed collection management
  synchronization problems
- **Metrics** (#539, #540): Fixed label names and label issues in metrics
- **WebSocket** (#517): Fixed async websocket closure handling
- **CLI** (#529): Fixed CLI typo
- **Tests** (#534, #535): Fixed failing tests and improved LLM parameter
  test coverage
- **Object Writer** (#544): Fixed object writer management issues
- **Milvus** (#544): Updated Milvus to use ANN correctly

### API Changes
- **Gateway** (#514): Return empty embeddings list as empty list through
  gateway.
- **Parameters**: Changed `parameters` to `parameter-types` for consistency

---

## v1.3.0

### New Features
- **Structured Data Enhancements** (#492, #493, #496, #498, #500): Major improvements to structured data handling:
  - NLP query to GraphQL service for natural language database queries
  - Structured query tool integration with agent framework
  - Enhanced structured query support and object batching
  - Structured data loader CLI with auto mode functionality
  - Object import capabilities with batch processing
- **Collection Management** (#503, #511):
  - Extended use of user + collection fields throughout the system
  - Stores automatically create collections on query
- **Tool Groups** (#484): Added tool grouping functionality for better organization

### Improvements
- **GraphQL Enhancements** (#486, #489):
  - Added GraphQL table query support
  - Removed redundant GraphQL collection parameter
- **Cassandra Configuration Standardization** (#483, #488, #490):
  - Made Cassandra options (user, password, host) consistent across all utilities
  - Consolidated Cassandra configuration for better consistency
  - Refactored Cassandra operations to use common helper functions
- **API Improvements** (#513): Return empty embeddings list as empty list through gateway

### Bug Fixes
- **Vector Store Fixes** (#507): Fixed Milvus vector store integration issues
- **Document Processing** (#506): Fixed document RAG processing issues
- **Monitoring** (#502): Fixed Prometheus incorrect metric names
- **API Consistency** (#481): Fixed trustgraph-base chunks/documents confusion in the API
- **System Integration** (#494): Resolved various system integration issues
- **Import/Export** (#476): Fixed graceful shutdown for import/export operations
- **Knowledge Loading** (#472): Use collection field from request when loading knowledge core

---

## v1.2.17

### New Features
- **MCP Tool Arguments Support** (#462): Added support for Model Context Protocol (MCP) tool arguments, including agent support and additional tests
- **Anthropic Support for VertexAI** (#458): Added Anthropic model support for Google Vertex AI platform
- **Knowledge Load Utility CLI** (#456): New command-line utility for loading knowledge into the system
- **Structured Data MVP** (#452): Initial implementation of structured data handling with:
  - New schemas and architecture principles
  - Object extractor functionality
  - Cassandra object storage support
- **Knowledge Extraction via Agent Framework** (#439): 
  - Implemented KG extraction agent (kg-extract-agent)
  - Using ReAct framework (agent-manager-react)
  - Refactored ReAct manager to use traditional ReAct messages

### Improvements
- **Agent Tool Coverage** (#460): Increased ReAct tool coverage with multi-step tool invocation and reasoning tests
- **Schema Structure Refactor** (#451): Major refactoring of schema structure for better organization
- **Logging Strategy** (#444): Implemented comprehensive logging strategy, converting all print() statements to proper logging invocations
- **Build System Modernization** (#440): Migrated from setup.py to pyproject.toml for modern package infrastructure

### Bug Fixes
- **Agent Tool Resilience** (#461): 
  - Fixed incorrect tool initialization in agent service
  - Made Action parsing more resilient by handling quotation marks
- **Missing Anthropic Import** (#459): Fixed missing import for Anthropic functionality
- **Token Chunker API** (#454, #455): Fixed broken API invocation in token chunker
- **Librarian Collection Validation** (#453): Added validation for librarian collections
- **Mistral OCR** (#448, #450): 
  - Fixed Mistral OCR to use current API
  - Corrected Mistral OCR identifier to standard pdf-decoder
- **Logging Startup Issues** (#445, #446, #447): Resolved multiple logging startup problems

### Infrastructure
- **Build Dependencies** (#441, #442): Added missing build dependencies
- **Template Addition** (#463): Added new template support
- **Python Dependencies**: Updated Python dependencies to version 1.2

### Testing
- **PDF Decoder Tests**: Added comprehensive tests for PDF decoder functionality
- **MCP Arguments Tests**: Added test coverage for MCP tool arguments
- **Multi-step Reasoning Tests**: New tests for multi-step tool invocation scenarios

## v1.1.10
### New Features
- **MCP (Model Context Protocol) Support**: Added MCP server and client support (#419, #425, #426, #427, #428)
- **React Integration**: Added React call MCP functionality (#428)

### Improvements
- Documentation updates for API/CLI changes in v1.0 (#420, #421)
- Enhanced README with messaging improvements and link fixes

---

## v1.0.22
### Major Features
- **Flow API & Management**: Complete flow configuration and management system (#345, #346, #356, #357, #358)
- **Knowledge Management**: Knowledge service, library management, and core CLI tools (#367, #368, #369, #372)
- **Enhanced Gateway**: Reverse gateway functionality and improved API gateway (#416, #356)
- **Performance Improvements**: Multi-threading support for consumers and LLMs (#408, #409)

### New Integrations
- **vLLM Support**: Added vLLM integration (untested) (#410)
- **HuggingFace TGI**: Added HuggingFace Text Generation Inference support (#396)
- **Google AI Updates**: Enhanced Google AI integration (#394)

### Bug Fixes & Improvements
- Fixed command line arguments handling (#417)
- Fixed library translators (#415)
- Fixed missing script issues (#418)
- Improved token rate measurement utility (#412)
- Enhanced translator classes (#414)
- Miscellaneous fixes (#413)

---

## v0.23
### New Features
- **Knowledge Service**: Full knowledge management system with CLI tools
- **Library Management**: Document submission and library CLI functionality
- **Entity Contexts**: Import/export capabilities for entity contexts
- **Configuration Persistence**: Enhanced config management and reload mechanisms

### Infrastructure
- **Container Updates**: Upgraded to Python 3.12 (#386)
- **OCR Improvements**: Ported OCR code to new API architecture
- **Apache 2 License**: Updated licensing (#373)

### Bug Fixes
- Fixed LLM launch bugs (#377, #378)
- Fixed queue initialization issues (#381, #382)
- Fixed chunking not being enabled (#364)
- Fixed OpenAI base URL handling

---

## v0.22
### Major Features
- **Configuration Service**: Dynamic configuration management (#332, #334, #335)
- **Prompt Management**: Dynamic prompt loading and CLI commands (#338)
- **Agent Management**: Enhanced agent configuration system

### Infrastructure Changes
- Removed template directory (moved to separate repository) (#336)
- Enhanced configuration initialization (#335)
- Added config reload handler mechanism (#334)

---

## v0.21
### New Features
- **Librarian Service**: Document processing and management (#304, #305, #307, #310, #311)
- **Mistral AI Support**: Complete Mistral API integration including OCR (#313, #326)
- **LM Studio Integration**: Added LM Studio LLM hosting support (#323, #328)
- **PDF OCR**: Separate PDF OCR package with Tesseract support (#324)
- **Cassandra Integration**: Added Cassandra auth with SSL support (#318)

### Cloud & Infrastructure
- **Azure AKS**: Azure Kubernetes Service integration (#317, #319)
- **AWS Bedrock**: Inference profiles support (#314)
- **FastEmbed**: Enabled FastEmbed component (#316)

### API Improvements
- **Pulsar API Key**: Added API key support (#308)
- **Async/Sync Fixes**: Resolved async/sync loading issues (#315)
- **GraphRAG & DocRAG**: Enhanced parameters and path hops (#312)

### Bug Fixes
- Fixed broken setup.py (#320)
- Fixed async send typos (#322)
- Fixed container build issues (#325)
- Fixed missing OpenAI symbol and base URL specification (#330)
- Fixed Bedrock integration issues (#331)

