---
name: wiki
description: "Implements Karpathy's LLM Wiki pattern — a persistent, Claude-maintained knowledge base for any project. Triggers on: 'wiki', 'knowledge base', '/wiki', or when the project has a wiki/ directory or CLAUDE.md contains a Wiki System section. Use to build and maintain structured, cross-referenced markdown knowledge that compounds over time instead of disappearing into chat history. Also triggers when the user asks Claude to track, remember, or maintain information across sessions in a structured way."
---

# Wiki Skill

Turns Claude into a disciplined wiki maintainer for your project. Instead of re-deriving knowledge every session, Claude builds a persistent markdown wiki that grows with every source you add and every question you ask — cross-referenced, contradiction-aware, and always up to date.

Based on [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

---

## Commands

All commands are invoked via `/wiki <subcommand>`. The skill is registered as `/wiki` — subcommands are passed as arguments, not as separate slash commands.

| Command | Description |
|---|---|
| `/wiki init` | Initialize wiki for this project (auto-detects context) |
| `/wiki ingest [doc?]` | Ingest document(s) into the wiki |
| `/wiki query <question>` | Query the wiki with citations |
| `/wiki lint` | Health check: orphans, contradictions, gaps |
| `/wiki update` | Sync wiki with current project state |

> **Note:** Only `/wiki` is registered. Always use `/wiki <subcommand>` or natural language ("ingest the document in inbox").

---

## Auto-Setup

When first triggered in a project with no `wiki/` directory, run this flow **before** handling the user's request:

### 1. Scan project context

Read in order, stop when sufficient context is available:
- `CLAUDE.md` / `claude.md` → existing project instructions, name
- `README.md` → description, domain signals
- `package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` → project name, stack
- Root directory listing → infer structure

### 2. Infer domain automatically

| Signal | Domain |
|---|---|
| `.ipynb`, `papers/`, `.bib`, `notebooks/` | `research` |
| `chapters/`, `books/`, `notes/`, book-like md structure | `reading` |
| `journal/`, `diary/`, `goals/`, personal tone in README | `personal` |
| Anything else (software, business, generic) | `business` |

Read `references/domains/<domain>.md` for domain-specific page templates and entity types.

### 3. Create directory structure

```
wiki/
├── index.md       ← page catalog
└── log.md         ← append-only operation log
raw/
└── inbox/         ← drop new documents here
```

See `references/setup.md` for initial index and log templates.

### 4. Configure CLAUDE.md

Read `references/claude-md-template.md` for the exact block to append.

- **CLAUDE.md exists** → append the wiki block at the end
- **CLAUDE.md does not exist** → run `claude init` first (creates a basic CLAUDE.md), then append the wiki block. If `claude init` is unavailable, create a minimal CLAUDE.md with project name and description, then append.

The appended block is wrapped in `<!-- wiki-skill:begin -->` / `<!-- wiki-skill:end -->` so it can be found and updated on re-init.

### 5. Questions (last resort only)

Auto-setup should complete without user input in most projects. Ask a single question only if **all** of the following are true:
- Project name cannot be inferred from any scanned file
- Domain cannot be inferred from file structure
- Language cannot be inferred from content

Even then, ask once with a sensible default: `"I couldn't detect the project context — what's this project about? (I'll default to a general-purpose wiki if you skip this)"`

### 6. Log the init

Append to `wiki/log.md`:
```
## [YYYY-MM-DD] init | <project-name>
Setup: domain=<domain>, language=<language>
```

---

## Command Handlers

### `/wiki init`

Runs the auto-setup flow above. If wiki already exists:
1. Verify directory structure (create any missing dirs)
2. Check if CLAUDE.md wiki block is present and up to date — update if outdated
3. Report wiki stats: page count, source count, last operation date
4. Do not overwrite existing content

### `/wiki ingest [document?]`

**Input source** (priority order):
1. Document content pasted inline in the message
2. File path provided in the message
3. Unprocessed files in `raw/inbox/` (files without `ingested: true` in frontmatter)

**Per-document process:**
1. Read the document
2. Create `wiki/sources/<slug>.md` with summary and key points
3. Update `wiki/index.md` — add entry under Sources
4. Identify all entities and concepts mentioned → update or create their pages in `wiki/entities/` and `wiki/concepts/`
5. If any content contradicts existing wiki pages, note the contradiction on both pages
6. Move file to `raw/processed/` or add `ingested: true` to frontmatter if it's a path reference
7. Log to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <Document Title>`

If multiple files are in `raw/inbox/`, ask: process all at once or one at a time?

Saved answers from `/wiki query` can also be filed as new wiki pages — the output compounds the knowledge base.

### `/wiki query <question>`

1. Read `wiki/index.md` to identify relevant pages
2. Read those pages
3. Synthesize an answer with inline citations (wiki page links)
4. Ask: "Save this as a wiki page?" — if yes, write to `wiki/queries/<slug>.md`
5. Log to `wiki/log.md`: `## [YYYY-MM-DD] query | <question (truncated)>`

### `/wiki lint`

Scan the wiki and report:

| Check | Description |
|---|---|
| **Orphan pages** | Files in `wiki/` not listed in `index.md` |
| **Missing pages** | Entities/concepts mentioned across multiple pages but with no dedicated page |
| **Contradictions** | Conflicting claims between pages |
| **Stale content** | Pages not updated since related sources were ingested |
| **Broken links** | References to non-existent pages |
| **Data gaps** | Important topics with very sparse coverage |

Output a structured report. For each issue, ask whether to fix it immediately or skip. Read `references/commands.md` for extended lint rules.

### `/wiki update`

Consistency sync between project state and wiki.

**Step 1 — Detect recent changes:**
- If git: run `git log --oneline --since="<last_wiki_log_date>"` to list recent commits
- List files modified since the last entry in `wiki/log.md`
- Scan recent conversation context for decisions, conclusions, or status changes

**Step 2 — Identify gaps:**
- Compare detected changes against wiki pages and `wiki/log.md`
- Flag: decisions made but not documented, files added but not ingested, status changes not reflected, outdated claims

**Step 3 — Update wiki:**
- Update affected pages (revise outdated claims, add new information)
- Create new pages if needed
- Update `wiki/index.md` if new pages were added

**Step 4 — Report:**
- List what was updated and what was left unchanged (with reason)

**Step 5 — Log:**
```
## [YYYY-MM-DD] update | consistency sync
Changed: <list of updated pages>
```

---

## Page Conventions

### Page Types

| Type | Path | Created by |
|---|---|---|
| Source summary | `wiki/sources/<slug>.md` | `/wiki ingest` |
| Entity | `wiki/entities/<slug>.md` | `/wiki ingest`, `/wiki update` |
| Concept | `wiki/concepts/<slug>.md` | `/wiki ingest`, `/wiki update` |
| Query | `wiki/queries/<slug>.md` | `/wiki query` (on request) |
| Overview | `wiki/overview.md` | manual or `/wiki lint` suggestion |

### Frontmatter

Every wiki page must have:

```yaml
---
title: Page Title
type: source | entity | concept | query
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []        # slugs of source pages this draws from
tags: []
---
```

### index.md Structure

```markdown
# Wiki Index — <Project Name>

_Last updated: YYYY-MM-DD — <N> pages, <M> sources_

## Sources
- [Title](sources/slug.md) — one-line summary

## Entities
- [Name](entities/slug.md) — one-line summary

## Concepts
- [Name](concepts/slug.md) — one-line summary

## Queries
- [Question?](queries/slug.md) — one-line summary
```

### log.md Structure

Append-only. One entry per operation:

```markdown
# Wiki Log — <Project Name>

## [YYYY-MM-DD] <operation> | <title>
<one-line description of what was done>
```

Valid operations: `init`, `ingest`, `query`, `lint`, `update`

The log is grep-friendly: `grep "^## \[" wiki/log.md | tail -10` returns the 10 most recent entries.

---

## Reference Files

Load on demand — do not preload all:

| File | Load when |
|---|---|
| `references/commands.md` | Extended command docs, edge cases |
| `references/setup.md` | Detailed setup flow, CLAUDE.md merge logic |
| `references/claude-md-template.md` | Generating the CLAUDE.md wiki block |
| `references/domains/research.md` | Setting up a research wiki |
| `references/domains/reading.md` | Setting up a reading/book wiki |
| `references/domains/personal.md` | Setting up a personal knowledge base |
| `references/domains/business.md` | Setting up a business/general wiki |
