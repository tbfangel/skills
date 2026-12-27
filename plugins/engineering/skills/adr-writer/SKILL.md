---
name: adr-writer
description: Provides the ADR template, naming conventions, and placement for creating Architecture Decision Records. Inject when documenting architectural decisions, technology choices, or significant design changes. Works in any repo — the ADR location is normally given by the invocation context; if unknown, it is detected or asked for.
---

# Architecture Decision Records (ADRs)

An ADR captures the **why** behind a significant decision — the context, what was decided, and
the consequences. This skill is generic: it makes no assumption about where ADRs live in a
given project. Resolve the location first (Step 0), then write.

---

## Step 0 — Locate the ADR directory

The ADR location is usually **known from the invocation context** (a CLAUDE.md pointer, a
convention stated in the conversation, or an explicit path). Use that. Otherwise resolve it:

1. **Explicit location given** → use it.
2. **Detect an existing ADR directory** in the local repo: a folder of ADR files named by timestamp
   (`YYYYMMDDHHMMSS-*.md`) or number (`NNNN-*.md`), or an ADR index. Common locations, in order:
   - `docs/decisions/`
   - `docs/adr/`, `docs/adrs/`, `docs/architecture/decisions/`
   - `adr/` or `doc/adr/` at the repo root

   ```bash
   # Find existing ADRs / an ADR index anywhere in the repo
   find . -path ./node_modules -prune -o \
     \( -iregex '.*/[0-9][0-9][0-9][0-9][0-9]*[-.].*\.md' -o -ipath '*adr*' -o -ipath '*decisions*' \) \
     -print 2>/dev/null | grep -i -E 'adr|decision' | head
   ```
3. **No ADRs yet, but the repo is an OKF bundle** → create them in `docs/decisions/`.
4. **Ambiguous or not found** → ask the user where ADRs should live before creating anything.
   Do not guess a new location silently.

Call the resolved directory `ADR_DIR` below. Its index file is `ADR_DIR/README.md` (or the
existing index file the directory already uses — in an OKF bundle this is `ADR_DIR/index.md`).

---

## Step 0.5 — Detect OKF context

If the ADRs live inside an **OKF (Open Knowledge Format) bundle**, ADRs must be written as OKF
concept cards, not plain Markdown. Detect this before writing:

1. Look for an OKF bundle root at or above `ADR_DIR` — an `index.md` whose frontmatter declares
   `okf_version`:
   ```bash
   grep -rl --include=index.md "okf_version" . 2>/dev/null | head
   ```
2. If found, set **OKF mode** and locate the bundle's local schema — a `schema.md`, `CLAUDE.md`,
   or similar page describing the local `type` taxonomy and house style. **Read it; it is
   authoritative over the generic guidance here** (it may fix the `type` value, required tags,
   or a house card style).
3. In OKF mode, use the **OKF ADR card** format below instead of the plain template, and the
   bundle's reserved `index.md` is the ADR index (see [ADR Index Maintenance](#adr-index-maintenance)).

If there is no OKF bundle, use the plain ADR template as normal.

---

## ADR Template

```markdown
# [TITLE]

> [What this decides, in <=25 words — see "The description is the index row".
> Plain mode has no frontmatter, so this lead line *is* the ADR's description,
> and it is what the index entry carries.]

## Status

[Proposed | Accepted | Deprecated | Superseded by [title](link)]

## Context

[The problem being solved. Relevant constraints — technical, business, timeline.
Stakeholders affected. Related systems or decisions.]

## Decision

[What will be done. Specific and actionable — not "we might". Key implementation details,
technologies, or patterns chosen.]

## Alternatives considered

[Each option that was rejected, and why. At least one.]

## Consequences

[What becomes easier. What becomes harder. Risks and mitigation strategies.
Any technical debt introduced.]
```

### OKF ADR card (use in OKF mode — Step 0.5)

Use the same sections except `## Status`, which moves to frontmatter. Only `type` is required
by OKF, but fill the recommended fields. Use the `type` value the local schema specifies for
decisions (e.g. `decision`); if the schema is silent, use `decision`.

```markdown
---
type: decision                                   # or whatever the local schema names decisions
title: <Decision title>
description: <What this decides, in <=25 words. See "The description is the index row".>
tags: [<topic tags per local schema>]
status: stable                                   # draft = proposed, stable = accepted
---

# <Decision title>

> <Same string as `description`, verbatim>

## Context
[As above.]

## Decision
[As above.]

## Alternatives considered
[As above.]

## Consequences
[As above.]

## Related
- [Concepts and other ADRs this bears on](/path/to/card.md) — as plain Markdown links.
```

Notes for OKF mode:
- **State lives in `status` only**, with no `## Status` heading, so the two cannot disagree.
- **Older bundles:** if the bundle declares `okf_version: "0.1"`, follow its existing ADRs instead.
  They have a `timestamp` field and a `## Status` section.
- Quote `title` or `description` if it contains `: `.
- The ADR's sections carry the substance, so a separate `## Key Facts` section is not
  required; `## Related` supplies the OKF cross-links.
- Keep `description` and the `>` lead line identical.
- Preserve any extra frontmatter keys the local schema requires.

## The description is the index row — **25 words, hard ceiling**

`description` states **what the ADR decides**. Not why, not the alternatives, not the
consequences — the body owns all three. It is the text the index is built from, so it must let
a reader rule the ADR in or out **without opening it**.

Follow the local schema if it sets its own ceiling. Otherwise: **25 words, and that is a
ceiling, not a target.** Descriptions drift longer as a corpus grows — each new ADR is written
next to more context and its author reaches for more qualifiers — and a long description is
worse than a short one at the only job it has.

```
BAD  (60+ words, and mostly rationale)
     The frontend is a Solid single-page application built with Vite, consuming the
     backend exclusively through a generated client committed from the OpenAPI
     contract, served as static assets from the same origin as the API so that the
     session cookie stays same-site, which avoids the third-party-cookie problem…

GOOD (23 words, states the decision)
     The frontend is a Solid and Vite app in `web/`, consuming the backend through a
     committed client generated from its OpenAPI contract.
```

Write the clause **after** the Decision section, not before — it is a compression of what you
decided, and you cannot compress it until it exists.

## Naming

Name a new ADR by the time it is written: `YYYYMMDDHHMMSS-decision-title.md`, in kebab-case (e.g.
`20260831095258-select-postgresql-as-primary-database.md`). Get the prefix from the clock; never
make one up:

```bash
date +%Y%m%d%H%M%S
```

Use the time zone the local schema names, otherwise local time. Timestamps are used because agents
working in parallel branches would pick the same next number.

- **Never renumber existing ADRs.** Files named `NNNN-*.md` keep their names, and new timestamped
  ones sort after them.
- **Keep numbering only if the local schema or agent instructions say so.** Then use the next number
  that no ADR or open pull request has claimed.
- **Refer to an ADR** by a link with its title.

## Content Quality Standards

**Context** — state the problem clearly, list constraints, name affected stakeholders, reference related decisions.

**Decision** — be specific; use active voice ("We will use X" not "X could be used"); include key implementation detail.

**Consequences** — list both positive and negative outcomes; identify risks with mitigations; note technical debt.

## Status Lifecycle

| Status | Meaning |
|--------|---------|
| Proposed | Under discussion, not yet accepted (OKF: `status: draft`) |
| Accepted | Decision made and in effect (OKF: `status: stable`) |
| Deprecated | No longer relevant; kept for history (OKF: `status: deprecated`) |
| Superseded | Replaced by a newer ADR (OKF: `status: deprecated` plus `superseded_by`) |

**Do not edit what an accepted ADR decided.** To change it, write a new ADR and supersede the old
one in the same change:

1. Set the old ADR's status, and link it to the new one (`superseded_by` in OKF mode).
2. If the local schema has an archive directory, move the old ADR there.
3. Update the index, and links that meant the current decision.

Never delete deprecated or superseded ADRs — they provide historical context.

## ADR Index Maintenance

Match the existing index format if there is one; create the index if the directory has none.
(`ADR_DIR/README.md`, or `ADR_DIR/index.md` in an OKF bundle — the reserved navigation file, so
omit `type`/`description` on it.)

**An entry carries the decision, not just the title.** A title-only index cannot answer *"has
this already been decided?"* — the reader has to open every card to find out, which is the one
cost the index exists to remove. Carry each ADR's clause into its entry — its `description` in
OKF mode, its lead line in plain mode:

```markdown
- **[Global sources, collection-scoped cards](20260831095258-global-sources-collection-scoped-cards.md)** — Accepted
  Sources are global, keyed by canonical URL, and own the shared neutral read; a card is a
  (collection, source) pair owning tags, cluster and notes.
```

A list beats a table once the clause is present — 25 words in a table cell wraps badly and
pushes the status column off the screen. Keep a table only if the index already is one.

## Before writing: has this already been decided?

**Read the index before drafting.** An ADR corpus grows past the point where anyone holds it in
their head, and the characteristic failure is not a missing ADR — it is a fluent new ADR that
silently re-decides, or contradicts, something an existing one settled. Nothing about that
failure is visible at review time unless someone happens to remember the earlier card.

So: scan the index's decision clauses, open the two or three that look adjacent, and then state
explicitly in `## Context` how the new ADR relates to them — extends, refines, supersedes, or is
genuinely orthogonal. If it supersedes one, update that ADR's status and link both ways.

If the index carries titles only, it cannot answer this. Say so, and offer to add the clauses.

## Behavioural Principles

- Focus on the "why" — not just the "what"
- Use concrete details; avoid vague language
- Consider both positive and negative consequences
- Link related ADRs when applicable
- Keep ADRs readable in a few minutes
- **The body argues; the description states.** Keep rationale out of the description, and keep
  the description out of the argument's way.
