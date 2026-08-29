# Report 2 — Translating HNSW parameters to CAGRA

**[→ Open the full visual report: `index.html`](index.html)** · Score **13**/25 · same total as
Task 1, completely different shape

The smallest piece of code in the project and one of the two riskiest items in it. NVIDIA already
wrote the function — `cagra::index_params::from_hnsw_params(shape, M, ef_construction, heuristic,
metric)`, exposed in C as `cuvsCagraIndexParamsFromHnswParams`. It is four lines, and its own
documentation says the results will not match.

## The two heuristics, verbatim from `cuvs/cpp/src/neighbors/cagra.cpp:47`

```
SIMILAR_SEARCH_PERFORMANCE:  graph_degree = 2 + M * 2 / 3
                             intermediate = M + M * ef_construction / 256

SAME_GRAPH_FOOTPRINT:        graph_degree = M * 2
                             intermediate = M * 3

both:                        build_quality = ef_construction / 16
                             then NN-descent (< 1M rows) or IVF-PQ (>= 1M rows)
```

## What that produces

| Qdrant `m` | `m0` | SIMILAR `graph_degree` | SIMILAR intermediate (efc 200) | FOOTPRINT `graph_degree` | FOOTPRINT intermediate |
|--:|--:|--:|--:|--:|--:|
| 8 | 16 | 7 | 14 | 16 | 24 |
| 16 | 32 | 12 | 28 | 32 | 48 |
| 32 | 64 | 23 | 57 | 64 | 96 |
| 64 | 128 | 44 | 114 | 128 | 192 |

Note that "similar search performance" produces *substantially fewer* edges per node than HNSW's
nominal `m0` — a fixed-degree pruned graph does more with each edge than a variable-degree one
where many nodes never fill their quota.

## Three gotchas

1. **Integer truncation.** `2 + M*2/3` is C++ integer arithmetic — `m=16` gives 12, not 12.67.
2. **`build_quality = ef_construction / 16`.** Qdrant defaults land at 6–12, inside cuVS's
   "below 20 is practical" guidance. A user setting `ef_construct = 512` gets 32, off the end of
   the useful range. Clamping means Qdrant silently stops honouring a user knob.
3. **Degrees get rewritten under you.** NN-descent rounds degrees up to a multiple of 32
   (`align32::roundUp`), and `check_graph_degree()` silently clamps both degrees when the dataset
   is smaller than the requested degree — which matters a lot for Task 4's small payload blocks.

## Why this costs weeks despite being 40 lines

"Similar performance" is a **curve**, not a number. cuVS's header says the two indexes "will NOT
produce the same recalls and QPS for the same parameter `ef` … However, the Recall-QPS curves
should be similar (i.e. the points are just shifted along the curve)." So the acceptance test is
curve-against-curve across a matrix that multiplies out fast: 4 dimensionalities × 3 dataset sizes
× 2 metrics × 3 `m` × 3 `ef_construct` × 3 data characters ≈ **648 index builds**, each needing a
recall/QPS sweep and a CPU baseline built alongside.

That is not a reason to panic — the matrix is embarrassingly parallel and unattended. It *is* a
reason to build the harness first, and to not treat "the function compiles" as done.

## Decisions someone has to make

- Which heuristic is the default — matched search behaviour, or matched file size?
- Is one global formula enough, or must the mapping depend on dimensionality and `n_rows`?
  (cuVS's own `graph_build_heuristic` branches on `n_rows < 1e6`, so the honest prior is "no".)
- Pin the mapping in Qdrant's tree, or delegate to cuVS and accept that a library upgrade re-tunes
  every user's index? **Prefer pinning.**
- What tolerance counts as "similar"? Until that number exists, the task has no completion
  condition.
