# Report 6 — What we have to leave out

**[→ Open the full visual report: `index.html`](index.html)** · cross-cutting

Every incompatibility found across the five task reports, in one place, sorted by what you actually
do about it. Read together, these are the spec for one function: the gate that decides whether a
segment may be handed to cuVS at all — plus the list of promises Qdrant currently makes that a cuVS
path cannot keep.

## The one rule that makes the rest safe

**Every exclusion here must route to the CPU builder and log. None may fail the optimization.** An
optimizer that errors out takes a segment permanently out of service and retries forever. Copy
`build_main_graph_on_gpu`'s signature — `OperationResult<Option<GraphLayersBuilder>>`, where `None`
means "carry on with the CPU" — and write it *first*, before any cuVS code.

Corollary: **the eligibility check must default to ineligible.** A storage variant or metric added
to Qdrant next year should land in the CPU branch by construction, not by someone remembering to
update a match arm.

## Tier A — hard exclusions (7)

cuVS structurally cannot do these. Only NVIDIA can change that.

| | What | Do |
|---|---|---|
| **A1** | **Multi-vector collections** — `MultiDense*`, 6 of 26 variants. One point owning many rows with a max-sim scorer has no CAGRA analogue | CPU, permanently |
| **A2** | **Sparse vectors** — never in scope; they use an inverted index and never reach `HNSWIndex::build` | nothing |
| **A3** | **TurboQuant-primary segments** — hold *only* 1–4 bit codes; no full-precision copy exists to send | CPU |
| **A4** | **Qdrant's PQ codes** — independently trained codebooks, unrelated to cuVS VPQ | send f32/f16 instead |
| **A5** | **Payload-block subgraphs on GPU** — cuVS filtering is a search-time bitset over an unchanged graph | hybrid: cuVS main graph, CPU payload links |
| **A6** | **Fine-grained cancellation** — `cagra::build` has no cancellation token; Qdrant aborts per point insertion | chunk the build, or detach and discard |
| **A7** | **Vendor neutrality** — cuVS is CUDA-only; the Vulkan path serves NVIDIA *and* AMD from one codebase | accept a third image lineage, or keep cuVS opt-in |

## Tier B — deliberate v1 exclusions (5)

Achievable; not worth the cost now.

- **B1 · Reading Qdrant's quantized storage at all.** PQ is a hard no; scalar u8 and binary are
  unvalidated experiments. Send full-precision, and set `attach_dataset_on_build = false`.
- **B2 · The `CompressedWithVectors` inline-storage format.** Its layout bakes in alignment and
  degree assumptions a CAGRA graph would have to satisfy.
- **B3 · Multi-seed search.** `custom_entry_points` exists but is *not* multi-seed —
  `get_entry_point` takes `max_by_key(level)` and starts from one node. Genuine multi-seed is a
  change to the search hot path.
- **B4 · Per-block CAGRA builds.** Wrong shape of work, and `check_graph_degree()` clamps degrees on
  small blocks so Task 2's mapping does not carry.
- **B5 · The cluster-side indexing API.** A project in its own right; build the in-process
  `edge.optimize` callback first.

## Tier C — capabilities that get worse (6)

The dangerous tier: nothing errors, so these surface weeks later as "why did X change?"

- **C1 · `m` stops meaning what it meant.** `m = 16` → `graph_degree = 12`. Publish the mapping;
  report effective degrees in telemetry.
- **C2 · High `ef_construct` stops being honoured.** `build_quality = efc/16`, and cuVS documents
  >20 as impractical. Clamp, *and log the clamp*.
- **C3 · Manhattan works, but only on one build algorithm.** CAGRA compiles `L1` kernels and
  NN-descent documents L1 — but `build_knn_graph<IVF-PQ>` asserts on {L2Expanded, InnerProduct,
  CosineExpanded}, and the build heuristic switches to IVF-PQ at 1M rows. **Left on `Auto`, an L1
  collection builds fine until segments cross that threshold, then fails in production.** Pin
  `nn_descent_params` for L1, or refuse it up front.
- **C4 · Progress reporting collapses to a boolean.** A CAGRA build is one opaque call. Chunking
  fixes this and cancellation together.
- **C5 · Incremental index reuse becomes a hazard.** `OldIndexCandidate::evaluate` compares `m`,
  `m0`, `ef_construct` and quantization config — *nothing about which builder produced the graph* —
  so `GraphLayersHealer` could run over a CAGRA structure it was not designed for. Setting
  `m0 = graph_degree` accidentally blocks this; keeping the user's `m0` leaves the hazard live.
- **C6 · Filtered-search quality, if the hybrid is dropped.** ACORN is opt-in, off by default, and
  gated at 0.4 selectivity. Multi-tenant collections are exactly what loses.

## Tier D — roads not taken (3)

- **D1 · The hnswlib format as an intermediate.** Forces a `/tmp` round-trip, interleaves vectors
  with links, follows hnswlib's conventions. `cuvsCagraIndexGetGraph` is one `cudaMemcpy` away
  instead. (Still worth *reading* cuVS's hierarchy builder as a reference for Task 3.)
- **D2 · Delegating the parameter mapping to cuVS at runtime.** A version bump would silently
  re-tune every index. Reimplement the four-line formula in Rust so it is versioned and diffable.
- **D3 · Building an L1 index with an L2 graph.** Only ever a workaround for a limitation that
  turned out not to exist (see C3).

## The gate, as one checklist

Evaluated per named vector per segment, before any cuVS work begins:

- [ ] Storage is dense single-vector, f32 / f16 / u8 — *A1, A2, A3*
- [ ] Metric is Cosine, Dot, Euclid, or Manhattan-with-NN-descent-pinned — *C3*
- [ ] Inline storage not requested — *B2*
- [ ] Derived degrees in range for this segment's row count after clamping — *B4, C2*
- [ ] Dataset + intermediate kNN graph fit the chosen placement (device / host / ACE)
- [ ] A GPU is available and lockable, feature flag on
- [ ] Index reuse explicitly disabled or provably safe across builders — *C5*
- [ ] **Everything else → CPU, logged, with the reason recorded in telemetry**

That last line is what makes the feature safe to enable by default later. Without a per-reason
counter, "GPU indexing is on" tells you nothing about how many segments actually took the GPU path.

## The honest summary

Nothing here blocks the project. Together they say something narrower and more useful: **the cuVS
path is an accelerator for the common case, not a replacement for the CPU builder.** The CPU builder
has to keep working, keep being maintained, and keep being the destination for every case above.
