# 0004. Agent tools are read-only by design

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

An SRE agent that can restart, scale or roll back is useful and dangerous in the same
proportion. The platform's job is diagnosis: correlate metrics, logs, runbook and provider
status, then say what to do. Everything needed to reach that point is a read —
`execute_tool` (`app/main.py` 176–189) exposes five functions and none mutates state.

## Decision

No mutating action is exposed as a tool. The agent observes, correlates and recommends; a
human executes. The boundary is structural, not a matter of prompt wording:

- The tool list is an allowlist of five functions with declared argument schemas. There is
  no generic `run_command`, `http_request` or `kubectl` escape hatch, and an unknown name
  returns an error string instead of being resolved dynamically (188–189).
- Tool arguments are model-controlled strings reaching a parameterised query
  (`$1::vector`, 77–82) and Python substring checks: no shell interpolation, no
  model-chosen URL or path.
- Ingestion (`/upload_document`, 372–405) is an HTTP endpoint, not a tool: the model
  cannot reach it, and `make seed` drives it from `docs/*.md` as a reviewed step.
- `terraform/iam.tf` grants the task role `bedrock:InvokeModel` and
  `bedrock:InvokeModelWithResponseStream` on two model ARNs and nothing else, so even an
  in-process tool has no AWS permission to mutate.

## Consequences

### Positive

- **No blast radius.** A wrong diagnosis is a wrong answer: it cannot restart a
  deployment, resize an HPA or write to the knowledge base.
- **The surface is exhaustively reviewable.** Five functions, one `SELECT`, four constant
  returns — the whole capability set reads in one sitting.
- **Injection has a short reach, and the human stays the actor.** Untrusted text in a log
  line can steer what the model says, and with no write tool there is nothing to steer it
  into; the prompt closes by offering to apply the correction (310–311).

### Negative

- **Less autonomy than the framing suggests.** The answer closes with "Can I apply the
  correction for you?" and no executor stands behind the offer; `README.md` 5 claims the
  agent suggests mitigations "or apply fixes", which overstates the code.
- **Every remediation stays manual**, so the time saved is the diagnosis only.
- **The read path is unauthenticated.** `/ask` and `/upload_document` have no auth
  dependency; the only protection is network placement, and the Service is a
  `LoadBalancer`. The database user is `db_admin`, the RDS master user
  (`terraform/main.tf` 18), so the code's `SELECT`-only usage is a property of the code,
  not of the credential.
- **A future write tool is a step change, not an increment**: it needs an action allowlist
  with typed arguments, a two-step flow where the model proposes and a human confirms out
  of band, idempotency keys, an audit record of who proposed and approved what, and
  credentials scoped per action. It can reuse this decision's review discipline, not its
  reasoning.

## Alternatives considered

1. **Expose restart/scale tools now.** The interesting demo, rejected: it needs the
   approval flow, RBAC and audit trail above, and one bad diagnosis becomes an outage.
2. **No tools at all, pure Q&A over the manuals.** Safest, but the agent could not see live
   state, so the diagnosis this platform exists for would be impossible.
3. **Read-only tools plus operator-run runbooks (chosen).** The runbook carries the
   commands, the human carries the responsibility, the agent carries the correlation.

## References

- `app/main.py`
- `terraform/iam.tf`
- `k8s/k8s-platform-manifests.yaml`
- `docs/sre_runbook_oom.md`
- `README.md`
