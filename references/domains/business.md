# Domain: Business (Default)

Configuration for business, software, and general projects. This is the default domain when no other domain is detected.

## Detection signals

- Software projects (package.json, pyproject.toml, Cargo.toml, etc.)
- Business documents, strategies, specs
- Anything not matching research, reading, or personal domains

---

## Entity types to track

| Entity | Description |
|---|---|
| Person | Team members, stakeholders, contacts |
| Organization | Companies, clients, partners, competitors |
| Product | Software products, features, services |
| Decision | Architectural or strategic decisions made |
| Requirement | Functional or non-functional requirements |
| Dependency | External libraries, services, systems |
| Meeting | Key meetings and their outcomes |

---

## Wiki structure

```
wiki/
├── index.md
├── log.md
├── overview.md          ← project overview and current status
├── sources/             ← meeting notes, documents, specs, articles
├── entities/
│   ├── people/
│   ├── organizations/
│   ├── products/
│   └── decisions/       ← ADR-style decision records
├── concepts/            ← technical patterns, domain terms, frameworks
└── queries/
```

---

## Source page template (meeting notes / document)

```markdown
---
title: <Document / Meeting Title>
type: source
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
date: YYYY-MM-DD
participants: []
---

# <Document / Meeting Title>

## Summary
<!-- 3-5 sentence summary -->

## Key Points
<!-- Main information or decisions from this document/meeting -->

## Action Items
<!-- Tasks or next steps identified -->

## Decisions Made
<!-- Any decisions that should be tracked in wiki/entities/decisions/ -->

## Open Questions
<!-- Unresolved items -->
```

---

## Entity page template (decisions)

```markdown
---
title: "Decision: <Short Title>"
type: entity
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: [decision]
status: proposed | accepted | superseded | deprecated
---

# Decision: <Short Title>

## Context
<!-- What situation led to this decision -->

## Decision
<!-- What was decided -->

## Rationale
<!-- Why this choice was made -->

## Alternatives Considered
<!-- Other options that were evaluated -->

## Consequences
<!-- Expected outcomes and trade-offs -->

## Status History
<!-- When status changed and why -->
```

---

## Concept page template (technical terms)

```markdown
---
title: <Term / Pattern>
type: concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---

# <Term / Pattern>

## Definition
<!-- Clear definition in the context of this project -->

## Usage in This Project
<!-- How and where this is used -->

## Related Decisions
<!-- Links to decision pages that involve this concept -->

## External References
<!-- Links to relevant external documentation -->
```

---

## Suggested overview.md structure

```markdown
# Project Overview — <Project Name>

_Updated: YYYY-MM-DD_

## What This Is
<!-- 2-3 sentence description -->

## Current Status
<!-- Where the project stands right now -->

## Key People
<!-- Links to important person pages -->

## Architecture / Stack
<!-- High-level technical overview with links to concept pages -->

## Recent Decisions
<!-- Links to the last 3-5 decision pages -->

## Open Questions
<!-- Things that need to be resolved -->
```
