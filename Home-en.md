# takeout_handler Wiki

[한국어](Home.md) | English

A unified pipeline that converts ChatGPT / Gemini takeout exports into
Obsidian-compatible markdown. Each vendor's raw export format is completely
different, but shared logic — code-fence safety, frontmatter assembly,
callout formatting — lives in `common/` and is shared by both vendors.

The canonical source is [README.md](https://github.com/ClarusIubar/takeout_handler/blob/main/README.en.md)
at the repository root; this wiki is a projection that reorganizes that
content by purpose for easier reading. For the latest details, always check
the README and the code.

## Getting started

- [Getting Started](Getting-Started-en.md) — laying out the `data/` folder, running `run.py`, `--input`/`--publish`
- [Configuration](Configuration-en.md) — the three `config.json` paths, CLI override priority, exit codes
- [Output Format](Output-Format-en.md) — the generated markdown structure, turn-metadata HTML comments
- [Architecture](Architecture-en.md) — how `common/`/`vendors/`/`run.py` are organized
- [Development](Development-en.md) — running the tests, pure-function design

## At a glance

| What you're wondering | Where to go |
| --- | --- |
| How do I run this the first time | [Getting Started](Getting-Started-en.md) |
| How do I point it at my takeout/output/vault paths | [Configuration](Configuration-en.md) |
| Why is the generated note shaped this way, how does RAG chunking work | [Output Format](Output-Format-en.md) |
| How is the code split up | [Architecture](Architecture-en.md) |
| How do I run the tests | [Development](Development-en.md) |
| Report a security vulnerability | [SECURITY.md](https://github.com/ClarusIubar/takeout_handler/blob/main/SECURITY.md) |
