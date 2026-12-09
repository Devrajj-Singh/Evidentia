# Optional AI Extension — M7

M7 is an optional intelligent evidence retrieval extension. It is not required for the six core modules to operate.

Planned technologies: Sentence Transformers for embedding generation, Qdrant for vector similarity search and Retrieval-Augmented Generation (RAG) for source-grounded summaries.

Only embed selected authorised text records. Store references to authoritative PostgreSQL records with vector metadata. Re-check current PostgreSQL permissions before returning results. Cite source records in generated summaries. Never use AI to independently determine evidence authenticity or make forensic conclusions.
