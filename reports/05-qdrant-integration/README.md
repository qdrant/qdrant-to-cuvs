# Report 5 — Making it actually run inside Qdrant

**[→ Open the full visual report: `index.html`](index.html)** · Score **20**/25 · wide, not deep

Nothing here is clever. It is the widest task anyway: two execution contexts, a CUDA dependency
that changes how Qdrant is packaged, a cancellation model CAGRA does not honour, and a rule that
every failure path ends in "build it on the CPU instead".

## The hook point is not in dispute

Both paths converge on `build_vector_index(vector_config, open_args, build_args)`, which dispatches
to `HNSWIndex::build`. `VectorIndexBuildArgs` already carries
`gpu_device: Option<&LockedGpuDevice>`, a `ResourcePermit`, `stopped: &AtomicBool`, a
`ProgressTracker` and `FeatureFlags` — the Vulkan path plugged into exactly this slot, and reading
how it did so is the best available specification for Task 5.

| | Qdrant Edge | Qdrant cluster |
|---|---|---|
| Entry | `EdgeShard::optimize()` | background optimizer workers |
| Shape | synchronous, blocking, in-process | async, budgeted by CPU/IO permits, cancellable, competing with live traffic |
| Natural fit | a **callback** — the data is already here | possibly a **service** — data travels, results come back |

## In-process vs out-of-process

| | Link libcuvs into Qdrant | External indexer service |
|---|---|---|
| Precedent | Exactly how the Vulkan path works | None in Qdrant |
| Data movement | None | GB per segment, each way |
| "Ownership of fundamental components" | Weaker — cuVS becomes a link-time dependency of the DB binary | Stronger, closest to the stated motivation |
| Failure isolation | A CUDA fault or OOM can take down the database process | Indexer crashes, Qdrant logs it and builds on CPU |
| Packaging | Every GPU image carries CUDA + libcuvs | Only the indexer image does |
| Effort | Medium, mostly build system | Large — protocol, transport, auth, retries, versioning |

Not exclusive, and the task text hints at exactly this split: a callback in `edge.optimize` plus an
indexing API in the cluster version. Build the in-process path first — it is also the only way to
get the numbers that justify the other one.

## The packaging problem is real and specific

Qdrant's existing GPU support is **not CUDA**. The nvidia image is
`FROM nvidia/opengl:1.2-glvnd-devel-ubuntu22.04` plus `libvulkan1` and a Vulkan ICD; shaders are
GLSL compute compiled into the binary; an AMD variant exists on `rocm/dev-ubuntu`. The GPU story is
vendor-neutral by construction.

cuVS needs the CUDA runtime, libcuvs and its RAPIDS dependencies, and `cuvs-sys` locates the
library through CMake, a conda prefix or a Python wheel — none of which resemble how Qdrant builds
anything today. Being NVIDIA-only, it cannot replace the existing image: it is a **third lineage**
beside nvidia and amd, multiplying the build matrix rather than shifting it.

*One piece of good news:* cuVS triggers JIT LTO kernel compilation on **search**, not build. This
project only ever calls `build`, so the first-call JIT stall and the `CUDA_CACHE_PATH` operational
story do not apply.

## Four runtime behaviours that must not be skipped

1. **Cancellation — the one genuine mismatch.** The CPU builder calls `check_process_stopped` per
   point insertion, so a shutdown or config change aborts in milliseconds. `cagra::build` is one
   call with no cancellation token. Shutdown may block; cancelled optimizations keep burning GPU
   time; the temp segment directory cannot be cleaned. Fix by chunking the build, or by detaching
   and discarding — but decide deliberately.
2. **Progress reporting.** `ProgressTracker` subtasks make long optimizations observable. A CAGRA
   build is opaque, so the main-graph subtask becomes binary — a visible operability regression.
3. **Device arbitration.** `GPU_DEVICES_MANAGER` hands out `LockedGpuDevice` guards so concurrent
   optimizers do not fight over a card. Extend it to know about CUDA devices, or accept that two
   managers can hand the same GPU to two builders.
4. **Fallback on every path.** No device, insufficient VRAM, unsupported metric, unsupported
   storage variant, a cuVS error, a tripped sanitization check — all fall back to CPU and log,
   never fail the optimization. Copy `build_main_graph_on_gpu`'s signature exactly:
   `OperationResult<Option<GraphLayersBuilder>>`, where `None` means "carry on with the CPU".

## The two things that most often go wrong

Underestimating the build system (item 2 of the work list), and treating fallback as a later
refinement rather than the first thing written. Both are avoidable by deciding them on day one.
