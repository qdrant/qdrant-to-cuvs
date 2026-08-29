# Report 4 — The extra links, and why this is the hard one

**[→ Open the full visual report: `index.html`](index.html)** · Score **21**/25 · hardest task in
the set

Qdrant does not build one HNSW graph per segment. It builds one, then builds small extra graphs
over payload-correlated subsets and merges their links in. That trick is what makes filtered search
fast, it is specific to Qdrant, and it is structurally incompatible with how CAGRA works.

## The problem it solves

1M points, `filter: tenant_id = 42` matching 3,000 of them. A graph search that only accepts
matching nodes now navigates a graph where 99.7% of edges lead somewhere unusable; the induced
subgraph on the matches is almost certainly disconnected. Qdrant's answer: at *build* time, build a
small HNSW over each payload block and merge its links into the main graph, so the filtered
subgraph is connected by construction. See [filterable HNSW](https://qdrant.tech/articles/filterable-hnsw/).

**cuVS's filtering is a different mechanism entirely** — a bitset applied at *search* time
(`cuvsCagraSearchFiltered`). The graph is unchanged; candidates that fail the filter are discarded
during traversal. It works because CAGRA explores from many seeds in parallel and can afford the
waste. There is no cuVS API for Task 4, and no reason there would be.

## What Qdrant does today, and why each part is a problem

| Step | What it does | Why it matters here |
|---|---|---|
| Measure main-graph connectivity | Samples 3× at a percolation threshold derived from measured average level-0 degree | Calibrated against a graph that no longer exists |
| Enumerate blocks | `for_each_payload_block` per indexed field | Data-dependent and unbounded — one block per tenant |
| Skip large blocks | above `N / avg_degree × 4` | Cheap to reproduce |
| Skip small blocks | below `full_scan_threshold / 4` | The only thing keeping block count finite. Survivors are still small in GPU terms |
| Skip well-connected blocks | Samples connectivity in the *current* graph | **Sequential and adaptive** — block *k*'s skip depends on links merged by blocks 1..*k−1*. Batching gives this up |
| Build and merge | Fresh `GraphLayersBuilder` over the block, then `merge_from_other` | The merge *appends* links, so a level-0 list can exceed `m0`. Qdrant's format tolerates this; fixed-degree does not |

## Why CAGRA is the wrong tool for this shape

CAGRA is built for one build over millions of rows, where launch overhead is a rounding error.
Task 4 asks for hundreds to thousands of builds of a few thousand rows each — gather a scattered
sub-matrix, transfer, build, copy back, remap — and the small builds degrade: `check_graph_degree()`
silently clamps `intermediate_graph_degree` to `dataset_size - 1` and reduces `graph_degree` to
match. The parameter mapping validated in Task 2 for million-row datasets does not carry to
thousand-row blocks.

## The uncomfortable comparison with the Vulkan path

Qdrant's **existing** GPU indexing supports payload links — `build_filtered_graph_on_gpu` runs the
same per-block flow on GPU, because the Vulkan implementation is an *HNSW insertion kernel* with a
condition checker. CAGRA is a different algorithm that produces an HNSW-shaped artefact, so on this
capability, moving from Vulkan to cuVS is a **step backwards** unless Task 4 is solved.

If a cuVS path ships without payload links and only gets benchmarked on unfiltered search, it will
look better than it is — filter-heavy multi-tenant workloads are a large share of real deployments.
**The comparison benchmark must include filtered queries.**

## The three ways forward

| Option | Assessment |
|---|---|
| **A · Per-block CAGRA builds** | High effort, low expected payoff. Adaptive skip logic has to be reworked, per-block parameters re-derived, and the workload shape is the one CAGRA is worst at. Worth a measurement, not a commitment |
| **B · Skip extra links, rely on ACORN** | Plausible; changes user-visible behaviour. ACORN exists in Qdrant (`search_on_level_acorn`) but is opt-in, off by default, and gated on a 0.4 selectivity threshold |
| **C · Hybrid — main graph on GPU, payload links on CPU** | **Recommended default.** Nothing new to invent. GPU wins where it wins, existing code keeps working, no semantics change |

C is not a cop-out. Its one real objection — the payload-block builder searches the *main* graph to
place its links, so it needs the CAGRA graph to be a usable HNSW graph first — is exactly what
Task 3 has to deliver anyway. If Task 3 succeeds, C works with no additional research. If Task 3
fails, A was never going to work either.

The second objection is Amdahl's law: **what fraction of build time is the payload-link phase?**
Nobody has that number yet, and everything about this task's priority follows from it. Measure it
in P0/P1, before investing in option A.
