# 0003. Local embeddings with sentence-transformers

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

Both sides of retrieval need vectors: the query typed into `/ask` and each runbook chunk
loaded by `/upload_document`. Service and runbooks disagree on language — the system
prompt requires answering in the user's language, Portuguese or English
(`app/main.py` 308–311), while every file in `docs/` is English, so a PT question must
reach an EN chunk. That rules out a monolingual encoder.

## Decision

Run a multilingual sentence encoder in-process. `SentenceTransformer(
"paraphrase-multilingual-MiniLM-L12-v2")` is loaded once at module import (32) and serves
both query encoding (70) and ingestion (388); its 384 dimensions are the `vector(384)`
column width. No embedding request leaves the process, so the only paid call is Groq.

## Consequences

### Positive

- **No per-token embedding cost.** Ingesting a chunk or encoding a query is CPU time on
  the pod, so corpus growth creates no second billing line. The FinOps block (357–361)
  estimates cost from `usage.total_tokens` of the final completion at a hardcoded rate —
  an aid, with no embedding component to account for.
- **Multilingual retrieval in one index.** A PT question and an EN runbook share a vector
  space, so cross-language retrieval needs no translation step and no second collection.
- **Offline, private, stable.** Runbook text and questions never reach an embedding API,
  and the same text yields the same vector for a given library and weight version — unlike
  a remote service that can update a model silently. 384 dimensions keep rows small.

### Negative

- **Cold start includes a model download.** `Dockerfile` sets `HF_HOME=/app/.cache` (41)
  but bakes no weights and the manifest mounts only an empty `emptyDir` there, so a pod
  downloads them on first start. The startupProbe budget — `failureThreshold: 30` × `periodSeconds: 10` — is 5
  minutes and is the only mitigation; `make seed` instead waits 30 × 5s against `/docs`
  and prints "can take up to 2 mins" (`Makefile` 33–39).
- **Memory is paid per replica and drives scaling.** Weights stay resident for the pod's
  life: the Deployment requests `1Gi` and limits `2Gi`
  (`k8s/k8s-platform-manifests.yaml` 93–99), `minReplicas` is 2, and the HPA scales on
  memory at 80%. The footprint is measured nowhere here, so 2Gi is the only stated
  headroom.
- **Changing the model is a migration.** Every row must be re-embedded via
  `/upload_document`; nothing records which encoder produced a vector, so old and new
  embeddings would silently coexist; a different-width model also changes `vector(384)`;
  and the library is bounded only by `sentence-transformers>=2.5.0`.
- **Quality ceiling.** MiniLM-L12 is a small encoder; a larger or task-tuned multilingual
  model would likely retrieve better, at more memory and per-query latency.
- **Encoder work sits in the probe path.** `/health` runs
  `embedding_model.encode("healthcheck")` on every call (285), and liveness (15s) and
  readiness (10s) both hit it, so every replica spends CPU encoding for probes.

## Alternatives considered

1. **Hosted embedding API (e.g. Bedrock).** Removes the cold start and memory footprint,
   but adds per-chunk billing, egress and a secret path; `terraform/iam.tf` grants
   `bedrock:InvokeModel` for two generation models only, not an embedding model.
2. **A larger local encoder (multilingual-mpnet-base, multilingual-e5).** Better recall on
   long chunks, at roughly double the width or weight size and slower query encoding.
3. **Bake the model into the image at build time.** Removes the download from the critical
   path, but enlarges the image, and every uncached node pulls the extra layers on first
   use.

## References

- `app/main.py`
- `Dockerfile`
- `Makefile`
- `requirements.txt`
- `k8s/k8s-platform-manifests.yaml`
