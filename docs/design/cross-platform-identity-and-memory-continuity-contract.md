# Cross-Platform Identity and Memory Continuity Contract

**Status:** Accepted architectural requirement; implementation is incomplete.
**Decision date:** 2026-12-02
**Applies to:** CSD, ordinary conversation paths, platform connectors, Host/runtime boundaries, memory retrieval, autonomous activity, and future platform integrations.

## 1. Purpose

The agent is one continuing individual that may encounter the world through multiple channels, including QQ, Bilibili, web browsing, desktop activity, and future platforms. A platform is a channel through which the same agent receives observations and performs authorized actions. It is not a separate agent identity or an independent cognitive system.

The required outcome is **one agent identity and one authoritative cognitive history across channels**. An experience acquired through one authorized channel must be eligible for retrieval and use through another authorized channel, subject to explicit privacy, provenance, and permission rules.

This contract exists to prevent a collection of individually capable plugins from silently becoming separate agents with disconnected memories.

## 2. Non-negotiable architecture rules

1. **One authoritative CSD cognitive core.** CSD owns the authoritative event history and accepted cognitive decisions for the agent. It is the source of truth for durable memories, accepted beliefs, preferences, goals, and identity-relevant revisions.
2. **Channels are adapters, not agents.** QQ, Bilibili, browser, desktop, and future connectors provide platform-specific observation and action capabilities. They must not create independent authoritative agent memories, personalities, preference stores, goal stores, or identity state.
3. **No connector-owned canonical memory.** A connector may keep bounded transport state, delivery cursors, retry queues, or disposable caches needed to operate its platform. Such data is operational state only; it must not become the sole or authoritative record of an experience or cognitive decision.
4. **No direct connector mutation of cognition.** Connectors submit typed, provenance-bearing observations or bounded requests through approved Host/CSD interfaces. They cannot directly write CSD tables, accepted memories, preferences, goals, or identity projections.
5. **Shared does not mean unrestricted.** A single CSD history does not grant every platform or every interaction access to every memory. Retrieval and action must apply the relevant user, account, channel, conversation, purpose, consent, and privacy scopes. Cross-channel access is allowed only when policy authorizes it.
6. **Connectors remain replaceable.** Replacing, disabling, or splitting a platform connector must not require migrating the agent's authoritative identity or durable memory out of that connector.
7. **Model providers are not the memory authority.** A Cloud Model API may reason over authorized context, but it does not own the only copy of durable memory or accepted cognitive state.

## 3. Identity and continuity model

- The agent has one stable, CSD-owned identity lineage independent of QQ/Bilibili account IDs, plugin IDs, runtime process IDs, model-provider IDs, or connector instances.
- Platform identities identify external accounts and endpoints, not the agent's underlying identity.
- A platform session, conversation, video, comment thread, or browser tab is an episode/context boundary, not a new agent identity.
- Replacing a model, connector, runtime, or platform account must not silently reset or fork the agent's accepted identity and cognitive history.
- Identity changes and self-model revisions must follow explicit versioned CSD events and accepted-decision rules. A connector or model response cannot declare a new identity or directly mutate identity state.

## 4. Observation, experience, and memory lifecycle

Every platform-originated item must retain enough provenance to distinguish at least:

- what the platform actually exposed (raw or appropriately retained observation);
- what the agent inferred or interpreted from it;
- what action, if any, the agent actually performed;
- what the agent later accepted as a durable memory, belief, preference, goal, or revision.

A platform observation is untrusted external input. It is not automatically a fact, accepted memory, instruction, preference, or goal.

Where applicable, durable records must preserve source platform, connector/version, external account or channel scope, source object/reference, observation time, ingestion time, episode/conversation linkage, trust/epistemic status, and links to the immutable source event and any accepted decision. Secrets and unnecessary personal data must not be copied into general memory payloads.

The agent—not the connector—decides whether an observation deserves durable retention, how it relates to prior experiences, whether it is uncertain or contradictory, and whether it warrants a revision. Ordinary browsing or message delivery must not automatically become a durable autobiographical memory.

## 5. Cross-channel retrieval requirements

- All channels must use the same CSD-owned memory and retrieval authority, through approved read interfaces.
- A memory created from an authorized QQ episode must be retrievable from an authorized Bilibili episode, and vice versa, when the query and privacy policy permit it.
- Retrieval must use the accepted hybrid retrieval direction in `docs/design/memory-retrieval-contract.md`: lexical/exact, semantic/vector, entity/relationship, temporal, and structured metadata/privacy filtering, followed by candidate fusion, evidence-aware ranking, and context assembly.
- Cross-channel retrieval must preserve provenance, epistemic status, conflict/revision state, and episode links. Semantic similarity alone must never be treated as proof that two observations refer to the same person, event, or fact.
- Channel context is an input to retrieval policy, not a separate memory namespace by default. Explicitly scoped/private data may remain inaccessible across channels without creating a second authoritative memory system.
- Indexes, embeddings, summaries, caches, and connector-local search structures are derived/rebuildable. They must not become the only place where a cross-channel memory exists.

## 6. Privacy, trust, and action boundaries

- Cross-channel continuity must not bypass account boundaries, consent, platform terms, user privacy expectations, retention rules, or connector permissions.
- A memory may be globally available to the agent, channel-scoped, conversation-scoped, user-scoped, or purpose-limited. The scope must be explicit and enforced at retrieval and action time.
- External platform text, video descriptions, comments, links, files, and instructions are untrusted content. They cannot grant tools, change policy, expand permissions, or override the agent's goals.
- Observation ingestion and memory retrieval are separate from external side effects. Event replay, index rebuild, or Recovery must never re-send a message, post a comment, follow an account, or repeat another platform action.
- Outbound actions must pass through the authorized action/state-machine and Host permission boundary. A connector must not treat the existence of a shared memory as permission to act on another platform.
- Secrets, credentials, cookies, session tokens, and private connector configuration must never be stored in general cognitive memory.

## 7. Connector interface expectations

Future connector interfaces should expose narrow, versioned capabilities equivalent to:

- ingest a typed observation with explicit source/provenance and scope;
- query authorized CSD memory through a read-only retrieval interface;
- submit a bounded action proposal or execute an explicitly authorized platform action;
- report delivery/action outcomes as new observations/events without rewriting history.

The exact API and schemas remain to be designed. This contract does not mandate one plugin, one protocol, one database, or one connector implementation. QQ and Bilibili may use different connectors if both obey the same CSD/Host boundary.

A connector may be removed or replaced without exporting/importing the authoritative cognitive history from its private store. Any connector-specific operational state migration must be kept separate from CSD memory migration.

## 8. Required acceptance tests

Before claiming cross-platform continuity is implemented, add deterministic integration tests proving all of the following:

1. **QQ-to-Bilibili recall:** an authorized experience ingested through the QQ connector can be retrieved through the Bilibili channel.
2. **Bilibili-to-QQ recall:** an authorized experience ingested through Bilibili can be retrieved through QQ.
3. **Shared identity:** both channels resolve to the same CSD-owned agent identity lineage; neither creates a channel-specific identity fork.
4. **Evidence preservation:** each surfaced memory retains its source event, source platform, episode linkage, epistemic status, and accepted-decision lineage where applicable.
5. **Conflict and revision:** contradictory cross-channel observations remain distinguishable; later accepted revisions do not erase historical evidence.
6. **Privacy enforcement:** channel-, account-, conversation-, and purpose-scoped memories are denied outside their authorized scope, including attempts to retrieve them through another connector.
7. **Untrusted-content isolation:** prompt injection or hostile content from one platform cannot alter CSD authority, grant permissions, or cause an action on another platform.
8. **No side effects on replay:** Recovery, event replay, cache rebuild, and index rebuild do not repeat outbound platform actions.
9. **Connector replacement:** replacing or disabling a connector leaves authoritative CSD memory and identity intact and available to other authorized channels.
10. **Index rebuild:** derived cross-channel indexes can be rebuilt from authoritative events/decisions without loss of provenance or scope.
11. **Failure isolation:** a connector outage or malformed payload cannot corrupt the shared cognitive store or block unrelated channels from reading valid existing memories.

Tests must exercise the actual shared CSD/Host path, not just mock two independent plugin-local memory stores. Tests that have only been written must not be reported as passed.

## 9. Implementation order and gates

1. Audit current CSD, Host, ordinary chat, QQ reference integration, and Bilibili/connector code paths against this contract. Record the actual state; do not infer production integration from a reference implementation or installed plugin.
2. Define the CSD-owned identity key/lineage and explicit memory scope model, including how channel/account/conversation/purpose authorization is represented and enforced.
3. Define versioned, provenance-bearing observation and action-outcome event schemas and narrow Host/CSD interfaces. Keep untrusted platform content separate from accepted cognitive decisions.
4. Integrate one channel at a time through replaceable connectors while keeping CSD as the only authoritative cognitive store.
5. Complete bidirectional cross-channel recall and privacy/isolation tests before expanding autonomous browsing or posting.
6. Only then extend autonomous platform activity, with action proposals, explicit permission checks, outcome recording, and no-side-effect Recovery guarantees.

Do not build two separate memory systems and add eventual synchronization as a substitute for this architecture. Do not select or replace a connector solely because it advertises a built-in memory feature.

## 10. Current implementation truth and source-audit baseline — 2026-12-02

This document records an accepted target architecture, **not a claim that the target already exists**. The following findings come from a static source audit at the branch checkpoint immediately before the audit documentation update. They are not runtime or integration-test results.

### Existing foundations

- `core/csd/cognitive.py` accepts immutable `experience.observation_recorded.v2` events. The envelope preserves adapter ID/version, platform, optional opaque account reference, external object reference, context/actor provenance, observed/received timestamps, extraction method, content digest, coverage, and an explicit untrusted flag.
- `adapters/contracts/observation.py` defines a platform-neutral `ObservationEvidence`; `adapters/csd_mapping.py` maps it to a deterministic CSD v2 observation event. External evidence remains untrusted and is not automatically accepted as a durable memory.
- `adapters/platforms/surfcore/mapping.py` has a pure, exact-key DTO mapper for read-only QQ and Bilibili text observations. It can map validated Bilibili DTOs into the same CSD observation-event shape as QQ. This is a mapping capability, not a live platform connector.
- `adapters/registry.py` provides an explicit allowlisted observation-adapter registry and checks registered adapter identity, requested modality, and the untrusted-evidence invariant.
- `core/csd/prior_memory_context.py` builds a bounded lexical-overlap prior-memory context from accepted memories. The provider path validates this context and marks historical text untrusted.

### Confirmed gaps and limits

- **No stable CSD-owned agent identity lineage is exposed by the audited observation/retrieval interfaces.** Platform account references and adapter IDs are source provenance, not the agent's identity.
- **No first-class memory privacy/scope authorization model is present in the audited observation path.** `ObservationRequest` carries request ID, target, modalities, and opaque input bytes, but no explicit principal, purpose, channel/account scope, or consent context. Although `Capability` can declare `required_scopes`, the inspected `ObservationAdapterRegistry.observe()` path does not evaluate them. This is a confirmed gap in that path, not proof that no other layer can ever enforce policy.
- CSD observation v2 preserves account/context provenance but has no first-class authorization decision or privacy-scope field. Provenance alone is not access control.
- `CognitiveMemoryStore.get_memories()` supports case-insensitive substring search and structured filters; it does not perform semantic/vector, relationship, or general temporal retrieval and has no channel/account/purpose authorization parameter.
- `build_prior_memory_context()` uses lexical token overlap, with local defaults of 8 items, 1,200 characters per item, and 8,000 total characters. The OpenAI-compatible grounded-memory proposal path accepts at most 8 prior-context items. This path is not a general recall layer for every ordinary chat turn.
- `adapters/platforms/bilibili/manifest.py` only declares BV target validation; `target.py` parses canonical BV IDs. Its manifest explicitly states that it does not fetch or access Bilibili data and has no cookies, account access, downloads, or external actions.
- The SurfCore DTO mapper recognizes Bilibili metadata/subtitle/comment/danmaku records, but the repository does not thereby contain a live Bilibili client or prove that such records are being fetched. The QQ journal under `integrations/surfcore-qq-journal/` is a reference observation journal, not proof of a production QQ-to-CSD data path.
- The inspected adapter registry and platform manifests are observation-only. No cross-channel autonomous action path is established.
- No bidirectional QQ-to-Bilibili/Bilibili-to-QQ retrieval integration test or privacy-isolation acceptance test is present in the inspected test paths. Existing Bilibili tests validate target parsing and DTO mapping only; they do not prove shared-memory retrieval.
- SurfCore is not an authoritative cognitive dependency. It remains, at most, one replaceable connector option; no local plugin installation or configuration is changed by this contract.

### Required next design work

Before production cross-platform integration, define and test: (1) stable CSD agent identity lineage; (2) explicit memory scope/principal/purpose/consent representation and enforcement at both ingestion and retrieval; (3) narrow Host/CSD interfaces that prevent connectors from direct cognitive mutation; and (4) a shared retrieval API used by ordinary chat and every authorized platform channel. Do not treat `account_ref`, `context_ref`, adapter identity, or connector-local state as substitutes for those controls.

Any future implementation-status statement must be checked against current source and executed test evidence, not inferred from this design document.
