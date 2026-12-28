---
title: CLI
nav_order: 1
has_children: true
parent: Reference
review_date: 2026-12-07
---

# TrustGraph CLI Documentation

The TrustGraph Command Line Interface (CLI) provides comprehensive command-line access to all TrustGraph services. These tools wrap the REST and WebSocket APIs to provide convenient, scriptable access to TrustGraph functionality.

## Installation

The CLI tools are installed as part of the `trustgraph-cli` package:

```bash
pip install trustgraph-cli
```

> [!NOTE]
> The CLI version should match the version of TrustGraph being deployed. 

## Global Options

Most CLI commands support these common options:

- `-u, --api-url URL`: TrustGraph API URL (default: `$TRUSTGRAPH_URL` or `http://localhost:8088/`)
- `-t, --token TOKEN`: Authentication token (default: `$TRUSTGRAPH_TOKEN`)
- `-w, --workspace WORKSPACE`: Workspace identifier (default: `$TRUSTGRAPH_WORKSPACE` or `default`)
- `-C, --collection COLLECTION`: Collection identifier (default: `default`)
- `-f, --flow-id FLOW`: Flow identifier (default: `default`)

## Command Categories

### System Administration & Configuration

**System Setup:**
- [`tg-init-trustgraph`](tg-init-trustgraph) - Initialize Pulsar with TrustGraph configuration
- [`tg-show-config`](tg-show-config) - Display current system configuration

**Configuration Items:**
- [`tg-list-config-items`](tg-list-config-items) - List configuration items
- [`tg-get-config-item`](tg-get-config-item) - Retrieve a configuration item
- [`tg-put-config-item`](tg-put-config-item) - Create or update a configuration item
- [`tg-delete-config-item`](tg-delete-config-item) - Delete a configuration item

**Token Management:**
- [`tg-set-token-costs`](tg-set-token-costs) - Configure model token costs
- [`tg-show-token-costs`](tg-show-token-costs) - Display token cost configuration
- [`tg-show-token-rate`](tg-show-token-rate) - Show token usage rates

**Prompt Management:**
- [`tg-set-prompt`](tg-set-prompt) - Configure prompt templates and system prompts
- [`tg-show-prompts`](tg-show-prompts) - Display configured prompt templates

### Flow Management

**Flow Operations:**
- [`tg-start-flow`](tg-start-flow) - Start a processing flow
- [`tg-stop-flow`](tg-stop-flow) - Stop a running flow
- [`tg-show-flows`](tg-show-flows) - List all configured flows
- [`tg-show-consumer-state`](tg-show-consumer-state) - Show consumer running states (replaces `tg-show-flow-state`)

**Flow Blueprint Management:**
- [`tg-put-flow-blueprint`](tg-put-flow-blueprint) - Upload/update flow blueprint definition
- [`tg-get-flow-blueprint`](tg-get-flow-blueprint) - Retrieve flow blueprint definition
- [`tg-delete-flow-blueprint`](tg-delete-flow-blueprint) - Remove flow blueprint definition
- [`tg-show-flow-blueprints`](tg-show-flow-blueprints) - List available flow blueprints

### Knowledge Graph Management

**Knowledge Core Operations:**
- [`tg-load-kg-core`](tg-load-kg-core) - Load knowledge core into processing
- [`tg-put-kg-core`](tg-put-kg-core) - Store knowledge core in system
- [`tg-get-kg-core`](tg-get-kg-core) - Retrieve knowledge core
- [`tg-delete-kg-core`](tg-delete-kg-core) - Remove knowledge core
- [`tg-unload-kg-core`](tg-unload-kg-core) - Unload knowledge core from processing
- [`tg-show-kg-cores`](tg-show-kg-cores) - List available knowledge cores

**Document Embeddings Core Operations:**
- [`tg-get-de-core`](tg-get-de-core) - Fetch document embeddings core to local file
- [`tg-put-de-core`](tg-put-de-core) - Load document embeddings core from local file

**Workspace Export/Import:**
- [`tg-export-workspace`](tg-export-workspace) - Export workspace state as a portable `.tgx` bundle
- [`tg-import-workspace`](tg-import-workspace) - Import a `.tgx` bundle into a deployment
- [`tg-export-workspace-config`](tg-export-workspace-config) - Export workspace configuration to JSON
- [`tg-import-workspace-config`](tg-import-workspace-config) - Import workspace configuration from JSON

**Ontology Management:**
- [`tg-put-ontology`](tg-put-ontology) - Load an ontology from file (Turtle, RDF/XML, N-Triples, or JSON-LD)
- [`tg-get-ontology`](tg-get-ontology) - Retrieve a loaded ontology with optional format conversion
- [`tg-delete-ontology`](tg-delete-ontology) - Delete a loaded ontology
- [`tg-list-ontologies`](tg-list-ontologies) - List loaded ontologies and their status
- [`tg-invoke-ontology-subset`](tg-invoke-ontology-subset) - Select relevant ontology subset for given text

**Graph Data Operations:**
- [`tg-show-graph`](tg-show-graph) - Dump graph triples (streaming)
- [`tg-query-graph`](tg-query-graph) - Pattern-matching graph queries
- [`tg-graph-to-turtle`](tg-graph-to-turtle) - Export graph to Turtle format (RDF-star)
- [`tg-load-turtle`](tg-load-turtle) - Import triples from Turtle files
- [`tg-write-triples`](tg-write-triples) - Write triples from N-Triples on stdin
- [`tg-delete-triples`](tg-delete-triples) - Delete triples by pattern (subject/predicate/object wildcards)
- [`tg-list-named-graphs`](tg-list-named-graphs) - List named graphs and their current versions

**Graph Versioning:**
- [`tg-bump-graph-version`](tg-bump-graph-version) - Create a new version for a named graph
- [`tg-list-graph-versions`](tg-list-graph-versions) - Show version history for a named graph
- [`tg-describe-graph-version`](tg-describe-graph-version) - Set a description on a graph version
- [`tg-label-graph-version`](tg-label-graph-version) - Set a symbolic name on a graph version
- [`tg-revert-graph`](tg-revert-graph) - Restore a named graph to a previous version
- [`tg-diff-graph`](tg-diff-graph) - Show added/removed triples between two versions
- [`tg-purge-graph-history`](tg-purge-graph-history) - Purge version history older than a cutoff
- [`tg-sync-triples`](tg-sync-triples) - Diff-load triples from RDF files into a named graph
- [`tg-sync-knowledge`](tg-sync-knowledge) - Sync triples and entity contexts from RDF files

### Document Processing & Library Management

**Document Loading:**
- [`tg-load-sample-documents`](tg-load-sample-documents) - Load sample documents for testing

**Library Management:**
- [`tg-add-library-document`](tg-add-library-document) - Add documents to library
- [`tg-show-library-documents`](tg-show-library-documents) - List documents in library
- [`tg-remove-library-document`](tg-remove-library-document) - Remove documents from library
- [`tg-start-library-processing`](tg-start-library-processing) - Start processing library documents
- [`tg-stop-library-processing`](tg-stop-library-processing) - Stop library document processing
- [`tg-show-library-processing`](tg-show-library-processing) - Show library processing status
- [`tg-get-document-content`](tg-get-document-content) - Retrieve document content by ID

**Document Embeddings:**
- [`tg-load-doc-embeds`](tg-load-doc-embeds) - Load document embeddings
- [`tg-save-doc-embeds`](tg-save-doc-embeds) - Save document embeddings

### AI Services & Agent Interaction

**Query & Interaction:**
- [`tg-invoke-agent`](tg-invoke-agent) - Interactive agent Q&A via WebSocket
- [`tg-invoke-llm`](tg-invoke-llm) - Direct LLM text completion
- [`tg-invoke-prompt`](tg-invoke-prompt) - Use configured prompt templates
- [`tg-invoke-document-rag`](tg-invoke-document-rag) - Document-based RAG queries
- [`tg-invoke-graph-rag`](tg-invoke-graph-rag) - Graph-based RAG queries
- [`tg-invoke-nlp-query`](tg-invoke-nlp-query) - Convert natural language to GraphQL
- [`tg-invoke-structured-query`](tg-invoke-structured-query) - Execute queries against structured data
- [`tg-invoke-rows-query`](tg-invoke-rows-query) - Query structured data rows
- [`tg-invoke-sparql-query`](tg-invoke-sparql-query) - Execute SPARQL queries against the knowledge graph
- [`tg-invoke-nl-sparql`](tg-invoke-nl-sparql) - Translate natural language to SPARQL with entity resolution
- [`tg-invoke-sparql-nl-query`](tg-invoke-sparql-nl-query) - Answer natural language questions via SPARQL (translate and execute)
- [`tg-invoke-multihop-rag`](tg-invoke-multihop-rag) - Multi-hop iterative RAG with reflection
- [`tg-invoke-graph-diff-rag`](tg-invoke-graph-diff-rag) - Explain changes between graph versions using RAG

**Composable Retrieval Services:**
- [`tg-invoke-concept-extraction`](tg-invoke-concept-extraction) - Extract concepts from a natural language query
- [`tg-invoke-knowledge-retrieval`](tg-invoke-knowledge-retrieval) - Retrieve a ranked subgraph from concepts or entities

**Classification, Decision Scoring & Field Extraction:**
- [`tg-invoke-cloze`](tg-invoke-cloze) - Classify text using a trained cloze model
- [`tg-invoke-decision-scoring`](tg-invoke-decision-scoring) - Score structured decisions using the Laya model
- [`tg-invoke-field-extract`](tg-invoke-field-extract) - Extract fields from text using span-extraction models
- [`tg-list-cloze-models`](tg-list-cloze-models) - List cloze model instances in a workspace
- [`tg-list-models`](tg-list-models) - List available models from the text-completion backend

**Reranking:**
- [`tg-invoke-reranker`](tg-invoke-reranker) - Rerank documents against queries using the cross-encoder service

**Embeddings:**
- [`tg-invoke-embeddings`](tg-invoke-embeddings) - Convert text to vector embeddings
- [`tg-invoke-graph-embeddings`](tg-invoke-graph-embeddings) - Search graph entities by similarity
- [`tg-invoke-document-embeddings`](tg-invoke-document-embeddings) - Search document chunks by similarity
- [`tg-invoke-row-embeddings`](tg-invoke-row-embeddings) - Search structured data rows by similarity

**Agent Tool Management:**
- [`tg-set-tool`](tg-set-tool) - Configure agent tools (knowledge-query, structured-query, row-embeddings-query, text-completion, mcp-tool, prompt)
- [`tg-show-tools`](tg-show-tools) - List available agent tools
- [`tg-delete-tool`](tg-delete-tool) - Remove agent tool configurations

**MCP Tool Management:**
- [`tg-set-mcp-tool`](tg-set-mcp-tool) - Configure MCP (Model Context Protocol) tools
- [`tg-show-mcp-tools`](tg-show-mcp-tools) - List MCP tool configurations
- [`tg-delete-mcp-tool`](tg-delete-mcp-tool) - Remove MCP tool configurations
- [`tg-invoke-mcp-tool`](tg-invoke-mcp-tool) - Test and execute MCP tools directly

**Prompt Management:**
- [`tg-set-prompt`](tg-set-prompt) - Configure prompt templates
- [`tg-show-prompts`](tg-show-prompts) - List configured prompts

### Execution Orchestration

**Orchestrator & Planner:**
- [`tg-invoke-orchestrator`](tg-invoke-orchestrator) - Run an execution workflow (plan-execute, execute-plan, or execute-workflow)
- [`tg-invoke-planner`](tg-invoke-planner) - Generate an execution plan from a natural language goal
- [`tg-invoke-action`](tg-invoke-action) - Invoke an action worker with a capability and typed artifacts
- [`tg-show-actions`](tg-show-actions) - List registered action handlers and their port definitions

**Pipeline Services:**
- [`tg-invoke-document-decode`](tg-invoke-document-decode) - Decode a document via docling
- [`tg-invoke-chunk`](tg-invoke-chunk) - Chunk a document via the chunker service
- [`tg-invoke-extraction`](tg-invoke-extraction) - Extract triples and entity contexts from text
- [`tg-invoke-query-formulation`](tg-invoke-query-formulation) - Translate a question to a QuerySpec against a schema

**Policy & Verification:**
- [`tg-invoke-policy`](tg-invoke-policy) - Evaluate an execution policy checkpoint
- [`tg-invoke-verification`](tg-invoke-verification) - Verify an artifact against an expected type

**Execution Config — Policy Rules:**
- [`tg-list-policy-rules`](tg-list-policy-rules) - List execution policy rules
- [`tg-get-policy-rule`](tg-get-policy-rule) - Retrieve a policy rule (label and Turtle)
- [`tg-put-policy-rule`](tg-put-policy-rule) - Load a policy rule from a Turtle file
- [`tg-delete-policy-rule`](tg-delete-policy-rule) - Delete a policy rule

**Execution Config — Capabilities:**
- [`tg-list-capabilities`](tg-list-capabilities) - List capabilities
- [`tg-get-capability`](tg-get-capability) - Retrieve a capability definition
- [`tg-put-capability`](tg-put-capability) - Create or update a capability
- [`tg-delete-capability`](tg-delete-capability) - Delete a capability

**Execution Config — Schemas:**
- [`tg-list-schemas`](tg-list-schemas) - List schemas
- [`tg-get-schema`](tg-get-schema) - Retrieve a schema
- [`tg-put-schema`](tg-put-schema) - Create or update a schema
- [`tg-delete-schema`](tg-delete-schema) - Delete a schema

**Execution Config — Remote Actions:**
- [`tg-list-remote-actions`](tg-list-remote-actions) - List remote action registrations
- [`tg-get-remote-action`](tg-get-remote-action) - Retrieve a remote action
- [`tg-put-remote-action`](tg-put-remote-action) - Create or update a remote action
- [`tg-delete-remote-action`](tg-delete-remote-action) - Delete a remote action

### Explainability & Provenance

- [`tg-list-explain-traces`](tg-list-explain-traces) - List explainability sessions (GraphRAG, DocRAG, Agent)
- [`tg-show-explain-trace`](tg-show-explain-trace) - Show full reasoning trace for a session
- [`tg-show-extraction-provenance`](tg-show-extraction-provenance) - Show document extraction provenance hierarchy

### Identity & Access Management (IAM)

**Bootstrap & Authentication:**
- [`tg-bootstrap-iam`](tg-bootstrap-iam) - Bootstrap the IAM service and obtain the initial admin API key
- [`tg-login`](tg-login) - Log in with username and password to obtain a JWT
- [`tg-whoami`](tg-whoami) - Show the authenticated caller's own user record
- [`tg-change-password`](tg-change-password) - Change your own password

**User Management:**
- [`tg-create-user`](tg-create-user) - Create a user in the caller's workspace
- [`tg-list-users`](tg-list-users) - List users in the caller's workspace
- [`tg-update-user`](tg-update-user) - Update a user's profile fields
- [`tg-disable-user`](tg-disable-user) - Disable a user and revoke their API keys
- [`tg-enable-user`](tg-enable-user) - Re-enable a previously disabled user
- [`tg-delete-user`](tg-delete-user) - Delete a user permanently
- [`tg-reset-password`](tg-reset-password) - Admin: reset another user's password

**API Key Management:**
- [`tg-create-api-key`](tg-create-api-key) - Create an API key for a user
- [`tg-list-api-keys`](tg-list-api-keys) - List API keys for a user
- [`tg-revoke-api-key`](tg-revoke-api-key) - Revoke an API key

**Workspace Management:**
- [`tg-list-workspaces`](tg-list-workspaces) - List workspaces (admin)
- [`tg-list-my-workspaces`](tg-list-my-workspaces) - List workspaces the current user has access to
- [`tg-create-workspace`](tg-create-workspace) - Create a workspace (admin)

**Token Minting:**
- [`tg-mint-token`](tg-mint-token) - Mint a JWT with custom user context (admin)

### System Monitoring & Debugging

**System Status:**
- [`tg-verify-system-status`](tg-verify-system-status) - Verify system health with comprehensive checks
- [`tg-show-processor-state`](tg-show-processor-state) - Show processing component states

**Debugging & Monitoring:**
- [`tg-dump-msgpack`](tg-dump-msgpack) - Dump MessagePack data for debugging
- [`tg-dump-queues`](tg-dump-queues) - Monitor multiple pub/sub queues for debugging
- [`tg-monitor-prompts`](tg-monitor-prompts) - Monitor prompt request/response queues with timing

## Quick Start Examples

### Basic Document Processing
```bash
# Start a flow
tg-start-flow --flow-id my-flow --blueprint-name document-processing

# Add a document to the library and process it
tg-add-library-document -f my-flow document.pdf
tg-start-library-processing -f my-flow

# Query the knowledge
tg-invoke-graph-rag -f my-flow -q "What is the document about?"
```

### Knowledge Management
```bash
# List available knowledge cores
tg-show-kg-cores

# Load a knowledge core into a flow
tg-load-kg-core --flow-id my-flow --kg-core-id my-knowledge

# Query the knowledge graph
tg-show-graph --limit 100
```

### Flow Management
```bash
# Show available flow blueprints
tg-show-flow-blueprints

# Show running flows
tg-show-flows

# Stop a flow
tg-stop-flow --flow-id my-flow
```

## Environment Variables

- `TRUSTGRAPH_URL`: Default API URL for all commands
- `TRUSTGRAPH_TOKEN`: Authentication token
- `TRUSTGRAPH_WORKSPACE`: Default workspace identifier
- `TRUSTGRAPH_COLLECTION`: Default collection identifier

## Authentication

CLI commands inherit authentication from the environment or API configuration. See the main TrustGraph documentation for authentication setup.

## Error Handling

All CLI commands provide:
- Consistent error reporting
- Exit codes (0 for success, non-zero for errors)
- Detailed error messages for troubleshooting
- Retry logic for network operations where appropriate

## Related Documentation

- [TrustGraph WebSocket Guide](../apis/websocket.html)
- [TrustGraph Pub/Sub Messaging](../apis/pulsar)
