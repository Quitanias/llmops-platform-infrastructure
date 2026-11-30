# 0002. pgvector instead of a dedicated vector database

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

The corpus is a handful of runbooks in `docs/`, chunked into rows with the metadata needed
to re-ingest them. The earlier RAG project in this portfolio used Chroma, an embedded
purpose-built vector store: a second datastore with its own files, its own backup story
and no SQL. This platform already needs PostgreSQL for relational data, so the question is
whether vectors live there or in a second engine.

## Decision

One PostgreSQL instance with the `pgvector` extension. `init_db` runs
`CREATE EXTENSION IF NOT EXISTS vector` and creates
`sre_knowledge_base (id, filename, chunk_content, embedding vector(384))`
(`app/main.py` 44–54). Retrieval is `ORDER BY embedding <=> $1::vector LIMIT 3` — cosine
distance, top 3 (77–82). Ingestion splits the upload on blank lines and inserts one row
per chunk (378–394). Locally the server is `ankane/pgvector:v0.5.1`
(`docker-compose.yml` 27–36); on AWS, RDS PostgreSQL `16.1` (`terraform/main.tf` 10–23).

## Consequences

### Positive

- One substrate: vectors and metadata share an instance, a connection string, an
  `asyncpg` client and one credential set. No extra compose service, no second endpoint.
- One backup path: RDS backups and snapshots include the vector column, so corpus and
  metadata cannot drift apart.
- SQL stays available: `filename` is an ordinary column, so chunks can be filtered,
  joined, counted or deleted without store-specific filter syntax.
- Operational familiarity: `docs/sre_runbook_postgres.md` already covers connection
  exhaustion, `max_connections` and pod restarts; a second engine would need a second
  runbook.
- The extension is a server concern, not a Python dependency: `requirements.txt` never
  pins pgvector and the app only sends textual casts, so the client layer survives a
  server-side version move.

### Negative

- **No ANN index.** No `ivfflat` or `hnsw` index is created anywhere, so every query is an
  exact scan. Fine for a few runbook chunks, linear as the corpus grows; adding one later
  means tuning `lists`/`probes` or `m`/`ef_construction` and maintaining it.
- **The extension version is only implicitly pinned**, by the compose image tag locally
  and by what RDS 16.1 supports remotely. Nothing asserts they agree.
- **What a specialised engine gives and this does not:** managed ANN index rebuilds,
  first-class filtered vector search, and hybrid lexical-plus-dense ranking in one call.
  Here hybrid search would be a hand-written `tsvector` column and a second ranking step.
- **The dimension is frozen in the DDL.** `vector(384)` matches the current encoder; a
  different-width model needs a schema migration and a full re-embed, and no column
  records which model produced an existing vector.
- **Availability is the database's.** `aws_db_instance` sets no `multi_az`, so a zone event
  affects retrieval exactly as it affects any relational query.
- **Destroying the stack discards the corpus**, since `skip_final_snapshot = true` —
  tolerable only because it is reproducible from `docs/*.md` via `make seed`.

## Alternatives considered

1. **Chroma, as in the earlier RAG project.** Easy to embed, but a second store, a second
   backup path and a second client, with metadata queries limited to its filter syntax.
2. **A managed vector service (OpenSearch or similar).** Better ANN at scale, at the cost
   of a second network path, a second IAM and secret story, and a second runbook.
3. **pgvector with an ANN index from day one.** Rejected as premature: with a few dozen
   chunks an exact scan is correct and fast, and index parameters tuned on an empty table
   would mislead.

## References

- `app/main.py`
- `docker-compose.yml`
- `terraform/main.tf`
- `docs/sre_runbook_postgres.md`
