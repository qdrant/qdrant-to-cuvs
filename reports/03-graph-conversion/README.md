# Report 3 — Turning a CAGRA graph into a Qdrant HNSW index

**[→ Open the full visual report: `index.html`](index.html)** · Score **16**/25 · hard — the
pivotal task

Two problems wearing one name. Writing the bytes is well-supported on both sides. Giving a flat
fixed-degree graph a hierarchy and an entry point is the real content.

## What each side has

**CAGRA gives you** `uint32[N × graph_degree]`, row-major, in device memory, via
`cuvsCagraIndexGetGraph` — one level, uniform degree, no entry point, ids are dense CAGRA rows.

**Qdrant needs** `Vec<Vec<Vec<u32>>>` — per point, per level, variable length — plus an entry
point, plus a level-0 slot for every point including deleted ones. On disk that becomes three
files: `links_compressed.bin`, `graph.bin`, `hnsw_config.json`.

## The easy half — you do not write the format yourself

```rust
// per point — the same call the Vulkan GPU path uses
GraphLayersBuilder::add_new_point(point_id, links_by_level: Vec<Vec<PointOffsetType>>)

// or all at once
serialize_graph_links(edges, format_param, hnsw_m, writer) -> OperationResult<()>
```

Level sorting, the reindex table, the offsets array, delta encoding and bit-packing are all handled.

**Do not route through hnswlib.** `serialize_to_hnswlib` / `hnsw::from_cagra` force a filesystem
round-trip (the `hierarchy = NONE` path literally writes `/tmp/<random>.bin` and reads it back),
interleave vectors with links, and use hnswlib's conventions. `cuvsCagraIndexGetGraph` is one
`cudaMemcpy` away from Qdrant's data model.

## Sanitization — dull, and the source of the worst bugs

Per row: drop self-references, de-duplicate, drop out-of-range ids (CAGRA's intermediate
representations use values `>= graph_size` as invalid markers), remap dense→Qdrant offsets, and
emit an **empty level-0 list for every deleted point** — the serializer indexes
`point_count_by_level[point.len() - 1]`, so every point in `0..total_vector_count` needs at least
one level.

## The hard half — where does the hierarchy come from?

Qdrant's search starts at one entry point on the top level and greedily descends. CAGRA's search
samples several random start nodes. The hierarchy is what bounds the hop count for a single-entry
greedy search.

| Option | What it is | Assessment |
|---|---|---|
| **A · Flat** | Everything at level 0, one arbitrary entry point | Nearly zero cost — **this is the P0 spike**. Risk: long greedy walks, degrading with N. cuVS's own `hierarchy = NONE` export does this and picks node `N/2` |
| **B · CPU-build the upper levels** | CAGRA fills level 0; assign random levels; build levels ≥ 1 with Qdrant's existing insertion code | Only ~N/m points have a level ≥ 1 (~6% at m=16), each touching a tiny graph. Needs new code *inside* `GraphLayersBuilder` — `link_new_point` always walks down to level 0. **Most likely answer** |
| **C · Let cuVS build it** | `hnsw::from_cagra` with `hierarchy = GPU\|CPU` already does this | Output is an hnswlib file to parse back out; its upper levels are plain kNN graphs (`all_neighbors_graph`), not heuristically pruned. Worth reading as a reference implementation of B's hard part |

**Recommended: measure A, ship B, read C for reference.** The fact that NVIDIA shipped a hierarchy
builder at all is evidence that flat-only was not considered good enough.

### A note on entry points

Qdrant's `custom_entry_points` exists but does *not* give multi-seed search — `get_entry_point`
takes `max_by_key(level)` and starts from that one node. Making Qdrant genuinely multi-seed would
be a change to the search path, worth noting as a follow-up if option A turns out to be nearly
good enough.

## Degree bookkeeping

`graph.bin` stores `m`, `m0`, `ef_construct`, and the serializer uses `hnsw_m` to decide how many
links get the sorted delta-encoded treatment. Either set `m0 = graph_degree` (cleanest for the
format, but the reported `m0` no longer equals `2·m` from the user's config) or keep the user's
`m0` and accept lists that do not match the declared bound (the format tolerates it, but ACORN hop
limits and several build heuristics read `get_m(level)`). Decide once, early, and write it down.

## The open question that matters

Does a flat CAGRA graph searched by Qdrant's single-entry greedy descent hold recall at 1M and 10M
points? **This is what the P0 spike exists to answer**, and the failure mode is silent: an index
that loads, searches, and quietly returns worse results.
