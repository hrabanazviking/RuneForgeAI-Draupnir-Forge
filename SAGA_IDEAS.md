# Sága Research Ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals for this repository alone. These are research suggestions, not implemented changes or executed tests. A short or empty list reflects the evidence available in that day's review.

## 2026-12-16

Source revision: Head `fe6f3f40`; scope: README concept only.

1. The cycle: publish a machine-readable stage and dependency contract; check a cyclic example is rejected by the draft validator.
2. The cycle: specify expected result and failure mode per stage; compare one pass and one intentional stop in an example trace.

## 2026-12-17

Source revision: Not recorded in the original report.

1. README.md The cycle: Specify the minimal input/output handoff for Planner, Forge Worker and Verifier; validate a miniature project packet through each stage.
2. README.md Inside the Forge: Differentiate Auditor, Tester and Verifier acceptance responsibilities in a table; verify one failing result has exactly one accountable closer.
3. README.md Heimdallr: Define what counts as an unresolved checkpoint versus a rejected plan in the concept; walk an interrupted simulated cycle to ensure unambiguous resumption.

## 2026-12-18

Source revision: Not recorded in the original report.

1. README.md Black-Box by Default: Give black-box and glass-box outputs a paired toy example whose results agree; verify switching view does not change the approval record.
2. README.md The cycle: Define how a rejected job becomes a revised work item without erasing the previous outcome; trace a two-pass example through the docs.
3. .gitignore: Create a small path fixture distinguishing shareable forge templates from representative local runtime products; check template paths stay visible to Git.

## 2026-12-19

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. Context Compiler: specify an input/output example plus omissions, then walk through a case where one optional source is unavailable.
2. Roadmap Compiler: document a cycle-report example with a minimal conflicting dependency set; check the proposed planner contract against the example.
3. Verification Before Completion: add an evidence state for an interrupted check, with an example status page.
4. Self-Repair: clarify who chooses to stop a retry and demonstrate the operator handoff with an inert scenario.
5. Thin Vertical Slices: add a scope-size rubric with one oversized and one viable task to calibrate issue triage.

## 2026-12-20

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. README.md, The cycle: provide a toy branch with two alternative artifacts and record the rejected branch as a decision rather than deleting it; validate that the final history shows both the rationale and the surviving artifact.
2. README.md, Skald: distinguish narrative summaries from artifact evidence in an example status update; check that a reader can recover the verification result without relying on the summary's wording.
3. README.md, Inside the Forge: include an example where an apparently reusable prior artifact has a changed dependency and needs a fresh check; verify a reviewer can identify the invalidation trigger.

## 2026-12-21

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. In README.md’s recursive workflow, introduce an interface-change receipt that lists dependent slices and the new contract revision before permitting downstream work; dry-run a miniature two-consumer change.
2. In README.md’s glass-box-on-demand description, design an evidence view that fetches only the selected decision and its parents; validate the mock view on a three-level task tree.
3. In README.md’s human-defined invariants, require a contradictory scope example and show how the planner returns a question instead of silently selecting one invariant; review against an invented spec.

## 2026-12-22

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. In README.md's Discovery and Document phases, distinguish a durable negative discovery from an unsearched area, so repeated discovery does not spend time rechecking a known absence; verify a fictional repository with one absent adapter and one uninspected adapter.
2. For README.md's Black-box mode progress display, define a progress denominator that can explicitly expand when discovery adds work rather than misreporting completed work as lost; test a toy graph expanding from three to four nodes.
3. In README.md's Scribe role, propose a schema-level artifact classification for evidence produced by a test versus evidence obtained by reading documentation; check a miniature report containing both.
4. For the Repeat phase in README.md, define an explicit completed-but-deferred follow-up state independent of current success; model an accepted patch with a genuinely optional cleanup.

## 2026-12-23

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. Add an architecture-phase example where an external interface revision invalidates only one dependent work unit, demonstrating a selective re-grounding plan instead of rebuilding independent units.
2. In README.md's review and verification cycle, distinguish a passing regression fixture from reviewed acceptance criteria at the release boundary; use a toy change with passing tests but an unfulfilled criterion.
3. Add a constraints-stage schema example with explicit unit and measurement method for a nonfunctional goal, so the Build phase cannot interpret a throughput claim as latency; compare two mock result reports.
4. For the document-guided workflow in README.md, include a durable record of superseded work-unit identifiers when a plan is split or merged; verify a synthetic audit trail can resolve both historical and current identifiers.

## 2026-12-24

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. In cmd_status distinguish an unreadable roadmap from an actually empty task graph, retaining a useful progress view but showing degraded evidence status; use absent, corrupt and valid empty JSON fixtures.
2. In _extract_tasks return a structured invalid-shape diagnostic when a recognized collection field is present but not a list, instead of silently falling through to a different legacy field; test two competing field shapes.
3. In _task_id_of preserve the difference between an explicit numeric zero legacy identifier and a missing identifier if zero is supported, or reject it clearly if not; compare zero, null and ordinary mock IDs.
4. In _depends_of validate dependency container types and elements rather than treating arbitrary iterables as dependency names, ensuring correct rendering for a malformed object; compare list, string legacy representation and mapping.
5. In cmd_events replace unbounded accumulation with a bounded tail deque for positive limits, preserving filter semantics and reducing memory for long event logs; compare output against a reference list over an artificial large event stream.
6. In cmd_events track rows with unorderable event timestamps and sequence numbers separately from corrupt JSON, distinguishing partially comparable evidence from missing logs; test filtered records with known, absent and malformed time evidence.
7. In cmd_init atomically publish the initial project state rather than writing directly to the final path, preserving clear recovery behavior after partial initialization; fault-inject an interrupted temporary write in a disposable tree.
8. In _cmd_roadmap_validate cover graph construction failures within the controlled validation diagnostic contract, ensuring malformed roadmap files do not fall into a generic main error; exercise a corrupt temporary graph and an invalid edge list.

## 2026-12-25

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. In cmd_init distinguish successfully created initial state from a pre-existing project in the output, so idempotent initialization is not mistaken for a reset; test repeated initialization on a temporary tree.
2. In _configure_logging use mutually exclusive parser arguments for quiet and verbose, or document explicit precedence independent of the fallback logger, avoiding divergent behavior depending on optional imports; check conflicting flags.
3. In cmd_events validate a negative limit at parse time rather than interpreting it as an empty tail, so operator mistakes have a consistent usage result; compare negative, zero and positive values.
4. In _parse_iso_ts provide a nonlocale-dependent display normalization for UTC timestamps while retaining the raw stored value for inspection; compare timestamps that represent the same instant with different offsets.
5. In cmd_metrics separate ledger-read mode from run-budget construction through an explicit read-only interface, so viewing metrics never depends on artificial enormous capacity settings; verify a synthetic budget record before and after rendering.
6. In build_parser derive subcommand help labels from handler capability metadata rather than permanently assigning the same historical slice label to every command; snapshot help for a read-only implemented command and a stub.
7. In main normalize expected operational exception handling to a documented exit-code family shared by handlers, preserving distinct argument and runtime outcomes; inject a benign unavailable-artifact error and compare it with parse rejection.

## 2026-12-26

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. In Checkpointer._normalize distinguish missing executor status from confirmed zero exit status, ensuring malformed adapters never grant false completion; test mock results with complete and omitted status fields.
2. In Checkpointer.checkpoint treat a failed status query separately from an empty clean-tree result, improving honest outcome reporting; test a fake command runner returning a nonzero status query.
3. In Checkpointer.checkpoint verify the final revision read before claiming a new checkpoint and return a typed unavailable readback when needed; use a fake runner whose commit succeeds but revision query fails.
4. In Checkpointer.resume separate consuming a marker from acknowledging the restored state, allowing recovery if a caller fails before applying the snapshot; verify a simulated interruption between reading and acknowledgment, with no real repository reset.
5. In DecisionLedger.record propagate a typed failed-persistence result rather than logging completion after an unsuccessful append, preventing the caller from trusting an unrecorded decision; test an injected ordinary write failure.
6. In DecisionLedger.record compare the full normalized decision evidence and reason when identifying retries, distinguishing a repeated heading with changed supporting data from a duplicate; test two mock entries with identical labels but different reasoning.
7. In _parse_entries preserve multiline field boundaries in a structured representation instead of folding all continuation lines into spaces, enabling exact inspection of explanations; check round-tripping a synthetic multi-paragraph decision.
8. In DecisionLedger.entries distinguish a missing ledger from an unreadable present ledger, allowing contradiction review to report its incomplete basis rather than returning an apparently clean history; check a fake missing and unreadable file.

## 2026-12-27

Source revision: Default branch `main` at [`fe6f3f4030ff`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/fe6f3f4030ffcdd931e2bb27592403d050eacbcc); active.

1. In roadmap.py TaskGraph._load handle valid non-object, non-list JSON roots as a typed malformed-roadmap result instead of calling get on an arbitrary scalar; check a temporary scalar JSON fixture.
2. In TaskGraph._load expose a per-entry rejection tally and source revision so the CLI can distinguish a completely loaded graph from one with skipped malformed or duplicate tasks; check valid and partly invalid synthetic lists.
3. In TaskGraph._save use a unique temporary sibling rather than a shared fixed filename, reducing collision risk during two ordinary writes; check fake independent writers without touching real repositories.
4. In TaskGraph.critical_path add iterative topological calculation for acyclic graphs and a separate explicit cycle diagnostic, making long valid chains independent of recursion limitations; check a generated 1500-task synthetic chain.
5. In TaskGraph.dependents build or maintain a reverse dependency index under the same mutation lifecycle, reducing full scans on repeated graph queries; compare with naive scans on a generated fixture.
6. In metrics.py Metrics.compute calculate total_interventions from the already-read event snapshot rather than querying the ledger again, ensuring the numerator and denominator share one view; test a fake ledger changing between calls.
7. In Metrics._events return an unavailable-read indicator rather than treating a failed ledger query as a measured empty history, so a dashboard can distinguish unknown from zero; check empty and failing mock ledger cases.
8. In Metrics._task_lifecycles track task attempt or generation identity instead of combining first start with latest completion across retries, preserving attempt-level intervention attribution; check two attempts of a synthetic task.
9. In Metrics.compute distinguish an incomplete timestamp span from an actually short observed interval when publishing an hourly rate, avoiding a raw count labeled as a rate; check one, two equal, and two separated timestamps.
10. In metrics.py _task_key namespace fallback sequence identifiers separately from actual supplied IDs, preventing arbitrary actual task identifiers from merging with unassigned events; check a harmless mock record whose literal ID matches a fallback pattern.

## 2026-12-28

Default branch `main` at [`bd3c6d944280`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/bd3c6d944280148925521cff7425196cfd19193f); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned source/document review; static, proposal only; cumulative SAGA_IDEAS.md checked.

1. In src/draupnir_forge/budget.py _read_ledger distinguish a genuinely absent ledger from an unreadable/corrupt existing ledger; fail budget admission closed or require explicit reconciled recovery rather than treating existing uncertain charges as zero; test temporary malformed and missing fixtures.
2. In _read_ledger validate persisted counters and cost as finite nonnegative values, refusing negative usage and NaN rather than granting extra capacity; test synthetic malformed JSON values and ordinary ledger.
3. In Budget.__init__ validate finite max_cost_usd and explicit integer token caps (reject bool/fractional types), so NaN cannot disable the comparison gate; test malformed constructor values and valid zero budget.
4. In load_model_prices reject nonfinite or negative per-token price records and label fallback source, avoiding invalid price arithmetic that underestimates consumption; test mixed valid and invalid local YAML and complete fallback.
5. In Budget.charge enforce nonnegative integer token counts and finite computed cost before comparing budgets; test float, bool and valid counts using a fake price record.
6. In Budget.charge stage prospective state and update in-memory counters only after _write_ledger_atomic succeeds, or mark uncertain state explicitly on write failure; inject a write exception and compare in-memory and persisted state.
7. In Budget.record_task_complete and check_warning similarly avoid reporting an unpersisted mutation as complete, so retries after failure retain accurate count and warning state; inject failure for each path.
8. In Budget.is_near_exhausted validate threshold finite and within [0,1] rather than silently allowing meaningless conditions; check negative, >1, nan and endpoints.
9. In Budget.price_for return a defensive immutable snapshot rather than mutable internal pricing dictionary, preventing a caller accidentally changing future charge rates; mutate a returned synthetic price and check next calculation.
10. In _write_ledger_atomic distinguish atomic replacement from power-loss durable persistence by adding or explicitly documenting file/parent sync policy; test safe temp cleanup on injected pre-replace failure without live billing.

Limitations: No execution; no claims of demonstrated failures; fewer than 10 when not justified.

## 2026-12-29

Default branch `main` at [`553d35003a62`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/553d35003a62884269b12e74057ea834d013d859); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: src/draupnir_forge/checkpoints.py; cumulative SAGA_IDEAS.md checked.

1. In src/draupnir_forge/checkpoints.py Checkpointer._normalize reject missing or malformed exit status rather than coercing it to success, preserving honest command outcomes; check mock absent, invalid and success codes.
2. In Checkpointer._is_git_repo distinguish unexpected probe failures from verified non-repository state, so a tooling outage is not reported as a quiet skip; test fake timeout and ordinary outside-repo response.
3. In Checkpointer.checkpoint validate the status command return code before treating blank stdout as clean, avoiding an unexplained skipped checkpoint; check mocked unsuccessful command with empty output.
4. In Checkpointer.checkpoint require selected task-owned path list or explicit reviewed full-tree mode instead of unconditional all-file staging, preserving unrelated operator work; use a disposable fixture with two independent edits.
5. In Checkpointer.checkpoint check resolved HEAD command status and validate the returned commit identity before reporting completion; check fake commit then failed readback.
6. In Checkpointer.rollback reject noninteger and Boolean counts before invoking the command and expose a preview of target identity; test invalid count and a mock approved rollback without touching a real repository.
7. In Checkpointer.pause use unique private temporary file ownership and serialization for two overlapping pauses, preventing shared temporary path conflicts; check injected concurrent fake writes.
8. In Checkpointer.resume validate pause marker JSON as a mapping with required fields before unlinking, keeping malformed recovery evidence available; test a list root and a valid marker.
9. In Checkpointer.pause and resume define a single active pause generation and conflict behavior for stale resume attempts, preventing an operator's newer pause from being removed by an old request; test a mocked sequence.
10. In Checkpointer.resume split record loading from confirmed removal so caller can restore or validate the memory snapshot before discarding recovery marker; test a failed restoration and successful acknowledgement.

Limitations: Static proposal-only inspection; no code executed, fewer than ten where warranted.


## 2026-12-30

Default branch `main` at [`2a674d096476`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/2a674d09647615822ea3122efacaf96d7c703b19); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static sample: src/draupnir_forge/drift.py, src/draupnir_forge/reground.py; cumulative SAGA_IDEAS.md reviewed; no execution.

1. **src/draupnir_forge/drift.py _load_architecture** — Distinguish absent, malformed and inaccessible baseline in structured scan result.
   - Payoff: Prevent skipped comparison from appearing drift-free.
   - Check: Test missing and malformed JSON.
2. **src/draupnir_forge/drift.py baseline_age_days** — Inject clock and classify future baseline timestamp separately.
   - Payoff: Avoid silently fresh result after clock skew.
   - Check: Check synthetic future timestamp and ordinary recent baseline.
3. **src/draupnir_forge/drift.py is_baseline_stale** — Validate max_days as finite nonnegative value and report invalid configuration.
   - Payoff: Prevent meaningless threshold decisions.
   - Check: Test NaN, negative and ordinary thresholds.
4. **src/draupnir_forge/drift.py _live_top_dirs** — Track incomplete directory enumeration and suppress missing-domain verdict when scan partial.
   - Payoff: Avoid false drift due to unavailable directory.
   - Check: Mock permission-denied subtree.
5. **src/draupnir_forge/drift.py scan_public_api** — Respect explicit literal __all__ as additional interface signal while marking dynamic declarations uncertain.
   - Payoff: Reduce name-only false positives.
   - Check: Compare module with explicit export list and no list.
6. **src/draupnir_forge/drift.py scan_public_api** — Preserve parse failure per module instead of treating omitted module as deleted interface.
   - Payoff: Avoid false removal during edit.
   - Check: Fixture temporarily syntactically invalid module.
7. **src/draupnir_forge/drift.py _domain_of_file** — Compare path components rather than raw prefix for domain assignment.
   - Payoff: Avoid assigning sibling directory by shared prefix.
   - Check: Fixture src/foo versus src/foobar.
8. **src/draupnir_forge/reground.py _referenced_files** — Normalize relative path separators while preserving original reference in report.
   - Payoff: Make reference checks portable.
   - Check: Test forward and backward separator variants.
9. **src/draupnir_forge/reground.py _validate_task** — Use distinguishable missing and inaccessible states with explicit reason.
   - Payoff: Avoid stale task verdict on transient filesystem errors.
   - Check: Mock absent and unreadable target.
10. **src/draupnir_forge/reground.py reground** — Report each phase as succeeded, unavailable or failed instead of inference from empty results.
   - Payoff: Keep dry-run plan honest.
   - Check: Inject failed chart scan and verify no edits or misleading no-drift outcome.

Coverage note: Ten proposals from sampled source, not exhaustive; no runtime proof.



## 2026-12-31

Default branch `main` at [`0eb2589d3341`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/0eb2589d3341e599324752de8bd27934d2bf4111); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/draupnir_forge/events.py ForgeEvent.from_dict** — Validate positive monotonic sequence and causal reference relationship as separate constraints from primitive type.
   - Payoff: Improves ledger integrity reporting.
   - Check: Fixture zero, negative and valid preceding parent.
2. **src/draupnir_forge/events.py EventLog._scan** — Track duplicate sequence identities in the integrity summary without renumbering historical entries.
   - Payoff: Distinguishes corrupt rows from inconsistent event history.
   - Check: Use disposable JSONL with duplicate IDs and valid increasing IDs.
3. **src/draupnir_forge/events.py EventLog._check_payload_serializable** — Reject nonfinite JSON number values when strict interoperable event records are required.
   - Payoff: Prevents non-standard payloads across readers.
   - Check: Use NaN and a finite neutral value in synthetic events.
4. **src/draupnir_forge/memory.py ProjectMemory.ensure_skeleton** — Use exclusive create for initial skeleton documents to preserve never-overwrite promise across concurrent initialization.
   - Payoff: Prevents competing starts from replacing initial content.
   - Check: Mock two creators with different synthetic content.
5. **src/draupnir_forge/memory.py ProjectMemory.snapshot** — Expose a bounded artifact summary with per-zone total bytes and omitted count when context budget is exceeded.
   - Payoff: Prevents arbitrary evidence accumulation exhausting context.
   - Check: Fixture many small evidence files and a fixed byte budget.
6. **src/draupnir_forge/memory.py ProjectMemory._load_skeleton_data** — Validate nonempty canonical list, unique names and expected project-state document before accepting the external skeleton.
   - Payoff: Makes fallback decision explicit for incomplete configuration.
   - Check: Use duplicate, empty and complete synthetic declarations.

Coverage note: 6 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`d44cfa619d6c`](https://github.com/hrabanazviking/RuneForgeAI-Draupnir-Forge/tree/d44cfa619d6c5e37f1c87e48d9e5fbab69c6167b); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/draupnir_forge/checkpoints.py pause** — Coherent capture revision: Record repository HEAD and memory snapshot cut; flag changed cut before accepting marker.
   - Payoff: Snapshot describes one reproducible state.
   - Check: Mock memory revision changing mid-capture..
2. **src/draupnir_forge/checkpoints.py _run** — Timeout parity: Map subprocess timeout and injected tool timeout to same explicit outcome.
   - Payoff: Callers handle backend errors consistently.
   - Check: Mock both backend delays..
3. **src/draupnir_forge/checkpoints.py pause** — Durable publication receipt: Flush and fsync marker data with an explicit directory durability status before reporting success.
   - Payoff: Atomic visibility does not masquerade as durable recovery.
   - Check: Mock file flush error..
4. **src/draupnir_forge/events.py ForgeEvent.to_dict** — Detached payload: Freeze or copy nested payload for returned event and serialized record.
   - Payoff: A caller can't mutate observed historical event in memory.
   - Check: Mutate original mapping after mock emit..
5. **src/draupnir_forge/events.py EventLog.emit** — Uncertain append status: On failed flush identify append outcome as uncertain and require re-read before assigning another sequence.
   - Payoff: Preserve ledger consistency under IO errors.
   - Check: Fake fsync failure after write..
6. **src/draupnir_forge/events.py EventLog.query** — Bounded recent lookup: Use a bounded deque for positive limit to avoid accumulating entire matches.
   - Payoff: Recent history remains lightweight.
   - Check: Fixture many records, limit=3..
7. **src/draupnir_forge/events.py verify_integrity** — Compact missing ranges: Return missing sequence intervals and count under explicit cap.
   - Payoff: Large artificial gap doesn't require enormous list.
   - Check: Synthetic widely separated valid IDs..
8. **src/draupnir_forge/events.py EventLog.query** — Per-call corrupt counts: Expose query-local diagnostic separately from lifetime scan count.
   - Payoff: Repeated read doesn't overstate unique corrupt rows.
   - Check: Query identical corrupt fixture twice..
9. **src/draupnir_forge/events.py ForgeEvent.from_dict** — Timestamp parsing: Validate ISO UTC timestamp separately from string shape.
   - Payoff: Temporal queries can rely on parsed time.
   - Check: Mock malformed and offset-aware timestamps..
10. **src/draupnir_forge/events.py EventLog.__init__** — Payload budget validation: Require positive integer payload cap with explicit configuration diagnostic.
   - Payoff: Known semantics for disabled/invalid caps.
   - Check: Mock negative, bool and positive sizes..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.
