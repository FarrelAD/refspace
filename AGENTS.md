# AGENTS.md — Research & Writing Guidelines

This repository is an evidence-driven research and thesis workspace powered by [`refman`](https://github.com/LostDocument/refman) and [`refgraph`](https://github.com/LostDocument/refgraph). All AI agents assisting in this workspace MUST follow these rules strictly.

---

## 1. Repository Structure

| Path | Role | Tracked in Git? |
| --- | --- | --- |
| `references/` | Raw collected academic PDFs | No (`*.pdf` is in `.gitignore`) |
| `research/` | Evidence-driven pre-writing knowledge base (canvas, search protocol, reading notes, literature matrix, problem alignment, research design, advisor log) | Yes |
| `document/` | LaTeX source (`main.tex`, `contents/`, `references.bib`) | Yes (`*.pdf` & build artifacts ignored) |
| `refman.toml` / `references.lock.json` | Manifest & lockfile for `refman` CLI | Yes |
| `refgraph.toml` | Manifest for `refgraph` CLI (auto-inherits `refman.toml`) | Yes |

---

## 2. Academic Integrity & Zero-Hallucination Rules (STRICT)

1. **Never fabricate citations, authors, publication years, statistics, sample sizes, or DOIs.**
2. Every citation used in `document/**/*.tex` MUST:
   - Exist as a verified entry in `document/references.bib`, AND
   - Be backed by a verified reading note in `research/notes/<citekey>.md` extracted directly from the actual source PDF (or verified scholarly source).
3. Every empirical claim, statistic, or problem statement in the introduction and literature review must trace to verified evidence in `research/02-literature-matrix.md` — never state ungrounded assumptions as facts.
4. If a PDF is image-based (no extractable text), inspect it visually rather than guessing metadata or findings.

---

## 3. Paper Ingestion Workflow

Whenever new PDF(s) are added to `references/`:

1. **Verify metadata** directly from the PDF (exact title, authors, year, venue, volume/issue/pages, DOI).
2. **Add BibTeX entry** to `document/references.bib` using lowercase key format `<firstauthor><year><keyword>` (e.g., `smith2024offline`).
3. **Register in catalog**: Add a row to `research/01-search-protocol.md` (Master Reference Catalog) so Git tracks what exists in `references/`.
4. **Create reading note**: Copy `research/notes/_template.md` to `research/notes/<citekey>.md` and fill in verified findings with page numbers. Keep the exact bullet labels (`- **Paper Type**:`, `- **Geographic / Domain Context**:`, `- **Themes Supported**:`, `- **Claims We Can Cite This Paper For**:`, `- **Critical Reflection / Gap Trigger**:`) so `refgraph` can parse them automatically.
5. **Update synthesis**: Add a row to `research/02-literature-matrix.md` and refine recurring challenges, confirmed gaps, or `research/03-problem-alignment.md` if new evidence emerges.
6. **Refresh lockfile & alignment graph (optional)**: Run `refman lock --resolve` to update `references.lock.json`, then run `refgraph check` / `refgraph build` to audit coverage and orphan references.

---

## 4. Writing & Citation Conventions

- Keep prose objective, formal, and grounded in cited evidence.
- Use `biblatex` APA citation commands consistently:
  - Parenthetical citation: `\parencite{citekey}` → `(Smith et al., 2024)`
  - Narrative citation: `\textcite{citekey}` → `Smith et al. (2024)`
- Maintain clear logical alignment (*Gap → RQ → RO → Method → Evaluation Metrics*) across every chapter.

---

## 5. LaTeX Build & Maintenance Rules

- Never delete `document/references.bib` or add `bib` to `$clean_ext` in `document/.latexmkrc`.
- Keep shared project metadata (title, author, institution, advisor, year) solely in `document/contents/metadata.tex`.
- Build command (run inside `document/`): `latexmk` (or `latexmk main.tex`).
- Verify zero LaTeX/Biber errors and zero undefined citation warnings before committing LaTeX changes.
