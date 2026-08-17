# takeout_handler Wiki

[한국어](Home) | English

A unified pipeline that converts ChatGPT / Gemini / Claude takeout exports
into Obsidian-compatible markdown. Each vendor's raw export format is
completely different, but shared logic — code-fence safety, frontmatter
assembly, callout formatting — lives in `common/` and is shared across
vendors.

The canonical source is [README.md](https://github.com/ClarusIubar/takeout_handler/blob/main/README.en.md)
at the repository root; this wiki is a projection that reorganizes that
content by purpose for easier reading. For the latest details, always check
the README and the code.

## Getting started

- [Getting Started](Getting-Started-en) — laying out the `data/` folder, running `run.py`, `--input`/`--publish`
- [Configuration](Configuration-en) — the three `config.json` paths, CLI override priority, exit codes
- [Output Format](Output-Format-en) — the generated markdown structure, turn-metadata HTML comments
- [Architecture](Architecture-en) — how `common/`/`vendors/`/`run.py` are organized
- [Development](Development-en) — running the tests, pure-function design

## Experimental work (not on main)

- [MCP Experiment Research Log](MCP-Experiment-en) — the `mcp-experiment-without-RAG`
  branch, a stage-by-stage record of what was tested, why, and what did/didn't work
  (main is frozen as stable
  [`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0); this
  branch isn't merged there)

## At a glance

| What you're wondering | Where to go |
| --- | --- |
| How do I run this the first time | [Getting Started](Getting-Started-en) |
| How do I point it at my takeout/output/vault paths | [Configuration](Configuration-en) |
| Why is the generated note shaped this way, how does RAG chunking work | [Output Format](Output-Format-en) |
| How is the code split up | [Architecture](Architecture-en) |
| How do I run the tests | [Development](Development-en) |
| Report a security vulnerability | [SECURITY.md](https://github.com/ClarusIubar/takeout_handler/blob/main/SECURITY.md) |
