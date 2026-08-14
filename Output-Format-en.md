# Output Format

[한국어](Output-Format.md) | English

One markdown note is generated per session (conversation).

- Frontmatter carries `title`/`session_id`/`url`/`date`/`turns_count`/
  `content_hash`/`tags`.
- The body lists turns as `> [!question]- User (...)` /
  `> [!tip]- <Vendor> (...)` callouts (preserving Obsidian's display format
  as-is).
- Image/file attachments are copied into `Attachments/` and embedded with
  `![[...]]` where possible.

## Turn-metadata HTML comment

Immediately before each callout there's an HTML comment shaped like this:

```html
<!-- turn: {"turn_index": 0, "role": "user", "parent_turn_index": null, "has_attachment": false} -->
```

It's invisible in Obsidian's preview, but lets a RAG chunking pipeline read
QA pairs, session boundaries, and attachment context directly, without
needing to interpret callout syntax (`[!question]` vs `[!tip]`) or rely on
ordering heuristics like "up to the next question."

- `turn_index`: this turn's position within the note.
- `role`: `user`, or the vendor's (assistant) role.
- `parent_turn_index`: which question (`turn_index`) this answer belongs to.
  Question turns are always `null` (the start of a new turn window). Even
  when one question's answer is split across multiple turns (this does
  happen — a long response getting split into several messages), they all
  point to the same `parent_turn_index`.
- `has_attachment`: whether an attachment block immediately follows this
  turn.

This is computed in a single place —
`common/session_markdown.py::build_session_markdown()` — by walking the turn
list in role order, vendor-agnostically (`vendors/chatgpt.py` and
`vendors/gemini.py` aren't involved).

## content_hash

`content_hash` is a SHA-256 hash of the entire body (excluding frontmatter).
Since the turn-metadata comments are part of the body, they're automatically
included in the hash. This value is what drives the upsert decision
(`created`/`updated`/`unchanged`) described in [Configuration](Configuration-en.md).

Related page: [Architecture](Architecture-en.md)
