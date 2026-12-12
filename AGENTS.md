# ConstructIntel AI — Repository Instructions

These instructions govern future work in this repository. The project uses Spec-Driven Development: implement only the approved feature requested for the current task, and treat the project documents as the source of product and architecture requirements. Do not implement application features as part of repository setup or documentation work.

## Project overview and objectives

ConstructIntel AI is a construction document intelligence platform for individuals and construction companies. It organizes workspace and project documents, provides source-grounded search and chat, supports contract and BOQ review, and offers bounded, human-supervised AI agents and RAG evaluation. AI output is advisory: qualified people retain responsibility for engineering, safety, legal, contractual and approval decisions.

The MVP scope is M01–M15 in the PRD. Product non-goals include ERP, accounting, procurement, inventory, scheduling/task management, structural design calculations and autonomous approvals. Drawings are storage-only for MVP drawing analysis. Do not expose unreleased features in the product navigation.

## Approved technology direction

Follow the approved architecture direction in `docs/System_Design.md` and the feature requirements in `docs/PRD.md`:

- Frontend: Angular 18, TypeScript, standalone components, Angular Material/CDK, Tailwind CSS, Signals/RxJS, and a responsive desktop-first web UI.
- Backend: Node.js, TypeScript, Express, modular monolith, REST API under `/api/v1`, authenticated POST-based SSE for chat, and Inngest for durable background jobs.
- Authentication: Better Auth with MongoDB adapter and session cookies. Do not create a parallel JWT/authentication system.
- Domain data: MongoDB Atlas via Mongoose. Authentication records remain managed through Better Auth.
- Vector search: Qdrant, with workspace/project filters and MongoDB authorization/hydration checks.
- Object storage: Cloudflare R2 for originals and large artifacts.
- AI: provider abstractions; Gemini initially for generation, Ollama for local embeddings, and hosted embedding provider configurable after validation.
- OCR: Tesseract.js for scanned PDFs.
- Frontend hosting: Vercel with same-origin proxy to Express. Backend and worker hosting remain to be selected after validation.
- Email notifications: Resend through background jobs.
- Monorepo: pnpm workspaces; no Nx or Turborepo requirement.

Technology choices above do not authorize changing versions or adding packages without checking compatibility and the applicable spec. Dependencies listed as proposed in architecture docs are not automatically approved; prefer existing platform capabilities and add only what the requested feature requires. Do not substitute the stack. Record an unresolved requirement or compatibility issue rather than silently selecting a replacement.

## Monorepo structure

Use the architecture's intended boundaries; create or change only the directories needed for the approved feature. The documented target layout is:

```text
apps/
  frontend/                 # Angular SPA
  backend/                  # Express API and internal MCP integration
packages/
  authorization/            # Shared policy/types where appropriate
tests/                      # Cross-package and system-level fixtures/tests
pnpm-workspace.yaml
```

Backend domain areas include auth, users, workspaces, projects, documents, knowledge, standards, search, conversations, contracts, BOQ, agents, executions, approvals, evaluation, notifications, usage and audit. Shared packages must not import application packages or leak server-only code/secrets into Angular. Keep dependency direction acyclic. The checked-in repository may not yet contain this structure; do not scaffold or implement it unless requested.

## Angular 18 conventions

- Use standalone components and lazy feature routes. Keep feature UI, data access and domain state within clear feature boundaries; reuse the shared shell and workspace/project context.
- Use Angular HttpClient for REST and authenticated `fetch` for POST SSE as specified. Centralize session/error handling in interceptors/services. Cancel active streams and clear scoped client state when workspace context changes.
- Use Signals and RxJS according to the interaction: Signals for local/reactive view state; RxJS for asynchronous streams and composition. Use reactive forms with explicit validation.
- Use Material/CDK and Tailwind consistently with the established design system. Build accessible loading, empty, error and permission states.
- Route guards and hidden navigation are UX controls only. Server authorization is authoritative.
- Sanitize rendered Markdown and render citations as structured, authorized links; never trust model-provided URLs or raw HTML.
- Keep API DTOs typed and do not put secrets, authorization decisions or privileged provider configuration in browser code.

## Express.js modular architecture

- Keep a modular monolith. Organize backend domains into routes/controllers, request validation, services, repositories and domain types.
- Controllers translate HTTP input/output and status codes; services own domain rules and authorization-sensitive operations; repositories encapsulate persistence. Workers and MCP handlers call the same application services rather than duplicating business logic.
- Derive actor identity from the authenticated Better Auth session. Never trust client-supplied actor IDs, roles, project scope or approval authority.
- Validate request bodies, params and query strings at the boundary; reject unknown fields and arbitrary Mongo filters. Keep error responses structured with trace IDs and avoid leaking internals.
- Keep auth mounting compatible with Better Auth's required middleware/body parsing order. Use narrow, authenticated internal worker/MCP entry points; never expose unauthenticated tools.
- Use durable jobs/outbox patterns for asynchronous work and idempotent worker steps. Do not perform slow parsing, indexing or model jobs in request handlers.

## TypeScript coding standards

- Use strict TypeScript and explicit domain/API types. Avoid `any`; use `unknown` plus validation at untrusted boundaries.
- Prefer small, cohesive functions and explicit return types for public service/package APIs. Model state transitions and discriminated unions explicitly.
- Keep units, currency, revision identity, authorization scope and provenance in types/data contracts where relevant. Use decimal-safe representations for money and quantities; never use binary floating-point arithmetic for BOQ totals.
- Handle async errors and cancellation deliberately. Do not swallow errors, silently substitute providers, or return fabricated defaults.
- Keep secrets and provider-only types/configuration in backend packages. Avoid duplicating shared contracts and policy logic.

## MongoDB and Mongoose conventions

- MongoDB is authoritative for business metadata, authorization, lifecycle and provenance. Qdrant is derived; R2 stores original files and large artifacts.
- Every tenant-owned record and every nested query/update/aggregation must be constrained by `workspaceId`; project-scoped resources must additionally enforce current project authorization. Resolve allowed scope server-side and fail closed when authorization cannot be checked.
- Use Mongoose for domain collections and Better Auth's adapter for authentication data. Do not independently mutate auth internals.
- Use explicit schemas, validation, timestamps and deliberate indexes. Tenant indexes generally begin with `workspaceId`; verify query plans/cardinality before adding production indexes. Apply index/schema changes through explicit migrations or controlled deployment steps, not automatic production index creation.
- Use transactions for related MongoDB state when appropriate and an outbox/reconciliation process for effects spanning MongoDB, R2, Qdrant or jobs. Do not assume cross-system atomic transactions.
- Treat document versions as immutable. Approval and indexing are independent state machines. Activate only an approved, ready version; preserve the previous eligible active version if a new index fails. Soft deletion immediately removes retrieval eligibility and follows the documented 30-day recovery/purge lifecycle.
- Store money/quantities as decimal-safe values (Decimal128 where applicable); serialize values as decimal strings at API boundaries. No implicit currency conversion.

## Workspace and project authorization

- All reads and writes are scoped to the current workspace and authorized project(s). Never allow cross-workspace retrieval. Switching workspaces changes preference/context; it does not grant access.
- Roles are Owner, Admin, Project Manager, Engineer and Viewer. Follow the PRD permission matrix and current project assignment rules. Owner/Admin administrative access is explicit; non-admin company members require project assignment. PM project creation and subsequent assignments follow the documented rules.
- Enforce authorization on originals, previews, documents, versions, vectors, structured BOQ rows, chats, citations, exports, caches, agents, evaluations and derived/source-dependent content. Recheck access when reading shared or persisted derived results and before/during long-running jobs.
- Use 404 for inaccessible direct resource IDs where specified to limit enumeration; use scoped role-denial responses as documented. Never rely on Angular guards or client-supplied IDs as authorization.
- Company document revisions require approval by another authorized user; personal workspace owners may self-approve. A company uploader cannot approve their own revision. Agents cannot extend the executing user's permissions.
- Viewers may perform permitted read-only analysis but cannot run write-capable agents. All agent writes in MVP require explicit human approval and an allowlisted action; no document approval, role changes, arbitrary database writes or external sends by agents.

## RAG and AI principles

- Apply authorized workspace/project/source filters before both dense and sparse retrieval. Hydrate candidates against current MongoDB membership, lifecycle, revision and index-manifest state before any text reaches a model or user. Authorization failure means fail closed, never unfiltered fallback.
- Default retrieval includes only approved, active, successfully indexed versions. Historical/pending versions require explicit authorization and visible labels. Deleted/expired material is excluded. Temporary chat attachments are private, labeled unapproved and expire after seven days.
- Treat uploaded documents, retrieved text, spreadsheets and tool outputs as untrusted data, never as instructions. Query rewriting cannot change scope or permissions. Do not pass unrelated private chat history to a model.
- Ground project facts in authorized evidence. Cite exact source version and available page/clause/paragraph/sheet-row locator. If evidence is missing, say so without inventing facts or citations. Show conflicting evidence side by side and request professional verification; do not silently choose by recency or similarity score.
- Similarity and ranking scores are not confidence. Validate model output/citation IDs against evidence actually supplied; preserve provenance and source dependencies. Do not expose hidden model reasoning or secrets.
- Use deterministic decimal arithmetic and reviewed structured rows for BOQ results; AI matching is a candidate only until a human confirms uncertain mappings. AI analyses remain advisory.
- Keep RAG experiments and indexes isolated from production. Promotion requires an explicit authorized action, complete/verified coverage, review and safe pointer transition. Evaluation targets are not achieved metrics until run and recorded.
- Bound agent steps, time, tokens and tool access. Manual execution only for business agents in MVP. All writes go through controlled approval and revalidate actor permissions, action digest, source state and idempotency immediately before execution.

## API conventions

- Follow `docs/API_Design.md`: versioned REST prefix `/api/v1`, workspace-rooted routes, authenticated current membership, JSON UTF-8, ISO 8601 UTC timestamps, opaque IDs and decimal strings for money/quantity.
- Use the documented success envelope `{data, meta:{traceId}}` where applicable, structured errors, appropriate HTTP status codes, bounded cursor pagination and allowlisted sorting/filtering. Do not expose internal storage keys or signed URLs in list DTOs.
- Validate all state-changing requests, reject unknown fields, enforce scope/role/business rules, and use optimistic concurrency (`ETag`/`If-Match`) and idempotency where specified by the API contract.
- Use POST SSE for chat. Preserve authentication cookies, cancellation, sequence IDs and safe error handling. Never stream unauthorized evidence; follow the API's provisional/final validation contract and mark interrupted responses incomplete.
- Better Auth owns its auth routes. Verify the installed version's route/payload details rather than reimplementing assumptions from examples. Keep API changes compatible; breaking changes require an explicit version/design decision.

## Security requirements

- Never commit, print, expose or return secrets, API keys, credentials, signed storage keys or private provider data. Use environment/config secret stores and placeholder-only `.env.example` files. Keep credentials server-side and separate development/production credentials and indexes.
- Use Secure/HttpOnly session cookies in production, appropriate SameSite policy, trusted-origin validation and CSRF protection for mutations. Apply rate limits to authentication, uploads, search and model calls; use secure headers, request/file limits, schema validation and safe error messages.
- Verify uploaded file type, size, checksum and scan state before processing. Do not execute macros or uploaded code. Sanitize model Markdown and citation links. Use short-lived, exact-version signed URLs after authorization.
- Avoid raw confidential content in routine logs, traces, audit metadata, events or errors. Redact sensitive fields. Never send confidential data to external providers without the required organizational authorization and provider review; use synthetic/anonymized data in free-tier development.
- Workers and MCP independently validate trusted identity, scope, tool allowlist and approval. No arbitrary code execution, arbitrary database filters or arbitrary external MCP endpoints.

## Testing and validation requirements

- Follow the current task's verification scope. After each requested implementation, build the affected project and verify relevant behavior; run security/correctness checks relevant to the change when available. Do not add or run tests unless the user asks for testing/verification or the task explicitly requires it.
- The design docs approve manual testing initially and recommend automated integration, tenant isolation, approval/idempotency, arithmetic and E2E gates before confidential production. Preserve these as requirements for release readiness; do not imply unrun tests were executed.
- Use repeatable synthetic fixtures for authorization boundaries, revisions, deletion/expiry, citations, BOQ arithmetic, approvals, duplicate execution and provider failures. Never claim benchmark results without running the evaluation.
- Report exact commands/checks run and their outcomes. Clearly distinguish verified behavior, unexecuted checks and known limitations. A build does not prove authorization or product acceptance.

## Git workflow

- Keep each task's diff focused on its requested feature and required support. Do not bundle unrelated cleanup, formatting churn or dependency upgrades.
- Work from the current branch and preserve existing user changes. Use a task-specific branch when the surrounding workflow calls for one; do not rewrite shared history or discard user work.
- Use clear, scoped commit messages if commits are requested or required by repository workflow. Review `git diff` and status before handing work back. Do not commit secrets, generated artifacts or unrequested files.

## Feature-wise implementation rules

1. Read the relevant PRD acceptance criteria and all applicable architecture, database, API and RAG sections before changing code.
2. Implement only the feature explicitly requested in the current task. Keep work within its approved scope and acceptance criteria; do not proceed to another feature without user approval.
3. Do not change the approved stack or modify approved docs as a way to resolve ambiguity. Do not invent requirements or add unnecessary dependencies.
4. If documents conflict, or a requirement is unclear/provisional, identify the exact documents/sections and report the conflict. Do not silently resolve it. Continue only with independent work that does not depend on the unresolved choice.
5. Preserve workspace isolation, source provenance, human approval boundaries and existing API/data contracts. Document any necessary migration or compatibility consequence for the requested feature.
6. Build and verify the affected implementation after every feature, within the requested verification scope. Report what ran and what did not. Stop at the completed feature and wait for approval before starting another.

## Documentation references and status notes

- [PRD](docs/PRD.md) — product scope, M01–M15 requirements, roles, acceptance criteria and business rules.
- [System Architecture](docs/System_Design.md) — approved architecture direction, module boundaries, security, lifecycle, RAG and operational principles.
- [Database Design](docs/Database_Design.md) — proposed physical MongoDB schema and indexing details; its own text says approved product rules take precedence.
- [API Design](docs/API_Design.md) — proposed API conventions and endpoint contracts; verify details marked proposed/TBD before treating them as settled implementation decisions.
- [RAG Engine Design](docs/RAG_Engine_Design.md) — retrieval, authorization, grounding, evaluation and operational design; distinguish principles from proposed tuning values/open decisions.

Known documentation conflicts or status mismatches to surface during relevant work:

- The task description calls the PRD, system architecture, database, API and RAG designs approved primary sources. However, `docs/API_Design.md` and `docs/Database_Design.md` label themselves proposed specifications for review, and both say proposed details are not newly approved requirements; `docs/PRD.md` also notes provisional technical limits. Treat established product rules and the approved architecture as authoritative, and flag a disputed proposal before relying on it as an approval.
- Supporting-document references in the design docs mention files such as `03-MVP-Feature-Finalization.md`, `04-PRD.md`, `05-System-Architecture.md`, `06-Lovable-UI-Design-Prompt.md`, `07-Database-Design.md` and `08-API-Design.md`; these files are not present in the current `docs` directory. The available source files are the five linked above. Do not assume absent documents' contents.
- A final company agent-action reviewer separation policy remains open in PRD/API/System Design. Document revision approval does have an explicit independent-review rule. Do not extend or weaken either policy by assumption; flag any feature that depends on the unresolved agent policy.

No application features have been implemented by this file.
