# Report 0 — Overview

**[→ Open the full visual report: `index.html`](index.html)**

The framing that makes this project tractable: cuVS is not embedded in Qdrant. It takes over one
step of segment optimization — building the HNSW graph — and hands back four arrays.

## Complexity dashboard

| Task | conceptual | volume | unknowns | blast radius | ops | **total** |
|---|--:|--:|--:|--:|--:|--:|
| 1 · Vectors in | 3 | 3 | 2 | 2 | 3 | **13** |
| 2 · Parameters | 4 | 1 | 5 | 2 | 1 | **13** |
| 3 · Graph out | 4 | 3 | 4 | 3 | 2 | **16** |
| 4 · Payload links | 5 | 4 | 5 | 4 | 3 | **21** |
| 5 · Integration | 3 | 4 | 3 | 5 | 5 | **20** |

## Five structural mismatches

| | Qdrant | cuVS / CAGRA | Severity |
|---|---|---|---|
| Graph shape | hierarchical, variable degree (`m` / `m0`) | flat, fixed `graph_degree` | high — Task 3 must invent the hierarchy |
| Search entry | one entry point, greedy descent | many random seeds, no entry point | high — untested combination |
| Storage layout | 26 storage variants × 24 quantized variants | one row-major matrix, 4 dtypes | medium — short happy path, long tail |
| Filtering | extra links baked into the graph at build time | a search-time bitset | **critical** — Task 4, no clean answer |
| Parameters | `m`, `ef_construct` (user-facing) | degrees + build algo + quality | medium — cuVS ships a mapping, explicitly approximate |

## What already exists

**Qdrant side.** `GraphLayersBuilder::add_new_point(id, links_by_level)` accepts a pre-computed
graph. `serialize_graph_links` handles all the bit-packing. A full GPU plumbing layer (device
manager, resource permits, `--features=gpu`, GPU Docker images) already exists for the Vulkan
builder. ACORN filtered search is implemented.

**cuVS side.** `cagra::index_params::from_hnsw_params(...)` is the HNSW→CAGRA parameter mapping.
`cuvsCagraIndexGetGraph` returns the adjacency matrix as a zero-copy device view — no file
round-trip needed. A Rust crate exists, and `cuvs-sys` allow-lists every `cuvs*` symbol, so
anything in the C API is reachable from Rust today. `hnsw::from_cagra` with `hierarchy = CPU|GPU`
already synthesises HNSW upper layers over a CAGRA graph.

## Recommended sequencing

| Phase | Build | Learn | Kill criterion |
|---|---|---|---|
| **P0** spike | Offline: dump a segment, build CAGRA, write `links_compressed.bin`, measure recall | Whether the premise holds at all | Recall at equal latency well below the CPU baseline and not fixable by degree tuning |
| **P1** Tasks 1+3 | Real reader over `VectorStorageEnum`, real writer into `GraphLayersBuilder`; decide level synthesis | Whether conversion cost is small next to the GPU win | Conversion + transfer dominates build time |
| **P2** Task 2 | Parameter mapping + the benchmark harness that validates it | Whether `m`/`ef_construct` can stay the only user knobs | No mapping holds recall and size across the matrix |
| **P3** Task 5 | `edge.optimize` callback, then the cluster API; packaging, device management, fallback | Whether it can ship | — |
| **P4** Task 4 | Only now: per-block GPU builds. Ship the CPU-payload-links hybrid meanwhile | Whether the GPU is worth using for many small subgraphs | Expected. The hybrid is a fine permanent outcome |
