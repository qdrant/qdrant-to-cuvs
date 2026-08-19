
Use cuVS for indexing in Qdrant.


# Motivation

We want to utilize GPUs for indexing in qdrant. 

We already have GPU support, but it is based on Vulcan and the hypothesis is that solution specialized for NVIDIA GPUs will perform better on NVIDIA hardware.

At the same time, at Qdrant we care about ovnership of all the fundamental components of the engine, so
we don't want to completely migrate to thrid-party components or libraries.


## Proposal

As a result of those two constrains, we decided to take a path of external indexing.

The idea is, that instead of integrating cuVS into qdrant itself,
we can provide an interface for external indexers to be called during qdrant segment optimization process and
handle one specific step of the optimization - building of HNSW graph.

Do make this approach possible, we need to research / investigate / develop a few sub-problems.



### Task 1 - Conversion from qdrant vectors to cuVS.

During optimization step in qdrant, before running indexation, we prepare inputs:

- Original vector storage
- Quantized vector storage
- Payload indexes ( needed for extra payload links in HNSW in qdrant implementation )

If we want cuVS to consume this data, we need to have a reader, which would convert qdrant format into cuVS format (or somehow ingest it into cuVS index)


### Task 2 - Parameters conversion

cuVS index parameters might not be exactly same HNSW parameters as qdrant expose to it's users.

In order to avoid interface complication for users, we need to have a layer of conversion, which would translate qdrant index paramaters into cuVS index parameters, which would result in a vector index with similar performance characteristics (size, recall).


### Task 3 - Conversion from cuVS graph format to qdrant

Once cuVS builds its graph, we need to convert into qdrant native format, so qdrant can read it.


### Task 4 - Handling of extra links (* optional)

In qdrant, we don't just build single HNSW graph per vector. We also extend HNSW graph with extra links
based on payload index configured.

This is done by building smaller HNSW graphs on subsets (blocks) of vectors, correlated with payload values.

See https://qdrant.tech/articles/filterable-hnsw/

If this is not possible or not efficient to do with cuVS, there are two workarounds:

- Do not build extra links at all and rely on ACORN for filtering
- Build only the main graph with cuVS and rely on native qdrant indexing for the rest


### Task 5 - Integration in qdrant


There are 2 main ways of how we may trigger indexation in qdrant:

- With qdrant edge `edge.optimize` - syncronous blocking process, likely will be used in serverless indexing

- In qdrant cluster indexation is running as a background process.


We would need to figure out a way for to hook cuVS interaction into this.
For example, add callback to `edge.optimize`, which will be called when vectors are prepared for indexing.
Or expose indexing API in cluster version, which will allow indexer to download necessary data and upload resulting index.


