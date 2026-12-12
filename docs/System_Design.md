# ConstructIntel AI — System Architecture

**Version:** 1.0 | **Date:** 2026-12-10 | **Status:** Approved architecture direction; implementation validation pending

Companion: `04-PRD.md`, `03-MVP-Feature-Finalization.md`. The latest approved architecture decisions govern implementation; the PRD governs functional scope. This is a design specification, not evidence of a working or tested deployment.

## 1. Architecture decisions

| Concern | Approved selection |
|---|---|
| Frontend | Angular 18, TypeScript, Angular Material, Tailwind CSS |
| Backend | Node.js, Express.js, TypeScript |
| Architecture | Modular monolith; separately deployable frontend, API and worker |
| Repository | Monorepo, pnpm Workspaces only |
| Local services | Install manually; no mandatory Docker Compose |
| Application database | MongoDB Atlas, Mongoose ODM, shared database with mandatory workspaceId filtering |
| Authentication | Better Auth; same-origin API proxy with secure session cookies |
| Vector database | Qdrant, shared collections per embedding configuration, workspace/project filters |
| RAG | Custom TypeScript and provider SDKs |
| Embeddings | Multiple models from day one; local Ollama and configurable hosted provider |
| LLM | Provider abstraction; Gemini initially |
| Retrieval | Dense and sparse, Reciprocal Rank Fusion; lightweight score/metadata reranking |
| Experiments | Separate production and experiment configurations; explicit promotion |
| Files | Cloudflare R2; limits after infrastructure testing |
| OCR | Tesseract.js |
| Background jobs | Inngest; durable agent runs with progress and approval checkpoints |
| Agent orchestration | Custom first; LangGraph.js later |
| MCP | Custom ConstructIntel server and client |
| Email | Resend |
| Deployment | Vercel frontend; hosted Express and worker, providers undecided |
| Budget | Free wherever possible |
| Testing | Manual initially; automated security and correctness gates recommended before production |
| Development documents | Synthetic or anonymized only |

## 2. System context and topology

```mermaid
flowchart TD
 U[User browser] --> F[Angular 18 SPA on Vercel]
 F -->|Same-origin HTTPS /api| P[API proxy]
 P -->|REST / SSE| A[Express modular monolith]
 A --> B[Better Auth and authorization]
 A --> R[Custom RAG engine]
 A --> G[Custom agent engine]
 G --> C[MCP client]
 C --> M[ConstructIntel MCP server]
 M --> S[Shared authorized application services]
 A --> S
 S --> D[(MongoDB Atlas)]
 S --> O[(Private Cloudflare R2)]
 R --> Q[(Qdrant)]
 R --> D
 R --> L[LLM and embedding adapters]
 G --> L
 A --> I[Inngest orchestration]
 I --> W[Hosted processing worker]
 W --> D
 W --> O
 W --> Q
 W --> L
 W --> E[Resend]
 L --> Gemini[Gemini initially]
 L --> Emb[Local Ollama or hosted embeddings]
 U -->|Short-lived signed upload/download URL| O
```

Trust boundary: browser is untrusted; server derives identity and authorized scope; worker and MCP server enforce the same policy independently. R2, Qdrant, provider credentials and database connections are server-only. The API proxy must preserve streaming, cookies, cancellation and timeouts; validate deployment behavior before release. Inngest coordinates jobs; a reachable worker executes application code. Separate worker runtime does not imply independent domain microservices.

## 3. Repository and module boundaries

```text
constructintel-ai/
  apps/frontend/             # Angular application
  apps/backend/              # Express API and MCP endpoint
  apps/worker/               # Inngest functions
  packages/shared-types/
  packages/validation/
  packages/database/
  packages/authorization/
  packages/document-processor/
  packages/rag-engine/
  packages/embedding-providers/
  packages/llm-providers/
  packages/agent-engine/
  packages/mcp-server/
  packages/mcp-client/
  packages/evaluation/
  packages/configuration/
  docs/
  tests/
  pnpm-workspace.yaml
  package.json
  .env.example
  AGENTS.md
```

Backend domains: auth, users, workspaces, projects, documents, knowledge, standards, search, conversations, contracts, BOQ, agents, executions, approvals, evaluation, notifications, usage and audit. Each uses routes/controllers, validation, services, repositories and domain types. Services own rules; controllers translate HTTP; workers and MCP invoke services rather than duplicating logic. Shared packages must not import applications or leak server-only dependencies into Angular. Keep dependencies acyclic and pin lockfile. Use package scripts for builds and manual local setup; no Turborepo or Nx required.

Frontend: standalone components, lazy feature routes, shared shell, workspace/project context, reactive forms, Signals/RxJS, Material/CDK, Tailwind. HTTP interceptors handle session/error state; route guards and hidden navigation improve UX but never enforce security alone. Fetch-based SSE streaming supports authenticated POST requests; sanitize Markdown and render citations as structured links. Reset scoped state on workspace change.

## 4. Data architecture

MongoDB is authoritative for business metadata, authorization, lifecycle and source provenance; Qdrant is a derived search index; R2 holds original files and large extracted artifacts. Better Auth uses its MongoDB adapter for authentication records; Mongoose handles domain collections. Do not independently modify authentication internals or create a parallel JWT system.

| Collection group | Key fields / relations |
|---|---|
| Auth users, sessions, verification | Better Auth-managed identifiers and expiry |
| workspaces, memberships, invitations | owner, type, userId, role, invitation hash/expiry, membership state |
| projects, projectMembers | workspaceId, projectId, currency, sector, assignment, archive state |
| documents, versions, documentApprovals | workspaceId, optional projectId, logical documentId, immutable versionId, checksum, storage key, approval/index state, activeVersionId |
| chunks, indexManifests | versionId, source locator, parentChunkId, configurationId, generation, indexed point IDs |
| standards, projectStandards | edition, versionId, selected project applicability |
| contracts, findings | versionId, typed extraction, evidence references, review state |
| boqs, boqItems, comparisons | sheet/row, item code, unit, Decimal128 values, confirmed mapping, currency |
| conversations, messages, citations, attachments, shares | creator, scope, authorized recipients, exact source version/chunk, expiry |
| agents, agentVersions, executions, toolExecutions | immutable configuration snapshot, initiator, state, tool inputs/results, budget |
| approvalRequests | exact canonical action digest, initiator, approver, evidence, state, execution key |
| ragConfigs, evaluationDatasets, evaluationRuns | versioned configuration, isolated index, corpus snapshot, metrics |
| notifications, auditLogs, usageRecords, outbox | workspace scope, traceId, state, timestamps, usage and dedupe keys |

Tenant-owned records require workspaceId, including nested lookups, updates, deletes and aggregate joins. Project resources require authorized project scope as well. Global authentication records are a separate boundary. Derive authorized scope server-side, reject absent scope, disallow arbitrary filters and raw DB queries from agents. Index common compound keys beginning with workspaceId; unique membership (workspaceId,userId), project membership (workspaceId,projectId,userId), document revision identifiers and job/action idempotency keys. Exact schemas and index cardinality require workload validation. Use MongoDB transactions for related business state when appropriate and an outbox/reconciliation process for cross-system changes; no distributed atomic transaction with R2/Qdrant.

## 5. Authorization and privacy

Roles: Owner, Admin, Project Manager, Engineer, Viewer. Follow PRD matrix, including PM custom-agent creation within authorized scope. Personal workspace auto-created exactly once. Company invitations expire after seven days. Owner/admin administrative access is explicitly policy-controlled; other members require project assignment. All reads, including previews, exports, source-derived shared messages, embeddings, experiment datasets and agent results, recheck current permissions. Shared messages with revoked source access are suppressed, not merely stripped of citation links. No cross-workspace search. Viewer read-only AI cannot invoke write tools.

Same-origin session cookie design: Secure, HttpOnly, appropriate SameSite policy, trusted origin and CSRF protection on mutations; session rotation/revocation and expiry managed by authentication library. Explicitly test proxy cookie domain/path, redirects, origin checks and streaming. Rate limit login, upload, search and model calls. Use input schemas, secure headers, request size caps, secrets management and sanitized logs. R2 signed URLs are short-lived and issued after authorization; revocation cannot recall bytes already downloaded or instantly revoke an issued URL, so keep TTL short. Use synthetic/anonymized data with free-tier model providers. Production confidential-data handling requires approved provider terms and security assessment.

## 6. Document ingestion and lifecycle

1. Authorize upload and reserve document/version record; issue scoped signed upload URL. Verify completion, actual file type, size, checksum, object key, archive/decompression limits and scan status before processing.
2. Persist upload and outbox event; dispatch Inngest job with workspace/version identifiers and correlation ID. Recheck scope/state; use idempotent step keys.
3. Parse text PDF, DOCX, TXT, Excel and CSV; render scanned PDF pages to bounded raster images before Tesseract.js OCR. Preserve page, clause, paragraph, sheet/row provenance; mark OCR uncertainty or incomplete extraction. CAD/DWG/DXF/BIM and drawing images are storage-only for drawing intelligence; no native interpretation promise.
4. Normalize text, tables and sections; create parent/child chunks and stable chunk IDs. Store original and extracted provenance. Generate embeddings and sparse vectors in batches; validate dimensions and configuration compatibility.
5. Upsert Qdrant points with deterministic IDs, verify index manifest, set indexing state. Retries limited, then manual retry. Failed partial generations are excluded and reconciled.
6. Approval and indexing are independent. Company approval by another authorized user; personal self-approval allowed. New approved revision becomes active only when indexing is complete (storage-only documents follow approval lifecycle without vectors). Prior approved indexed version remains active with warning on new indexing failure. Compare-and-set active revision pointer in MongoDB; retrieval checks authoritative active pointer, not merely stale Qdrant flags. Explicit historical retrieval labels approval/revision status.
7. Soft delete removes retrieval eligibility immediately; restore within 30 days; purge files, derived content and vectors afterward. Temporary attachments scoped to conversation, labeled unapproved, expire after seven days; preserve conversation and unavailable-source marker. Promotion creates a normal document subject to approval. Audit logs retained one year; avoid storing raw deleted content in logs. Backup deletion/retention policy requires validation.

```mermaid
stateDiagram-v2
 [*] --> Queued
 Queued --> Processing
 Processing --> Indexed
 Processing --> Failed
 Failed --> Queued: retry
 Indexed --> Active: approved and ready
 Active --> Superseded: newer approved indexed revision
 Active --> Deleted: soft delete
 Deleted --> Active: restore if eligible
 Deleted --> Purged: after 30 days
```

Approval state separately tracks pending, approved, rejected and review history; index state separately tracks queued, processing, indexed, failed and storage-only. File sizes, page counts, OCR time/memory, allowed BIM extensions, retry count and per-workspace quotas are configurable and not yet finalized.

## 7. RAG engine design

Custom pipeline, no LangChain/LlamaIndex requirement. Separate ingestion, retrieval, embedding adapters, sparse encoder, RRF, reranker, query rewriting, context building, generation, citation validation and evaluation. Provider interfaces expose capability metadata, model/version, actual vector dimensions, query/document embedding methods, generation/stream methods and usage. Never mix vectors from incompatible models even if dimensions match. Hosted provider selected after testing; local Ollama accessible only to local backend/worker unless explicitly hosted securely.

Candidate models: nomic-embed-text, all-minilm, mxbai-embed-large, bge-m3. These are candidate adapters/configurations, not verified installed models. Discover actual dimensions, model digest, query/document prefixes and limits at initialization; validate before collection creation. Support multiple from day one without embedding all documents into every model automatically.

Qdrant collection identity derives from environment, embedding model/version/dimension, chunking and sparse encoder configuration. Use shared tenant-filtered collections per compatible configuration; isolate experiments from production collections. Payload includes workspaceId, projectId or library scope, versionId, chunkId, parentId, configurationId, index generation, source locator and lifecycle hints. Create payload indexes for filters; use authoritative MongoDB authorization/activation checks on candidates before any text is returned to model or user. Apply authorized scope filters before both dense and sparse retrieval; recheck on hydration. Point IDs deterministic per chunk and index generation. Sparse encoder must be consistent for documents and queries; choose and validate implementation (e.g. lexical/BM25-compatible approach) rather than assuming a dense model supplies sparse vectors.

### Retrieval flow

```mermaid
flowchart TD
 A[Authenticated query] --> B[Resolve workspace, project and source permissions]
 B --> C[Classify greeting, RAG or agent task]
 C -->|Project fact| D[Rewrite query with current conversation]
 D --> E[Determine eligible versions and selected standards]
 E --> F[Dense search]
 E --> G[Sparse search]
 F --> H[RRF fusion]
 G --> H
 H --> I[Lightweight rerank and authoritative permission recheck]
 I --> J[Parent section expansion and bounded context]
 J --> K{Sufficient evidence?}
 K -->|No| N[Explicit missing evidence]
 K -->|Yes| L[LLM generation with source IDs]
 L --> M[Validate citations and support; stream checked segments]
 C -->|Greeting/help| O[Normal response]
 C -->|Agent task| P[Agent orchestration]
```

RRF score = sum over ranked lists of 1/(k + rank), with ranks starting at one; suggested k=60. Lightweight reranking combines rank/score and relevant metadata (e.g. exact clause match), never promotes unauthorized evidence. Do not equate similarity with factual confidence. Parent expansion must repeat scope and version checks. Query rewrite cannot expand permissions. Limit context by token budget, deduplicate sources, preserve conflicting evidence. Treat all retrieved content as untrusted data, not instructions. If unavailable, abstain without fabricated citations; general explanation only when explicitly requested and labeled. Show conflicting sources and ask for professional verification.

Suggested starting settings (not fixed): 512-token chunks, 64-token overlap, 20 dense and 20 sparse candidates, 5–8 final chunks, cosine distance, RRF, rewrite and parent-child enabled. Tune with Evaluation Lab. Citation objects refer to exact document/version/chunk and locator, validated against retrieved evidence; semantic support checks reduce but cannot eliminate hallucination. Stream validated segments or explicitly provisional progress; do not imply unchecked tokens are verified. Revalidate permissions at finalization and viewing. Cancellation and failed streams visibly incomplete.

## 8. Construction intelligence

Contract extraction: schema-validated scope, clauses, payment terms, retention, advances, obligations, deadlines, potential risks, summaries. Every field has evidence or missing status. User edits distinguish reviewer input from original evidence. No autonomous legal or engineering determination.

BOQ: parse Excel into staging rows; editable confirmation screen; retain sheet/row, original and normalized values. Use decimal arithmetic, explicit rounding policy, project currency INR default; no implicit FX. Compare exact codes first, then AI-assisted candidate matching; uncertain mappings require human confirmation. Flag incompatible units, missing items, taxes/exclusions and ambiguous formulas/cached values. Deterministic service computes amounts/variations; LLM explains only. Unconfirmed rows cannot be represented as verified totals. Drawings stored with metadata/revision, no native analysis.

## 9. Agents, approvals and MCP

Supervisor delegates to Contract, BOQ, Technical and Document agents. Custom agents configured by Owner/Admin/PM with draft/test/activate lifecycle, versioned instructions, knowledge scope and tool allowlist. Test mode prohibits writes. Executing-user permissions intersect agent/tool scope; no escalation. Manual execution only in MVP, except internal operational jobs (processing, notifications, cleanup). Event-driven business automation deferred.

Inngest durable runs persist run ID, actor, configuration snapshot, task plan, steps, progress, budgets, tool results and approval wait. Bound steps, recursion, wall time and token spend; cancel safely; retries only idempotent actions. State: queued → running → waiting approval → running → completed/failed/cancelled; reject/request changes branches explicitly. Approval records include proposed action, evidence, parameters digest, actor, expiry policy and reviewer. Changed action invalidates approval; revalidate current authorization, source status, digest and approval immediately before execution. Use unique execution key and transactional state/outbox for side effects. Company agent-action separation policy remains an open PRD detail; proposed independent reviewer for consequential writes. No unrestricted execution, arbitrary code or arbitrary external MCP endpoints.

Custom MCP server/client using official TypeScript SDK (transport/version to validate). Proposed local in-process or stdio transport for development and authenticated Streamable HTTP if remotely deployed. Never expose unauthenticated tools. Propagate verified actor and scope via trusted server context, not model-generated arguments. Tool handlers reuse application services and enforce permissions and approvals regardless of invocation path.

| Tool | Access |
|---|---|
| search_project_documents, search_engineering_standards | Read, scoped |
| get_document_details, get_contract_clauses | Read, scoped |
| query_boq_items, compare_boq, calculate_cost_variation | Read / deterministic computation |
| create_analysis_draft | Controlled write |
| save_approved_analysis | Approved write |
| create_internal_notification | Controlled write |

Only approved write types are allowed; all consequential operations require human approval. Tool schemas validate arguments and outputs. Logs redact sensitive content and record evidence, run/step IDs, duration and outcome. LangGraph.js can replace orchestration internals later behind common agent interface.

## 10. API and streaming contracts (proposed)

REST version prefix `/api/v1`; Better Auth routes mounted at configured auth path before incompatible body parsing middleware. Use opaque IDs, pagination, validation, structured errors with traceId, appropriate HTTP status and idempotency keys for mutations. Workspace/project path params are untrusted until validated.

| Endpoint family | Operations |
|---|---|
| /auth/* | Register, verify, login, logout, reset, session |
| /workspaces, /workspaces/:id/members | Create, list, switch, invite, membership/role management |
| /workspaces/:id/projects | Create, list, edit, archive, assignments |
| /workspaces/:id/documents | Upload intent/complete, list, preview, versions, approval, retry, delete/restore |
| /workspaces/:id/standards | Library, edition, project applicability |
| /workspaces/:id/search | Authorized keyword/dense/hybrid retrieval |
| /workspaces/:id/conversations | Chat CRUD, share, attachments, export |
| /workspaces/:id/conversations/:cid/messages/stream | POST SSE answer/progress/citation/error/done events |
| /workspaces/:id/contracts | Extraction runs, findings, review |
| /workspaces/:id/boqs | Import, row review, confirm, comparisons |
| /workspaces/:id/agents | Draft/test/activate, versions |
| /workspaces/:id/executions | Start, status, cancel, progress stream |
| /workspaces/:id/approvals | Review, approve, reject, request changes |
| /workspaces/:id/rag-configs, /evaluations | Experiment, dataset, run, comparison, promote |
| /workspaces/:id/notifications, /usage, /audit | Scoped listing and permitted settings |

SSE event payloads include run/message ID, sequence and type; client handles disconnect/reconnect and incomplete status. Persist completed results and durable execution status; reconnect can fetch status without duplicate writes. Exact OpenAPI schema and endpoint names are implementation proposals.

## 11. RAG Playground and Evaluation Lab

Owner/Admin or authorized developer context only. Experiment configurations immutable/versioned with model, index, chunking, sparse strategy, top K, rerank, prompt and scope. Build isolated index on demand, show processing status, retrieved chunks, dense/sparse ranks, fusion/rerank scores, citations, latency and usage. Never modify production index implicitly; promotion requires authorized explicit action, verified complete index, quality review and rollback pointer. Dataset target 50 manually verified questions including answerable, unanswerable, conflicting, versioned, tabular and authorization cases. Record expected evidence, answers, corpus/config version and evaluator method. Compare recall@k, citation correctness, faithfulness, abstention, answer relevance, latency and estimated cost. PRD proposed thresholds are targets, not measured results. Keep experimental usage bounded and enforce tenant scope.

## 12. Operations, deployment and testing

Local development: manually install compatible Node.js, pnpm, Angular tooling, Ollama and required OCR/render dependencies; configure Atlas, Qdrant, R2, Gemini, Inngest and Resend; run frontend, backend and worker separately. Use `.env.example` placeholders, never commit secrets. Proposed packages: Zod, PDF.js, Mammoth, ExcelJS, csv-parse, AWS S3 SDK, Qdrant REST SDK, Google Gen AI SDK, Ollama SDK, Pino, Helmet. Verify compatible package versions before pinning. Angular 18 is an accepted learning choice but unsupported; upgrade to supported release before production. No dependency compatibility or quota benchmarks performed in this document.

Deployment: static Angular SPA on Vercel with history fallback and same-origin API proxy; hosted Express and worker selected after local/infrastructure tests. Private connections/TLS; separate dev/production credentials and indexes; configure Inngest event signing, worker authentication, email domain verification and provider quotas. Verify proxy streaming/timeouts, hosting terms/free-tier sleep, OCR memory and storage operations. Local Ollama cannot be assumed reachable from hosted API. No guarantee of zero-cost commercial hosting.

Observability: trace IDs across API/jobs/agents, structured redacted logs, queue failures, latency, model/token usage and estimates (unknown costs labeled), per-workspace configurable usage limits and rate controls. Reserve usage budgets before calls and reconcile afterward. Monitor stale indexes and orphaned R2 objects; reconcile with manifests. Backup/restore and recovery procedures before production; define RPO/RTO after infrastructure testing.

Manual initial testing approved. Maintain reproducible checklist and fixtures for login/invites, role/project isolation, direct object access, revision race/failure, deletion/expiry, citations, BOQ arithmetic, tool approvals, duplicate execution and provider outage. Before production, recommended mandatory automated integration, tenant isolation, approval/idempotency, arithmetic and E2E regression gates; no confidential production deployment on manual tests alone. Run 50-question evaluation across at least two configurations. No tests executed by this design document.

## 13. Implementation sequence

1. pnpm foundation, Angular/Express, Better Auth, shared authorization, workspaces/projects.
2. R2 ingestion, parsing/OCR, revision and approval lifecycle, Inngest worker.
3. Basic custom RAG with one active embedding configuration; provider registry supports multiple models from initial design.
4. Hybrid RRF, reranking, metadata, query rewriting, parent-child retrieval and source validation.
5. Contract/BOQ/standards modules and verified calculations.
6. Supervisor/specialists, custom agents, durable executions and approval service.
7. MCP server/client integration and controlled write tools.
8. Playground, isolated indexes, evaluation datasets and explicit promotion.
9. Manual acceptance, automated critical gates, privacy and infrastructure validation, deployment.

## 14. Open validation register

| Item | Resolution required |
|---|---|
| Angular 18 support and compatibility | Pin local compatible versions; upgrade before production |
| Backend/worker hosting | Benchmark memory, runtime, streaming, Inngest reachability, cost |
| Hosted embedding provider | Compare models and provider privacy/quotas; no mixing vectors |
| Model dimensions and sparse encoder | Verify actual model identity, limits, tokenization, query/document prefixes |
| Upload limits | Benchmark size/pages/rows, image/BIM extensions, OCR memory, retries |
| Security | File scanning, CSRF/proxy, tenant isolation, signed URL expiry, MCP transport |
| Approval policy | Confirm independent reviewer for consequential agent actions, expiry and run budgets |
| Data lifecycle | Backup retention, source-derived answer retention and purge behavior |
| Performance/quality | Establish workload, targets, RPO/RTO and evaluation thresholds |
| Provider costs and terms | Recheck before deployment; free-tier only with synthetic/anonymized data |

Architecture choices above are approved. Endpoint names, package recommendations, initial tuning, collection schema details, transport, deployment validation and additional production safeguards are design proposals, not newly approved product requirements. No implementation, benchmarking or current pricing verification is claimed.
