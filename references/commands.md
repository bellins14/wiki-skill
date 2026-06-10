# Commands — Extended Documentation

Reference for edge cases, advanced usage, and implementation notes for each wiki command.

---

## `/wiki init`

### Re-initialization

When run on an existing wiki, `/wiki init` is non-destructive:
- Verifies `wiki/`, `wiki/sources/`, `wiki/entities/`, `wiki/concepts/`, `wiki/queries/` exist — creates missing ones
- Checks `wiki/index.md` and `wiki/log.md` exist — creates if missing (does not overwrite)
- Checks CLAUDE.md for the `<!-- wiki-skill:begin -->` marker:
  - Found and up to date → skip
  - Found but outdated → replace block between markers
  - Not found → append
- Reports: page count, source count, last operation date, any issues found

### Changing domain on an existing wiki

If the user explicitly requests a domain change (e.g., "switch this wiki to research mode"):
1. Read the new domain file from `references/domains/<domain>.md`
2. Update the domain comment in the CLAUDE.md wiki block
3. Do NOT restructure existing pages — only future pages follow the new templates
4. Log the domain change

---

## `/wiki ingest`

### Document types

| Type | Handling |
|---|---|
| Markdown / plain text | Read directly |
| PDF | Extract text; note images separately in the source page |
| URL (web article) | Fetch content if web search tool is available; note the URL in frontmatter |
| Code file | Summarize purpose, key functions/classes, dependencies |
| Data file (CSV, JSON) | Summarize structure, key fields, row count |
| Image | Describe content; tag any text visible in the image |

### Naming slugs

Generate slugs from the document title or filename:
- Lowercase
- Replace spaces and special chars with hyphens
- Truncate to 40 characters
- Append `-2`, `-3`, etc. on collision

Example: `"My Research Paper on LLMs (2024)"` → `my-research-paper-on-llms-2024`

### Handling contradictions

When newly ingested content contradicts an existing wiki page:
1. Note the contradiction at the **bottom** of both pages under a `## Contradictions` heading
2. Do not silently resolve it — let the human decide
3. Flag it in the ingest log entry: `[CONTRADICTION with entities/foo.md]`

### Batch ingest from `raw/inbox/`

When running `/wiki ingest` with no arguments and multiple files exist in `raw/inbox/`:
- List the files found
- Ask: "Process all at once or one at a time?"
- "All at once" → process sequentially, report a summary at the end
- "One at a time" → process the oldest file, then pause and ask if the user wants to continue

### Marking as processed

After ingesting a file from `raw/inbox/`:
- Move it to `raw/processed/<slug>/` (preserving the original filename)
- For inline content or remote URLs, note `source: inline` or `source: <url>` in the source page frontmatter

---

## `/wiki query`

### Answer format

Responses should:
- Open with a direct answer (2-3 sentences)
- Support claims with inline wiki citations: `[Entity Name](../entities/slug.md)`
- Close with a "Sources consulted" list of wiki pages used

### Saving as a wiki page

When the user agrees to save the answer:
- Slug: derive from the question (e.g., "What is the budget?" → `what-is-the-budget`)
- Type: `query`
- Add the question as the page title
- The answer becomes the page body
- List sources in frontmatter under `sources:`

### Multi-hop queries

For questions requiring synthesis across many pages:
1. Read `wiki/index.md` first to identify all candidate pages
2. Read candidates in relevance order
3. If more than 5 pages are relevant, summarize each before synthesizing
4. Be explicit about uncertainty: "The wiki does not have data on X"

---

## `/wiki lint`

### Orphan detection

An orphan page is any file in `wiki/` that:
- Is not listed in `wiki/index.md`, **AND**
- Has no inbound links from other wiki pages

Note: a page only in `index.md` but linked nowhere else is a "weak orphan" — report separately.

### Contradiction detection

Scan for contradictions by:
1. Reading all pages with `## Contradictions` sections — report unresolved ones
2. Checking for direct factual inconsistencies on the same entity across pages (e.g., different dates, different statuses)

Do not attempt to auto-resolve contradictions. Always surface them for the human.

### Stale content detection

A page is stale if:
- Its `updated` frontmatter date is older than the `created` date of a source page that references it
- Its content references a status, version, or date that appears outdated based on other pages

### Auto-fix vs. report

| Issue | Default action |
|---|---|
| Orphan pages | Report only — ask before adding to index |
| Missing entity page | Offer to create a stub page |
| Broken links | Report with suggested fix |
| Stale content | Report only — do not auto-update |
| Contradictions | Report only — never auto-resolve |

---

## `/wiki update`

### Determining the last update timestamp

Parse `wiki/log.md` for the most recent entry date:

```bash
grep "^## \[" wiki/log.md | tail -1
```

Extract the date from `## [YYYY-MM-DD]` format.

### What counts as a "change"

Changes that should trigger a wiki update:
- New files added to the project (especially in key directories)
- Git commits with substantial changes (not just style/typo fixes)
- Decisions discussed in the current conversation not yet in the wiki
- Status fields (versions, phases, owners) that have changed

Changes to ignore:
- Auto-generated files (build outputs, lock files)
- Test fixture changes
- Documentation typos

### Reporting format

```markdown
## Wiki Update — YYYY-MM-DD

### Updated
- `entities/foo.md` — revised status from "in progress" to "complete"
- `concepts/bar.md` — added section on new approach from commit abc1234

### Created
- `entities/baz.md` — new entity detected from recent work

### Skipped
- `sources/old-doc.md` — no relevant changes detected

### Not reflected (requires human review)
- Decision in conversation: "switched from X to Y" — please confirm before I update
```

### Conversation-sourced updates

When the current conversation contains decisions, conclusions, or status changes not in the wiki, surface them explicitly:

> "I noticed we decided to use approach X in this session. Should I add this to the wiki?"

Do not silently add conversation content — always confirm with the user first.
