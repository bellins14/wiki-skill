# Domain: Research

Configuration for research projects (papers, experiments, literature reviews, ML projects).

## Detection signals

- `.ipynb` files present
- `papers/`, `notebooks/`, `references/`, `experiments/` directories
- `.bib` files
- README mentions "research", "paper", "experiment", "dataset", "model"

---

## Entity types to track

| Entity | Description | Example |
|---|---|---|
| Paper | Academic publication | "Attention Is All You Need" |
| Author | Researcher / contributor | "Vaswani et al." |
| Dataset | Data used in experiments | "CIFAR-10" |
| Model | ML model or architecture | "BERT-base" |
| Method | Algorithm or technique | "Self-attention" |
| Experiment | A specific run or trial | "Baseline experiment v1" |
| Finding | A key result or conclusion | "Model achieves 94% accuracy" |

---

## Wiki structure

```
wiki/
├── index.md
├── log.md
├── overview.md          ← research thesis / main synthesis
├── sources/             ← one page per paper/article/report
├── entities/
│   ├── papers/          ← paper summary pages
│   ├── authors/
│   ├── datasets/
│   └── models/
├── concepts/            ← technical terms, methods, frameworks
└── queries/             ← saved research questions and answers
```

---

## Source page template (papers)

```markdown
---
title: <Paper Title>
type: source
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: [paper]
authors: []
year: YYYY
venue: ""
doi: ""
---

# <Paper Title>

## Summary
<!-- 3-5 sentence summary of the paper's contribution -->

## Key Contributions
- 

## Methodology
<!-- Brief description of approach -->

## Results
<!-- Main quantitative or qualitative results -->

## Relevance to This Project
<!-- Why this paper matters for the current research -->

## Limitations
<!-- Noted weaknesses or caveats -->

## Cross-references
<!-- Links to related wiki pages -->
```

---

## Concept page template

```markdown
---
title: <Concept Name>
type: concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---

# <Concept Name>

## Definition
<!-- Clear, concise definition -->

## How It's Used Here
<!-- Specific to this research project -->

## Related Concepts
<!-- Links to related wiki pages -->

## Key Papers
<!-- Links to source pages that define or use this concept -->
```

---

## Suggested initial overview.md structure

```markdown
# Research Overview — <Project Name>

## Research Question
<!-- The central question this project addresses -->

## Current Thesis
<!-- Working hypothesis or position, updated as research progresses -->

## Key Findings So Far
<!-- Bullet list of the most important conclusions reached -->

## Open Questions
<!-- Things still to investigate -->

## Related Work
<!-- Pointers to the most important source pages -->
```
