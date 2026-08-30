# Report 1 — Getting Qdrant's vectors into cuVS

**[→ Open the full visual report: `index.html`](index.html)** · Score **13**/25 · moderate

cuVS wants one thing: a row-major contiguous `[n_rows, dim]` matrix of `float`, `half`, `int8` or
`uint8`, host or device, described by a DLPack tensor. Qdrant does not have *a* matrix.

## The input space is smaller than it looks

`VectorStorageEnum` has 26 variants, but only **12 matter**:

| Group | Count | Verdict |
|---|--:|---|
| Dense single-vector (f32/f16/u8 × Volatile/Memmap/Uring/Appendable) | 12 | **Directly convertible.** Residency is invisible behind `DenseVectorStorageRead`; one generic reader covers all of them |
| Multi-vector (`MultiDense*`) | 6 | No cuVS equivalent — one point owning several rows with a max-sim scorer has no CAGRA analogue. Keep the CPU path |
| TurboQuant storages | 4 | These store *only* the 1–4 bit encoded vectors. There is no full-precision copy anywhere in the segment |
| Sparse (2) + Empty (2) | 4 | Not applicable — sparse never reaches HNSW at all (inverted index, different `VectorIndexEnum` branch) |

## The three real problems

1. **The id space has holes.** Qdrant offsets run `0..total_vector_count` with deleted entries in
   between; CAGRA rows are dense `0..n_rows`. You need two `Vec<u32>` mapping arrays, and they
   must survive until Task 3 writes the graph back. A bug here produces an index that loads,
   searches, and returns wrong answers.

2. **Metrics do not line up.** `Dot → InnerProduct`, `Euclid → L2Expanded`, and
   `Cosine → InnerProduct` for free (Qdrant normalises at write time, so stored cosine vectors are
   already unit-length). **Manhattan maps to `L1`, but only through NN-descent** — CAGRA compiles L1
   kernels and NN-descent documents the metric, yet `build_knn_graph<IVF-PQ>` asserts on
   {L2Expanded, InnerProduct, CosineExpanded} only. Since cuVS's `graph_build_heuristic` switches to
   IVF-PQ at 1M rows, an L1 collection left on `Auto` builds fine until segments cross that
   threshold and then fails. Pin `nn_descent_params` for L1, or refuse it up front.

3. **Segments are bigger than GPUs.** 1M × 768 f32 is 3.07 GB, plus 512 MB for the intermediate
   kNN graph at degree 128. Escape routes, in order of preference: host-memory dataset (cuVS has
   `host_*_dataset_view` build overloads), then ACE partitioned build, then refuse and fall back.

## The quantized storage trap

Do **not** consume Qdrant's quantized storage in v1. Qdrant's PQ uses its own k-means codebooks,
unrelated to cuVS's VPQ; TurboQuant is Qdrant-specific; scalar u8 and binary are *maybe* but need
experiments first. Send full-precision (or f16) vectors and let CAGRA's IVF-PQ build path do its
own compression internally.

## Also worth knowing

`attach_dataset_on_build = false` tells cuVS to build the graph and not retain the dataset — Qdrant
never asks cuVS to search, so it never needs a searchable copy.

Set the eligibility check to default to **CPU** for anything unrecognised, so a storage variant
added later cannot silently take the GPU path.
