# Host Identity Pseudonymization and Attested Observation — Stage 1A

**Status:** design/pre-implementation review only; no runtime behavior changed.  
**Date:** 2026-11-29 (UTC+08:00)  
**Repository:** `Ar1mead/QQBOT`  
**Target branch:** `feature/csd-cognitive-memory-slice`

## 1. Purpose and non-goals

Stage 1A creates a trusted host boundary between untrusted platform/worker observation DTOs and durable CSD observation events.

It must ensure that:
- raw platform account, actor, conversation and resource identifiers do not enter durable CSD event payloads, event IDs, source locators, diagnostics or model context through structured provenance fields;
- pseudonyms are deterministic within a pinned key version and purpose-separated;
- only the trusted host ingestion path can create the new host-attested observation event family;
- direct reads, duplicate acknowledgement and Recovery revalidate the attestation;
- all external observation content remains untrusted.

Stage 1A does **not** create canonical human/AI subjects, link QQ and Bilibili identities, accept preferences, change goals, grant platform action permissions, or make external content trustworthy. It does not promise anonymization of arbitrary personal information inside the observation's actual content text.

## 2. Verified current implementation gaps

The following are static findings against the runtime-code snapshot `870e049833f6f5ffad26e44547acea3326edb5f4` (the current branch HEAD later advanced through documentation-only commits):

1. `adapters/platforms/surfcore/mapping.py::map_surfcore_record` accepts platform references from the worker DTO and copies them into `ObservationEvidence`: `account_ref`, `external_ref`, `context_ref`, `actor_ref`, `parent_ref`, `source_ref`, and `source_artifact_ref`.
2. The same mapper derives `observation_id` as an ordinary SHA-256 over `platform\0account_ref\0record_id`. This is stable but not secret-keyed; low-entropy or guessable IDs can be dictionary-tested. Hashing is not pseudonymization.
3. `adapters/csd_mapping.py::observation_evidence_to_csd_event` copies these fields into a durable Observation v2 payload. The event ID is also derived from `adapter_id` and `observation_id`.
4. `source_ref` and `source_artifact_ref` are often URI-shaped locators containing the same raw platform identifiers. Protecting only `account_ref` would leave these leaks.
5. `WorkerHost` validates bounded worker responses but has no identity-key provider, pseudonymization stage, canonical subject resolver or CSD host-attestation writer. Its current worker result is an untrusted DTO.
6. `CognitiveMemoryStore.submit_event` accepts Observation v2 when its event ID/correlation/source strings match adapter provenance. Those strings are caller-controlled data, not proof of trusted host execution.
7. Observation v2 is a legacy durable contract. It must remain readable and immutable; historical v1/v2 events cannot be retroactively relabeled as host-attested or safely reinterpreted as canonical identities.

## 3. Threat model and trust boundaries

### Trusted components
- Host process configuration and its injected secret provider.
- A host-owned identity/pseudonymization service.
- A host-owned attestation signer.
- CSD's injected attestation verifier and append/recovery validation logic.
- The registered adapter manifest and the request metadata created by the host.

### Untrusted inputs
- SurfCore/adapter DTO fields, including any reference that merely looks opaque.
- Worker output, worker warnings and worker metadata.
- Platform content, comments, subtitles, messages and extracted text.
- Caller-supplied `event.source`, event IDs, correlation IDs and claimed host/adapter labels.

The worker must never receive identity key material, attestation secrets, a CSD connection, or the host's signing/verifying capability. It may temporarily handle raw platform references because it needs them to read the requested platform data; those values must remain inside the bounded worker/host ingestion exchange and must not be persisted or forwarded to the model.

This is an application trust boundary, not a defense against arbitrary code execution inside the trusted host process or an administrator with access to the host's secret store and database. Production worker isolation remains a separate requirement.

## 4. Host-only identity key contract

Introduce an injectable host-only provider, conceptually:

```python
class IdentityKeyProvider(Protocol):
    def active_key(self) -> IdentityKeyMaterial: ...
    def key_by_version(self, key_id: str, version: int) -> IdentityKeyMaterial: ...
    def pseudonymize(self, purpose: str, platform: str, raw_ref: str) -> str: ...
    def sign_observation(self, canonical_envelope: bytes) -> HostAttestation: ...
    def verify_observation(self, canonical_envelope: bytes, attestation: HostAttestation) -> bool: ...
```

This is an interface sketch, not an instruction to expose key bytes through the protocol. Prefer narrow signing/pseudonymization operations; the raw secret should remain encapsulated by the provider.

Requirements:
- Explicit non-secret `key_id` and positive `key_version`; the selected version is written into the attested event metadata.
- Missing key, unknown version, unavailable secret store, malformed key material or failed verification must fail closed. Never silently generate a replacement key on startup.
- Key material must not appear in Git, CSD payloads, logs, worker requests, exception messages, model prompts or test fixtures committed to the repository.
- Stable pseudonyms require the same key version across restarts. Stage 1A must pin one active identity-key version and must not silently rotate it. Rotation/alias migration is a later explicit operation; a key-version change without migration would split the same platform identity into unrelated pseudonyms.
- Retain every historical attestation-verification key version for as long as any durable event references it. Deleting an old attestation key would make direct reads/Recovery of valid historical events impossible. Back up and restore the key-version set as part of the CSD recovery plan; do not treat key rotation as deleting old keys. The identity pseudonymization key and attestation key are separately domain-derived, but their version lifecycle must be recorded explicitly.
- The secret provider must be injectable for tests. Production key custody/backup/restore must be selected and verified before production deployment; an in-memory test provider is not a production key store.

### Canonical, purpose-separated HMAC input

Use HMAC-SHA-256, not plain SHA-256. Construct an unambiguous, length-prefixed byte encoding with a fixed protocol label, purpose, platform, and exact UTF-8 reference bytes. Do not concatenate variable-length values with an unescaped delimiter.

Conceptual fields:
- protocol: `qqbot.csd.identity-ref.v1`
- purpose: one of `account`, `conversation`, `actor`, `resource`, `parent`, `source_locator`, `source_artifact`, `observation`
- platform: normalized allowlisted platform identifier (`qq` or `bilibili`)
- raw reference: exact UTF-8 bytes supplied by the platform adapter

Do not Unicode-normalize opaque platform IDs: normalization can merge distinct platform identifiers. Reject invalid UTF-8/control characters and enforce length bounds before HMAC. The output should be a versioned opaque reference such as `idref:v1:<key-id>:<purpose>:<lowercase-hex>`; it must not include any raw or reversible component.

The same raw string used as an actor ID and a resource ID must produce different outputs. The same ID on QQ and Bilibili must produce different outputs. The same input under a different key version must produce a different output.

## 5. Exact field transformation inventory

Before CSD append, the trusted host must transform every structured reference field, not only account identity:

| Observation v2 source field | Stage 1A treatment |
|---|---|
| `account_ref` | HMAC purpose `account` |
| `context_ref` | HMAC purpose `conversation` for QQ; purpose `resource` for Bilibili video context |
| `actor_ref` | HMAC purpose `actor` |
| `external_ref` | HMAC purpose `resource` |
| `parent_ref` | HMAC purpose `parent` |
| `source_ref` | HMAC purpose `source_locator`; never persist raw URI |
| `source_artifact_ref` | HMAC purpose `source_artifact`; never persist raw URI |
| `observation_id` | replace the worker's unkeyed derived ID with a host-keyed purpose `observation` pseudonym before forming the CSD event ID |

Keep non-identifying semantics such as `platform`, `context_kind`, `actor_role`, `observation_kind`, `content_language`, `source_sequence` and `historical` only where the current schema requires them and validation remains strict.

The current `observation_id` is derived from a plain SHA-256 of platform/account/record ID. Treat it as a potentially guessable stable identifier even though it is not the raw ID. HMAC the complete worker-produced identifier at the host boundary before persistence; do not assume that the unkeyed hash is safe because it is one-way.

`content_digest` is a digest of the actual content bytes, not an identity reference. Keep it for content-integrity checking, but do not claim it anonymizes content. The content itself and free-form coverage notes may contain personal information or identifiers; Stage 1A must preserve the evidence text as untrusted content and must not describe it as sanitized. Coverage notes should be constrained to bounded adapter-controlled notes/codes and must not echo raw identifiers.

## 6. New host-attested observation event family

Add a new versioned event family (proposed name: `experience.observation_recorded.v3`). Do not change the semantics or validation of legacy v1/v2 events.

The new payload should include:
- the same observation semantics and coverage contract needed by downstream evidence readers;
- only host-pseudonymized structured references;
- an identity metadata block with scheme, key ID and key version;
- an attestation block with algorithm, attestation key ID/version and MAC/signature.

The host attestation must bind a canonical envelope containing at least:
- event ID, occurred-at, correlation ID, event type and host-selected source;
- registered adapter ID/version and platform;
- request ID or host ingestion nonce;
- the complete canonical payload excluding only the attestation MAC/signature field itself.

Use a separate, domain-derived attestation key from the identity pseudonymization domain. The attestation is proof that the trusted host ingestion path created this event; it is **not** proof that the platform content is true, that the actor is a real-world person, or that two platform accounts belong to the same person.

### Append boundary

- Public `CognitiveMemoryStore.submit_event` must reject the v3 host-attested event family unconditionally, even if the caller copies the expected `source`, event ID prefix, key metadata or adapter labels.
- Add a narrow host-only append path/facade. It must validate the host attestation before append and use the same event-local validator used by direct reads, duplicate acknowledgement and Recovery.
- The verifier must be injected into CSD as a narrow verification capability; CSD must not receive or persist raw secret key bytes.
- The host signer must bind the registered adapter manifest and host-created request context. Do not treat adapter ID/version or source strings returned by the worker as authoritative.
- Direct event reads, idempotent duplicate handling and Recovery must re-verify the attestation. A digest-consistent event inserted/modified directly in SQLite without a valid host attestation must fail closed.
- A caller-provided `source` string is never an attestation. Do not reuse the legacy `internal=True` boolean as the only trust proof for v3.

Python private methods/capability objects are defense-in-depth within one process, not a security boundary against arbitrary in-process code execution. The MAC verification during Recovery is required so a direct SQLite write cannot become trusted merely by copying a source string and recomputing ordinary event digests.

## 7. Host ingestion sequence

1. Host creates a request and binds it to a registered adapter manifest.
2. Worker receives only the request fields and raw references required for platform read access; no identity/attestation keys or CSD handles are provided.
3. Host validates worker response size, protocol version, manifest/platform match, request target match, evidence schema and metadata bounds.
4. Host pseudonymizes every structured reference, including the derived observation ID and URI-shaped locators. Raw values are not copied into logs, warnings, error details or model context.
5. Host creates the v3 event envelope and signs its canonical form using the separate host-attestation domain.
6. CSD verifies the attestation and event schema inside the append transaction, then stores the immutable event.
7. Direct reads and Recovery repeat the same attestation verification before treating the event as a valid observation/evidence source.

No model call occurs before step 4. No pending proposal, memory acceptance, preference update, goal change, Life Engine ranking or external side effect is part of this slice.

## 8. Required adversarial test matrix

### Pseudonymization
- Same key/version/purpose/platform/raw value is deterministic across provider instances/restarts using the same fixture key.
- Same raw value under account vs actor vs resource vs source-locator purposes produces distinct pseudonyms.
- Same raw value on QQ vs Bilibili produces distinct pseudonyms.
- Different key versions produce different pseudonyms; unknown or unavailable versions fail closed. A previously used attestation key version remains available for historical direct-read/Recovery verification.
- Ambiguous delimiter/control/oversized/invalid input encodings are rejected; length-prefix encoding has no collision pairs.
- Raw account, actor, conversation, resource, parent and URI references do not appear in serialized CSD payload, event ID, correlation ID, source, logs or diagnostics.
- The worker's plain-SHA256 observation ID is transformed before persistence; a dictionary-test fixture demonstrates that the durable value is not the unkeyed hash.
- Free-form content is preserved and explicitly remains untrusted; tests must not falsely assert that personal information inside content has been removed.

### Host attestation and CSD
- Public submit rejects v3 even when source/event IDs/key labels are forged to look valid.
- A valid host-created v3 event appends; invalid MAC, wrong key ID/version, changed payload, changed event envelope, wrong manifest or wrong request nonce fails closed.
- Direct reads and duplicate delivery reject a digest-consistent event with a missing/invalid attestation.
- Recovery rejects a direct-SQL forged v3 event with recomputed ordinary payload/envelope digests but no valid host MAC.
- Legacy v1/v2 events remain readable and recoverable exactly as before and remain explicitly unbound.
- Valid duplicate delivery remains idempotent; same event ID with changed pseudonymized content conflicts.
- The worker never receives key bytes, signer/verifier objects, or a CSD connection.

### CI scope
Every new standalone test file must be added to both push and pull-request path filters in `.github/workflows/csd-cognitive-slice.yml`. Keep focused tests in the full Ubuntu/Windows matrix. Do not claim a test passed until a hosted run on the corresponding code SHA completes.

## 9. Stage 1A exit criteria

Stage 1A is complete only when:
1. all structured platform references and derived observation identifiers are pseudonymized before durable storage;
2. host attestation is cryptographically bound to the complete canonical event envelope;
3. public submit cannot forge the new event family;
4. direct reads, duplicates and Recovery all verify attestation;
5. legacy history remains unchanged and explicitly unbound;
6. all adversarial tests pass on hosted Ubuntu and Windows;
7. the production secret-provider and backup/restore decision is documented without committing secrets.

**Current status:** none of the Stage 1A runtime changes or tests in this document have been implemented. This document is a design contract only.


## 10. Integration checklist from current CSD event history

The new event family must be wired consistently through every current observation-family decision point in `core/csd/cognitive.py`. Static search at the reviewed HEAD found these exact existing v1/v2 branches/allowlists:

- event-family registration in `_validate_event` (around line 510);
- accepted evidence-family checks in `_validate_existing_evidence_history` (around line 575);
- decision evidence-family check (around line 738);
- event-local validation for direct reads, duplicate acknowledgement and Recovery (around lines 1092–1094);
- grounded proposal evidence-family validation (around lines 1550–1554);
- projection application dispatch (around lines 1714–1717);
- decision evidence-family validation (around line 1926);
- candidate evaluation evidence-family validation (around line 2268);
- Recovery's known-event-family allowlist (around line 3033).

Do not merely add the v3 constant and append method. Every evidence-type allowlist must make an explicit decision to accept v3 as an observation while preserving the stricter v3 attestation validator. Any path that currently calls the v2 validator directly must dispatch to the appropriate version-specific validator.

### Existing test and CI entry points
- Existing adapter mapping tests: `tests/test_surfcore_observation_mapping.py`.
- Existing worker host tests: `tests/test_adapter_worker_host.py`.
- Existing CSD observation-v2 integration tests: `tests/test_csd_observation_v2.py`.
- Existing workflow `.github/workflows/csd-cognitive-slice.yml` explicitly path-filters these tests for both push and pull_request and also runs full test discovery. If a new dedicated file such as `tests/test_csd_host_attested_observation.py` is created, add it to both path-filter lists and ensure it is included in the executed discovery/full suite. A test file that is not path-filtered can change without triggering this workflow.

## 11. Future locator retrieval and reversibility

HMAC pseudonyms are intentionally irreversible. After Stage 1A, CSD alone cannot reconstruct a raw QQ message ID, Bilibili video ID, account ID or source URI from the pseudonym.

This is the correct default for the cognitive event log, but it has a future integration consequence: any later authorized platform operation that must revisit or act on a specific external resource cannot reverse the CSD pseudonym. Such a capability would require a separate host-only encrypted locator vault (or a fresh platform discovery step), with:
- encryption keys separate from identity pseudonymization and event-attestation keys;
- explicit access policy and audit events;
- no worker or model access to the vault by default;
- no raw locator copied back into CSD events or ordinary logs;
- recovery/backup and key-rotation design before production use.

Do not add this vault in Stage 1A. Stage 1A remains read-only and one-way. This note prevents a later implementation from weakening the CSD privacy boundary just to make outbound actions convenient.


## 12. Pre-implementation security review clarifications — 2026-11-29

The following requirements close ambiguities found by reviewing the actual request, worker and mapping contracts. They refine this design; they do not authorize runtime changes before the CI capacity gate.

### 12.1 Host-created request identity and replay

- Do not treat `ObservationRequest.request_id` as proof of host origin. It is supplied at the adapter API boundary and may be caller-controlled. The host ingestion service must create its own cryptographically random request nonce (at least 128 bits from the OS CSPRNG) after selecting the registered adapter manifest.
- Keep the caller request ID, host nonce, adapter ID/version, platform and normalized target binding as distinct values. Only the host nonce and host-selected manifest identity are included in the attested envelope. Do not copy a caller-provided ID into a field described as host-authenticated.
- A retry of the exact same signed event/envelope is an idempotent duplicate. A new ingestion attempt must get a fresh host nonce and a fresh event identity. The append transaction must reject reuse of one host nonce by a different event identity; enforce this with a durable uniqueness check/index, not a process-local set. Recovery must validate this invariant too.
- The attestation binds the nonce, but the nonce is not a substitute for the MAC. Never accept a worker-provided nonce or request binding.

### 12.2 Pre-ingestion data-flow and diagnostics

- The privacy boundary starts before model context, durable storage and diagnostics—not merely at CSD serialization. Raw `ObservationRequest.target_ref`, request payload fields, worker DTO references and URI locators may be used transiently for the requested platform read, but must not be added to model prompts, durable request logs, event metadata, error messages, telemetry or ordinary diagnostics.
- Treat worker warnings and free-form error details as untrusted content that may echo identifiers. Do not persist or forward them verbatim. Map recognized failures to a small allowlisted error-code vocabulary and discard unknown free-form details; any retained bounded semantic note must be host-authored and demonstrably identifier-free.
- The host must construct the v3 payload from an explicit allowlist of schema fields after transformation. Do not serialize arbitrary worker metadata or copy unknown keys into provenance.
- Validate structured references before HMAC: exact UTF-8 encodability, bounded byte length per field, reject NUL and disallowed control characters, reject empty/whitespace-only values, and avoid logging rejected values. Do not Unicode-normalize opaque IDs. Define separate maximum byte limits for account/actor/resource refs and URI locators in the implementation contract; do not rely on a single unconstrained string validator.
- This does not claim that arbitrary observation content, captions, messages, subtitles or extracted text is scrubbed. Such content remains untrusted and must not be described as anonymized. Keep it out of model context until the later trust/ingestion policy explicitly permits it.

### 12.3 Key hierarchy and version lifecycle

- Replace the single ambiguous provider sketch with two narrow capabilities: an identity pseudonymization service and an event-attestation signer/verifier. Neither API exposes raw key bytes to WorkerHost, adapters or CSD.
- Specify deterministic domain-separated key derivation from a host master secret using HMAC-SHA-256 with fixed, versioned labels (for example, separate labels for identity references and event attestation). Identity purpose separation remains an additional input domain. The identity and attestation derived keys must never be interchangeable.
- Record independent non-secret key IDs and positive versions for the identity and attestation domains. Pin active versions in host configuration; missing or mismatched configuration fails closed. Verification resolves the exact historical attestation key ID/version recorded in the event. Do not silently fall back to the current key.
- Document a production secret-provider decision, backup/restore procedure and key availability check before deployment. Backups must preserve all versions required by durable events. Loss of an identity key prevents stable future pseudonym generation; loss of an attestation key prevents historical verification. These are separate operational failure modes.
- Use constant-time MAC comparison. Reject malformed algorithm labels, key IDs, versions, MAC lengths and encodings before comparison. MAC is over a canonical, versioned envelope encoding with deterministic field ordering and explicit UTF-8/JSON constraints; reject non-finite numbers and unsupported payload types rather than silently coercing them.

### 12.4 Attested payload and URI policy

- The host must never persist a raw source URI after HMAC transformation. Do not assume parsing a URL and replacing only its final path segment is sufficient: identifiers may occur in hostnames, query strings, fragments, nested/escaped paths and user-info. Treat the complete original locator as an opaque value for its dedicated HMAC purpose.
- The host-created event ID and correlation ID must be derived only from host-selected non-secret metadata and host pseudonyms; they must not embed adapter-supplied raw references, caller request IDs or unkeyed worker observation IDs.
- Include an explicit attestation envelope version and canonicalization version. Bind event ID, occurred-at, correlation ID, event type, host-selected source, registered manifest identity/version, platform, host nonce, identity key ID/version, and the complete canonical payload excluding only the MAC bytes. Attestation algorithm and key metadata are themselves validated and bound.
- The v3 schema validator must reject raw/unversioned references in every structured reference slot and require the correct purpose/platform/key-version prefix. Prefix checking is schema hygiene only; cryptographic attestation remains mandatory.

### 12.5 Scope and compatibility clarifications

- Existing adapter DTOs and `ObservationEvidence` remain untrusted transport structures. Do not mutate their meaning globally or pretend their current fields have become pseudonymous. Introduce a separate host-ingested v3 type/constructor so legacy v2 mapping remains stable and clearly marked as un-attested.
- Ensure the host's registered manifest is the source of adapter ID/version/platform; do not trust metadata returned by the worker even if it matches expected strings. Confirm the requested operation/capability is declared by the manifest before dispatch.
- The host should discard or redact transient raw DTO references as soon as v3 construction completes, but Python object deletion is not secure memory erasure and must not be represented as such.
- No arbitrary-content sanitization, locator vault, account linking, subject resolution, preference changes, goal changes, or outbound platform action is introduced by these clarifications.

**Implementation readiness note:** Stage 1A is still design-only. Before coding, turn the limits, envelope canonicalization, key derivation labels, nonce uniqueness storage and host-only capability construction into explicit typed contracts and focused tests. Do not relax the CI/billing gate recorded in the current handoff.


## 13. CSD event-store integration review — 2026-11-29

A second static pass followed the actual append, duplicate, direct-read and Recovery control flow in `core/csd/cognitive.py`. The following wiring details are mandatory; the section 10 checklist remains the exhaustive event-family inventory.

### 13.1 Keep public validation and host authority separate

- Current `submit_event()` calls `_validate_event(event)` and then `_append_event(..., internal=False)`. Do not make v3 public by adding it to the generic public event allowlist or by trusting the existing `internal` boolean.
- Add an explicit host-ingestion capability/facade whose construction is controlled by the trusted host composition root. Its append method must accept only a host-created, already-pseudonymized and attested envelope and must invoke the injected verifier inside the same CSD write transaction before insertion.
- Prefer a dedicated capability type/token that is not passed to adapters or workers. The capability object is in-process defense-in-depth, not a sandbox against hostile code executing inside the host interpreter. The MAC remains the durable trust proof.
- The CSD store must receive a narrow verifier interface at construction. It must not receive signer methods or key bytes. The host signer should not be reachable from the worker-facing adapter interface.
- The generic event validator must continue to reject v3 through public submission. A distinct internal validation branch may validate schema, but must require an explicit verified-host context/capability; a boolean such as `internal=True` alone must never authorize v3.

### 13.2 One event-local attestation verifier across all trust paths

- Current `_validate_event_local_shape` is called by `get_event` and duplicate acknowledgement. Recovery separately iterates the immutable stream, validates canonical event JSON with `_validate_event`, then rebuilds projections. These are distinct code paths.
- Extract one version-specific v3 validator that checks schema, pseudonym reference format/purpose/platform/key version, canonical envelope and attestation. Call it from: host append transaction; `_validate_event_local_shape` for direct reads and duplicate acknowledgement; and Recovery's per-event validation loop.
- Recovery must not infer trust from `source`, event ID, an `internal` flag reconstructed from durable strings, or ordinary SHA-256 payload/event digests. Those digests detect accidental inconsistency; only the injected MAC verifier establishes host origin.
- Existing proposal/evidence readers call `get_event` for referenced observations. Once v3 is accepted as an evidence family, ensure those paths therefore reach the same attestation verifier rather than validating only the event-type string.
- Keep event-family allowlists, projection dispatch and evidence validators version-aware. Avoid broad replacement of v2 validator calls with a permissive union validator.

### 13.3 Durable nonce uniqueness and transaction ordering

- The append transaction should validate the incoming candidate's canonical schema and MAC before either insertion or duplicate acknowledgement. For an existing event ID, validate the stored event's MAC first, then compare immutable envelope/payload for exact idempotency.
- For a new event ID, check the host nonce against prior v3 events inside the same `BEGIN IMMEDIATE` transaction (or a dedicated table with a unique constraint in the same transaction). Reject reuse for a different event. Exact same event ID + exact same attested envelope is the only allowed retry.
- Recovery must rebuild/check the nonce uniqueness invariant over the authoritative event stream, not trust a derived projection or process-local cache. If a dedicated nonce ledger is introduced, it must be rebuildable from signed event history and consistency-checked.
- Do not rely on a process-local "seen nonce" set: multiple host processes/restarts and concurrent append attempts must remain safe.

### 13.4 Projection and migration compatibility

- Schema migration must be additive and transactional. Existing database schema v6 and v1/v2 event history remain valid; no migration may rewrite old event payloads, event IDs, source strings or digests to make them look attested.
- Projection rebuild must treat v3 as an observation only after MAC validation, and must not invoke signer, adapter, model, network or platform code. Recovery uses verifier-only capability and the historical key resolver.
- Direct reads of v3 must fail closed if the verifier or historical key is unavailable. Legacy v1/v2 direct reads must retain their existing behavior and must be explicitly classified as legacy/unattested, not upgraded by inference.

**Static review result:** the existing code has a clean central append transaction and a shared local-shape path for reads/duplicates, but Recovery has a separate validation loop. The implementation must explicitly wire the same v3 verifier into all three locations. No source code or tests were changed in this review.


## 14. Observation-family consumer audit — 2026-11-29

A full occurrence scan of `OBSERVATION_EVENT` / `OBSERVATION_EVENT_V2` in `core/csd/cognitive.py` found an additional pre-existing validator-dispatch defect relevant to the Stage 1A migration.

### 14.1 Confirmed v2 dispatch inconsistency

In the ordinary (non-grounded) proposal decision path, the code first permits both v1 and v2 observation event types, but then unconditionally calls the v1-only `_validate_observation(evidence_record["payload"])`. That v1 validator requires an exact six-field payload and rejects the provenance-complete v2 payload. This is inconsistent with the event-type allowlist and the v2 support elsewhere.

This appears to be a latent decision-path defect, not a Stage 1A regression. It must be fixed with a focused regression test before or alongside v3 integration:
- create a valid v2 observation;
- create an ordinary proposal referencing that observation;
- run the deterministic decision path;
- verify the v2 evidence is validated by the v2 validator and the expected decision is recorded;
- retain a negative test for unsupported event families.

Do not simply loosen the v1 validator to accept v2 fields. Keep strict version-specific validation.

### 14.2 Use one version-aware observation evidence dispatcher

Stage 1A should introduce one internal helper conceptually equivalent to `validate_observation_evidence_event(event, verification_context)`, with explicit branches:
- v1: legacy shape validator; classify as legacy/unattested;
- v2: legacy provenance validator; classify as legacy/unattested;
- v3: strict schema + pseudonym-purpose/key-version checks + host MAC verification; classify as host-attested.

Use the dispatcher consistently wherever code consumes an observation as evidence, not merely in the event-type allowlists. At minimum audit:
- existing evidence-history validation (currently checks v1/v2 then calls `get_event`);
- decision evidence-history validation and ordinary proposal evaluation;
- grounded claim evaluation;
- candidate evaluation and all evidence projection/replay consumers;
- direct event reads, duplicate acknowledgement and Recovery;
- projection application and Recovery's known-event-family allowlist.

For each consumer, distinguish "is an observation event" from "is a cryptographically verified observation event". An event-type match alone must never authorize evidence use. The helper must preserve v1/v2 compatibility while ensuring v3 always passes the attestation verifier.

### 14.3 Acceptance criteria added

- Add a v2 ordinary-proposal regression test proving the current inconsistent dispatch is corrected.
- Add v3 evidence tests across both ordinary and grounded proposal paths; no unverified v3 observation may be used to accept a memory candidate.
- Add tests that v1/v2 remain readable and explicitly legacy/unattested, while v3 missing verifier/key fails closed.
- Add a static or focused test ensuring every evidence consumer uses the version-aware dispatcher rather than hand-written v1/v2 type checks followed by a single-version validator.

No source or test was changed in this audit. This is a code finding and test requirement only; do not claim the regression is fixed until implemented and executed.


## 15. Exact observation-consumer wiring checklist — 2026-11-29

A follow-up scan traced the concrete consumers in `core/csd/cognitive.py` and `core/csd/cross_episode_review.py`. Do not implement v3 by globally adding its constant to every `{v1, v2}` set. Each site has a distinct responsibility.

| Code location / current behavior | Required v3 treatment |
|---|---|
| `_validate_event` event-family allowlist and v2 dispatch (around lines 510–527) | Keep public v3 rejection. Add a separate host-authorized v3 schema branch; never authorize by `internal=True` alone. |
| `_validate_existing_evidence_history` (around 552–576) | Preserve backward-sequence check; dispatch existing observation through `get_event`/the common version-aware verifier, including v3. |
| `_validate_decision_event_history` (around 713–739) | Current evidence loop checks type and chronology using SQL rows but does not load/verify observation events. For any accepted/accepting outcome, resolve each extant observation through the common verifier; keep missing evidence semantics unchanged. |
| `_validate_decision_event` (around 1907–1926) | Same gap in the decision-local validator: SQL type check alone is insufficient for v3. Verify the actual historical event and enforce chronology before an accepted decision is considered valid. |
| `_evaluate_grounded_claims` (around 1545–1557) | Current `get_event` read is a useful integrity boundary; replace hand-written v1/v2 shape branch with the common dispatcher. v3 content remains untrusted and only becomes admissible as source evidence after attestation verification. |
| `evaluate_proposal` ordinary path (around 2261–2272) | Fix the confirmed bug: it permits v1/v2 event types but always invokes v1 validator. Dispatch v1 and v2 correctly; add v2 ordinary proposal regression. Add v3 only through the common verifier. |
| `_apply_projection_event` (around 1714–1718) | Projection replay may accept v3 only after Recovery has verified its attestation; still validate the v3 schema here as defense-in-depth, without signer/network/model calls. |
| `recover` known-event allowlist and replay loop (around 3000–3033) | Add v3 family and invoke the same MAC verifier for every v3 event before projection. Rebuild and validate host nonce uniqueness from durable history. |
| `cross_episode_review._resolve_reference_bundle` (around 219–249) | `store.get_event` already provides the direct-read integrity boundary; expand the observation family only alongside common verification. Add an explicit v3 provenance projection allowlist that cannot accidentally expose identity pseudonyms or raw locator fields to the reviewer/model. |
| `cross_episode_review._build_review_snapshot` (around 498+) | Proposal event read remains normal CSD integrity path. Ensure source observations have been verified by the resolver; snapshot provenance for v3 must contain only host-approved non-identifying metadata, not HMAC refs or raw locators. |

### 15.1 Important distinction: event existence vs trusted evidence

- Chronology and event-family membership are necessary but not sufficient.
- Every observation used to support an accepted memory/decision must pass version-aware event validation. For v3, this includes MAC verification using the event's historical key version.
- Missing evidence may retain the current `needs_more_evidence` / rejected behavior; a present but invalid or unverifiable v3 event is corruption/untrusted input and must fail closed, not be silently downgraded to missing evidence.
- Rejected decisions may record why evidence was disallowed, but they must not use invalid v3 content to support any accepted state.
- Keep legacy v1/v2 readable and classified as legacy/unattested. Their compatibility must not be misrepresented as cryptographic host attestation.

### 15.2 Test placement and required cases

- `tests/test_csd_observation_v2.py`: add the missing ordinary proposal -> v2 evidence -> `evaluate_proposal` regression next to the existing grounded v2 test. Existing test coverage confirms grounded v2 use, not ordinary v2 decision use.
- `tests/test_csd_cognitive.py`: add accepted decision-history tampering/forgery tests proving SQL event-type membership alone cannot authorize v3; ensure chronology and verifier are both enforced.
- Add focused v3 suite (new `tests/test_csd_observation_v3.py` or equivalent) for public-submit rejection, host append, direct read, duplicate, Recovery, nonce reuse, key rotation/historical key resolution, and invalid/tampered MAC.
- `tests/test_csd_cross_episode_review.py`: add v3 source evidence review coverage, including that reviewer snapshots never contain account/context/actor/parent pseudonyms or source URI locator pseudonyms.
- Run a static audit/test asserting all observation evidence consumers route through the shared dispatcher. This should fail when a future consumer adds a v3 event-type check but omits attestation verification.

No runtime code or tests were changed in this audit. These are implementation requirements, not passing test results.
