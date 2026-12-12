# ConstructIntel AI — Database Design Document

Version 1.0 | 2026-12-10 | Proposed implementation specification for review

Inputs: 03-MVP-Feature-Finalization.md, 04-PRD.md, 05-System-Architecture.md, 06-Lovable-UI-Design-Prompt.md. Companion: 08-API-Design.md. Approved product rules take precedence over this proposed physical schema.

## 1. Storage architecture

MongoDB Atlas is the authoritative domain store; Mongoose manages domain schemas. Better Auth owns its authentication collections through its MongoDB adapter. Qdrant is a rebuildable search index, and private Cloudflare R2 stores original files and large derived artifacts. Inngest orchestrates background work; durable business state remains in MongoDB. No distributed transaction across MongoDB, Qdrant and R2 is assumed.

```mermaid
flowchart LR
 A[Angular SPA] --> B[Express services and authorization]
 B --> M[(MongoDB Atlas)]
 B --> Q[(Qdrant)]
 B --> R[(Private R2)]
 B --> I[Inngest]
 I --> W[Worker]
 W --> M
 W --> Q
 W --> R
 W --> P[Embedding and LLM providers]
```

## 2. Conventions and tenant isolation

- Domain `_id`: ObjectId; external API serializes as opaque string. Better Auth user IDs are opaque strings, not assumed ObjectIds. Foreign domain IDs use ObjectId internally. UTC BSON Date for instants; ISO calendar strings for date-only project dates. Money and quantities use Decimal128; API sends decimal strings. Store ISO currency codes and unit codes separately.
- Every tenant-owned collection includes required `workspaceId: ObjectId`, immutable after creation, plus `createdAt`, `updatedAt` where mutable. `projectId` is required for project-owned data; nullable only for explicitly workspace-scoped resources. Actor IDs are strings. `rev: int` supports optimistic concurrency for mutable records. Immutable events have `createdAt` only. No unbounded embedded arrays: use child collections for large data.
- Global exceptions: Better Auth collections, userProfiles, workspaces (root), and user-specific workspace preferences. Built-in agent templates may be code-defined; instantiated versions are tenant-owned.
- Derive workspace access from authenticated identity and current memberships; project access additionally requires assignment unless authorized Owner/Admin. PM creates projects and receives membership transactionally. Apply scope on every query, join, count, write, worker and MCP call. Viewer cannot upload/run write-capable agents; read-only AI is allowed.
- Repository APIs require trusted `AuthContext {userId, workspaceId, role, allowedProjectIds}`; worker jobs rederive context or use narrowly scoped service identities. Reject missing scope, arbitrary Mongo operators and unrestricted agent queries. Never use bare `findById` for tenant-owned resources. Validate referenced records belong to same workspace and authorized project.
- Index notation below: `U` unique, `I` ordinary, `P` partial, `TTL` expiration. Unless stated, tenant index keys start with `workspaceId` (abbreviated W); Pj = projectId. Indexes are proposed and must be checked against query plans and Atlas capacity. No automatic production index creation; deploy explicit migrations.

## 3. Logical relationships

```mermaid
erDiagram
 WORKSPACE ||--o{ MEMBERSHIP : has
 WORKSPACE ||--o{ PROJECT : owns
 PROJECT ||--o{ PROJECT_MEMBER : assigns
 WORKSPACE ||--o{ DOCUMENT : owns
 PROJECT o|--o{ DOCUMENT : scopes
 DOCUMENT ||--o{ DOCUMENT_VERSION : revisions
 DOCUMENT_VERSION ||--o{ DOCUMENT_APPROVAL : reviewed
 DOCUMENT_VERSION ||--o{ CHUNK : parsed
 DOCUMENT_VERSION ||--o{ INDEX_MANIFEST : indexed
 STANDARD ||--o{ PROJECT_STANDARD : applicable
 PROJECT ||--o{ PROJECT_STANDARD : selects
 DOCUMENT_VERSION ||--o{ CONTRACT : analyzed
 CONTRACT ||--o{ CONTRACT_FINDING : contains
 DOCUMENT_VERSION ||--o{ BOQ : imported
 BOQ ||--o{ BOQ_ITEM : contains
 CONVERSATION ||--o{ MESSAGE : contains
 MESSAGE ||--o{ CITATION : supports
 CONVERSATION ||--o{ ATTACHMENT : owns
 CONVERSATION ||--o{ CONVERSATION_SHARE : grants
 AGENT ||--o{ AGENT_VERSION : versions
 AGENT_VERSION ||--o{ EXECUTION : runs
 EXECUTION ||--o{ TOOL_EXECUTION : invokes
 EXECUTION ||--o{ APPROVAL_REQUEST : pauses
 EVALUATION_DATASET ||--o{ EVALUATION_QUESTION : contains
 EVALUATION_RUN ||--o{ EVALUATION_RESULT : scores
```

## 4. Collection dictionary

All fields below are required unless marked `?` (optional/nullable); common tenant fields from §2 are implicit. `enum` values are lowercase snake_case. References require service validation; MongoDB does not enforce foreign keys. Bounded JSON objects are validated by versioned schemas, not arbitrary Mixed payloads.

### 4.1 Identity, workspace and projects (M01–M04)

| Collection | Fields beyond common fields | Indexes / constraints |
|---|---|---|
| Better Auth managed | users, sessions, accounts, verification records; exact names and types follow pinned adapter | adapter-managed; verify installed schema, never write via domain ODM |
| userProfiles | userId:string, displayName, profession?, organization?, theme:system/light/dark, onboardingCompletedAt? | U(userId) |
| workspaces | type:personal/company, ownerUserId, name, status:active/deleting/deleted, settings:{}, deletedAt? | U(ownerUserId) partial type=personal; I(ownerUserId,status) |
| workspaceMemberships | userId, role:owner/admin/project_manager/engineer/viewer, status:active/revoked, joinedAt, revokedAt? | U(W,userId); I(userId,status,W) |
| workspaceInvitations | emailNormalized, tokenHash, role (not owner), invitedBy, status:pending/accepted/revoked/expired, expiresAt, acceptedBy? | U(tokenHash); I(W,emailNormalized,status); I(expiresAt,status) |
| userWorkspacePreferences | userId, lastWorkspaceId?, lastProjectByWorkspace? (bounded map; no grants) | U(userId) |
| projects | name, code?, sector, location?, client?, contractor?, startDate?, endDate?, currency:INR default, status:active/archived, createdBy | I(W,status,updatedAt); U(W,code) partial code present |
| projectMembers | projectId, userId, assignedBy, status:active/revoked | U(W,Pj,userId); I(W,userId,status) |

Invites: cryptographically random raw token sent only to intended address, store hash; expire after 7 days; acceptance transaction checks verified email, expiry and status. Personal workspace creation uses unique partial index and idempotent upsert plus owner membership. Ownership transfer changes owner pointer and memberships atomically; no last-owner removal. Dashboard derives scoped aggregates; no authoritative counter collection in MVP.

### 4.2 Documents, knowledge and standards (M05–M07)

| Collection | Fields | Indexes / constraints |
|---|---|---|
| folders | projectId?, parentId?, name, normalizedName, category?, createdBy | U(W,Pj,parentId,normalizedName); prevent cycles and cross-scope moves |
| documents | projectId?, folderId?, title, category, tags:string[] (bounded), kind:knowledge/drawing/standard, activeVersionId?, latestVersionId?, staleReason?, deletedAt?, purgeAfter?, createdBy | I(W,Pj,deletedAt,updatedAt); I(W,folderId,deletedAt); I(purgeAfter) partial deleted |
| documentVersions | projectId?, documentId, revisionLabel, revisionNo:int, uploadedBy, originalName, mime, bytes:long, sha256, objectKey, scanState:pending/clean/rejected, uploadState:reserved/uploaded/abandoned, approvalState:pending/approved/rejected, indexState:queued/processing/indexed/failed/storage_only, extractionArtifactKey?, indexedAt?, failureCode?, retryCount, createdAt | U(W,documentId,revisionNo); I(W,Pj,approvalState,indexState); I(W,sha256) nonunique; immutable content identity |
| uploadIntents | projectId?, targetType:document/attachment, targetId, objectKey, expectedBytes, expectedMime, expectedSha256?, status:reserved/completed/expired, expiresAt, actorId | U(W,objectKey); I(expiresAt,status) |
| documentApprovals | projectId?, documentId, versionId, reviewerId, decision:approve/reject, reason?, decidedAt | I(W,versionId,decidedAt); U(W,versionId) for terminal decision in MVP |
| chunks | projectId?, sourceType:version/attachment, sourceId, configId, generationId, ordinal, parentChunkId?, text or textArtifactLocator, contentHash, locator:{page?,pageEnd?,section?,clause?,paragraph?,sheet?,rowStart?,rowEnd?,charStart?,charEnd?}, tokenCount, qualityFlags[] | U(W,sourceType,sourceId,configId,generationId,ordinal); I(W,parentChunkId) |
| indexManifests | projectId?, sourceType, sourceId, configId, generationId, collectionName, status:building/ready/failed/retired, expectedPoints, indexedPoints, contentHash, completedAt? | U(W,sourceType,sourceId,configId,generationId); I(W,configId,status) |
| standards | projectId?, number, title, edition, issuingBody?, documentId, versionId, status:active/archived | U(W,Pj,number,edition,versionId); I(W,number,edition) |
| projectStandards | projectId, standardId, selectedVersionId, selectedBy, status:active/removed | U(W,Pj,standardId); verify authorized edition |

Knowledge libraries are views of documents by workspace/project scope and categories, not duplicate physical document copies. Drawing files (PDF/images/CAD/BIM as drawing assets) are storage-only unless separately classified as supported text documents; no native drawing analysis. Original object bytes never overwritten; a new revision receives a new object key. Detect duplicates by checksum but never reveal another tenant's data. Approval and indexing states independent; superseded is derived from active pointer, not approval state. Pending/rejected historical versions remain explicitly inspectable only if authorized and safe.

### 4.3 Conversations and RAG (M08–M09)

| Collection | Fields | Indexes / constraints |
|---|---|---|
| conversations | creatorId, title, scopeType:workspace/project/document/cross_project, projectIds[] (bounded), documentIds[]?, visibility:private/shared, status:active/deleted, lastMessageAt | I(W,creatorId,status,lastMessageAt) |
| conversationShares | conversationId, recipientId, grantedBy, status:active/revoked | U(W,conversationId,recipientId); I(W,recipientId,status) |
| messages | conversationId, authorId?, role:user/assistant, content, status:streaming/completed/incomplete/failed/redacted, sequence, mode:general/rag/agent, parentMessageId?, runId?, evidenceStatus:available/unavailable/restricted, configId?, usageId? | U(W,conversationId,sequence); I(W,conversationId,createdAt) |
| citations | messageId, sourceType:version/attachment, sourceId, documentId?, chunkId?, configId?, locator, excerpt? (bounded), claimRef?, sourceLabel, revisionLabel?, status:available/unavailable | I(W,messageId); I(W,sourceType,sourceId) |
| chatAttachments | conversationId, uploadedBy, originalName, mime, bytes, sha256, objectKey, status:uploading/processing/ready/failed/expired, expiresAt, promotedDocumentId? | I(W,conversationId,status); I(expiresAt,status) |
| messageFeedback | messageId,userId,rating:up/down,comment? | U(W,messageId,userId) |
| generationRuns | conversationId, userMessageId, assistantMessageId, actorId, configId?, state:queued/running/completed/failed/cancelled, requestKey, lastSequence, errorCode? | U(W,actorId,requestKey); I(W,conversationId,createdAt) |

Message sequence allocated atomically; regenerate creates new assistant message linked to prior response. Persist exact source dependencies for all derived messages, not only visible citations; use `sourceDependencies` child records (W, resourceType, resourceId, sourceType, sourceId; U on full tuple, I(W,sourceType,sourceId)). This same dependency mechanism applies to reports, findings, tool outputs, comparison and evaluation artifacts. Read/export rechecks current permission against every dependency, including prior messages reused as context. Suppress restricted content for recipients. Expired attachment: purge original, vectors and excerpt, retain private historical answer with unavailable warning; exclude from future context. Shared derived content is suppressed when access cannot be verified. Private history is also suppressed when membership/source permissions are revoked; expiry alone uses the approved historical exception.

### 4.4 Contracts and BOQ (M10–M11)

| Collection | Fields | Indexes / constraints |
|---|---|---|
| contracts | projectId, sourceVersionId, title, status:draft/reviewed/approved, analysisVersion, summary?, createdBy, approvedBy? | U(W,sourceVersionId,analysisVersion); I(W,Pj,status) |
| contractFindings | projectId, contractId, type:scope/payment/retention/advance/obligation/deadline/risk/summary, extractedValue:typed JSON?, reviewedValue?, reviewStatus:pending/confirmed/edited/missing, sourceRefs[] (bounded), reviewerId?, rationale? | I(W,contractId,type,reviewStatus) |
| boqs | projectId, sourceVersionId, title, contractorLabel?, currency, status:importing/review/confirmed/failed, dataVersion:int, createdBy, confirmedBy?, confirmedAt? | I(W,Pj,status); U(W,sourceVersionId,dataVersion) |
| boqItems | projectId, boqId, sheet, rowNo, code?, description, unit?, quantity:Decimal128?, rate:Decimal128?, sourceAmount:Decimal128?, computedAmount:Decimal128?, taxCategory?, exclusion?, validationFlags[], reviewStatus:pending/confirmed/invalid, rowType:item/header/subtotal | U(W,boqId,sheet,rowNo); I(W,boqId,code) |
| boqComparisons | projectId, leftBoqId,rightBoqId,leftDataVersion,rightDataVersion,currency,status:draft/review/confirmed/stale, totals?, createdBy, confirmedBy? | I(W,Pj,createdAt) |
| boqMatches | projectId, comparisonId,leftItemId?,rightItemId?,method:code/ai/manual/unmatched, confidence?, status:pending/confirmed/rejected/unmatched, confirmedBy?, notes? | I(W,comparisonId,status); U(W,comparisonId,leftItemId) partial confirmed nonnull; same for rightItemId |

Confirmed BOQs immutable; edit by creating next data version. Comparisons pin confirmed versions. Amount = quantity × rate using decimal arithmetic, not JS binary float. Proposed rounding: currency minor units at line amount, sum rounded amounts; currency/rounding policy version stored in comparison. Explicit tax/exclusion treatment; no FX conversion; incompatible units not silently normalized. Uncertain AI matches require human confirmation before equivalent totals; show unmatched subtotals separately. Preserve original extracted values and reviewer corrections with audit/provenance. No authoritative contract legal conclusion.

### 4.5 Agents, MCP and approvals (M12–M13)

| Collection | Fields | Indexes / constraints |
|---|---|---|
| agents | projectId?, name, kind:builtin/custom, creatorId, activeVersionId?, status:draft/active/inactive | I(W,Pj,status) |
| agentVersions | projectId?, agentId, versionNo, instructions, knowledgeScope, allowedToolIds[], budgets:{maxSteps,maxTokens,maxDurationMs}, state:draft/tested/active/retired, testRunId?, configHash | U(W,agentId,versionNo) |
| agentExecutions | projectId?, agentId, agentVersionId, actorId, task, effectiveScopeSnapshot, mode:test/live, status:queued/running/waiting_approval/completed/failed/cancelled/rejected, stepCount, deadlineAt?, usageTotals, resultArtifactKey?, errorCode?, requestKey | U(W,actorId,requestKey); I(W,actorId,createdAt); I(W,status,updatedAt) |
| toolExecutions | executionId, stepNo, toolId, argumentsRedacted, argumentDigest, outputArtifactKey?, sourceRefs?, status:planned/running/waiting_approval/succeeded/failed/skipped, durationMs?, approvalId?, executionKey | U(W,executionId,stepNo); U(W,executionKey) |
| approvalRequests | projectId?, executionId, toolExecutionId, requesterId, actionType, canonicalParams or protectedArtifactKey, actionDigest, sourceDependencies, targetRef, status:pending/approved/rejected/changes_requested/invalidated/executed/expired, reviewerId?, decisionReason?, decidedAt?, expiresAt?, executionKey | U(W,executionKey); I(W,Pj,status,createdAt); I(W,executionId) |
| analyses | projectId?, kind, contentArtifactKey or bounded content, createdBy, sourceExecutionId?, status:draft/approved, approvedBy?, approvalId? | I(W,Pj,status); U(W,approvalId) partial present for a single approved effect |

All agent writes (including draft creation and internal notification) require approval. Test runs cannot write. Approvals bind exact normalized tool parameters, target, actor, source IDs/version and execution identity using SHA-256 of deterministic canonical JSON; changed data invalidates approval. Reauthorize actor and reviewer at execution time. Proposed independent reviewer for company agent writes remains pending approval; personal self-review permitted under proposed policy. Document second-reviewer rule is already mandatory. Persist tool result and approved mutation with execution key in one MongoDB transaction where possible; external effects via outbox. Do not store hidden model reasoning, credentials or unbounded tool results.

### 4.6 RAG Playground and evaluation (M15)

| Collection | Fields | Indexes / constraints |
|---|---|---|
| ragConfigs | name, versionNo, purpose:production/experiment, model:{provider,name,version,dimensions,queryPrefix?,documentPrefix?}, chunking:{strategy,size,overlap}, sparse:{encoder,version}, retrieval:{strategy,topK,denseK,sparseK,rrfK,threshold?,reranker,queryRewrite,parentChild}, promptVersion, configHash, state:draft/building/ready/retired | U(W,name,versionNo); I(W,purpose,state) |
| ragProductionPointers | scopeKey (workspace or project), configId, generationId, previousConfigId?, previousGenerationId?, promotedBy | U(W,scopeKey) |
| ragExperiments | configId, actorId, scopeSnapshot, query, generationId, status, retrievalTraceArtifactKey?, answer?, metrics, sourceDependencies | I(W,actorId,createdAt) |
| evaluationDatasets | name, versionNo, status:draft/verified/retired, createdBy, corpusSnapshotId | U(W,name,versionNo) |
| evaluationQuestions | datasetId, ordinal, question, scope, expectedAnswer?, expectedSources[], caseType:answerable/unanswerable/conflict/version/tabular/authorization, verifiedBy?, verifiedAt? | U(W,datasetId,ordinal) |
| corpusSnapshots | configId?, sourceManifestArtifactKey, contentHash, createdBy | I(W,createdAt) |
| evaluationRuns | datasetId, configId, corpusSnapshotId, generationId, actorId, status, metricsSummary?, evaluatorVersion, startedAt?, finishedAt? | I(W,datasetId,createdAt) |
| evaluationResults | runId, questionId, status, retrievedSourceRefs[], answerArtifactKey?, metrics, humanReview?, latencyMs?, usageId? | U(W,runId,questionId) |

Only authorized Owner/Admin/developer context. Dataset target 50 verified questions; freeze dataset and corpus versions for reproducibility, but revocation/deletion overrides reproducibility. Mark unavailable cases and refuse promotion if required evidence unavailable. Configuration/index promotion explicit, atomic pointer switch after coverage verification and evaluation review, retain rollback pointer; no implicit production index change.

### 4.7 Operations and settings (M03, M14)

| Collection | Fields | Indexes / constraints |
|---|---|---|
| notifications | recipientId, type, title, safeSummary, targetRef?, readAt?, dedupeKey | U(W,recipientId,dedupeKey); I(W,recipientId,readAt,createdAt) |
| notificationPreferences | userId, inAppEnabled, emailEnabled, eventPreferences | U(W,userId) |
| auditLogs | actorId?, action, targetType,targetId?, projectId?, safeMetadata, traceId, createdAt, expiresAt | I(W,createdAt); I(W,targetType,targetId,createdAt); TTL(expiresAt,0) |
| usageRecords | actorId, projectId?, operation, provider?, model?, inputTokens?, outputTokens?, embeddingTokens?, latencyMs?, estimatedCost?, currency?, costRateVersion?, status, traceId, requestKey | U(W,requestKey); I(W,createdAt,operation) |
| usageBudgets | periodKey, limits, used, reserved, updatedAt | U(W,periodKey) |
| usageReservations | requestKey, periodKey, reservedAmounts, state:reserved/reconciled/released, expiresAt | U(W,requestKey); I(expiresAt,state) |
| outboxEvents | eventType, aggregateId, payload (IDs only), dedupeKey, status:pending/dispatched/failed, attempts, nextAttemptAt, traceId | U(W,dedupeKey); I(status,nextAttemptAt) |
| idempotencyRecords | actorId, operation, key, requestHash, resultRef?, status, expiresAt | U(W,actorId,operation,key); TTL(expiresAt,0) only after safe completion |
| processingJobs | targetType,targetId, generationId?, kind, status, attempts, jobKey, lastError?, traceId | U(W,jobKey); I(W,status,updatedAt) |

Usage budgets reserve before expensive provider work and reconcile actual consumption; unknown provider metrics remain null. Notifications contain minimal sensitive details; email delivery via outbox, dedupe by effect key. Audit expiry = one year from event; TTL is asynchronous, not a precise deletion deadline. Operational scans using service identity must be narrowly scoped; no global tenant bypass in user-facing paths.

## 5. Qdrant design

Collection per compatible embedding/index configuration and environment, shared by tenants; e.g. `ci_dev_<configHash>`. Config identity includes exact model/version/dimension, prefixes, chunking, sparse encoder and distance. Production and experiments isolated by collection or immutable generation with enforced namespace; separate credentials/environments. No cross-model vector comparisons. Verify model dimensions at runtime before upserts. Multiple providers supported, only active/configured models indexed on demand.

Named vectors `dense` (dimension per configuration, cosine proposed) and `sparse` (indices + values from chosen sparse encoder; implementation pending validation). Point ID deterministic UUID from workspace, source, config, generation and chunk ordinal. Payload:

```json
{"workspaceId":"w1","projectId":"p1","sourceType":"version","sourceId":"v1","documentId":"d1","chunkId":"c1","configId":"cfg1","generationId":"g1","category":"contract","approvalState":"approved","isDeleted":false,"conversationId":null,"locator":{"page":42,"clause":"12.3"}}
```

Create payload indexes for workspaceId, projectId, sourceId, configId, generationId, conversationId and frequently used category/status fields. Tenant filter mandatory in both dense and sparse queries. Resolve active allowed versions/generations in MongoDB before retrieval; apply filters and revalidate candidates against authoritative MongoDB state before context, reranking, citation and export. Never trust stale Qdrant flags as authorization. Fail closed on missing source/manifest. RRF merges ranks, custom score/metadata rerank follows. Parent expansion checks scope and same generation. Qdrant stores no authoritative permissions. Rebuild indexes from retained authorized sources and manifests.

## 6. R2 object design

Private buckets per environment; key generated by server, never original filename or client path. Suggested `workspaces/{W}/projects/{Pj-or-workspace}/documents/{D}/versions/{V}/original` and `workspaces/{W}/conversations/{C}/attachments/{A}/original`; derivatives under immutable generation paths. Metadata includes checksum/content type. Short-lived signed URLs bound to exact object and operation; verify actual size/type/checksum on completion, quarantine unsafe files. No bucket listing for browser. Protect extracted artifacts and backups equivalently. Revocation cannot recall already downloaded bytes or unexpired signed links.

## 7. State transitions and consistency

| Operation | Atomic authoritative change | Async work / recovery |
|---|---|---|
| Register | personal workspace + owner membership idempotent | reconcile after auth creation if crash |
| Upload complete | verify intent, mark uploaded, insert job/outbox | parse/OCR, chunk, index; deterministic point IDs |
| Approve revision | verify independent reviewer, write decision and state | activate only clean ready current revision; compare-and-set pointer |
| New revision indexed | mark verified manifest ready | activate if approved and newer; old active remains if new fails; stale warning |
| Soft delete | set deletedAt/purgeAfter, deny retrieval immediately | remove points/derivatives on purge after 30 days; retries/reconciliation |
| Restore | clear deletion if before purge and valid | verify/rebuild eligible index before serving |
| Attachment expiry | deny by expiresAt immediately; mark unavailable | remove bytes, chunks, points, excerpts; retain conversation |
| Agent approval | store exact digest and decision | resume durable execution; recheck scope/digest; dedupe mutation |
| RAG promotion | switch pointer with expected revision | retain old pointer for rollback; retire unused generation safely |

Use transactions for related Mongo writes on supported Atlas deployment; optimistic version check for competing edits; outbox dispatch at least once with idempotent handlers. Purge/restore mutually exclusive via state/lease. Do not use Mongo TTL to remove document/attachment metadata before cross-store cleanup. Retry bounded, exponential backoff with jitter proposed; quarantine partial generations; monitor and reconcile orphaned objects/points. Archive project excludes default active search but preserves authorized history.

## 8. Example Mongoose schema pattern (illustrative)

```ts
const DocumentSchema = new Schema({
  workspaceId: { type: Schema.Types.ObjectId, required: true, immutable: true },
  projectId: { type: Schema.Types.ObjectId, default: null, immutable: true },
  title: { type: String, required: true, trim: true },
  activeVersionId: { type: Schema.Types.ObjectId, default: null },
  deletedAt: { type: Date, default: null },
  purgeAfter: { type: Date, default: null },
  rev: { type: Number, default: 0, required: true }
}, { timestamps: true, strict: 'throw' });
DocumentSchema.index({ workspaceId: 1, projectId: 1, deletedAt: 1, updatedAt: -1 });
// All access through scoped repository; schema is intentionally abbreviated.
const doc = await Document.findOne({ _id: documentId,
  workspaceId: ctx.workspaceId, projectId: { $in: allowedProjectIds }, deletedAt: null });
```

Workspace-level access requires a separately authorized null-project branch; do not add null to all queries indiscriminately. Validate filters and projections on population/aggregation. Use Decimal128 conversion and an arbitrary-precision decimal library for calculations. Keep auth adapter connection lifecycle separate from Mongoose models.

## 9. Retention, backup and security

| Data | Rule |
|---|---|
| Invitation | expires 7 days; hash only; cleanup after operational retention |
| Temporary attachment | 7 days; immediately deny on expiry, durable purge |
| Soft-deleted document | recover 30 days, then permanent purge of content and derived index |
| Audit | 1 year; minimal metadata, no document text or secrets |
| Conversations | retained on attachment expiry; explicit deletion supported; broader retention TBD |
| Agent/evaluation/usage artifacts | configurable retention proposal, exact durations TBD |
| Backups | encrypted restricted backups; expiry and RPO/RTO TBD; restore must reapply deletion/revocation tombstones |

Minimize PII, sanitize logs, segregate credentials, TLS, least privilege, provider privacy gates; synthetic/anonymized development data. Source deletion and access changes invalidate cached results and dependent exports. Legal/engineering decisions remain human. No billing, procurement, structural calculation or native CAD/BIM analysis collections in MVP.

## 10. Migration, seed and verification

Version migrations with explicit index creation; maintain compatibility during rollout; dry run and backup before destructive change. Seed only fictional workspaces/projects, role fixtures, approved/pending/rejected revisions, failed indexing, expired attachments, conflicting standards, BOQ rows and 50 verified evaluation questions (dataset content to be authored). Verify two-tenant isolation, unauthorized ID lookups and aggregate joins, concurrent approval/activation, restore/purge races, duplicate jobs, Decimal128 totals, approval replay, permissions revoked mid-run, experiment isolation and backup restoration. Manual initial testing approved; automated critical gates recommended before confidential production use.

## 11. Open decisions

Exact model versions/dimensions, sparse encoder, package compatibility, file limits, upload URL TTL, job retry counts, budget defaults, retention for non-specified entities, approval expiry and independent agent reviewer policy, backup strategy, host and production embeddings remain pending. Physical schema/index choices, rounding policy, outbox and idempotency design are proposals; no migrations, load tests or database implementation have been executed.
