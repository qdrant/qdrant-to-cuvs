# Complexity reports — Qdrant × cuVS external indexing

An analysis of the five sub-tasks in [`tasks/intro.md`](../tasks/intro.md): what each one
actually requires, how hard it is, and why — written so that someone who knows Qdrant but not
cuVS, cuVS but not Qdrant, or neither, can follow it.

**These reports change no code.** They are a read of the two upstream codebases:

| Project | Revision | Version | License |
|---|---|---|---|
| `qdrant/qdrant` | `74f3e85` | 1.19.0 | Apache-2.0 |
| `rapidsai/cuvs` | `0dd9693` | 26.10.00 | Apache-2.0 |

Every claim is traceable to a file in one of those trees; paths and line numbers are cited
inline in each report.

## Reading them

The reports are HTML pages with inline SVG diagrams. Three ways to read them rendered:

- **GitHub Pages** — <https://qdrant.github.io/qdrant-to-cuvs/> once Pages is enabled
  (Settings → Pages → Source: *GitHub Actions*; `.github/workflows/pages.yml` does the rest).
- **No setup at all** — githack serves the raw files with the right MIME types:
  <https://raw.githack.com/qdrant/qdrant-to-cuvs/master/reports/index.html>
  (swap `master` for a branch name to preview before merge).
- **Locally** — `git clone` and open `reports/index.html`; everything is self-contained,
  no CDN and no web fonts.

The Markdown summary in each folder is the version that renders directly on GitHub.

## Read in this order

| # | Report | Score | One line |
|---|---|---|---|
| 0 | [Overview](00-overview/README.md) | — | The whole picture, the dashboard, the sequencing, the glossary |
| 1 | [Vectors in](01-vector-conversion/README.md) | **13**/25 | Wide but knowable. Start here — everything else depends on it |
| 2 | [Parameters](02-parameter-conversion/README.md) | **13**/25 | ~40 lines of code, weeks of benchmarking |
| 3 | [Graph out](03-graph-conversion/README.md) | **16**/25 | The pivotal task. A flat graph has no hierarchy |
| 4 | [Payload links](04-payload-links/README.md) | **21**/25 | Structurally incompatible with CAGRA. Defer it, on the record |
| 5 | [Integration](05-qdrant-integration/README.md) | **20**/25 | Nothing clever, everything wide. Build system + packaging |
| 6 | [What we have to leave out](06-exclusions/README.md) | 21 items | Cross-cutting: every incompatibility, tiered. The spec for the eligibility gate |

Table links go to the Markdown summaries so they render here on GitHub. The full illustrated
report is `index.html` in the same folder; the shared stylesheet lives in
[`assets/report.css`](assets/report.css).

## Scoring

Every task is scored 1–5 on five axes, 25 max. Totals are less informative than shape:

- **conceptual** — how much of both systems you must hold in your head
- **volume** — how much code
- **unknowns** — how much can only be settled by measurement
- **blast radius** — how much of Qdrant it touches
- **ops burden** — what it does to how Qdrant builds, ships and runs

Task 2 scores the same total as Task 1 and is a completely different kind of work: Task 1 can be
scheduled, Task 2 can only be measured.

## The three conclusions that matter

1. **Neither hard problem starts from a blank page.** cuVS already ships an HNSW→CAGRA parameter
   mapping (`cagra::index_params::from_hnsw_params`) and an HNSW hierarchy synthesiser
   (`hnsw::from_cagra`, `hierarchy = CPU|GPU`). Both are documented as approximate and neither
   targets Qdrant's format — but they are reference implementations, not blank pages.

2. **Do the cheapest experiment before committing.** Offline, outside Qdrant: dump one segment,
   build CAGRA, write the graph into `links_compressed.bin`, reopen the segment, measure recall.
   That slice of Tasks 1–3 answers the question that can kill the project — *does Qdrant's
   single-entry greedy search work on a flat CAGRA graph?* — in days rather than months.

3. **The cuVS path is an accelerator, not a replacement.** Report 6 catalogues 21 distinct
   incompatibilities and degradations — 7 of them structural, 6 of them silent quality regressions
   rather than errors. None blocks the project. Together they mean the CPU builder stays, and every
   exclusion must route to it and log rather than failing the optimization.

4. **Task 4 is worth about as much as Tasks 1–3 combined, and the task text already offers two
   ways to skip it.** Ship "main graph on GPU, payload links on CPU" and revisit later. The one
   thing not to do is drop payload links silently and benchmark only unfiltered queries — the
   existing Vulkan GPU path *does* support them, so a cuVS path without them is a regression on
   filter-heavy workloads.
