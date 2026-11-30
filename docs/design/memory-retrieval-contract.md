# Accepted Memory Retrieval Contract

> Status: **prototype API contract; not a frozen CSD specification**  
> Implementation: `CognitiveMemoryStore.get_memories()` and `get_memory()`

## 1. Purpose

Memory Retrieval must expose accepted durable memory with its provenance and epistemic distinctions. It must not promote pending proposals, rewrite memory, or alter personality/affect as a side effect of reading.

The current implementation is a minimal deterministic retrieval API. It is not semantic search.

## 2. APIs

### 2.1 get_memories

Conceptual signature:

    get_memories(
        query=None,
        memory_kind=None,
        epistemic_type=None,
        evidence_event_id=None,
        limit=None,
        offset=0,
    )

Filters combine with logical AND:

- `query`: case-insensitive substring search across legacy `content` and v2 claim `text`;
- `memory_kind`: exact memory-kind match;
- `epistemic_type`: `source_assertion` or `inference`; returns only memories containing at least one claim of that type;
- `evidence_event_id`: exact source event identity match;
- `limit`: optional positive integer;
- `offset`: non-negative integer pagination offset.

The return value contains accepted memories only. It returns the complete memory record, not only the matching claim, so evidence, decision, proposal, transition, uncertainty, and locator provenance are retained.

### 2.2 get_memory

`get_memory(memory_id)` returns one accepted memory by stable ID, including full provenance. Unknown IDs raise `KeyError`.

## 3. Compatibility

- Legacy v1 memories expose a free-form `content` field and `evidence_event_ids`; they remain retrievable.
- Grounded v2 memories expose a `claims` array. Each claim retains its `epistemic_type`; source assertions include exact evidence locators, and inferences include their source claim IDs.
- An `epistemic_type` filter does not classify legacy free-form memories as source assertions or inferences.
- Pending proposals are available only through proposal/event diagnostic reads, not normal accepted-memory retrieval.

## 4. Read-only invariant

Before returning results, retrieval compares the accepted-memory projection count with the authoritative accepted-decision count. If they differ, it fails closed with an integrity error and requires Recovery; it does not return a partial list. The same consistency guard applies to both list retrieval and single-memory lookup. The same consistency guard applies to both list retrieval and single-memory lookup.

Retrieval must not:
- append events;
- update a decision or memory status;
- change state version;
- update affect, preferences, self-model, or goals;
- create retrieval-derived memories;
- trigger an external action.

The current tests assert that event count and authoritative state snapshot remain unchanged after reads, and that list/single-record retrieval fails closed when the accepted-memory projection is incomplete.

## 5. Known limitations

- `query` is a case-insensitive substring filter only.
- No embedding/vector similarity, semantic ranking, recency scoring, salience weighting, or cross-language retrieval is implemented.
- Pagination uses stable accepted-memory insertion order but has no snapshot token; concurrent additions between pages can shift offsets.
- There is no retention, privacy-scope, redaction, or deletion policy yet.
- The query filter returns the complete containing memory, not a claim-only excerpt.

Do not describe this as semantic Memory Retrieval. It is the first deterministic read API with source and epistemic filters; semantic retrieval is a later layer that must preserve the same provenance and read-only boundaries.


## 6. Accepted target architecture direction — hybrid, evidence-grounded retrieval

> Status: **accepted project direction; future implementation work, not implemented or verified**  
> Decision recorded: 2026-12-01

The long-term CSD memory system must not reproduce a keyword-only memory store with a small fixed card cap or a fixed number of records injected into every model request. Retrieval quality and durable storage capacity are separate concerns. Increasing storage capacity alone does not solve recall failures.

### 6.1 Authority and storage boundary

- The immutable CSD event history remains the authoritative record of observed experiences and accepted cognitive decisions.
- Accepted-memory records and typed memory views (for example working, episodic, semantic, self, and goal-related views) are derived/read models. They must retain provenance and remain rebuildable where applicable; they are not competing authorities.
- Embeddings, vector indexes, keyword indexes, entity/relationship indexes, summaries, and retrieval caches are derived indexes/projections. They must be rebuildable from authoritative records and must never become the sole copy of a memory or its evidence.
- Reading/retrieving memory is read-only: it must not silently accept proposals, revise beliefs/preferences, change affect/goals, or create external side effects.
- Preserve epistemic distinctions (source assertion vs inference), acceptance status, uncertainty, timestamps, source locators, and privacy scope through retrieval and context assembly.

### 6.2 Required hybrid retrieval channels

The target retrieval layer must support coordinated use of:

1. **Lexical/exact retrieval** for names, exact phrases, identifiers, quoted details, and precise terms.
2. **Semantic/vector retrieval** for paraphrases, synonyms, conceptual similarity, and meaning-based matches when the query does not repeat the original wording.
3. **Entity and relationship/associative retrieval** for linked people, projects, events, preferences, causes, and other memory-to-memory relationships, including bounded multi-hop expansion when justified.
4. **Temporal retrieval** for time ranges, sequence, before/after questions, and recurrence.
5. **Structured filtering** for memory kind, epistemic type, acceptance/revision status, provenance, confidence/uncertainty, and access/privacy scope.

No single channel is sufficient. The query planner may select or combine channels according to query intent. Semantic similarity must not be treated as proof that two statements describe the same event or that an inference is a fact.

### 6.3 Candidate selection and context assembly

- Use staged retrieval: generate candidates from relevant channels, normalize/deduplicate, rerank, preserve diversity where multiple episodes matter, and assemble a bounded context.
- Ranking must consider query relevance, durable importance/salience, source reliability and epistemic status, temporal relevance, revision/conflict state, and privacy scope. Recency is useful but must not automatically outrank a highly important older memory.
- Do not impose a universal fixed record count such as 8 or 44 as the system-wide recall policy. Any per-stage candidate limits are implementation safeguards, not the definition of how much memory the system can remember or retrieve.
- Respect an explicit model-token/context budget, not only character counts. Allocate context dynamically to the current task; return concise evidence-grounded excerpts plus locators rather than blindly injecting whole records.
- Support iterative retrieval/expansion when the first pass is insufficient: follow relevant relationships, inspect source episodes, and stop when evidence coverage is adequate or the budget is reached.
- When evidence is missing, conflicting, stale, or ambiguous, expose that uncertainty rather than silently selecting one convenient memory.

### 6.4 Traceability and safety

Every surfaced memory or claim must be traceable to its accepted memory decision and, where applicable, original event/evidence locators. Retrieval must not turn semantic resemblance into fabricated autobiographical continuity. Conflicting or superseded memories must remain inspectable with their revision history; the system must distinguish current belief from historical belief.

Embedding providers and vector-store implementations must be replaceable behind interfaces. Model/version metadata must be recorded for derived embeddings, and indexes must support rebuild/migration without rewriting authoritative history. No embedding provider, vector database, or hosting vendor is selected by this decision.

### 6.5 Evaluation and acceptance gates

Before treating semantic/hybrid retrieval as complete, create a versioned retrieval evaluation set containing representative Chinese and English queries, paraphrases/synonyms, exact names/details, temporal questions, entity/episode relationship questions, ambiguous queries, contradictions, and deliberately irrelevant distractors.

Measure at minimum:
- Recall@K and whether required evidence is retrieved;
- MRR or NDCG for ranking quality;
- precision/false-positive rate and irrelevant-memory injection;
- provenance/source-event traceability and epistemic-label preservation;
- contradiction, supersession, and stale-memory handling;
- token-budget compliance and graceful truncation/iterative expansion;
- deterministic behavior under index rebuild and provider/model-version changes.

Tests must prove that retrieval is read-only and that derived indexes can be rebuilt from authoritative data. Do not claim a retrieval gate passed unless the corresponding tests actually ran.

### 6.6 Implementation sequence

1. Specify query classes, privacy/authority boundaries, context-budget policy, and the evaluation corpus; establish a baseline against the current lexical selector.
2. Define provider-neutral retrieval/index interfaces and metadata/versioning; keep the CSD event log and accepted-memory decisions authoritative.
3. Add semantic/vector retrieval alongside—not instead of—lexical, structured, temporal, and relationship retrieval.
4. Add candidate fusion, reranking, deduplication/diversity, source tracing, and adaptive token-budgeted context assembly.
5. Integrate retrieval into ordinary conversation/model request paths, not only the existing grounded-memory-proposal generation path.
6. Add index rebuild, migration, conflict/supersession, privacy, and end-to-end evaluation gates before relying on it for autonomous cognition.

### 6.7 Current implementation boundary (do not overstate)

At the time this direction was recorded:
- `CognitiveMemoryStore.get_memories()` is a deterministic read API with substring and structured filters; it has no embedding/vector search.
- `build_prior_memory_context()` uses lexical overlap and currently defaults to at most 8 items, 1,200 characters per item, and 8,000 total characters.
- That bounded prior context is wired into the grounded memory-proposal pipeline; it is not yet a general recall layer for every ordinary chat request.
- The 8-item selector limit is local to this context builder. It is not a declared 8-memory storage cap or the intended system-wide retrieval policy.
- Semantic/vector, relationship, and general temporal retrieval, adaptive token-budgeted assembly, and broad chat-path integration remain future work.

Future implementation and review must use this section as the target direction unless the project owner explicitly changes it.
