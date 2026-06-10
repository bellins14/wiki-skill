# Setup — Detailed Flow

Reference for the auto-setup process run during `/wiki init` and on first skill trigger.

---

## Context scanning order

Read files in this order. Stop scanning when you have: project name, domain, and language.

```
1. CLAUDE.md / claude.md         → project name, existing instructions
2. README.md                     → description, domain cues, language
3. package.json                  → name field, description
4. pyproject.toml                → [project].name, description
5. Cargo.toml                    → [package].name, description
6. go.mod                        → module name
7. .git/config                   → remote URL (extract repo name as fallback)
8. Root directory listing        → infer domain from file/directory names
```

If none of these files exist or yield usable context, ask one question (see below).

---

## Domain detection decision tree

```
Does the project have any of:
  .ipynb files, papers/ dir, .bib files, notebooks/ dir, references/ dir?
    → domain: research

Does the project have any of:
  chapters/ dir, books/ dir, book-like numbered .md files?
    → domain: reading

Does the project have any of:
  journal/ dir, diary/ dir, goals/ dir, personal tone in README?
    → domain: personal

Otherwise:
    → domain: business  (default)
```

Read `references/domains/<domain>.md` after detection.

---

## Initial file templates

### wiki/index.md

```markdown
---
project: <project-name>
domain: <domain>
created: <YYYY-MM-DD>
pages: 0
sources: 0
---

# Wiki Index — <Project Name>

_Last updated: <YYYY-MM-DD> — 0 pages, 0 sources_

## Sources
<!-- ingest documents to populate this section -->

## Entities
<!-- entities are created automatically during ingest -->

## Concepts
<!-- concepts are created automatically during ingest -->

## Queries
<!-- saved query answers appear here -->
```

### wiki/log.md

```markdown
# Wiki Log — <Project Name>

<!-- append-only. format: ## [YYYY-MM-DD] <operation> | <title> -->
<!-- grep-friendly: grep "^## \[" wiki/log.md | tail -10 -->

## [<YYYY-MM-DD>] init | <project-name>
Setup: domain=<domain>, language=<language>
```

---

## CLAUDE.md merge logic

### Checking for existing wiki block

Search the file for the marker:
```
<!-- wiki-skill:begin -->
```

- **Found** → extract content between `<!-- wiki-skill:begin -->` and `<!-- wiki-skill:end -->`
  - If content matches current template version: no action needed
  - If outdated: replace the block in-place (preserve surrounding content)
- **Not found** → append the block at the end of the file

### Running `claude init`

When CLAUDE.md does not exist:
1. Run `claude init` in the project root
2. Verify CLAUDE.md was created
3. If `claude init` fails or is unavailable, create a minimal CLAUDE.md:

```markdown
# <Project Name>

<One-line project description inferred from README or package.json>

## Development Setup

<!-- Add setup instructions here -->
```

Then proceed to append the wiki block.

### Appending

Always add a blank line before the wiki block if the file does not end with one. Never modify content above the `<!-- wiki-skill:begin -->` marker.

---

## Single fallback question

If context scanning yields nothing useful, ask:

> "I couldn't detect the project context automatically. What's this project about? (press Enter to skip and use defaults)"

- If answered: use the response to infer domain and project name
- If skipped / empty: use `project-name = <directory-name>`, `domain = business`, `language = English`

Never ask more than one question during setup. Never ask about individual preferences (page format, tag style, etc.) — use sensible defaults and let the user customize via CLAUDE.md edits later.
