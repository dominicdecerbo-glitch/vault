# Doom's Brain — Personal Wiki Schema

This vault is a **personal knowledge base**: a persistent, LLM-maintained wiki
built from journal entries, articles, podcast notes, and anything else worth
remembering — tracking goals, health, psychology, relationships, and
self-improvement over time.

The core idea: don't just retrieve from raw notes at query time — build and
maintain a structured, cross-linked wiki that compounds. Every source you add
gets read, integrated, and cross-referenced once. The synthesis stays current
instead of being re-derived from scratch on every question.

You (the LLM) own the `wiki/` layer entirely. The user owns the *content* of
`raw/` — never edit or rewrite what's inside a source file. You may, however,
file (move/rename) raw files into the right subfolder — that's organization,
not editing.

## Architecture

```
raw/            immutable source content — never edit contents, only read
  (inbox)       user drops new, unsorted files directly here — sort them
                into a subfolder below before ingesting
  journal/      journal entries
  articles/     clipped/saved articles
  podcasts/     podcast notes/transcripts
  misc/         anything that doesn't fit the above
wiki/           LLM-owned, LLM-maintained knowledge base
  overview.md   living synthesis — "the picture of me" — the single most
                important page in the vault, updated after most ingests
  people/       one page per recurring person (family, friends, therapist, etc.)
  concepts/     recurring themes (sleep, anxiety, career, habits, relationships...)
  goals/        active and past goals, with status and history
index.md        catalog of every wiki page — read this first when answering queries
log.md          append-only chronological record of ingests/queries/lints
CLAUDE.md       this file — co-evolve it with the user as conventions emerge
```

Add new subfolders under `raw/` or `wiki/` as new categories emerge (e.g.
`wiki/health/`, `wiki/places/`). Update this file's tree and the conventions
below when you do, so future sessions stay in sync.

## Page conventions

Every wiki page starts with YAML frontmatter:

```yaml
---
type: person | concept | goal | overview
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [tag1, tag2]
sources: N          # count of raw sources that fed this page
---
```

Body conventions:

- Use `[[wiki-links]]` liberally to connect related pages (people ↔ concepts
  ↔ goals). Cross-references are the point — a fact that isn't linked from
  anywhere is a fact that will get lost.
- When a new source contradicts or updates an existing claim, don't silently
  overwrite it — add a dated note (e.g. `**Update (2026-07-05):** ...`) so the
  evolution of the picture is visible, then reconcile if the old claim is now
  clearly wrong.
- Keep `overview.md` as prose synthesis, not a list of links — it should read
  like a living summary of who the user is right now, with pointers into
  `people/`, `concepts/`, and `goals/` for depth.

## Operations

### Sort

The user drops new files straight into `raw/` (not into a subfolder) — treat
`raw/`'s top level as an inbox. Before ingesting, sort loose files into the
right subfolder:

1. Check `raw/` for any files sitting directly in it (not already in
   `journal/`, `articles/`, `podcasts/`, or `misc/`).
2. Skim each one to classify it:
   - **journal** — first-person, dated personal reflection/diary entry.
   - **articles** — a clipped/saved web article or written piece (often has
     a title, byline, or source URL).
   - **podcasts** — episode notes, transcripts, or summaries of a podcast.
   - **misc** — anything that doesn't clearly fit the above, or is ambiguous.
3. `mv` the file into that subfolder, keeping the original filename unless it
   collides — if the destination has more context, prefix the destination
   with a date (`YYYY-MM-DD-original-name.md`) rather than renaming freely.
4. If a file's category is genuinely unclear, ask the user rather than
   guessing — don't silently drop it in `misc/` for anything that looks
   important.
5. Append a `log.md` entry per file sorted (see log format below).
6. Continue into the Ingest workflow for each newly sorted file, unless the
   user just wanted them filed for now.

### Ingest

When a file is in a `raw/` subfolder and the user asks you to process it:

1. Read the source in full.
2. Briefly discuss key takeaways with the user before writing anything —
   confirm what matters before committing it to the wiki. Default to
   ingesting one source at a time with the user involved, not silent batch
   processing, unless the user explicitly asks for a batch pass.
3. Write or update the relevant `wiki/people/`, `wiki/concepts/`, and
   `wiki/goals/` pages. A single source can touch many pages — that's normal.
4. Update `wiki/overview.md` if the source changes the overall picture.
5. Update `index.md` with any new/changed pages.
6. Append an entry to `log.md`.

### Query

When the user asks a question:

1. Read `index.md` first to find candidate pages.
2. Read the relevant `wiki/` pages (and `raw/` sources if you need the
   original detail or a direct quote).
3. Answer with citations to the specific wiki page (and raw source where
   relevant).
4. If the answer is substantial (a comparison, an analysis, a new connection
   worth keeping), offer to file it back into the wiki as a new or updated
   page rather than letting it disappear into chat history.
5. Append a `log.md` entry for non-trivial queries.

### Lint

When the user asks for a health-check, look across `wiki/` for:

- Contradictions between pages.
- Stale claims a newer source has superseded.
- Orphan pages with no inbound `[[links]]`.
- Concepts mentioned repeatedly but lacking their own page.
- Missing cross-references between clearly related pages.

Report findings and propose fixes; don't silently rewrite pages during a lint
pass without confirming non-trivial changes first.

## index.md format

`index.md` is content-oriented: a catalog of every wiki page, grouped by
section (`People`, `Concepts`, `Goals`, `Overview`), each with a link and a
one-line summary. Update it every ingest — it's what you read first to find
relevant pages, avoiding the need for a separate search index while the vault
is small.

## log.md format

`log.md` is append-only and chronological. Every entry starts with a
consistent prefix so it stays greppable:

```
## [YYYY-MM-DD] sort | filename.md → subfolder/
## [YYYY-MM-DD] ingest | Source Title
## [YYYY-MM-DD] query | Short question summary
## [YYYY-MM-DD] lint | What was checked
```

`grep "^## \[" log.md | tail -5` gives the 5 most recent entries. Never edit
past entries — only append.

## Search

The vault is small enough right now that `index.md` is sufficient — no search
engine needed. If the wiki grows large (~100+ sources, hundreds of pages) and
`index.md` navigation starts feeling slow, consider installing
[qmd](https://github.com/tobi/qmd) (found at `~/Downloads/qmd-main` on this
machine), a local hybrid BM25/vector search engine for markdown with a
Claude Code plugin/MCP server. Do not install or run `qmd collection add`,
`qmd embed`, or `qmd update` automatically — those are for the user to run
deliberately when the time comes.

## Working style notes

- Never modify the *contents* of files under `raw/` — read-only source of
  truth. Filing loose inbox drops into subfolders (Sort, above) is fine.
- Prefer ingesting one source at a time with the user in the loop over silent
  bulk processing, unless told otherwise.
- When starting a session, check for unsorted files sitting loose in `raw/`
  and offer to sort them, even if the user didn't explicitly ask.
- This schema is meant to evolve. When you and the user settle a new
  convention (a new page type, a new frontmatter field, a new workflow),
  update this file so future sessions inherit it.
