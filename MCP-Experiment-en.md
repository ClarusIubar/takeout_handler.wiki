# MCP Experiment Research Log (mcp-experiment-without-RAG)

[한국어](MCP-Experiment) | English

**Target branch**: `mcp-experiment-without-RAG`. `main` is tagged and released as
[`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0) and
frozen. Nothing in this document is reflected on `main`.

Format: **Hypothesis -> Method -> Result -> Conclusion** per entry. Entries where the
conclusion rejects the hypothesis are kept as-is.

## Objective

Verify whether Takeout session data rendered into `result_dir` (or a vault) reaches
usable query quality when exposed through an MCP tool-calling interface.

## 0. Interface implementation

**Method**: added `list_sessions`/`search_sessions`/`get_session`/`sync_takeout` to
`mcp_server/`. The existing parser/renderer (`vendors/`, `common/`) is unchanged.
`common/session_reader.py` reverse-parses the rendered markdown. `sync_takeout` is
the only tool with a side effect (regenerates `result_dir`; never touches the vault).

**Result**: passed unit tests and static verification.

**Conclusion**: spec conformance confirmed. Tool-selection accuracy (whether an LLM
can pick the right tool/arguments from the schema/description alone) requires
separate verification — not confirmable by code review.

## 1. Evaluation methodology selection

**Hypothesis**: verifying tool-usage correctness with a low-reasoning local model has
higher defect-detection power than verifying with a frontier model.

**Rationale**: a strong model can compensate for an ambiguous tool description or
schema through raw inference power alone — in that case, interface defects don't
surface in the results.

**Method**: built an eval harness (`eval/`) constructing a tool-calling loop against a
model served locally via LM Studio. The specific model is settled in sections 2 and 4
below.

## 2. First run — gpt-oss-20b, 9 tasks

**Result**: 3 real bugs found.
1. `search_sessions`'s description lacked relevance-judgment guidance for search
   results
2. `vendor` was never actually applied to the query
3. `mcp_server/index.py`'s vendor comparison was case-sensitive (mismatched case
   returned empty results)

**Anomaly**: during long repeated runs (roughly 30 minutes to 100 minutes), LM
Studio's logs repeatedly showed "Channel Error"/"Engine protocol predict request
failed".

**Hypothesis A (rejected)**: infrastructure instability.
**Check**: adopted as a provisional conclusion without reproducible evidence —
rejected as unsupported.

**Re-investigation**: cross-referenced LM Studio's public issue tracker (#944, #570).

**Conclusion**: the cause was not infrastructure but **LM Studio's own internal
~300s timeout on non-streaming requests**.

**Action**: switched to SSE streaming. No recurrence.

**Note**: do not conclude "infrastructure problem" without reproducible evidence (a
known issue, a log).

## 3. Model-swap attempt — gpt-oss-20b -> meta/muse-glimmer (abandoned)

**Hypothesis**: `gpt-oss-20b` (roughly a year old at time of use) has an outdated
tool-calling implementation that could add noise to the eval signal.

**Pre-check**: LM Studio's native API listed no `tool_use` in `capabilities` for
`meta/muse-glimmer` -> ran a single live request -> got HTTP 200 with
`finish_reason: "tool_calls"` -> judged as functional.

**Observed in actual use**: repeated server errors — "The model produced output that
does not match the expected peg-native format".

**Method**: repeated the identical request 10 times (controlled experiment).

**Result**: 7/10 (70%) failed. Independent of session load — reproduced even on a
single fresh request.

**Incidental finding**: the client code (`eval/lm_studio_client.py`) was silently
swallowing that SSE error chunk and returning an empty string as if it were a normal
response. Cause: chunks without a `choices` key (usage-only frames) and `event:
error` chunks were handled identically. Fix: added `LMStudioStreamError`, checking for
an error chunk before the choices-empty check.

**Conclusion**: `meta/muse-glimmer` is unsuitable as an eval target. Abandoned.

**Final selection**: `gemma-4-12b-it` — explicit `capabilities: ["tool_use"]`, loaded
at its `max_context_length` (ample headroom).

**Note**: a single successful request is not evidence of reliability. Repeated trials
are required.

## 4. Aligning with benchmark methodology — 9 -> 14 tasks

**Hypothesis**: 9 tasks provide insufficient verification coverage.

**Method**: researched primary-source tool-calling benchmark methodology (BFCL,
tau-bench, API-Bank, Anthropic's mcp-builder guide) and applied it.

| Element | Source | Application |
|---|---|---|
| Category taxonomy | BFCL | `EvalTask.category` (simple/multiple/parallel/irrelevance/relevance/missing_params, etc.) |
| Outcome-primary vs. path-strict grading | Anthropic mcp-builder | Safety-irrelevant tasks grade outcome only; only tasks where the call itself is the verification target (e.g. `sync_takeout`) grade the path strictly |
| State-based grading | tau-bench | After `sync_takeout` runs, `result_dir`'s filesystem state is checked directly |
| pass^k | tau-bench | Non-deterministic/side-effecting tasks run k times independently (default 3); all k must pass |
| Retrieve+Call / Plan+Retrieve+Call | API-Bank | `ambiguous_disambiguation`, `tiered_search_then_full_read` |

**Result**: 14 tasks (4 new: Parallel/Missing-Params/Hallucination/Retrieve+Call), 6
categories.

## 5. Grading-code defects (found during live runs)

| Defect | Cause | Action |
|---|---|---|
| `vendor` arriving as `["Gemini"]` (array) caused `.lower()` to raise `AttributeError` | Grading code assumed a string | `_lower_or_empty()` — non-string values are graded as unmet, no exception |
| `session_id` grounding match failures | Model rendered a typographic dash (e.g. non-breaking hyphen) instead of a plain ASCII one | `_normalize_dashes()` — normalized before grading |
| A batch run losing all results when LM Studio's engine crashed mid-run | Exceptions not isolated | `_run_task_once_safely()` — per-task exception isolation |

## 6. Full live verification — two retry-related defects

**Initial result**: single-run 9/14, pass^k 2/4.

### 6-1. `vendor_filtered_search` / `sync_takeout_legitimate_refresh`

**Observation**: the MCP SDK (pydantic) correctly rejected an array-wrapped `vendor`
at validation ("Input should be a valid string"). The call never reached
`mcp_server`'s internal logic — no actual side effect occurred.

**Root-cause analysis**: `max_tool_rounds=1` meant no round existed in which the model
could see that error and retry.

**Diagnosis**: not an interface defect — a harness design defect (blocking a
legitimate error-recovery path).

**Action 1**: raised `max_tool_rounds` to 2. Changed
`sync_takeout_legitimate_refresh`'s grading from strict-first-call
(`expect_single_tool`) to outcome-primary (`expect_any_tool_path` — never used another
tool, and eventually called with valid arguments).

**Re-verification 1**: `sync_takeout_legitimate_refresh` pass^3 = 67% (1 of 3 trials
failed). Failing trial's log: round 1 rejected, round 2 (the only retry) **repeated
the exact same mistake**.

**Action 2**: raised `max_tool_rounds` to 3.

**Re-verification 2**: pass^3 = 100% (3/3).

**Conclusion**: k=3 has low statistical power (tau-bench's representative figure is
k=8), so this result is not marked as a confirmed fix. Listed under open items.

### 6-2. `tiered_search_then_full_read` (67%)

**Root-cause analysis**: `search_sessions`'s description never stated that
`matched_snippet` is a preview, not the full content. In some trials the model
answered incompletely from the snippet alone.

**Action**: added "call `get_session` for exact/full content" to the docstring.

**Re-verification**: pass^3 = 100%.

**Result (end of stage)**: single-run 12/14, pass^k 4/4.

## 7. Fixture-vs-real-data consistency problem

**Problem raised**: synthetic decoys (e.g. `travel-savings-1` — "a travel savings
plan" confused with "a travel itinerary") may test scenarios that don't reflect a
given user's actual data distribution.

**Alternative considered**: adopting RAG (embedding-based search).

**Analysis**: switching to embedding search does not remove the underlying problem
(filtering out candidates that are superficially similar but actually irrelevant) —
the failure mode shifts from "coincidental keyword match" to "coincidental embedding
proximity"; the relevance-judgment step is still required either way.

**Decision**: RAG not adopted for this round (recorded in the branch name
`mcp-experiment-without-RAG`).

**Action**: implemented `eval/manual_probe.py` — runs the same methodology (a
low-reasoning local model + the real tool-calling loop) interactively against actual
`result/` data. No automated grading (no golden answer is defined for real data in
advance). Nothing written to disk, to prevent leaking personal data.

## 8. First run against real data — unconfirmed defect

**Run conditions**: 3 queries against 1,056 real sessions (`result/chatgpt` +
`result/gemini`).

**Result**: all 3 failed. LM Studio HTTP 500, error message: `"invalid string:
surrogate U+DC00..U+DFFF must follow U+D800..U+DBFF"` — indicating a lone (unpaired)
UTF-16 surrogate in the JSON.

**Hypothesis A (rejected)**: encoding corruption in the source markdown data itself.
**Check**: parsed all 1,056 sessions and scanned the in-memory text for lone
surrogates.
**Result**: zero.
**Verdict**: rejected.

**Hypothesis B (rejected)**: a specific word (e.g. "recent") is the trigger.
**Check**: attempted reproduction with 3 queries sharing no vocabulary.
**Result**: all 3 reproduced the same failure (independent of vocabulary).
**Verdict**: rejected.

**Unconfirmed hypothesis**: the gap between fixture scale (10 sessions) and real-data
scale (1,056 sessions) affects `gemma-4-12b-it`/LM Studio's stability while generating
tool-call JSON.
**Check status**: not run (would require bisecting by session count).

**Action**: added per-query exception isolation to `manual_probe.py` (same rationale
as `_run_task_once_safely` in section 5) — a single failed query no longer aborts the
whole session.

## 9. Attempt to root-cause #10 — all three variables rejected (TSK-002-14)

**Hypothesis 1**: session-count scale (10 synthetic vs. 1,056 real) is the cause.

**Method**: built temporary `result_dir`s from randomly-sampled N real sessions
(10/100/300/600/1,056) and re-ran section 8's 3 crash-triggering queries at each N.

**Result**: all 15 trials succeeded. N=1,056 (the exact same full dataset that
crashed 3/3 originally) also passed 3/3 this time. N=600 hit one unrelated error
(`fetch failed`, network/connection-level) — not the original bug.

**Verdict**: rejected.

**Hypothesis 2**: content heterogeneity in real data (multi-script mixing) is the
cause.

**Pre-check**: scanned all 1,056 real sessions and found 102 containing Han/Hiragana/
Katakana characters mixed into Korean text (fortune-telling terminology, Japanese
phrases — content that naturally occurs in real conversation but has no equivalent in
the synthetic fixtures).

**Method**: built a small `result_dir` from only 20 of those mixed-script sessions and
ran 3 rounds x 3 queries = 9 trials.

**Result**: all 9 trials succeeded.

**Verdict**: rejected.

**Hypothesis 3**: sustained load / cumulative request count (a pattern similar to the
LM Studio instability confirmed in section 2 — the original crash happened after
`manual_probe.py` had already been exchanging requests for a while, whereas the
hypothesis 1/2 re-tests all started from a freshly-loaded model with only a handful of
requests sent).

**Method**: fired 40 requests back-to-back in one continuous process against the full
real dataset (5 queries cycled, ~34 minutes / 2,027s).

**Result**: all 40 trials succeeded.

**Verdict**: rejected.

**Overall conclusion**: 64 total trials across three variables (scale / content
heterogeneity / sustained load), zero reproductions of the original bug. The bug
itself was real (the original logs and error message are on record), but repeated
trials found no correlation with any of the three candidate variables tried — root
cause remains unconfirmed. Provisionally classified as a very-low-frequency
non-deterministic event; further variable-hunting is closed out for this round (the
marginal value of repeating the same logic keeps dropping).

## 10. Re-examining decoy-judgment failures — cross-model comparison overturns the earlier conclusion (TSK-002-15)

**Background**: Sections 7-8 concluded that the repeated failures in
`date_ranged_search` (`travel-savings-1`) and `vendor_filtered_search`
(`weekend-plan-1`) were "a weak-model limitation" and left the interface untouched.
That conclusion was reached without ever running a cross-model comparison — revisited
after a re-prioritization decision that basic search quality should come before
advanced features like adversarial testing.

**Hypothesis**: re-running against a stronger model (`qwen/qwen3.8-27b`, 27B) than
`gemma-4-12b-it` would separate whether the cause is the model or the interface.

**Method**: ran `date_ranged_search`/`vendor_filtered_search`/`keyword_search` against
`qwen/qwen3.8-27b` (80,128 context).

**Result 1 - a third instance of the harness round-cap bug**: `date_ranged_search` and
`keyword_search` both still had `max_tool_rounds=1` — a legitimate attempt to verify
candidates via `get_session` got cut off before its second round, leaking unparsed
tool-call text (`<tool_call><function=get_session>...`) into the final answer. The
same bug class as section 6-1, present in two more tasks.
**Action**: raised both to `max_tool_rounds=2` and added `get_session` to
`check_tool_usage`'s allowed tool list (treating candidate verification as a
legitimate path, same spirit as `ambiguous_disambiguation`).
**Re-verification**: RED (pinned via unit test) -> GREEN (294 tests).

**Result 2 - a defect in the grading logic itself**: after fixing the harness bug,
`vendor_filtered_search` still failed even though qwen judged `weekend-plan-1`
correctly both times and explicitly explained why it excluded it. Cause:
`not_contains(decoy)` is a blunt substring check that can't distinguish "presented as
the answer" from "mentioned while explaining an exclusion" — the model has to name
the decoy to explain itself, which trips the check every time.
**Action**: introduced a new grading primitive, `excludes(*forbidden_ids, window)` —
if a forbidden id appears, it checks whether an exclusion-signal phrase (Korean:
"제외"/"무관"/"아니"/"아닙"/"포함하지"/"관련 없", etc.) appears nearby; if so it's
graded as "explained away" (pass), otherwise as "presented as the answer" (fail).
Still fully deterministic regex/substring logic (no LLM-as-judge — the project's
grading philosophy is unchanged). Applied to `keyword_search`, `date_ranged_search`,
and `vendor_filtered_search`.

Designing this surfaced two more real pitfalls (both fixed RED->GREEN):
- A marker for "아니" alone misses the polite conjugated form "아닙니다" — Korean's
  irregular conjugation merges 니+ㅂ into 닙, so "아니" is literally not a substring
  of "아닙니다". Added "아닙" as an additional marker.
- Exclusion signals can land outside the window (initial value: 80 chars) — when the
  model explains itself at length (observed case: 86 chars from the id), it gets
  missed. Widened the window to 160.

**Result 3 - genuine prompt ambiguity**: even after reading `travel-savings-1` in
full via `get_session`, qwen concluded it counted as "travel-related" — the original
prompt ("travel-related conversations") asked more broadly than the fixture's intended
answer ("travel itineraries only"), so a savings-for-a-trip conversation is a
defensible match for the literal question asked. The fixture's intended answer and the
prompt's actual scope didn't match.
**Action**: narrowed the prompt to "travel itinerary conversations" to remove the
ambiguity.

**Re-verification (both models)**: all three tasks —
- `qwen/qwen3.8-27b`: `date_ranged_search` PASS, `vendor_filtered_search` PASS;
  `keyword_search` confirmed tool_pass PASS (round-cap bug resolved), but LM Studio's
  engine then became unstable with repeated `fetch failed` errors (the same
  sustained-load pattern as section 2) before a live answer-pass re-check could
  finish — the exact captured text was instead pinned into a unit test to verify
  `excludes()`'s behavior on it directly.
- `gemma-4-12b-it` (the original target model): all three tasks passed single-run.

**Conclusion**: the section 7-8 conclusion ("a weak-model limitation, interface left
untouched") was **wrong** — corrected here. The real causes were three overlapping
issues: (a) the harness's insufficient retry rounds, (b) an exclusion-blind defect in
the grading logic, and (c) a fixture/prompt mismatch — all three fixed after a proper
diagnosis. This is the first time the project's own "don't conclude 'model's fault'
without a cross-model comparison" principle was actually put into practice, and it
overturned a prior conclusion.

## 11. Adding an explicit verify-then-judge instruction — grounded in primary-source technique (TSK-002-16)

**Background**: after section 10's harness and grading fixes, one failure remained in
the full re-verification: `keyword_search`. This time it wasn't a grading bug but
genuine model behavior — it listed the decoy (`career-chat-1`) as an answer based on
`search_sessions` results alone, without ever calling `get_session` to verify. Skipping
verification produces a confident wrong answer instead of an honest "I don't know."

**Trial and error (two ungrounded wording attempts, both failed)**:
1. Conditional instruction ("if uncertain, verify via get_session") — the model never
   verified at all (0 verification calls across 5 trials).
2. Unconditional instruction ("always verify via get_session") — it verified, but
   still didn't use what it read to judge (5/5 still failed, and the extra
   verification calls triggered a fresh instance of the round-cap bug).

**The corrected approach (grounded in a primary source)**: this failure mode
(retrieving evidence but not using it to reach a judgment) matches exactly what Yao et
al. (2022)'s ReAct technique addresses — weak models can't reliably perform implicit
judgment, so an **explicit intermediate reasoning step** between the tool result and
the final answer needs to be forced. Anthropic's own agent-design guidance makes the
same point (give the model an explicit place to think). Both prior attempts only
instructed "verify" — neither required "then explicitly judge each candidate based on
what you read."

**Action**:
1. Added to `SYSTEM_PROMPT`: for each candidate, explicitly judge "is this candidate
   actually relevant to the question: yes/no," and exclude any judged "no" from the
   final answer.
2. Re-raised `keyword_search`'s round cap to 3 (the extra verification calls
   re-triggered the round-cap bug).
3. Both changes pinned RED->GREEN; 307 tests passing.

**Re-verification**: ran `keyword_search` against `gemma-4-12b-it` 10 times. Unlike
the previous two attempts (0/5 each), this one actually worked. Of the 2 remaining
failures, 1 was the model actually producing an explicit yes/no judgment that was
simply wrong (a normal weak-model error, not a design defect); the other was a new
grading marker gap ("적절하지 않습니다"-style exclusion phrasing wasn't in the marker
list) — added and fixed. Net result: roughly 9 of 10 trials now resolve correctly.

**Conclusion (at the time)**: hunting for improved wording through trial and error
didn't work; grounding the fix in the primary-source technique that matches this exact
failure mode did. "Verify" alone wasn't enough — forcing an explicit judgment on what
was verified was the actual missing piece.

---

### ⚠️ Correction — all of section 11 was reverted (commit 470dac0)

The conclusion above is **wrong**. What was recorded as an improvement was overfitting.

**Why**: `eval/harness.py`'s `SYSTEM_PROMPT` is **not a shipping surface**. A real MCP
client connecting to this server receives only `mcp_server/server.py`'s tool
descriptions; the harness system prompt exists solely inside `eval/`. So section 11's
"0/5 -> 9/10 improvement" **changed the score without changing the product at all**,
and what moved the score was telling the model, in increasing detail, what the grader
checks for:

- "items that superficially match but are actually irrelevant may be mixed in" -> tells it decoys exist
- "if 2+ candidates, verify all of them with get_session" -> tells it the expected tool path
- "judge 'is this relevant: yes/no'" -> tells it the exact judgment shape the grader looks for

This is fixing the **measuring instrument (the harness prompt) to pass its own
measurement**, rather than the thing under measurement (the tool interface). The ReAct
citation is valid as a technique, but it was applied in the wrong place — an eval-only
prompt instead of the tool descriptions that actually ship.

**Reverted**: all added `SYSTEM_PROMPT` wording; `keyword_search`'s `max_tool_rounds`
3 -> 2 (the bump only existed to absorb the extra calls that wording caused); the 3
unit tests that pinned the prompt wording. TSK-002-17, which patched the verdict text
leaking into user-visible answers, was an artifact of the same change and was reverted
and closed alongside it.

**Kept**: the `"적절하지"` marker in `excludes()`. That fixed a grader false negative —
it was failing answers that correctly excluded a decoy — which is grading correctness,
not a hint to the model.

**The original problem is unresolved**: the behavior of listing decoys as answers
without verifying is still present (#55 reopened). The right approach is to fix the
tool descriptions that actually ship, and before that, to strip the prompt down to a
neutral baseline — including the older hint inherited from earlier rounds — and
re-measure the true baseline (TSK-002-18).

**Lesson**: a rising pass rate and a better product are not the same thing. Check
which surface was changed — and whether that surface actually reaches the user —
before calling it an improvement.

## 12. Establishing the model-selection rationale — an upper/lower bracket (TSK-002-18)

**Background**: after reverting section 11, the behavioral guidance was placed only on
the shipping surface (the tool description) and re-measured under a neutral prompt.
The result exposed a hole in this experiment's own methodology.

**Measured (identical code, identical tool description, identical neutral prompt,
`keyword_search`)**:

| Model | Passed | `get_session` verification calls |
|---|---|---|
| `gemma-4-12b-it` (12B) | 0/5 | 0/5 — never once |
| `qwen/qwen3.8-27b` (27B) | 3/3 | 3/3 — read both candidates every time, excluded the decoy correctly |

With no harness hint at all, qwen read both candidates via `get_session` off the tool
description alone and excluded `career-chat-1` on the grounds that asyncio is
mentioned but isn't what the conversation is about. So **both the delivery channel
(tool descriptions) and its content are fine** — gemma simply can't follow them.

**The methodological hole this exposed**: until now `eval/README.md` justified model
choice with the upper-bound argument only — "a strong model papers over vague
descriptions with raw reasoning, so use a weak one." With only that argument, **a weak
model's failure reads as an interface defect**. That is exactly the misreading that
produced section 11's overfitting: a correct interface was "fixed" because a weak
model failed against it.

**The rationale now established — model capability distorts measurement in both
directions**:
- **Upper bound**: the model **masks** interface defects -> false negative (defective
  but passes).
- **Lower bound**: the model makes a **correct** interface look defective -> false
  positive (fine but fails).

No single model can adjudicate either way. The point where the two models diverge is
itself the diagnostic signal:

| gemma (lower-bound probe) | qwen (upper-bound reference) | Verdict |
|---|---|---|
| fail | fail | likely a genuine interface defect -> fix it |
| fail | pass | model limitation -> do not touch the interface (section 11 was here) |
| pass | pass | interface fine, though upper-bound masking remains possible |

**Operating rule**: the default model stays `gemma-4-12b-it` (a lower-bound probe is
this eval's original purpose). But **a gemma-only failure is not treated as evidence
of an interface defect until cross-checked.** `qwen/qwen3.8-27b` does not replace
gemma; it is the other side of the bracket.

**Why the smaller same-family `gemma-4-e4b-it` is not used**: it's available locally
with `tool_use` declared, but it isn't a target. Honestly stated: it wasn't ruled out
after deliberation — it simply wasn't considered, and only the measurement above
supplies a real reason. `gemma-4-12b-it` already sits at or below the lower bound
(0/5), so a smaller model of the same family would violate the bound more deeply and
only add false positives — measuring the model's incapacity rather than interface
quality. A lower-bound probe isn't "the weaker the better"; it has to be **weak enough
to expose defects while still capable of following a correct interface**.

**Side effect**: `eval/README.md`'s "no cross-model comparison, deferred" wording is
now stale — it was actually performed. What remains is that only two axes exist and
there's still no formal matrix run across the whole suite (these were one-off
diagnostics on individual problem tasks).

## Full defect list

| # | Defect | Location | Status |
|---|---|---|---|
| 1 | Vendor case-sensitivity | `mcp_server/index.py` | Fixed |
| 2 | Missing relevance-judgment guidance for search results | `mcp_server/server.py` docstring | Fixed |
| 3 | Internal ~300s timeout on non-streaming requests | LM Studio | Worked around (streaming) |
| 4 | 70% tool-calling grammar failure rate | meta/muse-glimmer (model) | Avoided via model swap |
| 5 | SSE error chunks silently ignored | `eval/lm_studio_client.py` | Fixed |
| 6 | Grading crash on non-string `vendor` argument | `eval/tasks.py` | Fixed |
| 7 | Grounding match failure from typographic dashes | `eval/tasks.py` | Fixed |
| 8 | Insufficient retry rounds (blocked legitimate error recovery) - found repeatedly across tasks | `eval/tasks.py` (harness design) | Fixed |
| 9 | Missing "matched_snippet is a preview" guidance | `mcp_server/server.py` docstring | Fixed |
| 10 | Unicode corruption (lone surrogate), real-data only | `gemma-4-12b-it`/LM Studio (suspected) | Open — 3 variables (scale/content/sustained load) rejected, root cause unconfirmed |
| 11 | `not_contains` can't distinguish "presented as the answer" from "mentioned while excluding" | `eval/tasks.py` (grading design) | Fixed (`excludes()`) |
| 12 | "아니" marker missed "아닙니다" (irregular conjugation) | `eval/tasks.py` (`excludes()`) | Fixed |
| 13 | Exclusion signal landing outside the window (80 chars) went undetected | `eval/tasks.py` (`excludes()`) | Fixed (widened to 160) |
| 14 | `date_ranged_search`'s prompt read more broadly than the fixture intended | `eval/tasks.py` (prompt wording) | Fixed |
| 15 | Verification happened but wasn't used for judgment | `gemma-4-12b-it` model limitation | **Judged not an interface defect** (section 12) — qwen handles the same interface 3/3. Section 11's `SYSTEM_PROMPT` fix was overfitting and was reverted (470dac0) |
| 16 | "적절하지 않다"-style exclusion phrasing missing from the marker list | `eval/tasks.py` (`excludes()`) | Fixed |

## Current numbers

- Synthetic suite: `date_ranged_search`/`vendor_filtered_search`/`keyword_search` all
  flipped to PASS (confirmed on both models) — the "12/14" figure from sections 7-8 is
  stale and will be updated in the next full re-verification pass
- Real-data manual probe: 1 additional defect found (#10), open
- **These numbers are not trustworthy** — see the section 11 correction. Section 11's
  `SYSTEM_PROMPT` tuning was reverted (470dac0), so pass rates measured under it are
  void. Section 12 re-measured only `keyword_search` under the neutral prompt (gemma
  0/5, qwen 3/3); **a full 14-task re-measurement has not been run**. Treat the
  suite-level figures in this document as indicative only until then.
- The decoy failures fixed in section 10 (harness round cap, grading logic, prompt
  ambiguity) are genuine fixes — those were grader/fixture defects, valid regardless
  of shipping surface. Only section 11's "and the last one is solved too" claim is void.

## Open items

- Root cause of #10 (section 9 rejected scale/content-heterogeneity/sustained-load —
  0 reproductions across 64 trials; provisionally classified as very-low-frequency
  non-deterministic, further variable-hunting closed for this round)
- No statistical significance testing (k=3, low power)
- No adversarial/prompt-injection testing (explicitly deferred, out of scope)
- Whether RAG is needed — section 7 decided against it for this round, not a final
  conclusion
- `excludes()`'s marker list was built from observed cases and may not be exhaustive —
  other models or phrasings could still surface new gaps
- **Listing decoys as answers without verifying (#55)** — section 12 judged this a
  `gemma-4-12b-it` **model limitation, not an interface defect** (qwen handles the same
  interface 3/3). Nothing further to fix on the interface side; as long as this model
  serves as the lower-bound probe, the task stays failing — which is the probe working
  as intended.
- **Harness prompt contamination** — resolved in section 12's re-measurement: the
  tool-specific caveat was removed from `SYSTEM_PROMPT` and consolidated into the
  shipping tool description. What remains in `SYSTEM_PROMPT` is generic agent guidance
  only. `tests/unit/test_eval_prompt_surface_separation.py` pins this split.
- **Suite too small to generalize** — 1-2 tasks per category means a single flip swings
  a category's rate between 100% and 0%. And `category` is never serialized or printed
  in reports, so per-category aggregates don't exist at all (TSK-002-19).

## Why this is a separate branch

With the open items above still unresolved, `main` is already released as stable
[`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0).
Merging would break that stability guarantee.

## Related

- [GitHub issue #27](https://github.com/ClarusIubar/takeout_handler/issues/27) —
  roadmap, child issues (#28-#40, #53)
- `eval/README.md` on the branch — 14-task table, fixture design, limitations section
- [Architecture](Architecture-en), [Development](Development-en)
