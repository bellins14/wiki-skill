# Domain: Reading

Configuration for reading projects — books, long-form articles, series, annotated bibliographies.

## Detection signals

- `chapters/` or `books/` directories
- Sequentially numbered markdown files (`01-`, `ch1-`, etc.)
- README mentions "book", "reading", "chapter", "annotation"
- Files named after well-known books or authors

---

## Entity types to track

| Entity | Description |
|---|---|
| Character | Person in the book (fiction) |
| Person | Real person mentioned (non-fiction) |
| Place | Location in the book |
| Organization | Company, group, institution |
| Event | Key event in the narrative or argument |
| Theme | Major thematic thread |
| Argument | A specific claim or position the author makes |

---

## Wiki structure

```
wiki/
├── index.md
├── log.md
├── overview.md          ← book summary, synthesis, personal takeaways
├── sources/             ← one page per chapter or major section
├── entities/
│   ├── characters/      ← for fiction
│   ├── people/          ← for non-fiction
│   ├── places/
│   └── organizations/
├── concepts/            ← themes, ideas, arguments
└── queries/
```

---

## Source page template (chapters)

```markdown
---
title: "Chapter <N>: <Chapter Title>"
type: source
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: [chapter]
chapter: <N>
book: "<Book Title>"
---

# Chapter <N>: <Chapter Title>

## Summary
<!-- 3-5 sentence summary -->

## Key Events / Arguments
<!-- Main things that happen or are argued in this chapter -->

## Characters / People Introduced
<!-- New entities in this chapter -->

## Themes
<!-- Thematic threads present in this chapter -->

## Notable Passages
<!-- Important quotes or moments (paraphrased — do not reproduce copyrighted text verbatim) -->

## Questions Raised
<!-- Things left unresolved or to follow up on -->
```

---

## Concept page template (themes)

```markdown
---
title: <Theme Name>
type: concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: [theme]
---

# <Theme Name>

## Description
<!-- What this theme is about -->

## How It Develops
<!-- How the theme evolves across chapters -->

## Key Moments
<!-- Links to chapter pages where this theme appears prominently -->

## Relation to Other Themes
<!-- Connections to other concept pages -->
```

---

## Suggested overview.md structure

```markdown
# Reading Notes — <Book Title>

**Author:** <Author>
**Started:** YYYY-MM-DD
**Finished:** YYYY-MM-DD (or "in progress")

## What This Book Is About
<!-- 2-3 sentence summary -->

## Main Argument / Thesis
<!-- The author's central claim -->

## Personal Takeaways
<!-- Most valuable insights for you -->

## Key Characters / People
<!-- Links to the most important entity pages -->

## Major Themes
<!-- Links to concept pages for the main themes -->

## Chapter Summary
<!-- Link list: [Chapter 1: Title](sources/ch01-title.md) -->
```
