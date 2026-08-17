# MCP Experiment (mcp-experiment-without-RAG)

[한국어](MCP-Experiment) | English

**Branch this page covers**: `mcp-experiment-without-RAG` — none of this is on `main`.
`main` is tagged and released as [`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0)
and frozen as the stable version; everything on this page is still-unmerged experimental
work.

## What this set out to verify

Can the markdown that the parser/renderer (`vendors/`, `common/`) writes into
`result_dir` (or the vault) be made queryable by an LLM in a way that's actually better
than plain search? Specifically:

1. Is an MCP (Model Context Protocol) tool-calling interface over this data actually
   usable?
2. Can that interface quality be verified with a **weak (low-reasoning) local model**? A
   strong model can paper over a mediocre tool description or schema through raw
   inference power alone, which risks hiding real interface flaws rather than exposing
   them.

## Method

### 1. MCP server (`mcp_server/`)

The existing pipeline is untouched — only a read-only layer over the already-rendered
markdown was added: `list_sessions`/`search_sessions`/`get_session`/`sync_takeout`.
`sync_takeout` is the only tool with a side effect (it only regenerates `result_dir`;
the vault is never touched).

### 2. Automated eval on synthetic fixtures (`eval/`)

Against `gemma-4-12b-it` served locally via LM Studio (a low-reasoning model), 14 tasks
were built to align with primary-source tool-calling benchmark methodology — BFCL's
category taxonomy, tau-bench's state-based grading and pass^k, API-Bank's
Retrieve+Call stages, and Anthropic's mcp-builder guide's outcome-primary grading.
Fixtures are entirely synthetic (a fixed `session_id` proves the model actually read
the tool result rather than answering from pretraining) plus decoys — sessions that
superficially match a query but are irrelevant in content — to test relevance judgment,
not just retrieval.

### 3. Manual probe against real data (`eval/manual_probe.py`)

Added after a pointed observation: synthetic decoys might test situations that don't
even exist in a given user's real Takeout data. It reuses the same methodology (a
local, weak model + the real tool-calling loop) interactively against a real
`result/` directory. There's no automated grading (no golden answer for real personal
data exists) and nothing is written to disk (to avoid ever creating a new file that
could leak real conversation content).

## Current results

- **Automated suite**: 12 of 14 single-run tasks pass; all 4 pass^k (k=3) reliability
  tasks pass. Several real production bugs were found and fixed along the way — a
  vendor case-sensitivity bug, insufficient retry opportunity after a schema violation
  (e.g. the model sending `vendor` as an array instead of a string), and an
  under-specified tool description (missing guidance on judging search-result
  relevance).
- **Manual probe against real data**: the very first run against 1,056 real sessions
  surfaced a failure the synthetic fixtures never once reproduced —
  `gemma-4-12b-it`/LM Studio intermittently corrupts text (a garbled CJK character
  followed by a lone UTF-16 surrogate) while regenerating query content inside its own
  tool-call JSON. Confirmed this isn't a data bug (zero lone surrogates across all
  1,056 parsed real sessions) and isn't tied to a specific word (reproduced with three
  non-overlapping prompts). The root cause (context-size pressure vs. something else)
  is still unconfirmed.
- The two remaining failures (decoy relevance-judgment misses) were judged to be a
  genuine weak-model limitation rather than a bug, and are documented honestly rather
  than having the interface tuned to fit that one fixture.

See `eval/README.md` on the branch for the full task list, fixture design, and
limitations section (not present on `main`).

## Why this is still a separate branch

- This round deliberately excludes RAG (chunking/embeddings/semantic search) — the
  branch name (`mcp-experiment-without-RAG`) marks that. Whether plain substring
  search is good enough on its own was one of the things this experiment set out to
  test, and that isn't settled yet (nor is the root cause of the real-data model
  stability issue above).
- Reliability checking (pass^k) at k=3 has low statistical power, and no cross-model
  comparison or adversarial/prompt-injection testing has been done yet — honestly
  recorded in `eval/README.md`'s limitations section.
- `main` is already released as a stable
  [`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0) —
  mixing in still-unsettled experimental work would break that stability guarantee.

## Related

- [GitHub issue #27](https://github.com/ClarusIubar/takeout_handler/issues/27) — full
  roadmap and child issues (#28-#40)
- `eval/README.md` on the branch — task list, fixture design, limitations section
- [Architecture](Architecture-en), [Development](Development-en)
