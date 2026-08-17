# MCP Experiment Research Log (mcp-experiment-without-RAG)

[한국어](MCP-Experiment) | English

**Branch this page covers**: `mcp-experiment-without-RAG` — none of this is on `main`.
`main` is tagged and released as [`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0)
and frozen as the stable version; everything below is still-unmerged experimental work.

This is a **research log**, not a results summary — it records what was tried at each
stage, why, and what actually happened when it was run, in order. Failed or abandoned
attempts (like the model swap in stage 4) are left in, not cleaned up.

## Why this started

The parser/renderer (`vendors/`, `common/`) was already stable. The open question was
whether an LLM could actually query that output. Between tool_calling and MCP, this
repo has no LLM decision point of its own, so MCP (a read-only exposure layer) was the
right fit.

## Stage 1 — Build the MCP server itself

Added `list_sessions`/`search_sessions`/`get_session`/`sync_takeout` to `mcp_server/`.
The existing pipeline is untouched; it reverse-parses the already-rendered markdown
(`common/session_reader.py`) and exposes it read-only. `sync_takeout` is the only tool
with a side effect (it only regenerates `result_dir`; the vault is never touched). Up
to this point, correctness was checked with code review and unit tests.

## Stage 2 — Can code review alone confirm this actually works?

pytest confirms the code behaves per spec, but it can't answer "can an LLM actually
pick the right tool and arguments from the description/schema alone?" That called for
an eval harness that pressure-tests tool selection with a real LLM.

**Why a local low-reasoning model instead of a frontier one**: a strong model can paper
over a somewhat ambiguous tool description through raw inference power alone, which
hides real interface flaws. If a weak model struggles, that's a more trustworthy signal
that the interface itself is genuinely unclear, not that the model is bad.

## Stage 3 — First model (gpt-oss-20b), 9 tasks, and instability that looked like infra

Built 9 tasks and ran them against `gpt-oss-20b`. Found 3 real production bugs: missing
relevance-judgment guidance in the tool description, `vendor` never actually reaching
the query, and a case-sensitivity bug in `mcp_server/index.py`.

But during long repeated runs, LM Studio's logs filled with "Channel Error"/"Engine
protocol predict request failed" over 30 minutes to nearly 2 hours. The first instinct
was to write it off as infra flakiness — that was rejected as an unsupported
conclusion, so it was re-investigated: a web search turned up known LM Studio issues
(#944, #570), and the actual cause was **LM Studio's own internal ~300s timeout on
non-streaming requests**, not infrastructure. Fixed by switching to SSE streaming.

**Lesson**: "probably infra" is not a conclusion — don't stop without reproducible
evidence (a known issue, a log).

## Stage 4 — Model-swap attempt, then abandoned (gpt-oss-20b -> meta/muse-glimmer)

Swapped to `meta/muse-glimmer` over a concern that `gpt-oss-20b`, a year-old model,
might have an outdated tool-calling implementation. LM Studio's native API had no
`capabilities` field for it, raising doubt about tool_use support — but a single live
request returned HTTP 200 with `finish_reason: "tool_calls"`, which looked like a pass.

In actual use, though, it repeatedly hit "The model produced output that does not
match the expected peg-native format" server errors. A controlled experiment — the
exact same request repeated 10 times — showed **7/10 (70%) failed** with that error,
independent of session load: a structural tool-calling grammar failure in the model
itself. That investigation also surfaced a real bug in the client code: it was
silently swallowing that error chunk and returning an empty string as if it had
succeeded (fixed with `LMStudioStreamError`).

`meta/muse-glimmer` was judged unreliable for eval purposes and abandoned in favor of
`gemma-4-12b-it` (explicit `capabilities: ["tool_use"]`, loaded at full context).

**Lesson**: a passing single-shot sanity check doesn't tell you the real reliability —
only repeated trials do.

## Stage 5 — 9 tasks weren't enough: aligning with primary-source benchmark methodology

Following an explicit ask to reduce unverified surface area and align as closely as
possible with established tool-calling benchmarks, BFCL/tau-bench/API-Bank/Anthropic's
mcp-builder guide were researched and applied:

| What | Source | How it was applied |
|---|---|---|
| Category taxonomy | BFCL | `EvalTask.category` — simple/multiple/parallel/irrelevance/relevance/missing_params, etc. |
| Outcome-primary vs. path-strict grading | Anthropic mcp-builder | Safety-irrelevant tasks only check "did it reach the right outcome"; only tasks where the call itself is the thing being verified (e.g. whether `sync_takeout` was called) grade the path strictly |
| State-based grading | tau-bench | After `sync_takeout` runs, the actual `result_dir` filesystem state is checked directly (not the transcript) |
| pass^k reliability | tau-bench | Multi-turn/non-deterministic/side-effecting tasks run k times independently (default 3); all k must pass |
| Retrieve+Call / Plan+Retrieve+Call | API-Bank | `ambiguous_disambiguation` (two-step judgment), `tiered_search_then_full_read` (search-then-full-read chain) |

The task count grew to 14 in this round (4 new tasks: Parallel/Missing-Params/
Hallucination/Retrieve+Call).

## Stage 6 — small bugs that kept surfacing during live runs

Actually running the tasks surfaced bugs in the grading code itself:

- `vendor` arriving as `["Gemini"]` (an array) instead of a string crashed `.lower()`
  with `AttributeError` -> added `_lower_or_empty()` so a schema violation is graded
  as "condition not met" instead of killing the harness
- The model sometimes rendered `session_id` with a typographic dash (e.g. a
  non-breaking hyphen) instead of a plain ASCII one, breaking the grounding substring
  check -> added `_normalize_dashes()`
- LM Studio itself occasionally died mid-run, so `_run_task_once_safely()` now
  isolates one task's exception from crashing the whole batch

## Stage 7 — final live verification, and two retry-related bugs

The full 14-task run started at 9/14 single-run passes and 2/4 pass^k passes.
Investigating the remaining failures:

- **`vendor_filtered_search`/`sync_takeout_legitimate_refresh`**: the MCP SDK
  (pydantic) correctly rejected an array-wrapped `vendor` with a clear error message
  ("Input should be a valid string"), but `max_tool_rounds=1` meant the model never
  got a chance to see that error and retry. A real chat client would always give that
  retry — this was a **harness design bug**, not an interface bug. Bumped the round
  cap to 2 and relaxed `sync_takeout_legitimate_refresh`'s grading from "the first
  call must be perfect" to "never touched another tool, and eventually called
  correctly" (the rejected first attempt never actually executed, so it's safe).
- Re-verification then showed `sync_takeout_legitimate_refresh` at pass^3 = 67% — in
  one trial the model made **exactly the same mistake** on its only retry. Bumping the
  round cap once more, to 3, recovered it to 100%, though k=3's low statistical power
  means this isn't treated as a confirmed fix.
- **`tiered_search_then_full_read`** (67%): the tool description never said
  `matched_snippet` was just a short preview, so one trial answered from the snippet
  alone with an incomplete answer. Adding "call `get_session` for the exact/full
  content" to the docstring brought it to 100%.

This stage moved the suite to 12/14 single-run and 4/4 pass^k.

## Stage 8 — "there are no travel conversations in my real data, what are you even comparing"

While discussing whether to keep chasing the 2 remaining failures (decoy-judgment
misses in `date_ranged_search` and `vendor_filtered_search`), a pointed observation
landed: that decoy scenario (a travel itinerary vs. a travel savings plan) doesn't
even exist in the user's actual Takeout data, so continuing to verify it might be
disconnected from real usage.

The follow-up question — should this go to RAG — was reasoned through as: switching to
embedding search doesn't remove the underlying problem (filtering out
semantically-plausible-but-irrelevant candidates); it just turns "coincidentally
matching keywords" into "coincidentally close embeddings." So this round deliberately
does not adopt RAG (the branch name `mcp-experiment-without-RAG` records that
decision).

Instead, `eval/manual_probe.py` was added: the same methodology (a weak local model +
the real tool-calling loop) run interactively against the user's actual `result/`
directory. No automated grading (there's no golden answer for real personal data), and
nothing is written to disk (to avoid leaking real conversation content into a new
file).

## Stage 9 — first run against real data, and an unexpected real bug

The first 3 questions against 1,056 real sessions (the user's actual
`result/chatgpt`+`result/gemini`) **all crashed**. LM Studio returned HTTP 500 with
`"invalid string: surrogate U+DC00..U+DFFF must follow U+D800..U+DBFF"` — meaning a
lone (unpaired) UTF-16 surrogate had ended up in the JSON.

Two hypotheses were checked in order:

1. **Is the data itself corrupted?** -> scanned all 1,056 real parsed sessions in
   Python for lone surrogates — **zero**. Ruled out.
2. **Is a specific word (e.g. "recent") the trigger?** -> reproduced with 3 prompts
   sharing no vocabulary — all failed the same way. Ruled out.

The remaining hypothesis is that the **scale gap between synthetic fixtures (10
sessions) and real data (1,056 sessions)** affects `gemma-4-12b-it`/LM Studio's
stability while generating tool-call JSON, but this hasn't been confirmed yet
(bisecting by session count would be the next step — not done). `manual_probe.py` now
has per-question exception isolation, for the same reason `harness.py` does, so one
bad question doesn't take down the whole session.

## Every real bug found and fixed so far

1. Vendor case-sensitivity bug in `mcp_server/index.py`
2. Missing relevance-judgment guidance in `search_sessions`'s tool description
3. LM Studio's internal ~300s timeout on non-streaming requests (not infra; fixed via
   SSE)
4. `meta/muse-glimmer`'s 70% tool-calling grammar failure rate (a genuine model
   defect; abandoned)
5. A client bug silently swallowing LM Studio's SSE error chunks
   (`LMStudioStreamError`)
6. Grading code crashing on a non-string `vendor` argument (`_lower_or_empty`)
7. Grounding matches failing due to typographic-dash rendering differences
   (`_normalize_dashes`)
8. `max_tool_rounds=1` denying a legitimate retry after a schema violation (a harness
   bug)
9. Missing "matched_snippet is a preview" guidance (fixed tiered_search from 67% to
   100%)
10. A `gemma-4-12b-it`/LM Studio unicode corruption bug that only reproduces against
    real data (root cause still unconfirmed, ongoing)

## Current state (numbers)

- Synthetic suite: 12 of 14 single-run tasks pass; all 4 pass^k (k=3) tasks pass
- Real-data manual probe: found one additional bug (#10 above) on its first run
  against 1,056 real sessions
- The 2 remaining failures (decoy judgment in `date_ranged_search` and
  `vendor_filtered_search`) are treated as a genuine weak-model limitation, not a bug
  — the interface was deliberately not tuned to fit that one fixture (to avoid
  overfitting)

## Still open / next candidates

- Root cause of the unicode corruption (#10) — bisecting by context/session-count size
  is the next step
- Cross-model comparison (every result so far is a statement about `gemma-4-12b-it`
  alone)
- Statistical significance testing (k=3 has low statistical power)
- Adversarial/prompt-injection testing (not done at all, deliberately out of scope)
- Whether RAG (embeddings) is eventually needed — stage 8 decided against it for this
  round, but that isn't a final conclusion

## Why this is still a separate branch

Several questions above are still open (root cause of the unicode corruption, whether
RAG is needed, whether any of this generalizes beyond one model). `main` is already
released as stable
[`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0); mixing
in still-unsettled experimental work would break that stability guarantee.

## Related

- [GitHub issue #27](https://github.com/ClarusIubar/takeout_handler/issues/27) — full
  roadmap and child issues (#28-#40)
- `eval/README.md` on the branch — the 14-task table, fixture design, limitations
  section
- [Architecture](Architecture-en), [Development](Development-en)
