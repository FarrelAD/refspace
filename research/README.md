# Research Workspace (`research/`)

This directory is the **evidence-driven pre-writing knowledge base** for your research project or thesis. Every claim, research gap, Research Question (RQ), Research Objective (RO), and methodology choice in [`document/`](../document) should trace back to verified literature recorded here and in [`document/references.bib`](../document/references.bib).

---

## Research-to-Thesis Pipeline

```mermaid
flowchart LR
    A["references/ (Raw PDFs)"] --> B["research/notes/ (Reading Cards)"]
    B --> C["01-search-protocol.md & document/references.bib"]
    B --> D["02-literature-matrix.md (Challenges & Gaps)"]
    D --> E["03-problem-alignment.md (Gap -> RQ -> RO)"]
    E --> F["00-research-canvas.md (Advisor Sign-off)"]
    E --> G["04-research-design.md (Methodology & Eval)"]
    F --> H["document/main.tex"]
    G --> H
    C --> H
```

---

## File Guide

| File | Purpose | Feeds Into |
| --- | --- | --- |
| [`00-research-canvas.md`](00-research-canvas.md) | 1-page Heilmeier Catechism + PICOC scoping for advisor sign-off | Abstract / Introduction |
| [`01-search-protocol.md`](01-search-protocol.md) | Databases, search strings, inclusion/exclusion rules, and Master Reference Catalog | Methodology / Literature Review |
| [`02-literature-matrix.md`](02-literature-matrix.md) | Concept-centric synthesis matrix, recurring challenges, and confirmed research gaps | Introduction & Literature Review |
| [`03-problem-alignment.md`](03-problem-alignment.md) | Macro gap typology and 1-to-1 `Gap → RQ → RO → Method → Metrics` alignment matrix | Introduction & `refgraph` |
| [`04-research-design.md`](04-research-design.md) | Research methodology blueprint, scope boundaries, and evaluation plan | Methodology |
| [`notes/`](notes/) | One structured reading card per paper (`notes/<citekey>.md`) using [`notes/_template.md`](notes/_template.md) | `02-literature-matrix.md` & `refgraph` |
| [`advisor-log.md`](advisor-log.md) | Supervisor meeting notes, feedback, action items, and locked decisions | All chapters |

---

## Phase Checklist

- [x] **Phase 0 — Workspace Setup**: `refman.toml`, `refgraph.toml`, `research/` templates, `document/` LaTeX starter, and `AGENTS.md`.
- [ ] **Phase 1 — Literature Collection & Screening**: Remove `smith2024example` placeholder and collect real papers into `references/` using `01-search-protocol.md`.
- [ ] **Phase 2 — Reading & Concept-Centric Synthesis**: Create `research/notes/<citekey>.md` for every PDF, add verified entries to `document/references.bib`, and populate `02-literature-matrix.md`.
- [ ] **Phase 3 — Narrow Angle & Lock Problem Alignment**: Finalize `00-research-canvas.md` and `03-problem-alignment.md`, verify with `refgraph check` / `refgraph serve`, and confirm with your advisor (`advisor-log.md`).
- [ ] **Phase 4 — Methodology & Execution**: Finalize `04-research-design.md`, execute experiments/artifact development, and collect evaluation data.
- [ ] **Phase 5 — Drafting & Verification**: Update `document/contents/metadata.tex`, write chapters in `document/contents/chapters/`, and compile `document/main.tex`.

---

## Workflow When Adding a New Paper

1. Drop the PDF into `references/`.
2. Add its verified BibTeX entry to [`document/references.bib`](../document/references.bib) using key format `<firstauthor><year><keyword>` (lowercase).
3. Register the paper in [`01-search-protocol.md`](01-search-protocol.md).
4. Copy [`notes/_template.md`](notes/_template.md) to `research/notes/<citekey>.md` and extract evidence-backed notes.
5. Add a row to [`02-literature-matrix.md`](02-literature-matrix.md) and update [`03-problem-alignment.md`](03-problem-alignment.md) if new gaps emerge.
6. Run `refman lock --resolve` and `refgraph check` (or `refgraph build`).
