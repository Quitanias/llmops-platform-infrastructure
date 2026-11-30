# 0005. Kubernetes deployment shape

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

The agent is a stateless FastAPI process whose startup is loading a sentence encoder and
whose steady cost is that encoder's memory: a replica takes minutes to become usable and its
memory is a constant. The manifest is a reference deployment — placeholder image, host and
secrets.

## Decision

One Deployment in the `llmops-platform` namespace, with a PDB and an HPA:

- **Availability:** `replicas: 2` with preferred `podAntiAffinity` on
  `kubernetes.io/hostname` and a PDB of `minAvailable: 1`; `RollingUpdate` with
  `maxSurge: 1`, `maxUnavailable: 0` and `revisionHistoryLimit: 3`.
- **Cold start:** `startupProbe` 30 × 10s on `/health` (5 minutes), then liveness every 15s
  and readiness every 10s, so liveness is gated until the model has loaded. Requests
  `500m`/`1Gi`, limits `2000m`/`2Gi`; HPA on `memory` at 80%, `minReplicas: 2`,
  `maxReplicas: 10`.
- **Privilege:** pod `runAsNonRoot` as uid/gid 10001 with `fsGroup` and
  `seccompProfile: RuntimeDefault`; container unprivileged, `readOnlyRootFilesystem`, all
  capabilities dropped, no service account token; only `emptyDir` mounts at `HF_HOME` and a
  64Mi memory-backed `/tmp` are writable.
- **Exposure:** a `LoadBalancer` Service maps 80 to 8000 with NLB annotations.

The image is pinned to `llmops-rag-api:1.0.0` from a placeholder ECR account, with a fake
`c123456789` RDS host and a base64 secret block, so it does not deploy as-is. Production must
pin an immutable reference — a digest, or a tag never re-pointed — and never `latest`: with
`imagePullPolicy: IfNotPresent`, a node that cached `latest` keeps serving old code after a
restart. Deliberately absent: NetworkPolicy, ResourceQuota, `topologySpreadConstraints`, an
HPA behaviour policy and external secret injection.

## Consequences

### Positive

- A rollout never reduces capacity, and the PDB stops a node drain evicting both replicas.
- Cold start cannot kill the pod, and memory-based scaling matches the resident encoder.

### Negative

- **The PDB can block a drain.** With two replicas `minAvailable: 1` makes a drain wait for
  a replacement, which needs room in the cluster; with one replica it would deadlock.
- **Read-only root turns hidden writes into runtime failures.** A log handler, a temp file
  outside `/tmp`, or a cache outside `HF_HOME` fails in the cluster and not in compose.
- **The model cache is per-pod.** `emptyDir` starts empty, so weights are downloaded again
  on every restart; `/tmp` is memory-backed and capped at 64Mi; `:1.0.0` is a tag, not a
  digest, so strict rollback still wants the digest.
- **The probes are self-inflicted load.** `/health` opens a DB connection and encodes a
  string per call, and serves both liveness and readiness, so an RDS blip restarts a pod.
- **Credentials are base64 in the manifest**, the same password is plaintext in
  `terraform/main.tf` (19), and the placeholders fail at startup, not at review.
- **Two deployment stories.** The Service uses NLB annotations while its comment says ALB,
  and `terraform/` provisions an ALB for an ECS service instead.

## Alternatives considered

1. **Single replica, readiness only.** Cheapest, but a rollout or node event is a
   minutes-long outage, and a PDB at that size would block every drain.
2. **A PVC-cached model.** Removes the per-pod download, at the cost of ReadWriteMany
   storage and node pinning the stateless shape avoids.
3. **ECS Fargate only, as `terraform/` does.** One orchestration story, but no pod-level
   scheduling, PDB or probe semantics.

## References

- `k8s/k8s-platform-manifests.yaml`
- `Dockerfile`
- `app/main.py`
- `terraform/main.tf`
