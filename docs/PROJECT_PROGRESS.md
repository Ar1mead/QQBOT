## SCM callback exception / terminal-status race hardening — 2026-11-29

- A second static concurrency pass found that `handler()` previously appended callback exceptions after leaving the lifecycle lock. If `SERVICE_STOP_PENDING` publication failed after the stop signal woke the body, the body could enter finalization and read an empty `callback_errors` list before the callback recorded the failure. The finalizer also computed `failed` before acquiring the lock inside `publish()`.
- Fixed by keeping the complete control-handler decision and callback exception recording under the lifecycle lock, and by reading `callback_errors` plus publishing `SERVICE_STOPPED` atomically under that same reentrant lock.
- Added a concurrent regression that pauses a failing STOP_PENDING callback after the body wakes and returns, then checks that the terminal status remains service-specific failure.
- Source commit: `989cf3eed7b4811eda78b84fd9df579afac94655`. Test commit: `c0020c54d3a57b3c332be67d51dec1047e90d217` (both callback/body race tests use explicit lock-attempt events, not timing sleeps). Focused SCM suite now contains 16 test methods.
- **Not executed:** the 16 tests have not run in CPython 3.12 or a complete repository checkout. This container only has Python 3.13.5 and no repo checkout; the earlier clone attempt failed at GitHub DNS resolution. No Windows native SCM test or Actions run was performed.
- Host design §33.5 records the callback failure and terminal-status serialization contract. Production Host composition remains out of scope until CPython 3.12 tests and native Windows SCM gates are completed.

## SCM stop-callback/body-exit race hardening — 2026-11-29

- Re-read the live PR and branch-linked files. PR #1 was Open, Draft, Unmerged, base `main`, head `feature/csd-cognitive-memory-slice`; its live head at the start of this work was `c95923799d54859f94502a1015db905959ba1415`. That commit changed only `docs/HANDOFF_CURRENT.md`; the progress and handoff text incorrectly still named `90efa8e71e33c5807060450cdd9e52163c49fd04` as current HEAD. This documentation drift is corrected in the current update. No PR state/base/history operation was performed.
- Static concurrency review found a race in `run_windows_service`: the STOP callback calls `signal.set()` before setting `stop_requested`; the awakened service body could return and read the old flag before the callback completed. The body-exit checks now acquire the same lifecycle lock used by the callback, so they wait for STOP state publication and cannot observe that intermediate state.
- Source commit: `833d1727720ff9219cf284231afa380f667cd48e`. Focused test commit: `75f1fd0e4bb9346373a96be2c0ff069ba45b23d0`. The focused SCM suite now contains 15 test methods, including a cross-thread stop-callback/body-return interleaving regression.
- **Not executed:** all 15 tests remain unexecuted in a complete CPython 3.12 checkout. The current execution container has Python 3.13.5 only and no repository checkout; the earlier shallow-clone attempt failed before checkout because github.com DNS/network resolution was unavailable. No test pass is claimed. No Windows-native SCM/ABI validation occurred.
- Workflow remains unchanged and still omits `qqbot_host/**`, `tests/test_windows_service.py`, and `pyproject.toml` from its path filters; compileall omits `qqbot_host`; no focused SCM test step exists. No Actions run, rerun, or workflow dispatch was initiated. Current billing/runner availability remains unverified.
- Next: acquire a real CPython 3.12 complete checkout, run `python -m unittest discover -s tests -p test_windows_service.py -v` and `python -m compileall -q qqbot_host tests`; only then decide whether to amend workflow filters/steps after confirming zero-cost runner availability. Native Windows SCM callback ABI, service lifecycle, service identity, ACL and DPAPI checks remain separate gates.
- PR #1 must remain Open / Draft / Unmerged with base `main`. Never merge, close, mark Ready, retarget, rebase, force-push or rewrite history without explicit user approval.

## Prior live repository and test-execution audit (superseded) — 2026-11-29

The following records the previous audit snapshot at HEAD `90efa8e71e33c5807060450cdd9e52163c49fd04`. It is retained as history only. A later documentation-only commit advanced the branch to `c95923799d54859f94502a1015db905959ba1415`; subsequent SCM race-fix and documentation commits are recorded in the newer section above. Do not use this historical SHA or its 14-test count as current state.

- At that earlier snapshot, `qqbot_host/windows_service.py` used `threading.Event`, had no Kernel32 CreateEvent/SetEvent/WaitForSingleObject/CloseHandle bindings, and `tests/test_windows_service.py` contained 14 test methods.
- PR #1 was then Open / Draft / Unmerged with base=main and head matching that historical snapshot. No PR state, base, or history was changed.
- Latest ten repository Actions runs currently end at Run #828. Run #828 completed successfully on both Ubuntu and Windows and executed the complete workflow, including full test discovery; it tested only old commit 3b30c13f63673764c627a56741ddbe41fa0b2042, not current SCM code. No run exists in the returned recent-run list for current HEAD.
- The current workflow file blob is 1a0584c954132495266bb32f0d90609963dc1a05. Its compile step is python -m compileall -q adapters core tests; it omits qqbot_host. Its path filters omit qqbot_host/**, tests/test_windows_service.py, and root pyproject.toml; no focused SCM test step exists. Do not treat Run #828 as SCM verification.
- Attempted a shallow clone of the live branch in the available execution container. It failed before checkout because the container could not resolve github.com (DNS/network failure). The available interpreter is Python 3.13.5, not the repository's required CPython 3.12. Therefore the 14 tests were not run; no partial or simulated test result is claimed.
- The GitHub Actions jobs endpoint confirms both Run #828 jobs had allocated hosted runners and every step passed. Current Actions runner inventory and billing usage could not be independently read through the available read-only GitHub fetch endpoint; no current billing reset/remaining quota is asserted. No workflow dispatch, rerun, or paid usage was initiated.
- Next: obtain a real CPython 3.12 checkout/execution path (owner's Windows 11 environment or a confirmed zero-cost runner after checking current billing). Run python -m unittest discover -s tests -p test_windows_service.py -v, then compile qqbot_host. Only after the SCM tests execute should the workflow be amended to include Host package/tests and its path filters. Native Windows SCM ABI/lifecycle/service identity/ACL/DPAPI tests remain separate mandatory gates.
- PR #1 remains Open / Draft / Unmerged with base main; never merge, close, convert to Ready, retarget, rebase, force-push, or rewrite history without explicit user approval.

## SCM stop notification simplified to an in-process threading.Event — 2026-11-29

- The previous Win32 CreateEvent/SetEvent/WaitForSingleObject/CloseHandle stop-signal layer was unnecessary: both the SCM callback and service body execute inside the same Python process. Replaced it with `threading.Event`, retaining the injectable signal factory for deterministic tests. The SCM native boundary now only binds Advapi32 dispatcher/handler/status APIs; no Kernel32 event handle is created or closed.
- This removes the specific SetEvent-failure mode in which a service body blocked indefinitely on the native event might never wake. A cross-thread regression now starts a waiter thread and confirms the SCM control callback wakes it through the event.
- Rewrote the focused tests around the new boundary: 14 fake-SCM tests remain, including status publication failure, handler registration/dispatcher failure, repeated STOP, and cross-thread wakeup. The old native event timeout/CloseHandle/CreateEvent tests were removed because those native resources no longer exist.
- Source commits: `1a85ebe901fee8dd8b9b3ea7429b8a230cfe2d57`, `8fb307c09f49a420b652d07bfc0c4333175780b0`. Test commit: `b6407156779ad19b40993f561cbf5b7f2c54a030`.
- **Not executed:** the 14 tests have not been run in a complete checkout or CPython 3.12; no Windows native SCM callback/ABI test has occurred. No Actions run was triggered. Current workflow still excludes `qqbot_host/**` from compileall and does not include `tests/test_windows_service.py` in its filters or test steps.
- Remaining native gates are SCM callback ABI/structure layout, status reporting behavior, real start/stop/restart, dedicated virtual service identity, service SID/ACL and DPAPI profile/key recovery. The process-local event simplification does not make the Host production-ready.

## SCM stop-signal failure caveat — 2026-11-29

- Added `test_stop_signal_failure_returns_control_error_and_fails_closed` (test commit `e5dac37c512e47380d877bea411aa43d9dbc4456`). It verifies a SetEvent-like failure is returned to SCM as ERROR_GEN_FAILURE and that a service body which independently returns is not reported as a clean stop.
- **Important limitation:** this test does not prove that a body blocked indefinitely in `StopSignal.wait(None)` can be woken after SetEvent itself fails. In that failure mode, the service may remain stuck in RUNNING because the stop notification did not arrive. This is not solved by the current shell. Before production Host composition, either replace the in-process native event with a Python threading.Event-backed signal or design and test an explicit bounded fallback/termination strategy. Do not claim robust stop handling until this is resolved and native Windows behavior is tested.

## Windows SCM lifecycle failure-path follow-up — 2026-11-29 (second pass)

- Static review identified two confirmed implementation risks. First, `publish()` mutated the shared in-memory SERVICE_STATUS before SetServiceStatus succeeded, allowing INTERROGATE to re-publish a state SCM had rejected. It now builds a candidate structure and commits the in-memory snapshot/state only after the API accepts it. Second, dispatcher failure could be masked by a simultaneous stop-event CloseHandle failure; the dispatcher error is now preserved as the primary exception with cleanup failure chained. A follow-up guard also prevents final cleanup from masking a service-body/callback failure.
- The in-memory interrogation snapshot now begins at SERVICE_START_PENDING, matching SCM's state before ServiceMain's first status report.
- Added fake-API regression cases for CreateEvent failure, handler registration failure, SetServiceStatus RUNNING failure and last-confirmed-state preservation, STOP_PENDING publication failure, repeated STOP idempotence, dispatcher failure plus CloseHandle failure, service-body failure plus CloseHandle failure, and retry after a native CloseHandle failure. Existing unexpected-exit and timeout boundary cases remain.
- Source commits: `31bcec1d21cd8163023c6d51f6a7b8fc8944df3e`, `ebceda2b276611ecc8af3796fefe7689ecc54e90`, `87e26c0d62935c46b7668d0f4cec94ccf6cb3f22`. Test commits: `6f73550388ab44ba59228c0c1667668b29a357c6`, `b02e23eb228a3f1431b45470fdb76fc99dda4496`, `e072859bf951e14fb08da1d2585996495fafd152`, `b85cd7bf8f7a205f03ac358e93de78cdc60e81b8`, `e541c054ada32b3b63c4a5871b6f3bf9a06a213e`.
- **Not executed:** these committed tests have not run in a full repository checkout or under CPython 3.12; no native Windows SCM/ABI execution has occurred. No Actions dispatch/rerun was made. The workflow still does not compile or execute `qqbot_host/**` or `tests/test_windows_service.py`, and its path filters do not include them. Existing Run #828 is only an earlier baseline and does not cover this work.
- The current failure mapping intentionally reports service-specific failure if any callback/body/cleanup failure was recorded, even if a later cleanup attempt succeeds. A STOP_PENDING SetServiceStatus failure now causes the stop handler to return ERROR_GEN_FAILURE and the eventual STOPPED status to report failure.
- Remaining native concerns: test the ctypes callback ABI and SERVICE_STATUS layout on Windows 11; verify SCM behavior when event signalling fails; validate bounded shutdown/checkpoint progress and service account/ACL/DPAPI behavior. No production Host composition, CSD, keys, Worker, Named Pipe, or remote Reviewer integration exists.

# Project Progress Ledger

> Repository: `Ar1mead/QQBOT`  
> Last updated: 2026-12-02 (UTC+08:00)  
> Active development branch: `feature/csd-cognitive-memory-slice`  
> Latest code/test checkpoint: `c0020c54d3a57b3c332be67d51dec1047e90d217` (SCM callback serialization hardening + 16 focused tests; tests not yet executed; source commits `833d1727720ff9219cf284231afa380f667cd48e`, `989cf3eed7b4811eda78b84fd9df579afac94655`)  
> Latest verified full CI baseline: Run #828 / `3b30c13f63673764c627a56741ddbe41fa0b2042` (Ubuntu and Windows full matrix passed, 663 tests discovered per OS). This predates the SCM Host shell; it does not verify current HEAD `90efa8e71e33c5807060450cdd9e52163c49fd04`.  
> Live branch / PR #1 head: always fetch the current GitHub ref; this ledger records code checkpoints, not a substitute for live ref verification.  
> Default branch: `main`  
> PR #1 policy: Draft / Open / Unmerged — never merge.

## Windows SCM lifecycle failure-path follow-up — 2026-11-29

- Live branch was confirmed equal to the previous checkpoint `5b0dd3f9fe6b3a5949830f80a102f0b382de5519` before this change. The SCM source and focused test were then updated in two sequential commits: `4ec65483e44d846d536c31b2718b18b37f3104ef` and `01bd1d80e872959cc1f9bf6adc74b083e8a7a1a1`. At the time of this entry, the feature branch is exactly two commits ahead of that checkpoint.
- Static review found a real lifecycle-contract defect: after calling `mark_running()`, a service body could return without receiving STOP/SHUTDOWN and the wrapper would publish a clean SERVICE_STOPPED state. The wrapper now treats this as an unexpected service failure; a regression test asserts the service-specific failure status and stop-event cleanup.
- The stop-wait timeout parser now rejects NaN/infinity and saturates very large finite values before conversion to the Win32 DWORD timeout.
- Follow-up review caught an edge case in that validation: extremely large Python integers must be clamped before any float conversion. The code now applies finiteness checks only to float inputs and clamps large integer/float values safely. Added two focused timeout tests (huge integer clamp; NaN/±infinity rejection). Follow-up commits: source `4e00dcf985fe1cd12ca2ffc4b3d92662d30c2df6`, tests `cead268b23175d56d5531b850239fbd1e185d5ef`.
- The committed test file has **not** been executed from a complete checkout under CPython 3.12, and no native Windows SCM callback/ABI test has occurred. These changes are not test-passed or CI-verified.
- The existing workflow path filters do not include `qqbot_host/**`, `tests/test_windows_service.py`, or root `pyproject.toml`; the workflow also does not compile/run this new test. No workflow change or Actions dispatch/rerun was made. The latest verified baseline remains Run #828 on `3b30c13f63673764c627a56741ddbe41fa0b2042` (Ubuntu and Windows, 663 discovered tests each); that result does not cover the SCM shell or this follow-up.
- GitHub compare confirms the feature branch is now two commits ahead of the prior SCM checkpoint and has not moved behind it. The PR issue remains Open. The connected issue endpoint does not expose the PR's Draft flag, base ref or merged field; preserve the explicit policy that PR #1 must remain Draft / Open / Unmerged with base `main`.
- Next: add the Host source/test paths to the workflow only after the Billing/runner gate is rechecked; run the committed tests under CPython 3.12; then perform native Windows 11 SCM start/stop/restart and service-identity/ACL/DPAPI checks. Do not connect CSD, Worker, keys, Named Pipe or remote Reviewer until their separate Host trust-boundary gates pass.

## Runtime review follow-up — 2026-11-27

- **External execution evidence:** the owner reports that WorkBuddy's DeepSeek v4 Pro reviewed the repository after it was cloned and actually run on the owner's computer, and identified three issues. The exact console output/traceback and command have not yet been supplied to this audit, so this is owner-reported local execution evidence, not an independently reproduced run.
- **Issue 1 — fixed:** `adapters/worker_backends/windows_acl.py` contained two checks for the literal characters `\\x00` rather than an actual NUL character. Both now use the actual NUL escape. Commit: `6ecdef3530059a12fb5445db45079dd1b741b899`.
- **Issue 2 — fixed:** `tests/test_csd_openai_compatible_semantic_review.py::test_rejects_oversized_input_and_response` put 25,000 characters in an unrelated proposal field that the provider intentionally does not serialize. The test now puts oversized content in `inference_claim.reasoning_summary`, which is included in the bounded request JSON. Provider behavior was deliberately left unchanged. Commit: `5dbadb20f823b0662e02996b83428a475cf7e8e8`.
- **Issue 3 — open investigation:** the reported `sqlite3.OperationalError: attempt to write a readonly database` concerns `test_multiple_connections_serialize_concurrent_writers`. Static inspection confirms that the fixture pre-creates the database in WAL mode, closes its original connection, and then opens eight independent connections concurrently; each constructor still executes `PRAGMA journal_mode=WAL`, sets synchronous mode, and checks schema version before the 20 writes. This is a candidate initialization/sidecar contention point, but the error alone does not distinguish SQLite locking from Windows file/ACL/readonly-attribute or WAL/`-shm`/`-wal` access problems. **No speculative database code change has been made.** Obtain the exact traceback, failing line, SQLite error code/name, and database/temp path before changing durability or initialization semantics.
- **Verification:** this audit did not execute the test suite on the owner's Windows machine. The two code/test commits may trigger the repository workflow automatically; do not manually rerun Actions while included usage is exhausted. A queued/failed-before-runner workflow is not test evidence. No test is marked passed by these changes.
- Earlier statements that the owner had not cloned or run the repository are superseded by the owner-reported WorkBuddy local execution above; no raw logs have yet been independently inspected. PR #1 remains Draft / Open / Unmerged; never merge.

## Live audit correction — 2026-11-27

- **Live branch / PR #1 head verified for this correction:** `54fd52618374b447fe197ee6ec9a82f80211d905`. Comparing `b7e170e` to this head shows 91 documentation-only commits across four Markdown files; the latest code-bearing checkpoint remains `b7e170ea525171a1d26c0f9604b863db19010887`.
- **Repository visibility:** GitHub currently reports this repository as **public**. Earlier private-repository wording is historical policy context, not the current visibility. Do not change repository visibility or enable paid Actions usage without an explicit decision.
- **PR #1:** Open / Draft / Unmerged. Its old description cited the historical `20ef3c5` / Run #481 / 365-test result; that result is not current verification. The latest inspected Run #814 did not allocate Ubuntu or Windows runners (`runner_id=0`, blank runner name, `steps=[]`), so no tests ran and no pass/fail result exists for the current code checkpoint.
- **Current implementation truth:** the QQ Journal reference implementation and tests exist under `integrations/surfcore-qq-journal/`; they are not integrated into SurfCore and are not a production QQ data path. See the corrected blueprint §7–§8.

## Current checkpoint — 2026-11-26 (decision/replay architecture audit; tests remain blocked)

- **Latest code checkpoint:** `b7e170ea525171a1d26c0f9604b863db19010887` (reviewer identity/version attribution guard). The current branch/PR head at this audit is `9d1a72d64d277af3e2b66b0ae9f3b210ae66f73f`, which includes documentation-only commits after the code checkpoint. Live PR #1 is Open, Draft=true, Merged=false, targeting `main`; never merge it.
- **Historical-prefix correctness:** `through_sequence` is exclusive. The resolver rejects negative, boolean and non-integer boundaries and converts the event boundary to the inclusive state-version boundary `through_sequence - 1`. If the accepted decision is not yet present in the prefix, it now reports that exact condition rather than an ambiguous missing/ambiguous lineage error.
- **Recovery-safe resolver:** historical resolution reconstructs accepted grounded memories from integrity-checked immutable decision, grounded-proposal and source-observation events. It does not depend on accepted-memory/proposal projections that may be only partially rebuilt during Recovery.
- **Atomic reference bundles:** allowlist construction and model-selected reference resolution each run in one SQLite read snapshot (or reuse the caller's transaction).
- **CSD-owned pending event family:** added `cognition.cross_episode_candidate_proposed.v1`, append/read/list API, and Recovery replay. The event is immutable and pending-shadow only. During append, CSD re-resolves every support and counter-evidence reference inside the same write transaction at the exclusive event prefix; it compares accepted lineage, claim digest, source-event IDs and state version, and recomputes independent support-event count. Persisted events contain lineage/digests but not copied claim text. No preference/self-model state is accepted or revised.
- **Sensitive-domain guard:** candidate domains are restricted by owner to a small allowlist of non-sensitive user preference domains or AI interest domains; event text and source-event lists also have canonical/bounded validation. This is only a coarse domain filter; semantic review must still inspect candidate text for sensitive inferences.
- **Regression tests added:** absent decision before historical boundary; invalid boundary types; partial-projection Recovery resolution; multi-reference single-snapshot behavior; successful pending event append/list/Recovery; idempotent duplicate append; digest and boolean-version tampering; stale candidate after a later accepted decision; sensitive or owner-mismatched domain rejection. These tests are in the workflow but **have not been executed**.
- **CSD review-record regression tests added:** six focused cases cover successful immutable audit append without state-version change, public-submit forgery denial, duplicate delivery idempotency, direct-read rejection after payload and envelope hashes are recomputed around tampering, Recovery replay without candidate acceptance, and rejection when the artifact reviewer identity/version differs from the active pipeline provider. They are wired through `tests/test_csd_cross_episode_review.py`. **They remain unexecuted.**
- **CI evidence:** the latest ten repository runs visible at this audit are #805–#814; all are push-triggered failures. Latest Run #814 (ID `44600378390`, head code commit `b7e170ea525171a1d26c0f9604b863db19010887`) has Ubuntu and Windows jobs with `runner_id=0`, empty runner names and `steps=[]`; no checkout, compile, or test command ran. Runs #809–#813 show the same pre-runner failure pattern in the previously inspected job payloads. Both Ubuntu and Windows jobs in each inspected run failed before runner allocation: `runner_id=0`, empty runner name, `steps=[]`, and 1–2 second job lifetimes. Latest job-log requests return `BlobNotFound`; no checkout, compile, or test command ran. This is not a test failure and not a pass. The workflow YAML is parsed and creates both matrix jobs, but the underlying runner-startup cause is not exposed by available evidence. No local test execution, Windows verification or real cloud API smoke test is evidenced.
- **Billing diagnosis confirmed by owner-provided Billing & Licensing figures (2026-11-20):** GitHub Free; Actions compute included usage is `$12.00 used / $12.00 included`; billable usage is `$0` because the included-use discount offsets `$12`; no payment method is on file (owner confirmed). Actions storage is `0 GB / 0.5 GB`. GitHub's current billing documentation states that when included compute usage is exhausted and no valid payment method is on file, further usage is blocked. This strongly explains the hosted-runner jobs failing before runner allocation (`runner_id=0`, no steps), though the job payload itself does not expose a billing error string. Expected included-usage reset is in 12 days according to the owner's billing page. Do not add payment details or create spend without explicit consent. Candidate zero-cost path: wait for reset; separately evaluate a self-hosted runner. Do not make the private repository public merely to obtain free hosted minutes without a security/privacy review.
- **Repository Actions settings visually verified by owner (screenshots, 2026-11-20):** “Allow all actions and reusable workflows” is selected; Actions are not disabled; “Require actions to be pinned to a full-length commit SHA” is unchecked. Fork pull-request workflows are disabled. Workflow default token permission is “Read repository contents and packages”; Actions cannot create/approve pull requests. The workflow YAML explicitly declares `permissions: contents: read`, matching the repository setting. The observed runs are push-triggered on the same feature branch, so the fork-PR toggle is irrelevant to those runs. None of these settings explains jobs failing before runner allocation; do not broaden token permissions or enable fork workflows as a speculative fix.
- **Runner cross-check:** GitHub Status showed no publicly declared incident on 2026-11-19, which does not exclude a repository/account-specific problem. Repository Actions settings were visually verified by the owner (see preceding bullet), so the older claim that these settings were unverified is superseded. The controlled Run #812 rerun and latest Run #814 both show failure before runner allocation (`runner_id=0`, empty runner name, no steps); logs are unavailable (`BlobNotFound`). Billing evidence supplied by the owner shows the GitHub Free included Actions compute limit was exhausted and no payment method is on file. GitHub billing rules make this the strongest current explanation for the allocation failure, but no job payload contains an explicit billing error string. Treat it as a high-confidence diagnosis, not a proven log-level cause.
- **Still blocked:** execute and harden the review-record event tests; decision-time evidence revalidation; CSD preference/self-model reducer and versioned revision events; accepted positive/counter-evidence review outcomes; Recovery tests for future revision events. Pending candidates and advisory reviews must not affect identity, preferences, goals or Life Engine ranking.
- **ai-companion-pi design:** preserved in `docs/design/autonomous-life-and-self-development.md`; Private Home, non-forced wakeups, self-selected activities/no-op, long-term projects, governed proactive messaging, graded permissions and outcome learning remain design goals, not runtime capabilities.
- **Next gate:** first re-check GitHub Billing around 2026-12-02 (the date inferred from the 12-day reset notice shown on 2026-11-20; it is not guaranteed). If included usage has reset, run `tests/test_csd_cross_episode_review.py` first and confirm real checkout/test steps; only after it passes run the full Ubuntu/Windows matrix. Until then, do not run local tests, rerun Actions, or modify code/test paths that trigger the workflow. After the focused suite and matrix pass, proceed to decision-time revalidation and then a separate CSD-owned preference/self-model revision path. Pending candidates and advisory reviews must never directly affect accepted identity or autonomous activity.
- PR #1 must remain Draft / Open / Unmerged. Never merge.

---

This is the durable hand-off record for continuing work when conversation context is unavailable. Update this file whenever a meaningful work item is completed, its verification status changes, or a decision changes.

## Live repository audit — 2026-11-26

- Branch ref and PR #1 head agree at `9d1a72d64d277af3e2b66b0ae9f3b210ae66f73f`. PR #1 remains Open / Draft / Unmerged, base `main`.
- Latest code-bearing commit remains `b7e170ea525171a1d26c0f9604b863db19010887`; later commits in the current head are documentation synchronization. No code or tests were changed in this audit.
- Latest ten Actions runs are #805–#814. Run #814 jobs were directly checked: both matrix jobs failed before runner allocation (`runner_id=0`, blank runner name, `steps=[]`). No test ran. The existing billing/quota diagnosis remains high-confidence rather than an explicit error reported by the job payload. The user has no payment method and has not authorized spend; do not incur charges or make the private repository public.
- The review-record test file now contains six dedicated cases, not five: the reviewer identity/version mismatch regression was added in the later `b7e170e` code change. All six remain unexecuted.
- Static review confirmed that the review pipeline produces an advisory artifact; `record_review()` binds reviewer attribution to the configured provider and proposal/review-input snapshot; CSD stores a reserved immutable review event; direct reads and Recovery invoke event-local validation. This remains an audit record only, not candidate acceptance or preference/self-model mutation.
- Documentation reconciliation found and corrected below: the design contract's earlier verification-gap paragraph still claimed the review-event tests did not exist, contradicting the current test file and handoff. No implementation or test status was upgraded.


## Live repository audit — 2026-11-26 (continued)

- Focused static review covered `cross_episode_review.py`, `cross_episode_proposals.py`, the CSD append/read/Recovery paths in `cognitive.py`, and `tests/test_csd_cross_episode_review.py`.
- Positive consistency findings: `list_cross_episode_proposals()` rebuilds proposal entries from immutable events rather than trusting a partially rebuilt projection; review snapshot reconstruction resolves accepted claims and source observations from historical event data; the review event is revalidated inside the append write transaction by the projection-event path; direct `get_event` validates the target review against the proposal/evidence prefix before its sequence; Recovery replays events in sequence and applies the same review event-local validator after its proposal and evidence predecessors. These are static findings only, not runtime verification.
- New design risk identified: one proposal/snapshot may accumulate multiple immutable reviewer opinions. A future decision must not select an implicit latest/favorable review and thereby hide an earlier uncertain or conflicting opinion. Design §3.11 now requires exact review event IDs, complete prior matching review-set accounting and a reviewed-set digest; the first implementation must fail closed on multiple non-identical opinions unless a separately versioned CSD-owned supersession/adjudication protocol is defined. Corresponding future acceptance tests were added to the design contract.
- No implementation or tests were changed or executed. This is a design-only hardening step; existing six focused review-record tests remain unexecuted.


- **Final documentation-only HEAD after this continuation:** `20b5d764342e54fb8bad34547262db50953afb9d`; live branch ref and PR #1 head were rechecked and match. PR remains Open / Draft / Unmerged. The five most recent runs are still #810–#814; no new run was created by these documentation-only commits.

## Live repository audit — 2026-11-26 (decision/replay architecture)

- Inspected `_DecisionReplayContext`, `_authoritative_state_version`, `evaluate_proposal()`, `_apply_decision()`, `_validate_decision_event_history()`, `get_event()`, `_apply_projection_event()` and `recover()`.
- Confirmed the existing decision pipeline is memory-shaped rather than a generic revision reducer. Its authoritative state_version counts accepted decision events; observations, proposals and advisory reviews do not advance it. A future accepted preference/self-model revision must be represented as an authoritative state transition and advance the shared version exactly once per atomic revision event.
- Added design §3.12 specifying the complete integration inventory for a dedicated CSD decision/revision event family: reserved-source/public-submit guard, event-local and historical validation, replay index/state-version accounting, projection reducer, Recovery allowlist/replay, consistency checks, identity/idempotency and transaction boundaries. Also specified immutable revision history and separation of user preferences from AI-owned interests.
- No source code or tests changed or ran. The existing six cross-episode review-record tests remain unexecuted; implementation gate remains closed until the focused suite and full Ubuntu/Windows matrix pass after Actions usage resets.


## Live repository audit — 2026-11-26 (Motivation and Goal lifecycle)

- Reviewed `core/csd/motivation.py`, `core/csd/goals.py`, their event/projection/replay paths, and the focused test inventories. No source or test files were changed and no tests were executed.
- Motivation has immutable per-signal version rows plus a latest projection reconciled against accepted decision events. Updates target an exact signal version, preserve prior support/counter-evidence, and stale global/target versions defer rather than rebase. Pause/resolve are new versions. Distinct voluntary encounters, not passive exposure alone, drive interest maturity.
- Critical semantic boundary: Motivation `origin_class` classifies evidence origin, not ownership. It cannot establish whether a signal is a user preference or an AI-owned interest. Future preference/self-model data needs an explicit owner/subject schema; do not infer ownership from this field.
- Goals preserve exact historical motivation signal version references. Candidate batch, activation and pause/resume are CSD decisions; accepted versions are immutable and Recovery reconstructs version history/latest projection. One accepted multi-goal batch advances shared state_version once; each separate activation/pause/resume event advances it once.
- Goal activation and pause/resume change intention state only, not execution or capability. Current lifecycle lacks explicit completed/abandoned/expired/blocked/superseded and outcome-learning semantics. These must be designed before claiming complete autonomous project lifecycle; attempted actions or elapsed time cannot imply completion.
- Added design §3.13 to record these reuse boundaries and future requirements. No implementation gate changed: six cross-episode review-record tests remain unexecuted; wait until the scheduled Actions quota check, run focused suite first, then full Ubuntu/Windows matrix before any preference/self-model reducer or Life Engine wiring.


## Historical status snapshot — superseded by the current checkpoint above (2026-11-20)

- At the start of the documentation reconciliation, PR #1 was freshly fetched as `state=open`, `draft=true`, `merged=false`; its head branch was `feature/csd-cognitive-memory-slice`, and its head SHA was `76ea71a9eb310b2641bbf4186e2b0bb0e4c6ba8f`. Subsequent commits in this reconciliation update documentation only; always fetch the live head rather than treating that code checkpoint as current.
- The previous top-level snapshot and next gate incorrectly prioritized Windows Worker/runtime-bundle infrastructure. That priority is superseded by the cognition-first decision recorded later in this ledger and in `docs/HANDOFF_CURRENT.md`.
- Current P0 code slices present on the branch:
  - `OpenAICompatibleGroundedMemoryProvider`: cloud model proposes grounded memory claims; proposal remains pending until CSD evaluation.
  - `prior_memory_context.py`: bounded, deterministic lexical retrieval of accepted CSD memories; this is not semantic/vector search.
  - `OpenAICompatibleSemanticReviewProvider`: bounded review of an inference claim against direct source claims; review is advisory, CSD retains decision authority.
  - Fake-transport integration test covers observation → grounded proposal → semantic review → explicit CSD acceptance.
- Cross-episode evidence reference resolution and CSD preference/self-model revision reducers are not implemented yet. The next code task is a strict accepted-memory claim-reference resolver; cross-episode candidates must remain pending/shadow until CSD revision and Recovery gates exist.
- Validation is **not green** for the recent P0 work. Actions Run #724 (ID `44566099273`) completed as failure in about three seconds; both Ubuntu and Windows jobs had empty step lists and no runner allocation, so no test command ran. This is a runner-startup/allocation failure, not a code-test failure and not a pass.
- The latest relevant Actions evidence inspected is Run #724. Do not claim that all recent runs or tests passed; no local test run and no live cloud API smoke test have been performed.
- The latest confirmed full CI pass recorded historically is Run #664, which predates substantial later Worker/runtime changes. It does not verify the current branch.
- No production application/runtime wiring of the cloud provider is complete. No user-local Windows verification has occurred.
- PR #1 must remain Draft / Open / Unmerged. Do not merge it.

**Current next gate:** statically review the current cloud-provider / prior-context / semantic-review interfaces and tests, then implement the cross-episode accepted-claim reference resolver with revalidation at append/decision time. Do not resume unrelated Worker/runtime expansion unless it blocks the minimum safe cognitive loop.


---

## 1. Project objective

Build a persistent AI individual, not merely a chat bot or a fixed workflow agent. The system should accumulate lived experience, form and revise memories and preferences, develop its own interests and goals, initiate activities without user prompts, and retain continuity across model/runtime/platform replacement.

The individual must be able to choose to act, wait, revise, stop, decline, or do nothing. One explicit capability is self-initiated writing: it may independently feel inclined to write a diary or other text, decide whether and when to do so, choose its subject and length, stop without saving, revisit old writing, or choose not to write. This must not become a daily quota or scheduled report.

The runtime, models, and platform adapters are replaceable infrastructure. CSD owns durable cognitive state; ASM governs external side effects. External platform content is untrusted and must never grant local machine permissions.

## 2. Current architectural direction

- **CSD** — authoritative durable cognitive state, append-only event history, accepted transitions, projections, snapshots, and recovery.
- **Cognitive services** — perception, interpretation, memory formation/retrieval/revision, self-model/personality, affect/drives, deliberation, and planning. They propose; CSD decides durable state changes.
- **Life Engine** — ongoing internal activity and deliberation. A wake-up is an opportunity to evaluate, not an instruction to perform a task.
- **ASM** — authorization and lifecycle for external side effects, attempts, dispatch, verification, retry, and recovery.
- **Runtime** — DSH is the initial runtime direction, not the identity or cognitive-state owner.
- **Adapters** — Bilibili, QQ, desktop presence, and future platforms. Begin with least-privilege, read-only perception.
- **Diary** — a distinct private-writing artifact/activity; do not conflate it with event logs or memory records.

Architecture documents are proposals unless explicitly marked as confirmed. CSD and ASM are not fully frozen specifications.

## 3. Completed work

### 3.1 Repository and architecture foundation

- [x] Established `Ar1mead/QQBOT` as the single project repository.
- [x] Created the initial project foundation branch `docs/project-foundation` and core architecture/specification/inventory documents.
- [x] Recorded that the repository is for the persistent AI individual project, not only a QQ bot.
- [x] Documented the replaceable-runtime / independent-cognitive-state principle.
- [x] Recorded autonomous journaling as a self-initiated optional activity, not a scheduled obligation.
- [x] Recorded SurfCore v0.8.8 as an integration candidate rather than the cognitive core; its fixed scheduling and diary coupling need redesign, and its default sandbox setting requires a permission review before enabling broad access.

### 3.2 CSD persistence reference spike

- [x] Created an isolated Python `sqlite3` persistence reference implementation on the feature branch `feature/csd-persistence-spike`.
- [x] Implemented append-only events/payloads, idempotent event ingestion, atomic event/projection writes, envelope digests, snapshot validation, tail replay, and safe Recovery behavior.
- [x] Added tests for duplicate events, identity conflicts, rollback, damaged snapshots/payloads, process interruption cases, concurrent writers, busy timeout, backup/restore, and tamper detection.
- [x] Recorded a historical isolated-environment result: 16 tests passed under Python 3.13.5 / SQLite 3.46.1.
- [ ] Run the reference spike on the user's Windows 11 / Python 3.12.14 environment.
- [ ] Validate Windows process termination, concurrent access, backup interruption, and actual power-loss behavior.
- [ ] Decide production SQLite journal/synchronous settings only after target-environment testing.

Reference files:
- `core/csd/store.py`
- `tests/test_csd_store.py`
- `docs/design/csd-minimal-persistence-proposal.md`
- `docs/reports/csd-persistence-spike-test-report-001.md`
- `docs/decisions/0002-csd-reference-implementation-language.md`

### 3.3 Cognitive memory slice

- [x] Added a separate `CognitiveMemoryStore` prototype with observation events, memory proposals, CSD-owned decisions, accepted-memory projection, and Recovery.
- [x] Added provider-neutral proposal submission; provider output remains pending until CSD evaluation.
- [x] Added grounded-memory v2 proposal representation with explicit quote/span and claim/evidence provenance.
- [x] Added semantic-review events and a provider-neutral review pipeline. Review opinions are attributed inputs, not authority to mutate CSD state.
- [x] Added deterministic accepted-memory retrieval filters and pagination.
- [x] Recorded known semantic limits: deterministic checks do not prove source truth or semantic entailment; no real proposal/reviewer model provider is connected.
- [x] Verify the complete cognitive-memory test suite in hosted Linux and Windows CI; [ ] verify on the user's own Windows 11 environment.

### 3.4 Life Engine and motivation proposal layer

- [x] Added provider-neutral motivational signal and goal proposal structures.
- [x] Added deliberation outcomes including an explicit `no_op`.
- [x] Added permission/prerequisite gates and ASM handoff classification; the Life Engine reference slice does not dispatch external actions.
- [x] Added evidence-grounded motivation proposal validation distinguishing user-requested actions, platform exposure/autoplay, and independently selected activities.
- [x] Added origin references, evidence non-reuse, signal versioning, and explicit contextualization rather than silently rewriting a signal.
- [x] Added tests for the Life Engine and motivation proposal validator in the repository.
- [x] Connect the Life Engine to the integrity-checked CSD snapshot reader and narrow candidate/activation proposal sink; no real deliberator/provider is connected.
- [x] Add persistent candidate/active goal state and explicit candidate→active activation; [ ] add commitment/affect state and learning/update reducers.
- [ ] Connect no real model provider yet; autonomous deliberation and goal formation remain unimplemented.


### 3.6 CSD goal activation

- [x] Reviewed `docs/design/csd-goal-activation-proposal.md` and recorded implementation constraints in Section 11.
- [x] Added schema v3→v4 migration and the rebuildable `goal_activation_proposals` projection.
- [x] Added separate activation proposal/decision event types and a CSD-authoritative candidate→active transition.
- [x] Enforced exact shared state-version and expected goal-version checks; stale proposals defer without rebasing, and non-candidate/unknown goals are rejected.
- [x] Accepted activation appends goal version n+1, preserves original goal origin and source signal-version lineage, and increments shared state_version exactly once.
- [x] Extended event-order goal reconciliation, projection consistency reporting, and deterministic Recovery to include activation history.
- [x] Added Life Engine `activate_goal` validation with expected goal version and a narrow CSD proposal sink for candidate/activation proposals. The sink does not execute activities.
- [x] Added migration, idempotency, identity-conflict, stale-version, duplicate-activation, source-signal-paused lineage, projection-tampering, Recovery, and Life Engine sink tests.
- [x] Hosted CI run #235 passed on Ubuntu and Windows: 301 total tests on each runner, including compileall. See `docs/reports/csd-goal-activation-hosted-test-report-001.md`.
- [x] Added an append-time and replay-time guard rejecting candidate/activation proposals whose `based_on.state_version` is greater than the authoritative version that existed when the proposal event was appended; two regression tests passed in hosted CI run #238 (303 tests on each platform). See `docs/reports/csd-goal-proposal-chronology-test-report-001.md`.
- [ ] Run the exact suite on the user's own Windows 11 / Python 3.12.14 environment; hosted Windows CI is not a substitute.
- [ ] Real deliberator/model provider is not connected. Goal activation is a persisted choice transition, not proof of subjective desire or autonomous motivation.
- [ ] Remaining goal lifecycle transitions and activity execution remain out of scope.


### 3.7 Remaining goal lifecycle design

- [x] Drafted `docs/design/csd-goal-lifecycle-proposal.md` to distinguish pause from blocked, define terminal states, preserve goal/source lineage, and specify version/Recovery invariants.
- [x] Selected pause/resume as the first low-risk follow-on slice in the proposal; blocked/unblocked remains dependent on trusted ASM/prerequisite evidence, while satisfied/superseded/revise require their own evidence and atomicity review.
- [x] Implemented CSD-authoritative pause/resume proposal and decision events, exact state/goal version checks, atomic goal version updates, reconciliation, Recovery, and Life Engine sink support; hosted CI run #272 passed 326 tests on Ubuntu and Windows. See `docs/reports/csd-goal-pause-resume-hosted-test-report-001.md`.
- [ ] Keep blocked, satisfied, abandoned, superseded, and revise unimplemented until their operation-specific evidence and authority contracts are reviewed.

## 4. Current work in progress — CSD motivation integration

Branch: `feature/csd-cognitive-memory-slice`

The current work connects motivation signals and goal lifecycle state to the same CSD event stream as cognitive memories. Hosted Linux and Windows CI passed the current 325-test baseline, including cross-domain proposal snapshot chronology checks in run #270.

- [x] Added `core/csd/motivation.py` with interaction provenance validation, motivation proposal validation, CSD-side deterministic decision preparation, signal lifecycle projection, retrieval, and projection consistency checks.
- [x] Added interaction events, motivation proposal events, and CSD-authoritative motivation decision events to the CSD event model.
- [x] Added a SQLite schema migration from cognitive-store schema v1 to v2 for motivation proposal/signal projections.
- [x] Added schema v2 to v3 migration for durable goal proposals, goal versions, and latest-goal projections.
- [x] Changed global `state_version` to count accepted memory and motivation state transitions, while validating the memory and motivation projections independently.
- [x] Added Recovery rebuilding for motivation proposals and signal projections from the shared event history; Recovery does not call a model/provider or execute external actions.
- [x] Added `tests/test_csd_motivation.py` with migration, provenance, idempotency, origin preservation, signal lifecycle, global version, transaction rollback, and Recovery scenarios.
- [x] Updated the workflow path filters and test step so `test_csd_motivation.py` is included for both pushes and pull requests.
- [x] Run `python -m compileall -q core tests` against the exact branch checkout (GitHub Actions, Linux and Windows runners).
- [x] Run `python -m unittest discover -s tests -v` against the exact branch checkout (325 tests passed in hosted CI run #270 after adding cross-domain future-snapshot-version regression tests).
- [x] Verify legacy v1→v3 migration and the schema v2→v3 goal-table migration.
- [x] Confirm a successful GitHub Actions run for the goal-state implementation: run #205, code/test commit `6f1ff70026c7234ae452581e1d2f01cc5416c73d`.
- [x] Review v1→v2 migration against a legacy-schema fixture and verify rollback after an injected partial-DDL failure.
- [~] Continue adversarial reconciliation of motivation, accepted-memory, candidate-goal, activated-goal, and pause/resume projections against authoritative events. Tampering and Recovery tests pass. The future-snapshot chronology gap is now closed across memory, grounded-memory, motivation, and all goal proposal families; run #270 passed 325 tests on both platforms. Broader event-schema, replay, idempotency, and migration review remains ongoing. Duplicate motivation-proposal source-validation bypass is closed; user/platform origin references are checked against observation kinds; return-visit semantics are covered by run #142; event/payload digest checks cover motivation proposals, decisions, referenced interaction evidence, and authoritative state-version reads (runs #144 and #146). Pending proposal evidence is validated before retrieval; run #148 passed. Life Engine origin derivation now uses supporting evidence only, matching CSD; pause evidence and contextual-stage restrictions also align; run #152 passed. CSD now rejects maturity requests on pause/weaken/resolve proposals. Runs #153–#155 exposed two test-fixture defects; both were corrected and run #156 passed. Life Engine/CSD origin derivation and pause/contextual-stage validation are aligned. Lifecycle tests cover create/reinforce/weaken/contextualize/pause/resolve. Broader event-schema, replay, and idempotency adversarial coverage remains. A new Life Engine snapshot-contract change now carries CSD origin_class, interest_stage, and voluntary-encounter lineage so evolved user-origin interests are not misrepresented as purely internal; regression tests passed in run #161. Runs #157–#160 exposed remaining legacy test constructors that still used raw origin strings; these have been converted to CSD origin classes. Timezone-aware voluntary-encounter timestamp validation passed in run #163. Subject identity and support/counterevidence separation passed in run #166. A follow-up adversarial check found that CSD and Life Engine compared ISO-8601 timestamp strings rather than normalized instants; equivalent instants written with different offsets could falsely count as two voluntary encounters. Both layers now normalize timestamps to UTC before maturity checks, with regression tests passed in CI run #171. The pure CSD signal mapper and real-signal mapping passed runs #178/#179; the atomic CSD signal snapshot read and Life Engine reader passed run #186; exact goal source-version lineage passed run #189; and candidate/active/terminal goal lifecycle validation passed run #192.
- [x] Run the full suite on GitHub-hosted Windows and Ubuntu runners (301 tests each; Windows Python 3.12.10 / SQLite 3.49.1 in 29.157s, Ubuntu Python 3.12.16 / SQLite 3.46.1 in 2.416s); this is not the user's own Windows 11 environment.
- [ ] Run the tests on the user's Windows environment when the repository is cloned locally.

Important implementation boundary: the current CSD motivation decision path is deterministic scaffolding. It does not yet infer authentic human-like interests, feelings, needs, or desires; it does not authenticate adapter identity; and it does not establish that the evidence source is truthful. A caller-supplied adapter string is provenance metadata, not a security credential. Do not describe this slice as autonomous motivation or a complete cognitive system.

### 3.5 CSD goal-state integration

- [x] Reviewed `docs/design/csd-goal-state-integration-proposal.md` against the actual CSD event append, state-version, projection, and Recovery paths. Implementation clarifications are recorded in Section 11; the broader proposal remains unfrozen.
- [x] Implemented the first durable CSD goal-state slice on schema v3: `life.goal_batch_proposed.v1` and CSD-reserved `life.goal_batch_decided.v1`; proposal identity/digest checks; exact historical source signal-version resolution; CSD-derived origin; atomic multi-goal candidate creation; proposal-scoped one-decision identity; shared state_version update once per accepted batch; stale deferral without rebasing; event-backed proposal/goal/version projections; deterministic Recovery; and Life Engine snapshot mapping for persisted goals.
- [x] Added `tests/test_csd_goals.py` for candidate persistence, no-op coexistence, stale deferral, missing source rejection, identity conflicts, CSD decision-path protection, user/mixed origin derivation, multi-goal atomicity, and Recovery.
- [x] Added schema v2→v3 goal projection migration and extended the v1 legacy migration test through v3.
- [x] Verified the exact implementation on GitHub-hosted Linux and Windows in Actions run #205: 281 tests passed on each platform; compileall and all individual test steps passed. Added regression checks for historical signal-version lineage after later signal revision and goal-version projection corruption/Recovery. See `docs/reports/csd-goal-state-integration-test-report-001.md`.
- [ ] Verify the project on the user's own Windows 11 / Python 3.12.14 environment when the repository is ready and cloned.
- [x] Candidate persistence and explicit candidate→active activation are implemented. [ ] Remaining lifecycle transitions, priorities, commitments, and activity execution remain out of scope.
- [x] Implemented the separate candidate→active transition from `docs/design/csd-goal-activation-proposal.md`; activation does not start an activity or grant capability and preserves original goal provenance when source signals later change. The broader proposal remains unfrozen.


## 5. Specification status and constraints

- [x] ASM-5.3 semantic working baseline was previously confirmed in conversation; preserve its distinctions and do not silently broaden retry authority.
- [ ] ASM-5.4 working interpretation U-1…U-8 has not been confirmed/frozen by the user. Treat it as provisional.
- [ ] CSD v0.1 is a working contract, not frozen.
- [ ] No comprehensive CSD/ASM test matrix has been declared complete.
- [ ] Do not turn reconstructed/non-verbatim specification text into claimed verbatim source.
- [ ] Separate normative clauses, confirmed consensus, proposed patches, engineering assumptions, and unresolved questions.

## 6. Safety, privacy, and deployment constraints

- [x] Target is local Windows 11; API inference is primary and local models are limited to lightweight supporting tasks where practical.
- [x] Avoid destructive changes to existing local installations without explicit approval.
- [x] Keep external platform content untrusted.
- [ ] Define and implement least-privilege capability boundaries and OS-level isolation before enabling file, shell, or broad network access.
- [ ] Define privacy, retention, encryption, and diary isolation. The current append-only plaintext prototype cannot claim secure erasure.
- [ ] Keep external side effects behind ASM; Recovery must never replay them.
- [ ] Bilibili understanding is incomplete until audio perception/transcription and grounded multimodal evaluation exist.

## 7. Next work queue

> Priority reset on 2026-11-18: the older CSD/Life Engine backlog below is not the active execution order. The current security-critical path is OS-level Worker isolation before any live third-party platform ingestion.

1. **Implement the Windows AppContainer Worker backend** using audited `ctypes` declarations, narrow runtime/temp ACLs plus the temp directory's Low Integrity label, an empty AppContainer capability list, explicit inherited pipe handles, and a Job Object assigned before process resume.
2. **Add adversarial Windows tests** proving file/secret/CSD denial, network denial, child-process denial, bounded memory/output, timeout process-tree termination, and valid positive-control execution. Fail closed; no ordinary subprocess fallback.
3. **Run the Windows backend tests in GitHub Actions** and inspect both matrix job logs. Hosted CI is the available development verification path; do not ask the user to clone the repository or perform repetitive local tests. Hosted CI alone does not authorize enabling live platform ingestion.
4. **Implement Linux Bubblewrap parity** with namespaces, read-only mounts, no network, bounded temp storage, no-new-privileges/seccomp where supported, and enforceable cgroup limits; fail closed if any required control is unavailable.
5. **Run full protocol/host/CSD regressions on Ubuntu and Windows.** Only after both OS backends pass their adversarial suites may a real read-only adapter be considered.
6. **Return to SurfCore integration:** separately review the disabled-by-default upstream QQ journal patch, then its narrow read-only endpoint and CSD client; Bilibili follows with structured read-only data. Do not expose SurfCore credentials to workers or modify SurfCore upstream without a separate authorization/review.
7. Keep the remaining CSD/Life Engine work (event replay audits, blocked/unblocked lifecycle, real deliberator/provider, self-initiated diary behavior, and ASM side-effect policy) queued behind the current isolation milestone; do not represent any of it as complete.

## 8. Handoff rules for future sessions

1. Read this file first, then read the linked design/decision documents relevant to the current task.
2. Check the actual GitHub branch head and working files before editing; never assume the last chat's code is still current.
3. Work on the active feature branch unless the user explicitly changes that instruction. Do not merge to `main` without review/authorization.
4. After each completed work item, update this file in the same branch with:
   - status marker;
   - files/commit affected;
   - exact verification performed;
   - remaining limitations.
5. Use these status markers consistently:
   - `[x]` completed and verified to the stated scope;
   - `[~]` implemented or written, but verification incomplete;
   - `[ ]` not started or still pending;
   - `[!]` blocked, failed, or needs a decision.
6. Never mark implementation complete merely because a file was committed. Tests, hosted CI, and Windows-local verification are separate states.
7. Do not ask the user for permission at every step. Continue autonomously; ask only when a decision, local action, credential, or risk genuinely requires the user.
8. If local action is needed, explain its purpose, impact, and whether it changes files; then give one step at a time.
9. Preserve the user's preference for concise, objective technical reporting. Clearly distinguish verified facts, assumptions, and recommendations.

## 9. Current checkpoint

At the time of this update:
- Latest implementation/test commits: `86fe9385e2497d01a396968ebd38565eab87125d` (BLOB payload type guard and malformed JSON normalization), `b02207e5b84886666c3481d748b522ec369955c6` (BLOB/deep JSON regressions), `b38452bd4529a6f06546883343e74369e61f43d2` (Recovery event-field/timestamp normalization), `292497e66619173ca3a66ce3c5227d867ac9bb05` (timestamp regression), `f8000fd3cbeddd6357f7a35eac9e50e34d0198ef` and `1bccee2da79cd8fd5b4d90746f1c1e12eee3199f` (test-fixture corrections), `3088f6610058513d6a166784d08a496beac56907` (normalize event-family projection failures during Recovery), `4e8f8d048dab661a53e12ffac6e3d4cb6146fc16` (malformed observation projection regression), `bb4a5ce825ed460b1fdcd7b5af6aff1e17b51a43` (validate prior semantic-review event schema before duplicate acknowledgement), and `dcfbc12cef7273065b07230073c83501bd68666e` (malformed prior-review duplicate regression). Documentation commits include `c44961aa2b1a0de6132c5fcef30a3713011c3e69`, `beaf0ee64682ac3c306ea7331a261d0dfdbff79e`, `8d80a44e05ba56ae9b0d0e3266d3fd3341420998`, `8753fb66c32526bbcb4a04c83b469e49386ca6dc`, `ff172d54002f6c9437b5e01bfa68e6e83885d500`, and `3910ac10c76dd0d4bfb6a4d96c28025f2c8d1149`. GitHub Actions run #336 passed 344 tests on Ubuntu and Windows; compileall passed on both.
- Branch head before this ledger refresh: `3910ac10c76dd0d4bfb6a4d96c28025f2c8d1149` (CSD README updated with duplicate semantic-review schema validation report).
- GitHub Actions run #336 passed on Ubuntu (Python 3.12.16 / SQLite 3.46.1) and Windows (Python 3.12.10 / SQLite 3.49.1).
- `python -m compileall -q core tests` passed on both runners.
- `python -m unittest discover -s tests -v` passed: 344 tests on both Linux (4.452s) and Windows (21.881s).
- Semantic-review duplicate acknowledgement now validates the prior review's event-local schema after `get_event()` verifies canonical payload and envelope integrity. This prevents a digest-consistent but schema-invalid review (for example, an unsupported outcome) from being returned as `duplicate_review`. The shape validator is independent of mutable proposal lifecycle state, preserving legitimate retries after a later terminal decision. Regression: `tests/test_csd_semantic_review.py::test_duplicate_review_rejects_prior_event_with_invalid_review_schema`. Report: `docs/reports/csd-semantic-review-duplicate-schema-validation-report-001.md`. Code commit `bb4a5ce825ed460b1fdcd7b5af6aff1e17b51a43`; test commit `dcfbc12cef7273065b07230073c83501bd68666e`; run #336 passed 344 tests on both platforms.
- Recovery now wraps expected domain/schema/projection failures raised while applying a durable event-family projection as `CognitiveIntegrityError`, while preserving already-normalized integrity failures. Regression: `tests/test_csd_semantic_review.py::test_recovery_normalizes_invalid_observation_projection` mutates a valid observation into a malformed but canonical event and recomputes both payload and envelope digests; Recovery still fails closed with the CSD integrity exception. Report: `docs/reports/csd-recovery-projection-validation-error-normalization-report-001.md`. Code commit `3088f6610058513d6a166784d08a496beac56907`; test commit `4e8f8d048dab661a53e12ffac6e3d4cb6146fc16`; run #336 passed 344 tests on both platforms.
- Recovery now rejects SQLite BLOB values stored in the event payload text column and normalizes deeply nested JSON parser/validation failures, malformed event fields, and invalid timestamps to `CognitiveIntegrityError`. Three regressions verify both `get_event()` and Recovery reject BLOB payloads and deeply nested JSON even when content references/envelope digests are recomputed, and that Recovery normalizes an invalid event timestamp. Report: `docs/reports/csd-malformed-payload-storage-recovery-report-001.md`. Implementation commits `86fe9385e2497d01a396968ebd38565eab87125d` and `b38452bd4529a6f06546883343e74369e61f43d2`; test commits `b02207e5b84886666c3481d748b522ec369955c6` and `292497e66619173ca3a66ce3c5227d867ac9bb05`; hosted CI passed in run #333 (343 tests on Ubuntu and Windows).
- `get_event()` now rejects non-canonical stored JSON payload bytes even if payload and event-envelope digests have both been recomputed, and converts canonicalization failures (including non-finite JSON numbers) into `CognitiveIntegrityError`. This closes a gap in duplicate event/review acknowledgement: a parseable but non-canonical prior event can no longer be treated as a valid duplicate. Regression: `tests/test_csd_semantic_review.py::test_duplicate_review_rejects_noncanonical_prior_payload_even_with_matching_digests`; report: `docs/reports/csd-canonical-event-payload-read-validation-test-report-001.md`. Code commits `be8eb1c` and `9f4efa3`, test commit `57e8bf0`; hosted CI passed in run #333 (343 tests on Ubuntu and Windows). This checks canonical serialization, not writer authenticity or the full event-family schema (Recovery/projection reconciliation retain those responsibilities). `get_event()` now also normalizes malformed persisted event fields and timestamps to `CognitiveIntegrityError`; regression: `tests/test_csd_semantic_review.py::test_duplicate_event_rejects_prior_event_with_invalid_timestamp_as_integrity_error`; report: `docs/reports/csd-malformed-durable-event-read-error-normalization-report-001.md`. Code commit `346ed57`; regression commits `f31f8ca` and setup correction `3193de0`; hosted CI passed in run #333 (343 tests on Ubuntu and Windows).
- Memory and motivation decision replay now validates proposal-scoped event IDs and correlation IDs against their position in the corresponding decision stream. This closes a cross-family gap: goal decision replay already enforced these bindings, but memory/motivation replay previously relied on the decision payload and envelope digest. The same checks now run in `get_event()`, so ordinary projection reads reject rebound identity metadata before Recovery is invoked. Regressions independently rebind event IDs and correlation IDs, recompute the envelope digest, and require Recovery to reject all four mutated histories. Tests: `tests/test_csd_semantic_review.py::test_recovery_rejects_memory_decision_with_rebound_wrong_correlation`, `tests/test_csd_semantic_review.py::test_recovery_rejects_memory_decision_with_rebound_wrong_event_id`, `tests/test_csd_motivation.py::test_recovery_rejects_motivation_decision_with_rebound_wrong_correlation`, and `tests/test_csd_motivation.py::test_recovery_rejects_motivation_decision_with_rebound_wrong_event_id`; report: `docs/reports/csd-authoritative-decision-event-identity-validation-report-001.md`. Commits `ca6462b`, `98ba5d2`, `20cc866`, `85785c7`, `e5f86e7`, `c88d59d`, `6c6d734`, `023934e`, `2a4bc71`; hosted CI passed in run #333 (343 tests on Ubuntu and Windows).
- Schema v5 includes durable candidate-goal, activation, and pause/resume proposal projections, goal-version history, and latest-goal state. Legacy v1→v5, v3→v5, and v4→v5 migrations are covered by tests. The fresh v0→v1 bootstrap now explicitly rolls back partial DDL on failure; failure-injection coverage passed in hosted CI run #279. Recovery now acquires its write transaction before validating and reading the event snapshot, preventing a concurrent append from being omitted during projection rebuild; run #282 passed the deterministic two-connection regression. Recovery also re-applies the common event-envelope contract and canonical-payload check to every durable event; run #287 passed a forged reserved-namespace regression. Repeated event delivery now verifies the stored event envelope before returning a duplicate acknowledgement; run #290 passed the corrupted-prior-event regression. The shared SQLite transaction context now rolls back if COMMIT itself fails and leaves the connection active; run #293 passed a deferred-foreign-key commit-failure regression. Diagnostic and Life Engine snapshots use explicit read transactions. The diagnostic snapshot regression interleaves a committed append from a second SQLite connection and verifies that the snapshot remains on its original database view. Run #296 exposed a SQLite thread-affinity failure in the test harness; the test was simplified to create, use, and close the independent writer connection on the test thread (no production-code change was needed). Run #298 passed the corrected regression and all 332 tests on Ubuntu and Windows. Semantic-review duplicate delivery now validates the prior authoritative event through `get_event` before returning `duplicate_review`; run #302 passed a corrupted-prior-review regression.
- Goal batch acceptance is atomic; accepted candidates increment shared state_version once regardless of batch size. Stale proposals defer without rebasing. Exact source signal versions are resolved at the decision event sequence.
- The Life Engine snapshot reader includes versioned goals across candidate, active, and paused states. A narrow CSD sink can persist candidate-goal, activation, and pause/resume proposals; activity options remain empty pending a trusted capability-filtered source.
- Detailed goal-state results: `docs/reports/csd-goal-state-integration-test-report-001.md`; activation results: `docs/reports/csd-goal-activation-hosted-test-report-001.md`; goal proposal chronology: `docs/reports/csd-goal-proposal-chronology-test-report-001.md`; cross-domain proposal chronology and Recovery: `docs/reports/csd-proposal-snapshot-chronology-test-report-001.md`; fresh-schema migration rollback: `docs/reports/csd-fresh-schema-migration-rollback-test-report-001.md`; Recovery event-snapshot atomicity: `docs/reports/csd-recovery-event-snapshot-atomicity-test-report-001.md`; durable event-envelope validation: `docs/reports/csd-durable-event-envelope-validation-test-report-001.md`; duplicate delivery integrity: `docs/reports/csd-duplicate-delivery-integrity-test-report-001.md`; SQLite commit-failure rollback: `docs/reports/csd-transaction-commit-failure-rollback-test-report-001.md`; transactional read snapshot: `docs/reports/csd-transactional-read-snapshot-test-report-001.md`; semantic-review duplicate integrity: `docs/reports/csd-semantic-review-duplicate-integrity-test-report-001.md`; canonical event payload read validation: `docs/reports/csd-canonical-event-payload-read-validation-test-report-001.md`; pause/resume lifecycle: `docs/reports/csd-goal-pause-resume-hosted-test-report-001.md`. Motivation integration history: `docs/reports/csd-motivation-integration-test-report-001.md`.
- The user's local machine has not cloned this repository; Windows-local verification remains pending. `scripts/verify_windows.ps1` now runs environment reporting, compileall, and full unittest discovery in one step.
- Hosted tests do not establish adapter authenticity, semantic truth, subjective desire, or autonomous cognition.

**Resume from section 4: continue adversarial review of the shared event append/replay integrity boundary, with emphasis on event identity, duplicate delivery, projection rebuild atomicity, and malformed durable history. The 2026-11-16 follow-up added BLOB-payload type rejection, deep-JSON error normalization, and Recovery event-field/timestamp error normalization; its three regression tests are included in the 343-test suite, which passed on both Ubuntu and Windows in run #333.** The future-snapshot-version chronology guard, explicit pause/resume lifecycle slice, fresh-schema migration rollback, Recovery event-snapshot atomicity, durable event-envelope validation, duplicate-delivery integrity, SQLite commit-failure rollback, transactional read snapshot isolation, and semantic-review duplicate integrity are implemented and passed hosted CI (333 tests on Ubuntu and Windows). Canonical payload validation, malformed durable-event error normalization, proposal-scoped decision identity validation, and Recovery projection-error normalization are covered by regressions; run #333 passed 343 tests on Ubuntu and Windows. The user's own Windows 11 / Python 3.12.14 verification, process-interruption, backup/recovery, and durability checks remain open. Keep blocked/unblocked, satisfied, abandoned, superseded, and revise separate until their evidence and authority contracts are reviewed. Do not connect a real deliberator or implement external activity execution until local validation and ASM/OS-isolation boundaries are addressed.**


### 2026-11-16 follow-up — same-event-ID duplicate schema validation

- Found a gap in the shared event-ID duplicate branch: it verified the stored payload hash, canonical JSON, timestamps, and envelope digest through `get_event()`, but did not re-run the event family's own schema contract before returning `status="duplicate"`. This was distinct from the previously closed semantic-review duplicate path that uses a different event ID but the same `review_id`.
- Added `_validate_duplicate_event_shape()` and invoke it against the stored event at its original sequence before acknowledging a same-event-ID retry. Covered observation, memory proposal, grounded-memory proposal, semantic review, interaction, motivation proposal, goal batch proposal, goal activation proposal, and goal pause/resume proposal.
- Added regression `tests/test_csd_semantic_review.py::test_same_event_id_duplicate_rejects_prior_event_with_invalid_review_schema`. It mutates a stored review outcome, recomputes both payload reference and envelope digest, then retries with the original event ID; the expected result is `CognitiveIntegrityError`.
- Implementation commit: `32915b190d888aee36d584dd2987b0a4d51e953d`; regression-test commit: `6ca4e4a479d560569e8855dc646767fa0b7d6cba`.
- GitHub Actions run #339 passed on Ubuntu and Windows: **345 tests** passed on each platform; compileall and all workflow test steps passed. Report: `docs/reports/csd-same-event-id-duplicate-schema-validation-report-001.md`.
- Remaining: audit internal decision-event retry validation, cross-family event ordering, and coordinated projection/event-history corruption. User-local Windows 11 / Python 3.12.14 verification remains pending; no real model provider or external action execution is connected.


### 2026-11-16 follow-up — internal decision retry compatibility and final verification

- The duplicate-schema helper now also preserves legitimate internal decision-event retries. Before a duplicate acknowledgement it checks the decision authority source, supported outcome, and proposal-scoped event ID/correlation ID; memory and motivation decision sequence identity is additionally checked by `get_event()`.
- Added `tests/test_csd_semantic_review.py::test_same_event_id_internal_decision_retry_remains_idempotent`. The first version of this test did not satisfy the grounded-proposal review gate and therefore did not create a decision event; run #341 exposed the fixture issue. The test was corrected to submit a supported review before evaluation (commit `1b37d53061b0dd397792f7b06d353338e88f46d9`).
- Decision retry implementation commit: `6492fa8e94c8e8cb487ee163b8e8d1380537aa52`. Corrected regression-test commit: `1b37d53061b0dd397792f7b06d353338e88f46d9`.
- GitHub Actions run #342 passed on Ubuntu and Windows: **346 tests** passed on each platform, including compileall and full test discovery.
- Updated report: `docs/reports/csd-same-event-id-duplicate-schema-validation-report-001.md`.
- Remaining audit: decision payload field schemas and cross-family event ordering; coordinated corruption of projections versus event history. User-local Windows 11 / Python 3.12.14 verification remains pending.


### 2026-11-16 follow-up — strict decision event payload schemas

- Extended the duplicate-event audit to internal decision events. The duplicate validator now checks the exact payload field set for memory, motivation, goal-batch, goal-activation, and goal-pause/resume decisions, in addition to authority source, outcome, event identity, and correlation identity.
- Strengthened `_apply_decision()` so Recovery rejects missing or unsupported memory-decision fields; the other decision reducers already enforce exact field sets.
- Added `tests/test_csd_semantic_review.py::test_same_event_id_duplicate_rejects_decision_with_extra_payload_field`, which tampers with an otherwise correctly hashed and enveloped decision event and verifies that a same-ID retry is rejected as an integrity failure.
- Implementation commit: `2c48338ac9ed46e868f059f8fcf8d265fe3c1fcf`; corrected regression test commit: `2c967b49ee766a52e27423ffbba02728c9f20292`.
- Run #344 exposed only an overly specific test assertion (it expected the inner validation message rather than the normalized integrity error); the assertion was corrected. GitHub Actions run #345 passed on Ubuntu and Windows: **347 tests** passed on each platform, including compileall and full discovery.
- Report: `docs/reports/csd-same-event-id-duplicate-schema-validation-report-001.md`.
- Remaining: continue auditing deeper decision semantic/context validation, cross-family event chronology, and coordinated projection/event-history corruption. User-local Windows 11 / Python 3.12.14 verification remains pending.


### 2026-11-16 follow-up — decision event read integrity

- Extended `get_event()` to validate all five decision families: memory, motivation, goal batch, goal activation, and goal pause/resume. Reads now check exact payload field sets, authority source, proposal-scoped event ID, and correlation ID. This also protects authoritative state-version reads, which consume decision events through `get_event()`.
- Added `tests/test_csd_goals.py::test_get_event_rejects_goal_decision_with_rebound_event_id_and_valid_digest`. The test changes a goal decision event ID, recomputes the envelope digest, and verifies that a normal event read rejects the forged identity.
- Implementation commit: `83b1927d2a08991f4c31e05146f0b21fad6a7a14`; final error-contract/test assertion commits: `1dfb7d28d7eed4775a2253f019010d07b5a2fd91`, `31c77293acd2d33cd71312bad252e57cf67ef638`, `53c479cc6ec8b1f70fc0b1b2290f825d2e1001e7`.
- Runs #346–#349 exposed assertion-message mismatches after decision integrity checks moved earlier into `get_event()`; the tests were updated to the new earlier failure point. Run #350 passed on Ubuntu and Windows: **348 tests** passed on each platform, including compileall and full test discovery.
- Report: `docs/reports/csd-same-event-id-duplicate-schema-validation-report-001.md`.
- Remaining: continue deeper decision semantic/context checks, cross-family event ordering, and coordinated projection/event-history corruption. User-local Windows 11 / Python 3.12.14 verification remains pending.


### 2026-11-16 follow-up — event-family schema validation on direct reads

- Audit found that `get_event()` verified payload/envelope integrity and decision-event identity, but did not consistently rerun the event-family schema validator for ordinary observations, proposals, semantic reviews, interactions, motivation proposals, and goal proposals.
- `get_event()` now invokes the shared event-local validator used by duplicate delivery and Recovery. Applicable references are validated against earlier event sequence numbers; later lifecycle state does not invalidate historical events.
- Added `tests/test_csd_semantic_review.py::test_get_event_rejects_schema_invalid_observation_with_valid_digests`, which changes a valid observation's schema field and recomputes both payload and envelope digests before requiring direct read to fail with `CognitiveIntegrityError`.
- Implementation commits: `68956b4092742fb8aa9c2c31e37204c01134b63c`, `aa5c13fca447bf7cd64669c8df98890fe9932122`, and `c61677c04980cdafb0d51b34efd60588f3fa825d`; regression test commits: `12c059db63443bb9a848fcd0df4f1c70555cf187` and `f7698e1e0726375211a1dcd73fe99f96007a6edf`.
- Hosted CI is pending. User-local Windows 11 / Python 3.12.14 verification remains pending.
- Integrity boundary: hashes are not authenticated signatures. Rewriting an entire history into a different internally valid history and recomputing all dependent hashes cannot be detected without an independently protected checkpoint or signing key. Do not claim protection against that threat without a separate anchor design.

- Follow-up chronology audit found that event-local schema checks alone did not re-evaluate proposal `based_on.state_version` at the proposal's original position in history. The shared read validator now checks the claimed version against authoritative decisions through sequence-1; later events cannot retroactively change that historical value.
- Added `tests/test_csd_semantic_review.py::test_get_event_rejects_proposal_claiming_future_state_with_valid_digests`, which changes a proposal snapshot to a future state version and recomputes payload/envelope digests before requiring rejection.
- Chronology implementation commit: `dbfa9af2a703283249c440efa4efc6a84e322c77`; regression commit: `559494e1433257bb6501f84db26a9299ea966c5b`.
- CI remains unverified for these latest commits. Run #350 passed before this follow-up; do not extend that result to the new tests.

- Current branch comparison against `e7f47d52c3eeaa015e01cb461bb342d700f61807`: 18 commits ahead, 0 behind; no merge to `main` has been performed.
- The GitHub connector reports no workflow run or commit status for the latest follow-up commits. Run #350 remains the last verified cross-platform baseline (348 tests per OS), not verification of these additions.
- Next audit target: direct-read semantic validation of decision events, especially whether `evaluated_state_version` and `proposal_event_id` are validated against the exact earlier event history, not only field shape and proposal-scoped event identity. Design this without recursive state-version reads or trusting mutable projections.
**Resume:** verify the new direct-read regression and full cross-platform CI. Then continue cross-family chronology and projection/event-history coordinated-corruption review, keeping the distinction between detectable inconsistency and fully coherent unauthenticated history rewrite explicit.


### 2026-11-16 follow-up — decision provenance on direct reads

- Added two regression tests that rewrite a memory decision's `evaluated_state_version` or `proposal_event_id`, then recompute the payload reference and event digest. Direct `get_event()` reads must reject both histories.
- `get_event()` now validates decision provenance against earlier authoritative events: the evaluated version must equal the state version immediately before the decision; the referenced proposal must be the unique earlier proposal event for that proposal ID and must belong to the matching proposal family.
- Decision history validation reads the referenced proposal from the event log, not mutable proposal projections.
- Avoided recursive state-version validation by adding a private internal read mode used only by `_authoritative_state_version()`: it still validates decision envelope, exact schema, authority and identity, but skips the outer contextual decision check while counting prior decisions.
- Historical proposal matching uses SQLite JSON functions against stored event payloads; malformed JSON is guarded by a `CASE` expression. Runtime compatibility and full test behavior still require CI verification.
- Regression tests: `test_get_event_rejects_decision_with_rewritten_evaluated_state_version` and `test_get_event_rejects_decision_referencing_another_proposal_event`.
- Implementation commits: `44b295b170ca32b5f7f4b9b4e1055bf6c6280645` and `cc3a2ae8035aac68b61ad02fbc6e4804a2ebee4e`; test commits: `6a52756d9e1186f1950a71c504dbec0af487a971` and `6ca959bdab7d36a77c1bdcc996befa8ddbf96c8e`.
- CI and local Windows verification: pending. The last verified hosted baseline remains Run #350 (348 tests per OS), which predates these changes.
- Next: verify the new regressions and full suite, then audit remaining decision families, evidence/review reference chronology, and cross-projection/event-history corruption.


### 2026-11-16 follow-up — semantic-review history validation on direct reads

- Found that direct `get_event()` reads checked semantic-review field shape but did not independently bind `proposal_event_id` to the unique earlier grounded proposal in event history.
- Added event-history validation: resolve the unique earlier grounded proposal by `proposal_id`, read and validate it from the event log, then verify proposal digest, inference claim identity/digest, and supporting-claim lineage.
- Added regression `tests/test_csd_semantic_review.py::test_get_event_rejects_semantic_review_referencing_another_proposal_event`; it rebinds a review to another real proposal event and recomputes payload/envelope digests before requiring `CognitiveIntegrityError`.
- Implementation commits: `64222e020b7dde086c0befe98e878ec4a7053acf`, `7db787634f58b142b5b1027954fd3355fa67f9c0`; test commit: `333cae330f51e8cfc7a7dd665e960c616ef9e071`; documentation commits: `d7444f4a0de9fd749d9b4a94397f3f4a5071cd39`, `d5012d6dd9cc0cbfcf927417cb3f7fb987bb509c`.
- Verification: not yet run. Latest new regression and full suite require hosted CI; user-local Windows verification remains deferred until the project is ready to clone, per user preference.
- Next: continue adversarial review of evidence-event references in grounded proposals and interaction/motivation provenance, while confirming the full hosted workflow actually runs on the branch/PR.


### 2026-11-16 follow-up — hosted verification and historical motivation-read correction

- The first hosted runs after adding decision provenance checks exposed a real historical-read defect: `_validate_motivation_proposal()` compared old proposal events against the current `motivation_signals` projection. Later signal updates therefore made earlier valid proposals fail direct reads and decision provenance validation.
- Separated event-shape/evidence validation from current-projection checks. Append-time validation retains the live-state checks; historical direct reads validate immutable payload shape and earlier interaction evidence without judging the proposal against today's signal state.
- Two older test assertions still expected obsolete error text after the shared read validator standardized errors to `invalid durable event schema`; updated those assertions.
- Hosted GitHub Actions run #385 passed on Ubuntu and Windows: compileall passed, every focused workflow step passed, and full discovery passed **353 tests on each platform**. Run #385 is the first successful full hosted verification of the recent decision-provenance and semantic-review provenance slices.
- Earlier failed runs #369, #373, #379, #381, and #383 were investigated; failures were caused by the newly introduced historical validation coupling, a misplaced optional parameter during correction, and stale error-message assertions. These were corrected before #385.
- Semantic-review direct reads now bind the review to the unique earlier grounded proposal, verify proposal and inference-claim digests, and check supporting-claim lineage. Regression: `test_get_event_rejects_semantic_review_referencing_another_proposal_event`.
- User-local Windows 11 / Python 3.12.14 testing remains intentionally deferred until the project is ready to clone, per user preference. Hosted Windows is not a substitute.
- Next: continue reviewing grounded proposal evidence references, semantic-review chronology, and motivation interaction provenance; also verify that the decision-event validation path remains bounded for long event histories.


### 2026-11-16 follow-up — grounded-memory evidence chronology and source reads

- Direct reads and Recovery now revalidate grounded-memory evidence references against the original event sequence. If a referenced event exists, it must precede the grounded proposal; a later observation cannot be retroactively used as evidence after recomputing payload and envelope digests.
- Existing observation evidence is loaded through the normal `get_event()` integrity path, so malformed observation schemas/envelopes are rejected when a grounded proposal is read.
- Missing evidence remains a valid pending-candidate condition and is reported by evaluation as `needs_more_evidence`. Structurally durable but semantically invalid candidates (wrong source event family, mismatched quote, out-of-range text locator) remain available for deterministic rejection rather than being mistaken for corrupt history.
- Regressions: `tests/test_csd_grounded_memory.py::test_get_event_rejects_grounded_proposal_referencing_later_observation` and `test_get_event_validates_existing_grounded_source_observation`. The future-reference regression recomputes both content and envelope digests.
- Implementation commit: `03e202ce0d4c5f367cc4d2b84b02aa43dc373a1a`; test commit: `b3f08b6c0704c3d8fd0bfddd2e9c95468144ffc8`.
- GitHub Actions run #393 passed on Ubuntu and Windows: compileall, all focused workflow test groups, and complete unittest discovery all passed; **355 tests per platform**.
- User-local Windows 11 / Python 3.12.14 verification remains deferred until the project is ready to clone. Hosted Windows is not a substitute.
- Next: audit legacy memory proposal `evidence_event_ids` for the same history-order guarantee, then review cross-projection reconstruction and Recovery consistency for both legacy and grounded memory paths.


### 2026-11-16 follow-up — legacy memory evidence chronology

- Extended the evidence-history guard to legacy `memory.proposed.v1` records using `evidence_event_ids`, not just grounded-memory v2 claim evidence.
- An existing evidence event must precede the proposal. Existing observation sources are loaded through `get_event()` to verify their canonical payload, envelope digest, and observation schema. Missing references remain pending; non-observation sources remain deterministic evaluation rejections.
- Added regression `tests/test_csd_semantic_review.py::test_get_event_rejects_legacy_memory_proposal_referencing_later_observation`, which rewrites a stored proposal to cite a later observation and recomputes both payload and envelope digests.
- Implementation commit: `95e43fcda22f84bbbca1100c477434dabe6a8935`; test commit: `ce26413e331e3f8910004b403a0774d5361b6ffe`.
- GitHub Actions run #400 passed on Ubuntu and Windows: compileall, every focused workflow test group, and complete unittest discovery all passed; **356 tests per platform**.
- User-local Windows 11 / Python 3.12.14 verification remains deferred until the project is ready to clone.
- Next: audit direct decision reads for consistency between decision evidence IDs and the historical proposal's evidence set; then continue projection/Recovery checks.


### 2026-11-16 follow-up — memory decision evidence provenance on direct reads

- Direct `get_event()` reads of memory decision events now bind `evidence_event_ids` to the exact evidence set in the uniquely referenced earlier proposal. Legacy proposals use their persisted evidence list; grounded-memory v2 proposals derive the ordered unique evidence list from source-assertion claims.
- Direct reads now also apply evidence availability/type/chronology rules: missing evidence is compatible only with `needs_more_evidence` or `rejected`; existing evidence must precede the decision; non-observation sources are compatible only with a rejected outcome.
- Added regression `tests/test_csd_semantic_review.py::test_get_event_rejects_memory_decision_with_rebound_evidence_ids`; it tampers with an accepted decision's evidence list and recomputes payload and envelope digests.
- Implementation commit: `ef043337c610603e6065a7bfdf48acb2944c919e`; test commit: `bdb52b9f794776efc7bee9fbba7911fd06ea2e68`.
- GitHub Actions run #405 passed on Ubuntu and Windows: compileall, each focused test group, and full unittest discovery passed; **356 tests per platform**.
- User-local Windows 11 / Python 3.12.14 validation remains deferred until the project is ready to clone.
- Next: audit semantic-review references recorded on memory decision events against the review history visible before the decision, then check the remaining event-family evidence links.


### 2026-11-16 follow-up — decision and semantic-review history binding

- Direct memory-decision reads using grounded review policy v0.2 now recompute the semantic-review summary from immutable review events strictly before the decision's sequence. `semantic_review_event_ids`, `semantic_review_status`, policy ID/version, and `semantic_review_applied` must agree with this history.
- Direct validation also rechecks allowed review-status/outcome combinations and prevents accepting inference claims without supported review evidence. Reviews appended after a decision cannot be used retroactively.
- The review summary reads each review through the direct event validator, which independently binds it to the unique earlier grounded proposal, proposal digest, inference claim digest, and declared supporting-source lineage.
- Added regression `tests/test_csd_semantic_review.py::test_get_event_rejects_memory_decision_with_rebound_semantic_review_ids`; it removes the review reference from an accepted decision and recomputes payload/envelope digests.
- Implementation commit: `312a204a7cf0bd04719cac58e15ccbd83d77aa9a`; test commit: `b3b450cc01df62a3df6f3bcd8acfbf7720df5043`.
- GitHub Actions run #411 passed on Ubuntu and Windows: compileall, every focused suite, and full unittest discovery passed; **357 tests per platform**.
- User-local Windows 11 / Python 3.12.14 verification remains deferred until project handoff.
- Next: review remaining motivation/goal decision evidence fields and cross-projection Recovery consistency; keep all new direct-read checks sequence-bounded.


### 2026-11-16 follow-up — motivation decision evidence provenance

- Direct reads of `motivation.decided.v1` now require `evidence_event_ids` to exactly match the historical proposal's ordered `supporting_event_ids + counter_evidence_event_ids`.
- The proposal is read through the common historical event validator; referenced interaction events are checked for prior sequence, event family, schema, subject consistency, and origin constraints.
- Added regression `tests/test_csd_motivation.py::test_get_event_rejects_motivation_decision_with_rebound_evidence_ids`, which tampers with an accepted decision's evidence list and recomputes both payload and envelope digests.
- Implementation commit: `f4617e1757cfc43cfe5082fca3b916f30cbc2f5d`; test commit: `1197c1b0ae3cdbfbd560e1e8016b7fb6f1261a68`.
- GitHub Actions run #419 passed on Ubuntu and Windows: compileall, all focused test groups, and complete unittest discovery passed; **359 tests per platform**.
- User-local Windows 11 / Python 3.12.14 testing remains deferred until the project is ready to clone.
- Next: inspect goal proposal/decision history for equivalent direct-read gaps, then review coordinated projection corruption and Recovery determinism. Keep every historical check bounded by the event's original sequence.


### 2026-11-16 follow-up — goal decision history replay on direct reads

- Direct reads of goal batch, candidate activation, and pause/resume decisions now invoke the goal subsystem's sequence-ordered replay and projection reconciliation. Each decision is checked against the unique earlier proposal and the goal state/version available before the decision's original sequence.
- The replay internally reads event rows with only the recursive decision-context callback suppressed; envelope, canonical payload, event-family shape, proposal chronology, and the full deterministic goal replay remain active.
- Added three adversarial regressions: `test_get_event_rejects_goal_batch_decision_with_rewritten_transition`, `test_get_event_rejects_activation_decision_with_rewritten_goal_version`, and `test_get_event_rejects_pause_resume_decision_with_rewritten_operation`. All recompute payload and envelope digests after tampering.
- Implementation commits: `7d8220d97c390b66ec2b0a446a882301172c237d`, `e7a012e6c423caa7fc4d6db27ad35bfbe5be2d0d`; test commit: `197e7c9cd1303549268a6f45ae652f5a336417cf`.
- GitHub Actions run #428 passed on Ubuntu and Windows: compileall, every focused suite, and full unittest discovery passed; **362 tests per platform**.
- User-local Windows 11 / Python 3.12.14 testing remains deferred until the project is ready to clone.
- Next: inspect event-log replay cost and SQLite query behavior as history grows, then continue coordinated projection tampering and crash/recovery tests.


### 2026-11-16 follow-up — historical replay cost audit

- Reviewed the current historical state-version and projection-reconciliation paths in `core/csd/cognitive.py`, `core/csd/goals.py`, and `core/csd/motivation.py`.
- Found a scaling risk: history-wide validation repeatedly calls `_authoritative_state_version()`, which scans and integrity-reads accepted decision prefixes. Goal replay repeats this for each proposal/decision; memory and motivation projection reconciliation also invoke decision-context checks through ordinary `get_event()` reads. The repeated prefix work can grow quadratically with the number of decision events.
- This is a code-structure finding, not a measured performance failure. The existing suite has no large-history benchmark establishing a practical slowdown threshold.
- No runtime code changed in this audit. The full hosted GitHub Actions run #431 passed on Ubuntu and Windows; complete unittest discovery reported 362 tests passed on each platform, and compileall/focused steps passed.
- Report: `docs/reports/csd-historical-replay-cost-audit-report-001.md`.
- Next: design and implement a per-operation, sequence-ordered historical replay context that computes verified accepted-decision prefix versions once per stable SQLite snapshot. Preserve event-history authority, all five decision families, payload/envelope validation, and deterministic Recovery. Add mixed-family chronology and query-count/scaling regressions before considering any index changes.
- User-local Windows 11 / Python 3.12.14 verification remains deferred until project handoff.


### 2026-11-16 follow-up — event-history query index

- Added schema v6 with transactional migration from v5, creating composite index `idx_events_event_type_sequence` on `events(event_type, sequence)`.
- Added migration success and rollback tests, updated older v3/v4 migration fixtures to accurately remove the later-schema index, and added an `EXPLAIN QUERY PLAN` regression confirming the shared event-family/prefix query uses the index.
- Hosted GitHub Actions run #438 passed on Ubuntu and Windows. Full unittest discovery reported **364 tests per platform**; all focused steps and compileall passed. This is hosted CI, not the user's local Windows test.
- Updated `core/csd/README.md` and the historical replay cost audit report. The index improves each event-family/prefix lookup but does not solve repeated prefix aggregation; no long-history performance claim is made.
- Next: implement a per-operation, sequence-ordered historical replay context to calculate verified accepted-decision prefix versions once per stable SQLite snapshot. Preserve all five decision families and the existing direct-read/Recovery integrity checks.


- Final branch-head verification after test-name/documentation cleanup: commit `8f52c3e43f133b62b210e36fac4cc9951097aea0`; PR-triggered GitHub Actions run #444 passed on Ubuntu and Windows, with **364 tests per platform**. Run #444 is the latest verified PR workflow for this branch head.


### 2026-11-16 follow-up — runtime and platform adapter boundaries

- Added `docs/architecture/platform-and-runtime-adapter-contract.md` and indexed it from the repository README.
- Chosen direction: define stable adapter contracts now, but defer real platform connections until the corresponding core permissions and event contracts are ready. This avoids coupling CSD/identity to any one runtime, plugin, account, or SDK.
- Explicitly separated the DSH runtime adapter, SurfCore capability wrappers, model-provider adapters, and environment adapters (Bilibili, QQ, web, desktop). They are related but not interchangeable.
- The first platform stage remains **read-only Bilibili perception**. QQ starts with receive-only message ingestion; sending messages and Bilibili interactions are later, individually ASM-governed actions. Web starts read-only; desktop starts with selected observation before any local actions.
- Previously discussed `dsh-bili-watch`, `dsh-bili-whale`, MXC, and `feltstate` are recorded as research candidates only, not approved dependencies or verified security boundaries. Their source, maintenance, licence, permissions, and compatibility must be checked when their stage begins.
- The adapter document is an architecture proposal, not a frozen API or an installation instruction. No local application, platform account, credentials, or permissions were changed.
- Current CSD status remains unchanged: schema v6/index optimization is hosted-tested; repeated decision-prefix scanning remains unresolved and is the next runtime engineering task. PR #1 remains open, draft, and unmerged. The latest PR run #445 succeeded on Ubuntu and Windows; it validates the existing 364-test code state, not the new documentation's runtime behavior.
- Next: implement operation-scoped, sequence-ordered decision replay context without weakening payload/envelope validation or changing Recovery's no-external-replay rule; then add mixed-family chronology and query-count regressions. After that, add fake adapter contract tests before selecting a real Bilibili connector.


### 2026-11-16 follow-up — transaction-scoped historical replay

- Replaced repeated accepted-decision prefix scans with an immutable `_DecisionReplayContext` scoped to one SQLite transaction. It selects the five durable decision families in sequence order, verifies each event through the existing payload/envelope/local-schema read path, and stores accepted decision sequence numbers for binary-search prefix lookups.
- Memory, motivation, goal, direct-event, and Recovery validation share the context while they remain in the same read/write transaction. Standalone projection reads establish a read transaction; Recovery retains its existing writer transaction. The context is cleared on transaction exit and invalidated after every append. It is never reused across snapshots.
- Historical integrity checks were not removed. The inner scan suppresses only recursive decision-context validation; payload hashes, canonical serialization, envelope digests, local event schema, and source/identity checks remain active. Goal/motivation semantic replay and projection reconciliation remain in place.
- Added `test_mixed_decision_history_uses_one_verified_prefix_scan_per_read_transaction`. It creates accepted memory, motivation, goal-batch, activation, and pause/resume decisions, verifies the shared state version, counts one decision-family prefix selection for combined read projection validation and one for Recovery, and verifies that the context is cleared after both operations.
- Implementation commits: `3941c5f4712c148a6eaaec66ff2ddc17d9614896` (context builder and transaction cache), `d4c20fc8fe809ff31c574743a8a6d59deabd4b25` (motivation read snapshot), `8d44f4c3ab62a6242742d70fdf0086824f30e480` (goal read snapshot), `388d34d102a6d5c363f9131387e3204e64f5d432` (mixed-family regression), `e0d1a374784e6e9aaf66b956a1b96718001cb4fb` (Recovery query-count and cache-scope assertions).
- PR workflow run #458 passed on Ubuntu and Windows: **365 tests per platform**. `python -m compileall -q core tests`, focused suites, and full unittest discovery passed. This is hosted CI; owner-local Windows 11 / Python 3.12.14 verification remains deferred.
- Report: `docs/reports/csd-historical-replay-cost-audit-report-001.md`.
- The one-query-per-operation regression does not replace a long-history timing benchmark or prove all CSD replay paths are now linear. Further profiling must check other event validators and projection builders before making broader scaling claims.

### Platform integration plan established

- Added `docs/architecture/platform-and-runtime-adapter-contract.md` and linked it from the root README.
- The selected approach is to define contracts now and defer real platform integration until the relevant core permissions and event schemas are ready.
- DSH runtime integration, SurfCore capability wrappers, model-provider adapters, and environment adapters are explicitly separate layers.
- First external integration remains read-only Bilibili perception. QQ begins receive-only; sends and account mutations are later ASM-governed actions. Web begins read-only; desktop begins with selected observation before narrowly scoped local actions.
- Previously discussed Bilibili tools and desktop/security candidates are research candidates only. No plugin was newly installed, no local application/account was modified, and no credentials or permissions were changed.
- Next: inspect whether remaining replay and cross-projection paths still perform repeated scans; strengthen long-history and Recovery/concurrency tests; then build contract/fake-adapter tests before choosing and pinning a real Bilibili connector. Do not expand to real platform actions yet.


### 2026-11-16 second-round CSD optimization — decision ordinals and accepted-prefix indexes

- Extended the transaction-scoped `_DecisionReplayContext` beyond shared state-version prefixes. It now indexes all durable decision sequence numbers by event family and accepted decision sequences by family.
- Memory and motivation decision IDs are allocated from the verified per-family sequence index. Motivation accepted-transition counts now use the accepted-sequence index rather than re-counting decision prefixes.
- Expanded `test_mixed_decision_history_uses_one_verified_prefix_scan_per_read_transaction`: it now creates and accepts a second memory proposal and a second motivation proposal, verifies both family ordinals advance to `:2`, and exercises a second goal-batch decision. The second motivation proposal is created and evaluated by `add_internal_signal("replay-context-two")` before its projection is queried.
- The regression asserts no decision-family `SELECT COUNT(*)` prefix query during decision creation, combined projection reads, or Recovery; exactly one shared five-family prefix selection during the combined read operation and one during Recovery; transaction-context cleanup; and state version 8 after replay.
- Latest branch head checked through GitHub: `20ef3c5f021c2ff1d6010d993a18be024947ef5c`. PR workflow run #481 completed successfully on Ubuntu and Windows; full unittest discovery reported **365 tests passed on each platform**, and all compile/focused test steps passed.
- Run #480 (push-triggered) was not independently exposed by the available GitHub workflow-run lookup, so it is not recorded as verified here. Run #479 is an older intermediate result and is not used as evidence for the latest head.
- This is hosted CI only. User-local Windows 11 / Python 3.12.14 testing remains deferred until the project is ready to clone.
- Remaining limits: query-count regression is not a long-history wall-clock benchmark and does not prove every CSD projection or validator has linear scaling. Continue auditing cross-projection scans and Recovery behavior before declaring CSD stable.



### Additional projection-scan audit note

- Static call-path review found no additional decision-family SQL prefix COUNT path beyond the ones covered by the second-round query-count regression.
- A separate, non-prefix duplication remains: the goal projection validator calls the motivation projection validator, while some callers (including the state-snapshot path and goal proposal/decision paths) validate motivation immediately before invoking goal validation. This can repeat a full motivation projection scan inside one transaction.
- This is not a decision-history ordinal/state-version bug and does not invalidate the second-round result. Track it as a separate projection-validation deduplication candidate; preserve all independent integrity checks and add transaction-scoped regression coverage before changing call paths.


### 2026-11-16 platform source-review checkpoint

- Re-checked the official DSH upstream: current main metadata is `0.2.2-rc.3` with Node `>=24.9.0`. The exact DSH Desktop version installed locally is still unconfirmed; a previously inspected Node runtime was 24.21.0, but that alone is not a runtime compatibility test.
- Re-checked SurfCore upstream: current main is `0.8.9` at `0ce8580048d3dddb21860114edb8b115d5d79d1e`. Its README targets DSH 0.2.1-rc.2+ but says rc.3 is installable without full feature regression. The existing source assessment remains specifically pinned to SurfCore 0.8.8; do not silently generalize it to 0.8.9.
- Reviewed `Sacredbluedragon/dsh-bili-watch` main package/source: 0.4.12, MIT, Node >=22, declared DSH peer range >=0.2.0-rc.2 <0.3.0-0. Its read endpoints are promising, but its raw plugin surface also includes login/credential writes, cache cleanup, local file processing, mark-seen/output writes, and a generic URL/yt-dlp path without internal-address filtering. It is only a provisional CLI extraction-engine candidate behind a project-owned strict allowlist; do not install the raw plugin.
- Rejected `Alterssss/dsh-bili-whale` for the first stage: its README describes autonomous scheduled behavior and public/private message writes, and asks for `danger-full-access`.
- Found a CSD schema gap before real ingestion: current observation v1 is a small fixture-oriented payload and cannot preserve rich media provenance/coverage. Design backward-compatible observation v2 before connecting Bilibili.
- No plugins were installed, no account credentials were entered, and no local DSH/SurfCore settings or files were modified.
- Next: implement Stage 0 observation/capability contracts and fake-adapter tests; then define CSD observation v2 and strict Bilibili CLI wrapper tests. Keep all real network/account access disabled until those gates pass.

### Latest hosted verification refresh — 2026-11-16

- Rechecked the documented branch head `59376a2abc4ced6be3398804900956493e0398b4` through the open PR record and fetched commit metadata. PR workflow run #485 completed successfully; both `ubuntu-latest` and `windows-latest` jobs passed, including compileall, all focused test groups, and full unittest discovery. This run validates the documentation-updated branch head; the runtime/test implementation remains the code/test commit `20ef3c5f021c2ff1d6010d993a18be024947ef5c`.
- Run #480 remains unverified and is not used as evidence. Run #481 verified the code/test commit on both platforms with 365 tests each; run #485 independently confirms the later documentation-updated head.
- No user-local Windows test has been performed. The project remains un-cloned locally by the user; hosted Windows CI is not a substitute.
- PR #1 remains Draft, open, and unmerged.

### 2026-11-16 follow-up — motivation/goal projection validation deduplication

- Removed redundant standalone motivation projection checks from goal batch, activation, and pause/resume decision paths. Goal reconciliation still performs the complete motivation event/projection validation exactly once before replaying goal history.
- `get_life_signal_snapshot()` now relies on the goal validator's required motivation check rather than performing the same scan first. `get_state_snapshot()` preserves separate motivation/goal status reporting: after motivation validates successfully in the same read transaction, goal validation reuses that completed check; if motivation validation fails, goal consistency is also reported false as before.
- The reuse flag is accepted only inside an already active SQLite transaction. An out-of-transaction attempt to claim prior validation raises `RuntimeError`, preventing an unchecked standalone goal read.
- Added `test_goal_validation_reuses_motivation_projection_scan_per_transaction` covering goal decision evaluation, life snapshot, state snapshot, and rejection of out-of-transaction validation reuse.
- First regression attempt used a brittle SQLite trace-string matcher and failed on both hosted platforms in run #503; this exposed a test-instrumentation assumption, not a CSD integrity failure. The regression now counts calls to the motivation validator directly. The latest branch head at this update is `571be0ed206a5466edcba2f42bfaa088f394ed34`; no passing workflow result for this head is currently visible, so the change remains **CI pending**.
- Updated `.github/workflows/csd-cognitive-slice.yml`: added the missing `tests/test_csd_goals.py` PR path, included `adapters/**` and the two Stage 0 test files in push/PR path filters, and added dedicated adapter-contract/Bilibili-target test steps. The workflow-file change is intended to trigger a fresh hosted run.
- No user-local test has been performed. PR #1 remains Draft, open, and unmerged.

### Stage 0 adapter contract — initial code checkpoint

- Added platform-neutral dataclasses/protocols in `adapters/contracts/observation.py` for capability modes, adapter manifests, observation requests, modality coverage, untrusted evidence, and observation results.
- Added strict Bilibili target parsing in `adapters/platforms/bilibili/target.py`; the first-stage target accepts only a canonical-shaped BV identifier and rejects arbitrary URLs, short links, and local paths before extraction.
- Added focused tests in `tests/test_adapter_observation_contract.py` and `tests/test_bilibili_target.py`; the CSD workflow now includes both suites on Ubuntu and Windows.
- This is an initial contract slice, not a completed Stage 0 adapter: no real Bilibili network access, account login, DSH plugin, or external side effect is enabled. A deterministic fake adapter, adapter-to-CSD mapping, richer provenance/claim distinction, and Observation v2 event integration remain to be designed and tested.

### 2026-11-16 Stage 0 contract hardening and CI coverage

- `ObservationEvidence` now verifies that `content_digest` equals the SHA-256 digest of the UTF-8 bytes of the content field, not merely that the field has the right textual shape. Added a mismatch regression and corrected the fixture to use the real digest.
- The hosted workflow now compiles `adapters`, `core`, and `tests`; it runs the observation-contract and Bilibili target allowlist suites on both operating systems. The PR path filter now includes `tests/test_csd_goals.py`, which had been omitted, as well as the Stage 0 adapter files/tests.
- Latest code/test head before this documentation entry: `5ae72133d46833a6d6b161c5c001d9fa913d81fa`. The available PR-workflow lookup has not returned a run for the new head. Do not claim the new regression or Stage 0 suites have passed hosted CI yet. The earlier run #503 failed on the first, SQL-trace-based regression implementation; that test was replaced with a direct validator-call counter.
- PR #1 remains Draft, open, and unmerged. No user-local tests, real Bilibili network access, account login, or plugin installation occurred.

### Deterministic adapter fake and digest verification

- Added reusable in-memory `FakeObservationAdapter` under `adapters/testing/`; it records requests and returns a configured immutable observation result without network, filesystem, account, or external side effects.
- Adapter contract tests now exercise the fake adapter and verify repeated calls return the configured result while preserving untrusted evidence.
- Observation content digests are checked against SHA-256 of UTF-8 bytes of the content field; a correctly shaped but incorrect digest is rejected.
- Latest code/test head at this checkpoint: `d3d4dfc772859e1604607e8b9f9c83bbe2fd5797`. The available PR-workflow lookup still shows no run for the new head; the CSD and Stage 0 changes remain unverified by a fresh hosted run.

### Additional life-snapshot replay deduplication

- A deeper call-path check found that `get_life_signal_snapshot()` validated goal history, then called `get_goals()`, which validated the same goal history a second time. It now reads the goal projection rows directly inside the same already-validated read transaction.
- The projection-deduplication regression now counts both motivation-validator and goal-validator invocations. Goal batch evaluation, life snapshot, and state snapshot must each perform exactly one goal replay and one motivation validation. The out-of-transaction reuse guard remains covered.
- Code/test head for this change: `3efa72823f82eb0db79dcff34445484c3271aa0b`. No fresh passing hosted workflow result is visible through the available PR-run lookup; run #503 remains a failure for the earlier trace-based test and is not evidence for this revision.

### 2026-11-16 — CSD Observation v2 and adapter-to-CSD mapping

- Added `experience.observation_recorded.v2` while retaining the original v1 event and payload unchanged. Direct event reads, proposal evidence chronology, grounded-memory text evaluation, and Recovery now recognize both versions.
- V2 records adapter ID/version, platform, optional opaque account reference, external object reference, content origin (`source_provided` or `adapter_extracted`), modality, source/artifact references, source-observed and local-received timestamps, extraction method, exact UTF-8 content SHA-256, and explicit completeness/time-range/missing-range coverage.
- Both source-provided and adapter-extracted material remain untrusted. The origin field describes provenance only; it does not assert that a platform claim, caption, ASR transcript, or OCR result is true.
- Added `adapters/csd_mapping.py` to convert validated adapter evidence into deterministic CSD v2 events. The event identity is stable per adapter/observation ID; receipt time is used for the event envelope while source time remains separate in the payload.
- Grounded-memory proposal generation can now consume v2 text observations. Exact quoted spans remain mandatory; non-text observations are not passed into the text-grounded provider path.
- Added CSD v2 integration tests for mapping, stable identity, identical-delivery idempotency, conflicting-identity rejection, tamper rejection, trust flag enforcement, coverage consistency, v1/v2 Recovery, and grounded-memory use of v2 text evidence. Adapter tests also cover content-origin, extraction-method consistency, v2 manifest declaration, and rejection of unordered/overlapping missing coverage ranges.
- The CSD workflow now includes the new integration suite and path filters on Ubuntu/Windows. Hosted CI for this new revision is pending; do not claim it has passed until the corresponding Actions run is green.
- Coverage validation also rejects missing ranges outside the declared interval and rejects out-of-order or overlapping gaps at both the adapter-contract and CSD event-validation layers. A recovery-tamper regression recomputes the durable payload and envelope digests after flipping the v2 trust flag, then verifies Recovery still rejects the semantically invalid event.
- This is still a contract/mapping slice. No real Bilibili network access, account login, DSH plugin, local runtime changes, or external action was performed. V2 stores text plus source/artifact references, not raw media bytes.


### Observation v2 verification checkpoint

- The v2 integration suite now also exercises Recovery against a deliberately tampered v2 event whose payload and envelope digests have both been recomputed. Recovery must still reject the event because external evidence cannot be changed to trusted.
- Adapter and CSD coverage validators both enforce sorted, non-overlapping missing ranges contained within any declared observation interval.
- The workflow's push and pull-request path filters both include the v2 integration test; the focused suite and full unittest discovery both run in the Ubuntu/Windows matrix.
- Latest code checkpoint: `378cafdb917a388b8ea602785708aa4079909071`. Hosted verification of this latest revision is pending confirmation. The GitHub run lookup available here does not expose the push-triggered run shown in the Actions UI; no green result for this checkpoint is claimed.


### 2026-11-16 — Observation v2 CI failure analysis and compatibility fix

- Inspected Actions run #545 on both Ubuntu and Windows. The adapter contract tests passed; the focused CSD observation v2 suite exposed three compatibility defects.
- Added v2 to the legacy memory-decision evidence allowlist at proposal evaluation, decision projection, and historical decision chronology validation. This preserves the same observation-only evidence restriction; it does not admit arbitrary event types.
- Added v2 to Recovery's durable event allowlist so accepted v2 events can be replayed.
- Corrected the tamper test to assert the actual public integrity error category (`invalid durable event envelope`). The underlying trust invariant remains strict: a recomputed digest cannot make external evidence trusted.
- Fix commits: `8ee0fbdba4e0ccdfedd83edc1377e365ef0c4ce8` and `902141f1f926c59d6e83b8a3dd48d33ff61dba73`.
- The new commits trigger fresh hosted runs. Their results must be checked before claiming the v2 slice passes.


### 2026-11-18 — Bilibili read-only capability boundary (first slice)

- Confirmed from the user's Actions screenshot that Run #547 completed successfully with two matrix jobs; this is the hosted Ubuntu/Windows success signal for the v2 compatibility fix.
- Added a generic adapter policy gate, `require_observation_only`, which rejects manifests declaring presentation or side-effect capabilities.
- Added a minimal Bilibili manifest that declares only canonical video-target validation as an observation-stage capability. Its description explicitly says it does not fetch platform data.
- Added tests for the Bilibili manifest and rejection of both presentation and side-effect capability declarations. Existing target parsing continues to reject URLs, short links, local paths, and arbitrary hosts.
- Important limitation: this is a capability-declaration gate, not an operating-system sandbox. It does not by itself prevent a buggy or dishonest adapter implementation from opening a network connection. No live Bilibili client, HTTP transport, cookie/session handling, account access, download, comment/like/follow, or other external action has been implemented.
- The existing workflow already includes `adapters/**` and the Bilibili target test in its push and pull-request paths; hosted verification of this new policy slice is pending.
- PR #1 remains Draft, Open, and Unmerged.


### 2026-11-18 — Explicit observation adapter registry and dispatch gate

- Added `adapters/registry.py` with an explicit, host-populated adapter allowlist. There is no plugin discovery, auto-import, or automatic registration.
- Registration requires an adapter manifest and callable observation method, rejects any PRESENT/SIDE_EFFECT capability, and rejects duplicate adapter IDs.
- Dispatch is denied for unregistered IDs. Each requested modality must be explicitly declared as an `observe:<modality>` capability. The manifest is pinned at registration time so later mutation of an adapter's exposed manifest does not silently widen its admitted identity or scope.
- Returned evidence is checked against the pinned adapter ID/version/platform, requested modalities, and mandatory `untrusted=true` boundary before being returned to the caller.
- Added `tests/test_adapter_registry.py` for unregistered dispatch denial, modality scope enforcement, non-observation registration denial, duplicate IDs, manifest pinning, and evidence identity checks. The workflow now runs this focused suite and includes its path in push/PR filters.
- Security limit: this is a core-controlled application dispatch gate for trusted, host-loaded code. It is **not** a Python sandbox and cannot prevent in-process adapter code from importing sockets, opening files, or bypassing the registry. Untrusted third-party code must not be loaded into this process; actual isolation requires a separate process/container plus OS/network policy, which remains a later design task.
- Latest code/test commits for this slice: `e96b6e2b16aefe0506f969f9f88c96d490d0b412`, `2fb8a769c31894c5c01b093277438d2462dd2b0b`, `8917dc4b2b24e75b131d6d94fa231485b5d8199c`, and `761322e92ced476a9d4c18c449ab701f96438c22`. Hosted CI is pending; no local tests are claimed.


### 2026-11-18 — Adapter worker isolation threat model

- Added `docs/design/adapter-worker-isolation.md` to define the requirements for eventually running third-party adapters outside the authoritative core process.
- The draft covers secret separation, no CSD database access, typed bounded IPC, default-deny egress (including loopback/private/link-local/metadata destinations), filesystem isolation, resource/time limits, malformed output handling, and Windows/Linux verification gates.
- This is a design document only. No worker launcher or OS sandbox is claimed to exist. Until that work is implemented and tested, the in-process registry may only host trusted project-owned code.
- Registry test run #554 completed successfully on Ubuntu and Windows. The later request-type guard is included in run #555, which has now also completed successfully on both Ubuntu and Windows. Run #555 validates code/test head `761322e92ced476a9d4c18c449ab701f96438c22`; subsequent commits only updated documentation and PR text.


### 2026-11-18 — Adapter worker protocol v1 (transport envelope only)

- Added `adapters/worker_protocol.py` with distinct versioned observation request/response envelopes.
- Protocol parsing rejects unknown fields, duplicate JSON keys, invalid UTF-8, non-standard JSON constants, unsupported versions, oversized messages, out-of-bounds identifiers/targets/counts, malformed status/evidence shapes, and mismatched request/adapter identities.
- Added `tests/test_adapter_worker_protocol.py` covering deterministic round trips, unknown fields/message types, duplicate keys, unsupported versions, duplicate modalities, size bounds, response identity binding, status shapes, and non-standard JSON constants.
- Wired the focused protocol suite into the hosted Ubuntu/Windows workflow and added both registry/protocol test paths to the pull-request filter.
- Important limitation: this is only a bounded transport-envelope layer. It does not launch/authenticate a worker, provide a secure channel, semantically reconstruct/validate evidence objects, or enforce OS filesystem/network/resource restrictions. Valid JSON is not trusted evidence; host-side ObservationEvidence validation remains mandatory before CSD mapping.
- CI for this new protocol slice is pending. No local test execution is claimed.


### 2026-11-18 — Worker response evidence reconstruction

- Extended protocol handling with `response_to_observation_result`: it reconstructs wire evidence into the existing immutable observation dataclasses rather than passing arbitrary JSON dictionaries deeper into the core.
- The decoder enforces exact evidence/coverage fields, enum values, timestamp format/timezone, content SHA-256, coverage consistency, and mandatory `untrusted=true` through the observation contract constructors.
- It additionally binds each evidence item's adapter ID/version to the pinned request and rejects modalities that were not requested.
- Added tests for valid reconstruction, tampered digest, attempted trusted evidence, spoofed adapter identity, and unrequested modality.
- CI for the latest protocol/evidence changes is pending. No local test execution is claimed.


### 2026-11-18 — Fail-closed worker host orchestration

- Added `adapters/worker_host.py`: a host orchestration layer that creates typed requests, invokes an explicitly injected `WorkerExecutor`, enforces configured timeout/response-size bounds, decodes the response, and reconstructs validated observation evidence.
- Added `WorkerBackedObservationAdapter` to bridge the worker host into the existing observation-adapter contract; it additionally checks evidence platform against the registered manifest and external target against the request.
- The host rejects missing executors and has no in-process plugin fallback. Timeout, backend errors, oversized or malformed responses, and platform/target mismatches fail closed.
- Added `tests/test_adapter_worker_host.py` and wired the focused suite into the Ubuntu/Windows CI workflow. Also tightened protocol version validation to reject boolean values (Python treats `True == 1`) and added a regression test.
- Security boundary: `WorkerExecutor` is only an interface. Tests use an in-memory fake; no real subprocess launcher or OS sandbox is implemented. Production use remains blocked until a host-owned executor proves filesystem, network, secret, process, and resource restrictions on Windows and Linux.
- Hosted CI for the new host/orchestration code is pending. No local test execution is claimed.


- Executor contract clarification: a real backend must kill the worker on timeout and cap output while streaming, not merely after buffering. The host's post-return byte check cannot undo memory already allocated by an executor that ignored the cap.


- CI follow-up: run #571 exposed a transient import failure because the adapter class rename and test rename landed in separate sequential commits; the test commit briefly referenced the new symbol before the implementation commit existed. The subsequent run #572 passed Ubuntu with the renamed implementation/tests. Run #573 (latest executor-contract docstring change) has Ubuntu passed and Windows still running at the latest check. Do not treat the full two-platform gate as complete until Windows finishes.


### 2026-11-18 — SurfCore ↔ CSD integration route corrected

- Corrected the platform integration direction after rechecking the user's existing SurfCore selection: SurfCore is already the QQ/Bilibili connectivity layer; this project should not build duplicate QQ or Bilibili connectors.
- Source-reviewed the user's previously audited SurfCore v0.8.8 source at pinned commit `0deb8261afe4c31b3127759ee4de36a1439cf422`. The QQ bridge is a separate Node process consuming OneBot v11 WebSocket events and DSH event-mux output. The Bilibili toolchain has a mixture of read and write commands; some read commands still emit human-oriented console output and/or write local cache artifacts.
- Identified the integration gap: the pinned source does not yet provide a verified dedicated, read-only, versioned machine-readable feed for CSD. The bridge's broad console token is not an acceptable observation credential; private SurfCore state files are not a stable API; the public QQ feed is group-only; Bilibili CLI output is not a stable normalized event contract.
- Reviewed `plugins/surfcore/lib/platforms.js`: its capability model includes memory writes/actions and its local extension loader imports code into the DSH process. Neither is equivalent to this project's read-only observation contract or a security sandbox.
- Added `docs/design/surfcore-csd-adapter-integration.md` with the source findings, required read-only QQ cursor feed, structured Bilibili observation API, dedicated scoped credential, transport limits, implementation sequence, and acceptance gates.
- Decision: reuse SurfCore for platform connectivity; build a narrow SurfCore→Observation v2→CSD adapter. Keep QQ observation receive-only and Bilibili observation-only. All account mutations remain unavailable until individually authorized through ASM.
- Security blocker remains: current WorkerHost is orchestration/protocol plus fake executors only; no production subprocess launcher or OS sandbox exists. Do not execute untrusted plugin code through it.
- Verification: GitHub Actions run #573 (run ID `44265570787`) is now confirmed completed successfully on both Ubuntu and Windows, validating the worker-host/protocol test slice at commit `b5140f8726dcf6454f92c80e25ae31784f579bbe`. This does **not** validate a real worker sandbox or SurfCore integration.
- No local SurfCore/DSH files, settings, accounts, credentials, or plugins were modified. No live QQ/Bilibili connection was tested.
- Next implementation step: add fake SurfCore observation DTO fixtures and a deterministic mapper into the existing Observation v2/CSD path; test QQ cursor/idempotency and Bilibili provenance/coverage. Do not add live transport until the scoped read-only SurfCore interface and real worker isolation gates exist.
- PR #1 remains Draft, Open, and Unmerged; no user-local tests are claimed.


### 2026-11-18 — SurfCore DTO mapper (fake-input Stage 0 slice)

- Added `adapters/platforms/surfcore/mapping.py` and package exports. This is a pure mapper only: it accepts already-normalized, versioned SurfCore observation DTOs and converts them into the existing immutable `ObservationEvidence` contract and deterministic CSD Observation v2 events.
- Added separate receive-only/read-only manifests for QQ and Bilibili. Both expose only `observe:text`; no presentation or side-effect capability is declared.
- DTO validation is fail-closed: exact schema version and field set, platform-specific observation-kind allowlist, text-only first slice, content-size bound, source/receipt timestamps, coverage shape, and optional opaque account/artifact references. Unknown fields (including accidental credential fields) are rejected. The mapper computes the content digest and forces `untrusted=true`.
- Stable observation identity is derived from platform + SurfCore record ID. Re-delivery maps to the same CSD event identity; CSD remains responsible for durable idempotency/conflict detection.
- Added `tests/test_surfcore_observation_mapping.py` for QQ incoming/historical messages, Bilibili subtitle partial coverage, observation-only manifests, schema/kind/modality rejection, unknown-field rejection, and stable CSD event mapping.
- Updated the Ubuntu/Windows workflow path filters and added a dedicated focused test step for the SurfCore mapper. Hosted CI is pending for this new code; do not claim it passes until the new run completes.
- This does **not** connect to a running SurfCore instance, open a socket, read private SurfCore files, use credentials, or perform QQ/Bilibili actions. The fake DTO boundary is implemented; the actual scoped read-only transport is not.
- Next: use hosted CI to validate the mapper, then extend the fake DTO contract with explicit cursor replay/duplicate-conflict cases and add the eventual SurfCore read-only feed only after its separate credential and process-isolation requirements are met.


### SurfCore mapper CI status — 2026-11-18

- Workflow run #577: [GitHub Actions](https://github.com/Ar1mead/QQBOT/actions/runs/44267016747). Ubuntu completed successfully, including the dedicated SurfCore mapper suite and full test discovery. Windows was still running at the time of this ledger update; the two-platform gate is therefore **not yet complete**.
- Run #577 checks code/workflow commit `1c0eb4d8f8caacec07597898733ad7ab15c8c93f`. Later commits in this sequence only refreshed this progress ledger; no later runtime code change is claimed.


### 2026-11-18 — QQ cursor-page validation and replay semantics

- Extended the SurfCore DTO mapper with a bounded QQ batch envelope (`schema_version`, `after_cursor`, `next_cursor`, `records`) and per-record non-negative integer cursors. Bilibili DTOs cannot carry QQ cursors.
- Added strict ordering and page-bound checks: records must be strictly increasing after the supplied checkpoint, no record may exceed `next_cursor`, duplicate record IDs are rejected, and a page is capped at 500 records. Empty pages may advance across filtered feed entries.
- Added `SurfCoreQQBatch` and `map_surfcore_qq_batch()`. They return CSD events plus a **proposed** checkpoint only; this adapter does not persist cursor state. The caller must first durably submit every event to CSD and only then persist the proposed cursor. If interrupted before checkpoint persistence, replay produces the same event IDs/payloads and CSD idempotency handles redelivery.
- Observation identity now includes platform + opaque account reference + source record ID, avoiding accidental cross-account collisions while remaining stable across replay.
- Added tests for valid ordered pages, repeated-page replay, out-of-order and duplicate cursors, duplicate record IDs, cursor regression, records beyond the page bound, foreign-platform records, invalid cursor types, and empty-page advancement.
- Hosted CI runs #578–#580 were triggered by the sequential commits; run #580 targets the complete mapper + test changes. Results are pending at the time of this update. No passing result is claimed yet.
- Still no live SurfCore connection, cursor persistence/checkpoint transaction, transport implementation, or local user test. This slice defines and tests the boundary semantics only.


### CI follow-up — QQ cursor mapper

- Run #578 and #579 failed on intermediate commits because the mapper had begun requiring QQ cursors before the matching fixture update landed. The logs show only the four QQ fixture tests missing the new cursor field; this was a sequencing failure between separate commits, not an uninvestigated runtime failure. The complete follow-up commit corrected those fixtures.
- Run #580 ([Actions](https://github.com/Ar1mead/QQBOT/actions/runs/44267399986)) completed successfully on both Ubuntu and Windows, including the cursor batch suite and full test discovery.
- After adding two additional identity tests (account-scoped source identity and same-ID/changed-payload conflict behavior), run #581 ([Actions](https://github.com/Ar1mead/QQBOT/actions/runs/44267521699)) has Ubuntu completed successfully; Windows is still running at this ledger update.


### 2026-11-18 — SurfCore v0.8.8 ingress contract review

- Confirmed Run #581 ([Actions](https://github.com/Ar1mead/QQBOT/actions/runs/44267521699)) completed successfully on both Ubuntu and Windows. It includes the additional account-scoped identity and same-source-ID/changed-payload conflict tests, plus complete test discovery.
- Re-inspected the pinned SurfCore bridge source at `0deb8261afe4c31b3127759ee4de36a1439cf422`. The existing `state/qq-public-feed.jsonl` is explicitly group-only, only appends selected non-command plain-text messages after bridge policy gates, redacts/truncates content, and contains no stable source message ID/cursor or historical marker. It is not a complete QQ observation API and must not be scraped as one.
- Confirmed the bridge's normalized QQ event path already has candidate source fields: `message_id` / `msg_id` / `message_seq`, `time`, `user_id`, optional `group_id`, `sender`, and `message` segments. These can support a dedicated projection without exposing raw platform credentials.
- Confirmed the existing local console is a broad management API protected by `consoleToken`; it includes privileged send/config/session routes. The CSD adapter must not receive or reuse that credential.
- Added `docs/design/surfcore-readonly-ingress-contract-v1.md`: proposed loopback-only, dedicated-credential, GET-only interface; QQ cursor feed with private/group separation and explicit private opt-in; opaque account/conversation/sender references; source vs receipt timestamps; historical/backfill marker; Bilibili canonical-BV structured read results; explicit coverage; and privacy/security acceptance tests.
- Linked the detailed contract from `docs/design/surfcore-csd-adapter-integration.md`.
- Important alignment item: the current Python mapper is still an earlier DTO draft and does not yet carry all conversation/sender/history provenance required by the new contract. The next code step is to extend the generic ObservationEvidence/CSD payload and SurfCore DTO mapper/tests to preserve those fields before any transport implementation.
- No SurfCore source was modified, no endpoint was implemented, no private message was exported, and no live account/connection was tested. No local user files or credentials were touched.
- PR #1 remains Draft, Open, and Unmerged.


### 2026-11-18 — Preserve QQ conversation, sender, and history provenance

- Extended the platform-neutral `ObservationEvidence` contract with optional `context_kind`, `context_ref`, `actor_ref`, `source_sequence`, and `historical` fields, including type/pair/range validation.
- Extended CSD Observation v2 mapping to persist those provenance fields as structured payload properties, never concatenated into free-form message content.
- Tightened the SurfCore QQ DTO: it now requires an opaque `account_ref`, a `private|group` conversation kind, opaque conversation and sender references, a non-negative cursor, and an explicit boolean historical/backfill marker. Bilibili DTOs reject QQ-only fields.
- Added tests that verify private/group and historical provenance survives into the CSD event, and reject missing/invalid QQ provenance and QQ-specific fields on Bilibili records.
- This aligns the Python fake-input mapper with the newly documented SurfCore ingress proposal. It does not yet add the proposed `stream_ref` envelope or a transport client/server; those remain separate integration work.
- Hosted CI for these latest contract/mapper changes has been triggered by the code commits and is pending. No pass is claimed until the latest run completes on both OSes.
- Run #581 is confirmed completed successfully on Ubuntu and Windows before these new provenance-field changes.


### CI reconciliation — provenance contract changes (2026-11-18)

- Run #581 is confirmed fully successful on both platforms.
- Runs #583–#585 exposed a compatibility gap: the CSD v2 validator had an exact fixed payload-key set and did not yet permit the new optional provenance fields. This was fixed by allowing only the five explicitly named optional fields while preserving the original required v2 envelope and validating each optional value. Existing v2 payloads remain valid.
- Run #586 then caught an intermediate commit ordering issue: the mapper required QQ provenance before the matching fixture update landed. Run #587 caught two outdated assertion-message expectations after the validation became stricter. The fixtures/assertions have now been corrected.
- The latest complete mapper/test state is commit `d50a631f3916647a6e67cfe99f88df58f23f968e`, with Run #590 queued at the time of this update. Runs #588/#589 are older intermediate commits and should not be used as final verification. Await #590 for the authoritative result.
- The QQ batch now carries `stream_ref`; every record's opaque `account_ref` must match it. This prevents records from another QQ account/feed being accidentally mixed into a page. Added tests for missing/blank stream references and cross-stream records.


### Latest CI update — 2026-11-18

- Run #590 ([Actions](https://github.com/Ar1mead/QQBOT/actions/runs/44268497654)) is the first run containing the corrected CSD validator, strict QQ provenance fixtures, and QQ stream/account binding. Ubuntu has passed; Windows is still running through the complete suite.
- Run #591 ([Actions](https://github.com/Ar1mead/QQBOT/actions/runs/44268590651)) includes the final test refinement that a historical QQ event must set both the historical event kind and `historical=true`. Both platform jobs are running. Use #591 as the authoritative latest verification once complete.


### 2026-11-18 — Bilibili observation provenance

- Confirmed Run #591 (44268590651) completed successfully on both Ubuntu and Windows for the preceding QQ provenance implementation.
- Extended platform-neutral `ObservationEvidence` and CSD Observation v2 payloads with `actor_role`, `parent_ref`, and `content_language`, retaining structured provenance instead of flattening it into content.
- SurfCore Bilibili mapper now requires every record to identify its containing video (`context_kind=video`, `context_ref=external_ref`) and a record-kind-specific actor role: uploader, subtitle contributor, comment author, or danmaku sender. `actor_ref` remains optional when the platform does not expose a stable identity; no identity is invented from display names.
- Subtitle records may carry a BCP 47 `content_language`; comment records may carry an opaque `parent_ref`; those fields are rejected on unrelated record kinds. QQ records now explicitly identify `actor_role=sender`.
- Added tests for subtitle contributor/language preservation, comment author/thread relationships, danmaku sender role without fabricated identity, mismatched video references, wrong actor roles, invalid language tags, and CSD persistence/validation.
- Updated the read-only ingress contract with the Bilibili provenance schema and privacy rule.
- Latest changes are triggering hosted CI. No test result is claimed for these new changes until the latest run completes on both Ubuntu and Windows.
- No SurfCore runtime endpoint or platform transport was implemented; this remains DTO/CSD mapping and contract work only.


### CI reconciliation — Bilibili provenance changes (2026-11-18)

- The first Bilibili provenance runs exposed several integration gaps in intermediate commits: new DTO provenance fields had not yet been admitted by the exact-key allowlist; QQ fixtures/assertion expectations had not all been updated to require `actor_role=sender`; and CSD's new language-tag check needed a module-level `re` import.
- These were corrected in follow-up commits. The invalid-language CSD test now mutates a valid event payload so it reaches the CSD validator (rather than failing earlier in the Evidence constructor).
- Current intended field rules: Bilibili records require video context and a matching BV reference plus a kind-specific actor role; actor identity may be absent if the platform does not expose it. Parent references are comment-only; language tags are subtitle-only. All values remain untrusted source provenance.
- The newest code/test correction is commit `88c1f5ccae97d3a09a3ca86f0f1ed1c31348a53d`. The latest CI run must be checked before treating the Bilibili slice as verified; earlier failed runs are intermediate states and are not evidence of the corrected final commit.


### Additional mapper allowlist correction — 2026-11-18

- Run #603 caught one remaining schema omission: the Bilibili `context_kind` and `context_ref` fields were defined as required by the Bilibili contract but were not yet included in the exact optional-field allowlist used before platform-specific validation. They are now explicitly admitted; unknown fields remain fail-closed.
- The CSD language-tag import and invalid-language test construction were also corrected in follow-up commits. Run #603's failure is an intermediate commit state; the next run containing commit `d975b93f4ed565a932f8f389ee9250b13d7009c4` is required to verify the allowlist fix.
- Added `actor_role=sender` to the QQ contract example to match the mapper's strict DTO.


### Current verification checkpoint — Run #604

- Run #604 ([Actions](https://github.com/Ar1mead/QQBOT/actions/runs/44269594358)) is testing the mapper allowlist fix at commit `d975b93f4ed565a932f8f389ee9250b13d7009c4`. Ubuntu completed successfully; Windows reached complete test discovery with 24 prior steps successful and no failures at the last check.
- Documentation-only commits after that code commit update the integration assessment and detailed ingress contract; they do not alter the tested code.
- Do not claim the Bilibili provenance slice is fully verified until the Windows job completes successfully.


### Verification complete — Run #604

- Run #604 completed successfully on both Ubuntu and Windows, 28 steps each, with no failed steps: https://github.com/Ar1mead/QQBOT/actions/runs/44269594358
- This verifies the Bilibili context allowlist correction together with the QQ/Bilibili provenance mapping and CSD validation present at tested commit `d975b93f4ed565a932f8f389ee9250b13d7009c4`.
- The latest PR head is documentation-only commit `14edeaf05583fe093f69454f3c7a12b242909daa`; it preserves the tested code. PR #1 remains Draft / Open / Unmerged.


### 2026-11-18 — SurfCore source-path audit for real ingress

- Re-reviewed the pinned SurfCore v0.8.8 source (0deb8261afe4c31b3127759ee4de36a1439cf422) at the concrete QQ receive callbacks and Bilibili command implementations.
- QQ capture point is now grounded: src/bridge.js registers separate bot.onPrivateMessage and bot.onGroupMessage callbacks on the existing SnowLuma OneBot v11 client. Each callback filters self-authored bot messages and calls handleIncoming with the original event. That handler performs SurfCore mode/deny gates, segment-to-text conversion, message-reference extraction, and then its own memory/wake/reply processing.
- Recommended QQ design is a separate journal tap in those callbacks after self-message filtering, not a second call to handleIncoming. The tap must have independent private-message opt-in and conversation allowlisting; it must not trigger wake/reply, mutate SurfCore sessions, mark messages read, or reuse the broad console token.
- Source message_seq is a source reference, not a proven globally monotonic feed checkpoint. The feed should allocate its own durable per-stream cursor while preserving source message ID/sequence separately.
- Bilibili source review confirms candidate read commands but also concrete side effects/format problems: video-content prints human text and can fetch a GitHub README inferred from video description; subtitles writes local artifacts and prunes cache; feed --json still reads local preference/history state and writes selected picks; search prints human text. Do not parse CLI stdout or expose generic command dispatch.
- Updated docs/design/surfcore-csd-adapter-integration.md with exact source-path findings and a staged implementation decision: QQ journal/feed first, narrow Bilibili JSON read service second, then isolated host transport only after real OS worker isolation.
- No upstream SurfCore source, user-local files, credentials, accounts, or settings were modified. No live platform connection was tested.
- Existing adapter DTO mapper and cursor/replay validation remain fake-input-only. No HTTP client was added because no matching SurfCore endpoint exists yet.
- PR #1 was rechecked: Draft=true, state=open, merged=false. Latest PR head at the time of audit was 4be2882c3c3a40c423ebb376fe5d905e26d08dc0. Run #604 remains the verified two-platform code checkpoint for commit d975b93f4ed565a932f8f389ee9250b13d7009c4; subsequent changes recorded here are documentation-only. Hosted CI is not local Windows/DSH/SurfCore validation.
- Next: prepare a concrete SurfCore-side QQ observation journal specification against the two callback hooks, including private opt-in, event schema, durable cursor assignment, crash/replay semantics, and independent credential handling. Do not modify upstream SurfCore without a separate review/authorization step.


- Follow-up documentation commit `d9ccd17a092ea2c93f8771187f4745408ba8df58` adds the exact pinned-source QQ callback placement and Bilibili CLI side-effect cautions to `docs/design/surfcore-readonly-ingress-contract-v1.md`. It clarifies that the QQ feed cursor must be allocated by the new journal, not copied from OneBot message_seq, and that Bilibili CLI commands must not be exposed or parsed as a generic transport.


### 2026-11-18 — QQ observation journal implementation specification

- Added `docs/design/surfcore-qq-observation-journal-v1.md`, grounded in the pinned SurfCore v0.8.8 source commit.
- Identified the exact private/group OneBot callback insertion point, after self-message filtering and before the unchanged `handleIncoming` call. The capture path is independent of DSH mode/wake/reply processing; capture failure must not block normal chat.
- Explicitly rejected reusing `qq-public-feed.jsonl`: its group-only filtering and capped rotation/truncation semantics cannot provide the required CSD feed guarantees.
- Specified independent opt-in policy (all disabled by default; private and group allowlists separate), HMAC-derived opaque account/conversation/sender/message references, text-only v1, live-only events, single-writer durable JSONL, cursor recovery, duplicate replay identity, retention-floor/410 handling, and a dedicated loopback GET-only service with its own credential.
- Specified append+sync before capture success, startup integrity checks, no silent corruption skipping, no acknowledgement endpoint, and consumer ordering: durable CSD events first, checkpoint second.
- Corrected the success response envelope to exactly match the current Python mapper's strict batch schema; retention-floor metadata belongs only in a separate 410 error response.
- This is a design document only. No upstream SurfCore files, user-local files, credentials, accounts, or settings were modified. No live QQ connection or local runtime test occurred. No transport client was added because the upstream endpoint does not yet exist.
- Next gate: prepare a separately reviewed, narrowly scoped upstream SurfCore implementation patch for the journal module and callback tap (disabled by default), with unit tests. Only after that implementation exists should its HTTP listener and the CSD-side client be developed.

- Linked the new QQ journal specification from `docs/design/surfcore-csd-adapter-integration.md` (documentation commit `786c465e01f5dfd9ed6342fd8810137fed48b4d2`).

## SurfCore QQ journal patch blueprint — 2026-11-18

- Rechecked the pinned SurfCore v0.8.8 source at `0deb8261afe4c31b3127759ee4de36a1439cf422`.
- Verified the actual Node project conventions from its `package.json`: ESM, Node `>=22.13.0`, and standalone `scripts/test-*.mjs` test programs.
- Rechecked the precise private/group callback placement in `src/bridge.js`: after each self-message guard and before the existing `handleIncoming` call.
- Reviewed `src/owner-audit.js` as a local JSONL precedent and explicitly rejected reusing it as-is because its read/rotation semantics do not satisfy the journal's corruption and cursor guarantees.
- Added `docs/design/surfcore-qq-journal-patch-blueprint.md`, a file-level plan for a pure observation policy module, a dedicated durable journal module, minimal bridge callback taps, isolated config defaults, and focused Node regression scripts.
- The first patch is deliberately limited to policy + journal + callback capture. No HTTP listener, CSD client, Bilibili path, or account mutation is included.
- First-patch storage uses a hard byte ceiling and fails closed when full; it does not prune or truncate prior records. Segmented retention and explicit cursor-expired behavior are deferred to a separately tested follow-up rather than implemented unsafely.
- This is still a blueprint, not code. No SurfCore upstream files were changed; no QQ/DSH live connection or user-local test was performed.
- PR #1 remains Draft, Open, and Unmerged. Keep that state unchanged.

## SurfCore QQ journal executable reference slice — 2026-11-18

- Added an isolated Node ESM reference implementation under `integrations/surfcore-qq-journal/`; this is in the individual-AI repository, not in the SurfCore upstream repository.
- `observation-policy.mjs`: defaults off; private/group allowlists are independent; empty allowlists deny; explicit deny lists override; OneBot event type must be `message`; only text segments are extracted, with unsupported segments recorded as partial coverage.
- `observation-journal.mjs`: requires an injected 32-byte HMAC key and host-provided ACL hardening callback; derives domain-separated opaque refs; serializes capture and page reads; syncs each append before advancing the cursor; rebuilds cursor from the journal; repairs only an incomplete final tail; rejects corrupt complete lines; never prunes/truncates prior records when full.
- `observation-journal.test.mjs`: synthetic Node built-in test suite covers default-deny policy, private/group separation, deny overrides, self-message filtering, partial text extraction, opaque identifiers, cursor ordering, duplicate source identity, recovery, corruption, and capacity behavior.
- Added `.github/workflows/surfcore-qq-journal-reference.yml` for Node 22 on Ubuntu and Windows. The latest code/test commit is `a69e50bd6782dfe87dce6fe17dfe367b576a1fa7`; the available combined-status lookup returned no status entries, so the new workflow is **not yet verified**. Do not claim these tests passed.
- Cross-checked the record and page envelope against the exact-key Python mapper. The record fields include the mapper's required QQ provenance; `account_ref` matches `stream_ref`; the successful batch envelope is exact.
- Important limits: the reference code is not connected to SurfCore; it does not provision/store its HMAC key; the ACL callback is injected and has only a no-op test fixture; no HTTP listener, CSD HTTP client, production worker, QQ account, or DSH connection exists.
- No SurfCore upstream source was modified. No real QQ or local Windows test was performed. PR #1 remains open and must remain Draft/unmerged.

### Reference journal hardening checkpoint

- Tightened the reference policy to require explicit OneBot `post_type=message` and matching `message_type`; unsafe numeric identifiers in allow/deny lists are rejected.
- Serialized page reads through the same queue as appends to prevent a reader from observing a partially written record.
- Changed appends to use the file handle's full `writeFile` operation followed by `sync()`; cursor advancement remains after sync only.
- Recovery now uses fatal UTF-8 decoding, rejects non-canonical JSON (including duplicate-key lines), validates opaque HMAC reference shape and source-reference binding, and accepts only canonical UTC ISO timestamps.
- Capacity exhaustion is distinct from journal corruption: new capture stops, existing records remain readable, and no data is pruned.
- Latest reference code/test commit: `21ad837c240fbc524d3614a51ab6260771701ed6`. The GitHub combined-status lookup still returned no check entries; cross-platform Node 22 CI remains pending/unverified.
- These are reference files only. No SurfCore upstream patch, key provisioning, production ACL implementation, HTTP route, or real QQ connection exists.

### CI wiring and Windows fixture cleanup

- The Node 22 journal reference test was added to the existing Ubuntu/Windows CSD matrix, and both push/PR path filters now include `integrations/surfcore-qq-journal/**`.
- Removed the separate standalone journal workflow to avoid duplicate CI runs.
- Updated test fixture cleanup to close open file handles before deleting temporary directories, avoiding Windows file-lock failures.
- Latest journal test commit: `17b4cb803350a9cbb5b6fd40f70d32bddebbceb1`; CI workflow wiring commit: `8682db9375caa007123af4dda01ae9ea8dc8713d`. No check results are visible from the available status lookup yet; do not claim a pass.

### Final reference-slice review — 2026-11-18

- Source identifiers are now restricted to strings or safe integers; malformed objects/unsafe numeric values are rejected.
- Text truncation operates on Unicode code points, avoiding a cut between UTF-16 surrogate halves.
- Journal recovery now rejects invalid UTF-8 and non-canonical JSON, including duplicate-key records; opaque references and the derived source reference are validated.
- Reads and appends share one serialized queue; Windows test cleanup closes journal handles before removing temporary directories.
- Latest policy/journal/test commits: `b9192c8a53cb0084af99e118bfc28c6727e29957`, `86eaa378083499099513b1e727083cbf093c77a9`, and `5ab9a2618326ed3e6ea85058f2f1d136f268d9d8`.
- The Node 22 test step is wired into the existing Ubuntu/Windows CSD workflow. GitHub status and PR-run lookups still return no check entries for this commit. The reference suite remains **unverified**; no pass is claimed.
- PR #1 remains open and titled Draft. It has not been marked ready or merged.

## 2026-11-18 — Priority reset: OS worker isolation before live SurfCore ingress

- Reconstructed the earlier project sequence: worker protocol v1, host orchestration, and fake-executor tests were completed first; actual Windows/Linux process isolation was explicitly left as a security blocker. SurfCore DTO mapping, cursor/idempotency validation, and the QQ journal design/reference work followed, but no live transport was enabled.
- Decision: return to the missing OS-isolation foundation before enabling live platform data in CSD. Keep the SurfCore QQ journal as an independent reference artifact; do not expand it into a live upstream connection until the worker boundary is verified.
- Added `docs/design/adapter-worker-isolation-implementation-plan.md` with a Windows-first plan (AppContainer + explicit ACLs + Job Object + bounded anonymous pipes), followed by Linux parity (bubblewrap namespaces + filesystem allowlist + resource controls).
- The first worker is intentionally offline: trusted host supplies bounded DTO bytes over an anonymous pipe; the worker gets no network, no SurfCore bearer credential, no CSD store, and no inherited parent environment. A future network adapter must use a separately reviewed host-owned egress broker, not broad worker network access.
- Added an adversarial acceptance matrix for secret/CSD file visibility, filesystem writes, loopback/private/public network, child process creation, memory/CPU/process limits, timeout, output overflow, malformed responses, and crash handling.
- At the initial planning checkpoint, no Windows AppContainer launcher, Linux bubblewrap executor, ACL policy, Job Object policy, or adversarial sandbox test had been implemented. Subsequent Windows profile, empty-capability, and directory-ACL descriptor slices are recorded below; they are not a production launcher or a verified sandbox.
- Recommended next implementation slice: Windows backend prototype using Python `ctypes`, with all policy setup fail-closed; test AppContainer launch, narrow runtime/temp ACLs, Job Object assignment before resume, bounded pipes, and kill-on-timeout before attempting Linux parity.
- No SurfCore upstream code, local user files, credentials, accounts, or runtime settings were changed. PR #1 remains Draft/Open/Unmerged.

## Windows AppContainer backend — first code slice (2026-11-18)

- Added `adapters/worker_backends/` and `windows_appcontainer.py` with explicit Win64 ctypes declarations for AppContainer security capabilities, STARTUPINFOEX, process information, security attributes, Job Object limits, and CPU-rate controls.
- Added an explicit empty-capability representation and constants for suspended process creation, explicit inherited-handle lists, AppContainer security attributes, kill-on-close, active-process limit, and memory limits. No breakaway flag is provided.
- Added `tests/test_worker_windows_appcontainer_layout.py` to check Win64 structure sizes, the empty-capability default, required Job Object constants, and non-Windows fail-closed platform guard.
- Wired the layout test into the existing Ubuntu/Windows matrix. The change is expected to trigger hosted CI through the existing `adapters/**` path filter; results must be retrieved before marking it verified.
- **Strict limitation at this checkpoint:** this was the initial ABI/declaration slice. Later sections record profile SID provisioning, the empty-capability descriptor, and directory ACL helpers. Pipes, process launch, Job Object assignment, timeout/output bounds, and actual isolation remain unimplemented. No production `WorkerExecutor` exists and third-party adapter execution remains prohibited.
- Latest implementation commits: `40bfb4a272bcde3b577bcf1dd655ba6f58afafc4`, `a919dd4459ca65464aa5d748f5a28dea5da58051`, `15f15d38258f432596e4e2c75fc56bda40542c54`; workflow wiring: `eea3ca94e6dda3b67c1280747290ae987fccb534`.
- Next: retrieve the new Ubuntu/Windows CI results; then implement AppContainer SID/profile lifecycle and ACL/SACL helpers, including Low Integrity labeling only on the per-run temp directory. Do not treat this ABI slice as a sandbox.

## AppContainer profile provisioning — 2026-11-18

- Extended `adapters/worker_backends/windows_appcontainer.py` with `ensure_appcontainer_profile_sid()`: validates the documented AppContainer profile-name character/length constraints, calls `CreateAppContainerProfile` with an empty capability list, handles only the documented already-exists HRESULT by deriving the existing profile SID, converts the SID to a canonical string, and releases native SID/string allocations.
- The profile is intentionally persistent. The helper never deletes a profile, including one that may have existed before this process. A derived SID alone is not treated as proof that profile storage exists.
- Added a Windows-only CI integration test to create/reuse the dedicated test profile and verify stable SID derivation; added platform-independent profile-name validation tests.
- The helper does not yet create process tokens, configure filesystem ACLs/SACLs, assign the SID to a process, or launch a worker. It is profile provisioning only.
- Relevant Microsoft API references: `CreateAppContainerProfile`, `DeriveAppContainerSidFromAppContainerName`, `ConvertSidToStringSidW`, and `FreeSid`.
- Latest code commits: `25c4d8e4f2d81a685c6f865aa40ece05be48fdf1`, `8957bfd5e3d13ec58ad73838261c08b7047121c3`, `083cc0293123fb861ada32a922ad704731f7e259`.
- Hosted workflow/status lookup for the new commits returned no run/check entries at this refresh. **No test pass is claimed.**
- Next: implement and test ACL/SACL operations using handle-based security APIs, preserve existing ACL entries, verify the per-run directory's Low Integrity label, then construct the empty-capability `SECURITY_CAPABILITIES` for suspended process creation.

## Empty-capability AppContainer launch descriptor — 2026-11-18

- Added `EmptyAppContainerCapabilities`, a scoped owner for the native package SID and `SECURITY_CAPABILITIES` structure used with `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES`.
- It converts only a canonical AppContainer package SID, explicitly sets `Capabilities = NULL` and `CapabilityCount = 0`, keeps the SID allocation alive for the native call, and releases it through `LocalFree` on context exit.
- Extended the Windows-only profile integration test to verify the zero-capability descriptor and its lifetime/closed-state behavior.
- This does **not** create a process or prove network denial. Empty capabilities are a required launch input, not a substitute for in-worker socket denial tests. Process attribute-list setup, DACL/SACL, Job Object, pipes, and launcher remain incomplete.
- Latest implementation commits: `b5918b743520020b4891ab37b137b7c07f332f96`, `584939394a694c48d458afb14f3487b7805fc0fd`.
- Workflow/status lookup remains empty at this refresh; no hosted test result is claimed.
- Next: handle-based DACL/SACL helpers and positive/negative access verification, followed by STARTUPINFOEX attribute-list construction and Job Object setup.


## Windows AppContainer directory ACL foundation — 2026-11-18

- Added `adapters/worker_backends/windows_acl.py` with handle-based directory security operations. It opens directory handles with `FILE_FLAG_OPEN_REPARSE_POINT`, checks directory/non-reparse attributes, and requests only the access rights needed for the specific DACL or label operation.
- Runtime package grant: AppContainer package SID receives inheritable file read/execute access. Per-run scratch grant: package SID receives inheritable read/write access without an execute grant.
- DACL update uses `GetSecurityInfo` + `SetEntriesInAclW` + `SetSecurityInfo(DACL_SECURITY_INFORMATION)`; unrelated existing ACEs are merged rather than replacing the whole DACL. Null DACLs are rejected. The resulting package-SID grant and inheritance flags are read back and verified.
- Temp directory Low Integrity setup uses `SetSecurityInfo(LABEL_SECURITY_INFORMATION)` with a Low Integrity SID and `SYSTEM_MANDATORY_LABEL_NO_WRITE_UP`, inheritable to child files/directories. The helper reads the label back and verifies SID, policy, and inheritance. It does not request wholesale SACL replacement or `SE_SECURITY_NAME`; it does require `WRITE_OWNER`, and any failure is fatal.
- Added Win64 layout checks for ACL-related ctypes structures and `tests/test_worker_windows_appcontainer_acl.py`; wired the test into the existing Ubuntu/Windows workflow.
- Important limits: these are directory-descriptor helpers, not a launcher or proof of effective AppContainer access. The integration test is Windows-hosted descriptor setup/read-back only. Protected descendant ACLs, ancestor reparse points, process-token access, filesystem denial from inside a worker, network denial, Job Object, pipes, and cleanup are still unverified/unimplemented.
- Hosted workflow status for this change has not yet been checked. No CI pass or local Windows test is claimed. PR #1 remains Draft, Open, and Unmerged.


## CI #618 syntax failure triage — 2026-11-18

- The first ACL commit triggered Run #618 on Ubuntu and Windows. Both jobs passed checkout, Python setup, and `compileall`, then stopped before all Python tests because the pre-existing SurfCore QQ journal test file had a malformed JavaScript string literal at line 170 (`bytes.includes("\\"101\\"")`).
- Corrected the assertion to use a single-quoted JavaScript string containing the quoted numeric ID. This is a test-source syntax repair only; it does not change journal runtime behavior or the Windows ACL implementation.
- Runs #618 and #619 are **failed** before the ACL test step because both checked out the earlier malformed JavaScript test literal. Run #620, on the syntax-fixed head, subsequently completed successfully on both Ubuntu and Windows.


## Windows AppContainer ACL descriptor hosted verification — Run #620

- Run #620 for head `b7af0afa39ee6d807df9015cbbf76f84318b3a87` completed with **Success** on both `ubuntu-latest` and `windows-latest`.
- Both jobs completed all 33 steps successfully, including Python compileall, the SurfCore QQ journal reference tests, Win64 structure-layout tests, Windows AppContainer ACL descriptor tests, focused CSD/adapter suites, and complete unittest discovery.
- The Windows ACL integration test successfully created/reused the dedicated AppContainer profile, granted the package SID read/execute on a runtime directory and read/write on a scratch directory, applied the Low Integrity no-write-up label, and passed the helper's read-back checks.
- This verifies hosted Windows directory-descriptor setup/read-back only. It does **not** prove that a launched AppContainer worker can or cannot access particular files; there is still no process launcher, no inside-worker adversarial filesystem/network test, no Job Object, and no production WorkerExecutor.
- The corrected journal assertion in the same tested head is a test syntax repair; it does not change the journal implementation.
- Hosted CI is not owner-local Windows/DSH verification. PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Windows Job Object resource policy — implementation slice

- Added `adapters/worker_backends/windows_job.py` with an unnamed Job Object, kill-on-close, active-process limit 1, finite per-process and job memory limits, and a CPU hard cap.
- The API requires explicit memory and CPU limits, validates them before native calls, applies the extended-limit and CPU-rate information classes, then queries the Job Object back and verifies every required flag/value. No breakaway option exists.
- Added `tests/test_worker_windows_job.py` for configuration validation, no-breakaway constants, native read-back on Windows, and non-Windows fail-closed behavior. Wired the test into the existing Ubuntu/Windows workflow.
- **Not yet a process sandbox:** no process is created or assigned to this Job Object yet. Kill-on-close has not yet been proven against a real worker; timeout supervision, suspended launch, pipe handles, and output bounds remain next.
- Hosted CI for this Job Object slice is pending. The preceding directory ACL slice passed Run #620 on both Ubuntu and Windows; see the verification section above. PR #1 remains Draft/Open/Unmerged.


## Windows Job Object policy hosted verification — Run #621

- Run #621 for code/test head `b6ce37cbbb35e8ba733af727002238eaa45cfd6a` completed with **Success** on both `ubuntu-latest` and `windows-latest`.
- Both matrix jobs completed all 34 steps successfully, including the Job Object policy test, the previously verified AppContainer ACL descriptor suite, focused CSD/adapter suites, and complete unittest discovery.
- Windows CI successfully created an unnamed Job Object, applied kill-on-close, active-process limit 1, matching finite process/job memory limits, and the requested CPU hard cap, then queried the settings back and verified them.
- This verifies Job Object configuration only. No process has yet been assigned; kill-on-close, timeout, and whole-worker termination have not yet been exercised against a real process.
- Hosted CI is not local Windows/DSH verification. PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Windows STARTUPINFOEX attribute-list construction — implementation slice

- Added `adapters/worker_backends/windows_startup.py` to construct the extended startup attribute list with exactly two attributes: explicit inheritable-handle allowlist and empty-capability AppContainer security descriptor.
- The helper uses the documented size-probe pattern and requires `ERROR_INSUFFICIENT_BUFFER`; it validates one to three unique valid handles and verifies each has `HANDLE_FLAG_INHERIT`. It keeps the handle array, native attribute-list buffer, and AppContainer capability lease alive.
- `STARTUPINFOEX.StartupInfo.cb` is set to the full extended structure size. The capability lease must remain open through the eventual `CreateProcessW` call.
- Added `tests/test_worker_windows_startup.py` for Windows attribute-list creation using inheritable event handles, rejection of non-inheritable/duplicate handles, invalid handle-list shapes, and non-Windows fail-closed behavior. Wired into the existing workflow.
- This slice does **not** call `CreateProcessW`, create the worker pipes, construct a minimal environment block, assign a process to the Job Object, or resume a suspended thread. No child process has been started by these tests.
- Hosted CI for this new attribute-list slice is pending. The previous Job Object slice passed Run #621 on Ubuntu and Windows; see the verification section above. PR #1 remains Draft/Open/Unmerged.


## Windows STARTUPINFOEX attribute-list hosted verification — Run #622

- Run #622 for tested code/test head `1deb39b561c9415804dda395b7c6942546ebba4d` completed with **Success** on both `ubuntu-latest` and `windows-latest`.
- Both matrix jobs completed all 35 steps successfully, including the focused STARTUPINFOEX attribute-list test and complete unittest discovery.
- The test verifies attribute-list construction, handle inheritance checks, empty-capability binding, and native buffer lifetime. No CreateProcessW call or child process is part of this test.
- The documentation-only checkpoint after the tested code is recorded in the branch history; hosted CI does not replace local Windows/DSH verification.


## STARTUPINFOEX attribute-list hosted verification result — Run #622

- Run #622 completed successfully on Ubuntu and Windows. Both jobs passed all 35 steps, including compileall, the full focused suite sequence, the new startup attribute-list tests, and complete unittest discovery.
- Verified code/test head: `1deb39b561c9415804dda395b7c6942546ebba4d`. A later docs-only commit records the result.
- PR #1 is still **Draft**, **Open**, and **Unmerged**.
- Next implementation slice: construct bounded anonymous pipes and an explicit environment block, then call `CreateProcessW` suspended with the two verified startup attributes, assign the process to the configured Job Object, and only then resume it. Any setup/assignment/resume failure must terminate and close the process/job fail-closed.
- No real process launch, worker I/O, timeout, output cap, or adversarial sandbox behavior is verified yet.


## Windows worker pipe and explicit environment preparation — implementation slice

- Added `adapters/worker_backends/windows_pipes.py`: three anonymous pipes for stdin/stdout/stderr, requested pipe buffer bounded to 4 KiB–1 MiB, parent and child endpoint roles explicit, only the three child endpoints inheritable, and all inheritance flags read back before returning.
- Added `adapters/worker_backends/windows_environment.py`: sorted double-NUL Unicode environment block, strict key allowlist, required absolute Windows system/temp paths, no ambient host environment copy, no NULs/case-colliding keys/oversize blocks, and mandatory Python safe-path/no-user-site/no-bytecode flags.
- Added focused tests for environment block shape and rejection cases, plus Windows-only pipe endpoint inheritance and cleanup tests. Both test files are wired into the existing Ubuntu/Windows CI workflow.
- These modules do **not** call `CreateProcessW`; they do not read/write pipe data, cap streamed output, supervise timeouts, assign a process to a Job Object, or resume a thread. They are preparation components, not a functioning sandbox.
- Hosted CI for these two new test suites is pending. PR #1 remains Draft/Open/Unmerged.


## Windows pipe/environment CI checkpoint — Run #623 and validation-order correction

- Run #623 reached both new focused suites on both operating systems. Windows completed the pipe-handle and environment-block tests successfully.
- Ubuntu failed the pipe helper's invalid-buffer test because `WorkerPipes.create()` performed the Windows-platform guard before validating the buffer argument. This was a testability/validation-order defect; no native pipe API was called on Ubuntu.
- Corrected the order so invalid arguments are rejected consistently before the platform guard. Valid arguments still fail closed on non-Windows.
- A new CI run is required for this correction. Do not mark Run #623 green: its Ubuntu job failed, and the Windows full job was still running at the time this checkpoint was written.


## Windows pipe/environment hosted verification — Run #624

- Run #624 for correction head `ed2239345e72ee6faa6d2af52ddbfbba99589b86` completed successfully on both Ubuntu and Windows; both jobs passed all 37 steps.
- The new pipe and environment suites passed on both platforms. Windows exercised native anonymous pipe creation and verified only the three child ends were inheritable; Ubuntu verified argument rejection occurs before the platform guard. Both platforms passed environment block validation and complete unittest discovery.
- Run #623 is not green: Windows passed its 37 steps, while Ubuntu exposed the validation-order defect described above. Run #624 verifies the corrected behavior.
- Hosted CI is not local Windows/DSH verification. PR #1 remains Draft/Open/Unmerged.

## Windows suspended AppContainer process launch — implementation slice

- Added `adapters/worker_backends/windows_process.py` with explicit executable/working-directory validation, reparse-point rejection, exact pipe-handle allowlist matching, environment-buffer revalidation, Job Object policy revalidation, standard-handle binding, and `CreateProcessW` suspended launch.
- The process is assigned to the configured Job Object before any thread is resumed. Only after assignment does the launcher close the host's child-end pipe copies and call `ResumeThread`; it requires a previous suspend count of exactly one.
- Post-creation failure handling terminates the Job Object or closes its kill-on-close handle, then requires a signaled process handle before declaring cleanup successful. It raises a fatal cleanup error rather than claiming cleanup if termination cannot be confirmed.
- Added a Windows integration test that attempts to run a harmless `cmd.exe /d /c echo WORKER_OK` inside the AppContainer and checks process exit/output. This test is **pending CI**; it is not yet evidence of successful AppContainer launch.
- No pipe I/O supervisor, output-size cap, stderr/stdout streaming loop, timeout enforcement, host-file/network/child-process adversarial tests, or production WorkerExecutor exists yet. No real platform adapter may be enabled.


## Windows AppContainer launch attempt — Run #625 failure and LOCALAPPDATA correction

- Run #625 passed the Ubuntu job. The Windows focused process-launch test reached `CreateProcessW` but failed with Win32 error 203 (`ERROR_ENVVAR_NOT_FOUND`). The launcher had supplied a valid explicit environment block but omitted `LOCALAPPDATA`.
- Microsoft documents that an AppContainer profile is accessed via `LOCALAPPDATA` or `GetAppContainerFolderPath`; the environment value is the AppContainer's OS-managed local-data directory. This is distinct from the per-run `TEMP/TMP` directory.
- Added `get_appcontainer_folder_path(sid)`, which calls `GetAppContainerFolderPath` and releases its returned buffer with `CoTaskMemFree`. The live capability lease now exposes its package SID, and the startup owner exposes that same SID.
- Added `LOCALAPPDATA` to the strict environment allowlist/required keys. The launcher now checks that it exactly matches the path returned by `GetAppContainerFolderPath` for the same startup SID and that the directory exists. `TEMP/TMP` remain separate and must match the per-run working directory.
- Updated the Windows integration test to use the API-returned path and added a Windows test for the path API. The corrected launch attempt is pending CI; do not treat Run #625 as successful.
- Reference: [Microsoft Launch an AppContainer](https://learn.microsoft.com/en-us/windows/win32/secauthz/implementing-an-appcontainer) and [GetAppContainerFolderPath](https://learn.microsoft.com/en-us/windows/win32/api/userenv/nf-userenv-getappcontainerfolderpath).


## First real Windows AppContainer process launch verified — Run #626

- Run #626 for tested head `ee32ba513407181686dedd3038a29f4783b160b2` completed with **Success** on both `ubuntu-latest` and `windows-latest`; each matrix job completed all 38 steps.
- The focused Windows process test successfully:
  - resolved the AppContainer's LocalAppData folder using `GetAppContainerFolderPath`;
  - created a dedicated temporary working directory, granted the AppContainer SID the intended temp access, and applied the Low Integrity no-write-up label;
  - built the explicit environment block including the OS-managed AppContainer `LOCALAPPDATA`;
  - created the three anonymous pipes and restricted handle inheritance to the worker ends;
  - created the AppContainer process suspended, assigned it to the configured Job Object, then resumed it;
  - ran `cmd.exe /d /c echo WORKER_OK`, observed exit code 0, and read the expected output.
- This is the first verified end-to-end process launch in the Windows backend. It proves the launch ordering and a basic stdio round trip on GitHub's Windows runner.
- It does **not** prove host-file/CSD-marker denial, network denial, child-process denial, output-overflow termination, timeout handling, or robust concurrent stdout/stderr draining. There is still no production `WorkerExecutor` or complete I/O supervisor.
- Run #625 remains a failed earlier attempt caused by the missing `LOCALAPPDATA`; the correction is verified by Run #626.
- Hosted CI is not owner-local Windows/DSH verification. PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Windows bounded worker stdio supervisor — implementation slice

- Added `adapters/worker_backends/windows_worker_io.py`: concurrent stdout/stderr readers, chunked bounded stdin writer, EOF signaling by closing the parent stdin endpoint, independent stdout/stderr byte ceilings, and a wall-clock timeout.
- Limits: request ≤ 1 MiB; stdout ≤ 1 MiB; stderr ≤ 64 KiB; timeout 1–300,000 ms. Each stream is drained on its own thread so a full stderr pipe cannot deadlock stdout or stdin.
- On timeout, pipe I/O error, or output overflow, the supervisor terminates the Job Object, falls back to kill-on-close/direct process termination when needed, and requires the process handle to become signaled.
- The supervisor returns raw bounded stdout/stderr and exit code only; it does not parse worker protocol data or create CSD events.
- Updated the Windows process integration tests to use the supervisor for a bounded stdio round trip and to verify that stdout overflow terminates the worker.
- These tests are pending CI. Host-file/CSD-marker denial, network denial, child-process denial, and a dedicated timeout adversarial test remain unimplemented. No real adapter is enabled.


## Windows stdio supervisor Run #627 failure and process-exit wait correction

- Run #627 passed Ubuntu and the Windows stdout-overflow termination test. The normal Windows stdio round-trip exposed a timing assumption: stdout/stderr pipe EOF can arrive just before the process handle becomes signaled.
- The supervisor previously treated "all pipe threads reached EOF" plus "process not yet signaled on an immediate zero-time poll" as an I/O failure. This was too strict; it did not wait for process exit within the already-established deadline.
- Corrected the final phase to continue polling the process in short bounded intervals until it exits or the original wall-clock deadline expires. If the deadline expires, the Job Object is terminated and termination is confirmed before raising a timeout.
- A new CI run is required. Run #627 remains failed on Windows; its stdout-overflow test passed, but the normal round-trip test failed on this race.


## Windows bounded stdio supervisor hosted verification — Run #628

- Run #628 for tested code/test head `d43bed94e739c88f680078776fb670ffd5e5a2e8` completed with **Success** on both `ubuntu-latest` and `windows-latest`; both jobs passed all 38 steps.
- The Windows focused process suite passed:
  - bounded stdio round trip: worker input is written, stdin is closed, stdout/stderr are concurrently drained, process exit code is collected, and the expected output is returned;
  - stdout overflow: an infinite built-in command exceeds the configured 128-byte test limit and the supervisor terminates the worker Job Object; the process handle becomes signaled.
- Windows complete unittest discovery passed all **491 tests** (6 skipped, no failures). Ubuntu complete discovery and the full workflow also passed.
- Run #627 remains a failed earlier attempt. It exposed the pipe-EOF/process-exit timing race; Run #628 verifies the correction that waits for process termination until the same wall-clock deadline.
- This is hosted CI evidence only. It does not replace local Windows/DSH validation.
- Remaining sandbox proof: host secret/CSD marker denial, network denial, child-process denial, and a dedicated timeout adversarial test. No production WorkerExecutor or live SurfCore adapter is enabled.
- PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Windows adversarial sandbox tests added — pending CI

- Expanded `tests/test_worker_windows_process.py` with four AppContainer-internal probes:
  - read a host-user-temp secret marker and a repository-root CSD marker;
  - connect to a host-owned loopback TCP listener using `curl.exe`;
  - start a child `cmd.exe` while the Job Object active-process limit is one;
  - run a long built-in command and verify the stdio supervisor's timeout kills it.
- The tests use the actual AppContainer launch path, Job Object, and bounded stdio supervisor; they do not infer isolation from configuration flags alone.
- The new adversarial tests are **not yet run**. Do not claim filesystem/network/child-process/timeout isolation until Windows CI completes and the assertions pass.
- Loopback coverage is only one network case; private, link-local, metadata, and public destination attempts remain additional tests.


## Windows adversarial test Run #629 fixture correction

- Run #629 passed Ubuntu, loopback denial, child-process denial, timeout termination, and output-overflow termination on Windows.
- The host-file/CSD-marker test failed before its filesystem assertions because its `cmd.exe type` probe exited without reading the supervisor's stdin request; the writer then correctly received `ERROR_NO_DATA` (232) from the closed pipe.
- This is a test-fixture protocol mismatch, not evidence that the host files were readable. The supervisor intentionally treats an early stdin close as an I/O failure rather than silently accepting an unconsumed request.
- Updated command probes to consume one input line with `set /p` before running the target operation. The curl probe now uses `--data-binary @-` so it also consumes the request body.
- Run #629 remains failed on Windows due to this fixture error. A new run is required before marking the adversarial cases passed.


## Windows AppContainer adversarial suite hosted verification — Run #630

- Run #630 for tested code/test head `89e3f79965984f6d5872bd3b40787cccb89a826f` completed with **Success** on both Ubuntu and Windows; each matrix job passed all 38 steps.
- The focused Windows AppContainer suite passed the new adversarial cases:
  - a worker could not read the host-user-temp secret marker or repository-root CSD marker;
  - a worker could not connect to a host-owned loopback TCP listener;
  - a worker could not launch a child `cmd.exe` under the Job Object's active-process limit of one;
  - the worker timeout terminated the Job Object and the process handle became signaled;
  - the prior stdout-overflow termination test continued to pass;
  - the normal bounded stdin/stdout/stderr round trip continued to pass.
- Run #629 remains a failed earlier attempt. Its host-file test fixture exited before consuming stdin; Run #630 verifies the corrected fixture that reads the request line before attempting file access.
- Scope limitation: loopback denial is not exhaustive network proof. Private, link-local, cloud metadata, and public destinations still need explicit tests. Host-file marker tests cover two representative paths, not every possible host resource.
- This is hosted CI evidence only, not local Windows/DSH verification. No production WorkerExecutor or real platform adapter is enabled.
- PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Windows temp-write boundary test added — pending CI

- Added a positive/negative filesystem write test to the AppContainer integration suite.
- The worker must be able to create and read a file in its dedicated low-integrity temp working directory, while a write to a separate host-user temp directory must fail (the host checks that no file was created).
- This complements the existing host-secret/CSD-marker read denial tests. It is not yet verified; the next Windows CI run must pass before the write boundary is counted as tested.


## Windows temp write boundary hosted verification — Run #631

- Run #631 for tested code/test head `ccd838e03b6125a15dc64251f8d170d759fe7a7e` completed with **Success** on both Ubuntu and Windows; each matrix job passed all 38 steps.
- The focused Windows AppContainer suite now also proves the worker can create/read a file in its dedicated temp directory while an attempted write into a separate host-user temp directory leaves no file behind.
- Together with Run #630, the currently verified Windows adversarial cases cover:
  - read denial for a host-user-temp marker and repository-root CSD marker;
  - write denial to a separate host-user temp directory;
  - successful write within the dedicated Low Integrity temp directory;
  - denial of a host loopback TCP connection;
  - child-process creation blocked by Job Object active-process limit 1;
  - timeout and stdout-overflow termination with process exit confirmation;
  - normal bounded stdin/stdout/stderr exchange.
- Run #631 is hosted CI only, not local Windows/DSH validation. Private/link-local/metadata/public network destinations and broader filesystem probes remain outstanding. The Windows backend is not yet certified for untrusted production adapters.
- PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Windows Job Object kill-on-close adversarial test added — pending CI

- Added a test that launches a worker blocked on stdin, closes the Job Object handle while the process is still running, and requires the process handle to become signaled.
- This verifies the configured kill-on-close policy as an actual process behavior, not just a queried Job Object flag. It is pending the next Windows CI run.


## Windows Job Object kill-on-close behavior verified — Run #632

- Run #632 for tested code/test head `8c721e1fa5ac4f291c57dd59910547a9c8130fd1` completed successfully on Ubuntu and Windows; both matrix jobs passed all 38 steps.
- The Windows AppContainer test launched a worker that remained blocked waiting for stdin, closed the Job Object handle while the worker was still running, and verified that the worker process handle became signaled. This proves the configured kill-on-close behavior against a live process.
- Run #632 also retained all previously passing Windows adversarial tests: temp write boundary, host marker read denial, loopback denial, child-process limit, timeout, output overflow, and normal stdio.
- Hosted CI is not local Windows/DSH verification. Private/link-local/metadata/public network probes and broader filesystem coverage remain outstanding.
- PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Windows private-interface network denial test added — pending CI

- Added a second network denial test that discovers a private IPv4 address assigned to the Windows runner, starts a host TCP listener on that address, and first verifies the host can connect (positive control).
- The AppContainer worker then attempts the same connection using `curl.exe`; the test requires connection failure and confirms the host listener received no second connection.
- This supplements loopback denial with a real host-private-interface positive control. It is pending CI; public and metadata destinations remain separate coverage.


## Windows private-interface network denial verified — Run #633

- Run #633 for tested code/test head `9789377ca1d2e115a430cf7f1872c5290640835b` completed successfully on both Ubuntu and Windows; each matrix job passed all 38 steps.
- The new Windows private-network test found a private IPv4 address on the runner, started a TCP listener on that address, and first proved the host itself could connect. The AppContainer worker then attempted the same connection with `curl.exe`; it failed, and the server observed no second connection.
- This adds a positive-control-backed private-interface denial test to the previously passing loopback denial test. Link-local/cloud metadata and public destination attempts remain untested.
- Run #632 already verified Job Object kill-on-close against a live process; Run #631 verified the temp write boundary. These remain separate passing runs.
- Hosted CI only; no local Windows/DSH verification. PR #1 remains Draft/Open/Unmerged.


## Windows runtime ACL recursive hardening — implementation pending CI

- Code audit found the earlier runtime grant applied an inheritable ACE only to the runtime root directory. That does not prove existing files already present beneath it received access.
- Reworked `grant_runtime_read_execute` to enumerate the existing runtime tree, grant read/execute to each existing directory and file through a verified handle, set inheritable ACEs on directories for future descendants, and read each DACL back.
- Enumeration now rejects reparse points in the supplied root's ancestor chain and in every descendant; it does not follow symlinks/junctions. A hard ceiling of 100,000 entries prevents unbounded traversal.
- Added ACL tests with pre-existing nested directories/files and a Windows symlink/reparse-point rejection test. These tests are pending CI.


## Windows recursive runtime ACL hosted verification — Run #634

- Run #634 for tested head `700f4d017ae5e5351dcb1b369289ffde2a83576e` completed successfully on Ubuntu and Windows; both matrix jobs passed all 38 steps.
- The Windows ACL descriptor suite passed with a runtime tree containing pre-existing nested directories and files. The grant helper enumerated and applied/read back access for the existing objects instead of relying only on inherited ACEs at the root.
- The suite also includes a reparse-point rejection test; it skips only if the Windows runner cannot create a symlink. The workflow step passed, but the run log available to this checkpoint does not distinguish pass from conditional skip for that one case.
- This verifies ACL descriptor setup/read-back on hosted Windows, not yet that a copied runtime executable can launch under those ACLs. The next process integration test will execute a copied `cmd.exe` from a separately ACL-hardened runtime directory.
- PR #1 remains Draft/Open/Unmerged.


## Windows copied-runtime process test Run #635 fixture correction

- Run #635 verified that the copied `cmd.exe` in the separately ACL-hardened runtime directory could launch and execute commands; the runtime read/execute-only positive/negative write test passed.
- Two other tests failed because their context-manager destructuring still expected four yielded values after the helper began returning five (it now also returns the runtime directory path).
- The resulting fixture exception interrupted normal cleanup and left the copied executable locked, producing a secondary temporary-directory cleanup error. This is a test fixture mismatch; the process launch and runtime directory test passed.
- Updated the two stale tuple destructuring sites to accept the fifth value. Run #635 remains failed on Windows; a new run is required to verify cleanup and the full suite.


## Windows copied runtime executable and recursive ACL integration verified — Run #636

- Run #636 for tested head `1b062b27c36f830007e67206e34c46b67ee4f274` completed with **Success** on both Ubuntu and Windows; each matrix job passed all 38 steps.
- The Windows process integration helper now copies `cmd.exe` into a separate runtime directory, applies recursive read/execute ACLs to that directory and its existing executable, and launches the copied executable inside the AppContainer.
- The runtime read/execute-only test passed: the worker executed from the copied runtime directory, could not create a file there, and could still create a file in the separately Low-Integrity-labeled temp directory.
- All previously passing adversarial cases also passed, including host marker read denial, host temp write denial, loopback/private-interface network denial, child-process limit, timeout, output overflow, and Job Object kill-on-close.
- Run #635 remains a failed earlier fixture attempt caused by stale tuple unpacking; Run #636 verifies the correction and cleanup.
- Hosted CI only; no local Windows/DSH verification. Link-local/cloud metadata/public network attempts remain outstanding. PR #1 remains Draft/Open/Unmerged.


## Ephemeral AppContainer profile lifecycle — implementation pending CI

- Added `EphemeralAppContainerProfile`, which creates a uniquely named AppContainer profile for one worker invocation, obtains its SID and OS-managed `LOCALAPPDATA` path, and deletes that profile on close.
- Unlike the persistent CI profile helper, the ephemeral helper never reuses an existing profile. If creation or path validation fails, it attempts to delete the just-created profile before raising.
- The caller must close/terminate the worker process and release its process/job/pipe handles before closing the profile. This avoids cross-run AppContainer local-data persistence.
- Added Windows tests for unique names/SIDs, path existence, deletion, and closed-object behavior. The lifecycle tests are pending CI; the production executor does not use the helper yet.


## Ephemeral AppContainer profile lifecycle hosted verification — Run #637

- Run #637 for tested head `76f9b576b5490ba5392df6ec0a0e71a809302fb0` completed successfully on both Ubuntu and Windows; each matrix job passed all 38 steps.
- The Windows AppContainer layout suite verified that the ephemeral profile helper creates unique profile names and SIDs, returns an existing OS-managed LocalAppData folder, deletes the profile on close, removes the folder, and rejects re-entry after close.
- The process-launch integration suite and all previous Windows adversarial tests also passed.
- The current process integration fixture still uses the persistent CI profile; next it will be switched to the ephemeral owner so the full launch lifecycle proves profile deletion after process/job/pipe cleanup.
- Hosted CI only; no local Windows/DSH verification. PR #1 remains Draft/Open/Unmerged.


## Windows process integration switched to ephemeral profiles — pending CI

- Updated the Windows process test harness to create one unique AppContainer profile per worker session, use that profile's SID and LocalAppData path, and delete it after the process, Job Object, startup attributes, and pipes have been closed.
- This exercises profile lifecycle in the actual launch path rather than testing profile creation/deletion separately.
- The change is pending CI. A failed profile deletion must fail the test rather than leave a persistent per-run profile behind.


## Windows process launch with ephemeral profile verified — Run #638

- Run #638 for tested head `4de9553e89adf73c8100d831f1307b402d9b5216` completed successfully on Ubuntu and Windows; both matrix jobs passed all 38 steps.
- The Windows process integration now creates a unique AppContainer profile for every worker session, uses its SID and OS-managed LocalAppData path, and deletes the profile only after the process, Job Object, startup attributes, and pipes have been closed.
- The complete Windows process suite passed with this ephemeral lifecycle, including copied runtime execution, runtime write denial/temp write allowance, host file read/write denial, loopback/private network denial, child-process restriction, timeout, output overflow, and kill-on-close.
- This is still hosted CI, not local Windows/DSH verification. Public and metadata network probes remain outstanding. No production WorkerExecutor or live SurfCore adapter is enabled.
- PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Current next actions after Run #638

The Windows backend has a verified process launch and bounded stdio path, but it is not yet a production WorkerExecutor. Keep the following order:

1. Extend network denial probes to link-local/cloud metadata and public destinations using connection-only tests and host-side positive controls where available; do not send metadata HTTP requests or application payloads.
2. Exercise the actual Python runtime tree under recursive read/execute ACLs (not only the copied `cmd.exe` representative). Verify isolated interpreter flags, standard-library imports, explicit environment, and no writes into runtime.
3. Implement a host-owned `WindowsAppContainerWorkerExecutor` that fulfills the existing `WorkerExecutor` contract using ephemeral profiles, runtime ACLs, low-integrity temp, zero AppContainer capabilities, Job Object, explicit inherited pipes, bounded stdio, timeout, and strict response decoding. It must fail closed on any setup or cleanup failure.
4. Add adversarial checks for the real Python worker and rerun full Windows/Ubuntu CI.
5. Implement Linux Bubblewrap parity and its adversarial suite.
6. Only after both backends pass should live SurfCore QQ ingress be resumed; Bilibili remains later.

Current hard boundary: no production WorkerExecutor, no untrusted adapter execution, no live SurfCore connection, and no local Windows/DSH verification. PR #1 remains Draft/Open/Unmerged.


## AppContainer profile deletion retry hardening — pending CI

- Microsoft documents that a failed `DeleteAppContainerProfile` call leaves profile state indeterminate and recommends calling it again to complete deletion.
- Updated the ephemeral profile owner to retry deletion once after a failed HRESULT. It marks the profile closed only after a successful deletion; two failures raise and fail the worker cleanup path.
- Added unit tests for retry-success and fail-closed-after-two-failures behavior. Pending CI.


## AppContainer profile deletion retry verified — Run #639

- Run #639 for tested head `1a177d2ef73a5b32b0900fa115d922366d3f33be` completed successfully on both Windows and Ubuntu; each matrix job passed all 38 steps.
- The new unit tests verified that a failed `DeleteAppContainerProfile` HRESULT triggers one retry, that a successful retry completes cleanup, and that two failed attempts raise rather than falsely marking the profile closed.
- The Windows ephemeral profile layout and process integration tests also passed. The process tests continue to create a fresh profile per worker and delete it after all process/job/pipe handles close.
- Microsoft documents that failed profile deletion leaves state indeterminate and should be retried; see [DeleteAppContainerProfile](https://learn.microsoft.com/en-us/windows/win32/api/userenv/nf-userenv-deleteappcontainerprofile).
- This remains hosted CI only, not local Windows/DSH verification. The backend still has no production WorkerExecutor; full Python runtime and remaining network destination probes are outstanding.
- PR #1 remains **Draft**, **Open**, and **Unmerged**.


## Python runtime isolation probe added — pending CI

- Extended the Windows AppContainer process test harness to build a minimal copied CPython runtime in the dedicated read-only runtime directory: the base interpreter executable, top-level runtime DLLs, standard-library `Lib`, extension-module `DLLs`, and optional versioned stdlib zip/isolated-path file.
- Added a real Python worker probe launched with `-I -S -B`. It reads the bounded request from stdin; imports `json`, `pathlib`, `ssl`, and `sqlite3`; checks isolated/no-site/no-bytecode flags; checks that `sys.path` stays within the copied runtime; confirms a parent-only secret is absent; proves runtime writes fail while temp writes succeed.
- This is an integration test of the copied Python runtime under the existing AppContainer controls, not yet a production executor or a complete adapter protocol run. CI is pending.
- Added the Windows backend test files to the workflow's pull-request path filters so test-only changes also trigger the matrix.


## Run #640 — Python runtime test exposed AppContainer TEMP redirection

- Ubuntu completed successfully. Windows process integration failed only in the new Python runtime test; the other Windows process tests passed.
- The copied CPython 3.12 executable started inside the AppContainer and imported `json`, `pathlib`, `ssl`, and `sqlite3`. The traceback occurred when the probe tried to write to the process's `TEMP` path: Windows exposed an AppContainer-scoped path under the ephemeral profile, but that temp subdirectory had not yet been created.
- The failure is not evidence that Python or its native extensions cannot run. It revealed that the effective AppContainer `TEMP` path differs from the host-created scratch directory. The test must distinguish the explicitly ACL-granted host temp directory from the OS-managed per-AppContainer temp directory.
- Updated the probe to create and verify the OS-managed temp path, assert that it remains under the AppContainer's `LOCALAPPDATA`, and separately write to the explicitly provisioned temp directory. Also corrected the worker request CRLF comparison.
- The correction is pending Run #641; no Python-runtime integration pass is claimed yet.


## Python runtime AppContainer integration verified — Run #641

- Run #641 for tested head `2c1ac574647dbd61d8cbff256c5d2010e1fa8daa` completed successfully on Ubuntu and Windows; both matrix jobs passed all 38 steps.
- The Windows process suite successfully launched a copied CPython 3.12 runtime inside the AppContainer, imported standard-library modules and native extensions (`ssl`, `sqlite3`), and verified isolated mode (`-I`), no site initialization (`-S`), and no bytecode writes (`-B`).
- The probe verified the interpreter's `sys.path` remains within the copied runtime tree, a parent-only environment secret is absent, writes to the runtime tree are denied, the explicitly provisioned temp directory is writable, and the OS-managed AppContainer temp path is creatable and contained within that ephemeral profile's `LOCALAPPDATA`.
- Run #640 remains a failed first attempt: it exposed the AppContainer-scoped `TEMP` mapping and prompted the correction validated in Run #641. Do not count #640 as passing.
- This verifies a real copied Python runtime under the current low-level launcher harness. It does **not** yet implement the production `WindowsAppContainerWorkerExecutor` or run a real adapter protocol module.
- Next Windows gap: connection-only denial probes for link-local/cloud metadata and public destinations, using host-side positive controls. Then compose the low-level modules into the host-owned executor.
- Hosted CI only; no local Windows/DSH verification. Linux Bubblewrap and live SurfCore ingress remain unimplemented. PR #1 remains Draft/Open/Unmerged.


## Windows network isolation probes extended — pending CI

- Extended the copied-Python AppContainer probe with connection-only TCP checks to public `1.1.1.1:443` and link-local metadata `169.254.169.254:80`.
- Each destination is attempted from the host first. The worker only attempts destinations for which the host established a TCP connection, then immediately closes any connection; no HTTP request, metadata token request, or application payload is sent.
- The worker must fail to connect to every host-positive destination. The test logs which positive-control destinations were actually available; unavailable host routes are not counted as verified coverage.
- Run pending. Existing loopback and host-private-interface tests remain separate and previously passed in Run #640/#641.


## Run #642 — network-probe instrumentation fixture error

- Ubuntu passed. Windows failed in the Python process test before launching the worker because a diagnostic print was inserted before the local `host_targets` list was initialized.
- This was a test-harness ordering error, not an AppContainer/network-policy failure. The probe itself was not executed, so Run #642 provides no metadata/public network result.
- Corrected the diagnostic placement to print after the host-side positive-control scan. The network test still performs TCP handshakes only and sends no application or metadata request.
- Correction pending Run #643.


## Run #643 — Python runtime and network destination isolation verified

- Run #643 for tested head `d36c346ae0b4cc10cbed55814eadde74d74386a7` completed successfully on Ubuntu and Windows; both matrix jobs passed all 38 steps.
- The Windows Python integration test ran 13 tests (one platform-specific validation test skipped as expected); all executed tests passed.
- Host-side positive controls successfully established TCP connections to both public `1.1.1.1:443` and link-local metadata `169.254.169.254:80`. The copied Python worker attempted the same TCP handshakes and was denied to both. No HTTP request, metadata token request, or application payload was sent.
- Existing loopback and private-interface denial tests also passed. Thus the current AppContainer configuration has hosted-CI evidence for loopback, private-interface, link-local metadata, and public network denial.
- Run #642 was a failed test-instrumentation attempt (diagnostic print before variable initialization); Run #643 verifies the correction. Run #640 was the earlier TEMP-directory fixture failure; Run #641 verifies its correction.
- **New contract gap found during pre-executor audit:** `ObservationRequest` and `WorkerRequest` currently carry request/target/modality metadata only. The worker-isolation design says the trusted host supplies already-fetched DTO bytes, but no payload field/path exists in the current request contract. A production executor must not be built until this is addressed explicitly.
- Next: design and implement bounded, digest-verified host-to-worker DTO input; then compose the low-level Windows modules into `WindowsAppContainerWorkerExecutor`. Linux Bubblewrap remains after Windows production executor/adversarial acceptance. No local Windows/DSH verification; no live SurfCore ingress. PR #1 remains Draft/Open/Unmerged.


## Worker protocol v2 — bounded host-to-worker DTO input added

- Extended ObservationRequest with immutable `input_payload` bytes, bounded to 512 KiB. Empty payload remains representable for metadata-only operations.
- Bumped Worker protocol to version 2. Requests now include canonical base64 input bytes and a lowercase SHA-256 digest; decoding enforces exact fields, canonical base64, digest equality, and the 512 KiB limit before the request reaches a worker.
- WorkerHost passes the payload through unchanged to the serialized WorkerRequest. The worker still receives no source credentials and must not fetch its own input.
- Added tests for payload round-trip, deterministic encoding, invalid base64, digest tampering, oversize rejection, ObservationRequest bounds, and WorkerHost payload propagation.
- This closes the earlier design/code mismatch about DTO transport. It does not implement a SurfCore ingress client, a production WorkerExecutor, or real adapter execution. CI pending.


## Run #644 — ObservationRequest payload field missing in first protocol-v2 integration

- Ubuntu failed in the new ObservationRequest contract test because the first committed contract blob contained the validation logic but omitted the dataclass field declaration. The resulting constructor rejected the input_payload keyword.
- The protocol and WorkerHost code already referenced the payload field. This was a code assembly omission, not a design rejection.
- Corrected the contract source from the reviewed payload-enabled version and centralized the 512 KiB limit as MAX_OBSERVATION_INPUT_BYTES. The corrected commit is pending CI.


## Run #645 — Worker protocol v2 host-to-worker payload path verified

- Run #645 tested head `16e027b89e60717040e54e273b1d2f8cd6a01fe8` and completed successfully on both `ubuntu-latest` and `windows-latest`; both matrix jobs passed.
- The protocol-v2 request now carries immutable host-supplied input bytes (maximum 512 KiB) as canonical base64 plus SHA-256. Decoder validation enforces exact message fields, canonical base64, payload length, and digest equality.
- `ObservationRequest` now declares the immutable `input_payload` field and shares its size bound through `MAX_OBSERVATION_INPUT_BYTES`. `WorkerHost.observe()` forwards those bytes unchanged into the versioned request envelope.
- Run #644 is retained as a failed assembly attempt: it caught the missing dataclass field. Run #645 verifies the corrected contract.
- Current implementation boundary: no production Windows `WorkerExecutor` yet. Low-level AppContainer profile, ACL, process, Job Object, startup handle allowlist, pipes, bounded stdio, and Python runtime/network tests exist, but they are not composed into one executor. There is also no worker-side adapter dispatch/entrypoint yet.
- Next implementation work: define a trusted, host-owned worker runtime bundle and fixed worker entrypoint/adapter allowlist; then compose the Windows executor around the existing low-level primitives. The worker must only process host-supplied DTO bytes, must not import arbitrary paths from the host, and must not receive credentials or network access.
- Linux Bubblewrap remains after the Windows production executor and adversarial acceptance suite. No local Windows/DSH verification; no live SurfCore ingress. PR #1 remains Draft/Open/Unmerged.


## Worker runtime bundle and fixed dispatch design — 2026-11-18

- Added docs/design/worker-runtime-bundle-v1.md as the design gate before composing the production Windows executor.
- The document specifies a host-owned immutable runtime bundle, manifest/digest verification, no reparse points/path traversal, fixed Python entrypoint, static adapter ID/version/operation allowlist, and per-invocation runtime staging.
- It records a second integration gap: protocol-v2 WorkerResponse has no result metadata, but SurfCore QQ batch mapping needs to return proposed_cursor. A dedicated bounded/typed metadata contract is required; cursor values must not be hidden in evidence or warnings.
- This is a design artifact only. No runtime bundle verifier, worker entrypoint, metadata protocol, production executor, Linux backend, or live SurfCore connection has been implemented.


## Worker protocol v3 — bounded result metadata added; CI pending

- Bumped the strict worker request/response envelope version from 2 to 3. Request payload transport remains unchanged: host-supplied bytes, 512 KiB cap, canonical base64 and SHA-256 validation.
- Added exact response field result_metadata. It is a bounded immutable scalar map: at most 16 entries, bounded keys and strings, and values limited to string, signed 64-bit integer, boolean, or null. Nested objects/arrays and unknown response fields remain rejected.
- Added WorkerHost.observe_with_metadata(), returning a WorkerHostResult containing the already-validated ObservationResult plus immutable metadata. Existing WorkerHost.observe() remains backward-compatible at the Python API level and returns only the ObservationResult.
- Added tests for metadata round-trip, bounds/rejection, and host propagation. This is generic transport validation only; the SurfCore QQ adapter still needs an exact host-side validator binding stream_ref/after_cursor/proposed_cursor to the request checkpoint.
- CI pending. No production Windows executor or worker-side entrypoint yet.


## Run #646 — protocol-v3 result metadata first CI attempt failed; corrected

- Run #646 caught two implementation/test defects in the new metadata field:
  1. The response encoder emitted result_metadata, but the strict response decoder's exact-key allowlist had not yet been updated, so valid round-trip responses were rejected.
  2. One test fixture used a literal backslash-n sequence instead of an actual newline when checking control-character rejection.
- The host API and metadata value bounds were not the cause. Corrected the decoder's exact response key set and the test fixture. Run #647 is required to verify the correction.
- The Windows job was still running when the Ubuntu failure was first inspected; do not count Run #646 as passing.


## SurfCore QQ cursor metadata validator added — CI pending

- Added a host-side typed validator for the exact QQ result metadata shape: stream_ref, after_cursor, proposed_cursor.
- The validator binds stream_ref to the host's expected stream, requires after_cursor to equal the checkpoint used for the request, rejects booleans/negative/backward cursors, and rejects missing/unknown/duplicate fields.
- It returns an immutable SurfCoreQQResultMetadata value. It does not persist cursors or submit events to CSD; the caller must first durably accept all returned observations.
- Added unit tests for valid metadata, empty-page cursor advance, stream/checkpoint mismatch, invalid cursor types/ranges, unknown fields, and duplicate keys.
- This validator is a building block only. It is not yet wired into a live QQ adapter or production Windows executor. Protocol v3 CI Run #646 failed on an exact-key decoder omission and one test fixture; those corrections are in Run #647. The QQ metadata validator is being added as the next CI slice.


## Protocol v3 and QQ metadata validation — current CI checkpoint

- Run #647 completed successfully on Ubuntu and Windows, validating the corrected protocol-v3 exact response schema and bounded scalar result_metadata round-trip.
- The SurfCore QQ metadata validator and its unit tests have been added. A workflow audit found that the new test file was not yet explicitly invoked by the matrix workflow; the workflow now includes both a path trigger and a dedicated test step.
- Run #648 was triggered before that workflow wiring change and therefore does not yet execute the new SurfCore metadata test. Run #649 will validate the complete slice.
- No production executor, worker entrypoint, bundle verifier, live QQ connection, or local Windows/DSH test exists yet.


## Protocol v3 and SurfCore QQ cursor metadata validation verified — Run #649

- Run #647 completed successfully on Ubuntu and Windows. It verifies the protocol-v3 response exact-key schema, bounded scalar result_metadata round-trip, and WorkerHost.observe_with_metadata() propagation.
- Run #648 completed successfully on Ubuntu and Windows; its full test discovery included and passed all six SurfCore QQ metadata validator tests. The dedicated workflow step and path filter were then added so this focused suite is visible in every relevant matrix run.
- Run #649 completed successfully on Ubuntu and Windows after the workflow gained a dedicated SurfCore worker result metadata test step. The Windows full test discovery ran 516 tests successfully (6 expected platform-specific skips); the Ubuntu matrix job also passed all workflow steps. Both the dedicated test step and full discovery passed.
- The QQ metadata validator enforces exact stream_ref/after_cursor/proposed_cursor fields, binds the first two to host-supplied checkpoint values, rejects bool/negative/backward cursors, and returns an immutable typed value. It does not persist the cursor.
- The protocol metadata transport is generic; the QQ-specific validator is the host-side semantic check. The caller still must durably submit all evidence/events to CSD before persisting proposed_cursor.
- Documentation reconciliation commit follows this entry; the current branch head is verified separately at the end of this work session. PR #1 remains Draft/Open/Unmerged.
- Next: implement the host-owned runtime bundle manifest verifier and immutable staging primitives, then the fixed worker entrypoint and WindowsAppContainerWorkerExecutor. Linux Bubblewrap remains after Windows acceptance. No local Windows/DSH verification and no live SurfCore ingress.


## Runtime bundle manifest verifier added — CI pending

- Added adapters/worker_backends/runtime_bundle.py: exact-schema bounded manifest parser, canonical relative POSIX paths, sorted/unique file entries, file/total size limits, SHA-256 format validation, exact adapter binding schema, fixed dispatch-key identifier validation, and mandatory interpreter/entrypoint membership.
- Added on-disk verification: exact file set (no unlisted files), regular-file-only checks, symlink/reparse-point rejection, file size and SHA-256 verification, and before/open/after file identity checks.
- Added tests covering valid bundles, duplicate JSON keys, unknown fields, path traversal/absolute/backslash paths, unsorted/duplicate paths, missing entrypoint, invalid dispatch keys, invalid sizes/digests, tampering, extra files, symlinks, and missing/oversized manifests.
- The verifier deliberately does not stage files or launch processes. The source bundle directory must be host-owned and protected from untrusted concurrent writers; a separate staging implementation is still required.
- Added a dedicated workflow path trigger and Ubuntu/Windows test step. CI pending.


## Runtime bundle manifest verifier passed — Run #650

- Run #650 for tested code head e1c345b99e8c104eb1bae0a019fc0c14bd386a1a completed successfully on Ubuntu and Windows.
- The dedicated worker runtime bundle manifest test step passed on both platforms. Full test discovery also passed on Windows.
- Verified behavior includes exact manifest schema, duplicate-key rejection, canonical relative path rules, sorted/unique manifest entries, adapter dispatch key syntax, file/total size limits, SHA-256 metadata, exact on-disk file-set checks, reparse/symlink rejection, and file tamper detection.
- This is manifest parsing and source-bundle verification only. No staging/copy-to-per-run runtime tree, ACL application, fixed worker entrypoint, or production executor exists yet.
- Next: implement a separate per-invocation staging primitive that copies only manifest-listed files, rechecks source bytes during copy, creates files exclusively beneath a new host-controlled directory, and verifies staged digests before ACL hardening.


## Per-invocation runtime staging added — CI pending

- Extended runtime_bundle.py with stage_runtime_bundle(): it revalidates the source bundle, creates a new per-run destination exclusively, copies only manifest-listed files, opens source files without following links where supported, verifies source identity/metadata during copy, hashes bytes while copying, fsyncs destination files, reads back and verifies destination digests, and checks the staged file set exactly matches the manifest.
- Added cleanup_staged_runtime(), which recursively removes only regular files/directories and refuses symlinks/reparse points rather than following them.
- Staging rejects existing destinations and source/destination overlap. It does not copy bundle-manifest.json into the worker runtime.
- Added tests for exact staging, copied bytes, interpreter/entrypoint paths, cleanup, existing destination, post-verification source tampering, and destination-inside-source rejection.
- Important boundary: staged runtime still requires AppContainer read/execute ACL application and verification before launch. No executor is composed yet. CI pending.


## Per-invocation runtime staging passed — Run #651

- Run #651 for tested code head 9a2a48bd392c22f412d7a20b5b4575fbae23abb4 completed successfully on Ubuntu and Windows.
- The runtime bundle manifest/staging test step passed on both platforms, and full Windows test discovery passed.
- Staging tests verify that only manifest-listed files are copied, destination bytes match the manifest, interpreter/entrypoint paths resolve inside the staged tree, the bundle manifest itself is not copied into the worker runtime, cleanup removes the staged tree, existing destinations are rejected, post-verification source tampering is detected, and source/destination overlap is rejected.
- The staged runtime is still not launchable until AppContainer read/execute ACLs are applied and verified. The executor, worker entrypoint/static dispatch, and protocol evidence serializer are not yet implemented.
- Current branch head before the next docs-only reconciliation: 9a2a48bd392c22f412d7a20b5b4575fbae23abb4. PR #1 remains Draft/Open/Unmerged.
- Next audit: reconcile the current ObservationEvidence provenance fields with the strict worker response schema before writing the worker entrypoint. The SurfCore mapper now includes provenance fields that may not yet be representable by the protocol.



## Worker protocol v4 — complete ObservationEvidence provenance transport (CI pending)

- Audited the strict worker response evidence schema against the current ObservationEvidence dataclass and SurfCore mapping implementation.
- Found that protocol v3 omitted context_kind/context_ref, actor_ref/actor_role, parent_ref, content_language, source_sequence, and historical. SurfCore mapping already populates several of these fields, so the worker boundary would have silently lost provenance or rejected a future exact schema.
- Bumped the wire protocol to v4 because the strict evidence object schema changed. The worker evidence allowlist and reconstruction path now require and restore all provenance fields, including nullable values and explicit historical=false.
- Added tests for a complete provenance round-trip and rejection of invalid context pairing, malformed language tags, boolean source_sequence, and non-boolean historical values.
- The existing evidence dataclass remains the authority for semantic validation; external evidence must remain untrusted and its content digest is still recomputed/verified.
- Code commits: f42f7905736fd2b338887428a71182ce34a53b78 and 13f534e5999741061168cc0a6da7806775fd737e. CI result not yet confirmed. Do not treat protocol v4 as accepted until Ubuntu and Windows matrix plus full discovery pass.
- Next: inspect CI result, reconcile protocol version references in worker design documentation, then continue the fixed worker entrypoint/static dispatch and Windows executor design.



## Protocol v4 serializer symmetry added — CI pending

- Added `observation_evidence_to_wire()` as the canonical worker-side serializer for validated ObservationEvidence objects. It emits every v4 evidence field explicitly, including nullable provenance fields, coverage arrays, and mandatory untrusted state.
- Added a symmetry regression: decode wire evidence into the typed contract, serialize it back, and assert the complete v4 wire object is preserved exactly.
- Protocol v4 now has both directions: strict worker response reconstruction on the host and a canonical typed evidence serializer for the worker entrypoint.
- Latest branch head: `a0d0f0702474c00b6a69e7e6647aa6ec7a65adf4`.
- The available workflow-run and combined-status lookups currently return no run/status for this revision. Hosted CI is therefore **not yet verified**; no green result is claimed. The workflow has a push path filter for both modified files and a PR path filter for the protocol test.
- PR #1 was rechecked and remains Draft, Open, and Unmerged.
- Next: obtain the Ubuntu/Windows CI result. Only after the v4 contract is green should implementation proceed to the fixed worker entrypoint and static dispatch.



## Worker protocol v4 CI repair and fixed entrypoint slice (2026-11-18)

- Hosted CI #656 for commit `4d0421625a906fdd624068fbaa1a3bf064db62a2` completed successfully on Ubuntu and Windows after updating the WorkerHost evidence fixture with all eight required v4 provenance fields. This confirms the previous v4 implementation plus WorkerHost compatibility on both CI operating systems.
- The earlier CI #652–#655 failures were caused by that stale WorkerHost fixture; protocol-specific tests themselves had passed. The failure was diagnosed from both OS job logs, not inferred.
- Added `adapters/worker_entrypoint.py`: one-request offline worker loop, strict protocol-v4 decode/encode, bounded input/output, duplicate-key and non-standard-JSON rejection, stable failed response for invalid adapter input, and an explicit static dispatch table. No dynamic imports, module paths, eval, shell, or network client.
- Added fixed SurfCore QQ batch dispatch. It validates the versioned batch via the existing mapper, binds request target to stream_ref, emits complete provenance-bearing untrusted evidence, and returns proposed cursor metadata without persisting any cursor.
- Added `tests/test_worker_entrypoint.py` covering valid provenance round-trip, empty batches, malformed input, target mismatch, fixed dispatch allowlisting, adapter identity binding, and duplicate JSON keys.
- Added the entrypoint test as an explicit CI step and included its path in push/PR filters.
- Run #657 for entrypoint commit `78565bc59edc1a49e74ab125fd5cf307a8ad3eb2` was in progress at the last status check; it includes the full test-discovery step, which discovers the new test module. A subsequent workflow update adds an explicit entrypoint test step; wait for that run before calling the entrypoint verified.
- No production Windows executor has been composed yet. The current Windows modules remain low-level pieces; do not enable third-party adapters. Next: finish entrypoint CI, then define and test the host-side executor lifecycle, especially bundle-to-dispatch binding, protected staging roots, profile/temp cleanup, and termination/pipe cleanup guarantees.


## Fixed Worker entrypoint verified; CI and documentation reconciled (2026-11-18)

- Run #656 passed Ubuntu and Windows for the protocol-v4 WorkerHost fixture repair.
- Run #661 passed Ubuntu and Windows for the initial fixed Worker entrypoint/static SurfCore QQ dispatch slice.
- Added isolated-mode startup coverage for `python -I -S -B`. The source-tree and staged-bundle layouts now resolve the pinned application root without relying on Python's script-directory injection.
- Run #663 passed Ubuntu and Windows for the isolated-mode application-root correction.
- Run #664 passed Ubuntu and Windows for commit `a352e44de6243e2998bb480231c7d968d44050a6`; the dedicated Worker entrypoint test step and complete test discovery both passed on both operating systems.
- Reconciled the PR workflow path filters so changes to the Worker entrypoint, protocol, runtime bundle, SurfCore mapping/result validator, host, and Windows backend tests trigger the matrix. Previously the pull-request path list was incomplete and contained duplicated/messily separated entries.
- Current branch head after workflow path-filter reconciliation: `11e22333d63c0df16c5a41835598f3174a1518e3`. The workflow-only commit will trigger a fresh matrix; await that result.
- PR #1 remains Draft/Open/Unmerged. No local Windows/DSH verification or live QQ/Bilibili connection has occurred.
- Fixed entrypoint status: implemented and CI-tested as an isolated Python process, but not yet launched through the production Windows AppContainer lifecycle. The current static binding supports only SurfCore QQ text batches. No other platform adapter is enabled.
- Next implementation gate: define a typed, fail-closed Windows executor orchestration API that binds the verified manifest's exact interpreter, entrypoint, and dispatch key to the fixed launch spec; then add lifecycle tests with injected OS-boundary fakes before wiring real Windows handles. Do not yet call the sandbox production-ready.


## Windows launch-plan slice added; hosted CI runner allocation issue (2026-11-18)

- The workflow-only Run #665 failed on both matrix jobs before runner allocation: both job records had runner_id 0 and no steps; GitHub exposed no downloadable job logs. Re-running failed jobs produced the same pre-run failure. This is not evidence of a Python test failure.
- Runs #666 and #667, triggered by the launch-plan code and runtime-bundle documentation commits, showed the same immediate pre-run failure on both OS jobs (no steps / no runner assignment). The reason is not exposed by the available GitHub Actions job/log APIs; treat hosted verification as blocked/unknown rather than claiming a code regression or success.
- Added `adapters/worker_backends/windows_launch_plan.py`. It derives interpreter, entrypoint, working directory, fixed `-I -S -B` arguments, and dispatch key exclusively from a host-compiled allowlist plus the staged bundle manifest. The current allowlist contains only `surfcore.qq.readonly@0.1.0 / observe_batch`.
- The launch-plan builder rejects unapproved adapter identities, manifest binding drift, unsupported Python implementation/version series, unexpected interpreter/entrypoint paths, staged metadata mismatch, and symlink/reparse points along the selected staged paths.
- Added `tests/test_worker_windows_launch_plan.py` for the fixed command line, rejected adapter/version/operation, manifest dispatch-key tampering, unsupported Python version, symlinked interpreter, and staged-path metadata escape.
- Added the new test as a dedicated CI step and to both push and pull-request path filters.
- Corrected the runtime_bundle.py module description: it now accurately states that manifest verification and per-invocation staging exist, while ACL application and process launch do not.
- Latest known successful full matrix remains Run #664 (entrypoint + isolated Python mode). The launch-plan slice and the workflow-filter changes are **not yet CI-verified** because the latest workflow jobs did not acquire runners.
- PR #1 remains Draft/Open/Unmerged. No local Windows/DSH execution or live platform connection has been performed.
- Next: restore a usable hosted CI run or obtain runner-allocation diagnostics; then validate this launch-plan slice. Only after that should the native executor orchestrator be composed. The executor must concurrently drain bounded stdout/stderr, bound stdin, enforce timeout through Job Object termination, validate host response and adapter-specific cursor metadata, and surface cleanup failures.


## Launch-plan hardening: staged bytes rechecked at plan time (2026-11-18)

- Added `verify_staged_runtime()` to recheck the exact staged file set, regular-file status, every manifest size/SHA-256 digest, and executable metadata immediately before a launch plan is created. This closes the gap between initial staging verification and later ACL/launch preparation.
- `build_windows_worker_launch_plan()` now invokes that verifier before accepting the staged tree. The launch plan remains constrained to the compiled SurfCore QQ binding, CPython 3.12.x, fixed interpreter/entrypoint paths, and fixed `-I -S -B` arguments.
- Added a regression test that tampers with the staged entrypoint after staging and confirms plan construction rejects it.
- CI Runs #668–#671 all failed before runner allocation, with both matrix jobs reporting no steps and runner_id 0; job logs were unavailable. This repeats the #665 pre-run failure and leaves launch-plan tests unverified. The last successful matrix remains #664, which predates the launch-plan code.
- Do not interpret the empty-job failures as test assertion failures. Also do not claim the new launch-plan code is green until a runner actually executes the dedicated step and full discovery.
- The PR path filter includes `tests/test_worker_windows_launch_plan.py` and the workflow has a dedicated step.
- Next: resolve GitHub Actions runner allocation/availability or obtain an actionable diagnostic. Once the launch-plan slice has a real green matrix, continue with bounded Windows stdio and then the production lifecycle coordinator.


- Follow-up Run #672 for the staged-byte re-verification regression also failed before runner allocation on both Ubuntu and Windows (no steps/no runner assignment/no downloadable logs). This confirms the launch-plan slice still has no executable CI result; do not infer test success from earlier Run #664.


## Worker package provenance and host/worker mapping boundary (2026-11-19)

- Audit found that the Worker entrypoint previously called `map_surfcore_qq_batch()`, whose legacy host-oriented return type constructed `CognitiveEvent` values and imported `adapters.csd_mapping` / `core.csd.cognitive`. The Worker ignored those events and independently rebuilt evidence, creating an unnecessary CSD dependency inside the sandbox package.
- Added `validate_surfcore_qq_batch()` and `SurfCoreQQObservationBatch`. This worker-safe path validates the same QQ batch/cursor/record invariants and returns only untrusted `ObservationEvidence`.
- Moved CSD event conversion imports into host-only functions and retained the old `map_surfcore_qq_batch()` compatibility helper for existing host tests/callers. The fixed Worker entrypoint now consumes only the worker-safe evidence batch.
- Added tests for the evidence-only batch contract and a clean isolated Python import proving the worker-safe mapping import does not load `core.csd.cognitive` or `adapters.csd_mapping`.
- Added `TrustedRuntimeBundle` and `load_trusted_runtime_bundle()`: the exact raw manifest bytes must match a host-supplied SHA-256 pin before the package is accepted as trusted. `stage_runtime_bundle()` carries the pin into `StagedRuntimeBundle`; `build_windows_worker_launch_plan()` rejects staged packages without it and exposes the digest in the plan.
- Added tests showing that internal file hashes alone accept a self-consistent replacement package, while the independent host pin rejects it. Launch-plan tests now require the pinned bundle path and explicitly reject unpinned staging.
- This is a manifest pin, not a signature system. The digest must be provisioned through trusted host configuration, and the source bundle directory must be protected from untrusted writes.
- No deterministic package builder exists yet. The next package slice must include the reviewed dependency closure for `worker_entrypoint.py`, CPython 3.12 runtime layout for isolated startup, sorted file hashes, canonical manifest output, and a reproducible build/test procedure.
- Runs #673–#685 continued to fail before runner allocation on both OS jobs (no steps/no runner assignment). The above code/tests are therefore pending CI; the last confirmed green remains Run #664.


## Deterministic Worker runtime package builder (2026-11-19)

- Added `adapters/worker_backends/runtime_bundle_builder.py` and CLI entrypoint:
  `python -m adapters.worker_backends.runtime_bundle_builder --python-runtime-root <CPython-3.12-root> --output-root <new-bundle-directory>`
- The CLI probes the supplied interpreter using isolated `-I -S -B` flags and requires CPython 3.12.x before building.
- The builder copies only the reviewed Worker source closure (entrypoint, protocol, observation contract, SurfCore mapper/result validator) plus the CPython runtime executable, runtime DLLs, `DLLs`, and `Lib`.
- It excludes `site-packages`, Python test trees, `__pycache__`, and bytecode. If `python312._pth` exists, only a narrow relative-path allowlist is accepted.
- It emits a sorted canonical manifest with per-file size/SHA-256 and the single host-compiled SurfCore QQ read-only dispatch binding, verifies the output with the existing bundle loader, and prints the manifest digest for trusted host configuration.
- Added synthetic builder tests for deterministic output, fixed dependency closure, exclusion of ambient packages/tests, invalid Python versions, unsafe `._pth` directives, symlink rejection, and host-pin loading.
- Aligned push and pull-request workflow path filters and added a dedicated builder test step.
- This builder has not been CI-verified because Runs #686–#688 failed before runner allocation; no real Windows CPython 3.12 package has been built or executed. The builder's synthetic tests do not prove the generated runtime launches on Windows.


- Follow-up hardening: the builder now normalizes a copied `python312._pth` to the exact relative search paths `python312.zip` (when present), `.`, `DLLs`, and `Lib`; it never enables `import site`. The synthetic builder test asserts this layout.
- Run #690, which included the isolated Python search-path normalization, again failed before runner allocation on both OS jobs (no steps and no useful logs). Builder code/tests remain unverified.


## Host-pin binding hardening (2026-11-19)

- The typed runtime manifest now has one canonical UTF-8 JSON encoding helper.
- `load_trusted_runtime_bundle()` rejects non-canonical manifest bytes even when a matching digest is supplied.
- `stage_runtime_bundle()` verifies that a `TrustedRuntimeBundle` wrapper's digest actually matches its typed manifest before staging.
- `verify_staged_runtime()` recomputes the canonical manifest digest and checks it against the carried host pin before checking staged files. This prevents a modified in-memory staged manifest from retaining an unrelated old pin.
- Added tests for forged trusted wrappers, non-canonical manifests, staged manifest mutation, and the separate policy checks for host allowlist and CPython version.
- Runs #692–#695 again failed before runner allocation on both OS jobs; no test steps ran. These changes remain CI-unverified.


- Retried Run #695 (attempt 2) after confirming both original jobs had `runner_id=0` and `steps=[]`. The retry failed identically: both Windows and Ubuntu jobs again had no assigned runner and no executed steps. This further supports treating the CI status as a GitHub runner-allocation/dispatch failure of unknown cause, not a code-test failure.


## Worker stdio termination and cleanup hardening — 2026-11-19

- Audited the existing bounded stdio supervisor before composing the production Windows executor.
- Fixed a fail-closed gap in `windows_worker_io.py`: failures from Job Object termination, kill-on-close fallback, process wait, and final thread cleanup are no longer silently discarded. If the worker's termination cannot be confirmed, the supervisor raises `WorkerTerminationError` with the primary I/O failure and cleanup failure context.
- The last-resort `TerminateProcess` return value is now checked; a failed call is accepted only if a subsequent wait confirms that the process exited.
- Moved thread startup inside the protected lifecycle and track only successfully started threads, so a partial thread-start failure cannot cause an invalid join of an unstarted thread.
- Added platform-neutral unit tests for successful Job termination, kill-on-close fallback, failed fallback-close reporting, and wait failure reporting. Added the test to both push and pull-request path filters and a dedicated CI step.
- Commits: `37424e13d6bdcdd769d0bd7e415cfd819a167613`, `28aae2695fbcef7f3e71da33ae20c8b8da1039be`, `ad0dc784dc7b7879eed47cc8620742e848bc791b`.
- These changes are not yet CI-verified. The test covers lifecycle decision/error propagation with fakes; it does not replace native Windows pipe/Job Object integration testing.
- Next: audit native handle close semantics and design the host-owned Windows executor coordinator with explicit ownership/cleanup ordering. Keep AppContainer and third-party adapter execution disabled until the complete coordinator passes Windows CI and real Windows runtime-bundle launch verification.


## Native Worker handle cleanup made retryable — 2026-11-19

- Audited the close paths for the Job Object, worker process, and six anonymous-pipe handles.
- Fixed ownership loss on failed `CloseHandle`: Job Object and process owners now clear their handle field only after native close succeeds.
- Pipe cleanup now attempts every owned endpoint, clears each endpoint only after its close succeeds, retains failed handles for a later retry, and marks the pipe set closed only when every handle is released.
- Added platform-neutral fake-handle tests for failed-close retention and successful retry, including partial pipe-set cleanup. Added the test to both workflow path filters and a dedicated CI step.
- Commits: `94e26840cc331c7b11ee70829d5c2f08f51b1deb`, `ef060b0c08db64f9326233c5c697fba13766408f`, `6336b48ecd43f03df7516b3a1ba555de593936ef`, `c1bad981b5d8d5b3fec86f4691fa32974f81002d`, `a7f734d5dd0bca5eac333d5d5f58612c84603957`.
- CI remains unverified while GitHub Actions jobs fail before runner assignment. These tests exercise ownership-state transitions with fake handles; native Windows handle behavior still requires Windows CI.
- Next: design the executor coordinator around explicit resource ownership and deterministic reverse-order cleanup. Do not treat the current low-level modules as a production executor.

- Portability follow-up: the fake-handle test now creates the Windows-only `ctypes.get_last_error` symbol when running on non-Windows CI; commit `6fc597d3c8a980498a9169d3c6cf06fdff649e2b`.


## AppContainer per-run directory ancestry correction — 2026-11-19

- Reconciled the Windows integration-test fixture with its own assertion that `TEMP` must be inside the AppContainer `LOCALAPPDATA` tree.
- The fixture previously created worker temp and runtime directories under `Windows\\Temp`, while the worker probe explicitly expected `TEMP` to be within the ephemeral profile's LocalAppData. It now creates both isolated per-run trees beneath the newly created AppContainer profile directory, then applies separate read/execute and read/write/Low-Integrity ACL policies.
- This also makes ancestor traversal part of the actual Windows integration test rather than relying on ambient access to a system temp directory.
- Commit: `d61b004392d507c1c9886ed73455cc1d9f7f1f2a`.
- This is a test-fixture correction only; it has not run on a Windows host yet because hosted Actions jobs are still failing before runner assignment. The native test must pass before the directory layout is accepted.


## Additional native resource cleanup audit — 2026-11-19

- Extended retryable cleanup semantics to ACL object handles and the SID buffer retained by `EmptyAppContainerCapabilities`. A failed `CloseHandle` or `LocalFree` now leaves the ownership field intact and raises instead of silently marking the resource closed.
- Hardened the failed `CreateProcessW` startup path: after worker termination is confirmed, both thread and process handles are attempted even if one close fails; failed handles remain recorded in the native process-information structure. The cleanup helper is covered by platform-neutral retry tests.
- Commits: `82eeb64c9dc8df39df49c2b87de9beb669cbe64a`, `9dfcda7b2f5b4b06bc17b9bd800dd6a646558fc9`, `897e7896444f108065f236bfe8f688d188563e55`, `4fd1865db6b5f5c428a3fef9e12dfdff78b50541`, `8142e204d46bff6ea427206e64a57cea50ac6e11`, `6cf14131cda24da8598175128d0bcb27bbcde1c7`, `ecdf787766f2f4596b61569fbe72ffa685acbf5e`.
- These cleanup changes remain CI-unverified because Actions has not assigned runners. The test suite uses fake native handles for retry semantics; actual Windows API behavior still needs Windows integration coverage.


## Current checkpoint after Windows lifecycle audit — 2026-11-19

- Current branch head before this documentation checkpoint: `b262a72265c513ebf2b1d1f65dee2c3d72faab22`.
- The most recent workflow runs #698–#710 all failed before runner allocation. Latest Run #710 jobs again report `runner_id=0`, empty `runner_name`, and zero executed steps on both Ubuntu and Windows. This is not a test failure and provides no pass/fail evidence for the new lifecycle changes.
- The cleanup tests are wired into both workflow path filters and the explicit matrix steps. The AppContainer process integration test also now creates runtime/temp directories beneath the ephemeral profile LocalAppData root, resolving the fixture's previous contradictory path assertion.
- The code/test changes since Run #664 remain unverified. Do not build or enable a production executor based on synthetic tests alone.
- Next gate: regain an actual hosted CI execution, review all new failures (if any) from executed steps, then run the native Windows AppContainer process suite. Only after those gates should the Windows executor coordinator be implemented and tested with strict reverse-order cleanup and an explicit quarantine path for any process whose termination cannot be confirmed.
- PR #1 remains Draft, Open, and Unmerged.


## Handoff checkpoint — 2026-11-19 (verified branch state)

- Verified current branch head before handoff docs: `165c0da4dcf2e7438643b176b123dba1ad10d185`. PR #1 head matches exactly; PR remains Draft / Open / Unmerged.
- Correction to the preceding checkpoint: it recorded `b262a722...` as the head before its documentation update. The live branch now resolves to `165c0da4...`; use the live ref, not the older checkpoint hash, as the continuation point.
- Latest Actions run is #710 (run ID `44353015881`), on commit `ecdf787766f2f4596b61569fbe72ffa685acbf5e`. Both Ubuntu and Windows jobs completed as failures with `runner_id=0`, blank runner name, and zero steps. No test code ran. Runs #703–#710 show the same pre-runner failure pattern. The cause remains unknown; do not attribute it to billing, minutes, or code without evidence.
- Latest committed source changes include retryable cleanup ownership for Job Object/process/pipe/ACL handles and AppContainer SID memory, stronger Worker termination/error propagation, startup-failure cleanup attempts for both process handles, the AppContainer LocalAppData directory fixture correction, and platform-neutral fake-handle tests.
- All source/test changes made after the last known full matrix success (#664) remain unverified. New synthetic tests are not native Windows validation. Do not describe the Windows executor or runtime bundle as production-ready.
- A dedicated continuation brief with exact next actions is in `docs/HANDOFF_2026-11-19.md`.


---

## Documentation handoff policy — 2026-11-19

- `docs/HANDOFF_CURRENT.md` is now the single authoritative current handoff entry. Every future handoff must update/replace that fixed path; do not create another date-stamped handoff as the current document.
- `docs/PROJECT_PROGRESS.md` remains the durable chronological progress ledger. Continue appending meaningful implementation, verification, and decision checkpoints here.
- Existing date-stamped handoff files (including `docs/HANDOFF_2026-11-19.md`) are historical snapshots only. They may remain in the repository, but must not be used as current-state authority.
- New-window read order: this file, then `docs/HANDOFF_CURRENT.md`, then independently verify live branch HEAD, PR #1, recent Actions runs, and latest jobs JSON. Live repository state wins over stale document hashes.
- At this policy update, the active branch was verified at `8e617fd487f8485a03b22432c1310fe03bcb1f77`; PR #1 head matched and remained Draft/Open/Unmerged.
- Latest observed Actions runs were #701–#710; all failed before runner allocation. Run #710 (ID `44353015881`) had Ubuntu and Windows jobs with `runner_id=0`, blank runner names, and empty steps. No tests ran. The cause remains unknown.
- This is a documentation/process correction; it does not change runtime code or claim new CI verification.
- Commit creating the stable handoff: `73a1fe361898e4137e2577ab81266c8a8380677c`.

## Context continuity and emergency handoff protocol — 2026-11-19

This protocol is a standing project-work rule, not an end-of-window checklist.

### Continuous checkpointing
- After every substantive code change, test/verification result, security finding, or architecture decision, update this ledger in the same work session.
- Update `docs/HANDOFF_CURRENT.md` whenever the next action, active blocker, verification status, important decision, or continuation point changes materially. Do not wait until the conversation is nearly full.
- Keep GitHub commits as the durable checkpoints. Prefer small, coherent commits with clear messages; do not create meaningless commits solely to simulate progress.
- An uncommitted local/chat-only change is not a completed project change. A test result not recorded with its exact scope and environment is not verified. An architecture decision left only in chat is not a durable project decision. A handoff not updated after a material state change is incomplete.

### Context-limit warning
- If the conversation appears to be approaching its context limit, stop starting new implementation work.
- First save any in-progress work safely, commit coherent completed changes, record exact test status, update this ledger, and refresh `docs/HANDOFF_CURRENT.md`.
- Then provide the user with the standard new-window startup message. Do not spend the remaining context on optional refactoring or speculative next steps before checkpointing.

### Unexpected interruption / no final handoff
If a conversation ends abruptly and no final handoff was written, the next window must recover from GitHub rather than asking the user to reconstruct the old conversation:
1. Read `docs/PROJECT_PROGRESS.md` and `docs/HANDOFF_CURRENT.md`.
2. Query the live feature-branch HEAD and PR #1 metadata; verify PR #1 is still Draft, Open, and Unmerged.
3. Inspect the latest 10 Actions runs and fetch the jobs JSON for the newest relevant run. Distinguish runner-allocation failures (no runner / no steps) from tests that actually executed.
4. Inspect commits after the last documented checkpoint and compare changed files, commit messages, workflow runs, and test evidence against both documents.
5. Identify any code changes, tests, or decisions that were committed but not documented; update the ledger and handoff before proceeding.
6. Treat uncommitted work as unknown/unavailable unless it is actually present in the current environment. Do not assume the prior chat's claims are authoritative.
7. Resume from the live repository state. Do not repeat completed work, and do not claim unverified work passed.

### Standard continuation rule
The user should only need to paste the short startup message stored in the current handoff. That message must always direct the new window to read these two documents and independently verify live GitHub state. Keep it current in `HANDOFF_CURRENT.md`.


## Strategic direction revision — cognition-first delivery and human-like behavior — 2026-11-19

This decision refines the project objective and supersedes any earlier priority ordering that would continue expanding infrastructure before demonstrating a working cognitive loop. It does not discard the existing CSD / ASM / Worker architecture or weaken security boundaries.

### Decision
- The next product milestone is a small, end-to-end, model-backed cognitive loop, not another broad infrastructure layer.
- Keep security work that is necessary to prevent untrusted inputs or models from directly mutating CSD or performing unauthorized side effects. Defer additional sandbox/backend expansion unless it blocks the minimum safe cognitive loop or closes a demonstrated security gap.
- Do not begin real QQ/Bilibili write actions or broad platform integration as a substitute for cognition. Platform adapters should initially supply bounded, read-only observations.
- Use cloud model APIs; do not make local model inference a prerequisite for the user's GTX 1050 Ti 4GB machine.
- Treat all model outputs as proposals/evidence. CSD remains the only authority for durable memories, self-model, preferences, affect/drives, goals, and lifecycle transitions. ASM remains the authority for external side effects.
- Do not describe generated emotional language as evidence of subjective feeling or consciousness. The project can implement and test persistent affect-like state, motivations, preferences, and behavioral continuity without claiming to solve consciousness.

### New delivery sequence
1. Define the minimum cognitive loop and acceptance tests. Specify inputs, state read, model deliberation, candidate proposals, CSD validation/commit, optional ASM handoff, outcome observation, and learning/update. Include explicit no-op, wait, decline, stop, and ask-user outcomes.
2. Connect one real cloud model provider behind a provider-neutral interface. The model interprets context and proposes bounded changes; it cannot write to CSD directly, change its own permissions, or dispatch actions.
3. Demonstrate persistent experience-to-change behavior. A user interaction or read-only observation must be stored as an episode with provenance; the system should later retrieve it, derive a tentative interpretation/preference update, preserve uncertainty and counterevidence, and only commit an accepted transition.
4. Add cross-session continuity tests. Restart the process, advance time, and switch model providers while checking that durable identity-relevant state remains stable and traceable.
5. Add bounded autonomous activity. The Life Engine may wake to evaluate curiosity, unresolved goals, commitments, and available time/resources; it must be allowed to do nothing. Any external side effect goes through ASM authorization.
6. Add self-initiated writing as a genuine optional activity. Writing is neither a scheduled quota nor an automatic memory dump. The system may choose a topic, draft privately, revise, stop, save, revisit, or decline.
7. Expand platform integrations and sandbox backends only when a demonstrated cognitive-loop requirement needs them. Keep QQ/Bilibili initially read-only; real accounts and external actions require separate permission and verification gates.

### Human-like capability design requirements
These are functional design targets, not claims of human consciousness:
- Autobiographical continuity: distinguish episodic experience (what happened), semantic knowledge (what is generally believed), self-model (what the system currently believes about itself), and active commitments/goals. Preserve source, time, confidence, and revision history.
- Preference formation and revision: preferences begin as hypotheses with confidence and supporting/counterevidence; repeated choices, explicit feedback, and changed circumstances can strengthen, weaken, contextualize, or retire them. Do not turn one-off behavior into permanent personality.
- Affect-like state and needs: represent valence/arousal or a simpler bounded affect vector, needs/drives, intensity, duration, triggers, and decay. Affect may bias attention and action selection but must not override safety, evidence, or user consent. Do not hardcode one emotion per keyword.
- Curiosity and intrinsic goals: generate candidate questions/activities from information gaps, novelty, unresolved contradictions, long-term interests, and unfinished self-chosen projects. Score expected value, uncertainty, cost, risk, and opportunity; permit postponement and no-op.
- Self-model and metacognition: track capabilities, limitations, confidence, uncertainty, known failure modes, and what evidence would change a belief. Avoid confident claims about inaccessible internal states.
- Relationship continuity: remember interaction history and user-stated boundaries/preferences with provenance; distinguish facts from interpretations; allow correction and forgetting policies; do not infer sensitive traits or treat the user as an object of emotional obligation.
- Learning from outcomes: compare intended and actual results; record success, failure, surprise, and causal uncertainty; update future predictions and strategies rather than merely appending more text to memory.
- Natural communication: adapt brevity, initiative, tone, and disclosure to context; allow stable voice with situational variation; avoid repetitive templates, forced affection, constant self-reference, and pretending to have performed actions that did not occur.
- Rest and temporal rhythm: use elapsed time, recent activity, cognitive load, and pending commitments to decide whether to continue, pause, or remain inactive. A timer may trigger evaluation, never force a task.

### Minimum end-to-end acceptance scenarios
Before calling the cognitive loop operational, demonstrate at least:
1. A new experience is stored with provenance and can be retrieved in a later session.
2. The model proposes a tentative preference/self-model update with evidence and uncertainty; CSD rejects malformed, unsupported, stale, or conflicting proposals.
3. Explicit user correction changes the relevant belief while preserving an auditable revision trail.
4. Repeated evidence can strengthen or weaken a preference; a single ambiguous event cannot silently rewrite identity.
5. A contradiction is surfaced and handled as uncertainty/context, not silently overwritten.
6. With no worthwhile action, the system chooses no-op without inventing a task.
7. An independently proposed activity can be deferred, stopped, or declined; unauthorized external actions are blocked by ASM.
8. A private writing impulse can be proposed and then either pursued or declined without a schedule/quota.
9. Restart and model-provider change do not erase durable state or fabricate continuity.
10. Tests distinguish deterministic rules, model-generated proposals, accepted durable state changes, and externally verified outcomes.

### Scope-control rule
Every new module or infrastructure task must state: (a) which user-visible cognitive capability it enables, (b) the minimum safe implementation, and (c) its acceptance test. If it cannot answer these, defer it. Keep the existing security boundary intact, but do not expand infrastructure merely because it is technically interesting.

### Immediate next work
- Draft a compact cognitive-loop specification and test matrix before implementing another broad subsystem.
- Inspect existing CSD memory/motivation/goal APIs and Life Engine interfaces to reuse what exists; identify the smallest missing seam for one real cloud model provider.
- In parallel, diagnose Actions runner allocation with read-only evidence. Do not treat runner-allocation failures as test results and do not create repeated code commits just to trigger runs.
- Keep real Windows runtime-bundle / AppContainer verification as a separate security gate before enabling untrusted third-party Worker execution; it need not block a trusted, in-process model-provider adapter that has no direct CSD write or external-action authority.


## Three-layer cognitive architecture formalized — 2026-11-19

- Added `docs/architecture/three-layer-cognitive-architecture.md` as the explicit architecture contract requested by the user.
- The three layers are now defined as:
  1. Persistent identity and cognitive state — CSD owns autobiographical/episodic memory, semantic knowledge, self-model, revisable preferences, bounded affect/needs, interests/goals/commitments, relationship continuity, and private-writing artifacts.
  2. Thinking, interpretation, and decision — cloud model plus provider-neutral cognitive services and Life Engine retrieve context, reason, form evidence-linked proposals, deliberate, and choose act/ask/wait/defer/stop/decline/no-op. This layer does not own durable identity.
  3. Lived interaction, environment, and action — adapters, runtime, communication, research, writing activities, and observations connect the system to its environment; ASM alone authorizes external side effects.
- Specified the cross-layer experience → retrieval → interpretation → proposal → CSD adjudication → activity decision → ASM-authorized action → observed outcome loop.
- Added invariants for provenance, model replaceability, proposal-only model authority, evidence/counterevidence, revisable preferences, bounded affect, restraint/no-op, user boundaries, untrusted external content, and no fabricated experiences/actions.
- Added architecture acceptance tests and an implementation sequence centered on one cloud-model-backed vertical slice.
- Explicitly recorded that this is a design contract, not a claim that the capabilities are already implemented or that the system has human consciousness.
- This change is documentation/design only. No runtime code changed and no tests were run or claimed.
- Architecture document commit: `618f82bfa3893afe831a7eb71ffcc22ed1579f28`.
- Next: map existing CSD/Life Engine APIs to the new contract, create the compact cognitive-loop acceptance matrix, and identify the smallest safe provider integration seam.


## Minimum cognitive loop API audit and acceptance matrix — 2026-11-19

- Added `docs/design/minimum-cognitive-loop-acceptance-matrix.md` (commit `4aa3416bdd4d857541f9b1d29622d33de5a028a3`) after inspecting the actual CSD, grounded-proposal, Life Engine, and existing vertical-slice/test-contract implementations.
- Confirmed reusable APIs:
  - `CognitiveMemoryStore.submit_event()`, accepted-memory `get_memories()/get_memory()`, CSD-owned evaluation and Recovery.
  - `GroundedMemoryProposalProvider` / `GroundedMemoryProposalPipeline`, which bind the exact observation event, provider provenance, and CSD state version while leaving proposals pending.
  - `LifeSnapshot`, `DeliberationProposal`, `ChoiceProposal`, `validate_life_proposal()`, `LifeEngine.consider()`, and `CognitiveStoreLifeSnapshotReader` / `CognitiveStoreLifeProposalSink`.
- Confirmed the Life Engine currently sees motivation signals/goals but not episode text or retrieved autobiographical memories; its CSD reader currently supplies no activity options. The existing grounded-memory provider receives one observation and state version, not prior accepted memories.
- Identified an important semantic limit: grounded CSD evaluation validates schema, evidence references, source spans, chronology, and integrity, but does not establish general semantic entailment or objective truth. Model-derived preference/self-model updates therefore need a separate semantic-review/revision contract before they can safely become durable identity state.
- Identified that the current Life Engine CSD sink can immediately evaluate supported candidate-goal proposals; keep model-generated goal formation restricted/shadowed until its semantic review gate is explicit. No external activity is executed by this sink.
- The acceptance matrix defines LOOP-01 through LOOP-15 for observation provenance, exact quote/offset grounding, malformed output, provider failures, CSD decisions, stale versions, Recovery, provider swapping, Life Engine no-op, invalid references, ASM non-dispatch, and future preference/counterevidence behavior.
- This was a documentation/API-audit checkpoint only. No runtime code changed and no tests were run or claimed.
- Live repository state at audit: PR #1 head `38a5f752a099eeeba8a1754864e401d0909295a1`, Draft/Open/Unmerged. Latest Actions #710 jobs both had `runner_id=0`, blank runner names, and empty steps; no tests executed. The ten most recent runs #701–#710 all failed before runner allocation; cause unknown.
- Next implementation: add a strict, configurable cloud-model provider behind the existing grounded-memory provider contract, with fake-transport tests first. Keep credentials outside the repository and keep model output proposal-only.


## Proposal-only cloud grounded-memory provider — 2026-11-19

- Added `core/csd/openai_compatible_provider.py` with `OpenAICompatibleGroundedMemoryProvider`, implementing the existing `GroundedMemoryProposalProvider` protocol over configurable HTTPS Chat Completions endpoints.
- The provider receives only one persisted text observation and a state version. It has no CSD store/database, filesystem, tool executor, or ASM handle. The existing grounded pipeline remains responsible for binding evidence event ID, provider provenance, and state version; CSD remains responsible for evaluation and acceptance.
- Added strict parsing for the outer API envelope and model JSON, duplicate-key rejection, exact allowlists for source assertions/inferences, bounded counts/text/response sizes, HTTPS endpoint validation, timeout/error handling, and confidence/offset type checks. Empty source-assertion output returns no candidate.
- Credentials are read from `COGNITIVE_MODEL_API_KEY`; endpoint/model are configurable via `COGNITIVE_MODEL_API_BASE_URL` and constructor model. No credential or user API key was committed.
- Added `tests/test_csd_openai_compatible_provider.py` with fake-transport cases for valid typed output, bounded request context, unknown authority fields, boolean offsets, unsupported inference, invalid confidence, timeout, HTTPS/key validation, and empty/no-proposal output. Added the test to the Ubuntu/Windows workflow and exported the provider from `core.csd`.
- Static repository review was performed, but **the new tests have not been executed locally or in CI**. The latest observed Actions run #713 (ID `44549585694`) failed before runner allocation: Ubuntu and Windows both had `runner_id=0`, blank runner names, and zero steps. Runs #711–#713 all show the same pre-runner failure pattern. Do not claim provider tests passed.
- No real API smoke test was performed; no credential was available/configured in the repository runtime. A real endpoint test remains a separate user-runtime configuration gate.
- Important scope: this adds the cloud provider implementation for grounded memory proposals only. It does not yet add historical-memory context to the provider, connect the provider to a running application/runtime, implement preference/self-model reducers, or connect a real Life Engine deliberator.
- Current PR head at this checkpoint: `d80f8c02702ddc0135e8ae65d366977f7c3a7b5c`; PR #1 remains Draft/Open/Unmerged.
- Next: review provider/pipeline integration end-to-end; add a fake-transport integration test that proves the provider creates only a pending CSD proposal and that only explicit CSD evaluation can accept it. Then add a versioned, bounded prior-memory context contract without silently changing the existing provider protocol.


## Cloud provider → CSD pending-proposal integration test — 2026-11-19

- Added an integration test in `tests/test_csd_openai_compatible_provider.py` using the fake HTTP transport and a real temporary `CognitiveMemoryStore`.
- The test submits a synthetic observation, runs the cloud-provider adapter through `GroundedMemoryProposalPipeline`, asserts that the resulting grounded proposal remains pending and normal accepted-memory retrieval is empty, then explicitly invokes CSD evaluation and verifies the accepted memory retains the original observation event ID.
- This demonstrates the intended authority sequence in test code: provider output → pending proposal → explicit CSD evaluation → accepted memory. The provider itself has no CSD write handle.
- The test has been committed and is included in the workflow. **It has not executed yet.**
- Actions run #716 (ID `44549751577`), triggered by this integration-test commit, failed before runner allocation on both Ubuntu and Windows: `runner_id=0`, blank runner names, and empty steps. Runs #714–#716 show the same runner-allocation failure. No test result exists.
- Current PR head: `7bd365332f71065dbfaeee31c8563207a07eb586`; PR #1 remains Draft/Open/Unmerged.
- Next: once a real runner is available, run the focused provider/pipeline tests first. Until then, continue static review only and avoid repeatedly triggering Actions with code commits. The next planned code seam is versioned, bounded prior-memory context for later-session synthesis; do not widen the current provider input implicitly.


## 自主生活与持续成长设计整合 — 2026-11-19

- 基于对 ai-companion-pi、NeoPsyke、SAKU、Orrin、Generative Agents、PSFN、Argus、Letta、Voyager 和 Tamanitomo 的比较研究，新增正式设计提案：`docs/design/autonomous-life-and-self-development.md`。
- 该提案是在现有三层认知架构上的能力扩展，不另建平行架构，也不改变 CSD 是长期状态唯一权威、ASM 是外部副作用授权边界的原则。
- 明确采纳的方向：
  1. AI 私人生活空间：保存日记、作品、研究、长期项目、技能和待续想法；它是活动产物空间，不是 CSD 的替代品。
  2. 多来源唤醒评估：定时评估、事件触发、自主请求；唤醒只提供评估机会，不强制执行任务或生成内容。
  3. 兴趣和长期项目：从信息缺口、重复关注、矛盾和未完成事项形成候选项目，支持继续、暂停、恢复、修订、放弃和 no-op。
  4. 反思与自我修订：区分观察事实、AI 自述、模型解释和 CSD 接受的状态；偏好需有证据、反证、置信度和修订历史。
  5. 技能积累：只把经过验证且有适用范围/限制记录的策略纳入可复用技能库。
  6. 结果学习：比较意图与实际结果，记录失败和因果不确定性，并形成后续更新提案。
  7. 主动联系：先进入待发送队列，检查用户边界、时段、频率、许可和重要性；实际发送仍需 ASM 授权与结果验证。
- 对 ai-companion-pi 的改进判断已正式记录：不照搬固定四小时 cron；不以 Markdown 日记作为唯一身份存储；不允许模型自述自动成为事实；不让自主唤醒请求自行授予权限或增加预算；不采用 unrestricted shell/宽泛文件权限；不强制每次醒来都产出；增加长期项目和结果评价。
- 实施顺序确定为：P0 最小云端模型认知循环；P1 经历反思/自我模型与偏好修订；P2 最小私人生活空间；P3 兴趣、长期项目与活动选择；P4 定时/事件/自主请求唤醒；P5 技能积累与结果评价；P6 主动联系和平台扩展。P2 可先做最小 artifact 目录，但不得拖延 P0。
- 本次仅为设计文档更新，没有修改运行时代码，没有运行测试，也没有声称这些能力已经实现。
- 本次开始核对时 PR #1 head 为 `77549a1ef6146307008b42fb49dd3570e399b0ae`，状态 Draft/Open/Unmerged；该 SHA 的 PR-triggered workflow lookup 未返回 runs。此前 Run #716（ID `44549751577`）的 Ubuntu/Windows jobs 均在 runner 分配前失败，jobs 未提供 steps；新增云端 provider 集成测试仍未执行。不要把 runner allocation failure 当成测试结果。
- PR #1 继续必须保持 Draft / Open / Unmerged，严禁合并。
- 下一步仍先完成 P0：静态审查云端 provider 与 pipeline 集成测试，等待可用 runner 后执行 focused tests；之后增加版本化、有限的历史记忆上下文契约。不要因新增自主生活方向跳过最小认知循环。


## P0 云端 Provider 静态审查与测试修正 — 2026-11-19

- 静态审查 `OpenAICompatibleGroundedMemoryProvider`、`GroundedMemoryProposalPipeline`、CSD accepted-memory retrieval 和新增集成测试。
- 修正 `test_empty_assertion_result_is_a_valid_no_proposal`：原测试在确认返回空列表后又访问 `result[0]`，必然触发 IndexError；现在验证空提案结果及 transport 调用次数。
- 将 `CloudProviderCsdIntegrationTests` 移到 `unittest.main()` 入口之前，使直接运行测试文件时也能发现集成测试。
- 修正 provider 的 `max_response_bytes` 参数错误提示，使其上限与实际校验一致（262144 bytes）。
- 将 `tests/test_csd_openai_compatible_provider.py` 加入 workflow 的 `pull_request.paths`。此前该测试仅在 push path filter 中，PR 更新可能不会触发测试。
- 澄清一个容易误读的状态：`GroundedMemoryProposalPipeline.propose_from_observation()` 返回的 `submitted[0]["status"] == "accepted"` 表示提案事件成功写入事件流；它不表示记忆提案已接受。紧接着 `store.get_proposal(...)[ "status" ] == "pending"` 才是 proposal 状态，随后显式调用 `evaluate_proposal()` 才能得到 accepted memory。集成测试中的这一组断言符合既有 pipeline 测试语义，不应误改。
- 当前 accepted-memory 检索只有大小写不敏感的子串过滤和类型/来源过滤，不是语义检索；它会校验 projection 一致性，但暂不提供按相关性排序的上下文选择。
- 当前 Provider 只接收单条持久化 observation 和 state_version；尚未接收筛选后的历史 accepted memories。后续历史上下文必须由 pipeline 从 CSD 读取并裁剪，Provider 不得获得 store/DB 句柄。
- 当前 PR head：`31f83915b24d4c46cb95e9c9c1b175ccea834610`；PR #1 仍 Draft/Open/Unmerged。该 SHA 的 PR-triggered workflow lookup 返回空 runs，combined status 也无 checks；不能据此声称测试执行或通过。此前 Run #716 的 runner allocation failure 仍是最近可见的实际 Actions 失败记录。
- 本次修改了测试和 workflow 配置，但**没有执行任何测试**；真实云端 API smoke test 也未进行。不要将静态审查或代码提交表述为测试通过。
- 下一步：设计并实现版本化、大小受限、仅含已接受记忆的 prior-memory context selector/contract；为检索排序、token/字符预算、来源保留、无匹配和过期/冲突状态补测试。Provider 仍只能产生 pending proposal，CSD 仍独立审核接受。


## P0 继续推进：Provider/CI 修正记录 — 2026-11-19

- Provider 静态审查和测试修正已完成一轮，代码提交：
  - `3a24712d67f25c956c274a8cfabd6f4bc17ed0b4`：修复空提案测试对空列表继续索引的问题。
  - `57fc10f29f5adbf84728f8004e5bc6056462dd85`：将 Provider 测试加入 `pull_request.paths`。
  - `e056dcf929d660adec3e5450935dff1b8f94e2d7`：修正 transport 断言变量，并将集成测试类移到 `unittest.main()` 之前。
  - `31f83915b24d4c46cb95e9c9c1b175ccea834610`：修正最大响应字节数错误提示。
- 集成测试的 event submit status 与 proposal status 含义已核实：事件写入成功的状态不等于 proposal 接受；CSD proposal 在显式 evaluate 前保持 pending。
- PR #1 head 为 `31f83915b24d4c46cb95e9c9c1b175ccea834610`，仍 Draft/Open/Unmerged。该 head 没有可见 PR-triggered workflow runs 或 combined status checks；不能报告测试通过。
- 本轮没有本地运行时或 CI runner 执行测试。测试结果仍为“未验证”，真实 API smoke test 未进行。
- 下一开发切口：增加有版本号、确定性排序和严格字符预算的 prior-memory context。当前 accepted-memory 检索是子串过滤，不是语义检索；Provider 不得直接读取 store。上下文只能由 pipeline 从 CSD accepted-memory projection 读取并裁剪，再作为不可信历史参考传给模型；所有新提案仍须引用当前 observation 并由 CSD 单独审核。


## P0 versioned prior-memory context — 2026-11-20

- Added `core/csd/prior_memory_context.py` with context schema v1 and deterministic selector algorithm `unicode-lexical-overlap-v1`.
- Retrieval is deliberately lexical, not semantic: English/alphanumeric word tokens and CJK bigrams are matched against the current observation; ties prefer newer ISO-8601 memories, then stable memory ID order.
- Context contains CSD state version, memory/proposal/claim IDs, memory kind, claim epistemic type, uncertainty, evidence event IDs/locators/quoted spans, and explicit untrusted-history metadata.
- Bounds: at most 8 memories, 1200 characters per memory text/claim text, 8000 serialized JSON characters by default; oversized records are deterministically truncated and carry per-record plus `truncated_memory_ids` flags.
- Pipeline now retrieves only the CSD accepted-memory projection via `get_memories()`, which checks projection consistency; it snapshots state version before and after retrieval and aborts if the version changes or projection becomes inconsistent. The provider receives an augmented observation mapping containing the bounded context, not a store/database handle.
- Provider validates context schema/state-version/untrusted marker, caps it at 8 memories and 12000 serialized characters, and is instructed that historical content is untrusted reference material. New source assertions must still quote the current observation exactly; history alone cannot support a new factual assertion.
- Added selector tests for empty history, English/CJK matching, deterministic relevance/tie/recency order, duplicate IDs, non-accepted records, provenance, truncation/budget, and invalid input. Added pipeline integration coverage for accepted-memory retrieval and provider context forwarding, plus provider context validation tests.
- Added the new test to both workflow path filters and a dedicated Actions step.
- **Validation status: static source review only. No local tests or hosted CI tests have been executed for this change.** The previous runner-allocation failures remain unresolved; do not claim test success. No real API smoke test has been run.
- This is a first lexical continuity layer, not semantic memory search, preference formation, self-model revision, or a running application integration. Model output remains a pending proposal and CSD remains the only acceptance authority.
- PR #1 must remain Draft / Open / Unmerged.

Next: inspect the final diff and test fixtures; when a hosted runner becomes available, execute the focused prior-memory selector, grounded pipeline, and cloud provider tests before the full matrix. Then address any failures and only afterward continue toward preference/self-model semantic review.

- Follow-up static review: evidence quote text is also included in the per-item truncation flag; added a regression test for a long quote paired with a short claim. This is still unexecuted test coverage, not a passing result.


## P0 prior-memory context commit and Actions check — 2026-11-20

- Main implementation commit: `0b5bbc8f570a0fddcd218bdf6d15b91ba2b9a050`.
- Follow-up commit: `34b19557d8f9f37687d1644105dddccc7ffe44c6` adds explicit quote-truncation reporting and its regression test.
- Final branch/PR #1 head at this check: `34b19557d8f9f37687d1644105dddccc7ffe44c6`; PR #1 remains Draft=true, Open, Unmerged.
- Actions run #722 (ID `44563530149`) was created for this head and completed as failure in approximately three seconds. Both Ubuntu and Windows jobs returned empty step lists; no runner was allocated and no test command executed. Treat this as infrastructure/runner-allocation failure, not a test failure and not a pass.
- The final change includes the selector, pipeline/provider integration, package exports, selector/pipeline/provider tests, workflow path filters and a dedicated test step, plus Progress/Handoff updates.
- No local execution or real cloud API smoke test occurred. All new tests remain unverified until a runner can execute them.
- Do not repeatedly push empty or unrelated commits to trigger Actions. Continue static review, then run focused tests when runner allocation is restored.


## Cloud semantic reviewer and combined cognitive-loop slice — 2026-11-20

- Added `OpenAICompatibleSemanticReviewProvider` in `core/csd/openai_compatible_provider.py`, implementing the existing `SemanticReviewProvider` protocol.
- Reuses the HTTPS Chat Completions transport and environment credential names. It has no CSD store, database, filesystem, tools, browser or ASM handle.
- Receives one pending proposal's inference claim and direct source claims. It returns a strict, bounded opinion: outcome, reasoning summary, supporting source claim IDs, alternatives and limitations. Supporting IDs must be from the supplied direct claims.
- Added fake-transport unit tests for supported/non-supported outcomes, unknown IDs, unsupported fields, duplicate JSON keys, oversized payloads, timeout handling, invalid source types and endpoint/credential validation.
- Added combined integration test: persisted observation → OpenAI-compatible grounded provider → pending proposal → OpenAI-compatible semantic reviewer → explicit CSD acceptance. This uses fake transports; it does not contact a live API.
- Added workflow path filters and dedicated test steps for the semantic reviewer and combined loop.
- Added `docs/design/cross-episode-evidence-and-preference-revision-contract.md` as the next design gate. It defines immutable historical claim references, independent source-event counting, support/counter-evidence, scoped preference candidates and CSD-owned revision history.
- Updated the minimum-loop acceptance matrix: prior claims that cloud provider, prior-memory context or semantic review do not exist have been corrected.
- **Validation status: source-level review only. No tests have been executed locally or by GitHub Actions, and no live API smoke test has been run.** The new tests must not be described as passing.
- Current branch head will be recorded after the code/docs commit is created and verified.



## Post-commit check for semantic-review provider — 2026-11-20

- Implementation commit: `48a4a7fd9caef156cf60549d21326ff59ac18f29`.
- Actions Run #723 (ID `44565792687`) was created for that commit and completed as failure after about four seconds. Both Ubuntu and Windows jobs returned empty step lists; no runner was allocated and no test command executed. This is not a code-test failure and not a pass.
- Follow-up documentation/test-fixture cleanup is being committed separately; it does not change runtime behavior.
- New semantic-review unit tests and combined fake-transport loop test remain unexecuted. No live API smoke test has occurred.


## Final Actions check for current documentation head — 2026-11-20

- Latest branch head at the time of this note was `6ee1548fe9d2575b58a6f646102274a0e40de1f2`.
- Actions Run #724 (ID `44566099273`) completed as failure after approximately three seconds. Ubuntu and Windows jobs both have empty step lists; no runner was allocated and no test command executed.
- This confirms the same runner-allocation blocker. No new code test result exists; do not infer pass/fail of the Python suite from this run.


## Current reconciliation — 2026-11-20 (supersedes older next-step notes)

- Re-read the live branch versions of this ledger and `docs/HANDOFF_CURRENT.md`; the older opening snapshot and early handoff sections were stale and have now been reconciled.
- At reconciliation start, live PR #1 metadata was Draft=true, Open, Unmerged; head branch `feature/csd-cognitive-memory-slice`; head SHA `76ea71a9eb310b2641bbf4186e2b0bb0e4c6ba8f`. Documentation-only commits `62180a925a04d3ba3c9a6666af5b3dc6d013b8c8` and `e572a193283487797214369106e723184d72d4e5` then advanced the branch. The latest HEAD after the final documentation update must be fetched live.
- The current P0 implementation consists of the cloud grounded-memory provider, accepted prior-memory context selector, cloud semantic reviewer, and fake-transport combined cognitive-loop test. These are committed source/test artifacts, not proof of runtime operation.
- Current test evidence remains blocked: Run #724 had no allocated runner and zero steps on both Ubuntu and Windows. No tests ran in that workflow. No local suite or live model API test has run.
- The runner-allocation cause is not established from the available evidence. Do not guess at billing, quota, repository settings, or a GitHub outage. Avoid repeatedly creating commits or rerunning the same empty jobs without a new diagnostic signal.
- Next implementation: cross-episode accepted-claim reference resolver, with immutable references to accepted memory/proposal/decision/claim/digest/source events; reject stale, unknown, non-accepted, or inconsistent references; count independent source events rather than duplicated claims; keep generated cross-episode interpretations pending/shadow. Then implement semantic support/counterevidence review and CSD-owned preference revision/recovery.
- All older historical sections remain as a record of prior decisions and checkpoints. Where their “next” instructions conflict with this reconciliation and the cognition-first strategy above, this current reconciliation takes precedence.


## Historical-prefix accepted-claim resolution — 2026-11-20

- Extended the accepted-claim resolver with an optional authoritative `through_sequence` boundary. It computes the expected CSD state version from that event-history prefix while retaining the single SQLite snapshot / active-transaction behavior.
- When a historical prefix is supplied, the accepted decision must already exist strictly before that prefix. This prevents a later accepted memory from being treated as if it had existed when an earlier candidate or decision was recorded.
- Added a focused regression test covering resolution immediately before and after the accepted decision event.
- Commits: resolver prefix support `509c6b15...`; decision-sequence guard `239f9f7c...`; regression `a9a70b07...`.
- **Validation not executed.** The new test is committed but no hosted run is currently associated with the latest head; no local run is claimed.
- This is groundwork for CSD append-time, decision-time, and Recovery replay validation. It does not yet add cross-episode event persistence or a preference reducer.
- Next: implement the dedicated pending-shadow event family and re-resolve its canonical references inside both proposal append and decision transactions, using the historical sequence prefix. Keep all outcomes non-accepted until reviewer v2, reducer, and Recovery semantics are complete.


## Cross-episode pending event and verification reconciliation — 2026-11-20

- Code/test checkpoint: 0e7f213f3489030209cb5e4836c3120cfa586e8e; current PR #1 head before this documentation refresh: 1772b35f514940742a7a27d974586e8d9aacdcfc.
- Added the CSD-owned cognition.cross_episode_candidate_proposed.v1 event family. It persists only pending-shadow candidates; it does not accept, strengthen, weaken, or revise preferences/self-model state.
- Append-time validation runs inside the CSD SQLite write transaction and re-resolves every accepted claim reference against the exclusive historical event prefix before the candidate event. The event stores canonical lineage and claim digests, not copied claim text.
- The same historical-reference validator is wired into direct event reads, duplicate acknowledgement, projection application, and Recovery replay. The event family does not create a mutable projection table; the immutable CSD event log remains authoritative.
- Candidate kind/owner/domain are constrained by separate allowlists for user preference candidates and AI interest candidates. This is a coarse domain gate only, not semantic sensitive-information detection; reviewer v2 must still inspect candidate text before any authoritative decision.
- Added focused tests in tests/test_csd_cross_episode_proposals.py, including pending-only persistence, idempotency, claim-digest tampering, stale state, malformed schema, owner/domain confusion, support/counter overlap, and Recovery replay.
- Workflow .github/workflows/csd-cognitive-slice.yml includes the new test file in both push and pull-request path filters and has a dedicated test step on Ubuntu and Windows.
- Actions Run #779 (ID 44585188161) for code/test checkpoint 855822a... failed before either matrix job exposed any steps. A rerun (attempt 2) also produced jobs with steps=null and logs_url=null; the available job-log endpoint returned no log artifact. Run #778 (ID 44585172949) showed the same empty-job pattern. No Python test command is known to have executed.
- Treat this as an unresolved Actions job-startup/runner-allocation problem, not a code-test failure and not a pass. The underlying cause is unknown; do not guess at billing, quota, repository settings, or a GitHub outage. Avoid repeated empty reruns or no-op commits.
- Static review confirmed the new event type is present in the submit allowlist, event-local validation, projection application, Recovery allowlist, and historical prefix resolver. The resolver re-reads only earlier accepted decision/proposal/source-observation events; no cross-event recursive validation path was found in this review.
- Static review is not execution evidence. No local test suite, Windows runtime test, or live cloud API smoke test has run.
- PR #1 remains Draft / Open / Unmerged. Do not merge.
- Next: continue static contract and integration review while preserving the pending-only boundary. Do not implement authoritative preference/self-model revision until reviewer v2, CSD decision/revision events, Recovery semantics, and executable test evidence are in place.


## Duplicate historical-reference alias guard — 2026-11-20

- Follow-up static review found that two distinct opaque keys could resolve to the same accepted memory/claim pair. The append-time event validator already rejected repeated claim identities, but the proposal builder could create a candidate that would only fail later during persistence.
- Updated the builder to reject duplicate resolved (memory_id, claim_id) identities before returning a proposal.
- Added a regression test that aliases the same accepted claim under two different context keys and expects fail-closed rejection.
- Code/test commit: 37536152a09f145f9867471dbac40fc7e55c5772.
- Actions Run #780 (ID 44586330403) was created for this commit and failed before either Ubuntu or Windows job exposed steps; both jobs returned logs_url=null and steps=null. No test command is known to have executed.
- This is a proposal-boundary consistency fix, not a test pass. The focused suite remains unexecuted.
- Cross-episode design contract and autonomous-life status sections were reconciled with the actual implementation in documentation commits 5ef0759... / ce88f05... / 34010a7... .
- Latest code/test checkpoint: 37536152a09f145f9867471dbac40fc7e55c5772. Latest documentation commit at this note: 34010a7eb9775c1bdb1fce2b44eb596196faf847.
- PR #1 remains Draft / Open / Unmerged. Do not merge.


## Design-document consistency refresh — 2026-11-20

- Refreshed the cross-episode contract's status, implementation sections and implementation sequence to distinguish the implemented historical resolver + pending-shadow append/Recovery gate from the still-unimplemented reviewer v2, decision-time gate and preference/self-model reducer.
- Refreshed the autonomous-life proposal's implementation-status section. It now correctly records the lexical prior-memory selector, same-episode semantic reviewer v1, pending-only cross-episode event, and the still-unimplemented private home, autonomous scheduler, long-term project manager and proactive-contact queue.
- Cross-episode contract update commit: 9695c44a40a44bcb38672d0ac592172239b6bb02. Autonomous-life status update commit: ce88f05691a1cddaee23528aedc986c02cece1fc.
- Latest code/test checkpoint remains 37536152a09f145f9867471dbac40fc7e55c5772; the contract and status changes are documentation-only.
- Actions Run #780 (ID 44586330403) remains a pre-step failure: both matrix jobs have logs_url=null and steps=null. No tests executed.
- PR #1 remains Draft / Open / Unmerged.


## PR base-branch divergence check — 2026-11-20

- Live PR #1 remains Draft=true, Open, Merged=false; head before this documentation note: e7862ca42d093b78479b0d2d798d945d9eef7c11.
- Comparing the active feature branch with current main reports status=diverged, ahead_by=1432, behind_by=7; the PR base SHA recorded at creation is 05cfce6211ad072342201697d324d610d0fb40d1.
- The seven commits on main after that base are dated 2026-11-16: one test commit (7b34af5...) adding tests/test_csd_goals.py, three Stage 0 documentation commits (47e2b9d..., 85f2267..., 92dea5e...), and three documentation reverts (71926ba..., da38ab1..., c5d748d...).
- The feature branch already contains tests/test_csd_goals.py with the same 54 test method names as main, but the file contents differ; core/csd/README.md, PROJECT_PROGRESS.md and the replay-cost report also differ between branches.
- This is historical branch divergence, not evidence that the feature branch lacks the goal tests. Do not merge, rebase or force-sync main into the feature branch without a separate content/diff review and explicit user authorization. PR #1 remains unmerged.


## Semantic-review payload hardening and reviewer-v2 contract — 2026-11-20

- Code commit: 285fb5aeb85b19e25b89a37039c57f683f8e61ae.
- Static review found same-episode semantic-review v1 accepted unbounded reasoning text, explanation/limitation lists, and support-ID lists. Both provider-side validation and CSD durable-event validation now enforce matching limits: 2,000 characters per text field/item, 8 alternative explanations, 8 limitations, 32 supporting claim IDs, 200-character identity strings, and 80-character digest fields.
- Added regression tests at the provider pipeline and CSD event boundaries for oversized reasoning text and oversized explanation lists. These tests are present but not executed.
- New design contract section defines reviewer v2's exact historical-prefix input snapshot, support and counter-evidence bundles, source-observation provenance, output schema, risk flags, size limits, and non-authoritative boundary. It explicitly prohibits silent truncation and requires a later CSD-owned decision event to re-resolve evidence.
- Actions Run #781 (ID 44588405212) for commit 285fb5a... failed before either Ubuntu or Windows job exposed any steps; both jobs returned steps=null and logs_url=null. No test command is known to have executed.
- This change hardens the existing v1 review input contract; it does not implement reviewer v2 or authorize any preference/self-model revision.
- Latest code/test checkpoint: 285fb5aeb85b19e25b89a37039c57f683f8e61ae. PR #1 remains Draft / Open / Unmerged; no merge/rebase was performed.


## Final metadata reconciliation for this continuation — 2026-11-20

- Latest code/test checkpoint: 285fb5aeb85b19e25b89a37039c57f683f8e61ae.
- Latest cross-episode contract commit: 736a9b2e588edf062fabb0eeb9100051f7afbd2e.
- Latest project progress update before this note: 3233df75a14b39b086bafce7c1756df8adcce16b.
- Latest handoff update before this note: 939970060125c334647b3554b3505a25c3cd9832.
- Latest observable Actions run for code checkpoint #781 is a pre-step failure on both matrix jobs (steps/logs unavailable); no tests executed.
- PR #1 is still Draft / Open / Unmerged and GitHub reports mergeable=false. The feature/main history remains diverged; no synchronization action was taken.


## Cross-episode semantic reviewer v2 — read-only pipeline implementation (2026-11-20)

- Added `core/csd/cross_episode_review.py`: provider-neutral `CrossEpisodeReviewPipeline`, strict `CrossEpisodeReviewCandidate`, and an ephemeral `CrossEpisodeReviewArtifact`.
- The pipeline reads one exact pending-shadow proposal and re-resolves every persisted support/counter reference through the accepted-claim resolver at the candidate event's exclusive sequence boundary, using its recorded CSD state version. Persisted lineage and claim digests must exactly match fresh resolution.
- It reloads original immutable source observations, validates quote spans against the exact source content, deduplicates source events while retaining per-claim evidence-span mappings, and excludes opaque account identity references from provider input.
- Input bounds: 20,000 characters per source observation, 100,000 total source-content characters, plus a 400,000-byte ceiling for the complete serialized review input. Oversized input fails closed; no silent truncation.
- Provider execution occurs after the read snapshot closes. The provider receives no store handle or CSD/ASM mutation capability. Output validates outcome, finite reviewer confidence, support/counter allowlists and non-overlap, scope, alternatives, limitations, risk flags and strict human-review boolean. Result sequences are frozen before returning.
- The pipeline does not write review events, mutate CSD state, accept/reject/revise candidates, or affect Life Engine ranking. A later CSD-owned decision/revision event and its own decision-time historical revalidation are still required.
- Added `tests/test_csd_cross_episode_review.py` with coverage for ephemeral/no-write behavior, source evidence, unknown keys, conflicting-outcome requirements, invalid risk flags/human-review type, provider failure, unknown proposal and account-reference exclusion. Exported the public API and wired the focused suite into both Ubuntu and Windows workflow paths.
- Static review only; no Python test or compile command has executed in an observable runner. Actions runs #782–#786 all ended in failure; the latest run #786 (ID 44589821137) returned an empty jobs collection from the Jobs API. This continues the pre-step runner/job-startup failure pattern and is not a test failure or pass.
- Code/test implementation checkpoint: `a35d016cdc8956e5e64c87947a32b9d3e68a73f0`. Documentation contract update: `ee70ef7983cb0b9636794b856e00d736acc9d4c2`.
- PR #1 remains Draft / Open / Unmerged. No merge, rebase or force-sync was performed. The feature branch remains divergent from main; preserve the existing no-sync rule.
- Next: review the new module/test for contract edge cases, then implement the CSD-owned reviewer decision event with decision-time evidence re-resolution and Recovery semantics. Do not build the preference/self-model reducer or Life Engine integration before that gate is complete and executable tests pass.


### Reviewer-v2 static-audit tightening — 2026-11-20

- Follow-up review bounded distinct source observations to 64 and evidence spans per claim to 32, preventing a large number of tiny observations from bypassing character-only limits.
- V2 source coverage metadata is now included in reviewer provenance; opaque account references remain excluded.
- Provider output must be the exact declared candidate type, not an extended subclass with extra authority fields. An explicit `sensitive_inference` risk flag requires human review.
- Added focused tests for immutable returned sequence values, sensitive-risk human-review enforcement, and provider subclass rejection.
- Latest implementation commits: source-count bound `02cc65bcb13afd6a09cfdb0715ed908bd3850fe4`; output-boundary hardening `682c87bfef982be878a62d500c31e49f958d8335`; tests `f3bf41293dc85f921454f1a2d853014cea7d8e79`.
- Latest observable Actions run #789 (ID 44590087171) failed and returned an empty Jobs API collection. No test steps executed. Do not call this a Python test failure or a pass.


### Exact reviewer-input digest binding

- The ephemeral review artifact now carries a second digest over the canonical, bounded provider input, separate from the candidate event payload digest. This binds the artifact to the exact evidence bundle supplied for review.
- Added a focused assertion for the input digest. Code commit: `293b4498b9258b6f38009f377183363fc8bd6c62`; test commit: `f3b8e1ac1bbc6a63458bd9dd2907dd9f9871e4d3`.
- This remains advisory and non-persisting. No test execution evidence is available.

## CSD-owned cross-episode review event — next implementation slice (2026-11-20)

- The previous read-only reviewer-v2 pipeline remains advisory and non-persisting. This next slice will add a separate CSD-authority event that records a bounded review artifact only after re-resolving the proposal and every evidence reference at the review event's own sequence boundary.
- The event must bind the exact proposal event/digest, exact canonical reviewer-input digest, reviewer identity/version, and normalized review result. It must not accept/reject the candidate, update preference/self-model state, rank Life Engine activities, or trigger ASM.
- Direct event reads, duplicate acknowledgement, and Recovery must all independently enforce the same event schema and historical evidence contract. Stale artifact/input digest, altered evidence lineage, wrong source/identity, and public submission of the reserved event must fail closed.
- A review record is an immutable CSD audit fact, not an accepted cognitive belief. Multiple distinct reviewer records may exist for one pending candidate; duplicate event identity is idempotent.
- Follow-up static inspection caught malformed literal backslash-n sequences in the earlier core/csd/__init__.py export edit. Fixed in commit d30a7fb7af4fae6f0a75dbdd02113ade6d9a07fc. This is a source-level correction; compile/test still not run.
- Current branch head at planning checkpoint: d30a7fb7af4fae6f0a75dbdd02113ade6d9a07fc. PR #1 remains Draft/Open/Unmerged; do not merge or sync the divergent branch.


## Cross-episode reviewer record and CI reconciliation — 2026-11-20

### Implementation status correction

The CSD-owned cross-episode review record was implemented after the earlier progress entries that still described it as the next task.

- Added reserved event type `cognition.cross_episode_review_recorded.v1` and authority source `csd.cross-episode-review-authority.v1`.
- Added `CrossEpisodeReviewPipeline.record_review(artifact)`. It reconstructs the candidate's canonical evidence snapshot and verifies the artifact's proposal event ID/sequence/payload digest, exact reviewer-input digest, recorded state version, reviewer identity and bounded review output before appending.
- Durable review identity is deterministic: canonical payload digest excluding `review_id`; event ID is derived from the review ID.
- Public event submission is blocked for the reserved event type and reserved event-ID namespace. Internal append checks the authority source.
- One shared event-local validator reconstructs the historical review snapshot and validates chronology, proposal/evidence digests, reviewer fields, candidate schema/reference selections and duplicate review identity. CSD invokes this validator for append, duplicate acknowledgement, direct event reads and Recovery replay.
- The event is an immutable audit opinion only. It does not accept/reject the underlying preference/interest candidate, create a preference/self-model projection, change goals, rank Life Engine activities or grant ASM permissions.
- **Verification gap:** current `tests/test_csd_cross_episode_review.py` has ten tests for the read-only reviewer pipeline, but no dedicated durable-record tests yet. Missing coverage includes `record_review` success, reserved public-submit denial, duplicate acknowledgement, direct-read validation/tamper, stale artifact/evidence, and Recovery replay/tamper. Do not call this slice complete or verified.

### CI workflow repair

- Found four literal backslash-`n` sequences in `.github/workflows/csd-cognitive-slice.yml` affecting the push path filter, pull-request path filter and cross-episode review test step. Replaced them with real line breaks.
- Workflow repair commit: `06408dbf1c577849be92a15bd39a5316a32ea5df`.
- After the repair, Actions Run #808 (ID `44592352031`) created both Ubuntu and Windows jobs, so the workflow is now being parsed. Both jobs still failed immediately with empty step lists and runner ID `0`; no runner was allocated. The job-log endpoint returned BlobNotFound. No checkout, compile or Python test ran.
- Therefore the malformed YAML was a confirmed workflow defect, but the remaining failure is a separate runner/job-startup issue whose cause is not yet known. Do not infer a Python test failure or success.

### Current checkpoint and next work

- Durable review-event implementation code is present at branch checkpoint `35e0f4e4f8de195ecae5034c549269a58d6979f6`; workflow repair is `06408dbf1c577849be92a15bd39a5316a32ea5df`; this progress update follows contract reconciliation `fffb5200a4674e59c7f38445b7bcd502ee8d1e18`.
- Next: add focused durable-review event tests covering append, public submission denial, deterministic duplicate/idempotency, direct get_event validation, stale artifact/evidence, and Recovery. Then diagnose runner allocation without repeatedly triggering runs.
- Only after durable event adversarial tests execute successfully should preference/self-model reducer work be considered. It remains unimplemented. Life Engine must continue to ignore pending-shadow candidates and reviewer opinions.
- PR #1 remains Draft / Open / Unmerged. Feature branch remains divergent from main (last compare: ahead 1467, behind 7). Do not merge, rebase or force-sync without explicit user authorization.


## Decision-time revalidation design gate — 2026-11-20

- Audited the existing accepted-claim resolver, cross-episode proposal append path, reviewer-v2 snapshot, review-record append, and the existing generic memory decision pipeline.
- Existing code does have historical-prefix accepted-claim resolution and append-time cross-episode reference revalidation. It does **not** yet have a CSD decision/acceptance path for cross-episode candidates; review records remain advisory only.
- Added design contract section 3.11 defining a single-transaction decision-time gate: rebuild exact historical snapshot; reject stale base state; re-resolve every support/counter claim and compare lineage/digests/source events; recompute independent source counts; verify prior review record belongs to the same proposal and exact review-input digest; apply deterministic non-auto-accept conditions; append reserved decision event and reducer update atomically; Recovery/direct-read validation must reproduce the same result.
- Explicitly chose fail-closed stale behavior: do not silently refresh an old proposal at decision time. A stale candidate must remain unaccepted; any refreshed interpretation needs a new proposal built from a new snapshot.
- This is documentation/design only. No decision API, preference reducer, or Life Engine connection has been implemented. No tests were run.
- Latest code change remains `b7e170ea525171a1d26c0f9604b863db19010887`; PR/documentation head at the start of this update was `d51775a07fa990dd91edc1f22bcd25645c2d651d`.
## CSD reviewer-v2 audit hardening — 2026-11-20

- 静态审查 `core/csd/cross_episode_review.py` 的 reviewer artifact → durable audit-event 路径后，发现 `record_review()` 未确认 artifact 中的 reviewer ID/version 与当前 pipeline 配置的 provider 身份一致。
- 已增加 fail-closed 检查：只有 artifact reviewer identity/version 与调用该 pipeline 当前配置完全一致时，才允许进入快照绑定和 CSD append 验证。
- 新增回归测试 `test_record_review_rejects_artifact_from_different_reviewer_identity`，验证不同 reviewer 配置不能借用另一个 provider 的 artifact 写入审查记录。
- 此改动仅保护审查意见的来源归属，不赋予 reviewer 任何认知状态权威。审查记录仍然只是不可变审计事件。
- **自动触发的 CI 记录：** 代码/测试提交触发了 Runs #813 和 #814；两次 Ubuntu/Windows jobs 均为 `runner_id=0`、空 runner name、0 steps，测试命令没有执行。它们不是测试结果，也不改变“待 2026-12-02 左右额度重置后再正式测试”的安排。后续等待期只提交不匹配 workflow path filters 的文档更新，避免再次触发 hosted runners。
- **验证状态：未执行。** 不运行本地测试、不主动 rerun Actions；下一次正式 CI 检查仍安排在用户确认的额度重置日（预计 2026-12-02，届时先核实额度已恢复）。
- 当前代码提交：`b7e170ea525171a1d26c0f9604b863db19010887`。PR #1 仍须保持 Draft / Open / Unmerged。

## Actions 额度耗尽期间的开发策略 — 2026-11-20

- **暂停消耗 GitHub-hosted Actions 额度的尝试。** 用户提供的 Billing 页面显示 GitHub Free，本月 Actions compute 已用完（$12.00 used / $12.00 included），billable usage 为 $0（included usage discount 抵扣），Actions storage 为 0 GB / 0.5 GB；用户确认没有付款方式。页面当时显示 included usage 约 12 天后重置。
- 这与 Ubuntu/Windows jobs 在 Runner 分配前失败（runner_id=0、空 runner name、steps=[]）高度吻合，是目前最有力的故障解释；但 job payload 未返回明确 billing 错误，故记录为高可信诊断，不伪称已由错误日志直接证实。
- **费用约束：** 不要求用户添加银行卡，不启用付费超额用量，不调整预算来产生费用；未经用户明确授权，不执行任何可能产生费用的操作。不得为了免费 Actions 分钟擅自将私有仓库改为公开。
- **等待期策略：** 在 included usage 重置前，不再盲目 rerun 或 push 无意义提交触发 hosted runners。额度重置后，先运行 tests/test_csd_cross_episode_review.py focused suite；确认实际出现 checkout/测试 steps 后，再跑完整 Ubuntu/Windows matrix。未实际执行的测试继续标记为未验证。
- **研发不暂停：** 继续推进个体 AI 的完整目标，不把项目缩减为记忆插件。等待期可做低风险静态审查、设计收敛、测试审查和不依赖 Actions 的代码准备；但不得越过既定验证门槛。特别是 CSD 审查记录事件的专门回归测试尚未执行，因此在其 adversarial tests 实际通过前，不开始偏好/自我模型 reducer 的实现或 Life Engine 接线。
- **下一阶段门槛顺序：** (1) 静态复核并补强 CSD review-record 测试/实现；(2) hosted runner 恢复或经用户同意配置零费用 self-hosted runner 后，先执行 focused suite；(3) focused suite 通过后再执行完整 Ubuntu/Windows matrix；(4) 再推进 decision-time evidence revalidation 与 CSD-owned preference/self-model revision events/reducer；(5) 最后才评估 Life Engine 对已接受修订的读取与自主活动影响。Pending candidates 和 advisory review records 始终不得直接改变身份、偏好、目标或活动排序。
- **PR 安全约束不变：** PR #1 保持 Draft / Open / Unmerged；不合并、不 rebase、不 force-sync、不擅自同步分叉分支。


## Live continuation audit — 2026-11-26 (Goal outcome lifecycle)

- Re-fetched all three governing documents and PR #1 before continuing. PR #1 is Open / Draft / Unmerged, targets `main`, and its live head was `6ee46838e90ce468c76bc7cd004e70415a356cb5` at the start of this continuation. The active branch name is unchanged.
- Reconciled the current design position: Motivation `origin_class` is evidence provenance, not ownership; Goal activation is intention only, not execution; the existing Goal lifecycle does not yet establish completion, abandonment, expiry, blockage, supersession or outcome learning.
- Added design §3.14 to `docs/design/cross-episode-evidence-and-preference-revision-contract.md`. It separates intention state, ASM execution history, observed outcome evidence and CSD outcome decisions; defines proposed Goal lifecycle vocabulary and fail-closed transition rules; requires criterion-matching evidence for completion; and keeps outcome learning separate from Motivation, user preference, AI-owned interest and self-model revisions.
- This is a design/documentation change only. No source code or tests were changed or executed. No local tests, compile checks, Actions reruns or external platform operations were performed.
- The last specifically known Actions run remains #814 (ID `44600378390`). The current available workflow lookup for the documentation head returned no PR-triggered runs; it does not establish a newer push-run inventory. Do not infer that CI is green. The known #814 runner-allocation diagnosis and quota wait remain unchanged pending the planned Billing check around 2026-12-02.
- Implementation gate remains closed: after Billing confirms included Actions usage has reset, run `tests/test_csd_cross_episode_review.py` first, verify actual checkout/test steps and a pass, then run the full Ubuntu/Windows matrix. No paid usage is authorized.
- Next design task: specify how outcome evidence can inform future planning without turning a single result into an unjustified preference/self-model change; then reconcile the progress and handoff documents. PR #1 must remain Draft / Open / Unmerged; do not merge, rebase, force-sync or synchronize the fork.


## Outcome-to-planning feedback boundary — 2026-11-26

- Added design §3.15 to the cross-episode contract. It separates episode-local results, contextual planning constraints, reusable strategy hypotheses, and durable preference/interest/self-model revisions.
- The central rule is that learning which method worked in a context is not evidence by itself of what the AI likes, what it values, or what its global capabilities are. Durable identity/preference changes still require the separate owner-aware CSD revision path.
- Specified evidence attribution, distinct-episode independence, counterexample preservation, context/freshness scope, provider proposal limits, and the rule that planning may consult accepted scoped lessons without being forced to act.
- Added adversarial design tests for single-episode overgeneralization, duplicate retries, contradictory outcomes, stale/context-mismatched lessons, changed runtime versions, tampered provenance and Recovery consistency.
- Design only: no code or tests changed or executed. The verification gate and 2026-12-02 Billing-first test schedule are unchanged.
- Design document update commit: `cb6ba5a28744da7480286dca12ddf567aca6d9aa`. The progress update itself follows the previous documentation head; re-fetch the final live branch/PR state after handoff synchronization.


## Cross-contract consistency audit and state-version clarification — 2026-11-26

- Re-read design §§3.11–3.15 alongside the platform/runtime adapter contract and the current project/handoff documents.
- The architecture's authority boundaries are consistent with the new Goal outcome design: CSD owns durable cognitive decisions; ASM owns authorization/dispatch/verification of side effects; adapters only provide bounded observations/capabilities; Life Engine deliberates but does not write CSD state or bypass ASM.
- Confirmed the implementation/design distinction: §3.13 describes what the current Motivation/Goal code actually implements; §3.14–3.15 specify future lifecycle and learning behavior, not present runtime capability. No current Goal completion/outcome-learning implementation is implied.
- Found one underspecified integration point: how Goal outcome decisions and separately accepted planning lessons affect the shared CSD state version. Added §3.16 to define distinct evidence/proposal/decision/lesson stages, one state-version increment per accepted authoritative transition, no increment for advisory records, stale-proposal behavior, planning-projection scope/freshness, and Recovery/test requirements.
- This prevents an outcome from implicitly creating a lesson, a lesson from implicitly completing a goal, or a planning hint from granting Life Engine/ASM authority. A goal decision and a separately accepted reusable lesson are two distinct state transitions; each advances the version once. One atomic multi-field event, if ever supported, advances it once.
- Design-only documentation change. No source code or tests were modified or executed. No local tests, compile checks, or Actions reruns were performed.
- Design contract update commit: `adcd4074d150ecac6dc86aad8b789f515f06bafc`. Formal test gate and Billing-first checkpoint around 2026-12-02 remain unchanged.


## Live continuation audit — 2026-11-26 (subject ownership and evidence attribution)

- Re-fetched the active branch documents, PR #1, the platform/runtime adapter contract, and the current cross-episode proposal implementation. PR #1 was Open / Draft / Unmerged, base `main`, head `2d8b7c30a31c5a3a93b98ddc0122eb9e89561368`; no merge or branch synchronization was performed.
- Static code inspection of `core/csd/cross_episode_proposals.py` confirmed v1 already binds `preference_candidate` to owner `user` and `interest_candidate` to owner `ai`, with separate non-sensitive domain allowlists. The append/read validation repeats this pairing. This is a coarse type-confusion guard, not a complete semantic ownership model.
- Identified the missing distinctions: CSD state authority, claim subject class, canonical subject reference, and evidence provenance/origin are separate concepts. Motivation `origin_class` remains evidence provenance, not claim subject.
- Added design §3.17 defining separate user-preference, AI-owned-interest and AI-self-model claim families; canonical host/CSD-supplied subject references; subject-attribution evidence requirements; operational criteria for meaningful AI-selected interest evidence; correction/challenge/conflict authority; and adversarial tests.
- Key safeguard: user-requested work, passive exposure, autoplay, mandatory/scheduled activity, and model-generated self-description alone cannot establish an AI-owned interest. AI interest is an operational pattern of attributable, meaningful self-selected activity, not a claim of consciousness or human-like feelings. AI interest and capability/self-model claims remain separate.
- §3.17 is design only. No source code or tests changed or executed. No local tests, compile checks, Actions reruns, external platform operations or paid usage were performed.
- The implementation gate remains closed. Around 2026-12-02, check Billing first; if included usage has reset, run `tests/test_csd_cross_episode_review.py` focused suite, verify actual test steps execute and pass, then run the full Ubuntu/Windows matrix. Do not run local tests or paid Actions before that checkpoint.
- The active branch and PR head must be re-fetched after the document synchronization below. PR #1 must remain Draft / Open / Unmerged; do not merge, rebase, force-sync or synchronize the fork.


## Live continuation audit — 2026-11-26 (interaction-choice evidence provenance)

- Continued the subject-ownership audit into `core/csd/motivation.py`, `core/csd/cognitive.py`, `core/csd/goals.py` and `adapters/contracts/observation.py`.
- The existing interaction event has useful checks: enumerated evidence kinds/origins; earlier-event binding for user-request/platform-recommendation origins; meaningful alternative set and selected-item membership for voluntary selection/return visits; same-subject/same-item chronology for return visits; and adapter source/component string consistency.
- Important limitation: current `subject_ref` is only checked as non-empty; choice-set entries are strings rather than resolved canonical option records; adapter source/component matching is not trusted-host attestation; and the generic public event-submit guard does not reserve the interaction event family to an internal CSD attestation path. Provenance labels such as `internal_state` or `self_commitment` alone do not prove a genuinely optional, non-scheduled, non-user-requested choice.
- Added design §3.18: current interaction events remain useful provenance-tagged Motivation evidence, but must not be upgraded into proof of AI agency. Future AI-interest evidence needs canonical AI subject binding, CSD/host-validated decision and choice-set lineage, trusted adapter provenance, causal trigger preservation, and append/direct-read/Recovery validation.
- No source code or tests changed or executed. No local tests, compile checks, Actions reruns, platform access or paid usage occurred. The 2026-12-02 Billing-first verification gate remains unchanged.


## Live continuation audit — 2026-11-26 (end-to-end subject identity chain)

- Traced observation v2 actor/account provenance through interaction events and into Motivation/Goal.
- Observation v2 can retain optional account/context/actor/role references, but these remain external, untrusted provenance; they are not a canonical CSD subject registry.
- The interaction validator checks a non-empty `subject_ref` and earlier source-observation kind for user-request/platform-recommendation origins, but the inspected path does not bind that subject to a host-resolved actor identity or later candidate subject. It also does not separate the event speaker/actor from the person a claim is about.
- Added design §3.19 requiring canonical host/CSD subject IDs, trusted account/actor mapping, separate evidence-actor and claim-subject fields, same-subject evidence bundles, cross-event Motivation/Goal/candidate binding, and versioned identity mapping/Recovery.
- Third-party preference/personality inference is excluded from the initial scope absent a separate consent/privacy design. Mixed-subject evidence cannot be pooled to inflate confidence.
- Design only: no identity registry, source binding, code or tests were changed or executed. No local tests, compile checks, Actions reruns or paid usage. The 2026-12-02 Billing-first test gate remains unchanged.


## Live continuation audit — 2026-11-26 (QQ multi-user and Private Home reconciliation)

- Cross-checked §§3.17–3.19 against the platform/runtime adapter contract and the autonomous-life Private Home design.
- No architectural contradiction found. QQ's initial receive-first contract already preserves account, conversation and sender provenance; it does not make the group or bot account the cognitive subject. The Private Home is already defined as the AI individual's workspace, separate from CSD and external chat content.
- Added design §3.20 to make the identity boundaries explicit: each QQ sender maps independently to a canonical user subject; group/quoted/third-party content is not silently attributed to the sender; evidence from different people cannot be pooled; Private Home storage does not turn user/external content into AI-authored experience; and AI-individual identity survives runtime/provider/adapter replacement.
- Canonical subject registry, QQ account/actor mapping, and Private Home identity binding remain unimplemented. No source code or tests changed or executed. No local tests, compile checks, Actions reruns, external account operations or paid usage occurred.
- The formal verification gate remains unchanged: check Billing around 2026-12-02; if usage has reset, run the focused cross-episode review-record suite first, then the full Ubuntu/Windows matrix only after the focused suite passes.


## Live continuation audit — 2026-11-26 (implementation sequence and first vertical slice)

- Rechecked live PR #1 and the active branch before planning: PR remains Open / Draft / Unmerged, base `main`; head at start of this continuation `749f35d9b14ae90059b89d554339c3d15bd3e6aa`.
- Inspected CSD event validation and append paths. The event store has a closed event-family allowlist, internal-only reserved decision families, immutable event envelopes, duplicate checks and direct-read integrity validation. A future identity registry must integrate into these paths and Recovery; it must not be implemented as an untrusted side table or model-supplied field.
- Added design §3.21 with a staged implementation sequence. Stage 0 is the unchanged Billing-first focused/full hosted test gate. Stage 1, the first code slice after that gate, is a CSD-owned canonical subject registry plus trusted host identity binding, separate identity_version, immutable relink/revoke history, public-submit guards and Recovery validation.
- Stage 1 deliberately does not implement preference/interest reducers. It first establishes stable AI-individual identity, per-user identity isolation, and trusted account/actor mapping without storing raw platform credentials or inferring cross-platform identities.
- Stages 2–4 then bind observation/interaction evidence, Motivation/Goal/cross-episode subject lineage, and only later accepted preference/interest/self-model revisions and downstream projections.
- No source code or tests changed or executed. No local tests, compile checks, Actions reruns, external account operations or paid usage occurred. The 2026-12-02 Billing-first verification gate remains unchanged.


## Live continuation audit — 2026-11-26 (platform identifier privacy and key lifecycle)

- Traced the concrete QQ path: SurfCore `sender_ref` becomes ObservationEvidence `actor_ref`; `account_ref`, `context_ref`, `actor_ref` and other references are then copied by `adapters/csd_mapping.py` into durable Observation v2 payloads. CSD currently checks these values are non-empty strings, not that they are opaque.
- Found SurfCore `observation_id` is derived with unkeyed SHA-256 over platform/account_ref/record_id. This is deterministic but must not be treated as a privacy-safe pseudonym when inputs may be guessable.
- Added design §3.22 requiring host-side pseudonymization before CSD append, keyed/domain-separated references, distinct namespaces for account/actor/conversation/resource, protected host key custody, explicit key rotation/loss behavior, coordinated key+database backup, and a reviewed policy for legacy events that already contain raw identifiers.
- New writes must not persist raw QQ identifiers or credentials in CSD events/projections/logs/model context. Legacy immutable events are not rewritten or silently rebound; they remain unverified until an explicit migration/retention policy is approved.
- This is design-only. No code/tests changed or executed; no local tests, compile checks, Actions reruns, external platform operations or paid usage. Stage 0 Billing-first verification gate around 2026-12-02 remains unchanged.


## Live continuation audit — 2026-11-26 (trusted-host placement and revised first slice)

- Audited the worker and persistence boundary after §3.22. `WorkerHost` accepts an injected executor; it is not itself an OS sandbox, and the worker design explicitly says the production Windows executor and Linux sandbox are not implemented.
- Current worker-safe SurfCore mapping emits raw account/context/actor references in ObservationEvidence; host-only CSD mapping copies them directly into a public-submittable Observation v2 event. No identity service or key provider exists.
- `CognitiveMemoryStore` uses a caller-supplied SQLite path (WAL/FULL defaults) and immutable event/payload tables, but has no identity-key or coordinated backup/restore contract. Event replay cannot recreate a missing external HMAC key.
- Added design §3.23 and revised the first implementation into Stage 1A (host-side identifier pseudonymization and host-attested observation path), Stage 1B (CSD canonical subject registry/bindings), and Stage 1C (coordinated key/database backup, restore and rotation).
- Critical placement: worker never receives identity key, CSD path or subject authority. Raw identifiers may be transient worker output only; trusted host pseudonymizes before durable CSD/log/prompt/projection paths. Legacy Observation v2 stays explicitly unbound.
- No code or tests changed or executed. No local tests, compile checks, Actions reruns, external account operations or paid usage. Stage 0 Billing-first focused/full hosted test gate remains unchanged.


## Live continuation audit — 2026-11-26 (Stage 1 acceptance matrix and source footprint)

- Inspected current relevant test inventories and the workflow path filters. Existing focused coverage includes SurfCore mapping, Observation v2, worker host, CSD cognitive event-store, and a separate `CSDStore` SQLite backup suite; the latter must not be mistaken for coverage of `CognitiveMemoryStore` identity-key recovery.
- Confirmed `.github/workflows/csd-cognitive-slice.yml` path filters include `core/csd/**` and `adapters/**` for push and pull request. It explicitly lists existing adapter/CSD tests; new standalone test files should be added to the explicit list as well.
- Added design §3.24 with a bounded proposed source footprint and focused acceptance suites for Stage 1A host pseudonymization, Stage 1B CSD subject registry, and Stage 1C coordinated key/database recovery. Each stage must pass focused hosted tests and then the full Ubuntu/Windows matrix before the next stage.
- No source/test files were created or changed; no tests or Actions were run. No local testing, runner reruns, external platform operations or paid usage occurred. Stage 0 Billing-first gate remains in force.


## Live continuation audit — 2026-11-26 (legacy Observation v2 write-bypass review)

- Re-read the current source after the §3.22–3.24 identity/privacy design. Confirmed `adapters/platforms/surfcore/mapping.py` still exposes `map_surfcore_record_to_csd_event()` and `map_surfcore_qq_batch()`, which can construct CSD Observation v2 events directly from raw SurfCore references. The helpers are in the worker-safe mapping module; their “host-only” docstrings/lazy imports do not enforce a trust boundary.
- Confirmed `adapters/csd_mapping.py::observation_evidence_to_csd_event()` copies account/context/actor and other source references into the durable v2 payload without pseudonymization.
- Confirmed `core/csd/cognitive.py::_validate_event()` publicly allows `OBSERVATION_EVENT_V2`; `submit_event()` therefore accepts new raw-reference v2 events. The v2 validator checks shape, content digest, coverage and `untrusted=true`, but not opaque identity references or trusted-host provenance.
- This means adding an HMAC helper alone would leave a bypass. Design §3.25 now requires separate historical v2 read/Recovery compatibility, closure of raw v2 public new-write paths, a new reserved host-attested write path, relocation of CSD conversion out of the worker-safe mapper, and adversarial append/direct-read/Recovery tests.
- The worker host remains an injected-executor interface, not a production OS sandbox. Identity keys must remain host-only; do not claim untrusted worker isolation until the real Windows/Linux isolation gates pass.
- Design-only update. No source/test files changed or created, no tests/compile checks/local tests/Actions reruns, no platform operations and no paid usage. PR #1 remains Open/Draft/Unmerged. The Stage 0 Billing-first checkpoint around 2026-12-02 remains unchanged.


## Live continuation audit — 2026-11-26 (existing QQ journal HMAC boundary)

- A deeper source check qualified the prior identity-privacy finding: `integrations/surfcore-qq-journal/observation-journal.mjs` already applies HMAC-SHA-256 with domain separation to QQ account, conversation, sender, source-message and record references before persisting its JSONL journal. It requires a host-supplied 32-byte key and a secure-directory ACL callback, validates `hmac:v1` reference shapes on recovery, and rejects malformed journal records.
- The existing Node test explicitly verifies that a captured private QQ journal record does not contain the raw bot account ID, sender ID or source message ID. Therefore, the normal dedicated QQ journal path must not be described as currently persisting raw QQ IDs.
- Remaining gaps: no repository-owned key provider/bootstrap, key ID/version, rotation or dual-key migration, coordinated journal+CSD backup/restore, or proven production key storage. The HMAC key and directory ACL remain caller-supplied responsibilities.
- The downstream Python mapper still derives a second unkeyed SHA-256 observation ID from the references and accepts arbitrary DTO values; it does not itself enforce that inputs came from the protected QQ journal. The generic public CSD Observation v2 path also remains able to accept raw reference strings from other callers.
- Updated design §3.26 to distinguish the existing QQ journal protection from the still-open generic mapper/CSD bypass and key-lifecycle work. Reuse the existing domain-separated HMAC behavior where appropriate rather than inventing an unrelated scheme.
- Static/design only; no source/test changes or execution, no Actions reruns, no local tests, no platform operations or paid usage. Stage 0 Billing-first gate remains unchanged.


## Live continuation audit — 2026-11-27 (QQ journal integrity and rotation continuity)

- Re-read the active branch's current design, progress ledger, handoff, QQ journal implementation/tests, SurfCore mapper, CSD mapper and CSD event validation. Branch `feature/csd-cognitive-memory-slice` currently points to `b7ff0520bba9fbe9a019225ed0998fa1b1c82eaa`; PR #1 remains Open / Draft / Unmerged with the same head and base `main`.
- Confirmed the dedicated QQ journal HMACs identifier references, but the HMACs do not authenticate the complete persisted record body or message content. `recover()` performs schema/reference/cursor checks only; `readPage()` rereads and parses records without rerunning the validator. A valid-schema content edit can therefore evade the current structural checks, and post-open file edits are not revalidated on page read.
- Confirmed rotation continuity is not implemented: references carry `hmac:v1` scheme prefix but no key ID; `streamRef` depends on the current key; recovery compares every old record against the newly derived stream reference. A replacement key therefore cannot reopen the existing journal through a supported rotation path.
- Added design §3.27 requiring authenticated full-record integrity, per-record key ID/version, stable opaque stream identity, key-ring/dual-key rotation, page-time verification, resumable rotation and coordinated journal+CSD+key backup/restore, with adversarial tests.
- This qualifies the earlier positive finding: identifier pseudonymization is present, but it is not full journal integrity or key-rotation support. HMAC provides integrity/authentication, not encryption.
- No source/test files changed or executed; no local tests, compile checks, Actions reruns, platform operations, paid usage, merge, rebase or fork sync. The 2026-12-02 Billing-first Stage 0 test gate remains unchanged.


## Live continuation audit — 2026-11-27 (QQ journal account-scope and pseudonym linkability)

- Rechecked the exact active branch ref and PR #1: branch/PR head before this documentation-only update was `ee465fbf5527bb5abcc9194678150e013735530e`; PR #1 remains Open / Draft / Unmerged, base `main). The latest source-code checkpoint remains `b7e170ea525171a1d26c0f9604b863db19010887`; subsequent commits are documentation-only. The branch ref API, not the older cached branch-list response or stale hashes embedded in prior notes, is authoritative.
- Audited `integrations/surfcore-qq-journal/observation-journal.mjs` against the existing journal v1 contract. `streamRef` is account-derived, but `conversationRef`, `senderRef`, `externalRef` and `recordId` omit the account stream scope from their HMAC inputs.
- With a shared HMAC key, identical sender/conversation/source-message inputs under different QQ bot accounts therefore yield identical corresponding pseudonyms. The API accepts a caller-supplied key and does not enforce a distinct key per account; relying on per-account key uniqueness is unsupported. The journal v1 design already says the opaque account/stream reference must participate in record identity.
- This creates cross-account linkability and possible duplicate record identities. It must not be used to infer that two account-scoped QQ senders are one canonical user; cross-account linking remains explicit and CSD-owned.
- Added design §3.28: account-bound domain-separated pseudonyms, canonical tuple encoding, legacy v1 compatibility, same-key cross-account adversarial tests, stable within-account deduplication and explicit canonical-subject linking.
- No source/test files changed or executed; no local tests, compile checks, Actions reruns, platform operations, paid usage, merge, rebase or fork sync. Run #814 remains the latest inspected Actions run; both jobs failed before runner allocation with `runner_id=0`, no runner name and `steps=[]`. The 2026-12-02 Billing-first Stage 0 gate remains unchanged.

## Live continuation audit — 2026-11-27 (QQ pseudonymization and trusted-host verification)

- Re-read the live branch source at `ee465fbf5527bb5abcc9194678150e013735530e`, including the SurfCore journal, Python mapper, worker host/protocol, CSD mapper, and focused adapter tests. PR #1 remains Draft / Open / Unmerged.
- Correction to the 2026-11-26 shorthand: the intended QQ journal path does **not** simply emit raw QQ identifiers. `integrations/surfcore-qq-journal/observation-journal.mjs` derives `account_ref`, `conversation_ref`, `sender_ref`, `external_ref`, and `record_id` with domain-separated HMAC-SHA-256, validates their `hmac:v1:<hex>` shape, and stores the opaque DTO. The journal design also specifies a dedicated key separate from the bearer credential and restrictive local key-file permissions.
- The important remaining gap is downstream trust enforcement: `adapters/platforms/surfcore/mapping.py` checks identity-reference fields as non-empty strings, not as the expected opaque form; `map_surfcore_record_to_csd_event()` then calls the host-side CSD mapper; and `adapters/csd_mapping.py` copies those references into durable Observation v2 payloads. Observation v2 validation likewise does not prove that these references were issued by the trusted journal/host. A malformed or compromised upstream worker/result could therefore submit a raw identifier or spoof an identity reference unless the trusted host independently validates/attests the provenance.
- `observation_id` is a separate unkeyed SHA-256 derivation over platform, account_ref and record_id. In the intended QQ journal flow those inputs are already HMAC-derived, so this is not evidence that raw numeric QQ IDs are directly hashed into the durable event. It remains a deterministic event identifier, not a canonical subject ID or an authentication proof.
- The journal constructor currently receives `hmacKey` and `secureDirectory` from its caller. The checked-in tests use a fixed fixture key and no-op ACL callback. The repository does not yet provide an end-to-end production key provisioning/storage/rotation path, authenticated journal-to-host provenance, or coordinated HMAC-key + CognitiveMemoryStore backup/restore. The journal design describes desired key custody, but the production lifecycle is not implemented by this module alone.
- `WorkerHost` validates the worker protocol and reconstructs untrusted evidence, but its injected executor is not itself an OS sandbox. No production Windows executor or Linux sandbox is complete. The worker must never receive the identity key, CSD path, or canonical-subject authority.
- Updated Stage 1A review target: make the trusted host the enforcement point for opaque-reference provenance before any durable CSD/log/prompt/projection write; reject unverified or malformed identity references; preserve legacy events as explicitly unbound; add adversarial tests for raw-ID injection and forged HMAC-shaped references. Do not treat regex shape validation alone as proof of authenticity. Stage 1B remains the CSD-owned canonical subject registry; Stage 1C remains coordinated key/database lifecycle and recovery.
- No source code or tests changed or executed in this audit. No local tests, compile checks, Actions reruns, platform account operations, or paid usage occurred. Stage 0 remains unchanged: around 2026-12-02, check Billing first; run the focused `tests/test_csd_cross_episode_review.py` suite only if included Actions usage has reset; run the full Ubuntu/Windows matrix only after the focused suite passes.
- Latest live branch HEAD at audit start: `ee465fbf5527bb5abcc9194678150e013735530e`. The most recent visible Actions run for this branch remains Run #814 (2026-11-19), failing before runner allocation; it is not a test result. PR #1 must remain Draft / Open / Unmerged.

## Live continuation audit — 2026-11-27 (CSD provenance, public submit and prompt minimization)

- Traced the full path through `worker_protocol.py`, `WorkerHost`, `csd_mapping.py`, CSD validation/append/direct read/Recovery, `prior_memory_context.py` and `openai_compatible_provider.py`.
- CSD Observation v2 is stored as a complete immutable event payload; it has no separate observation projection in the current reducer. Direct `get_event()` returns the full payload. Recovery repeats the current Observation v2 schema checks, which validate reference fields as non-empty strings but do not authenticate their issuer.
- The public `submit_event()` path accepts Observation v2. Its deterministic event ID/correlation/source check prevents inconsistent labels, but a caller can supply those matching strings; this is not trusted-host attestation. The new attested observation family must be reserved for an internal host path.
- Existing prompt minimization is positive: the cloud proposal provider sends source text, observation event ID and bounded prior-memory context. Prior-memory context filters provenance to event IDs, locator kind/unit/start/end and quoted text; it does not copy account/context/actor refs. Inspected WorkerHost and worker-entrypoint errors are generic; QQ journal logs reason codes. This is a scoped review, not a repository-wide no-leak guarantee.
- Added design §3.26 to correct the overbroad §3.22 wording: the intended QQ journal already HMACs key identity references, but Python mapping/protocol/CSD do not authenticate the returned references; journal key provisioning and authenticated delivery are not implemented end to end.
- Stage 1A now explicitly requires an authenticated journal-to-host provenance contract, a reserved host-attested Observation event/API, public-submit forgery rejection, and direct-read/Recovery verification. An HMAC-shaped string or self-declared source field is not proof. The exact attestation mechanism remains a design decision pending confirmation of SurfCore trust placement/key custody.
- No source/test changes or test execution. No local tests, compile checks, Actions reruns, external platform operations or paid usage. Stage 0 Billing-first gate unchanged.

## Live continuation audit — 2026-11-27 (attestation design direction)

- The normal QQ journal pseudonymizes IDs before its DTO reaches the Python mapper. Therefore, host-side HMAC of returned opaque strings alone cannot authenticate their issuer; it only pseudonymizes an untrusted string again.
- Added design §3.27 recommending authenticated journal output (signed/MACed record or batch bound to schema, adapter identity/version, stream, cursor range, ordered records and content/provenance digest), verified by the trusted host before CSD mapping. The worker transports but cannot mint or alter the proof.
- Separate pseudonymization and attestation keys. Prefer asymmetric signing if the private key can be isolated from workers and other untrusted plugins; a shared MAC is acceptable only if both trusted endpoints can protect the secret. Verify SurfCore's actual plugin/process isolation before choosing key placement.
- The attestation proof and key ID/version must be retained so CSD direct reads and Recovery can re-verify it. Public Observation v2 remains legacy/unbound; the new host-attested event family is internal-only. Cryptographic primitive and wire format remain open pending runtime trust-boundary confirmation.
- No source/test changes or test execution. No local tests, compile checks, Actions reruns, platform operations or paid usage. Stage 0 Billing-first gate unchanged.

## Live continuation audit — 2026-11-27 (QQ journal production-wiring check)

- Inspected the complete repository tree for `integrations/surfcore-qq-journal/`. It contains the journal module, policy module and unit test only; no production caller, plugin registration, HTTP route/server, startup/bootstrap or package manifest was found. The only in-repository call to `createObservationJournal()` in the inspected integration is the test fixture.
- Corrected the wording in design §§3.26–3.27: the HMAC logic is implemented in an isolated module, but there is no evidence it is wired into a live SurfCore ingress. Unit tests establish module behavior, not production deployment.
- Consequently, do not claim a working QQ→journal→worker→CSD pipeline or that live QQ identifiers currently enter CSD. The code does show that mapper/CSD interfaces would accept unverified reference strings if invoked with such DTOs; the production ingress and host attestation are missing.
- Stage 1A now begins by defining and wiring the actual trusted ingress, including key bootstrap/ACL, authenticated journal-to-host delivery, host-only CSD append, cursor/checkpoint ordering, and end-to-end replay/fail-closed tests. Reuse the isolated journal only after confirming actual SurfCore process placement.
- No local SurfCore runtime was inspected or modified; no QQ account was connected and no live message was read. No source/test changes or test execution. Stage 0 Billing-first gate unchanged.

## Live continuation audit — 2026-11-27 (SurfCore process topology and capture point)

- Read-only source review of current public upstream `Mieksido/surfcore`: main is v0.8.9 at `0ce8580048d3dddb21860114edb8b115d5d79d1e`. Project blueprint remains pinned to v0.8.8 `0deb8261afe4c31b3127759ee4de36a1439cf422`. User-local installation was previously recorded as v0.8.8 at `E:\deepseek（chajian）\SurfCore`; exact local commit remains unknown and must be inspected before any patch.
- Confirmed DSH plugin host and QQ Bridge are separate processes; extensions are dynamically imported into the DSH plugin process, are not OS sandboxes, and their local event bus does not receive raw QQ message callbacks.
- Confirmed raw OneBot messages arrive in `src/bridge.js` via private/group callbacks. Correct observation tap: after self-message rejection, before the original `handleIncoming()` call; capture errors must never change the existing QQ chat path.
- Existing `qq-public-feed.jsonl` is a separate group feed that persists group/sender IDs and sender display name. It must not be repurposed as CSD observation ingress; broader local-file privacy is a separate review.
- Bridge already imports `hardenDir`; `src/state-acl.mjs` exports `hardenFile`. These are candidate ACL primitives, not yet integrated with the journal key lifecycle.
- No local SurfCore files were read or modified, no account connected, no live messages read. No source/test change or execution. Stage 0 gate unchanged.

## Live continuation audit — 2026-11-27 (legacy bridge identifier logging)

- Targeted review of current SurfCore v0.8.9 `src/bridge.js` and `src/sensitive.js` found existing local paths that retain raw QQ identifiers: `convKey(kind,id)` includes the raw conversation ID; unauthorized/deny logs interpolate that key and sender ID; the log redactor targets paths/secrets but not QQ numeric IDs; and `qq-public-feed.jsonl` persists groupId/senderId/senderName.
- This is a legacy SurfCore log/feed issue, not proof of an active CSD ingress. It means the project must not claim that all local logs/files are free of raw QQ IDs. The new journal still must guarantee no raw identifiers in its own records, diagnostics, CSD, prompts or projections.
- Keep the legacy feed separate. If the whole installation needs a stronger privacy guarantee, track a separate SurfCore change with schema versioning, future-write redaction/pseudonymization and explicit historical log/feed/backup retention handling. Do not silently rewrite or delete old files.
- No source/local file changes, no tests, no QQ account operations. Stage 0 gate unchanged.


## SQLite concurrency traceback received — 2026-11-27

- The owner supplied the retained WorkBuddy output from the deleted local clone. The concurrent-writer failure is now pinned to `tests/test_csd_store.py:217` calling `CSDStore.submit_event`, with the actual exception raised at `core/csd/store.py:212` on `self.connection.execute("BEGIN IMMEDIATE")`: `sqlite3.OperationalError: attempt to write a readonly database`.
- The test closes the fixture's initial store, then starts 20 submissions across 8 threads; each task constructs its own `CSDStore` against the same database with a 10-second busy timeout. The constructor currently executes `PRAGMA journal_mode=WAL`, `PRAGMA synchronous=FULL`, and schema-version initialization for every connection.
- **Root cause remains unproven.** The concurrent WAL/bootstrap sequence is a credible suspect, but the traceback alone does not prove it. WorkBuddy's proposed module-level initialization lock is a hypothesis, not yet a validated fix. The supplied traceback does not include `sqlite_errorcode`, `sqlite_errorname`, Python/SQLite runtime details, or the resolved database and sidecar paths. Do not add generic retries or alter WAL/FULL durability based only on this evidence.
- Next diagnostic should capture, at the failing exception boundary, `exc.sqlite_errorcode`, `exc.sqlite_errorname`, the resolved database path, and existence/read-only/ACL state of the parent directory plus `-wal`/`-shm` files. It should also record Python and SQLite versions. Then isolate constructor/bootstrap concurrency from concurrent `BEGIN IMMEDIATE` writes. Only implement a synchronization change if that experiment identifies the race; retain WAL and FULL durability unless evidence justifies a separately reviewed design change.
- A separate `test_worker_windows_process.py:66` cleanup error ending in WorkBuddy sandbox `sitecustomize.py`'s batch-delete guard is environment instrumentation, not evidence of a repository defect; do not change project cleanup code for it.
- No code was changed and no test was executed in this follow-up. The two prior fixes remain unverified. PR #1 remains Draft / Open / Unmerged; never merge.


## SQLite static audit — WAL semantics clarified — 2026-11-27

- Re-read the live `core/csd/store.py` and the full `test_multiple_connections_serialize_concurrent_writers` test at the current branch head. The test closes the fixture connection, then each of 8 worker threads constructs its own store and submits one of 20 events. The failing operation remains the first `BEGIN IMMEDIATE` in `submit_event`.
- SQLite's official WAL documentation states that WAL mode is persistent across close/reopen and is shared by all connections to the same database once enabled. Therefore, reissuing `PRAGMA journal_mode=WAL` on every connection is unnecessary as a steady-state configuration step; it is a candidate to remove from the per-connection path after a safe bootstrap design is established. This fact alone does **not** prove that the repeated pragma caused the reported readonly error. Reference: https://www.sqlite.org/wal.html (sections 3.3 and 5).
- SQLite documents that WAL needs the database directory to support creation/access of the `-wal` and `-shm` files; a read-only WAL database can only be opened under specific conditions (existing readable sidecars or writable parent directory, among others). This makes directory/sidecar permissions a concrete alternative to a pure writer-lock race. Reference: https://www.sqlite.org/wal.html (section 5).
- SQLite serializes writers itself; only one writer can write at a time. A lock-contention failure is normally distinguished as `SQLITE_BUSY`, whereas the reported message says readonly. A generic retry/busy-timeout change is therefore not an evidence-based fix for this traceback. Reference: https://www.sqlite.org/isolation.html and https://www.sqlite.org/wal.html.
- Current implementation does not expose diagnostic context when `BEGIN IMMEDIATE` fails. A narrowly scoped follow-up diagnostic should capture `sqlite_errorcode`, `sqlite_errorname`, `sqlite3.sqlite_version`, Python version, resolved DB path, and metadata for the parent directory plus DB/`-wal`/`-shm` (existence, size, readonly attribute/permission bits). Also record the connection's `PRAGMA journal_mode`, `PRAGMA locking_mode`, and `PRAGMA database_list` before closing it. Avoid mutating ACLs or deleting sidecars during diagnosis.
- **Decision:** no production code change yet. Do not introduce a process-global lock as the assumed fix: it would serialize threads only within one interpreter and would not establish cross-process correctness. First isolate (a) simultaneous connection/bootstrap with no writes, (b) concurrent writes through already-open connections, and (c) the current combined test. Preserve WAL and `synchronous=FULL` during all comparisons.


## CSD persistence audit — lifecycle, transaction failure, Recovery concurrency — 2026-11-27

Static review of the live `core/csd/store.py` and `tests/test_csd_store.py` identified three additional persistence risks. These are code-inspection findings, not reproduced failures; no implementation changes or tests were made in this audit.

1. **Constructor cleanup gap:** after `sqlite3.connect()` succeeds, connection setup (PRAGMAs and `_initialize_schema()`) runs without a protective cleanup path. If a later setup/schema statement raises, the partially initialized connection is not explicitly closed. If schema bootstrap fails after its explicit `BEGIN IMMEDIATE`, the connection may also retain an open transaction until it is closed. A narrow fix should close the connection on any constructor failure while preserving the original exception.
2. **Transaction exit failure handling:** `_Transaction.__exit__()` issues `COMMIT` directly when the body succeeds and `ROLLBACK` when it fails. If COMMIT itself raises, there is no explicit best-effort rollback based on `connection.in_transaction`. If rollback during exception unwinding also raises, it may mask the original application exception. A future change should preserve the primary exception and attach/chain cleanup failure rather than silently replace it.
3. **Recovery/write race:** `recover()` runs integrity checks, reads the event log, and reads snapshots before entering its final write transaction. Under WAL, a concurrent writer can commit after Recovery has read its event prefix but before Recovery begins the projection update. Recovery can then write a projection derived from the older prefix over the newer writer's projection. This is a logical lost-update race, distinct from the reported `SQLITE_READONLY` bootstrap/write failure. The safe design candidate is to acquire a write transaction before integrity/read/replay and keep it through projection replacement, so the validated prefix and replacement are one serialized operation. This should be paired with a deterministic concurrency regression test before implementation.

Additional transaction-boundary check: the schema bootstrap uses `isolation_level=None` and an explicit `BEGIN IMMEDIATE ... COMMIT` inside `executescript()`. Python documents that `executescript()` first commits a pending transaction; this connection is in SQLite autocommit mode before the script, so that documented pre-commit is not by itself evidence of a broken bootstrap transaction. Failure partway through the explicit script remains covered by the constructor-cleanup concern.

**Next safe sequence:** (a) prepare a focused test for constructor failure cleanup; (b) prepare tests for COMMIT/ROLLBACK error preservation using controlled connection wrappers or fault injection; (c) prepare a deterministic Recovery-vs-writer race test; (d) separately continue the original `SQLITE_READONLY` diagnosis with extended SQLite error code/name, Python/SQLite versions, resolved path, sidecar/parent metadata, and isolated bootstrap/pre-opened-writer scenarios. Do not conflate these issues or apply one generic lock/retry patch to all of them. Keep WAL and `synchronous=FULL` unchanged.

No code or tests were changed or executed. The two earlier targeted corrections remain unverified. PR #1 remains Draft / Open / Unmerged.


## CSD cleanup hardening — constructor and transaction exit — 2026-11-27

Implemented two narrowly scoped persistence hardening changes on the active feature branch:

1. `CSDStore.__init__` now closes the SQLite connection if any post-connect initialization step (row factory/PRAGMA/schema initialization) raises. Cleanup is best-effort and suppresses close-time failures so the original initialization exception is preserved.
2. `_Transaction.__exit__` now attempts rollback after a failed COMMIT only if the connection still reports an active transaction. If rollback also fails, the COMMIT exception remains primary and the rollback exception is chained as its cause. When the transaction body already raised, a rollback failure is chained beneath the original body exception rather than masking it. When no transaction remains active, no unnecessary rollback is issued.

Added regression tests for constructor connection closure after schema initialization failure, successful rollback after a failed commit, preservation of the body exception when rollback fails, and preservation of the commit exception when rollback also fails.

**Verification status:** these changes and tests were committed to GitHub but were not executed in this session. Do not describe them as passing. They do not resolve the original Windows `SQLITE_READONLY` issue and do not yet address the Recovery-vs-writer race. PR #1 remains Draft / Open / Unmerged.


## CSD Recovery serialization and SQLite diagnosis isolation — 2026-11-27

Implemented a Recovery concurrency correction. Public `recover()` now enters the store's `BEGIN IMMEDIATE` transaction before integrity checks, event/payload reads, snapshot validation, replay, and projection replacement. The full read/validate/rebuild/write operation therefore runs under one serialized write transaction; a concurrent writer cannot commit between Recovery's source read and projection replacement. This may hold the SQLite writer slot for the duration of a full replay, which is an intentional correctness tradeoff for this recovery path and should be measured later if event logs become large.

Added a deterministic concurrency regression test that pauses Recovery during replay, starts a writer through a pre-opened connection, and verifies that the writer cannot finish until Recovery releases its transaction; after both complete, the projection must include both events.

Also split the original concurrent-writer diagnostic into three cases:
- simultaneous connection/bootstrap with no writes;
- concurrent writes through connections opened before the worker threads start;
- the original combined open-and-write scenario.

The combined and bootstrap tests now attach diagnostics on failure: SQLite error code/name, Python and SQLite versions, resolved database path, parent writability, DB/WAL/SHM existence/size/mode/read-only metadata, and connection journal/locking/database-list PRAGMAs when a connection is available. No permissions or sidecars are changed by diagnostics.

**Verification status:** all changes and new tests are committed but have not been executed in this session. The original Windows `SQLITE_READONLY` cause remains unknown until these three cases run in the affected Windows environment or an equivalent environment. Do not claim the concurrency bug is empirically reproduced or that the fixes pass. Preserve WAL and `synchronous=FULL`; no generic retry, process-global lock, journal-mode switch, or durability downgrade was introduced. PR #1 remains Draft / Open / Unmerged.


### Follow-up review of Recovery and diagnostic tests — 2026-11-27

The Recovery-vs-writer regression test was adjusted so the writer connection is created and used in the same worker thread (respecting sqlite3's default thread affinity) and is already open before Recovery begins. The test pauses Recovery during replay, signals the writer's `BEGIN IMMEDIATE` through SQLite's trace callback, verifies the writer remains blocked, then checks the final projection contains both events.

The SQLite diagnostic helper additionally records the parent directory mode and the connection's `PRAGMA synchronous`. The three isolation scenarios remain: concurrent bootstrap/no writes, pre-opened concurrent writers, and the original combined open/write scenario.

Latest implementation commit: `920f56102abf35e7fa87d33ce569354bcb9c5700`. Latest test commit: `902e759867813c7e36ef0a8ce4ae09f0d66947ba`. The latest test refinements supersede the earlier test commit list in the previous checkpoint. No tests have been executed; all conclusions remain code-review/test-design status only.


## Static persistence follow-up — 2026-11-27

- Live branch ref was checked against GitHub: `feature/csd-cognitive-memory-slice` pointed to `ec0b5e6731c4f4ce293f432f8aac84e2914a3ba8` at the start of this audit. PR #1 was fetched directly and confirmed Open / Draft / Unmerged, base `main`. The current head commit has no associated workflow runs and no combined status entries; this is absence of CI evidence, not a pass.
- Static review of `CSDStore.recover()` confirms that `BEGIN IMMEDIATE` encloses integrity checks, event/payload validation, snapshot selection, replay, and projection replacement. Existing recovery tests cover snapshot-plus-tail replay, corrupt-snapshot fallback, corrupt-payload fail-closed behavior, and process interruption during event append / after commit. No snapshot regression was identified by this static pass. A dedicated process-interruption test during Recovery itself remains a useful future regression case; no claim of crash-test coverage for Recovery is made.
- **Confirmed test-diagnostics defect:** `sqlite_environment_diagnostics()` calls `path.parent.stat()` outside its best-effort error handling. If the parent directory disappears or metadata access raises `OSError`, the diagnostic helper can mask the original SQLite exception. Fix this when code/test edits are permitted by recording the metadata error as a diagnostic field instead of raising.
- **Minor Recovery test cleanup weakness:** the writer thread calls `writer.close()` before `writer_done.set()` in the same `finally` block. If close itself raises, the completion signal is skipped and the close exception is not added to `writer_errors`. When test edits are permitted, put the signal in a nested `finally` and capture close failures.
- The Recovery concurrency test's 0.5-second non-completion assertion is a timing-based guard after the trace callback observes `BEGIN IMMEDIATE`; it is useful but is not a fully deterministic observation of SQLite's busy-wait state. Treat it as a test-design limitation, not evidence that the test has run or passed.
- No source code or tests were changed or executed in this audit. The SQLite Windows `SQLITE_READONLY` root cause remains unresolved. Keep WAL and `synchronous=FULL`; no retry, process-local lock, sidecar deletion, or durability downgrade. Do not run or rerun Actions before the documented 2026-12-02 quota check. PR #1 remains Draft / Open / Unmerged.


## SQLite diagnostic follow-up — 2026-11-27

- Updated `sqlite_environment_diagnostics()` so a failure reading the parent directory mode is recorded as `parent_mode_error` and `parent_mode = None`, rather than masking the SQLite failure being diagnosed.
- Added a regression test that injects a parent-directory metadata `PermissionError` and verifies the helper returns diagnostic data instead of raising.
- Hardened the Recovery-vs-writer test's worker cleanup: writer close failures are captured in `writer_errors`, and `writer_done.set()` is now guaranteed by a nested `finally`.
- Commit: `a52ddc4e101d97bb34079306a1a53c99525f2ef5`.
- These are code/test edits only. **No tests were executed** and no Actions workflow was triggered. This does not resolve the Windows `SQLITE_READONLY` root cause. Preserve WAL and `synchronous=FULL`; do not add retries, process-local locks, sidecar deletion, or durability downgrades without evidence.
- Next: review the updated diff, then wait for the documented 2026-12-02 quota check before hosted execution. PR #1 remains Draft / Open / Unmerged; never merge.


## CSD snapshot projection validation follow-up — 2026-11-27

- Static review found the generic reference `CSDStore` snapshot validator accepted Python booleans as integers, did not require `accepted_event_count == through_sequence`, allowed zero/empty event-count entries, and only checked that the final event was a mapping.
- Tightened the projection shape: exact top-level fields; integer-but-not-boolean counters; accepted count must equal the snapshot sequence; positive non-boolean per-type counts; zero-sequence snapshots must have empty counts and no last event; nonzero last-event metadata must have the exact expected keys and non-empty strings.
- Recovery now compares snapshot `last_event` to the actual event at `through_sequence` before using it. A digest-recomputed but history-mismatched snapshot is rejected and the event log is replayed from the beginning.
- Added regression coverage for boolean counters, count/sequence mismatch, malformed last-event shape, and a snapshot whose final-event ID is altered while its digest is recomputed.
- Commits: `cd84d7571d29dc78bc597b41bfd2e71fc63c7959` (validator/recovery), `4c8941e5311b60610e4ce8eda4ee479d3f902f02` (tests), `1d56e654cacec4666c6f4a28a5d3baeff8863087` (test import correction).
- Scope note: `store.py` is the original generic persistence spike. The main typed cognitive store is `cognitive.py`; this fix does not imply the main cognitive store has been runtime-validated.
- **Not executed locally:** tests remain unrun. No Actions were manually dispatched or rerun. Because the changed test file matches the workflow push path filter, an automatic push-triggered run may exist; its status is unverified through the available PR-only run query. Windows SQLite `SQLITE_READONLY` remains unresolved. Honor the 2026-12-02 quota check; keep WAL and `synchronous=FULL`.
- PR #1 remains Open / Draft / Unmerged. Never merge.


## Main cognitive-store decision history and Recovery audit — 2026-11-27

- Reviewed the current branch versions of `core/csd/cognitive.py`, `core/csd/motivation.py`, `core/csd/goals.py`, and the corresponding cognitive, motivation, and goal regression suites.
- Confirmed by static inspection that the typed cognitive store uses one global authoritative decision replay context for memory, motivation, and goal decision families. Decisions are checked against the state version reconstructed from the preceding event prefix; boolean values are explicitly excluded from integer state-version fields.
- Memory decisions bind proposal ID/event ID, evidence references, evidence chronology/type, policy family, and semantic-review history. Motivation decisions are re-evaluated deterministically from their historical proposal and interaction evidence. Goal batch, activation, and pause/resume decisions are replayed in sequence against reconstructed goal and signal state; projection tables are reconciled against the event history.
- Recovery holds its writer transaction while validating the event stream and rebuilding projections, and does not call an external evaluator/provider. The reviewed path is designed to rebuild local state only, not replay external side effects.
- No new correctness defect was confirmed in this static pass. This is not proof of runtime correctness: no tests were run locally, no Actions were manually dispatched or rerun, and any automatic push-triggered run status is unverified.
- Review limitation: static review covered the key decision/recovery paths and named regression suites, not every code path in the repository. The Windows SQLite `SQLITE_READONLY` issue remains unresolved.
- Follow-up before enabling autonomous life actions: add/retain end-to-end tests covering mixed memory/motivation/goal events through crash/reopen/Recovery, plus explicit interruption during Recovery and validation that no external side effect is replayed.
- Preserve the existing quota plan; do not trigger hosted Actions until the documented quota check. Preserve WAL and `synchronous=FULL`. PR #1 remains Draft / Open / Unmerged.


## Recovery interruption atomicity regression — 2026-11-27

- Added `test_interrupted_recovery_rolls_back_all_projection_changes` in `tests/test_csd_cognitive.py`.
- The test first creates and accepts a grounded memory, snapshots the expected memory/proposal projections, then injects a deterministic exception during the second event of Recovery replay. It asserts the transaction rollback preserves the pre-Recovery projections and that normal consistency-checked reads still succeed after the injected failure is removed.
- Code/test commit: `b748d460070e819b0ad5f5d39a1b9ade2cd09087`.
- **Not executed locally:** no local test run. No Actions were manually dispatched or rerun; automatic push-triggered run status is unverified. This is regression coverage only, not a passing result.
- This test targets the typed cognitive store's Recovery transaction boundary. It complements the generic `store.py` snapshot validator work but does not resolve Windows SQLite `SQLITE_READONLY`.
- Preserve WAL and `synchronous=FULL`; do not trigger hosted Actions before the quota check. PR #1 remains Draft / Open / Unmerged.


## Mixed cognitive-family Recovery after reopen — 2026-11-27

- Added `tests/test_csd_goals.py::test_mixed_memory_motivation_goal_history_recovers_after_reopen`.
- The synthetic event history accepts one episodic memory, one motivation signal, creates a goal from that signal, explicitly activates it, then pauses it. The test checks the shared authoritative state version and all three projections before Recovery, after Recovery, and after closing/reopening the same SQLite database.
- The expected state version is 5: one accepted memory decision, one accepted motivation decision, one goal-batch decision, one activation decision, and one pause decision. The goal must remain paused at goal version 3.
- Code/test commit: `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e`.
- **Not executed locally:** no local tests were run. No Actions were manually dispatched or rerun; because the test path matches the push filter, automatic push-triggered run status is unverified. This is added regression coverage only, not a pass.
- Static review still finds no newly confirmed defect in the reviewed motivation/goal transition paths. This test closes one specific mixed-family Recovery/reopen coverage gap; it does not establish production runtime correctness.
- Windows SQLite `SQLITE_READONLY` remains unresolved. Preserve WAL and `synchronous=FULL`; do not trigger Actions before the documented quota check. PR #1 remains Draft / Open / Unmerged.


## Cross-episode evidence and review boundary audit — 2026-11-27

Static review covered `core/csd/accepted_claim_references.py`, `core/csd/cross_episode_proposals.py`, `core/csd/cross_episode_review.py`, and their focused tests.

- Historical references are reconstructed from immutable accepted-memory decision/proposal/observation history at an exclusive sequence boundary. V1 references are limited to `source_assertion` claims; inference claims are not recursively promoted into evidence.
- Candidate building accepts only opaque keys from the supplied context, rejects duplicate aliases of the same memory/claim, separates support from counter-evidence, and counts independent support by distinct source event IDs.
- CSD append validation re-resolves each reference in the candidate event's historical prefix and compares the full persisted lineage/digest/state-version envelope. A stale snapshot cannot be appended as if it were current.
- Reviewer input is rebuilt from the proposal's historical prefix, including exact source observations and support/counter-evidence. Durable review records bind proposal identity/sequence/digests, review-input digest, state version, reviewer ID/version, and bounded opinion fields; Recovery/direct reads revalidate this record against the same historical boundary.
- A later state change does not rewrite what an earlier reviewer saw. It does mean the proposal cannot be treated as a current accepted preference without a separate decision-time revalidation path.
- The cross-episode proposal remains `pending_shadow`; review is an advisory audit event and does not advance authoritative state_version, create accepted preference/self-model state, or authorize Life Engine activity. No decision-time acceptance API, complete-review-set adjudication, preference revision reducer, or Life Engine consumption is implemented.
- Existing focused tests cover stale append, lineage/digest tampering, duplicate references, owner/domain separation, review provenance, forged review denial, tampering, and Recovery replay. They remain **unexecuted locally**; no Actions were manually dispatched or rerun. Automatic push-triggered run status is unverified.
- No new correctness defect was confirmed in the reviewed proposal/review paths. This is static inspection only, not runtime verification. Keep the acceptance/revision gate closed until decision-time revalidation and its adversarial tests are designed and implemented.
- PR #1 remains Draft / Open / Unmerged. Windows SQLite `SQLITE_READONLY` remains unresolved; preserve WAL and `synchronous=FULL`; do not trigger Actions before the quota check.


## CI trigger caveat for mixed Recovery test commit — 2026-11-27

- The new code/test commit `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e` modifies `tests/test_csd_goals.py`, which is explicitly included in `.github/workflows/csd-cognitive-slice.yml`'s `push.branches` path filter for this feature branch.
- Therefore the Git push matches the configured automatic push trigger and may have created a GitHub Actions run. No manual workflow dispatch or rerun was issued.
- The available GitHub connector's `fetch_commit_workflow_runs` endpoint returns PR-triggered runs only; its empty result, and an empty combined-status list, do **not** establish that no push-triggered run exists. The push-run status is unverified in this session.
- Correction to the preceding mixed-Recovery checkpoint wording: "no Actions were triggered" was too broad. The accurate statement is "no Actions were manually triggered; automatic push-triggered run status is unknown." No test execution/pass is claimed.
- Do not manually rerun or dispatch workflows before the documented quota check. PR #1 remains Draft / Open / Unmerged.


## Current continuation checkpoint — 2026-11-27

- Revalidated the current feature branch files and the mixed-family Recovery regression. The test explicitly exercises accepted memory, accepted motivation signal, goal creation, activation, pause, Recovery, and database close/reopen; its expected global state version is 5 and final goal version is 3/paused. The test remains unexecuted.
- Corrected stale CI wording above: no Actions were manually dispatched or rerun. The code push changed `tests/test_csd_goals.py`, which matches the workflow's push path filter. An automatic push-triggered run may exist; the available connector query is PR-run-only, so the automatic run status is unverified. Do not report this as "no Actions were triggered".
- Current documented code/test checkpoint remains `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e`; latest documentation-only commits are tracked in the branch history. PR #1 must remain Draft / Open / Unmerged.
- Next static-review focus: goal/motivation lifecycle evidence invalidation and historical snapshots, especially whether old signal revisions remain immutable and whether goal creation/activation can rely on a signal that is later paused/resolved. Then inspect Life Engine sink authorization and ensure lifecycle transitions cannot be confused with autonomous task execution.
- Do not run local tests or trigger/rerun Actions before the documented quota check. Windows SQLite `SQLITE_READONLY` remains unresolved. Preserve WAL and `synchronous=FULL`; do not add speculative retries, process locks, sidecar deletion, or durability changes.


## Motivation lifecycle, goal lineage, and Life Engine sink audit — 2026-11-27

- Reviewed `core/csd/motivation.py`, `core/csd/goals.py`, `core/life_engine/contracts.py`, `core/life_engine/engine.py`, `core/life_engine/csd_adapter.py`, and focused tests.
- Motivation lifecycle changes (weaken/contextualize/pause/resolve) create new immutable signal versions. The version table is reconstructed from accepted decision events and compared against the latest-signal projection; prior versions remain available for historical lineage.
- Goal creation resolves each origin signal at the proposal's historical event prefix, requires that version to be active at that moment, and stores the exact signal ID/version. Later revisions do not rewrite the goal's original source reference.
- Existing tests explicitly cover a goal retaining signal version 1 after the source signal is reinforced to version 2, and preserving that lineage when the source signal is later paused. Activation is a separate explicit goal transition; it checks the current candidate goal/version, not whether the original motivation signal is still active. This preserves the distinction between a historical reason for a commitment and its current lifecycle. Whether a *resolved* source should trigger a review/activation warning is a future policy decision, not changed here.
- Life Engine validation requires active signals for new goal proposals, active goals for goal-linked activities, and active signals for signal-linked activities. Pause/resume/activation are version-checked, separate goal transitions.
- The current CSD Life snapshot adapter intentionally supplies no activity options or active activities. The sink persists goal proposals/transitions only; activity start/continue/stop requests are not executed and are marked not executed pending ASM governance/runtime integration. `LifeEngine.consider()` performs one read/deliberate/validate/submit cycle and does not schedule itself, retry, invoke tools, or run side effects.
- No new correctness defect was confirmed in this static pass. No tests were executed. The mixed Recovery test remains unexecuted; automatic push-triggered Actions status remains unverified, and no manual dispatch/rerun was issued.
- Do not wire real external activity execution until the trusted activity-option provider, ASM authorization, permission revocation, stop-condition enforcement, and durable activity lifecycle are implemented and tested. PR #1 remains Draft / Open / Unmerged.


## Cross-episode decision-time adjudication design — 2026-11-27

- Re-read the live branch's proposal, reviewer, historical-reference resolver, cognitive event validation/append, authoritative state-version replay and Recovery paths, plus the cross-episode design contract.
- Confirmed current implementation boundary: cross-episode proposal events remain pending-shadow; review records are immutable advisory opinions bound to the proposal and its historical review-input snapshot. Review append/direct-read/Recovery validation does not create an accepted preference or advance authoritative state_version.
- Added design §3.31 defining a conservative future acceptance protocol: versioned CSD-owned reviewer roster/policy; exact complete review-set accounting and digest; no latest-wins for multiple opinions from one reviewer slot; unanimous supported reviews for the first automatic-acceptance profile; human-review/uncertain/conflicting/missing/ambiguous cases fail closed.
- Decision-time validation must use the exclusive event prefix immediately before the decision event, require the proposal state version to remain current, re-resolve all evidence and identity/subject lineage, recompute independent source-event counts, and validate the complete reviewer set inside the same CSD write transaction. A stale candidate must be rebuilt and re-reviewed, not silently rebased.
- The future CSD-reserved revision decision event must bind the exact proposal, subject/owner, prior revision, revision action, evidence lineage, review/policy versions and complete review-set digest. Accepted atomic revisions advance shared state_version exactly once; rejected/deferred decisions do not. Immutable revision history is replayed deterministically without external provider calls.
- Important prerequisite: §3.21 Stages 1–3 (canonical subject binding, attested interaction/agency evidence, and subject-bound motivation/goal/candidate records) precede Stage 4 acceptance. AI interests cannot be accepted from introspection or diary text alone.
- This is design-only. No source code or tests changed or ran. The 2026-12-02 Billing-first Stage 0 gate remains mandatory; do not run local tests or manually dispatch/rerun Actions before quota verification. Windows SQLite SQLITE_READONLY remains unresolved; preserve WAL and synchronous=FULL. PR #1 remains Draft / Open / Unmerged.


- Follow-up clarification in design §3.32: future review records need an explicit CSD-issued review_round_id and reviewer slot; the roster must account for exactly one opinion per required slot. Existing reviewer ID/version values are attribution only, not proof of model invocation or independent review. A trusted orchestrator receipt must bind policy/request/response digests through an internal CSD path; if provenance or independence cannot be established, defer or require human adjudication. Existing v1 reviews remain advisory and cannot be retroactively counted as an attested complete round.


## 2026-11-28 文档/代码一致性复核与 Actions 状态更正

- 当前 feature branch HEAD 为 `145023b6ec8a08be899c4962b79328ba3db51a4a`；核对最近 30 个提交，最后一个源码/测试提交仍是 `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e`，其后的提交均为文档更新。
- 重新检查跨经历 proposal/review、accepted-claim resolver、cognitive event validation/replay、Motivation/Goal、Life Engine adapter/sink 和对应测试。文档中的核心实现边界与代码一致：cross-episode proposal 仍为 pending-shadow；review v1 是不可变 advisory audit event；没有 decision-time acceptance、accepted preference/self-model reducer，也没有真实 activity execution。
- 代码中的 cross-episode owner 目前只有粗粒度 `user`/`ai` 和 domain，缺 canonical subject reference / identity version。reviewer ID/version 只是 attribution，没有 CSD-issued review round roster 或 trusted invocation attestation。Life Engine snapshot 没有 activity options/active activities；sink 只持久化 goal proposal 与 activation/pause/resume transitions，不执行 activity start/continue/stop，也不执行 abandon/revise；`consider()` 不自我调度。
- **证据独立性语义更正：** 当前 `independent_support_event_count` 只统计不同 source event ID，没有按 actor/account/conversation/source artifact/origin 分组，也不能证明这些事件来自独立来源。字段名沿用历史命名，但当前语义只是 unique source-event count。设计文档已补充限制；未来接受策略必须另行定义 source-origin independence。
- **Actions 自动运行状态已查明，纠正此前“未知”：** run #822（ID `46004503780`）由 2026-11-27 push commit `777ba9d2...` 自动触发，Ubuntu/Windows 两个 runner 均实际分配并执行。没有手动 dispatch/rerun。
  - 两个平台均通过 compileall、SurfCore journal tests、CSD cognitive-memory、Motivation、Goal 等前置测试。
  - Windows 在 `test_worker_windows_launch_plan.py::test_builds_exact_host_pinned_command_and_working_directory` 失败：`staged interpreter path does not match the verified manifest`（`windows_launch_plan.py:162`）。realpath/abspath 路径归一化差异是待验证假设，不能先改安全校验。
  - Ubuntu 在 `test_worker_windows_handle_cleanup.py` 两个 mock cleanup tests 失败：`ctypes.get_last_error` 在 Linux 不存在，测试没有像相邻用例那样 mock 该 Windows-only API。这是已确认的跨平台测试夹具问题。
  - 两个 matrix job 均因首个失败测试步骤停止，后续测试被 skip，包括 cross-episode proposal/review tests。因此最新 cross-episode 实现仍无 CI 执行证据。
  - 运行记录：https://github.com/Ar1mead/QQBOT/actions/runs/46004503780。此次检查没有触发或重跑 Actions；额度检查前禁止再运行。
- **PR 集成风险：** PR #1 仍 Open / Draft / Unmerged，但 GitHub 当前返回 `mergeable=false`、`mergeable_state=dirty`，1,646 commits、168 changed files、46,676 additions、10 deletions。PR base SHA `05cfce6211ad072342201697d324d610d0fb40d1`，当前 main HEAD `5165326eebc0963ffcaf3795a7bd1df97c802ee0`；compare 显示分支 diverged 且 behind 8 commits。尚未确认 dirty 的具体冲突来源；不自动 rebase/merge/retarget，需单独审查 ancestry/conflicts。
- 本轮只读检查 GitHub 源码、文档和 Actions 日志；无本地测试、无 Actions dispatch/rerun、无源码修改、无 QQ 操作。Windows SQLite `SQLITE_READONLY` 仍未解决；保留 WAL 与 `synchronous=FULL`。2026-12-02 Billing-first 门槛继续有效。


## PR ancestry / dirty diagnosis and CI follow-up — 2026-11-28

- Live PR #1 metadata rechecked: Open / Draft / Unmerged, base `main`, head `feature/csd-cognitive-memory-slice`, PR head exactly `4e12f9b9b2b49dc3ee5afa0417e69eb880797d49`; 1,649 commits, 168 changed files, 46,740 additions, 10 deletions; mergeable=false. No PR state, base, or head mutation was performed.
- Both main and feature descend from the same merge-base / repository initialization commit `05cfce6211ad072342201697d324d610d0fb40d1` (`chore: initialize AI individual project repository`). Compare reports feature ahead 1,649 and behind 8; main is ahead 8 from the same base. This is not evidence of unrelated imported history: the feature's large commit count is the accumulated development history since repository initialization.
- Main's eight commits touch five paths. Main and feature both independently added all five after the common base, and their current blob SHAs differ: `core/csd/README.md`, `docs/PROJECT_PROGRESS.md`, `docs/design/cross-episode-evidence-and-preference-revision-contract.md`, `docs/reports/csd-historical-replay-cost-audit-report-001.md`, and `tests/test_csd_goals.py`. These are add/add conflict candidates and explain the dirty merge state. Preserve the feature versions and reconcile main-only content deliberately; do not overwrite either side or rebase/merge/retarget without explicit authorization. A safe future approach is to rehearse a file-by-file reconciliation on a separate disposable branch after reviewing all five diffs.
- Ubuntu Run #822 diagnosis confirmed statically: the job/process close-failure tests patch `ctypes.WinError` but omit `ctypes.get_last_error`; adjacent pipe/ACL/AppContainer tests already mock both. Recommended test-only fixture correction; do not change Windows production cleanup semantics. No source/test edits or test runs were made.
- Windows launch-plan failure narrowed but not proven: `_checked_staged_file()` returns `realpath`, while the expected path is constructed with `abspath`. A reparse/junction in an ancestor of the staging root can make those strings differ even when the staged file remains under the resolved root. Existing code rejects a reparse point at the root and below but does not walk every ancestor. Next permitted diagnostic should record root, root realpath, target realpath, expected absolute path, and ancestor attributes; do not weaken containment or reparse-point checks. No production path check was changed.
- SQLite inspection confirms WAL and `synchronous=FULL` remain defaults. Diagnostics and split tests for concurrent bootstrap, pre-opened writers, and the combined scenario are present; the Windows readonly root cause remains unproven. No retry, process lock, sidecar deletion, or durability change was introduced.
- No local tests, Actions dispatch/rerun, or source/test edits occurred during this audit. Preserve the 2026-12-02 Billing-first gate.


### Five-path content reconciliation inventory — 2026-11-28

A line-level content comparison was performed for all five overlapping add/add paths (this is an inventory, not a merge simulation):

- `core/csd/README.md`: every non-empty line in main's version also occurs in the feature version; feature contains additional material.
- `docs/reports/csd-historical-replay-cost-audit-report-001.md`: every non-empty line in main's version also occurs in the feature version; feature contains additional material.
- `docs/PROJECT_PROGRESS.md`: main has nine lines absent from feature. They are the 2026-11-16 header/merge-policy and an older next-work queue whose status statements are superseded by the current feature ledger; do not copy them verbatim.
- `docs/design/cross-episode-evidence-and-preference-revision-contract.md`: main has six lines absent from feature, including the older 2026-11-20 status/date and older independence-count wording. The feature design has the later corrected unique-source-event semantics and newer review/decision requirements; do not restore the stale wording.
- `tests/test_csd_goals.py`: main has 23 lines absent from feature, all from the earlier SQL trace-callback based projection-scan assertion. The feature version has since replaced the brittle SQL-text assertion with direct invocation-count coverage (the README/history records that the trace-string test failed on both hosted platforms). Preserve the feature test unless a separate review finds coverage was lost.

This inventory indicates the feature side is the more complete/current version for all five paths, with no identified main-only functional change that should be blindly copied. It does not remove Git's add/add conflict or substitute for a future isolated merge rehearsal. No history operation was performed.


### Run #822 raw-log verification — 2026-11-28

Downloaded and inspected both completed matrix-job logs (run ID `46004503780`):

- Ubuntu job `140524155219`: the cleanup test command ran 6 tests; exactly the job-handle and process-handle close-failure retry tests errored with `AttributeError: module 'ctypes' has no attribute 'get_last_error'`, at the Windows-only error construction lines in `windows_job.py` and `windows_process.py`. The other four tests passed. This confirms the earlier test-fixture diagnosis from raw logs.
- Windows job `140524154828`: native handle cleanup test step passed. The launch-plan command ran 9 tests; exactly `test_builds_exact_host_pinned_command_and_working_directory` errored at the path comparison in `windows_launch_plan.py:162`; the other eight tests passed.
- The Windows log reports the checkout at `D:\\a\\QQBOT\\QQBOT`, but the failing test emits no staged-root, realpath, abspath, or manifest path values. Therefore the suspected junction/reparse ancestor remains unproven. Next useful evidence must come from a narrowly scoped diagnostic test or rerun after Billing/runner availability is explicitly checked; do not dispatch/rerun now.
- Ubuntu stopped after cleanup tests; Windows stopped after launch-plan tests. The cross-episode proposal and review test steps were skipped in both jobs, so they have no Run #822 execution evidence.
- These raw logs contain no SQLite readonly failure. The reported Windows SQLite readonly issue is separate local evidence and remains unresolved; do not conflate it with Run #822.

### SQLite constructor/diagnostic review — 2026-11-28

- Every CSDStore connection currently executes `PRAGMA journal_mode=WAL` and `PRAGMA synchronous=FULL` before schema initialization. This is a possible area to instrument under concurrent Windows initialization, not a proven cause of the later `BEGIN IMMEDIATE` readonly error.
- Existing diagnostics include SQLite error code/name, journal/locking/synchronous/database-list PRAGMAs, parent writability/mode, and database/WAL/SHM existence, size, mode and Windows readonly attribute. No source change is justified without the actual failing local diagnostic payload.
- No local tests or GitHub Actions were run in this follow-up.


## Main-branch eight-commit ancestry audit — 2026-11-28

The main-only history after the shared initialization commit was enumerated directly from GitHub's commit API. It is a single-parent linear chain, not an unrelated root or a merge of a second project:

1. `7b34af53365786f086e42c4e1dc00b011f795ba9` — `test(csd): guard transaction-scoped validation reuse`; adds `tests/test_csd_goals.py`.
2. `47e2b9df5d86199227d9d5fbe533f9829e2a5761` — `docs: record Stage 0 contract hardening`; adds `docs/PROJECT_PROGRESS.md`.
3. `85f2267f48f30f0325ce52b9509b38d5f9806226` — same message; adds `core/csd/README.md`.
4. `92dea5e194906ff8a4c724c4d1dbec7267965fc0` — same message; adds `docs/reports/csd-historical-replay-cost-audit-report-001.md`.
5. `71926ba82c81b947b5b0dea13efb8a3c1de4555b` — `revert: restore project docs on main`; removes a short later status tail from the progress document, not the file itself.
6. `da38ab12a53591986e019d6348232ab6eb806c71` — same revert message; removes a short later status tail from the CSD README, not the file itself.
7. `c5d748dd3c521fdf65d5d5d5fa0dec09de0cacda` — same revert message; removes a later verification-status tail from the historical replay report, not the file itself.
8. `5165326eebc0963ffcaf3795a7bd1df97c802ee0` — `Document Motivation and Goal lifecycle boundaries`; adds `docs/design/cross-episode-evidence-and-preference-revision-contract.md`.

This explains the eight commits behind main: they are one CSD test-file introduction, three documentation-file introductions, three partial documentation reverts, and one design-document introduction. There is no evidence of a hidden second codebase or a feature-history import. The PR's 1,655 commits are the accumulated feature lineage after the common root (the count increased as this audit's documentation commits were added).

### Exact five-path content reconciliation (refreshed)

- `core/csd/README.md`: current feature file contains all non-empty main lines plus later material; no main-only line was found.
- `docs/reports/csd-historical-replay-cost-audit-report-001.md`: current feature file contains all non-empty main lines plus later material; no main-only line was found.
- `docs/PROJECT_PROGRESS.md`: main has nine unique lines, consisting of its 2026-11-16 header/merge-policy and an old six-item next-work queue. These are historical/superseded status, not missing current work. Feature has the current ledger and latest audit.
- `docs/design/cross-episode-evidence-and-preference-revision-contract.md`: main has six unique lines, including the older 2026-11-20 status and the claim that distinct source event IDs measure independent evidence. Feature supersedes this with the 2026-11-27 review/identity requirements and explicitly corrects the metric to unique source-event count, not source-origin independence.
- `tests/test_csd_goals.py`: main's 1,744-line version contains 23 unique lines around a SQLite trace-callback SQL-string assertion. Feature's 1,853-line version replaces that brittle matcher with direct validator invocation counters, retains the active-transaction guard, and adds 87 lines of later regression coverage including mixed memory/motivation/goal Recovery after reopen. Preserve the feature test implementation; do not copy the main-only trace callback block.

The dirty state is therefore explained by five add/add paths with different blobs, but the content review found no main-only functional change currently identified for blind transplantation. This remains an evidence-based content inventory, not a merge/rebase rehearsal; do not rewrite history or alter PR base/head without explicit user authorization.


## Handoff synchronization — 2026-11-28

- Re-read this ledger and `docs/HANDOFF_CURRENT.md` against the live GitHub branch and PR metadata. This documentation sync began from branch/PR head `f5bf1a8c7d8664ea64f0b518d82f3b77ee978a03`; the live ref and PR head agreed.
- PR #1 is Open / Draft / Unmerged, targets `main`, and remains non-mergeable. It reports 1,657 commits, 168 changed files, 46,874 additions and 10 deletions. Do not merge, retarget, rebase, force-push or otherwise rewrite history without explicit authorization.
- The latest code/test checkpoint remains `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e`. The later commits are documentation-only; no source or test code was changed in this synchronization.
- User direction reconfirmed: continue prioritizing correctness, reliability and completeness; do not lower engineering standards merely to accelerate delivery. At the same time, avoid repeating broad audits without a concrete blocker or implementation consequence.
- Current immediate blockers remain the two Run #822 CI failures (Linux-only test fixture missing a mock for `ctypes.get_last_error`; Windows launch-plan path comparison needs diagnostics), the unresolved Windows SQLite readonly report, and unavailable/unconfirmed Actions capacity. Run #822 did execute tests; it did not pass as a whole. Cross-episode proposal/review suites were skipped after earlier job failures.
- Next gate: around 2026-12-02, inspect GitHub Billing and runner availability before any new Actions run. If capacity is available, make the narrowly scoped fixture/diagnostic corrections, run focused tests first, then the full Ubuntu/Windows matrix. Do not manually rerun or create spend before that check.
- No local tests, Actions dispatch/rerun, code edits, merge, or history operation occurred during this documentation synchronization.


## CI failure remediation design and documentation sync — 2026-11-28

- Live feature branch ref and PR #1 head were re-read and agree at `acd115db970ffde0ddb04bf760c469dc0608233a`. PR #1 remains Open / Draft / Unmerged, base=`main`, head=`feature/csd-cognitive-memory-slice`; GitHub reports `mergeable=false` / dirty, 1,660 commits, 168 changed files, 46,934 additions and 10 deletions. No PR metadata or history was changed.
- Latest ten repository Actions runs were queried from the Actions runs collection. Latest is Run #822 (ID `46004503780`), push event, completed/failure, HEAD `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e`; the remaining visible runs #813–#821 also failed. No newer run appears in the returned first page. The current HEAD combined-status endpoint returned no status entries. This does not prove the absence of every possible non-PR workflow record.
- Billing and hosted-runner availability remain **unverified** through the connected GitHub read interface. Preserve the previously agreed gate: re-check around 2026-12-02; do not dispatch, rerun, or push workflow-matching source/test changes before capacity is confirmed.
- **Linux cleanup tests — confirmed minimal test-only correction:** in each of `test_job_handle_is_retained_when_close_fails_then_cleared_on_retry` and `test_process_handle_is_retained_when_close_fails_then_cleared_on_retry`, patch both the platform-missing `ctypes.get_last_error` (return value 5) and `ctypes.WinError` (raise the expected `OSError`) with `create=True`. The same file already uses this pattern in Pipe/ACL tests. Do not change production Windows handle-cleanup code.
- **Windows launch-plan path comparison — correction to the proposed patch shape:** `_checked_staged_file()` intentionally returns `realpath(current)` after lstat/link/reparse checks and root-containment validation. Keep those checks unchanged. Build separate lexical metadata paths with `abspath(join(root, pinned_relative_path))`, and separate resolved file paths with `realpath(lexical_path)`. Compare the returned `interpreter_path` / `entrypoint_path` to the resolved paths; continue comparing `abspath(staged.interpreter_path)` / `abspath(staged.entrypoint_path)` to the lexical metadata paths. Do not reuse the realpath variables for metadata validation, and do not weaken containment or link checks.
- **Portable regression-test design:** add a focused test that substitutes a path proxy only on the `windows_launch_plan` module (not by patching the process-global `os.path` object). The proxy should return a deterministic canonical prefix from `realpath`, preserve containment through a matching `commonpath`, and forward the other path operations. This models a junction/reparse-ancestor normalization difference without requiring junction-creation privileges. Retain existing symlink/reparse, digest, and metadata-escape tests. The exact Windows CI path values were not logged, so this test validates the identified normalization class; it does not retroactively prove the precise failing runner path.
- Workflow `.github/workflows/csd-cognitive-slice.yml` includes both affected test files and `adapters/**` in `push.paths`; any push containing the proposed code/test changes will automatically request the Ubuntu/Windows matrix. Documentation paths are not in this workflow's push/pull-request path filters, so this documentation-only update does not intentionally trigger that matrix.
- No source or test file was edited; no local test was run; no Actions dispatch/rerun was issued. SQLite readonly diagnosis remains separate and unresolved; preserve WAL and `synchronous=FULL`.
- Next execution gate: after Billing/runner verification, apply only the three-file patch (`tests/test_worker_windows_handle_cleanup.py`, `adapters/worker_backends/windows_launch_plan.py`, `tests/test_worker_windows_launch_plan.py`); run the two focused test modules first, then the full Ubuntu/Windows workflow. If capacity is still unavailable, keep the patch staged as a documented plan and do not push it.

## Live continuation audit — 2026-11-29

- Re-read `docs/PROJECT_PROGRESS.md` and `docs/HANDOFF_CURRENT.md` from the active feature branch. Live PR #1 metadata reports head `f8ea5464d4e80d08eb8cce59638c3cf998144197`; PR #1 remains Open / Draft / Unmerged, base=`main`, head=`feature/csd-cognitive-memory-slice`, mergeable=false/dirty, 1,662 commits and 168 changed files. No PR metadata or branch history was changed.
- The GitHub branch search confirms the named feature branch exists. The PR's live `head_sha` is the current authoritative SHA available from the connected interface; it agrees with the SHA in the 2026-11-28 user handoff.
- Actions freshness limitation: the connected workflow-run reader only returns PR-triggered runs for a supplied commit, and returned no runs for this push head; the current combined-status endpoint also returned no status entries. This does **not** establish that no push-triggered runs exist or that Actions is healthy. The latest concrete run evidence in the repository ledger remains Run #822 (ID `46004503780`); a complete latest-runs collection could not be independently refreshed in this audit.
- Billing and hosted-runner capacity remain unverified. Preserve the scheduled 2026-12-02 check and do not push workflow-matching source/test changes, dispatch, or rerun before capacity is confirmed.
- Static inspection at live head confirms the proposed remediation is still unapplied: the two Linux cleanup tests mock `ctypes.WinError` but do not yet mock `ctypes.get_last_error`; `windows_launch_plan.py` compares the resolved path returned by `_checked_staged_file()` against lexical `abspath` expectations; and the launch-plan tests still lack the proposed module-local path-proxy regression. Existing lstat, link/reparse, regular-file, containment, digest, and metadata checks remain present. No security check was weakened.
- Workflow path filters include `adapters/**` and both affected test files; a source/test push would trigger the Ubuntu/Windows matrix. This audit made no source/test changes and ran no local tests.
- Run #822's two Linux fixture failures and Windows path mismatch remain the immediate remediation targets. The Windows SQLite readonly report remains separate and unresolved; preserve WAL and `synchronous=FULL`, and do not add speculative retries, locks, or sidecar deletion.
- No source/test edits, local tests, Actions dispatch/rerun, or PR/history operations occurred during this audit.


## Live continuation checkpoint — 2026-11-29 (GitHub write-path capability audit)

- Re-read the live PR and target files on `feature/csd-cognitive-memory-slice`. PR #1 remains Open / Draft / Unmerged, base `main`; live head at audit start: `0006f2115101a30fbb690d2c145feea230b7d6fb`.
- Confirmed the connected GitHub app exposes `update_file` / `create_file` Contents-API actions. This means direct remote file edits are technically available; a local clone is not the only possible write path. The current execution environment still cannot resolve/reach `github.com` for a local checkout or local test execution.
- Inspected `.github/workflows/csd-cognitive-slice.yml`: its push path filter includes `adapters/**`, `tests/test_worker_windows_handle_cleanup.py`, and `tests/test_worker_windows_launch_plan.py`; it does not include `docs/**`. Thus source/test edits pushed to the feature branch would trigger the Ubuntu/Windows matrix, while documentation-only updates are outside this workflow's push path filter.
- Queried workflow runs for live head `0006f2115101a30fbb690d2c145feea230b7d6fb`; the connected reader returned an empty list and is documented to expose PR-triggered runs only. This is not evidence that no push runs exist or that Actions capacity is available. Billing and hosted-runner capacity remain unverified.
- Reconfirmed the three unapplied remediation items: (1) add `ctypes.get_last_error` mocks to the two job/process cleanup failure tests; (2) compare resolved staged targets against resolved pinned targets while keeping metadata checks lexical; (3) add a module-local path-normalization regression test without patching global shared `os.path`. No production security checks may be weakened.
- No source/test files changed, no local tests ran, no Actions dispatch/rerun occurred, and PR state/history were not altered. No test is marked passed.
- Next safe step: after Actions billing/runner capacity is confirmed, apply the narrowly scoped three-file patch, run focused local tests where an execution environment is available, then push and verify the Ubuntu/Windows matrix. Do not use the newly discovered remote write action for workflow-matching source/test changes before capacity is confirmed.


### Clarification — documentation commits
- This audit did create two documentation-only commits on the existing feature branch (one updating each project document). Therefore the branch history was extended normally; it was not rewritten. PR #1 status/settings were not changed, and no source/test files were modified.


## Live verification and remediation — 2026-11-29 (Run #825)

### Live GitHub state
- Active branch: `feature/csd-cognitive-memory-slice`.
- Run #825 verified the implementation/CI head `bf1d1010e3352a8dcecefd34e474523aab78cb2f`. The final live branch / PR #1 head after documentation-only commits is `4074fa6782b2feef5951bbb76c3d9c43926ec50a`; no source, test, or workflow files changed after the tested SHA.
- PR #1: Open / Draft / Unmerged; base=`main`; head=`feature/csd-cognitive-memory-slice`. Mergeable is false/dirty. The PR was not merged, closed, converted to Ready, retargeted, rebased, force-pushed, or history-rewritten.
- Repository is Public. Billing usage details could not be read through the connected GitHub interface; do not infer remaining included minutes or charges from the Actions run alone. Hosted Ubuntu and Windows runners were demonstrably allocated and completed Run #825 on 2026-11-29.

### Actions evidence — full matrix passed
- Run #825, ID `46250850820`, push event, head SHA `bf1d1010e3352a8dcecefd34e474523aab78cb2f`: **completed / success**.
- Ubuntu job: completed / success. Full discovery: `Ran 655 tests`, `OK (skipped=21)`.
- Windows job: completed / success. Full discovery: `Ran 655 tests`, `OK (skipped=6)`.
- Both jobs' step summaries show all configured steps successful, including compile, focused cognitive suites, worker cleanup, worker launch plan, cross-episode review, persistence baseline, and full test discovery.
- This is actual GitHub-hosted execution evidence. It supersedes the earlier handoff claim that the latest runs failed before runner allocation. Billing usage itself remains unverified; no billing setting or payment method was changed.

### Remediation committed and verified
1. Commit `687343ce6c1d4cd2fe1fc4b0b4107e64a45cbae3`: fixed the two Linux close-failure test fixtures by mocking the corresponding module's `ctypes.get_last_error` (alongside the existing `WinError` mock); corrected the Windows launch-plan comparison to compare resolved targets with resolved pinned paths while keeping metadata validation lexical; added a module-local path-proxy normalization regression. Existing lstat, link/reparse, regular-file, root-containment, and digest checks were retained.
2. Commit `ad49fb690066cef96116b59cd7a1eb59492c49c3`: corrected launch-plan test expectations to compare returned canonical paths against `realpath`; qualified the joined CSD review-test query fields (`e.payload_ref`, `p.payload_json`, and the other selected event columns) to remove SQLite's ambiguous-column error.
3. Commit `4f2c92772f31f4315e25320d193b72d86511b2c6`: repaired three `tests/test_csd_store.py` fixture issues without changing production SQLite code: imported `json`; included `BEGIN IMMEDIATE` in the expected transaction statement sequence; and changed the preopened-connection concurrency test so each SQLite connection is created and used on its own worker thread, with a barrier ensuring all connections are open before concurrent writes. This preserves SQLite's default same-thread guard rather than weakening it.
4. Commit `bf1d1010e3352a8dcecefd34e474523aab78cb2f`: added `tests/test_csd_store.py` to both push and pull-request path filters in `.github/workflows/csd-cognitive-slice.yml`. The workflow already ran this test file as a job step but previously did not automatically trigger when that test file alone changed.

### Failure history and interpretation
- Run #823 (`687343c...`) exposed the original Linux `get_last_error` mock omission, Windows realpath-vs-lexical-path test expectation, and the ambiguous `payload_ref` query.
- Run #824 (`ad49fb...`) confirmed the query fix but exposed the remaining realpath test expectation and three pre-existing persistence test-fixture issues.
- Run #825 (`bf1d101...`) passed the complete Ubuntu/Windows matrix and full test discovery on both platforms.
- The user-reported Windows `sqlite3.OperationalError: attempt to write a readonly database` remains a separate unresolved report. Run #825 passing the repository's persistence suite does not independently reproduce or disprove that local WorkBuddy/Windows environment failure. Do not change WAL or `synchronous=FULL`, add speculative retries/locks, or delete SQLite sidecars without the exact local traceback, SQLite error code/name, and DB/sidecar path diagnostics.

### Current project gate and next work
- The Windows worker cleanup and launch-plan CI blockers are resolved at the verified Run #825 head.
- The generic CSD persistence test fixtures now pass on Ubuntu and Windows. Keep the user-reported readonly-database investigation separate.
- Next implementation stage is Stage 1A (host-side identity-reference pseudonymization and a host-attested observation boundary), but keep source/test pushes paused until the scheduled Billing allowance check around 2026-12-02. Run #825 proves that hosted Ubuntu/Windows runners were allocated and completed on 2026-11-29; it does not reveal remaining Billing allowance or prove a reset.
- A Stage 1A implementation contract has now been drafted at `docs/design/host-identity-pseudonymization-and-attested-observation-v1.md`. It adds a missed privacy finding: the SurfCore mapper's plain-SHA256 `observation_id` is guessable, and `source_ref`/`source_artifact_ref` can carry raw URI identifiers. The contract requires host-side HMAC treatment of all structured references and a separately domain-derived host attestation verified on append, direct read, duplicate acknowledgement and Recovery. A second static pass enumerated all nine CSD observation-family integration points and documented the future encrypted locator-vault dependency (not part of Stage 1A). This is design-only; no runtime code or tests changed. The contract also requires retaining historical attestation-verification key versions while events reference them, otherwise valid history would become unrecoverable.
- Stage 1A static preflight confirms the current gap: `adapters/csd_mapping.py` copies account/context/actor/external references into durable Observation v2 payloads; the SurfCore mapper accepts opaque-looking strings but does not establish or perform pseudonymization; `WorkerHost` has no identity-key service; and the QQ Journal's injected HMAC key protects its local journal only, with no CSD host-attestation integration. The journal is not a production identity provider.
- Follow the documented order strictly: Stage 1A → 1B → 1C → Stage 2 → Stage 3 → Stage 4. Decision-time cross-episode evidence revalidation and accepted preference/self-model reducers belong to Stage 4 and must not leapfrog canonical subject binding, trusted interaction attestation, or subject-bound Motivation/Goal/candidate records.
- Pending proposals and advisory reviews remain shadow-only and must not alter accepted identity, preferences, goals, or Life Engine ranking.
- Keep PR #1 Open / Draft / Unmerged with base `main`. Never merge or rewrite history.


## Stage 1A implementation preflight — 2026-11-29

- Re-read the live Stage 1A contract and implementation entry points at branch HEAD `870e049833f6f5ffad26e44547acea3326edb5f4`. PR #1 remains Open / Draft / Unmerged, base=`main`, head branch=`feature/csd-cognitive-memory-slice`, mergeable=false/dirty. No PR metadata was changed.
- Confirmed the privacy gap in executable code: `map_surfcore_record()` derives `observation_id` with unkeyed SHA-256 over platform/account/record ID and carries raw `external_ref`, `source_ref`, `source_artifact_ref`, account, context, actor and parent references in `ObservationEvidence`; `observation_evidence_to_csd_event()` copies those values into durable Observation v2. This is not a theoretical-only concern; the mapper and event converter contain the direct data flow.
- Confirmed `WorkerHost` currently validates the worker response protocol and registered platform/target match but has no host identity-key provider, HMAC transformation, attestation signer, CSD verifier capability or host-only append facade. The current SurfCore-to-CSD helper remains a legacy v2 conversion path.
- Confirmed the observation contract defaults manifests to schema v2 and the CSD store currently registers v1/v2 only. Stage 1A must introduce a separate v3 host-attested event family while preserving historical v1/v2 validation and replay. Public `submit_event()` must reject v3; do not retrofit trust into v2 or infer trust from source/event-ID strings.
- Implementation decomposition for the next permitted code window: (1) define strict, versioned, purpose-separated HMAC identity service with injectable secret provider and no key-byte exposure; (2) add host ingestion that validates registered manifest/request binding, pseudonymizes every structured reference (including observation ID and URI locators), and signs the complete canonical envelope; (3) inject a narrow historical-key-aware attestation verifier into CSD and add a host-only append capability; (4) integrate v3 into every observation evidence-family, direct-read, duplicate, projection and Recovery decision point enumerated in the Stage 1A design contract; (5) add adversarial tests for key lifecycle, purpose/platform separation, raw-reference non-leakage, forged source/event IDs, tampering, duplicate delivery, direct-SQL forgery, Recovery, and legacy compatibility.
- Preserve the trust distinction: HMAC references are pseudonyms, not canonical human identities; attestation proves host ingestion, not content truth or real-world identity. Raw content remains untrusted and is not claimed to be scrubbed. No locator vault, account linking, preference mutation, goal changes, or platform actions belong in Stage 1A.
- CI/billing gate remains in force: source/test changes under `adapters/**`, `core/csd/**`, or configured test paths trigger the Ubuntu/Windows workflow. Do not push those changes or dispatch/rerun until the agreed 2026-12-02 Billing/runner-capacity check. Documentation-only changes are outside this workflow's path filters.
- No runtime source, tests, or workflow were changed and no tests were run in this preflight. No test status is newly claimed. Windows SQLite `SQLITE_READONLY` remains a separate unresolved local-environment report; do not alter WAL/`synchronous=FULL` or add speculative retry/locking changes.
- Live branch ref at preflight: `870e049833f6f5ffad26e44547acea3326edb5f4`. Run #825 remains the verified code checkpoint (`bf1d1010e3352a8dcecefd34e474523aab78cb2f`; Ubuntu 655 tests, skipped 21; Windows 655 tests, skipped 6). Later commits through the current head are documentation-only.


## Stage 1A threat-model refinement — 2026-11-29

- Re-reviewed the design against live `ObservationRequest`, `ObservationEvidence`, `WorkerHost`, SurfCore mapping and CSD v2 conversion code. The design's old reviewed SHA was stale; corrected it to the runtime-code snapshot `870e049833f6f5ffad26e44547acea3326edb5f4` (later branch commits in this checkpoint are docs-only).
- Added design section 12 clarifying that caller-supplied `request_id` is not host proof; host must generate a CSPRNG nonce, bind it to the registered manifest/target, and durably reject nonce reuse by a different event while retaining exact-envelope idempotent retry.
- Added pre-ingestion data-flow requirements: raw target/request references and URI locators must not enter prompts, logs, telemetry, diagnostics or event metadata; worker free-form warnings/errors must not be copied verbatim; v3 payload must be allowlist-constructed after transformation.
- Added bounded exact-UTF-8 validation, NUL/control rejection and per-field byte limits for opaque references; clarified complete URI locators are HMACed as opaque strings and arbitrary content remains unsanitized/untrusted.
- Split the previously ambiguous key-provider sketch into narrow identity and attestation capabilities, specified versioned domain-separated HMAC key derivation, independent key IDs/versions, exact historical-key verification, constant-time MAC comparison, canonicalization/envelope versioning and backup/restore consequences.
- Clarified that the host selects manifest identity/version/platform/capability, not worker-returned labels; legacy DTO/v2 semantics remain unchanged; raw object deletion is not secure memory erasure.
- This is documentation/design refinement only. No runtime source, tests or workflow changed; no test was run and no new test is claimed passed. CI/billing gate (around 2026-12-02) remains in force. Windows SQLite SQLITE_READONLY remains separate and unresolved.


## CSD v3 attestation integration review — 2026-11-29

- Followed the live CSD append transaction, duplicate acknowledgement, direct event read and Recovery loop. Found an important implementation asymmetry: direct reads and duplicate acknowledgement use `_validate_event_local_shape`, while Recovery independently calls `_validate_event` before projection replay.
- Added design section 13 requiring one version-specific v3 attestation validator to be invoked from host append, local event validation (read/duplicate), and Recovery's per-event loop. Ordinary payload/event SHA-256 digests and durable source strings are not host proof.
- Explicitly prohibited treating `internal=True` as sufficient v3 authority. Public `submit_event` must reject v3; host-only capability + injected verifier must authorize the host append path, with MAC verification inside the write transaction.
- Added transaction-level nonce uniqueness rules: exact same signed envelope retry may be idempotent; a different event may not reuse the nonce. Enforce under the write transaction or a unique durable ledger and re-check from authoritative event history during Recovery.
- Added additive schema migration constraints: preserve schema v6 and all legacy v1/v2 history unchanged; no relabeling or re-signing legacy records; no external/model/signer execution during Recovery.
- This is static design/documentation only. No source, tests or workflow changed; no tests ran. Billing/runner gate remains in force; Windows SQLite SQLITE_READONLY is still a separate unresolved local report.


## Observation evidence consumer audit — 2026-11-29

- Scanned every `OBSERVATION_EVENT` / `OBSERVATION_EVENT_V2` occurrence in `core/csd/cognitive.py` and traced the ordinary proposal decision path.
- Found a concrete pre-existing validator-dispatch inconsistency: the ordinary proposal evaluator permits v1/v2 observation event types but unconditionally invokes the v1 exact-shape validator. A provenance-complete v2 payload is rejected by that v1 validator. This is a latent code defect requiring a focused regression test; it has not been fixed or executed.
- Added design section 14: use one strict version-aware observation evidence dispatcher (v1 legacy, v2 legacy, v3 attested) at every evidence consumer; do not rely on event-type allowlists alone. Added explicit v2 ordinary-proposal and v3 ordinary/grounded evidence tests to the Stage 1A exit criteria.
- This was static code review and documentation only. No runtime/test/workflow changes; no tests run; no new pass claims. CI/billing gate remains in force.


## Full observation-consumer wiring audit — 2026-11-29

- Traced all observation-family consumers beyond the ordinary proposal evaluator. Added design section 15 with exact code locations and required v3 verification behavior.
- Found two more trust-path gaps to close during implementation: _validate_decision_event_history (around lines 713–739) and _validate_decision_event (around lines 1907–1926) currently use SQL event-type membership/chronology checks without loading the referenced observation through the attestation verifier. These must resolve extant observations through the common version-aware dispatcher before an accepted decision can rely on them.
- Audited cross-episode review: _resolve_reference_bundle uses store.get_event, so it can inherit direct-read verification, but it currently permits only v1/v2 and builds a provenance snapshot. v3 must be added only with a strict safe-field projection; do not pass identity pseudonyms or locator pseudonyms into reviewer/model context.
- Existing tests include grounded v2 evidence but no ordinary v2 proposal -> decision regression. Add it to tests/test_csd_observation_v2.py; add decision-history tampering tests to tests/test_csd_cognitive.py; add v3 cross-episode snapshot non-disclosure tests to tests/test_csd_cross_episode_review.py.
- No runtime or test files changed; no tests ran. All new gaps are recorded as unimplemented requirements, not fixed behavior.

**Repository safety note:** One documentation write in this turn initially omitted the explicit feature-branch argument and created the new design file on main. It was immediately removed with a normal delete commit (no force-push/history rewrite); main's file tree is restored for that path. The full section 15 content was then committed to the intended feature branch. Verify both branch refs and the main path before further work.


## Window handoff checkpoint — 2026-11-29 (documentation sync)

- Re-read the live feature-branch progress ledger, current handoff, and Stage 1A design contract. Live branch ref is `d191b09050481ea78b1614de324a8cdcad804956`; this agrees with the latest handoff checkpoint.
- PR #1 remains Open / Draft / Unmerged, base `main`, head `feature/csd-cognitive-memory-slice`. Preserve this state; do not merge, close, mark ready, retarget, rebase, force-push or rewrite history.
- Verified that the Stage 1A design document exists on the feature branch and is absent from `main` (GitHub contents API returned 404 on `main`). This confirms the previously documented accidental main-branch file was removed; no history rewrite was performed.
- The latest implementation checkpoint remains the code/test checkpoint recorded above; subsequent work in this audit was documentation-only. No runtime source, tests or workflow files were changed, and no tests were run. Do not mark any unexecuted test as passed.
- Carry forward the confirmed unresolved findings: (1) ordinary proposal evaluation dispatches v2 observation evidence to the v1 exact-shape validator; (2) accepted-decision history validation contains SQL-only event-type/chronology checks that must resolve and verify present observation evidence; (3) cross-episode review must expose only host-approved non-identifying metadata, never identity or locator pseudonyms.
- CI gate remains unchanged: around 2026-12-02, re-check Actions included usage and hosted-runner allocation before any runtime/test push or workflow rerun. Until capacity is verified, continue documentation/static review only. Documentation-only changes are allowed.
- Windows SQLite `SQLITE_READONLY` remains a separate unresolved local report. Do not alter WAL, `synchronous=FULL`, locking, retry or sidecar behavior without the exact traceback, SQLite error code/name and database/sidecar path/metadata.


## Live continuation audit — 2026-11-29 (v2 decision path and Run #825 verification)

- Live PR #1 metadata confirms head SHA `da5ccae98ec0283ea989536d13b8f82cb844ea36`, base `main`, state Open, Draft=true, Merged=false. The feature-branch documents were fetched directly; their blob revisions are not commit SHAs. Preserve PR lifecycle and target exactly.
- Run #825 (run ID `46250850820`, push event) was inspected at job-step and raw-log level. Both Ubuntu and Windows jobs allocated hosted runners, checked out the repository, compiled CSD/tests and executed the complete workflow matrix. Ubuntu: 655 tests, 21 skipped, OK. Windows: 655 tests, 6 skipped, OK. This verifies only the historical code/test checkpoint `bf1d1010e3352a8dcecefd34e474523aab78cb2f`; it does not re-verify the later documentation-only HEAD.
- Run #825 proves hosted runners were allocated for that run; it does not prove current remaining included Actions usage or guarantee capacity for another run. Keep the agreed Billing/capacity check around 2026-12-02. Do not push runtime/test changes, manually dispatch, or rerun before that check.
- Re-inspected `core/csd/cognitive.py`: ordinary `evaluate_proposal()` still permits v1/v2 evidence but calls the v1-only `_validate_observation()` unconditionally. The existing `tests/test_csd_observation_v2.py::test_grounded_pipeline_can_use_v2_text_observation` exercises the grounded proposal path; it does not cover the ordinary proposal path. No ordinary v2 regression exists in that file. Required focused test shape: append a valid v2 observation; append a normal `PROPOSAL_EVENT` referencing it with the existing strict proposal fixture schema; call `evaluate_proposal()`; assert the expected accepted decision and memory evidence lineage. Preserve negative unsupported-family coverage and the strict v1 validator.
- Re-inspected decision-history validation. `_validate_decision_event_history()` queries evidence `sequence,event_type` and checks chronology/family but does not load the observation payload for version-specific validation. `_validate_decision_event()` likewise queries only `event_type`. Both must resolve each extant observation through the common version-aware evidence validator before an accepted decision is trusted. A useful regression should create an accepted decision, tamper a referenced v2 observation while recomputing ordinary payload/event digests through the test's direct-SQL corruption helper, then assert that direct decision read/history validation fails closed. Missing-evidence semantics for rejected/needs-more-evidence outcomes must remain deliberate; present-but-invalid evidence is not equivalent to missing evidence.
- Re-inspected `core/csd/cross_episode_review.py::_source_evidence()`. Current v2 provenance projection includes fields such as `external_ref`, `source_ref`, and `source_artifact_ref`; these must not be copied into the v3 reviewer/model context because v3 versions may be identity/resource locator pseudonyms. v3 must have its own host-approved non-identifying metadata allowlist and tests that inspect the complete serialized review input, not merely selected fields.
- No runtime or test files were changed and no tests were run in this continuation. Windows SQLite `SQLITE_READONLY` remains separate and unresolved; no WAL, synchronous, locking, retry, or sidecar changes are justified without the requested local traceback and filesystem diagnostics.
- Stage 1A remains design-only. No v3 host attestation, nonce ledger, pseudonymization or CSD host-ingestion capability is implemented. No test is upgraded to passed by static review.


## Documentation synchronization result — 2026-11-29

- The continuation audit and handoff were committed on the explicit feature branch. Initial progress update: `86801d96531ef3e04d28cc10535301b0fdfc2e61`; handoff update: `3cf10016ec2fb8b73f4642b25e381acb4e97ba57`.
- The handoff update is the verified feature-branch tip at this checkpoint. PR #1 reports the same head and remains Open / Draft / Unmerged with base `main`.
- These are documentation-only commits. They do not change the code checkpoint verified by Run #825 and do not trigger a claim of new runtime/test verification.


## Worker DTO boundary follow-up — 2026-11-29

- Audited current worker/observation contracts and recorded existing limits in Stage 1A design §16. Current protocol v4 has 1 MiB message / 512 KiB input caps, 128-character IDs, 512-character target refs, 64 warnings of up to 1,024 characters, bounded scalar result metadata, and SurfCore's 256,000-character content cap. These are transport limits, not v3 per-reference UTF-8 byte limits.
- Static pass-through finding: `response_to_observation_result()` copies worker warnings unchanged; `WorkerHost.observe_with_metadata()` returns result metadata unchanged; coverage notes remain free-form strings. These values are not safe merely because count/length/type bounds pass. The v3 host path must discard/map worker free text to host-authored allowlisted codes and use an explicit metadata projection.
- `WorkerHost` request_id correlation and adapter/platform/target matching are not host proof. Caller request_id cannot replace the host-generated nonce or MAC.
- No runtime/test files changed and no tests ran. See design §16 for the exact follow-up contract and sentinel-string test matrix.


## Cross-episode transitive identifier audit — 2026-11-29

- Followed the actual identity derivation: SurfCore observation_id = plain SHA-256(platform/account_ref/record_id); CSD event_id = `observation:{adapter_id}:{observation_id}`. These identifiers are stable/linkable and cannot be treated as harmless labels.
- The current cross-episode review snapshot exposes the source event_id in `source_evidence`, evidence_event_id in evidence spans, and passes nested historical claim objects (which include event IDs) plus proposal/claim identifiers and claim digests. It also passes event source/type/sequence/occurrence metadata. Therefore top-level account/context/actor/parent field removal alone is not sufficient.
- Added design §17: a distinct v3 reviewer projection using per-snapshot local source aliases, explicit claim/source allowlists, and transitive serialized-input sentinel tests. Preserve existing v2 snapshot shape/digests for historical compatibility.
- The v3 projection must exclude all stable CSD/event/claim/proposal IDs, raw and pseudonymized locators, identity pseudonyms, key metadata, adapter/request/target refs, worker warnings/metadata, and free-form coverage notes. Source content remains untrusted; this is not a claim that identifiers embedded in content are redacted.
- Static only. No source/test edits or test execution. See design §17.


## Decision validator naming and exact v2 fixture correction — 2026-11-29

- Corrected a naming error in earlier audit notes: current code has `_validate_decision_event_history()` and `_apply_decision()`; it does **not** have a method named `_validate_decision_event()`. The former is used by direct durable decision reads; the latter is used when applying decision projection events.
- Confirmed the ordinary v2 regression can reuse `tests/test_csd_observation_v2.py::evidence()` plus the strict normal proposal payload shape from `tests/test_csd_cognitive.py::CognitiveMemoryStoreTests.proposal()`. Must append a normal `PROPOSAL_EVENT`, not a grounded proposal, then call `evaluate_proposal()` and assert accepted memory lineage.
- Decision evidence tamper test should alter a semantic invariant such as `untrusted=true` to false while recomputing ordinary payload/event hashes. Do not claim legacy v2 detects a fully self-consistent rewrite with every self-asserted digest updated; v2 has no host MAC. Test direct `get_event(decision_id)` through history validation and independently exercise `_apply_decision` during projection/replay.
- Design §18 records exact fixture construction and the distinction between invalid evidence and missing evidence. No code/test change or execution.


## Upstream QQ journal and v3 field-bound audit — 2026-11-29

- Inspected `integrations/surfcore-qq-journal/observation-journal.mjs` and `observation-policy.mjs`. QQ journal uses an injected HMAC key (Buffer >=32 bytes), domain strings for account/conversation/sender/source-message/record, and `hmac:v1:<64 hex>` pseudonyms (72 characters). It checks raw refs for non-empty only, with no explicit UTF-8 byte cap; code checks key length but not CSPRNG provenance.
- QQ journal content cap is configurable 1–16,000 code points (default 16,000), default journal cap 64 MiB, readPage 1–500. The separate SurfCore mapper permits 256,000 Python characters; Bilibili DTO references are still accepted as non-empty raw values. The journal is local JSONL and not integrated with CSD host attestation or production WorkerHost.
- Added design §19 with source-of-limit ledger. Existing character/transport limits are not v3 UTF-8 byte limits. Raw QQ/Bilibili reference bounds, envelope/nonce/key-ID limits and canonical payload byte limits remain unresolved until authoritative platform SDK/API constraints are traced.
- No runtime/test files changed; no tests or Actions were run.


## Host attestation path audit — 2026-11-29

- Audited the complete feature-branch tree and the actual CognitiveMemoryStore, CSDStore, WorkerHost, observation DTO and CSD projection/read/recovery paths. There is currently no v3 attestation implementation, host signing/keyring module, v3 event type or host-to-CSD attested append API.
- CognitiveMemoryStore.submit_event() validates with internal=False; its event allowlist includes v1/v2 but no v3. This currently rejects an unknown v3 event type by default. _validate_event(internal=True) is used only by the internal CSD decision append path and is not host proof.
- get_event() verifies unkeyed payload SHA-256, canonical JSON and event-envelope digest, then event-local schema. These checks establish consistency, not writer identity. Duplicate acknowledgement reuses get_event() before acknowledging; v3 MAC verification must be added to the same shared validation path. Recovery currently validates ordinary hashes/schema and replays projections, with no keyring/MAC verification.
- WorkerHost only returns v1/v2 ObservationResult plus worker metadata; it does not sign, pseudonymize, generate host nonce or append to CSD. The local QQ journal HMAC is separate and not integrated.
- Clarified that core/csd/store.py is the older generic persistence spike; Stage 1A's typed cognitive event store is core/csd/cognitive.py. Do not route v3 around the typed store through the generic API.
- Added design §20 with required shared pure verifier, verification order for append/duplicate/direct-read/Recovery, nonce/idempotency rules and path matrix. Static only: no source/test edits or test execution.


## Key custody and module-boundary decision — 2026-11-29

- Chose asymmetric Host-to-CSD attestation as the protocol direction: Host-only Ed25519 private signing key; CSD receives only a pinned public-key verification registry. HMAC cannot provide this verify-only boundary because the verifier needs the same secret required to mint a MAC.
- Identity pseudonymization remains independent HMAC-SHA-256 using a separate random secret, purpose/platform domain separation and a pinned Stage 1A key version. Do not reuse QQ journal, platform bearer, identity or signing keys.
- Defined ownership for IdentityKeyProvider, AttestationSigner, AttestationVerifier, HostObservationIngestor and CognitiveMemoryStore. Added typed trust-transition DTO inventory and explicit prohibited fields at each boundary.
- Key lifecycle: no silent key generation/rotation; identity key pinned until explicit pseudonym migration; historical attestation public keys retained for every durable event; missing keys fail closed. Public-key trust registry must be anchored outside mutable SQLite so a DB editor cannot replace event and verification key together.
- Windows 11 production secret custody remains unimplemented: evaluate DPAPI/Credential Manager + restrictive ACL and a user-controlled encrypted recovery export. Database + key registry must be backed up as one set; use SQLite online backup/checkpoint rather than copying only the main DB while WAL may be active.
- Repository currently has no crypto dependency manifest and workflow installs no crypto package. Ed25519 implementation selection/pinning and Ubuntu/Windows CI dependency setup are explicit gates; do not write a homemade primitive or fallback to HMAC.
- Added design §21. Static/design only: no source/test changes or execution. Billing/Hosted Runner gate remains in force.


## Windows worker/key-isolation audit — 2026-11-29

- Reviewed Windows worker environment construction, launch plan, process launcher, fixed entrypoint/dispatch and WorkerHost. The environment is explicit and rejects unknown inherited variables; process launch is suspended-first with Job assignment and explicit stdio handle inheritance; the worker entrypoint uses a fixed dispatch table.
- This is a useful basis for keeping identity HMAC secrets and Ed25519 private keys out of the worker. Worker receives only bounded request bytes; raw target refs required for reading may cross this transport, but no key bytes, CSD path/handle, signer capability or key-provider path may be sent.
- Important caveat: WorkerHost is still injected-executor orchestration and does not itself create a process. The reviewed Windows process components exist, but this audit does not prove the actual DSH/SurfCore application wires a complete production executor end to end. AppContainer ACL/token/handles/runtime and production wiring still require end-to-end verification.
- Added design §22. No source/test changes or execution.


## Live handoff checkpoint — 2026-11-29 (Windows Worker/key boundary)

- **Live Git state:** branch feature/csd-cognitive-memory-slice HEAD is 62c669317ca32d0c535c22b908e8935ed67ae8ff. PR #1 points to the same head, remains Open / Draft / Unmerged, base main, head feature/csd-cognitive-memory-slice. This full live SHA supersedes earlier shortened/mistyped references.
- **Latest Stage 1A design state:** docs/design/host-identity-pseudonymization-and-attested-observation-v1.md is at blob 594a3002481c4d90feb4381ad1df2767040b9e2d before this synchronization. It records §20 attestation verification choke points, §21 key custody/typed DTO decisions, and §22 Windows Worker isolation review.
- **Windows Worker static findings:** existing components include explicit worker environment allowlisting, suspended process launch followed by Job Object assignment before resume, controlled inherited stdio handles, AppContainer setup with an empty capability set, resource limits, staged runtime/temp access controls, and a fixed worker dispatch table. These are source-level component findings only.
- **Critical limitation:** repository review has not yet proven that production DSH/SurfCore assembly actually creates and uses the complete Windows executor, that the launched process receives the intended AppContainer token/ACL/handle set at runtime, or that no alternate executor/ingress path bypasses the boundary. WorkerHost is an injected-executor orchestration layer; its existence alone does not prove OS sandbox activation.
- **Key custody decision remains design-only:** asymmetric Ed25519 Host signing with CSD verify-only public keys; independent HMAC-SHA-256 identity pseudonymization key; no key bytes or signing capability in Worker. No v3 attestation module, signer/keyring, dedicated attested CSD append path, Windows DPAPI/Credential Manager storage, or crypto dependency has been implemented.
- **Other known open correctness gaps:** ordinary v2 proposal validation still has the v2-to-v1 validator dispatch defect; decision-history direct-read and replay paths still need independent semantic observation-payload validation; v3 reviewer projection still needs snapshot-local aliases and strict field allowlisting. The Windows Worker design review does not fix these.
- **Verification status:** no source or test files were changed in this documentation checkpoint. No local test suite or live DSH/SurfCore integration/security test was executed. Latest previously recorded full Ubuntu/Windows matrix success remains Run #825 on its historical code checkpoint; it does not verify the current documentation HEAD or the Worker/key boundary. Do not mark unrun tests as passed.
- **Actions gate:** continue static review and documentation only until GitHub Billing/included Actions usage and runner availability are checked. Earlier owner-provided figures showed GitHub Free included compute exhausted and no payment method; recheck around 2026-12-02 before any runtime/test change that may trigger Actions. Do not add payment details or incur charges without explicit consent.
- **Next required audit:** trace the real repository call graph from DSH/SurfCore adapter entrypoints through Worker executor/factory/registry assembly, OS process/AppContainer launch, WorkerHost response validation, Host observation ingestion and CSD append. Identify (1) who creates the process, (2) whether the production path actually selects the Windows executor, (3) whether plugin/worker code can reach identity/signing services or key material, and (4) whether a WorkerResponse can enter any CSD append path without Host validation. Distinguish repository-proven wiring from external DSH/SurfCore runtime behavior not present in this repository.
- **After that audit:** only then choose the pinned crypto dependency and Windows secret-storage implementation. Do not handwrite Ed25519, silently fall back to HMAC, or treat public-key metadata stored beside an event as a trust anchor.
- **PR safety:** never merge/close PR #1, convert it from Draft, change base, rebase, force-push, rewrite history, or sync fork without explicit user authorization.


## Worker production execution-chain audit — 2026-11-29

- Live branch baseline at audit start: `414a2633307bfcc9d90db520181460798b027924`; PR #1 head matched. The full tree contains 169 tracked paths and no DSH/SurfCore application entrypoint, production composition root, concrete WorkerExecutor, or executor factory.
- Confirmed the actual repository components are disconnected: ObservationAdapterRegistry is an in-process trusted-code dispatcher; WorkerBackedObservationAdapter receives an injected WorkerHost; WorkerHost receives an injected WorkerExecutor and explicitly creates no subprocess; Windows modules provide low-level launch/stdio/AppContainer primitives but no production executor assembles them; the fixed worker entrypoint only handles stdin/stdout dispatch.
- Therefore production process creation, Windows executor selection, and actual DSH/SurfCore AppContainer token/ACL/handle state are **unverified**. Do not claim the production chain is sandboxed.
- No identity HMAC provider, Ed25519 signer, keyring, or secret-storage service exists. The current worker environment allowlist rejects unknown variables; low-level launcher uses an explicit stdio inherited-handle list and supports empty AppContainer capabilities. External DSH/SurfCore runtime reachability cannot be inferred.
- No direct WorkerResponse-to-CSD production caller exists in the repository. However, `CognitiveMemoryStore.submit_event()` publicly accepts supported observation v1/v2 events without Host attestation, and `observation_evidence_to_csd_event()` can construct a v2 event. Any in-process code holding the store can bypass WorkerHost and submit v1/v2 directly. This is a Host-provenance gap, not evidence that the child Worker currently owns a CSD handle.
- Data-flow finding: warnings are copied unchanged into ObservationResult but are not currently mapped into CSD; detailed WorkerHost metadata is returned unchanged but ordinary observe() drops it; coverage notes flow through worker protocol -> ObservationEvidence -> v2 CSD mapping and can be durably persisted as free-form strings. V2 also persists raw structured refs; it is not pseudonymized.
- Added design §23 with component-by-component call-chain findings, five security answers, warning/metadata/coverage routes, and explicit production-vs-static evidence distinctions. No source/test changes or test execution.
- Actions: latest run #825 (2026-11-29 10:08:49 UTC) passed both Ubuntu and Windows jobs on code head `bf1d1010e3352a8dcecefd34e474523aab78cb2f`; both allocated real GitHub-hosted runners (IDs 1000001485 and 1000001484) and all listed test steps completed successfully. It is historical code-checkpoint evidence, not a test of current doc-only head or DSH/SurfCore runtime integration. Runs #824 and earlier inspected failures are superseded for the code checkpoint by #825.
- Billing: account-level Actions billing/usage could not be read through the available GitHub repository integration. Runner allocation is now demonstrated by #825, but included quota/billing balance and future availability remain unverified. Do not dispatch/rerun or make code/test changes until the user-provided Billing page is rechecked; do not add payment details or incur charges.
- Workflow push/PR path filters exclude `docs/**`; this documentation-only update is not expected to trigger the CSD workflow. No manual dispatch/rerun was issued.
- Remaining next work: (1) obtain/inspect external DSH/SurfCore composition or local runtime trace; (2) decide and implement a narrow Host composition + attested v3 ingress, explicitly preserving public v1/v2 as legacy/unattested or closing any unintended path; (3) add adversarial tests for direct v1/v2 bypass and warnings/metadata/coverage-note leakage; (4) then choose/pin Ed25519 dependency and Windows secret custody. Do not implement until Billing gate and real integration point are clear.


## Follow-on CSD integrity audit — 2026-11-29

- Extended static review to `CognitiveMemoryStore.submit_event()`, `_validate_event()`, `_validate_event_local_shape()`, `get_event()`, `_validate_decision_event_history()`, `_apply_decision()`, `_apply_projection_event()`, and Recovery.
- v1/v2 public observation submission is structurally validated (v1 in projection application; v2 at _validate_event and projection), but neither is Host-authenticated. Hash integrity and schema validity do not prove authorized Host provenance. The v2 `untrusted: true` flag is caller-controlled data, not attestation.
- v2 coverage notes are only constrained to non-empty strings; no privacy scrubber or allowlist exists. The v2 validator verifies shape/digest/timestamps/coverage consistency but not pseudonymization or source authenticity.
- Direct read, duplicate acknowledgement and Recovery revalidate observation schema. However `_validate_decision_event_history()` and `_apply_decision()` check referenced evidence existence/order/type without independently loading and semantically validating each referenced observation payload at that decision boundary. Add a shared evidence-integrity helper in a future code change; preserve missing-evidence behavior for needs_more_evidence/rejected.
- Added design §23.6–§23.7 documenting this distinction and the future Host-only v3 verifier-backed ingress requirement.
- No source/test changes and no tests executed. Actions/Billing gate remains unchanged; no workflow dispatch/rerun.


## DSH / SurfCore external-source audit — 2026-11-29

- Corrected the previous blocker: the public source baselines were already known and are now inspected directly; no further source export from the owner is required for repository-level conclusions.
- Pinned SurfCore v0.8.8 at 0deb8261afe4c31b3127759ee4de36a1439cf422 and DSH dsh-v0.2.2-rc.3 at 38a6a5c965aa99ab525161efb7cc5cf1fe62fced.
- SurfCore's DSH bundle entry is plugins/surfcore/lib/index.js; its apply(ctx) creates the extension/platform composition inside the DSH plugin runtime.
- SurfCore ExtensionHost.activate() dynamically imports enabled extension code and calls activateFn(api) in-process. It does not create a child process or OS sandbox. The API exposes DSH state/config and the Bilibili credential path; enabled extensions must be treated as trusted host code. Examples default disabled.
- SurfCore does spawn a child process for the QQ bridge (src/bridge.js), but it clones the entire parent process.env and does not apply the QQBOT Worker environment/handle/AppContainer controls. This is not a dedicated observation Worker and is not a production WorkerExecutor.
- SurfCore Bilibili scheduler applies config().agent?.sandbox || 'danger-full-access' via DSH permissionPresets to its Bilibili session. The default is unrestricted file effects unless the local config overrides it. The owner's effective local override is unknown and was not changed.
- DSH dsh-v0.2.2-rc.3 defines sandbox as file-effect confinement; danger-full-access bypasses it. Its Windows ACL backend is WRITE_RESTRICTED restricted-token/Low-integrity ACL confinement, not QQBOT's AppContainer Worker. The DSH contract excludes network/process visibility from this sandbox vocabulary and records partial Windows enforcement limits.
- Updated conclusion: the missing QQBOT production Worker composition is not hidden inside SurfCore v0.8.8. SurfCore's bridge child process, in-process extensions, and DSH per-command sandbox are three different mechanisms. None wires QQBOT WorkerHost → Windows AppContainer executor → Host validation → CSD attested append.
- Architecture details and source references are in design §24. No source/test changes and no tests executed. No local config was read or modified.
- Next: inspect QQBOT's remaining internal correctness gaps statically (v2 proposal validator dispatch; shared decision-evidence payload validation; reviewer snapshot-local alias/allowlist), while the Billing/Actions gate remains closed. Do not make source/test changes or trigger Actions until Billing is rechecked.


## Ordinary proposal v2-evidence validator dispatch defect — 2026-11-29

- Static source review confirmed a concrete defect in core/csd/cognitive.py: ordinary PROPOSAL_EVENT append permits both v1 and v2 observation evidence and validates existing records through get_event(); evaluate_proposal() again permits both event types, but then unconditionally calls the strict v1 _validate_observation() validator.
- A valid v2 payload has additional provenance/digest/modality/timing fields and therefore fails the v1 validator's exact-six-key schema check. The ordinary proposal evaluation path can raise ValueError rather than reach its decision outcome.
- Existing tests cover ordinary proposal evaluation with v1 evidence and grounded proposal evaluation with v2 text evidence; no test covers ordinary MemoryProposalPipeline + v2 evidence.
- Required future correction: one shared event-type-aware v1/v2 observation validator, used by ordinary proposal evaluation and other evidence boundaries; add valid-v2 and malformed-v2 regression cases.
- No source/test changes and no test execution. This is a static code-path finding, not a passing regression. Billing/Actions gate remains closed pending owner recheck.


## Cross-episode reviewer identifier minimization gap — 2026-11-29

- Static inspection of core/csd/cross_episode_review.py found that the provider DTO excludes account_ref but still includes stable identifiers: proposal_id/proposal_event_id, claim_id, evidence_event_id, source event_id, observation_id, adapter_id, external_ref, source_ref, source_artifact_ref and content_digest. It also passes the complete persisted claim mapping rather than a reviewer-specific allowlisted DTO.
- The provider-facing support/counter reference keys are local aliases, but they do not replace the persistent identifiers elsewhere in the same review_input.
- tests/test_csd_cross_episode_review.py::test_review_input_excludes_opaque_account_identity only checks that account_ref is absent; it does not check other durable IDs or nested claim evidence.
- This is a privacy/minimization gap in the reviewer projection, not evidence that the reviewer has direct CSD/action access. The provider still receives no store handle.
- Required future correction: explicit reviewer-only field allowlist; proposal/claim/source/evidence snapshot-scoped aliases; alias-to-canonical mapping remains Host-local; remove stable source/resource references and digests unless justified. Add serialized-input leakage and cross-proposal alias tests.
- No source/test changes or test execution. Keep open until the model-visible DTO is actually minimized and regression-tested.


## Decision evidence integrity at direct-read and replay boundaries — 2026-11-29

- Confirmed that get_event() validates the decision event itself, then _validate_decision_event_history() checks referenced evidence row sequence and event_type but does not call get_event() for each existing observation.
- _apply_decision() likewise queries only event_type for referenced evidence and does not revalidate each existing observation payload/event envelope before applying the decision projection.
- Sequential Recovery validates observation events when replaying them, but that does not replace one shared decision-boundary evidence contract for direct decision reads and alternate projection entrypoints.
- Required helper: resolve evidence at the decision historical prefix; check chronology; integrity-read every existing reference; event-type-aware v1/v2 schema validation; preserve missing evidence only for needs_more_evidence/rejected; corrupt existing evidence must fail closed. Use the same helper from history validation and _apply_decision().
- No source/test changes and no tests run. Static review only; normal Recovery is not claimed to accept corrupt observation history.


## 2026-11-29 — latest consolidated audit checkpoint

This section supersedes earlier next-step wording in this file where it conflicts with the findings below.

### Confirmed findings now documented in design §24–§27

1. **DSH / SurfCore production composition:** inspected SurfCore v0.8.8 (0deb8261afe4c31b3127759ee4de36a1439cf422) and DSH dsh-v0.2.2-rc.3 (38a6a5c965aa99ab525161efb7cc5cf1fe62fced). SurfCore spawns a QQ bridge child, but does not wire QQBOT's WorkerHost / concrete WorkerExecutor / Windows AppContainer / Host-attested CSD ingress. Enabled extensions execute in-process as trusted host code. Bilibili scheduler defaults its session sandbox setting to danger-full-access unless local config overrides it; effective local value remains unknown.
2. **Ordinary proposal v2 validator defect:** ordinary proposal evaluation permits v1 and v2 observation event types but unconditionally invokes the v1-only observation validator. Valid v2 evidence can therefore fail during evaluation. Existing tests do not cover ordinary proposal + v2 evidence.
3. **Reviewer DTO identifier exposure:** cross-episode reviewer input excludes account_ref but still includes durable proposal/claim/event/observation IDs, external/source/artifact references and content digests; complete persisted claim objects are passed through. Existing test checks only account_ref.
4. **Decision evidence validation gap:** _validate_decision_event_history() and _apply_decision() check referenced evidence sequence/type but do not independently integrity-read each existing referenced observation at those decision boundaries. Sequential Recovery does validate observations during their own replay; do not claim otherwise.

### Work performed and verification status

- Updated the design document through §27, and updated this progress record and docs/HANDOFF_CURRENT.md.
- No source or test files changed. No tests executed. These are static source-audit findings, not runtime reproductions or passing regressions.
- Most recent Actions run remains #825, success on historical head bf1d1010e3352a8dcecefd34e474523aab78cb2f; it does not verify the current branch head or these findings.
- Billing / included Actions quota is still not independently verified through the GitHub repository interface. Maintain the existing gate: no manual dispatch/rerun and no source/test changes that could trigger Actions until the owner confirms quota/billing status.
- Windows SQLite SQLITE_READONLY remains unresolved; do not change WAL, synchronous, locking or retry semantics without exact diagnostics.
- Keep PR #1 Open / Draft / Unmerged, base main; do not merge, close, mark Ready, change base, rebase, force-push, rewrite history or sync fork.


## Live continuation audit — 2026-11-29 (current HEAD 22a50f1)

### Live repository and PR state
- Branch: `feature/csd-cognitive-memory-slice`; live HEAD before this documentation update: `22a50f1f8675ddee3f1a52727073fef6ec62821e`.
- PR #1 head matches the branch; PR remains Open / Draft / Unmerged, base `main`. GitHub reports `mergeable=false`.
- Current compare against `main`: diverged, 1,746 commits ahead and 10 commits behind. Do not attempt a rebase, merge-base repair, base change, force-push or history rewrite; preserve the user's explicit restrictions. Branch ancestry/conflict resolution is a separate task requiring explicit authorization.
- Repository visibility is Public.

### Actions correction and quota boundary
- Latest repository Actions run is #825 (ID `46250850820`), completed successfully on both Ubuntu and Windows.
- Run #825's workflow-run head SHA is `bf1d1010e3352a8dcecefd34e474523aab78cb2f`; the latest code/test checkpoint recorded in this ledger is `4f2c92772f31f4315e25320d193b72d86511b2c6`. The intervening trigger/documentation commits do not make the run evidence applicable to later source changes.
- Both matrix jobs were allocated and completed successfully. Full discovery reported 655 tests on each OS; Ubuntu skipped 21 and Windows skipped 6. This supersedes earlier statements that the latest runner jobs were failing before allocation.
- Latest run listing shows #825 as newest; older #816–#824 failures are historical and must not be presented as the current latest result.
- Account-level Actions Billing usage remains unreadable through the connected repository interface. Run #825 proves runner capacity at that time, not remaining included quota or a billing reset. No payment method, billing setting, dispatch or rerun was changed. Keep the planned approximately 2026-12-02 owner-side Billing check before any source/test push.

### Current-HEAD source reinspection
- Re-fetched `core/csd/cognitive.py`, `core/csd/cross_episode_review.py`, `adapters/csd_mapping.py`, and `adapters/worker_host.py` at live HEAD.
- **Ordinary proposal v2 dispatch remains defective:** `evaluate_proposal()` permits both observation event types, then unconditionally calls the v1-only `_validate_observation()`. This is still present at current HEAD.
- **Decision evidence boundaries remain metadata-only:** `_validate_decision_event_history()` and `_apply_decision()` inspect existing referenced evidence sequence/type but do not independently integrity-read each referenced observation and dispatch its v1/v2 schema validator. Sequential Recovery still validates observations during their own replay; do not describe this as Recovery skipping observation validation.
- **Reviewer input still leaks persistent identifiers:** `_build_review_snapshot()` includes proposal ID/event ID/sequence/state version; `_source_evidence()` includes claim ID, evidence event ID, source event ID/sequence, observation/adapter IDs, external/source/artifact references and content digest. The existing review payload also persists proposal linkage fields. The current account_ref exclusion test is insufficient.
- **Observation ingress remains unattested:** `adapters/csd_mapping.py` copies platform/account/context/actor/external/source references directly into public Observation v2 event payloads. `adapters/worker_host.py` remains an injected-executor host abstraction; no identity-key provider, canonical subject resolver, verifier-backed Host attestation or Host-only CSD append is wired. SurfCore's local journal HMAC does not supply this missing CSD trust boundary.
- No source/test files were changed and no tests were run during this audit.

### Design ordering clarification
- The shared observation-evidence helper in the next task closes defects in the existing ordinary memory-proposal/decision path. This is not implementation of the future Stage 4 cross-episode preference-revision adjudicator. Keep the Stage 1A → 1B → 1C → 2 → 3 → 4 order for identity-bound preference revision and Life Engine integration.
- The next work unit is design-only: formalize one transaction-aware v1/v2 evidence resolver and the reviewer-only allowlisted DTO/snapshot-scoped alias contract. Do not touch source/test paths until the owner confirms Actions quota availability.

### Unchanged blockers
- Windows SQLite `SQLITE_READONLY` remains unresolved; require exact traceback, SQLite error code/name, and DB/sidecar paths before changing SQLite behavior.
- PR #1 remains Open / Draft / Unmerged, base `main`; no merge, close, Ready conversion, base change, rebase, force-push, history rewrite or sync fork.


### Follow-up precision — reuse the existing event-integrity read path
- A deeper current-HEAD inspection found an existing partial helper: `_validate_existing_evidence_history()`. It is called from ordinary and grounded proposal event-local validation. It checks chronology and calls `get_event()` for existing v1/v2 observations, but skips integrity validation for existing wrong-type references and returns no structured resolution result.
- `get_event()` already verifies payload presence/type, payload digest, JSON object shape, canonical serialization, event-envelope digest, then calls `_validate_event_local_shape()`. For observation v1/v2 this dispatches to the corresponding strict schema validator. It is transaction-aware: when the CSD connection is already in a transaction it reuses that same connection/snapshot.
- Therefore the future shared resolver should **extend/reuse** this path rather than duplicate payload/envelope hashing. For every existing reference (including wrong-type events), call `get_event(event_id, _validate_decision_context=False)` inside the caller's active transaction; then classify its event type. Disabling only decision-context recursion still leaves envelope and event-local validation active. Confirm the supplied `db` is the store's active connection before relying on this behavior.
- Current `evaluate_proposal()` calls `get_event()` first, so v2 already passes its event-local v2 validation; the subsequent unconditional v1 call is the redundant failing step. The shared resolver should remove this duplicate validator call and own the type dispatch exactly once.
- This refinement narrows implementation scope: no new low-level event decoder/hash implementation is needed unless a transaction/connection invariant proves otherwise. Source/tests remain unchanged and unexecuted.


## Host-only v3 attestation / trusted CSD write audit — 2026-11-29

### Current implementation verified at HEAD 32eb65b
Static source review covered WorkerHost, Worker protocol v4, observation contracts, SurfCore mapping, CSD mapping, worker entrypoint, Windows AppContainer/environment/process/pipe components and CSD event validation.

Confirmed present:
- Worker entrypoint uses a fixed dispatch table and host-selected dispatch key; no request-controlled module import or callable.
- Windows environment is explicit/allowlisted; worker process is launched suspended and assigned to a Job Object before resume; AppContainer capability list is empty; pipe handles are explicitly split.
- Worker response bytes are bounded and decoded with exact protocol/schema checks; response request_id and adapter ID/version are bound to the request.
- Observation evidence is explicitly untrusted in the v2 contract.

Confirmed gaps:
- WorkerHost is only an injected-executor orchestration layer. It does not create the worker, own keys, pseudonymize, attest or append to CSD.
- WorkerHost's protocol binding checks request_id + adapter_id/version. Platform and external_ref/target matching occur later in WorkerBackedObservationAdapter, not in WorkerHost. A future signer must not run until the trusted ingestor has independently enforced the full pinned manifest/platform/operation/target binding.
- WorkerResponse contains worker-provided observation_id and provenance/reference fields. The SurfCore mapper derives observation_id with unkeyed SHA-256 over platform/account_ref/record_id. This is not a Host pseudonym.
- `adapters/csd_mapping.py::observation_evidence_to_csd_event()` creates event_id/correlation_id from adapter_id + observation_id and copies raw account/context/actor/external/source/artifact references into the v2 payload.
- `CognitiveMemoryStore.submit_event()` accepts the legacy v1/v2 public observation family. There is no v3 event type, Host signer, verifier/keyring, VerifiedAttestedObservation capability or dedicated Host append API. The v3 type remains rejected by the typed event allowlist.
- `internal=True` is only an internal CSD decision-append control; it is not a Host identity proof and must not be reused as an attestation bypass.
- WorkerHostResult exposes bounded worker result_metadata. It is not currently the CSD trust boundary and must not be used as an authoritative field source or persisted without a separate allowlist.
- No production composition root in this repository wires WorkerHost, a concrete Windows executor, Host identity/key custody, signer, CSD verifier and v3 append together.

### Critical trust-boundary decision
Because DSH/SurfCore extensions are loaded in-process by the runtime, the Host signer and identity keys must not be placed inside a SurfCore extension or any process that loads third-party extension code. The production trust root must be a dedicated QQBOT Host process (or an equivalently isolated trusted service) that:
1. owns the CSD database, key providers, signer and public-key trust anchor;
2. accepts only a narrow, authenticated local IPC request from the DSH/SurfCore bridge;
3. resolves adapter/platform/operation against a Host-owned allowlist rather than trusting caller manifests;
4. launches the isolated Worker itself with the existing Windows AppContainer controls;
5. validates the full Worker response and request/manifest/target binding;
6. pseudonymizes raw references in Host memory, creates a Host nonce/event identity, signs the v3 envelope and alone invokes the CSD attested append API.

DSH/SurfCore remains a platform bridge/caller. It receives neither CSD handles/paths nor identity/signing secrets, and it cannot select arbitrary adapter code, operation, dispatch key or capabilities. The local IPC peer authentication, message schema, ACL and replay policy are an explicit design gate before implementation; do not assume same-user named-pipe ACL alone proves which local process connected.

### Trust semantics
- Ed25519 signature means the trusted Host accepted and attested this exact normalized envelope. It does not prove the platform content is factually true, that the source account is authentic, or that the actor's claimed identity is correct.
- Worker content, timestamps, roles, coverage and source-provided statements remain untrusted evidence even after Host attestation. The attestation authenticates the Host's processing/provenance boundary, not the truth of the content.
- Legacy v1/v2 remain readable as explicitly unattested evidence under existing policy. They must never be silently upgraded to v3 or treated as identity-bound evidence.
- Worker-supplied observation IDs, event IDs, nonce, key IDs, signatures, HMAC-looking values, source labels and result metadata are never authoritative. Host generates all event envelope identity and attestation fields.
- Host must re-check exact platform and target binding before signing, even if a current adapter wrapper already performs a later check. No attestation may be minted from a partially validated WorkerHostResult.

### Next implementation gates
1. Finish the narrow local IPC/Host composition design and threat model.
2. Pin the Ed25519 library and deterministic dependency installation; current workflow installs no crypto dependency.
3. Select and test Windows OS-protected key custody and recovery/backup.
4. Finalize the v3 DTO allowlist, canonical signing bytes, nonce ledger and transaction semantics from §20–21.
5. Only after Actions Billing is owner-confirmed, implement Host key providers/verifier and dedicated CSD v3 append, then adversarial tests.
No source/test changes or tests were performed in this audit.


### Local IPC follow-up design boundary
- The dedicated QQBOT Host must treat the DSH/SurfCore bridge as an untrusted request source even when it runs under the same Windows user.
- Expose only a bounded observation-request API with platform/target/modality scopes resolved against Host-owned policy. Do not expose generic commands, arbitrary URLs/fetch, filesystem paths, adapter manifests, dispatch keys, SQL/CSD queries, signer methods or side-effect capabilities.
- Host creates internal request IDs and worker protocol identities; caller-supplied IDs are correlation hints only. Apply message-size, timeout, concurrency and per-scope rate limits.
- Windows named-pipe ACL and remote-client rejection are necessary transport controls but do not identify a specific plugin inside the DSH process. Verify client PID/token/image identity where feasible, while retaining server-side scope authorization as the actual capability boundary. Do not place shared secrets in DSH environment variables.
- A dedicated minimal bridge process may improve caller identity, but only after its binary integrity, launch chain and process identity can be verified. Do not assume SurfCore's current QQ bridge is suitable; it inherits the DSH environment and is not the QQBOT worker.
- No local IPC server/client or authorization policy is implemented. Define platform-specific peer verification and scope consent before implementation; do not broaden this into a general RPC framework.


## Current continuation audit — 2026-11-29 (live source HEAD eb636697)

### Live repository / PR / Actions
- Branch `feature/csd-cognitive-memory-slice` HEAD: `eb6366979ca0cb1ae51bd0360e4e10393785721f`.
- PR #1 head matches branch HEAD. PR remains Open / Draft / Unmerged, base `main`; GitHub reports `mergeable=false`. Do not merge, close, mark Ready, change base, rebase, force-push, rewrite history or sync fork.
- Latest repository Actions run is #825 (ID `46250850820`), success on both Ubuntu and Windows. Both jobs allocated real runners and completed all workflow steps, including the full test-discovery step (655 tests discovered per OS; Ubuntu skipped 21, Windows skipped 6). Run #825 tested `bf1d1010e3352a8dcecefd34e474523aab78cb2f`, not the current HEAD or the findings below. Older #816–#824 failures are not the latest run.
- Account-level Billing/remaining included usage remains unreadable through the connected GitHub interface. Run #825 proves capacity at its execution time only. Preserve the approximately 2026-12-02 owner-side Billing check; no source/test edits, workflow dispatch/rerun, payment or billing-setting changes until owner confirms quota availability.

### Current-HEAD source audit — reviewer DTO privacy
- Re-fetched `core/csd/cross_episode_review.py` and `tests/test_csd_cross_episode_review.py` at this HEAD.
- `_build_review_snapshot()` currently sends proposal ID, proposal event ID, proposal sequence, and state version to the reviewer. The support/counter reference bundles also include claim IDs and claim digests.
- `_source_evidence()` includes stable event IDs, event type, sequence, occurrence time, source, and provenance fields including observation ID, adapter ID/version, platform, external/source/artifact references, timestamps, coverage, extraction metadata, content digest and trust marker. Claim rows also include claim ID, claim digest and evidence event ID. Only `account_ref` is currently explicitly tested absent.
- Positional labels such as `support-01` are not snapshot-scoped opaque aliases while canonical IDs remain elsewhere in the same provider input. The planned transient alias-to-canonical map is not implemented. No alias isolation across proposals is established.
- `record_review()` persists proposal linkage, proposal sequence, proposal digest, review-input digest and a review ID derived from that payload. These are durable internal audit bindings, not provider-safe identifiers; keep the distinction explicit. The reviewer DTO must not leak them, and future durable review schema should retain only the minimum CSD-owned binding required for integrity/Recovery.
- Existing test `test_review_input_excludes_account_reference` asserts only that the literal field name `account_ref` is absent. It does not recursively inspect the serialized provider input for canonical IDs, source references, stable digests or cross-proposal correlation.
- Required implementation remains the §3.36 contract: a complete allowlisted reviewer-only projection, deterministic snapshot reconstruction, per-snapshot aliases with no cross-proposal correlatability, transient Host-local alias map, provider-output alias validation, and no canonical IDs/alias map in provider input/output, durable review events, diagnostics or logs. Add recursive serialization and shared-source/two-proposal regression tests.

### Current-HEAD source audit — ordinary and decision evidence validation
- `evaluate_proposal()` still permits both Observation v1 and v2 event types, but unconditionally calls the v1-only `_validate_observation()` after `get_event()`. Since `get_event()` already dispatches v1/v2 through `_validate_event_local_shape()`, this is a redundant v1-only call and can reject valid v2 evidence.
- `_validate_decision_event_history()` and `_apply_decision()` check evidence row existence, sequence/type and outcome-specific missing/wrong-type semantics, but do not integrity-read every existing evidence reference at those decision boundaries. Sequential Recovery still validates observation events during their own replay; do not describe this as Recovery skipping observation validation.
- Reuse the existing transaction-aware `_validate_existing_evidence_history()` / `get_event()` path as specified in cross-episode contract §3.37. The shared resolver must use the active CSD connection/snapshot, call `get_event(event_id, _validate_decision_context=False)` for every existing reference (including intact wrong-type records), enforce the caller's historical sequence boundary, and preserve distinct missing / wrong-type / malformed / corrupt classifications. Do not duplicate payload or envelope digest logic. Remove the redundant v1-only validator from `evaluate_proposal()` and centralize v1/v2 dispatch.
- Preserve current legitimate missing-evidence outcomes (`needs_more_evidence` / `rejected`) and rejected wrong-type semantics, while ensuring corruption is never downgraded to missing. Legacy v1/v2 remain explicitly unattested/untrusted; do not imply that integrity validation proves Host attestation or source truth.

### Work performed / gates
- Static GitHub source, test and Actions inspection only. No source/test files changed; no tests executed; no Actions dispatch/rerun; no Billing/payment changes.
- Windows SQLite `SQLITE_READONLY` remains unresolved; require exact traceback, SQLite error code/name, and DB/sidecar paths before changing SQLite behavior.
- The next permitted code work remains after owner-side Billing confirmation: implement the shared evidence resolver and focused tests first; then implement the reviewer DTO/alias boundary and recursive leakage tests; run focused suites before the Ubuntu/Windows matrix. Never mark an unexecuted test as passed.


### Evidence resolver call-chain refinement — 2026-11-29
- _validate_existing_evidence_history(db, ...) queries with the supplied connection but calls self.get_event(), which always reads via self._db. All current inspected callers use the store connection, so no current cross-connection failure is established; nevertheless, the invariant is not enforced. Future shared resolver must require db is self._db and db.in_transaction, or explicitly make get_event use the supplied connection.
- The helper currently calls get_event() only for v1/v2 observation types. Existing wrong-type rows are skipped after chronology validation. evaluate_proposal() later integrity-reads each reference, but decision-history and _apply_decision() currently classify existence/type/sequence without an equivalent common read. The resolver should integrity-read every existing row before type classification so corrupt wrong-type evidence fails as corruption, not as a clean wrong-type or missing reference.
- get_event() already dispatches v1/v2 via _validate_event_local_shape(). evaluate_proposal() then redundantly calls v1-only _validate_observation() for both, creating the v2 false-rejection risk.
- Recovery validates earlier events at their own replay boundary; do not describe this as Recovery wholly skipping observation validation. The inconsistency is at proposal/decision reference boundaries.
- Required tests: valid v1/v2, missing semantics, clean wrong-type, corrupt wrong-type, corrupt observation, future chronology, and foreign/non-transactional connection rejection. No tests have run for these cases.


## Actions billing applicability correction — 2026-11-29

A review of the live repository visibility, workflow configuration, Run #825 job payloads, and current GitHub billing documentation corrects the earlier assumption that the exhausted GitHub Free included compute necessarily blocks this repository's standard Actions jobs.

- GitHub currently reports Ar1mead/QQBOT as **public**. The active workflow uses only the standard ubuntu-latest and windows-latest labels; it does not request larger runners.
- GitHub's current billing documentation states that standard GitHub-hosted runners in public repositories are free and do not consume the account's included compute usage. The private/internal repository quota rule does not apply to these jobs. This is conditional on the repository remaining public and the workflow continuing to use standard runners.
- Run #825 (ID 46250850820, 2026-11-29 10:08:49Z) independently confirms real runner allocation: Windows runner ID 1000001484 and Ubuntu runner ID 1000001485. Both jobs completed all 52 steps successfully, including the full test-discovery step. The recorded discovery count was 655 tests per OS (Ubuntu skipped 21; Windows skipped 6).
- Run #825 tested code commit bf1d1010e3352a8dcecefd34e474523aab78cb2f. A GitHub compare from that commit to live branch HEAD 139296860ac754b17d22dd927e235d444f3b5b78 shows 92 commits and exactly four changed paths, all documentation files. No source or test path changed in that range, so the current source/test tree is the same code tree that Run #825 tested.
- Therefore, the earlier 2026-12-02 included-compute reset check is **not a prerequisite for this workflow's standard public-repository runner jobs**. That gate is superseded for the current public/standard-runner configuration. Reassess before any change that makes the repository private, selects a larger runner, adds billable services, or materially increases paid storage use. No payment method, billing setting, repository visibility, or runner type was changed.
- Runs #823 and #824 did fail on earlier code revisions; #825 is the later successful full matrix and supersedes those failures as the latest verification of the code tree. It does not verify any source changes made after bf1d101; none exist in the compared range.

### Current implementation work unlocked

The Actions compute quota is no longer a reason to defer the already-defined code/test work under the current public-repository configuration. The next implementation order remains:
1. Shared CSD evidence resolver: same active transaction/snapshot, integrity-read every existing referenced event before type classification, preserve missing and clean wrong-type semantics, and remove the redundant v1-only validation after the existing v1/v2 dispatcher.
2. Focused resolver regressions for v1/v2, missing, clean wrong-type, corrupt wrong-type, corrupt observations, future sequence, and connection/transaction ownership.
3. Reviewer DTO allowlisted projection and snapshot-scoped opaque aliases, followed by recursive leak and cross-proposal unlinkability tests.

This section records verification evidence and changes the old billing gate; it does not claim that the new resolver or reviewer DTO has been implemented or tested. The Windows SQLITE_READONLY diagnosis remains a separate unresolved issue and must not be changed speculatively.


## Shared evidence resolver implementation and hosted verification — 2026-11-29

### Implemented

- Commit c5a65a7dcf59854e17fc95adb5464e1ca06aa831 replaces the observation-only helper behavior with a structured evidence resolver. It enforces that the supplied connection is exactly the store's active SQLite connection and that a transaction is active; event-row chronology and get_event integrity reads therefore share one snapshot.
- Every existing evidence reference is read through get_event(..., _validate_decision_context=False) before type classification. A missing row remains None; an existing row with missing/corrupt payload or envelope raises CognitiveIntegrityError rather than being downgraded to missing. Stored sequence is checked against the same snapshot.
- The shared resolver is now used by ordinary proposal evaluation, decision-history validation and _apply_decision(), as well as the existing proposal event-local validation path.
- Ordinary evaluate_proposal() no longer runs the redundant v1-only _validate_observation() after get_event() has already dispatched the v1/v2 schema. Valid v2 observation evidence can now pass the ordinary proposal path.
- Existing missing-evidence outcomes (needs_more_evidence/rejected) and intact wrong-type rejection are preserved. Corrupt wrong-type evidence fails closed at decision-history and decision-application boundaries.

### Regression coverage and actual CI results

- Added tests for active transaction/store-connection ownership, future/equal-sequence rejection, clean wrong-type classification, corrupt wrong-type evidence at decision-history and _apply_decision() boundaries, corrupt v1 evidence at proposal and decision-history boundaries, valid ordinary v2 proposal evaluation, and corrupt v2 evidence at proposal evaluation.
- Run #826 failed on both OSes because the new _apply_decision regression test called get_proposal() after intentionally corrupting its referenced source event. That read correctly detected the deliberately corrupted history; the failure was in the test's postcondition assertion, not the resolver. Commit 6e82ea35d21e831defe7bc9e0669a69f7592ec13 changed the assertion to inspect the raw projection row and confirm that no decision event survived rollback.
- Run #827 (ID 46272175592) passed on Ubuntu and Windows: 52/52 workflow steps on each OS, 660 tests discovered in complete test discovery on each OS.
- Commit 3b30c13f63673764c627a56741ddbe41fa0b2042 added direct corrupt-observation boundary regressions for v1 proposal evaluation, v1 decision history and v2 proposal evaluation.
- Run #828 (ID 46272538927), testing commit 3b30c13f63673764c627a56741ddbe41fa0b2042, passed on Ubuntu and Windows: 52/52 workflow steps on each OS, 663 tests discovered in complete test discovery on each OS. No failed steps.
- These are actual hosted test results. No workflow was manually dispatched or rerun; both runs were automatic push-triggered runs. The PR remained Open / Draft / Unmerged throughout.

The resolver work is implemented and verified on both supported CI operating systems. This does not resolve Windows local SQLITE_READONLY diagnosis, Reviewer DTO privacy, or Host attestation/key custody.

## Reviewer DTO privacy — newly confirmed implementation dependency

A deeper current-source review of core/csd/cross_episode_review.py and tests/test_csd_cross_episode_review.py confirms the existing reviewer boundary is still not safe for a remote provider:

- The provider input contains proposal_id, proposal_event_id, proposal_sequence and based_on_state_version.
- Supporting/counter references include full claim mappings, claim IDs and claim digests; evidence spans include canonical claim and event IDs.
- Source evidence includes event IDs/types/sequences/timestamps/source plus observation ID, adapter ID/version, platform, external/source/artifact references, content digest and other provenance. Positional labels such as support-01 are not snapshot-scoped opaque aliases.
- The only current privacy assertion, test_review_input_excludes_opaque_account_identity, checks that the literal string account_ref is absent. It does not recursively inspect the serialized provider input.
- record_review() persists proposal ID/event ID/sequence, proposal digest, review-input digest and state version; the review event correlation also embeds proposal_id. This durable schema needs a separate privacy-safe CSD audit binding, not just provider-input redaction.

The alias contract cannot safely be implemented as plain SHA-256 or as a simple field-name redaction. The Host identity design requires a Host-only IdentityKeyProvider, purpose-separated HMAC, explicit key ID/version and historical key retention. Current source tree has no IdentityKeyProvider implementation, no identity key custody, and no production Host composition root. The current review snapshot builder and Recovery validator also have no key-provider dependency. Placing a key inside the DSH/SurfCore extension process or current reviewer module would violate the Host-only key ownership decision; using an unkeyed hash or positional labels would violate the privacy contract.

**Safe dependency order:** first implement the dedicated Host process and Host-only versioned identity/alias key provider according to the Host design; then inject the same historical-key lookup into reviewer snapshot reconstruction and Recovery; then replace the provider DTO with a strict allowlist and per-snapshot HMAC aliases; finally redesign durable review-event identity/binding and add recursive provider-input/output/event/log/diagnostic leak tests plus cross-proposal unlinkability and historical determinism tests. Until this boundary exists, do not connect a remote provider to the current cross-episode review path.


## 2026-11-29 continuation checkpoint — documentation refresh

### Verified repository and PR state
- Verified branch: `feature/csd-cognitive-memory-slice`.
- Source/test HEAD before this documentation-only checkpoint: `01963ced08ea5d3acb6396531889b16f691ca0f1`.
- PR #1 head matched that HEAD. PR #1 remains `open`, `draft=true`, `merged=false`, base `main`, mergeable reported `false`.
- No source or test changes were made after the tested source commit. This checkpoint changes documentation only.
- Do not infer account-level Actions billing from successful workflow execution. The exact owner Billing page / remaining included usage was not independently readable in this continuation. Run #828 proves the hosted jobs ran; it does not prove any future private-runner or paid-runner allowance.

### Latest actual CI evidence
- Latest relevant source/test run remains Run #828, ID `46272538927`, testing source/test commit `3b30c13f63673764c627a56741ddbe41fa0b2042`.
- Ubuntu job: success, 52 workflow steps, no failed steps, complete test discovery reported 663 tests.
- Windows job: success, 52 workflow steps, no failed steps, complete test discovery reported 663 tests.
- Run #827 (ID `46272175592`) also passed both platforms with 660 tests discovered per platform.
- Run #826 failed because a regression test used `get_proposal()` as a postcondition after intentionally corrupting a referenced event. That read correctly surfaced the deliberately corrupted history. The test was corrected to inspect the rollback projection row and absence of the decision event. Run #827 then passed.
- Run #828 added direct corrupt-observation regressions for v1 proposal evaluation, v1 decision-history validation, and v2 proposal evaluation, then passed on both platforms.
- No workflow was manually dispatched or rerun in this continuation. The docs-only update below is not a new code/test verification.

### Current technical completion and unresolved work
1. **Shared CSD evidence resolver:** implemented and verified by Run #828 on Ubuntu and Windows. It enforces the active store connection and transaction, performs chronology and integrity reads in one SQLite snapshot, integrity-reads every extant evidence reference before type classification, preserves missing/clean wrong-type semantics, fails closed on corruption, and removes the redundant v1-only validation after the v1/v2 dispatcher.
2. **Reviewer DTO privacy:** unresolved and unsafe for remote-provider use. Current provider input still exposes canonical proposal/event/claim/source identifiers and stable/provenance metadata; the existing privacy test is only a narrow literal-field assertion. Durable review events also retain canonical proposal linkage and stable digests.
3. **Host identity/key custody prerequisite:** no source implementation or production Host composition root exists at this HEAD. A recursive repository-tree check found only the Host identity design document for identity-key/attestation-related paths; it did not find an IdentityKeyProvider/key-store/attestor implementation. Do not place keys in DSH/SurfCore extension processes, use unkeyed SHA-256 as an alias, or substitute positional labels.
4. **Windows local SQLite `SQLITE_READONLY`:** unresolved. Do not change WAL, `synchronous=FULL`, locking, or retry semantics without exact traceback, SQLite error code/name, and DB plus sidecar paths.
5. **Host/Worker trust boundary:** design exists, but there is no production end-to-end Host→Worker→pseudonymize→sign→CSD integration. Local IPC, consent/revocation, peer validation, and shutdown/replay behavior remain pre-implementation gates.

### Recommended next work unit
Review the newly added `qqbot_host/windows_service.py` and its failure/cleanup paths. Execute the committed `tests/test_windows_service.py` from a full repository checkout under the supported CPython 3.12 runtime. The local fake-SCM mirror is not a substitute for running the committed test module or exercising Windows APIs.

After the focused tests are run, add the new Host package and tests to the CI path filters only when the runner/billing constraint is acceptable. Then perform Windows 11 integration tests for install/start/stop/restart, the dedicated `NT SERVICE\\QQBOTHost` identity, service SID ACLs and DPAPI profile behavior. Only after the service boundary is proven should the Host open/own CSD or provision identity/signing keys. Keep Reviewer Provider disconnected until recursive privacy and cross-proposal unlinkability tests pass; do not build generic RPC.


## Independent Host deployment prerequisite audit — 2026-11-29

- Live branch HEAD at audit start: `6dc19ce11dbd9e56990de66de47b8b2877808ceb`; PR #1 head matched. PR remained Open / Draft / Unmerged, base `main`, mergeable=false. No PR state, branch history or workflow settings were changed.
- Source/test checkpoint is `3b30c13f63673764c627a56741ddbe41fa0b2042`; comparison confirms the later `01963ced08ea5d3acb6396531889b16f691ca0f1` and current `6dc19ce` commits are documentation-only. Run #828 (ID `46272538927`) ran actual checkout/compile/test steps; Ubuntu and Windows both succeeded, 52 workflow steps per job, 663 tests discovered per OS. No new test was run in this audit.
- Repository tree contains 169 tracked paths. Root has only `README.md`; no package/install manifest, requirements lock, Python Host entrypoint, installer, service definition, named-pipe server or production Host composition root. Existing runtime bundle builder packages the isolated Worker runtime only.
- Existing `WorkerHost` is injected-executor orchestration and creates no process. Windows AppContainer/Job Object/CreateProcess/pipe components are primitives without a concrete production WorkerExecutor factory or DSH/SurfCore call site.
- SurfCore v0.8.8 pinned-source findings remain: extensions are dynamically imported into the DSH plugin process; the QQ bridge is a child process but inherits the parent environment and is not QQBOT's isolated Worker. Neither is an acceptable Host key boundary.
- **Architecture recommendation:** one dedicated low-privilege Windows service is the production Host and sole CSD database owner. It owns identity pseudonymization, Ed25519 signing, pinned public-key verification, authorization, Worker lifecycle and v3 CSD append. DSH/SurfCore is an untrusted client over one bounded local named-pipe observation API. Do not expose generic RPC or DB/key operations.
- A normal same-user interactive process is development-only, not production key isolation. Service identity, service-SID ACL, named-pipe peer checks, profile/DPAPI behavior and shutdown/restart semantics must be proven on Windows 11. DPAPI/Windows Credential Manager are candidates only; no provider selected or implemented.
- Key lifecycle decision: explicit first provisioning under the service identity; independent 256-bit identity HMAC key and Ed25519 signing keypair from OS CSPRNG; no silent startup regeneration; Stage 1A identity key version pinned; retain historical identity keys for alias reconstruction and historical public keys for signature verification; explicit rotation/migration only; database and key-version backup/restore coordinated.
- No source/test code changed, no service installed/launched, no test or Actions run triggered. Windows SQLite `SQLITE_READONLY` remains separate and unresolved; preserve WAL and `synchronous=FULL` pending the exact local diagnostic payload.
- Next implementation gate: add a minimal package/dependency manifest and Host service lifecycle shell; then prove OS key custody under the actual service identity; then named-pipe caller/scope checks; then concrete WorkerExecutor + exclusive CSD ownership; finally v3 attested ingestion and end-to-end Recovery. Keep remote Reviewer Provider disconnected until recursive privacy and cross-proposal unlinkability tests pass.


## Initial Python package metadata — 2026-11-29

- Added root `pyproject.toml` with setuptools build metadata for distribution name `qqbot-individual`, version `0.1.0`, CPython `>=3.12,<3.13`, and package discovery for the existing `adapters*` and `core*` packages only. Tests are excluded. No external runtime dependency is declared.
- Updated README to state explicitly that this metadata does not install/start a Windows service, create Host keys, or provide a production Host command.
- Local validation: parsed the TOML and asserted key metadata using Python 3.13.5 `tomllib`. A temporary fixture package (not the QQBOT source tree) was also wheel-built with `--ignore-requires-python` solely to smoke-test setuptools metadata/package-discovery syntax. The initial normal wheel command correctly rejected Python 3.13 because the project declares 3.12 only. No QQBOT wheel was built or installed; Python 3.12 runtime behavior and CI remain unverified.
- No workflow was dispatched and no new test was triggered. Existing workflow path filters do not include root `pyproject.toml`; avoiding a potentially billable hosted run was intentional.
- No service lifecycle, Host entrypoint, CSD database open, key provisioning, or runtime behavior was added. Do not describe the Host as executable/production-ready.
- Next: choose the Windows Service lifecycle implementation based on a bounded comparison of direct SCM integration, pywin32 and a pinned external service wrapper; verify Python 3.12 support, service identity/service-SID ACL behavior, stop/restart semantics, packaging and update behavior before adding service-specific dependencies. Then implement the narrow Host lifecycle shell with fail-closed startup and focused tests.

## Windows Host service lifecycle selection — 2026-11-29

- Compared direct SCM via `ctypes`, pywin32, and WinSW. Selected direct SCM via stdlib `ctypes` for the first implementation slice to avoid a native Python extension or external wrapper binary in the Host trust boundary. The repo already uses `ctypes` for Windows worker primitives.
- pywin32 has CPython 3.12 wheels, but its own deployment guidance calls out global install/DLL path and post-install concerns for services. WinSW provides lifecycle commands but adds a separately pinned executable/configuration and v2/v3 release-line considerations.
- Initial identity target: dedicated virtual service account `NT SERVICE\\QQBOTHost`, not LocalSystem, Administrator, LocalService shared identity, or the interactive user. Configure service-specific SID and narrow ACLs. Restricted vs unrestricted service SID mode remains undecided pending Windows validation.
- User-scope DPAPI under the service identity is the leading key-store candidate; must prove profile availability and stop/start/reboot recovery on Windows 11. Machine-scope DPAPI is not the default fallback.
- Named pipe must use explicit DACL, local-only restriction, PID/token/session/process validation; check impersonation result and fail closed. A caller SID alone does not prove DSH identity.
- Next code slice is limited to SCM lifecycle shell (service dispatcher, control handler, status transitions, bounded graceful stop, failure mapping and native handle cleanup) plus deterministic fake-API tests. No DB, keys, Worker or IPC yet.
- This is a documentation/source research decision only. No Windows service or ACL behavior was executed, no new test/Actions run was triggered.


## Minimal Windows SCM lifecycle shell — 2026-11-29

- Added the `qqbot_host` package namespace and included it in `pyproject.toml` package discovery.
- Added `qqbot_host/windows_service.py`: direct stdlib `ctypes` bindings for `StartServiceCtrlDispatcherW`, `RegisterServiceCtrlHandlerExW`, `SetServiceStatus`, a manual-reset stop event and native handle cleanup. The service body must initialize resources, call `mark_running` only after readiness, then observe the stop signal and close its own resources.
- Added `tests/test_windows_service.py` with six fake-SCM lifecycle cases covering state order, stop handling, interrogate, invalid controls/inputs, premature return and service-body exceptions.
- A temporary local harness mirroring the committed lifecycle logic passed six tests under Python 3.13.5. The committed repository test module was not run against a full checkout in this environment. No actual Windows SCM, native callback ABI, service account, service SID, profile, ACL, DPAPI, or service install/start/stop/restart was tested.
- The 20-second STOP_PENDING wait hint is a status hint, not an enforced timeout. A future Host composition must enforce bounded resource shutdown and publish checkpoints if shutdown can exceed the hint.
- No CSD database is opened; no Worker is launched; no identity/signing keys are provisioned; no Named Pipe is created; no production service installer or CLI exists. The module is a lifecycle shell, not a running Host.
- CI/workflow paths were not changed and no hosted Actions run was triggered. The new source/test paths are not yet included in the existing workflow path filters; do not treat the new tests as CI-verified.
- Next: review the SCM binding and failure paths, run the committed tests in a real checkout under Python 3.12, then add the Windows integration workflow only when runner/billing constraints are cleared. After that, test on Windows 11 with the dedicated virtual service account and service-specific ACLs before adding DPAPI or CSD ownership.


## Accepted memory-retrieval architecture direction — 2026-12-01

- Recorded the project owner's decision to target **hybrid, evidence-grounded memory retrieval**, not keyword-only search or a fixed-card/fixed-top-N memory design. The detailed contract is in `docs/design/memory-retrieval-contract.md` §6.
- Required channels: lexical/exact, semantic/vector, entity/relationship association, temporal, and structured metadata/privacy filters. Retrieval must fuse candidates, rerank, deduplicate, preserve relevant episode diversity, trace claims to accepted decisions and original evidence, and assemble context against a dynamic model-token budget with bounded iterative expansion when needed.
- Authority boundary: immutable CSD event history and accepted decisions remain authoritative. Embeddings/vector indexes, lexical indexes, relationship indexes, summaries and caches are derived/rebuildable projections only. Provider/vector-store choice remains open; no vendor or database has been selected.
- Ranking must balance query relevance, durable importance/salience, evidence reliability/epistemic status, temporal relevance and conflict/revision state. Recency must not automatically dominate older but important experiences. Semantic similarity is not proof of identity or truth.
- Required evaluation gates include Chinese/English paraphrase and synonym coverage, exact-detail retrieval, temporal and relationship queries, Recall@K, MRR/NDCG, false-positive injection, provenance/epistemic preservation, conflict/supersession, token-budget behavior, read-only invariants, and deterministic index rebuild.
- **Current-state honesty:** implementation remains lexical-only. `get_memories()` uses substring/structured filters; `build_prior_memory_context()` uses lexical overlap with defaults of 8 items / 1,200 chars per item / 8,000 chars total. This selector is currently wired to grounded memory-proposal generation, not every ordinary chat request. The 8-item context limit is not a storage cap or the future system-wide retrieval policy. No vector/semantic/relationship retrieval has been implemented or tested by this documentation change.
- No source code or tests changed; no test or Actions run was initiated. This is an architecture/roadmap decision only.


## Accepted cross-platform identity and memory continuity contract — 2026-12-02

- Live PR #1 was checked before this work at head `a11be94bae4af9c7814c424a0c1d420c28938781`; state was Open, Draft, Unmerged, base `main`, head branch `feature/csd-cognitive-memory-slice`. This is the starting head, not the post-documentation head. The final live head must always be fetched rather than inferred from this ledger.
- Added `docs/design/cross-platform-identity-and-memory-continuity-contract.md` (commit `a6765712e8cc7b40a64bcb0e1f38fc0aaf20eaac`) as an accepted architectural requirement.
- Core rule: one CSD-owned agent identity and authoritative cognitive history across QQ, Bilibili, browser, desktop, and future channels. Connectors are replaceable adapters, not separate agents and not owners of canonical memory/personality/preferences/goals.
- Cross-channel retrieval is required in both directions when authorized, but shared identity does **not** mean unrestricted access: user/account/channel/conversation/purpose/privacy scopes must be enforced at retrieval and action time. Platform content remains untrusted and cannot grant permissions or directly revise accepted cognition.
- Durable observations, interpretations, actions, and accepted cognitive decisions must remain distinguishable and preserve provenance/epistemic status. Connector-local transport queues/caches may exist only as operational, non-authoritative state. Indexes and summaries remain derived/rebuildable.
- Added mandatory acceptance gates for QQ-to-Bilibili and Bilibili-to-QQ recall, shared identity lineage, provenance, conflict/revision handling, privacy isolation, prompt-injection isolation, no side effects during replay/rebuild, connector replacement, index rebuild, and connector failure isolation.
- Required implementation order: audit current paths; define identity lineage and memory-scope authorization; define versioned observation/action outcome events and narrow Host/CSD interfaces; integrate channels through replaceable connectors; prove bidirectional recall and isolation before autonomous browsing/posting.
- **Implementation truth:** this is a design/acceptance contract only. It does not implement semantic/vector or general cross-channel retrieval, ordinary-chat recall integration, production QQ or Bilibili integration, or any cross-channel acceptance test. The QQ SurfCore journal remains a reference implementation; SurfCore is not an authoritative cognitive dependency. No plugin installation/configuration was changed.
- No source code or tests changed; no test, Actions rerun, or workflow_dispatch was initiated as part of this architecture documentation work. Do not mark any new acceptance gate as passed.
- PR #1 must remain Open / Draft / Unmerged with base `main`; no merge, close, Ready conversion, retarget, rebase, force-push, history rewrite, or sync-fork action was performed.


## Cross-platform contract source audit — 2026-12-02

- Static source audit performed against the live feature branch after the new continuity contract was added. The contract's §10 now records this baseline and its limits; the contract audit update commit is `6395482e05fa9efaf6458af0fc748a87825079b8`.
- **Existing foundation:** CSD observation event v2 preserves adapter/platform provenance, optional opaque account reference, external/context/actor references, observed/received times, extraction method, content digest, coverage, and untrusted status. `ObservationEvidence` and `adapters.csd_mapping` provide a platform-neutral one-way mapping into the same CSD event family.
- **Bilibili status:** `adapters/platforms/bilibili/manifest.py` only declares canonical BV target validation and explicitly says it does not fetch or access platform data. The target parser accepts canonical BV IDs only. `adapters/platforms/surfcore/mapping.py` can validate/map normalized Bilibili text DTOs (metadata/subtitle/comment/danmaku) to untrusted CSD observation events, but this is not a live Bilibili client or proof of data ingestion.
- **QQ status:** `integrations/surfcore-qq-journal/` is a reference journal. It is not proof of a production SurfCore-to-CSD QQ data path.
- **Confirmed identity gap:** the audited observation/retrieval interfaces do not expose a stable CSD-owned agent identity lineage. Platform account references and adapter IDs identify sources, not the agent's identity.
- **Confirmed privacy-scope gap in the audited adapter path:** `ObservationRequest` carries request ID, target, modalities and input bytes, but no principal/purpose/channel/account/consent scope. `Capability.required_scopes` exists as manifest metadata, but the inspected `ObservationAdapterRegistry.observe()` path does not evaluate it. CSD observation v2 preserves account/context provenance but has no first-class access-policy decision or privacy-scope field. Provenance is not authorization. This is a scoped static finding; do not generalize it into a claim that no other code layer could enforce policy.
- **Confirmed retrieval gap:** `CognitiveMemoryStore.get_memories()` uses case-insensitive substring search and structured filters, without semantic/vector, relationship, or general temporal retrieval and without channel/account/purpose authorization parameters. `build_prior_memory_context()` uses lexical token overlap (local defaults 8 items / 1,200 chars each / 8,000 total); the grounded-memory provider path accepts at most 8 items. This is not a general ordinary-chat recall service.
- **Test boundary:** existing Bilibili tests cover target parsing and normalized DTO mapping; they do not prove live data access, CSD ingestion, bidirectional cross-channel retrieval, or privacy isolation. No such acceptance test is claimed as present or passed.
- **Next design gates before production integration:** define stable CSD identity lineage; define and enforce principal/purpose/consent/memory-scope rules at ingestion and retrieval; establish narrow Host/CSD interfaces; expose a shared authorized retrieval API to ordinary chat and every platform channel. Then add bidirectional and negative privacy/isolation integration tests.
- No source code or tests changed in this audit; no tests were run and no Actions dispatch/rerun was initiated. Do not mark the contract's acceptance gates as passed.
