# ADR-0036: Ensemble data plane — ops floor first, measured queue decision

Status: ACCEPTED (2026-12-03, ce-rr two-group review — verdict
approve-with-fixes, narrowed). This ADR replaces the PROPOSED
"Consolidate the ensemble data plane on Postgres" draft. The review
explicitly did NOT authorize Queue → Postgres from that draft; this
document records what was actually decided.

## Context

Incident history (2026-12-02/03) on the ensemble stack: Redis OOM-kill
crash loop (RAM-resident 11.5GiB queue vs 14Gi ceiling on a shared
31Gi VM), LMDB coverage map-full silently terminally failing ~620K
items, a CPU embed service driving the ingest hub to 100°C (OpenVINO
CPU thread pool ignores OMP_NUM_THREADS), and two silent worker wedges
(stale deployed copy; no-timeout upsert against a half-booted
OpenSearch). Observability is built (VM/VL/Grafana) but nothing pages
(#51 vmalert+Alertmanager open). Assessment: the architecture is
sound; the operations floor is missing.

## Decisions

1. **Phase 1 ops floor — APPROVED, hard gate before any data-plane
   change.** Worker failure circuit breaker (consecutive-failure park
   + alert), vmalert rules (#51) on failure rate / worker liveness /
   store memory vs ceiling / embed latency, mandatory client timeouts
   on all store calls, progress-based liveness (last successful item,
   not process existence), deploy-SHA enforcement (kill the
   stale-deployed-copy class), dead-man's switch on worker logs,
   workers as systemd units. LMDB startup validation uses PROJECTED
   USED size vs disk free (never `disk_free > map_size` — map_size is
   sparse virtual reservation; per-deployment sizing, alert at ~7M
   entries per 2GiB).
2. **Coverage → Postgres — DESIGN ONLY, conditional.** New family
   realization `silo-python-postgres` behind the unchanged silo
   contract (ADR-0024 layering). Requires before implementation: schema
   review (F9), topology/availability justification vs LMDB-on-hub, and
   the F7 reconciliation check. Not coupled to any queue migration.
   LMDB remains the REQUIRED embedded realization for the public box.
3. **Vector store — DEFERRAL to #90 approved, "choosing is free"
   rejected.** The forced re-embed at #90 is the decision point, with
   mandatory inputs: measured pgvector vs Qdrant at realistic scale,
   memory residency vs the VM, and quantization impact. No vector-store
   migration before #90.
4. **Embedding compute — direction approved: OpenAI-compatible
   /v1/embeddings shape.** Selection criteria (in order): Intel iGPU
   fit at $0, thermal ceiling on laptop-02, nomic task-prefix
   correctness, non-quantized or measured-quant parity (per-sample
   cosine of the SAME text vs the existing store — not pairwise
   metrics), built-in metrics. Candidates must include OpenVINO Model
   Server (same runtime/hardware as today) and llama-server
   (Vulkan/SYCL); TEI is a weak iGPU candidate; no CPU-only server may
   be selected without a thermal test on laptop-02. The hand-rolled
   OpenVINO service behind the same shape is an allowed TERMINAL
   answer. Collection versioning guards the parity cutover (F1).
5. **Redis disposition — UNDECIDED, explicit non-decision.** If
   cache-only is proposed later, it must name the dependent gateway
   caches, eviction/maxmemory settings, and removal latency cost.
   Container-count reduction claims are withdrawn.

## Non-decisions (recorded so they cannot be laundered through later
approvals)

- **Queue → Postgres (SKIP LOCKED): NOT approved.** The prior
  assumption that a durable PG queue is the decided target is
  rejected. Evidence in hand (reload OOM occurring BELOW the producer
  admission gate, ~6–12KB item payloads where slimming may dominate,
  embed lane as the structural bottleneck) argues for measuring before
  migrating. A follow-on ADR is required, gated on a measured OQ4
  matrix: payload size distribution, RDB reload-peak memory vs
  maxmemory, admission-gate efficacy under load, PG co-location
  contention on the 31Gi VM (WAL/autovacuum vs OpenSearch JVM vs
  Redis reload), queue-table bloat/transition volume, and cutover
  semantics (drain-to-zero is NOT required; lease semantics must be
  specified — F2/F3). Prior expectation to test: payload slimming +
  correctly sized Redis wins.
- Backup claims require RPO/RTO, a target, retention, and a restore
  test; reconstructable queue state and learning state are NOT one
  backup story.

## Sequencing

Phase 1 (ops floor) → coverage design (F9/F7) → #90 (embed app +
vector store with mandatory inputs) → measured queue ADR only if the
matrix still favors PG.
