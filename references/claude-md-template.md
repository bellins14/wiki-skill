# CLAUDE.md Template

The following block is appended verbatim to the project's CLAUDE.md during `/wiki init`.
Replace placeholder values (in `<angle brackets>`) with actual detected values before appending.

---

```markdown

<!-- wiki-skill:begin -->
## Wiki System

This project uses the [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). Claude maintains a persistent knowledge base in `wiki/`.

<!-- project: <project-name> -->
<!-- domain: <domain> -->
<!-- language: <language> -->
<!-- wiki-skill-version: 1.0 -->

### Directory Structure

| Path | Purpose |
|---|---|
| `wiki/index.md` | Page catalog — **read this first** before answering project questions |
| `wiki/log.md` | Append-only operation log |
| `wiki/sources/` | One summary page per ingested document |
| `wiki/entities/` | People, projects, products, places |
| `wiki/concepts/` | Ideas, themes, technical terms |
| `wiki/queries/` | Saved answers to important questions |
| `raw/inbox/` | Drop new documents here for ingestion |
| `raw/processed/` | Already-ingested documents |

### Claude's Responsibilities

- **Before answering complex project questions**: check `wiki/index.md` first, then read relevant pages
- **After any significant decision or status change**: update the relevant wiki pages
- **After adding new files**: check if they should be ingested into the wiki
- **Always**: append to `wiki/log.md` with format `## [YYYY-MM-DD] <op> | <title>`

### Commands

| Command | Description |
|---|---|
| `/wiki init` | Initialize or re-initialize wiki |
| `/wiki ingest [doc?]` | Ingest document(s) from inline, file path, or `raw/inbox/` |
| `/wiki query <question>` | Query wiki with citations |
| `/wiki lint` | Health check: orphans, contradictions, gaps |
| `/wiki update` | Sync wiki with current project state |

### Page Frontmatter

All wiki pages must include:
```yaml
---
title: Page Title
type: source | entity | concept | query
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---
```

### Log Format

```markdown
## [YYYY-MM-DD] <operation> | <title>
<one-line description>
```

Valid operations: `init`, `ingest`, `query`, `lint`, `update`
<!-- wiki-skill:end -->
```

---

## Notes for the skill

- Replace `<project-name>`, `<domain>`, `<language>` with actual detected values before appending
- The HTML comments on lines starting with `<!-- project:`, `<!-- domain:`, etc. are machine-readable — used by `/wiki init` re-run to detect outdated blocks
- Do not alter the `<!-- wiki-skill:begin -->` and `<!-- wiki-skill:end -->` markers — they are used for idempotent updates
- The fenced code block inside the template (for frontmatter and log format) must use triple backticks — ensure they are not accidentally escaped when writing to disk
