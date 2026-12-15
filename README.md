# `refspace`

<img src="assets/refspace-emblem.png" alt="Refspace emblem: a minimal isometric research workspace uniting papers and graph nodes" width="240">

[![Template](https://img.shields.io/badge/GitHub-Template-1E60B8?logo=github)](https://github.com/LostDocument/refspace)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Companion](https://img.shields.io/badge/Companion-refman%20%2B%20refgraph-FACC3B?labelColor=0B1F3A)](https://github.com/LostDocument/refman)

> **An evidence-driven research & thesis workspace template** — pre-wired for [`refman`](https://github.com/LostDocument/refman) and [`refgraph`](https://github.com/LostDocument/refgraph).

`refspace` gives students and researchers a minimal, repeatable structure that connects raw academic PDFs, reading notes, synthesis matrices, problem alignment (*Gap → RQ → RO*), and LaTeX writing in one lightweight Git repository.

---

## Why `refspace`?

- **`refman`** handles reproducible PDF management (`npm install` / `uv sync` for academic papers) without committing large PDFs to Git.
- **`refgraph`** visualizes how your papers support specific challenges, research gaps, Research Questions (RQs), and Research Objectives (ROs).
- **`refspace`** removes the blank-page setup barrier by giving you a clean starter workspace where both tools work out of the box.

```mermaid
flowchart LR
    A["references/ (Raw PDFs, git-ignored)"] --> B["research/notes/<citekey>.md"]
    B --> C["01-search-protocol.md & document/references.bib"]
    B --> D["02-literature-matrix.md (Challenges & Gaps)"]
    D --> E["03-problem-alignment.md (Gap -> RQ -> RO)"]
    E --> F["00-research-canvas.md (Advisor Sign-off)"]
    E --> G["04-research-design.md (Methodology & Eval)"]
    C --> M["refman (lock / install / status)"]
    D & E & B --> GPH["refgraph (check / build / serve)"]
    F & G & C --> H["document/ (LaTeX Thesis)"]
```

---

## Quickstart

### 1. Create your repository from this template

Click **Use this template → Create a new repository** on GitHub, then clone it locally:

```bash
git clone https://github.com/<your-username>/<your-research-repo>.git
cd <your-research-repo>
```

### 2. Install `refman` and `refgraph` (optional, recommended)

- [`refman`](https://github.com/LostDocument/refman#installation) — standalone binary or `uv tool install git+https://github.com/LostDocument/refman`
- [`refgraph`](https://github.com/LostDocument/refgraph#installation) — standalone binary or `uv tool install git+https://github.com/LostDocument/refgraph`

### 3. Verify the starter workspace

This template includes one tiny placeholder entry (`smith2024example`) so you can test the full pipeline immediately:

```bash
# Generate the lockfile and check reference status
refman lock
refman status

# Check literature alignment coverage and diagnostics
refgraph check

# Build and open the interactive offline alignment graph
refgraph serve
```

When you are ready to start your real project, replace or delete the `smith2024example` placeholder across:
- `document/references.bib`
- `research/notes/smith2024example.md`
- `research/01-search-protocol.md`
- `research/02-literature-matrix.md`
- `research/03-problem-alignment.md`

---

## Repository Structure

| Path | Role | Tracked in Git? |
| --- | --- | --- |
| `references/` | Raw collected PDFs (`*.pdf` is ignored) | No (`.gitkeep` only) |
| `research/` | Evidence-driven pre-writing workspace (canvas, search protocol, reading notes, literature matrix, problem alignment, research design, advisor log) | Yes |
| `document/` | Minimal portable LaTeX starter (`main.tex`, `contents/`, `references.bib`) | Yes (`*.pdf` & build files ignored) |
| `refman.toml` | Manifest for `refman` CLI | Yes |
| `refgraph.toml` | Manifest for `refgraph` CLI (auto-inherits `refman.toml`) | Yes |
| `AGENTS.md` | Strict academic integrity & paper ingestion rules for AI assistants | Yes |
| `.github/workflows/` | Optional GitHub Actions workflow to compile `document/main.tex` | Yes |

---

## Daily Workflow

1. Drop new PDFs into `references/`.
2. Add verified BibTeX metadata to `document/references.bib` (key format: `<firstauthor><year><keyword>`).
3. Register the paper in `research/01-search-protocol.md`.
4. Copy `research/notes/_template.md` to `research/notes/<citekey>.md` and record evidence-backed notes with page numbers.
5. Update `research/02-literature-matrix.md` and refine `research/03-problem-alignment.md` if new challenges or gaps emerge.
6. Refresh your lockfile and alignment graph:
   ```bash
   refman lock --resolve
   refgraph check
   refgraph build
   ```
7. Draft your chapters in `document/contents/chapters/` using `\parencite{citekey}` and `\textcite{citekey}`.

---

## Optional Private Mirror for Paywalled PDFs

Create a **git-ignored** `.refman.local.toml` at the repository root (never commit this file):

```toml
email = "you@example.com"
mirror = "C:/Path/To/Your/Synced-Cloud-Folder/Research-PDFs"
# Or any rclone remote:
# mirror = "gdrive:Research-PDFs"
```

See the [`refman` docs](https://github.com/LostDocument/refman#optional-private-mirror-paywalled--non-doi-pdfs) for `refman push` and `refman install`.

---

## Companion Tools

- **[`refman`](https://github.com/LostDocument/refman)** — reproducible reference PDF manager (`lock`, `install`, `status`, optional private mirror).
- **[`refgraph`](https://github.com/LostDocument/refgraph)** — interactive offline alignment graph (*benang merah*), paper similarity network, and orphan-reference dashboard.

---

## License

MIT License — see [LICENSE](LICENSE).
