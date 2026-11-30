# Architecture Decision Records

This directory records the decisions behind the LLMOps platform's SRE agent. Each record
captures one choice, the constraints that forced it, and what it costs. They describe the
code as it is today, including the parts that are simulated: the Prometheus, Loki, Git and
AWS Health tools return fixed JSON, so a record about them is a record about the interface
and the dispatch, not about a live integration. References use repository-root-relative
paths.

| Number | Title | Status |
| --- | --- | --- |
| 0001 | Agent tool calling instead of a single prompt | Accepted |
| 0002 | pgvector instead of a dedicated vector database | Accepted |
| 0003 | Local embeddings with sentence-transformers | Accepted |
| 0004 | Agent tools are read-only by design | Accepted |
| 0005 | Kubernetes deployment shape | Accepted |
