# ConstructIntel AI — API Design Document

Version 1.0 | 2026-12-10 | Proposed implementation specification for review

Inputs: 04-PRD.md, 05-System-Architecture.md, 06-Lovable-UI-Design-Prompt.md, 07-Database-Design.md. Covers M01–M15. Express + TypeScript REST API, authenticated POST SSE for AI chat, durable Inngest jobs and custom MCP server/client. This is a design specification, not a running API or machine-generated OpenAPI contract.

## 1. API conventions

- Browser uses same-origin `/api/v1` via Vercel proxy to Express; Better Auth mounted separately at `/api/auth/*` (proposed configured base path). Verify pinned adapter routes before coding; do not reimplement auth endpoints. HTTPS in deployment. JSON UTF-8; ISO 8601 UTC dates, opaque string IDs, decimal strings for money/quantity, ISO currency code, no implicit FX. Angular uses HttpClient for REST and fetch for POST SSE. API never trusts supplied actor ID or roles.
- In endpoint tables `W` means `/api/v1/workspaces/{workspaceId}`; braces denote path params. All paths starting with W require authenticated current membership. `P` means `W/projects/{projectId}`. All list endpoints accept `limit` (proposed default 25, max 100), opaque `cursor`, and documented filters. Stable `(createdAt,_id)` or equivalent sort, cursor bound to scope and filter; no arbitrary query expressions. Explicit `sort` allowlist. Pagination metadata `nextCursor`, `hasMore`.
- Success `{ "data": ..., "meta": { "traceId": "..." } }`; lists add cursor metadata. No envelope for 204, file bytes, SSE or Better Auth native routes. Dates/IDs are illustrative. Return 201 for creation, 202 for durable jobs, 200 for reads/updates, 204 where noted. Async response `data:{jobId,status,statusUrl}`; specific generation/execution IDs where appropriate. Never return signed URLs or internal storage keys in list DTOs.
- For state-changing operations validate schema (Zod proposed), scope, role, current revision and business rules before writes. Reject unknown fields. `If-Match: "<rev>"` required on mutable metadata and decision endpoints; respond 412 on mismatch, 428 if missing. Return ETag on resource read/write. `Idempotency-Key` required on create/upload completion/approval/agent and model execution requests; scope by actor+workspace+operation, canonical request hash; same key + same payload returns original result after current authorization; conflicting payload returns 409. Idempotency retention must exceed retry window (TBD). Do not automatically replay expired signed URLs: renew authorized intent instead.
- API schemas and route names are proposals. IDs in examples are symbolic strings; actual domain ID validation uses ObjectId serialization. Size, timeouts, retry limits and quotas are configurable and pending testing. API version changes backward-compatible additions; breaking changes require new major version.

## 2. Authentication, authorization and error contract

Better Auth manages email/password registration, verification, login, logout, reset and session retrieval. Typical endpoints under configured `/api/auth`: POST `/sign-up/email`, POST `/sign-in/email`, POST `/sign-out`, GET `/get-session`, POST `/send-verification-email`, GET `/verify-email`, POST `/request-password-reset`, POST `/reset-password`. Confirm exact routes/payloads with installed Better Auth version; listed as integration targets, not custom domain API routes. Mount auth handler before incompatible body parsers. Registration creates exactly one personal workspace idempotently; reconciliation on first authenticated bootstrap if auth hook fails. Require verified email for domain writes/invite acceptance (proposed require verification for all domain access).

Cookie sessions: Secure/HttpOnly in production, SameSite policy and trusted origin validation; CSRF protection on mutations including upload intents and approval. Same-origin proxy must preserve cookies and streaming. No separate custom JWT system. Authentication middleware derives user; authorization resolves workspace role and current project membership. Non-admin users see assigned projects; Owner/Admin administrative access explicitly enforced. PM creates project and receives assignment. Viewer read-only AI allowed but no write-capable agent runs. Current source access checked on every derived read, not just initial retrieval. Recheck mid-run and on approval/execution. Use 404 for inaccessible direct resource IDs to reduce enumeration; 403 for known scoped role denial. No public conversation sharing.

```json
{
  "error": {
    "code": "DOCUMENT_APPROVER_MUST_DIFFER",
    "message": "A company document must be approved by another authorized user.",
    "details": [],
    "traceId": "trace_001",
    "retryable": false
  }
}
```

| HTTP | Error code examples | Client behavior |
|---|---|---|
| 400 | INVALID_REQUEST, INVALID_CURSOR | correct input |
| 401 | AUTH_REQUIRED, SESSION_EXPIRED | reauthenticate |
| 403 | ROLE_FORBIDDEN, EMAIL_UNVERIFIED, TOOL_NOT_ALLOWED | no automatic retry |
| 404 | RESOURCE_NOT_FOUND, SOURCE_UNAVAILABLE | show unavailable |
| 409 | STATE_CONFLICT, IDEMPOTENCY_CONFLICT, DOCUMENT_APPROVER_MUST_DIFFER, APPROVAL_INVALIDATED, INDEX_NOT_READY | refresh/review |
| 410 | INVITE_EXPIRED, ATTACHMENT_EXPIRED | renew/reupload |
| 412/428 | REVISION_MISMATCH / PRECONDITION_REQUIRED | retrieve current resource |
| 413/415 | FILE_TOO_LARGE / UNSUPPORTED_MEDIA | change file |
| 422 | VALIDATION_FAILED, BOQ_MATCH_UNCONFIRMED, CURRENCY_MISMATCH | correct fields |
| 429 | RATE_LIMITED, USAGE_LIMIT_REACHED | honor Retry-After where applicable |
| 500/503 | INTERNAL_ERROR, PROVIDER_UNAVAILABLE | safe retry only with idempotency |

Errors never include raw stack, provider secrets or unauthorized data. Trace IDs correlate redacted API, worker, agent and MCP logs.

## 3. Permission legend

O = Owner, A = Admin, PM = Project Manager, E = Engineer, V = Viewer. `All` means scoped O/A/PM/E/V. `Editors` = O/A/PM/E. `Managers` = O/A/PM. `Admins` = O/A. `Self` = current user only. All roles subject to resource-level scope and source permissions; private chats/executions require owner or explicit allowed recipient, never blanket administrative read. PM custom agents limited to assigned projects. Experiment access Admins or explicitly authorized developer context. Human approval is not replaced by role membership. User-driven read-only analyses may be computed for Viewer without granting write capability; if durable draft creation is needed use Editor role. System jobs use narrowly scoped identity, not public endpoints.

## 4. Account, workspace, project and dashboard (M01–M04)

| Method | Path | Request / filters | Response | Access |
|---|---|---|---|---|
| GET | /api/v1/me | — | profile, memberships, verification, preferences | Self |
| PATCH | /api/v1/me | displayName, profession, organization, theme | profile | Self |
| POST | /api/v1/me/bootstrap | — | personal workspace, onboarding state (idempotent) | Self |
| POST | /api/v1/me/onboarding/complete | — | profile | Self |
| GET | /api/v1/workspaces | status | memberships and workspace summaries | Self |
| POST | /api/v1/workspaces | name, company settings | workspace + owner membership | verified user |
| GET | W | — | workspace details, effective permissions | All |
| PATCH | W | name, allowed settings | workspace | Admins |
| POST | W/switch | projectId? | effective scope, preferences | All |
| POST | W/transfer-ownership | targetUserId | workspace | O |
| DELETE | W | explicit confirmation | 202 deletion job | O; personal deletion policy TBD |
| GET | W/members | role,status,search | members | Admins; scoped project roster separately |
| PATCH | W/members/{userId} | role | membership | Admins; no owner escalation |
| DELETE | W/members/{userId} | — | 204 | Admins; no last-owner removal |
| GET | W/invitations | status | invitation metadata, no token | Admins |
| POST | W/invitations | email, role | invitation, expiry | Admins |
| DELETE | W/invitations/{id} | — | 204 revoke | Admins |
| POST | /api/v1/invitations/accept | token | workspace membership | verified intended user |
| GET | W/dashboard | projectId?, dateRange? | scoped counts, recent records, statuses | All |
| GET | W/projects | status,sector,search | project summaries | All |
| POST | W/projects | name,code?,sector,location?,client?,contractor?,startDate?,endDate?,currency? | project | Managers |
| GET | P | — | project details | All |
| PATCH | P | editable metadata | project | Managers |
| POST | P/archive | reason? | project | Managers |
| POST | P/restore | — | project | Managers |
| GET | P/members | — | scoped roster | All |
| POST | P/members | userId | assignment | Managers |
| DELETE | P/members/{userId} | — | 204 revoke | Managers |

Invite token raw value only in email, hashed at rest; 7-day expiry, intended verified email, one-time acceptance transaction. Workspace switching is preference, never a grant; Angular clears old workspace state and aborts streams. Project archive excludes default search, allows authorized explicit history. Currency INR default; change prohibited after confirmed BOQ unless migration policy defined.

```json
{"name":"Skyline Commercial Tower","sector":"commercial","location":"Nagpur, India","currency":"INR","startDate":"2027-01-01"}
```

## 5. Documents, folders, knowledge and standards (M05–M07)

| Method | Path | Request / filters | Response | Access |
|---|---|---|---|---|
| GET | W/folders | projectId?, parentId? | scoped folder tree nodes | All |
| POST | W/folders | projectId?,parentId?,name | folder | Editors |
| PATCH | W/folders/{id} | name,parentId? | folder | Editors |
| DELETE | W/folders/{id} | — | 204 only if empty | Managers |
| GET | W/documents | projectId?,folderId?,category?,tag?,approvalState?,indexState?,search?,trash? | document summaries | All; trash Managers |
| POST | W/documents/upload-intents | projectId?,folderId?,title,category,kind,file:{name,mime,bytes,sha256?} | document/version/intent + signed PUT | Editors |
| POST | W/documents/{id}/versions/upload-intents | revisionLabel,file | new revision + signed PUT | Editors |
| POST | W/uploads/{intentId}/renew | — | refreshed signed PUT if still valid | intent actor |
| POST | W/uploads/{intentId}/complete | checksum? | 202 processing job | intent actor |
| GET | W/documents/{id} | — | metadata, active/latest revision, warning | All |
| PATCH | W/documents/{id} | title,tags,category,folderId | document | Editors |
| GET | W/documents/{id}/versions | — | revision history | All |
| GET | W/documents/{id}/versions/{vid} | — | exact revision status | All |
| GET | W/documents/{id}/versions/{vid}/access | purpose:preview/download | expiring signed URL or preview descriptor | All |
| POST | W/documents/{id}/versions/{vid}/approval | decision:approve/reject,reason? | decision + activation status | Managers, independent company reviewer |
| POST | W/documents/{id}/versions/{vid}/retry | — | 202 job | Editors authorized to manage upload |
| GET | W/jobs/{jobId} | — | state, progress, safe error | authorized target access |
| DELETE | W/documents/{id} | — | 204 soft delete | Managers |
| POST | W/documents/{id}/restore | — | document or 202 rebuild job | Managers |
| GET | W/knowledge | scope,projectId?,category? | library view (no duplicate objects) | All |
| GET | W/standards | number,edition,projectId? | standards | All |
| POST | W/standards | number,title,edition,issuingBody?,documentId,versionId | standard metadata | Editors |
| GET | W/standards/{id} | — | edition, source refs | All |
| GET | P/standards | — | selected applicable editions | All |
| PUT | P/standards/{standardId} | selectedVersionId | applicability | Managers |
| DELETE | P/standards/{standardId} | — | 204 remove applicability | Managers |

Upload flow: reserve server-generated key and immutable revision; client PUT directly to R2 using exact signed headers; completion verifies actual object, bytes, type, checksum and scan before parsing. Single/bulk UI may call per-file intents with bounded concurrency; no huge multipart file via Express. Pending upload cannot be queried. Revisions cannot overwrite content. File limits TBD; unsupported drawing formats not processed. Text PDF/DOCX/TXT/Excel/CSV and scanned PDF OCR supported; native CAD/BIM and drawing interpretation deferred. Storage-only drawing status explicit.

```mermaid
sequenceDiagram
 participant UI as Angular
 participant API as Express
 participant R2 as R2
 participant DB as MongoDB
 participant W as Inngest worker
 participant Q as Qdrant
 UI->>API: POST upload-intents
 API->>DB: Reserve document/version/intent
 API-->>UI: Signed PUT + IDs
 UI->>R2: PUT bytes
 UI->>API: POST complete
 API->>R2: Verify object metadata/content
 API->>DB: Mark uploaded + durable outbox
 API-->>UI: 202 jobId
 DB-->>W: Dispatch event via outbox
 W->>Q: Upsert deterministic points
 W->>DB: Verify manifest, mark indexed
 UI->>API: POST approval (authorized reviewer)
 API->>DB: Activate only approved + ready revision
```

Approval can occur before indexing completes. Company uploader cannot approve same revision; personal self-approval allowed; no second reviewer means pending. New approved index failure preserves old active approved revision with warning. Soft delete denies retrieval immediately, recovery 30 days, then purge across stores. Restore may require reindex. Signed access URLs short-lived, scope exact version; cannot revoke previously downloaded bytes. Source preview requires exact citation version, not latest.

Example upload intent response (201):
```json
{"data":{"documentId":"d1","versionId":"v1","intentId":"i1","upload":{"method":"PUT","url":"https://example.invalid/signed","headers":{"Content-Type":"application/pdf"},"expiresAt":"2026-12-10T07:30:00Z"},"indexState":"queued","approvalState":"pending"},"meta":{"traceId":"t1"}}
```

## 6. AI Assistant, conversations and intelligent search (M08–M09)

| Method | Path | Request / filters | Response | Access |
|---|---|---|---|---|
| POST | W/search | query,scope,strategy,filters,limit | ranked source snippets + locators | All |
| GET | W/conversations | projectId?,search?,visibility? | own/shared allowed chats | All |
| POST | W/conversations | title?,scope | conversation | All |
| GET | W/conversations/{cid} | — | conversation + effective permissions | owner/shared recipient |
| PATCH | W/conversations/{cid} | title | conversation | owner |
| DELETE | W/conversations/{cid} | — | 204 | owner |
| GET | W/conversations/{cid}/messages | cursor,limit | authorized message list | owner/shared recipient |
| POST | W/conversations/{cid}/messages/stream | content,attachmentIds?,mode?,explicitVersions? | POST SSE | owner |
| POST | W/conversations/{cid}/messages/{mid}/regenerate/stream | — | new assistant message SSE | owner |
| POST | W/conversations/{cid}/runs/{rid}/cancel | — | run state | owner |
| GET | W/conversations/{cid}/runs/{rid} | — | status, completed/partial result reference | owner |
| PUT | W/conversations/{cid}/messages/{mid}/feedback | rating,comment? | feedback | authorized reader |
| POST | W/conversations/{cid}/attachments/upload-intents | file | attachment intent, expiry | owner with upload permission |
| POST | W/conversations/{cid}/attachments/{aid}/promote | projectId?,folderId?,title,category | 202 normal document processing | owner + Editor scope |
| GET | W/conversations/{cid}/attachments | — | attachment status/expiry | authorized owner; shared source policy |
| PUT | W/conversations/{cid}/shares/{userId} | — | share grant | owner |
| DELETE | W/conversations/{cid}/shares/{userId} | — | 204 | owner |
| GET | W/conversations/{cid}/export | format=markdown | text/markdown download | authorized reader |
| GET | W/messages/{mid}/citations/{citationId} | — | exact source locator and access state | authorized message reader |

`scope` discriminated union: `{type:"workspace"}`, `{type:"project",projectIds:[id]}`, `{type:"document",documentIds:[id]}`, `{type:"cross_project",projectIds:[...]}`. Reject mismatched scope or unauthorized explicit versions; never cross workspace. Workspace searches include only authorized applicable project sources when scope allows, and workspace knowledge; project technical search includes explicitly selected standard editions. Default current approved indexed only; explicit historical/pending versions labeled and never silently substituted. Deleted files excluded even for explicit retrieval. Attachments are temporary conversation-only unapproved sources, retained 7 days; expire and purge source/index, retain private historical answer marked unavailable. Promotion creates normal revision and approval lifecycle. Shared content suppressed if underlying dependency permissions fail; copying/export uses same authorization.

Example search request:
```json
{"query":"What is the retention percentage in clause 12.3?","scope":{"type":"project","projectIds":["p1"]},"strategy":"hybrid","filters":{"categories":["contract"]},"limit":5}
```
Example result:
```json
{"data":{"results":[{"documentId":"d1","versionId":"v3","chunkId":"c1","title":"Main Contract","revisionLabel":"Rev 03","approvalState":"approved","locator":{"page":42,"clause":"12.3"},"snippet":"Retention is 5%.","rank":1,"score":0.032,"scoreType":"rrf"}],"warnings":[]},"meta":{"traceId":"t1"}}
```
Scores are strategy-specific, not calibrated confidence or comparable across models. Return no unsupported answer or fake source. General greetings/app help without RAG; project factual query must use authorized evidence; general explanation only explicitly requested and separately labeled. Conflicts present both cited sources and require verification.

### 6.1 SSE contract

POST `/messages/stream`, Accept `text/event-stream`, JSON body `{content, attachmentIds?, mode:"auto"|"general_explanation", explicitVersions?}`; Idempotency-Key required. Store user message and generation run first. Return pre-stream HTTP errors normally; after headers send error event, persist incomplete/failed status. Events have monotonically increasing sequence within run; client deduplicates. Suggested event types:

| event | data fields |
|---|---|
| started | runId, userMessageId, assistantMessageId, seq |
| progress | runId, stage:classifying/retrieving/generating/validating, seq |
| delta | runId, messageId, text, seq, provisional:true |
| citation | runId, citation object, seq, provisional:true |
| warning | runId, code, safeMessage, seq |
| completed | runId,messageId,validatedContent,citations,evidenceStatus,usage,seq |
| error | runId,code,message,retryable,seq |
| cancelled | runId,messageId,seq |

```text
event: started
id: r1:1
data: {"runId":"r1","assistantMessageId":"m2","seq":1}

event: delta
id: r1:2
data: {"runId":"r1","messageId":"m2","text":"The retention is 5%.","seq":2,"provisional":true}

event: completed
id: r1:3
data: {"runId":"r1","messageId":"m2","validatedContent":"The retention is 5%.","citations":[{"id":"cit1","versionId":"v3","locator":{"page":42,"clause":"12.3"}}],"evidenceStatus":"available","seq":3}

```

Validate source authorization before any delta; provisional content explicitly labeled, final answer replaces provisional text after citation/evidence checks. For sensitive claims prefer buffer and validate before emission. Do not emit unauthorized evidence; if authorization revoked midstream stop and suppress persisted result. Validation cannot recall already emitted bytes. Heartbeat SSE comments, no caching, disable proxy buffering where supported; verify timeouts. On disconnect mark chat incomplete or continue safely per run policy; reconnect GET run status, then message list, no duplicate POST; replay support optional, not guaranteed. Cancel aborts provider call where supported. Usage reconciled even on failure. Sanitize rendered Markdown and structured citation links; no raw HTML from model.

## 7. Contract and BOQ Intelligence (M10–M11)

| Method | Path | Request / filters | Response | Access |
|---|---|---|---|---|
| GET | W/contracts | projectId,status | contract analyses | All |
| POST | W/contracts/extractions | projectId,sourceVersionId | 202 extraction job | Editors |
| GET | W/contracts/{id} | — | summary, review state | All |
| GET | W/contracts/{id}/findings | type,reviewStatus | findings + evidence | All |
| PATCH | W/contracts/{id}/findings/{fid} | reviewedValue,reviewStatus,rationale? | finding | Editors |
| POST | W/contracts/{id}/confirm | — | reviewed/approved analysis | Managers |
| GET | W/boqs | projectId,status | BOQs | All |
| POST | W/boqs/imports | projectId,sourceVersionId,sheetMapping? | 202 import job | Editors |
| GET | W/boqs/{id} | — | BOQ status and totals | All |
| GET | W/boqs/{id}/items | sheet,code,reviewStatus | rows, source coordinates | All |
| PATCH | W/boqs/{id}/items/{itemId} | code,description,unit,quantity,rate,reviewStatus | reviewed item | Editors, draft only |
| POST | W/boqs/{id}/confirm | — | confirmed immutable data version | Editors |
| POST | W/boqs/{id}/revisions | — | editable next version | Editors |
| POST | W/boqs/query | projectId,boqIds,question | structured results, evidence | All |
| GET | W/boq-comparisons | projectId | comparisons | All |
| POST | W/boq-comparisons | leftBoqId,rightBoqId | 202 matching job | Editors |
| GET | W/boq-comparisons/{id} | — | comparison summary | All |
| GET | W/boq-comparisons/{id}/matches | status | matches/unmatched | All |
| PATCH | W/boq-comparisons/{id}/matches/{matchId} | leftItemId?,rightItemId?,decision,notes? | match | Editors |
| POST | W/boq-comparisons/{id}/confirm | — | confirmed totals, exclusions | Editors |

Read-only chat and query available to Viewer; durable record creation/review requires Editor. Extraction references exact source revision and original sheet/row or page/clause; missing evidence explicit. User review records corrections without overwriting source extraction. Contract risks advisory. BOQ numeric values decimal strings; application computes totals deterministically. No unconfirmed rows in verified totals; incompatible units/currencies flagged; no FX. Confirmed BOQ immutable; comparison pins both data versions. AI suggests uncertain matches, human confirmation mandatory. Prevent duplicate confirmed match for same item.

```json
{"data":{"currency":"INR","leftTotal":"6750000.00","rightTotal":"6600000.00","differenceRightMinusLeft":"-150000.00","percentageVsLeft":"-2.22","unmatchedLeftCount":0,"unmatchedRightCount":0,"status":"confirmed","roundingPolicy":"minor-unit-per-line-v1"},"meta":{"traceId":"t1"}}
```
Illustrative matched comparable scope only; percentage null if denominator zero; exclusions/taxes explicit. Agent calls these services, never raw DB or LLM arithmetic.

## 8. Agents, executions, approvals and MCP (M12–M13)

| Method | Path | Request / filters | Response | Access |
|---|---|---|---|---|
| GET | W/agents | kind,status,projectId? | agent library | All scoped |
| GET | W/agents/{id} | — | agent + active/draft versions | All scoped |
| POST | W/agents | name,projectId?,instructions,knowledgeScope,allowedToolIds,budgets | draft agent/version | Managers |
| POST | W/agents/{id}/versions | config changes | new draft version | Managers |
| GET | W/agents/{id}/versions | — | configuration history | Managers |
| POST | W/agents/{id}/versions/{vid}/test | task,scope | 202 test execution, no writes | Managers |
| POST | W/agents/{id}/versions/{vid}/activate | — | agent version | Managers; successful test required (proposal) |
| POST | W/agents/{id}/deactivate | — | agent | Managers |
| GET | W/tools | — | allowlisted tool schemas/capabilities | Editors |
| POST | W/executions | agentId,task,scope,inputs? | 202 execution | Editors |
| GET | W/executions | status,agentId,projectId? | authorized run history | initiator/authorized reviewer |
| GET | W/executions/{id} | — | status, progress, result and evidence | same |
| GET | W/executions/{id}/steps | — | redacted tool events | same |
| GET | W/executions/{id}/events | cursor? | SSE progress or polling fallback | same |
| POST | W/executions/{id}/cancel | — | status | initiator/authorized manager |
| GET | W/approvals | status,projectId? | permitted requests | requester / Managers |
| GET | W/approvals/{id} | — | exact action/evidence/digest/target | same |
| POST | W/approvals/{id}/decision | decision,actionDigest,reason? | decision + run state | authorized Manager |
| GET | W/analyses | projectId?,kind,status | authorized saved analyses | All scoped |
| GET | W/analyses/{id} | — | analysis and provenance | All scoped |

Supervisor and specialists; custom config-based builder. Agent tools and knowledge scopes are intersected with current actor rights. Test mode prohibits writes; bounded budgets and deadline; manual agent starts only in MVP. Inngest persists/resumes runs waiting on human approval. `queued → running → waiting_approval → running → completed/failed/cancelled`; rejected approval ends or safely branches, request changes creates new proposed action requiring fresh approval. Do not expose hidden reasoning; show tool actions and summaries only. Polling always available for hosted streaming constraints. Cancellation never reverses already committed effects.

```json
{"data":{"id":"ap1","executionId":"run1","actionType":"save_approved_analysis","targetRef":{"type":"analysis","id":"a1"},"parameters":{"analysisId":"a1","expectedRev":2},"actionDigest":"sha256:illustrative","evidence":[{"versionId":"v3","locator":{"page":42}}],"status":"pending","requesterId":"u1"},"meta":{"traceId":"t1"}}
```
Decision body `{decision:"approve"|"reject"|"request_changes",actionDigest,reason?}` with If-Match and idempotency key. Exact canonical action includes actor, target, parameters, version/revision and evidence. Changed action invalidates approval. Recheck reviewer and actor current permissions, source availability, target revision, digest and expiry immediately before tool execution. All agent writes require human approval in MVP, including draft and notification. Company independent reviewer policy for agent writes still open; propose another authorized reviewer; document approvals already mandatory separate reviewer. Idempotent effect key in transaction/outbox prevents repeated side effect.

### 8.1 MCP interface (internal, not public REST)

Custom ConstructIntel server/client via official TypeScript SDK. Transport (stdio for local or authenticated Streamable HTTP for hosted) to be validated. No arbitrary external endpoints in MVP. Server independently validates trusted actor context, workspace/project authorization, tool allowlist and approval binding. Model supplies only typed business arguments, never actor/role or approval authority. Tool outputs structured `{data,sourceRefs,warnings}` or safe error. Application services shared with REST.

| Tool | Input schema summary | Output | Policy |
|---|---|---|---|
| search_project_documents | query,projectIds,filters?,limit? | ranked sources | read |
| search_engineering_standards | query,projectId,standardIds? | clauses + locators | read |
| get_document_details | documentId,versionId | metadata + provenance | read |
| get_contract_clauses | contractId,types? | findings + evidence | read |
| query_boq_items | boqId,allowedFilters,limit? | structured rows | read |
| compare_boq | leftBoqId,rightBoqId,confirmedMatchSetId? | deterministic comparison; unmatched flagged | read computation only |
| calculate_cost_variation | quantity/rate decimal strings,currency | decimal results | calculation |
| create_analysis_draft | kind,content,sourceRefs,targetProjectId | draft ID | approved write |
| save_approved_analysis | analysisId,expectedRev | saved record | approved write |
| create_internal_notification | recipientId,type,safeSummary,targetRef | notification ID | approved write |

MCP server never creates arbitrary Mongo filters, executes code, approves documents, edits roles or sends external email on model instruction. Approval references resolved by trusted execution layer, not untrusted tool arguments. Log run/step ID, redacted argument digest, outcome, evidence and duration; reject replay with changed parameters.

## 9. RAG Playground and Evaluation Lab (M15)

All endpoints Admins or explicitly authorized developer context. Experiment indexes isolated; production config not implicitly changed. Multiple local embedding models supported through provider registry; hosted provider configurable. Validate actual dimensions and model identity. Config changes affecting chunking/embedding/sparse encoder require fresh compatible index.

| Method | Path | Request / filters | Response |
|---|---|---|---|
| GET | W/rag-models | provider? | configured available models, dimensions/status |
| GET | W/rag-configs | purpose,state | versioned configurations |
| POST | W/rag-configs | name,model,chunking,sparse,retrieval,promptVersion | experiment draft |
| POST | W/rag-configs/{id}/build | scope | 202 isolated index job |
| GET | W/rag-configs/{id} | — | config, coverage and status |
| POST | W/rag-experiments | configId,scope,query | 202 experiment |
| GET | W/rag-experiments | configId? | history |
| GET | W/rag-experiments/{id} | — | retrieval trace, answer, citations, usage |
| POST | W/rag-configs/{id}/promote | scopeKey,evaluationRunId,expectedCurrentConfigId | production pointer |
| POST | W/rag-configs/rollback | scopeKey,expectedCurrentConfigId | previous verified pointer |
| GET | W/evaluation-datasets | status | datasets |
| POST | W/evaluation-datasets | name,corpusSnapshotId | draft dataset |
| POST | W/evaluation-datasets/{id}/questions | question,scope,expectedAnswer?,expectedSources,caseType | question |
| PATCH | W/evaluation-datasets/{id}/questions/{qid} | edited fields,verification | question |
| POST | W/evaluation-datasets/{id}/verify | — | frozen version |
| POST | W/evaluation-datasets/{id}/versions | — | new draft version |
| POST | W/evaluation-runs | datasetId,configIds (bounded array) | 202 run IDs |
| GET | W/evaluation-runs | datasetId? | run summaries |
| GET | W/evaluation-runs/{id} | — | metrics, config/corpus/evaluator versions |
| GET | W/evaluation-runs/{id}/results | caseType,status | per-question results |
| PATCH | W/evaluation-runs/{id}/results/{qid}/review | humanReview | reviewed result |
| POST | W/evaluation-runs/compare | runIds | comparable metrics + warnings |

Example configuration (illustrative tuning, not benchmarked):
```json
{"name":"Hybrid baseline","model":{"provider":"ollama","name":"nomic-embed-text","version":"validated-model-digest","dimensions":768},"chunking":{"strategy":"section","size":512,"overlap":64},"sparse":{"encoder":"configured-encoder","version":"v1"},"retrieval":{"strategy":"hybrid","denseK":20,"sparseK":20,"topK":6,"rrfK":60,"reranker":"metadata-score-v1","queryRewrite":true,"parentChild":true},"promptVersion":"v1"}
```
Trace returns dense/sparse ranks, RRF and rerank scores separately, authorized chunks, parent context, latency, tokens, cost estimate and config/index identity. Evaluation target 50 manually verified questions; compare same dataset/corpus on at least two configs; record metric definitions and human review. Revocation/deletion takes precedence over snapshot access. Promote only ready complete verified index, explicit review, atomic pointer update and rollback. Never promote arbitrary prompt instructions that bypass security policy.

## 10. Notifications, usage, audit and settings (M14)

| Method | Path | Request / filters | Response | Access |
|---|---|---|---|---|
| GET | W/notifications | unread,type | own notifications | Self scoped |
| PATCH | W/notifications/{id} | read:true/false | notification | recipient |
| POST | W/notifications/read-all | — | updated count | recipient |
| GET | W/notification-preferences | — | own preferences | Self |
| PUT | W/notification-preferences | inApp,email,eventPreferences | preferences | Self |
| GET | W/usage | from,to,operation,projectId? | scoped totals, unknowns labeled | Admins |
| GET | W/usage/records | from,to,operation | paginated usage | Admins |
| GET | W/usage/limits | — | current used/reserved/limits | Admins |
| PUT | W/usage/limits | period,limits | settings | Admins |
| GET | W/audit-logs | from,to,action,actorId?,targetType? | redacted events | Admins |

Audit one-year retention. Notifications minimal content, link access checked; email via Resend background outbox. Usage reservation before expensive operation; reconcile actual tokens/cost, release unused reservation, record unknown fields null; no billing. System-level budget caps cannot be raised by ordinary workspace users. Profile/workspace settings endpoints in §4.

## 11. Background events and internal contracts

These are internal Inngest event names (proposed), not user-callable HTTP endpoints. Event payload contains workspaceId, targetId, actorId or service principal reference, traceId, idempotency key and config/generation ID where applicable; no raw file or secret. Verify event signature, target scope and current authorization on processing. Outbox ensures durable dispatch; workers idempotent.

| Event | Processing |
|---|---|
| document.upload.completed | scan, parse/OCR, chunk, embed, index, activation check |
| document.processing.retry | bounded retry and reconciliation |
| document.purge.requested | durable cross-store cleanup after retention |
| attachment.upload.completed | parse/index conversation-only source |
| attachment.expiry.due | disable retrieval, purge file/index/excerpts |
| contract.extraction.requested | structured findings + evidence |
| boq.import.requested | extract and validate spreadsheet rows |
| boq.comparison.requested | match suggestions, deterministic calculation |
| agent.execution.requested | bounded durable orchestration |
| agent.approval.decided | resume/reject/changes; verify action digest |
| rag.index.build.requested | isolated index generation |
| rag.experiment.requested | query and trace |
| evaluation.run.requested | evaluate frozen dataset/config |
| notification.email.requested | send via Resend with dedupe |
| maintenance.reconcile.requested | orphan cleanup, usage release, expiry checks |

Authenticated internal Inngest handler route and deployment details depend on chosen host. Scheduled maintenance is allowed, event-driven business agent automation deferred. Worker status and error codes observable via authorized job/execution APIs. Durable job progress stored independently from SSE connection.

## 12. Angular integration and service boundaries

Suggested frontend clients: AuthClient (Better Auth), WorkspaceApi, ProjectApi, DocumentApi, KnowledgeApi, StandardsApi, ChatApi, SearchApi, ContractApi, BoqApi, AgentApi, ApprovalApi, RagLabApi, AdministrationApi. Shared typed DTOs under packages/shared-types; no Mongoose schemas or secrets in browser. Route guards for UX, server middleware authoritative. Handle loading, empty, permission denied, stale revision, offline, partial stream, expired source and usage limit states. Global selector with module-specific override; path workspace and requested scope explicitly supplied per request; switching clears caches and cancels obsolete in-flight calls. Do not cache sensitive responses in shared proxy or persistent browser storage without review.

Backend modules routes → middleware → controllers → services → scoped repositories. Worker and MCP share application services. Generate OpenAPI 3.1 YAML from validated DTO schemas as next implementation artifact; include error schemas, security schemes, pagination and SSE descriptions. Auth adapter and MCP protocol schemas maintained separately. No generic CRUD endpoint accepting arbitrary collection names, filters or tool execution.

## 13. Acceptance checklist and delivery gates

| Scenario | Expected behavior |
|---|---|
| Registration retried | exactly one personal workspace |
| Invite expired or wrong email | no membership granted |
| Two tenants with similar data | direct ID, search, citations, exports, jobs and agent calls cannot cross tenant |
| Unassigned project | inaccessible even with guessed ID |
| Company self-approval | denied; pending if no second reviewer |
| New approved revision indexing fails | old approved indexed revision returned with warning |
| Soft-deleted document | unavailable immediately; restore within 30 days; purge afterward |
| Attachment expiry | no new retrieval; historical private response labeled; shared suppression |
| Missing evidence | no fabricated citation or general answer unless requested |
| Conflict | both sources, explicit human verification |
| Interrupted SSE | incomplete status, safe recovery, no duplicate writes |
| BOQ uncertain pair | cannot enter confirmed comparable totals until reviewed |
| Tool write unapproved or changed | denied; fresh approval required |
| Replayed approval/execution | at most one committed effect |
| Permission revoked mid-run | stop unauthorized operations and suppress results |
| Experiment config changed | isolated index; production unchanged until explicit promotion |
| Provider outage or usage cap | safe error, bounded retry, budget reconciled |

Manual testing initially approved; recommend automated tenant isolation, approval/idempotency, arithmetic, integration and E2E tests before confidential production release. Synthetic/anonymized documents only on free-tier development. No endpoints implemented or tested by this document.

## 14. Open technical decisions

File size and format limits, hosting, production embedding provider, exact dependency/Better Auth routes, sparse encoder, proxy SSE behavior, request/job timeouts, retry counts, signed URL TTL, approval expiry and separation for agent approvals, usage defaults, backup/retention for other artifacts, physical indexes and performance thresholds remain pending. Endpoint naming, cursor defaults, ETag/idempotency requirements, read-only Viewer analysis policy details and proposed activation gate are design recommendations, not previously approved requirements. No real provider pricing or infrastructure capability verification performed here.
