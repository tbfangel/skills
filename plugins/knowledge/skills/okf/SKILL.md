---
name: okf
description: Read, query, and write an LLM wiki that conforms to the Open Knowledge Format (OKF). Inject when answering questions from a knowledge base, or when adding/updating/ingesting knowledge into one. Works with any OKF bundle — local (a docs/ or wiki/ folder) or remote (Notion, Obsidian, etc.); the wiki location is normally given by the context in which the skill is invoked.
---

# OKF — Open Knowledge Format wiki

A single skill for both **reading** and **writing** an LLM wiki that follows the
[Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format/blob/527e81aff55992be21507e97004286789126f88c/SPEC.md)
(OKF, v0.3).

An OKF wiki is a tree of **concept cards** — Markdown files with YAML frontmatter. Each card
is a concise digest: what something is, a few key facts, and links to authoritative sources.
It is a navigation-and-synthesis layer, **not** a copy of the underlying documentation.

This skill is generic. It makes **no assumptions about where the wiki lives** — resolve the
location first (Step 0), then follow the Read or Write workflow.

---

## Step 0 — Locate the wiki

The wiki location is usually **known from the invocation context** (a CLAUDE.md pointer, the
repo you are in, an explicit path/URL, or a prior turn). Use that. Otherwise resolve it:

1. **Explicit location given** → use it. May be a directory, a repo, or a remote handle
   (Notion workspace/page, Obsidian vault path, etc.).
2. **Local OKF bundle in the current repo** → look for an OKF bundle root: an `index.md`
   whose frontmatter declares `okf_version`. Conventional roots, in order: `./`, `docs/`,
   `wiki/`. The directory containing that root `index.md` is the **bundle root** — the base
   for all paths below.

   ```bash
   # Find the OKF bundle root (the index.md that declares okf_version)
   grep -rl --include=index.md "okf_version" . 2>/dev/null | head
   ```
3. **Remote backend** (Notion, Obsidian, Confluence, a different git repo…) → use the matching
   access method: the relevant MCP server (e.g. Notion), file reads against a vault path, or
   `gh`/`git` for another repo. The OKF concept model still applies — frontmatter + body +
   Markdown links — even if the backend stores it differently.
4. **The question is about another project** → look for a workspace index: a bundle that lists
   sibling repos and where their docs are, usually named in an `AGENTS.md` or `CLAUDE.md` in the
   repo or a parent directory. Find the project there and use its bundle.
5. **Ambiguous or not found** → ask the user where the wiki lives before proceeding. Do not
   guess and do not silently create a new wiki.

For a writable git-backed wiki, make sure your local copy is current (`git pull --ff-only`)
before editing, and stop if the pull fails.

Call the resolved base `WIKI` below.

---

## OKF format reference

**Concept card** — every non-reserved `.md` file. Required + recommended frontmatter:

```markdown
---
type: <short string for the kind of concept>   # REQUIRED, non-empty
title: <Human-readable display name>            # recommended
description: <What this card is, in <=25 words> # recommended (mirror as the `>` lead line)
resource: <URI of the underlying asset>         # recommended, when one exists
tags: [<tag1>, <tag2>]                          # recommended
---

# <Title>

> <One-sentence summary — same text as `description`>

## Key Facts
- <2–5 bullets; never copied verbatim from the source>

## Links
- [Authoritative source](url) — <what you'll find there>

## Related
- [Related concept](/section/page.md)
```

Rules from the spec, plus house style where noted:

- **`type` is the only required field** and must be non-empty. The others shown are house style.
  Recommended field order: `type`, `title`, `description`, `resource`, `tags`.
- **Quote a value that contains `: `** (a colon and a space), or the YAML does not parse.
- **`description` is the index row — 25 words, a ceiling and not a target.** It states *what the
  card is*, never why it matters or how it works; the body owns those. Every `index.md` in the
  bundle is built from it, so it has to let a reader rule the card in or out **without opening
  it**. The `>` lead line repeats it **verbatim** — one string in two places, so they cannot
  drift apart. Follow the local schema if it sets its own ceiling.

  Descriptions lengthen as a bundle grows: each new card is written beside more context, and its
  author reaches for more qualifiers. Left alone this ends with paragraph-long descriptions and
  an index nobody can scan — which pushes every reader back into the cards, the exact cost the
  index exists to remove. If a card genuinely needs a paragraph of framing, put it in the body
  under the lead line, where it costs nothing to skip.
- **Concept ID** = the file's path within the bundle minus `.md` (e.g. `services/iam.md` → `services/iam`).
- **Relationships are plain Markdown links.** A link that starts with `/` resolves from the bundle
  root, and any other link from the file's own directory. Both are valid; follow the bundle's
  existing form. Link to another bundle by URL. The relationship type is
  carried by the surrounding prose, not the link.
- **Reserved files** — only `index.md` and `log.md` have special meaning:
  - `index.md` — a directory listing for navigation. NOT a concept, and it has no frontmatter.
  - `log.md` — chronological update history. Also not a concept, and no frontmatter.
  - The **bundle-root `index.md`** is the exception: it declares `okf_version: "0.3"`, and may
    have `title` and `description` (what the bundle covers and when to use it). Keep these when
    regenerating the file.
- **Other `.md` files are allowed.** A file without a `type`, such as `README.md` or `AGENTS.md`,
  is not a card. Leave it alone.
- **Tolerance** — consumers must tolerate unknown frontmatter keys, unknown `type` values,
  missing optional fields, broken links, and absent `index.md` files. Never reject a bundle
  for these; preserve unknown keys when editing.
- A bundle may carry **extra custom frontmatter keys** beyond the above — keep them intact.
- **The body is not mandated.** The spec fixes the frontmatter (`type`) and that relationships
  are Markdown links; it does **not** standardize the body. The `Key Facts` / `Links` /
  `Related` layout above is the recommended **digest** house style for knowledge cards. Other
  card types may use a different body and still be valid OKF — e.g. a `decision` card (ADR)
  using Context / Decision / Alternatives considered / Consequences, or a `spec` card using a spec template —
  as long as `type` is set and cross-links are Markdown links. A `## Related` block is the
  portable way any card, whatever its body, exposes its relationships.

### Lifecycle, trust and sources (optional)

- **`status`**: `draft`, `stable` or `deprecated`. Leaving it out means `stable`.
- **`superseded_by`**: path to the card that replaces a `deprecated` one. When you land on a
  deprecated card, follow it.
- **`stale_after`**: a date after which the content needs checking again. Set it only when a real
  review date is known.
- **`sources`**: a list of what the card was made from. Each entry needs a `resource`; an `id` lets
  a footnote (`[^id]`) tie one claim to one source.
- **`generated`** and **`verified`**: who wrote the content, and who checked it. **Never add a
  `verified` entry for a check that did not happen**, and use a `human:` actor only when that
  person did it.

Add these when the local schema asks for them or they carry real information, not to fill a
template.

### Bundles that declare an older version

Write what the bundle declares in `okf_version`; do not mix versions in one bundle, and do not
upgrade one unless asked.

- **v0.1** uses `timestamp: <YYYY-MM-DD>` for the last meaningful change. Keep it up to date there.
  Later versions dropped it, so do not add it to a v0.2 or v0.3 bundle.
- **v0.1 and v0.2** may have frontmatter paths without a leading `/` that are meant from the bundle
  root.
- **To upgrade a bundle to v0.3** when asked: change `okf_version`, remove `timestamp`, remove
  frontmatter from every `index.md` except the root one, move body status lines into `status` and
  `superseded_by`, and update the local schema in the same change.

> A given wiki may layer its own conventions on top of OKF (a fixed `type` taxonomy, required
> `tags`, per-type body templates, a digest-card house style). If the wiki has a CLAUDE.md /
> `schema.md` doc, read it and follow it — it is authoritative over the generic guidance here.

---

## Read / query workflow

1. **Locate** the wiki (Step 0).
2. **Search** for relevant cards — Grep/Glob across the bundle for keywords and likely
   filenames. Start at the bundle-root `index.md` and section `index.md` files when unsure
   where to look. For remote backends, use that backend's search.
3. **Read the digest cards** — Key Facts give the quick answer; read those first.
4. **Follow links for detail** when the digest is not enough:
   - Public URLs → WebFetch
   - GitHub files → `gh api "repos/<owner>/<repo>/contents/<path>" --jq '.content' | base64 -d`
   - Other systems → the matching MCP/tool
5. **Compose and cite** — state which wiki card(s) and/or authoritative source(s) the answer
   came from.

Important:
- Don't answer from memory alone when the wiki covers the topic — check it first.
- If no relevant card exists, say so; optionally offer to add one (Write workflow).
- If a card is `deprecated`, past its `stale_after`, or has an old `timestamp` (v0.1), say so in the
  answer.

---

## Write workflow

### Read the schema first
If the wiki has a CLAUDE.md or schema page, read it before writing — it defines the local
`type` taxonomy, naming, and house style. Do not skip this.

### Check for an existing card
Search the bundle before creating anything. **Update an existing card rather than duplicating.**

### Add a new concept card
1. Create the file at the correct path for its section/`type` (the path becomes its concept ID).
2. Use the concept-card format above. Set `type` (required) and, where they apply, `title`,
   `description`, `resource` and `tags`.
3. Body: for **digest/knowledge cards**, keep it a digest, not a copy — 2–5 Key Facts in your
   own words, at least one authoritative Link, and `Related` cross-links. For **type-specific
   cards** (e.g. `decision`, `spec`), follow that type's body template from the local schema,
   still add a `Related` block, and never paste source content.
4. Update the section `index.md`. **Carry the card's `description` into the entry, not just its
   title** — a title-only index cannot tell a reader whether the card answers their question, so
   they open all of them. Match the index's existing entry format.
5. If you created a new section, add it to the bundle-root `index.md` (which carries
   `okf_version`).

### Update an existing card
1. Change only what is new or wrong; preserve unknown/custom frontmatter keys.
2. If the summary changed, update both `description` and the `>` lead line so they still match.
   In a v0.1 bundle, also set `timestamp` to today.
3. **If `description` changed, update the card's index entry in the same edit.** Because the
   entry carries the description, a card can now go stale in the index without being added or
   removed — the index still lists it, just says the wrong thing about it. That is the quietest
   failure in the bundle, so treat a description edit as a two-file change.
4. Fix or extend Links and cross-references.

### Ingest a source (notes, PR, thread, article…)
1. If the wiki tracks ingested sources (e.g. a `sources/` log or `log.md`), check whether this
   source was already ingested — if so, treat it as an update pass.
2. Identify which concepts the source touches.
3. For each: find or create the card; update Key Facts and Links. **Summarise — never paste
   source content.**
4. Record the ingestion in the wiki's source log if it has one.
5. Update affected `index.md` files.

### Commit (git-backed wikis)
One focused commit per logical change; do not batch unrelated cards. Match the wiki's existing
commit convention if it has one (e.g. a `wiki:` prefix).

---

## Quality checklist (write)

- [ ] Wiki located and (if writable + git-backed) up to date
- [ ] Local schema/CLAUDE.md read and followed, if present
- [ ] No content copied verbatim from an external source
- [ ] `type` present and non-empty; recommended fields filled where they apply
- [ ] `description` is ≤ 25 words, states what the card *is*, and matches the `>` lead line verbatim
- [ ] Key Facts ≤ 5 bullets *(digest/knowledge cards)*
- [ ] At least one authoritative Link *(digest/knowledge cards)*
- [ ] Type-specific cards (`decision`, `spec`, …) follow their type's body template
- [ ] Frontmatter parses, and matches the `okf_version` the bundle declares
- [ ] No `verified` entry for a check that did not happen
- [ ] Section `index.md` updated when a card was added, removed, **or had its `description` changed**
- [ ] Cross-references added via a `Related` block; unknown frontmatter keys preserved
