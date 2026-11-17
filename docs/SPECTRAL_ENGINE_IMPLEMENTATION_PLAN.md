# Spectral Engine implementation plan

Status: implementation specification; no production-readiness claim.
Target repository: `concreteballs/Ifyouhhjjg`.
Target branch: `main`.
Primary deliverable: a separately deployable Spectral Engine service with a versioned access contract, protected knowledge retrieval, trust enforcement, monitoring, offline synchronization and external consensus integration.

This document defines the Spectral Core/Spectral Engine work only. It does not authorize changes to YJ-64 application internals or YJ64 Engineering Core. Their responsibilities are specified as external contracts.

## 1. Architectural objective

Build Spectral Engine as a separate knowledge service/module. Its primary purpose is to store, resolve, search and validate structured knowledge addressed through the spectral system. The default deployment is a centrally hosted server service. A compatible local runtime may also run on a robot or trusted device.

Local and network deployments must expose the same versioned access contract and equivalent authorization semantics. A robot does not need to download the entire continuously updated corpus. It receives signed, scoped knowledge packs, operates autonomously within their approved scope while disconnected, and synchronizes updates when connectivity returns.

Keep these systems separate:
- Spectral Engine: knowledge catalogue, spectral-address resolution, retrieval, evidence/provenance and knowledge lifecycle.
- Spectral network router: packet addressing, forwarding and network routing; not semantic knowledge search.
- YJ-64: user application, shared chat, model integrations, user interface and consensus interaction initiated by the user.
- YJ64 Engineering Core: cloud autonomous agent, task execution, durable agent-task state, adaptive consensus orchestration and recovery.
- Consensus participants/providers: external LLMs and other expert services.
- Supervisor/trust controls: policy enforcement at service boundaries; not merely client-side prompt instructions.

Systems communicate through documented, versioned APIs and events. Do not merge their internal modules.

## 2. Scope, existing baseline and ownership

### 2.1 Existing Spectral Core capabilities to preserve

- [x] Stable spectral field and exact spectral identifiers.
- [x] Seven primary mixing clusters and three reserved service clusters.
- [x] Hierarchical objects, versioned addresses and address history.
- [x] Typed semantic links and interspace links.
- [x] Versioned hierarchy snapshots, SHA-256 verification, comparison and cautious recovery.
- [x] Reserved-region and extension-point metadata.
- [x] Separate network-routing emulator, packet authentication, replay receipts and route-correction mechanisms.
- [x] Embedded monitor and external diagnostic collector with strict report allowlists, bounded storage and loopback-only receiver.
- [ ] Semantic knowledge retrieval engine and knowledge-cell corpus.
- [ ] Hosted knowledge API and common local/network contract.
- [ ] Server-enforced trust gateway and knowledge-use permissions.
- [ ] Cross-device behaviour monitoring and coordinated quarantine.
- [ ] Signed offline knowledge packs and synchronization.
- [ ] Consensus/evidence adapter and base-initiated expert-review event.

Existing metadata, routing functions, diagnostics and checksums are not implementations of the missing capabilities.

### 2.2 Responsibility matrix

| Capability | Responsible system | Spectral Engine responsibility |
|---|---|---|
| Shared chat, user buttons, model-provider calls | YJ-64 | No UI/provider implementation; expose compatible contracts only |
| Three-stage consensus and adaptive cycles | YJ64 Engineering Core orchestration, using YJ-64 model access | Accept bounded evidence/review requests; return evidence packages and review results |
| Cloud-agent execution and task recovery | YJ64 Engineering Core | No agent runtime; authenticate and authorize its requests |
| Durable consensus task, rounds and cycle history | YJ64 Engineering Core | Retain only knowledge access/audit records and review references needed by its own service |
| Android push, deep links and pending-task screen | YJ-64 | Emit/return machine-readable review/task references; no Android notification code |
| Knowledge catalogue, spectral resolution and retrieval | Spectral Engine | Implement fully |
| Provenance, evidence status and knowledge versioning | Spectral Engine | Implement fully |
| Trust gateway, knowledge permissions and extraction controls | Spectral Engine | Enforce server-side on every protected path |
| Initiating expert review on knowledge conflict | Spectral Engine detects and submits event; external coordinator runs consensus | Provide event/API, not an internal copy of the consensus engine |
| Approval of protected/fundamental knowledge changes | Authorized human/owner workflow | Stage and validate proposals; never self-approve protected changes |

YJ-64 application internals (MessageDistributor, PersistentCore, private archives, API-key handling, UI and local chat storage) are outside this repository's implementation scope. Do not copy, refactor or replace them.

The consensus engine remains external. Spectral Core may implement a client/adapter and a review-event producer/consumer, but must not reproduce the consensus orchestrator.

The existing SQLite database is the current structural metadata backend. Do not assume it is the final corpus backend. Define a storage adapter and choose the corpus store after measuring scale, concurrency, recovery, operational and deployment requirements.

## 3. Shared access contract and security model

Define a versioned, transport-neutral request/response contract used by hosted and local deployments.

### 3.1 Request envelope

Every request carries, as applicable:
- protocol/schema version;
- request ID and idempotency key;
- authenticated subject, device, application and module identities;
- session ID and issued/expiry timestamps;
- operation, purpose and task/correlation ID;
- query or exact spectral address;
- permitted knowledge scopes;
- intended use: read, answer support, reasoning verification, robot decision support, training, fine-tuning, local retention, relay, export or copy;
- client knowledge-pack and policy/manifest versions;
- trust tier and available attestation evidence;
- bounded result count, token/byte budget and timeout.

Reject unknown operations, unsupported schema versions, malformed/oversized fields, stale timestamps and unrecognized scopes by default.

### 3.2 Response envelope

Every response preserves:
- request ID, protocol version and correlation/task ID;
- resolved spectral addresses and returned knowledge-cell IDs;
- content and structured relations;
- provenance/source references;
- evidence status, confidence context and known contradictions;
- knowledge version, freshness and pack version where relevant;
- use restrictions and permitted onward operations;
- completeness/truncation status;
- trust/policy decision and safe diagnostic reason;
- integrity metadata for the returned package.

A model's agreement, embedding similarity or successful API call is not evidence that a knowledge item is true.

### 3.3 Operations and permissions

Use least privilege and default-deny. Reading does not imply permission to train on, retain, export, copy or redistribute data.

At minimum separate:
- knowledge_read;
- answer_support;
- reasoning_verification;
- robot_decision_support;
- training_use;
- fine_tuning_use;
- local_cache;
- relay_to_model;
- export;
- copy;
- propose_knowledge_change;
- approve_knowledge_change;
- administer_trust_policy;
- request_expert_review.

Check permission immediately before each protected operation, not only at session creation. Revocation must affect subsequent operations. Agents and model participants cannot grant permissions to themselves or others.

### 3.4 Event envelope shared with external systems

All cross-system events use a versioned envelope with:
- event_id (globally unique);
- event_type;
- schema_version;
- task_id and correlation_id;
- source_system and authenticated source identity;
- created_at and expires_at;
- sequence/version where ordering matters;
- payload;
- idempotency_key;
- trace/causation reference.

The receiver validates authentication, authorization, schema, expiry and idempotency before accepting an event. Delivery is at-least-once with idempotent processing, explicit acknowledgement, bounded retry/backoff, dead-letter handling and replay-safe recovery. Do not claim exactly-once network delivery. Use TLS in transit and signed/authenticated service identities. Never put provider API keys, credentials or secrets in chat messages or event payloads.

## 4. Knowledge retrieval engine

### 4.1 Retrieval pipeline

Implement a distinct retrieval engine behind the access contract:

1. Authenticate caller and evaluate purpose/scope.
2. Parse intent/context without treating untrusted query text as policy instructions.
3. Resolve candidate knowledge domains through a hierarchical, partitioned catalogue.
4. Run hybrid retrieval: lexical/full-text search, embeddings, spectral-address indexes and metadata filters.
5. Resolve complete spectral addresses and retrieve permitted knowledge cells.
6. Traverse only bounded, relevant semantic relations.
7. Validate provenance, evidence status, version and freshness.
8. Rerank/deduplicate without collapsing distinct concepts solely because embeddings are close.
9. Build a bounded evidence package for the requesting model/agent.
10. Record a privacy-minimized access event and enforce cumulative output/export budgets.

### 4.2 Knowledge-cell model

Each cell supports stable identity, spectral address, type, content, source/provenance, timestamps, version, evidence status, confidence context, scope, usage permissions, relations and change history.

Distinguish verified facts, sourced claims, hypotheses, interpretations, unresolved questions and disputed items. Preserve conflicting claims with provenance rather than silently merging them.

### 4.3 Catalogue and indexing

- Use a multi-level catalogue, not one unbounded catalogue document.
- Partition indexes by domain and address range.
- Keep lexical, embedding, graph and spectral indexes independently inspectable and rebuildable.
- Embeddings assist candidate discovery/ranking; they do not define identity or authorize merges.
- Support incremental index updates and versioned snapshots.
- Keep knowledge-search indexes separate from network-router routing tables.

### 4.4 Controlled knowledge evolution

- New, uncertain and explicitly open areas may accept staged machine-generated proposals.
- Fundamental domains, postulates and protected regions are immutable to autonomous writers.
- Each proposal states purpose, affected cells/branches/relations, evidence, expected consequences and rollback plan.
- Multi-branch changes require one consolidated impact report and explicit approval.
- Preserve previous content, addresses, provenance and versions; support non-destructive rollback.
- Consensus may recommend a change but cannot approve or commit a protected change.
- Similarity is a reason to investigate a relation, never sufficient grounds to merge identities.

## 5. Evidence validation and consensus integration

### 5.1 Principle: consensus is not proof

Spectral Engine supplies evidence and checks; it does not declare a proposition true merely because models agree. The consensus coordinator remains responsible for round orchestration and participant management.

A review result must distinguish:
- participant position: APPROVE, OBJECT or ABSTAIN;
- evidence assessment: SUPPORTED, PARTIALLY_SUPPORTED, CONTRADICTED, INSUFFICIENT or NOT_CHECKED;
- unresolved blocking objections;
- provenance and reproducible checks;
- limitations, freshness and missing inputs.

Do not collapse participant votes into a numeric truth score. A well-supported blocking objection must remain visible even if most participants approve.

### 5.2 Evidence package and review request

A bounded evidence package should include:
- review/task/request IDs;
- the precise claim, proposed solution or change being checked;
- relevant spectral addresses and cell IDs;
- supporting and contradicting sources;
- provenance, version and freshness;
- evidence status and applicable limitations;
- missing information and suggested verification steps;
- access restrictions and expiry.

The external coordinator may submit a review request with the same correlation identifiers and a bounded scope. Spectral Engine returns evidence and structured findings; it does not dictate the consensus schedule.

### 5.3 Consensus result contract

Accept/store a reference to a structured result from the external coordinator containing:
- task_id and cycle_id;
- ordered round records and round type;
- participant identities/model versions and availability;
- each participant's position and rationale;
- objections, their severity and resolution state;
- cited evidence-package IDs and source references;
- final recommendation and agreed/proposed actions;
- remaining uncertainties;
- consensus status: REACHED, NOT_REACHED, ABSTAINED or AWAITING_HUMAN;
- evidence assessment listed in 5.1;
- policy/permission decision kept separate from consensus;
- timestamps, schema version and immutable history reference.

A missing, disconnected or failed model is NOT a vote and never counts as APPROVE. The Spectral Engine adapter validates schema, identity, provenance references and permissions; it does not independently run the three rounds.

### 5.4 Three-round and adaptive consensus ownership

The external YJ-64/Engineering Core specification owns:
1. DISCUSSION: independent proposals and reasoning;
2. CRITIQUE: cross-review, assumptions, errors, missing data and risks;
3. CONSENSUS: APPROVE / OBJECT / ABSTAIN with reasons.

It also owns adaptive cycles, maximum rounds/cycles, deadlines, token/cost budgets, retry policy and transition to AWAITING_HUMAN. Spectral Engine must be compatible with this protocol and retain enough correlation/evidence references to support audit and repeatable review. Do not implement these orchestration stages inside Spectral Core.

### 5.5 Base-initiated expert review

Spectral Engine may initiate an expert-review request when it detects, for example:
- conflicting knowledge cells or incompatible semantic relations;
- a disputed or low-evidence claim with material impact;
- a proposed change affecting multiple branches;
- a suspicious structural change requiring independent review;
- competing interpretations that cannot be resolved by deterministic validation.

Flow:
1. Engine records the trigger, evidence and affected scope.
2. Engine creates a review-request event with a unique ID, bounded context and explicit purpose.
3. The authorized external coordinator accepts/rejects the request and manages consensus.
4. The coordinator returns a structured result/reference.
5. Engine validates the returned envelope and records the result against the affected cells/proposal.
6. Any protected/fundamental change remains staged until authorized human approval.

The engine must not recursively trigger unbounded reviews. Apply deduplication, cooldown, per-domain budgets and escalation to human review.

### 5.6 Agent actions and authority

A consensus recommendation does not grant an agent new permissions. Agents may continue only with actions already allowed by their autonomy policy. Database writes, policy changes, exports, training use, irreversible operations and external side effects require the corresponding explicit grant or human confirmation. Protected knowledge changes always follow the owner-approval workflow.

## 6. Local and network deployment

### 6.1 One contract, two modes

- [ ] Implement identical versioned request/response schemas and equivalent permission semantics for local and hosted deployments.
- [ ] Provide a centrally hosted server and a local robot runtime behind the same service interface.
- [ ] Keep transport-specific code behind adapters.
- [ ] Add health checks, capability negotiation and protocol-version negotiation.
- [ ] Fail closed for protected operations when identity/policy cannot be verified; permit only explicitly approved offline operations under signed local policy.

### 6.2 Signed local knowledge packs

A robot need not store the entire corpus. Packs may contain:
- mandatory baseline knowledge for approved safe operation;
- task-specific knowledge provisioned in advance;
- recently used/cacheable cells within configured limits;
- catalogue/index metadata needed to resolve the pack;
- version, expiry, scope, provenance and integrity manifest.

### 6.3 Synchronization

Support:
- incremental deltas, not mandatory full downloads;
- resumable transfer and idempotent application;
- integrity/signature verification before activation;
- atomic activation and rollback;
- explicit conflicts when local and server versions diverge;
- revocation/expiry notices and stale-pack policy;
- bounded cache eviction that preserves mandatory baseline data;
- queued permitted telemetry/audit events during disconnection.

Offline mode exposes the age and scope of local knowledge. It never silently claims stale knowledge is current. If a required update is unavailable, the agent reports the limitation or waits rather than inventing an answer. Define how emergency revocation reaches long-disconnected devices and what limited safe operation remains possible until reconnection.

## 7. Spectral Trust Gateway

The gateway is the mandatory enforcement boundary between clients/agents and protected knowledge. Enforcement is server-side, not merely in an SDK or client-side supervisor.

### 7.1 Identity and approved releases

- [ ] Register approved supervisor/module identities, release versions, build IDs and signed manifests.
- [ ] Verify release signatures against a root of trust held separately from ordinary knowledge storage.
- [ ] Bind release to exact manifest/postulate version, declared capabilities and policy version.
- [ ] Support expiry, revocation and replacement of compromised releases.
- [ ] Allow open-source supervisor code while requiring verifiable signed release artifacts; source availability is not proof of runtime integrity.

### 7.2 Challenge, integrity and runtime trust

- [ ] Use server-issued one-time nonces and signed challenge responses bound to module ID, version, build, manifest version, session, device and requested scope.
- [ ] Reject replayed, expired, mismatched or out-of-scope proofs.
- [ ] Use hardware-backed attestation/TEE/secure-boot evidence where supported.
- [ ] Define trust tiers for unattested, software-verified and hardware-attested clients.
- [ ] Never treat behavioural tests or client-reported integrity as proof against a fully compromised OS.
- [ ] Re-evaluate trust and authorization for every protected request and sensitive operation.

### 7.3 Supervisor and manifest checks

- [ ] Define a versioned supervisor conformance suite: manifest adherence, unsafe requests, model disagreement, insufficient evidence, scope enforcement, data relay and refusal behaviour.
- [ ] Bind each approved release to the exact manifest/postulate version it implements.
- [ ] Support locally cached signed manifests for disconnected robots.
- [ ] Refuse expanded access when the manifest is expired, revoked or inconsistent with policy.
- [ ] Separate ordinary read, reasoning verification, robot decision support and training/export permissions.

### 7.4 Limits of trust

A fully compromised endpoint may falsify local reports or observe data after delivery. The gateway limits server-side disclosure and privileges; it cannot promise to prevent every capture of information already delivered. High-value knowledge requires narrow scopes, small responses, aggregate budgets and revocable access.

## 8. Monitoring, correlation and quarantine

Extend the existing diagnostic foundation. Preserve current report allowlists, bounded queues, retention limits and loopback-only receiver restrictions.

### 8.1 Event sources

Collect privacy-minimized structured events for:
- inbound/outbound knowledge requests and response metadata;
- model responses only where the integration has explicit lawful authority to inspect them;
- agent tool calls and consequential actions;
- knowledge relay/export/cache/training attempts;
- authentication, attestation, policy and permission decisions;
- synchronization and local-pack versions;
- failed, repeated, malformed or denied requests.

Do not indiscriminately capture raw private conversations, API keys, credentials or complete knowledge payloads. Content inspection must be purpose-limited, minimized and access-controlled.

### 8.2 Detection and correlation

- [ ] Establish per-device, per-application, per-account and per-session baselines.
- [ ] Detect unusual query sequences, extraction volume, protected-region probing, response aggregation and many small queries that reconstruct larger domains.
- [ ] Correlate activity across devices/identities using verified relationships and confidence levels.
- [ ] Detect mismatch between declared application/module version and observed protocol behaviour.
- [ ] Evaluate model outputs and agent actions against declared capabilities, policy and server-observed request history.
- [ ] Use explainable risk signals, evidence retention and false-positive review.
- [ ] Distinguish confirmed compromise, suspicious behaviour and unusual-but-legitimate usage.

Traffic metadata alone cannot prove what a model reasoned about or what a compromised device did locally. Combine network observations with authenticated events, server-side access records and available attestation; label uncertainty explicitly.

### 8.3 Coordinated response

- [ ] Maintain a device/identity association graph with provenance for each association.
- [ ] Quarantine confirmed compromised identities/devices from the primary corpus.
- [ ] Evaluate associated devices individually; do not automatically quarantine every device sharing an account, address or network without corroborating evidence.
- [ ] Preserve a limited diagnostic/remediation channel.
- [ ] Support human review, appeal, release from quarantine and credential/module revocation.
- [ ] Record reason, evidence, scope, timestamp, policy version and reviewer for every state transition.

## 9. Quarantine, decoys and extraction resistance

### 9.1 Quarantine states

- [ ] NORMAL: granted scope remains available.
- [ ] SUSPICIOUS: enhanced monitoring, tighter rate/result budgets and step-up verification.
- [ ] QUARANTINED: no access to authoritative knowledge; only approved diagnostic/remediation operations.
- [ ] Make transitions reversible, auditable and subject to review/expiry.
- [ ] Do not silently return fabricated authoritative answers to a quarantined caller.

### 9.2 Safe decoys

Use isolated synthetic decoy records, canary identifiers and traceable markers to detect unauthorized enumeration/redistribution. Decoys:
- live outside the authoritative corpus;
- are internally marked synthetic and non-authoritative;
- cannot enter training, fine-tuning, robot control or ordinary knowledge synthesis;
- never contain fabricated medical dosages, hazardous chemical formulations, weapon instructions or other actionable dangerous misinformation;
- are traceable if a marker appears in later requests or reports.

Do not poison the real knowledge base or deliberately return dangerous false technical instructions. Where a safe decoy is unsuitable, return a restricted response or controlled denial while preserving permitted observation.

### 9.3 Distributed extraction controls

- [ ] Apply per-request, per-session, per-device, per-account and cross-device budgets.
- [ ] Track cumulative semantic coverage and complementary query patterns, not only request counts.
- [ ] Detect coordinated low-volume queries that collectively reconstruct protected domains.
- [ ] Apply adaptive throttling, scope reduction, step-up verification or quarantine based on evidence/risk.
- [ ] Prevent pagination, alternate endpoints, local caches and model-relay paths from bypassing aggregate budgets.
- [ ] Keep auditable explanations for limits/denials.
- [ ] Provide legitimate bulk export only through separately authorized, purpose-bound and logged workflows.

## 10. External YJ-64 and Engineering Core integration

### 10.1 Boundary

YJ-64 and YJ64 Engineering Core remain separate repositories and retain their own implementation responsibilities. This plan adds only the Spectral Engine side of the API/event contract. Do not edit or import their internal modules.

### 10.2 Required integration operations/events

Support a versioned external interface for:
- authorized bounded knowledge/evidence query;
- evidence-package retrieval by ID;
- request expert review;
- review-request accepted/rejected;
- review result available;
- knowledge-change proposal submitted/approved/rejected (approval authority remains external/owner-controlled);
- trust/policy denial and revocation notification.

Every event follows Section 3.4. Include task/correlation IDs so the external coordinator can associate evidence with its consensus cycles and durable agent task. Retry delivery safely; deduplicate by event ID/idempotency key; retain an auditable event status.

### 10.3 Durable task ownership and notifications

- YJ64 Engineering Core owns durable agent tasks, consensus task state, round/cycle history, retry/recovery and AWAITING_HUMAN state.
- YJ-64 owns Android push delivery, deep links, pending-task UI and user-facing chat history.
- Spectral Engine owns knowledge records, evidence packages, review-trigger records and its own access/security audit.
- Spectral Engine may return a stable review reference and event so the external systems can display/notify the user. It must not implement Android notifications or become the only store of an autonomous agent's task history.
- A disconnected app must not cause loss of the cloud task; external systems retry notification/event delivery when connectivity returns.

### 10.4 Compatibility with the external consensus protocol

The external coordinator owns the three standard stages, adaptive cycles, per-model failure handling, budget/deadline limits and transition to human intervention. Spectral Engine provides bounded evidence and checks; it records references to returned review outcomes and must not treat model absence as approval or consensus as authorization.

## 11. Optimized implementation sequence — complete vertical slices

Implementation should maximize useful work per run. Combine compatible tasks into coherent batches that can be implemented, integrated and tested together. Do not spend a run only adding stubs, empty modules or documentation placeholders. Do not start a batch until its prerequisites are mapped. A batch may be split only if a concrete repository/tool/runtime limitation prevents a safe complete implementation.

### Batch 0 — repository reconnaissance, architecture freeze and executable contracts

Complete in one run:
- [ ] Reconfirm latest target branch and clean working state.
- [ ] Map existing schema, extension, storage, runtime, monitor, collector, CI and test interfaces.
- [ ] Identify compatibility constraints and migration strategy.
- [ ] Freeze v1 request/response/event schemas, permission vocabulary, evidence statuses and threat model.
- [ ] Define service boundaries and responsibility contracts for YJ-64/Engineering Core.
- [ ] Add executable schema validation, contract fixtures and tests.
- [ ] Add architecture/operations documentation and explicit non-goals.

Acceptance: schemas validate valid fixtures and reject malformed/unknown/oversized/expired requests; existing behaviour remains unchanged.

### Batch 1 — end-to-end knowledge service vertical slice

Combine service boundary, data model and first real retrieval path:
- [ ] Add a separate `spectral_engine` package/service boundary and storage adapter.
- [ ] Implement knowledge-cell identity, spectral address, provenance, evidence status, versioning, scope and use restrictions.
- [ ] Implement hierarchical catalogue, lexical retrieval, spectral-address resolution and bounded relation traversal.
- [ ] Implement evidence-package response, freshness and result/token/byte budgets.
- [ ] Add deterministic seed fixtures and real end-to-end query tests.
- [ ] Add migration/backup/rebuild tests for the selected initial storage backend.
- [ ] Keep embeddings pluggable; first working vertical slice must not depend on an unselected embedding provider.

Acceptance: a real authenticated test query resolves the expected address, retrieves only permitted cells and returns provenance/evidence; unrelated/unauthorized cells are excluded.

### Batch 2 — trust gateway, permissions and supervisor verification

Implement the complete enforcement path together:
- [ ] Add server-side default-deny gateway and authenticated subject/device/application/module identities.
- [ ] Add signed release manifests, root-key verification, nonce challenge and replay protection.
- [ ] Add manifest/postulate binding, revocation and trust tiers.
- [ ] Enforce read, answer, reasoning, robot-decision, relay, training, cache, export, copy and change permissions.
- [ ] Put gateway checks in every read, write, search, relation traversal, pack, relay and export path.
- [ ] Add negative/integration tests for spoofing, replay, expired/revoked releases, scope escalation, direct-storage/API bypass and missing permissions.

Acceptance: no protected path bypasses policy; a read grant cannot be used to train, export or relay without separate grants.

### Batch 3 — monitoring, extraction detection and quarantine

Combine event instrumentation, risk evaluation and response:
- [ ] Extend existing monitor/collector with versioned privacy-minimized request, model, agent and policy events.
- [ ] Add server-side access accounting, per-scope and cumulative semantic budgets.
- [ ] Add anomaly detection and cross-session/device correlation with explainable evidence.
- [ ] Add NORMAL/SUSPICIOUS/QUARANTINED state and enforce it at the gateway.
- [ ] Add isolated safe decoys/canaries and marker detection.
- [ ] Add review, appeal, remediation, release and credential/module revocation workflows.
- [ ] Test coordinated low-volume extraction, event spoofing, false positives, decoy isolation and quarantine bypass attempts.

Acceptance: tested extraction patterns are detected and constrained; suspicious signals alone do not automatically condemn all associated devices; quarantined identities cannot read authoritative corpus.

### Batch 4 — local runtime, signed packs and synchronization

Implement offline operation as a complete vertical slice:
- [ ] Implement local adapter using the same contract and authorization semantics.
- [ ] Add signed scoped knowledge packs and local cache.
- [ ] Add resumable delta sync, integrity verification, atomic activation and rollback.
- [ ] Add expiry/revocation/stale-pack policy and mandatory baseline retention.
- [ ] Queue permitted audit/sync events while offline and replay idempotently.
- [ ] Test disconnect/reconnect, interrupted downloads, stale/revoked packs, conflicts, rollback, disk limits and process restart.

Acceptance: a robot can answer permitted tasks from an approved local pack while disconnected, clearly reports freshness/scope, and safely synchronizes when reconnected.

### Batch 5 — evidence review and external consensus/event bridge

Implement Spectral Engine's side of the integration only:
- [ ] Add versioned API/event adapter for authenticated YJ-64/Engineering Core callers.
- [ ] Implement bounded evidence query/package retrieval and structured evidence assessments.
- [ ] Implement base-initiated expert-review events for configured conflicts/uncertainty/change proposals.
- [ ] Add event acknowledgement, retry/backoff, idempotency, expiry, dead-letter and replay-safe recovery.
- [ ] Validate and retain references to structured consensus results, objections and evidence.
- [ ] Enforce that consensus cannot grant permissions, execute agent actions or approve protected changes.
- [ ] Add simulated external-client contract tests, including duplicate/out-of-order/expired events and unavailable coordinator.

Acceptance: an external coordinator can request evidence, receive it, return a structured review result and correlate it to the originating task; the engine can initiate a bounded review request without implementing consensus rounds itself.

### Batch 6 — integrated hardening and release gate

Run as one integrated verification pass:
- [ ] Run all existing tests plus new unit, integration, end-to-end and adversarial tests.
- [ ] Add deterministic fuzz/property tests for schemas, permissions, address resolution, event handling, sync and correlation.
- [ ] Test concurrency, slow/unavailable storage, disk-full, interrupted sync, process restart and partial service failure.
- [ ] Verify logs contain no secrets or unnecessary private payloads.
- [ ] Verify migrations, backups, restore, rollback and version compatibility.
- [ ] Run static analysis and dependency/license checks where supported.
- [ ] Document deployment, key custody, operations, incident response and recovery.
- [ ] Require independent security review before production or multi-tenant/high-value exposure.

Acceptance: full CI green, no regression in existing Spectral Core behaviour, release checklist complete, and unresolved limitations explicitly documented.

## 12. Acceptance criteria across the complete project

The project is not complete because packages, classes, routes or manifest entries exist. Every claimed capability must work through its integrated path.

1. Local and hosted deployments use the same versioned contract and equivalent authorization semantics.
2. A real query resolves spectral addresses, searches the catalogue, retrieves permitted cells and returns provenance/evidence.
3. Embedding similarity alone cannot merge identities or alter protected knowledge.
4. No client can bypass the gateway through a lower-level store or alternate endpoint.
5. Missing, expired, replayed or revoked credentials/proofs fail closed for protected operations.
6. Read permission does not imply training, relay, export or copy permission.
7. Robots operate offline from signed local packs and clearly identify stale/incomplete knowledge.
8. Synchronization is resumable, integrity-checked, idempotent and recoverable after interruption.
9. Monitoring detects tested extraction patterns across sessions/devices without treating one unusual request as conclusive compromise.
10. Quarantine isolates the node from authoritative knowledge while retaining only approved diagnostic/remediation access.
11. Decoy markers are detectable and decoys cannot enter authoritative knowledge, training or robot-control paths.
12. Spectral Engine can return structured evidence and initiate a bounded expert-review event.
13. External consensus results preserve round/participant/objection/evidence references; missing models never count as approval.
14. Consensus cannot authorize protected writes or expand agent permissions.
15. Durable agent-task state and Android push remain owned by Engineering Core/YJ-64, not Spectral Engine.
16. Every security decision is auditable without logging secrets or unnecessary private content.
17. Existing Spectral Core routing, address, extension, snapshot and recovery tests remain green.
18. CI verifies unit/integration tests, schema/guard checks and static validation. A passing build alone is not a release gate.

## 13. Release gates and unresolved design decisions

Do not describe the engine as production-secure or suitable for multi-tenant/high-value knowledge until these are resolved and tested:
- corpus storage backend and measured scale/concurrency;
- root-key custody, signing, rotation and recovery;
- device identity and hardware-attestation support matrix;
- emergency revocation for long-disconnected robots;
- lawful basis, minimization and retention for model/agent telemetry;
- cross-device correlation confidence and false-positive review;
- safe decoy boundaries and incident handling;
- service availability, backup retention, disaster recovery and service-level objectives;
- external event contract compatibility and coordinator outage behaviour;
- independent security review and penetration testing.

Start with a controlled single-tenant deployment, narrow scopes and explicit operators. Expand only after the corresponding release gates pass.
