# Intelli-Credit — Codebase Documentation

`intelli-credit.pdf` (70 pages) documents the whole platform: architecture,
every module, the decision rules, data contracts, the A2A API, and the known
rough edges.

## Rebuilding

Needs a LaTeX distribution (MiKTeX or TeX Live) with tikz, pgfplots, listings,
tcolorbox, booktabs.

```bash
cd docs
pdflatex -interaction=nonstopmode intelli-credit.tex
pdflatex -interaction=nonstopmode intelli-credit.tex   # second pass for the TOC
```

## Layout

| File | Chapters |
|------|----------|
| `intelli-credit.tex` | preamble, styling, title page |
| `parts/01-orientation.tex` | what it is, running it, repo map, architecture |
| `parts/02-pipeline.tex` | the Streamlit wizard, classification, ingestion, cross-reference, research |
| `parts/03-scoring.tex` | the scoring agent and the CAM generator |
| `parts/04-engines.tex` | risk engine, ML model, stress testing, trends, live data, lakehouse, Indian context |
| `parts/05-interfaces.tex` | dashboards and the A2A protocol server |
| `parts/06-reference.tex` | data contracts, env vars, prompts, demo data, rough edges, file index, glossary |
