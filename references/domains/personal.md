# Domain: Personal

Configuration for personal knowledge bases — journals, goals, self-improvement, health tracking, life management.

## Detection signals

- `journal/`, `diary/`, `goals/`, `habits/` directories
- README uses first-person voice ("my", "I", "tracking")
- Files named with dates (e.g., `2024-01-15.md`)
- Topics: health, fitness, productivity, learning, relationships

---

## Entity types to track

| Entity | Description |
|---|---|
| Goal | A specific objective being pursued |
| Habit | A recurring behavior being tracked |
| Person | Important people in your life |
| Project | Personal side projects |
| Resource | Books, courses, tools that are useful |
| Reflection | A significant insight or lesson |

---

## Wiki structure

```
wiki/
├── index.md
├── log.md
├── overview.md          ← current life overview / dashboard
├── sources/             ← journal entries, articles, notes
├── entities/
│   ├── goals/
│   ├── habits/
│   ├── people/
│   └── projects/
├── concepts/            ← principles, frameworks, mental models
└── queries/
```

---

## Source page template (journal entry)

```markdown
---
title: "Journal — YYYY-MM-DD"
type: source
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: [journal]
mood: ""
---

# Journal — YYYY-MM-DD

## Summary
<!-- 2-3 sentence summary of the entry -->

## Key Themes
<!-- What this entry was mainly about -->

## Decisions Made
<!-- Any significant decisions noted in this entry -->

## Insights
<!-- Meaningful realizations or lessons -->

## Cross-references
<!-- Links to goals, habits, or people this entry touches -->
```

---

## Entity page template (goals)

```markdown
---
title: <Goal Name>
type: entity
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: [goal]
status: active | paused | completed | abandoned
target_date: YYYY-MM-DD
---

# <Goal Name>

## Description
<!-- What this goal is and why it matters -->

## Current Status
<!-- Where things stand right now -->

## Progress Log
<!-- Brief chronological updates -->

## Related Habits
<!-- Habits that support this goal -->

## Reflections
<!-- Insights gained while pursuing this goal -->
```

---

## Suggested overview.md structure

```markdown
# Personal Wiki — <Your Name>

_Updated: YYYY-MM-DD_

## Active Goals
<!-- Links to goal pages with one-line status -->

## Current Focus
<!-- What you're prioritizing right now -->

## Active Habits
<!-- Links to habit pages -->

## Recent Insights
<!-- 3-5 bullet points from recent journal entries -->

## People
<!-- Links to important person pages -->
```

---

## Privacy note

The `wiki/` directory and `raw/` directory may contain sensitive personal information. Consider adding both to `.gitignore` if this is a public or shared repository:

```gitignore
wiki/
raw/
```
