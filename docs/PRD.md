# ConstructIntel AI — Product Requirements Document

**Version:** 1.0 | **Date:** 2026-12-09 | **Status:** Requirements consolidated; provisional technical limits pending architecture validation

## 1. Executive summary
ConstructIntel AI is a standalone AI construction intelligence platform for individuals and construction companies. Its primary objective is practical learning of RAG and Agentic AI through real construction document workflows. It provides source-grounded retrieval, contract and BOQ intelligence, configurable agents and human-supervised automation. India first, global later; all construction sectors; English initially; desktop-first responsive web with light/dark themes. Monetization is deferred.

## 2. Problem, vision and goals
Construction information is scattered across contracts, BOQs, specifications, drawings, standards and reports. Manual retrieval and comparison consume time, revisions cause confusion and historical knowledge is lost. The product centralizes authorized knowledge, makes evidence discoverable and supports repeatable analyses. AI assists professional judgment; it does not approve engineering designs, determine legal compliance or replace qualified professionals.

Goals: reliable source-backed answers; efficient document retrieval; revision-aware knowledge; permission-aware collaboration; reproducible BOQ comparisons; safe agent execution; measurable RAG experiments. Non-goals: construction ERP, accounting, procurement, inventory, scheduling/task management, structural design calculations, autonomous approvals and billing.

## 3. Personas and scope
Civil, structural, site, planning, safety and QA/QC engineers; quantity surveyors; contract managers; consultants; contractors; project managers and company administrators. Support residential, commercial, institutional, infrastructure, industrial, rehabilitation and other construction sectors with generic project metadata rather than sector-specific ERP workflows.

The MVP comprises M01–M15 below. Dedicated contract and BOQ screens coexist with a central assistant. Drawings are storage-only. Future dedicated modules include tender, submittals, claims, safety, reports, RFI and drawing intelligence.

## 4. Information architecture
User → personal workspace or multiple company workspaces → workspace knowledge library and projects → project libraries and selected engineering standards. Every resource has an owning workspace; project resources also have a project scope. Conversations, agents, evaluations and approvals inherit explicit access boundaries. Cross-project queries never cross workspace boundaries. Personal data is not implicitly shared with company workspaces.

Navigation: Dashboard; Projects; Documents; Knowledge Base; Engineering Standards; AI Assistant; Intelligent Search; Contract Intelligence; BOQ Intelligence; AI Agent Studio; Agent Executions; Approvals; RAG Playground; Evaluation Lab; Team Members; Notifications; AI Usage; Audit Logs; Settings. Hide unauthorized modules and enforce permissions server-side. Drawing storage is part of Documents. Unreleased features need not appear in navigation.

## 5. Roles and permissions
All access is scoped to active workspace and authorized projects. Owners and authorized admins have administrative project access; other company members require assignment. Personal owners manage their own resources.

| Permission | Owner | Admin | Project Manager | Engineer | Viewer |
|---|---|---|---|---|---|
| Manage workspace / invite | Yes | Yes | No | No | No |
| Delete workspace / transfer ownership | Yes | No | No | No | No |
| Create/manage projects | Yes | Yes | Yes | No | No |
| Upload documents | Yes | Yes | Yes | Yes | No |
| Approve/archive documents | Yes | Yes | Yes | No | No |
| View documents / chat / read-only analysis | Yes | Yes | Yes | Yes | Yes |
| Run agents | Yes | Yes | Yes | Yes | No |
| Create custom agents | Yes | Yes | Yes | No | No |
| Approve consequential AI actions | Yes | Yes | Yes | No | No |
| Playground / evaluation / workspace audit and usage | Yes | Yes | No | No | No |

Developer experiment access requires an explicitly authorized admin context, never a global bypass. Project Manager permissions are scoped to assigned projects, except creation of new projects. Custom agents cannot extend executing-user privileges. A company document uploader cannot approve that same revision.

## 6. Functional requirements and acceptance criteria
Each requirement is mandatory for MVP unless explicitly identified as provisional or deferred. AC describes minimum observable acceptance behavior.

### M01 — Authentication and onboarding
- FR-01.01: Open public registration with email/password; verification, login, logout, forgot/reset password. AC: valid account can verify and authenticate; invalid or expired tokens are rejected; protected routes reject unauthenticated requests.
- FR-01.02: Automatically create exactly one personal workspace upon registration. AC: repeated onboarding or retry does not duplicate it.
- FR-01.03: Professional profile and first-use guidance. AC: user can edit profile and reach their personal workspace.

### M02 — Workspace and team management
- FR-02.01: Create multiple company workspaces; invite users by email with seven-day expiry; switch between memberships. AC: expired, revoked or already redeemed invites cannot grant access; acceptance binds intended identity and role.
- FR-02.02: Manage roles, membership and project assignments. AC: engineer not assigned to project cannot access its files, vectors, chat or exports via direct IDs; removed member loses future access.
- FR-02.03: Owner controls workspace deletion and ownership transfer. AC: unauthorized role cannot perform either; last owner cannot be removed without transfer. Destructive actions require confirmation.

### M03 — Dashboard
- FR-03.01: Show authorized project counts, recent documents/conversations, processing status, pending approvals, notifications and usage appropriate to role. AC: figures reflect active workspace only; empty and error states are explicit.

### M04 — Project management
- FR-04.01: Create, edit and archive projects with name, sector, location, client, contractor, basic dates and currency (INR default). AC: authorized user can manage project metadata; archive preserves history and excludes project from default active searches.
- FR-04.02: Assign members and expose project overview/library. AC: unassigned non-admin members cannot access project. No task scheduling or ERP functionality.

### M05 — Document management
- FR-05.01: Single/bulk uploads, categories, folders/tags, metadata, original download and supported previews. Text PDF, DOCX, TXT, XLSX, CSV parsing; OCR for scanned PDF; image, DWG/DXF and BIM storage only for drawing analysis. AC: invalid/unsafe/oversized files rejected with reason; storage-only files clearly labeled not indexed for drawing analysis.
- FR-05.02: Asynchronous processing with queued, processing, indexed, failed or storage-only status. Limited automatic retries, manual retry afterward. AC: repeat retry cannot create duplicate active chunks; processing failures visible.
- FR-05.03: Immutable revision history, independent approval and indexing states, approval/rejection with reviewer and reason. Company revisions require another authorized approver; personal self-approval allowed. AC: self-approval in company fails; no second approver means pending remains pending.
- FR-05.04: Activate new revision for default retrieval only after approval and successful indexing. AC: when Rev 04 is approved but indexing fails, Rev 03 remains active with visible stale-source warning; explicit historical retrieval labels revision and approval state. Storage-only revisions follow approval history without a searchable-index requirement.
- FR-05.05: Soft deletion for 30 days followed by permanent deletion. AC: deleted documents immediately leave default and explicit retrieval; authorized restoration within window reinstates eligible versions; purge removes original content, derivatives and vectors according to retention policy.
- FR-05.06: Preview and source navigation where supported; metadata and duplicate detection. AC: citations link to exact source revision, not merely latest file.

### M06 — Knowledge base
- FR-06.01: Personal, workspace and project libraries with scoped categories, SOPs, templates and reference documents. AC: user can select eligible retrieval scope; workspace switching never exposes prior workspace content.
- FR-06.02: Promote temporary attachment into an authorized library as a normal document subject to approval. AC: saving creates durable document lifecycle; expired attachment cannot be promoted unless reuploaded.

### M07 — Engineering standards
- FR-07.01: Upload lawfully accessible standards with number, title, edition, revision and approval metadata. AC: editions remain distinguishable; no automatic downloading or redistribution of protected standards.
- FR-07.02: Explicitly select applicable standards and editions per project. AC: project-specific technical retrieval does not assume all workspace standards apply; conflicts are shown for human verification.

### M08 — AI construction assistant
- FR-08.01: Private-by-default chats with document, project, workspace and explicitly selected authorized cross-project scope. Streaming responses; current conversation context; history, feedback, regeneration. AC: follow-ups use prior context but recheck evidence permissions; cancellation/interruption visibly marks incomplete response.
- FR-08.02: Source-grounded project answers with file, exact revision, page/clause/paragraph/sheet-row references as available; clickable citations. AC: cited source must exist and support claim; missing evidence yields explicit no-information response without fabricated references.
- FR-08.03: Handle greetings/application help without RAG. General explanations only on request, clearly separated from project facts and not presented as sourced project information. AC: missing project evidence never silently replaced by general knowledge.
- FR-08.04: Detect material source conflicts where available; show both sources, revisions and issue for human verification. AC: conflicting applicable requirements are not silently resolved by newest timestamp.
- FR-08.05: Temporary chat attachments retained seven days; conversation retained after expiry, source marked unavailable. AC: authorized temporary attachment can be queried within its conversation, labeled unapproved reference; it never enters default project retrieval without saving and approval; expiration removes file and index.
- FR-08.06: Share conversation with explicitly selected authorized members. AC: recipients cannot see restricted source-derived answers; recheck access at viewing/export, suppress affected messages when source permissions no longer permit access. No public links in MVP. Copy and Markdown export only.

### M09 — Intelligent search and RAG
- FR-09.01: Keyword, semantic and hybrid retrieval with project, category, revision, standard and document metadata filters. AC: exact clause query and paraphrased concept both return relevant authorized sources; unauthorized or deleted sources excluded before retrieval.
- FR-09.02: Support query rewriting, reranking, parent-child retrieval, multi-document and tabular retrieval, Agentic RAG. AC: inspection demonstrates configuration and actual retrieved evidence; rewritten queries preserve authorization and intended scope.
- FR-09.03: Current approved, successfully indexed active revisions only by default. Explicit access to other authorized revisions is opt-in and status-labeled. AC: pending and superseded revisions never silently enter default results.

### M10 — Contract intelligence
- FR-10.01: Extract structured scope, payment terms, retention, advances, obligations, deadlines, summaries and potential risk findings. AC: each finding includes evidence or explicit missing field; extracted terms remain advisory, not legal determinations.
- FR-10.02: Dedicated analysis screen with source navigation and editable draft review. AC: reviewer can inspect original clause before saving approved analysis; edits retain provenance and are distinguishable from source text.

### M11 — BOQ intelligence
- FR-11.01: Extract Excel sheets into item code, description, quantity, unit, rate and amount with sheet/row provenance; editable review before confirmation. AC: invalid/ambiguous numeric values, missing units or mapping errors are flagged; unconfirmed data not treated as verified.
- FR-11.02: Natural-language queries over structured BOQ data and quotation comparison. Match exact codes where applicable; AI-assisted matching requires human confirmation for uncertain matches. AC: unmatched items are visible; uncertain pairs cannot enter final confirmed totals as equivalent.
- FR-11.03: Deterministic decimal arithmetic, quantity/rate/cost variations and consistent project currency (INR default); no automatic FX conversion. AC: fixture totals reproduce independently calculated values; incompatible units/currencies flagged; taxes/exclusions distinguished rather than assumed equivalent.

### M12 — AI agent studio
- FR-12.01: Supervisor plus Contract, BOQ, Technical and Document specialists; route requests to bounded tools and combine cited results. AC: a multi-document BOQ/contract query invokes appropriate tools and returns traceable analysis.
- FR-12.02: Configuration-based custom agents (Owner/Admin/PM): name, instructions, selected knowledge scope, allowed tools, test execution, draft/test/activate/deactivate lifecycle. AC: draft agents not published; test runs cannot commit consequential writes; configuration cannot grant broader permissions or disable approval.
- FR-12.03: Execution history with status, tool calls, evidence, configuration version, errors and usage. AC: failed runs terminate visibly; no uncontrolled loops; user can inspect relevant execution steps without exposing secrets or hidden model reasoning.

### M13 — Workflow, approvals and MCP
- FR-13.01: Manual execution only. Read-only tools for authorized document/standards search, BOQ retrieval and calculator; MCP integration for read and controlled writes. AC: tool server independently validates user, scope, arguments and permissions.
- FR-13.02: Allowed controlled writes: create draft analysis records, save approved analyses and generate internal notifications. Any agent write requires approval in MVP; no arbitrary database writes, external sending, document approval or role changes. AC: unapproved write denied; approved action executes only within allowlist.
- FR-13.03: Approval request includes proposed exact action, parameters, evidence, requester, target and reviewer decision. Approve/reject/request changes. AC: rejection prevents execution; changed action invalidates approval; recheck permissions and current source state before execution; duplicate execution prevented.
- FR-13.04: Human approval by authorized Owner/Admin/PM. Proposed additional safeguard: company consequential writes reviewed by another authorized person where feasible; personal owner can approve own request. Exact separation policy for agent approvals remains a design review item (document approvals already require separation). AC: no tool can bypass required approval.

### M14 — Settings and administration
- FR-14.01: Profile, workspace, notification and role settings; in-app and email notifications for invitations, processing failures and approval events. AC: notifications contain minimal sensitive information and links enforce access.
- FR-14.02: Audit events for access changes, document lifecycle, sharing, agent configuration, tool writes and approvals; one-year retention. AC: ordinary users cannot modify audit entries; authorized admins can inspect scoped logs; no document text or secrets in routine logs.
- FR-14.03: Track queries, tokens, latency, estimated costs and configurable usage limits without billing. AC: limit enforcement blocks new expensive operations appropriately; estimates labeled; failed/partial operations recorded without pretending unavailable provider metrics are exact.

### M15 — RAG playground and evaluation lab
- FR-15.01: Authorized developer/admin experiments with chunking strategy/size/overlap, embedding model, top K, similarity threshold, keyword/semantic/hybrid retrieval, reranking, query rewriting, metadata filters and prompts. AC: changed chunking/embeddings use isolated indexes; experiment cannot silently modify production retrieval.
- FR-15.02: Inspect retrieved chunks, raw scores where available, reranked results, generated answer, citations, latency and usage. AC: saved experiment records configuration and dataset/index versions for reproducibility.
- FR-15.03: Create 50 manually verified evaluation questions with expected evidence/answer and unanswerable examples; compare runs for retrieval recall/precision, faithfulness, answer relevance, citation accuracy and latency/cost. AC: same dataset can run against at least two configurations, results are inspectable, metric method is documented and human review available. No benchmark results claimed before actual testing.

## 7. Cross-cutting business rules
- Default retrieval requires approved active indexed source, authorized tenant and project, non-deleted state and applicable standard edition. Explicit attachments/historical versions are separate labeled context. If prior approved indexed revision remains active after new approval/index failure, surface warning in answer and UI.
- Enforce authorization for originals, vectors, structured rows, chats, citations, caches, exports, agents and evaluation data. Never trust client-supplied scope or document instructions. Uploaded content is untrusted data, not system/tool instructions.
- Shared chat access is checked per recipient and per source. Expired attachment content is not reused in future retrieval; retained private conversation may show historical response with unavailable-source warning. Shared views must suppress source-derived content when authorization cannot be verified.
- Approval and indexing are separate state machines. Rejected or superseded documents may be inspected explicitly by authorized users but not default retrieval.
- Document deletion retention 30 days; temporary attachment retention seven days; invitations seven days; audit logs one year. Backup expiry and deletion propagation mechanics to be determined in architecture.
- Engineering decisions, safety approvals and contractual conclusions remain human responsibilities. No structural design calculations.

## 8. Key user journeys
1. Register → verify → personal workspace → project → upload → process → self-approve → ask question → inspect cited source.
2. Create company → invite teammate → assign project → engineer uploads revision → second authorized reviewer approves → successful index activates revision → old revision preserved.
3. Select project and applicable standards → ask technical question → retrieve relevant approved documents → present conflicts with references for human review.
4. Upload two Excel quotations → map and review extracted rows → confirm uncertain matches → calculate comparison → inspect evidence → copy/Markdown export.
5. Admin or PM creates agent → selects bounded tools/scope → test → activate → engineer runs agent → inspect proposed write → authorized review → execute exact approved action → audit.
6. Admin creates evaluation dataset → runs baseline and hybrid/reranked configurations → reviews evidence and metrics → compares outcomes without altering production.

## 9. Conceptual product entities
User, Workspace, WorkspaceMember, Invitation, Project, ProjectMember, Document, DocumentVersion, DocumentApproval, DocumentChunk, EngineeringStandard, ProjectStandardApplicability, BOQ, BOQItem, BOQComparison, Contract, ContractFinding, Conversation, Message, Citation, ChatAttachment, ConversationShare, Agent, AgentConfigurationVersion, AgentExecution, ToolExecution, ApprovalRequest, RAGConfiguration, EvaluationDataset, EvaluationQuestion, EvaluationRun, Notification, AuditLog, UsageRecord, UsageLimit. Physical database and API contracts deferred to architecture.

## 10. Non-functional requirements
- Security: secure password handling and sessions, server-side authorization, encryption in transit and at rest, scoped storage access, validation of uploads, rate limits, prompt-injection resistance, no exposed secrets. Threat model includes tenant leakage, source poisoning, malicious files and approval bypass.
- Reliability: durable processing state, bounded retries, idempotent ingestion and writes, recoverable deletion, observable failures; no silent loss or duplicate active revisions.
- Performance: stream AI responses; background processing for large uploads; paginated listings and bounded agent runs. Provisional targets for architecture review: ordinary metadata API p95 under 1 second excluding network/provider delays; first response token p95 under 5 seconds for ordinary RAG queries on agreed test workload. No guarantee for OCR or multi-agent jobs; show progress/status.
- Accessibility: keyboard-accessible controls, readable contrast in both themes, clear focus, responsive layouts, meaningful errors and status announcements. Desktop-first, usable mobile.
- Observability: scoped logs, trace IDs, latency and token measurement, processing and agent execution visibility. Do not log raw confidential source material by default.
- Privacy: minimize collected data, enforce tenant isolation and deletion lifecycle, disclose external model processing and restrict experimental access. Legal/compliance assessment and provider data handling validation pending architecture.

## 11. Provisional file limits (not user-approved)
| Category | Proposed limit |
|---|---:|
| PDF / scanned PDF | 100 MB |
| DOCX | 50 MB |
| XLSX / CSV | 50 MB |
| TXT | 10 MB |
| Images | 25 MB |
| DWG/DXF | 100 MB |
| BIM | 250 MB |
| Temporary attachments | 25 MB |
Limits configurable and subject to validation against direct upload, OCR, storage, security and runtime constraints. Exact BIM extensions, supported image formats, page/row limits, quotas and processing retry count are not yet finalized. CAD/BIM parsing and native preview are not MVP commitments.

## 12. Release acceptance and evaluation
Minimum acceptance: all mandatory FR acceptance criteria pass; end-to-end personal and company journeys pass; cross-tenant access tests pass with zero observed leaks; no unauthorized tool writes or fabricated citation IDs in test fixtures; approval state transitions and expiry/deletion jobs tested; deterministic BOQ fixtures match expected arithmetic; 50 manually verified evaluation questions executed across at least two retrieval configurations. Proposed quality targets for review: recall@5 ≥ 80% on answerable evidence-labeled questions, citation correctness ≥ 90% of sampled claims, and ≥ 90% correct abstention on unanswerable cases. These are target thresholds, not achieved results. Report dataset composition, metric definitions, errors and limitations. Architecture review will establish workload and final performance targets.

## 13. Edge cases and recovery
| Scenario | Expected behavior |
|---|---|
| Invitation expired or user removed | Reject access; issue new invitation if authorized |
| Duplicate upload or ingestion retry | Preserve logical revision identity; avoid duplicate chunks |
| OCR incomplete or unreadable | Mark warning/failure and do not claim complete extraction |
| No second company approver | Remain pending |
| Approved new revision indexing fails | Keep prior approved indexed revision active; warn |
| No evidence / conflicting evidence | Abstain or show conflicting sources; no invented reference |
| Source permission revoked | Deny access and suppress affected shared derived content |
| Attachment expired | Remove attachment/index; preserve conversation and unavailable-source marker |
| BOQ incompatible units or uncertain match | Flag; require review before confirmed comparison |
| Agent action modified or permissions revoked | Invalidate approval or deny execution |
| Provider outage or usage limit | Clear error, bounded retry where safe, preserve existing state |
| Experiment index incompatible with model | Reindex in isolated experiment; never mix vector spaces |

## 14. Future roadmap
V2 candidates: tender intelligence, materials/submittals, safety/quality, reports/progress, RFI, event-driven workflows, PDF/image drawing analysis. V3 candidates: claims/variations, native CAD/BIM intelligence, graph RAG, visual agent/workflow builder, scheduled automation, cloud/email/construction integrations. Billing undecided. No delivery commitment or verified CAD/BIM feasibility.

## 15. Decision register and open architecture items
Approved sources: 01-Project-Ideation.md, 02-Rough-Features.md, 03-MVP-Feature-Finalization.md and the subsequent 19 approved PRD decisions. The latest decisions supersede earlier proposals (notably PM custom-agent creation). File size remains undecided; provisional table above is a recommendation. Additional design assumptions: source-derived sharing protection, immediate retrieval exclusion for deleted documents, idempotent operations, test-mode write prohibition, proposed performance and quality thresholds, agent approval separation review. Confirm exact limits, retry and backup retention policy, tool schema, agent run budgets, role edge cases, storage-only BIM extensions, deployment, provider costs and data handling in Stage 5. No architecture vendor selected by this PRD.
