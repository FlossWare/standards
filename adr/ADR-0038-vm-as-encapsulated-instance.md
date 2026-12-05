# ADR-0038: The ensemble VM is an encapsulated instance

Status: ACCEPTED (2026-12-04, user-confirmed design principle).

## Decision

Each ensemble VM is an **instance of a class**, not a node in a shared
cluster. OOP discipline applies to infrastructure:

- **The factory is the class definition.** `create-ensemble-vm.sh` +
  `ensemble-vm-stack.sh` + `deploy.sh` are the constructor; every VM is
  constructed identically from them.
- **The gateway is the public interface.** Its REST API (search, and
  per #95 the model routes) is the ONLY surface other components may
  call. No external access to a VM's internals, ever.
- **Queue, stores, and workers are private members.** Each instance
  owns its own Redis queue, OpenSearch/Qdrant/Neo4j/PG stores, and its
  bound worker fleet. There is NO shared queue and NO shared mutable
  state between instances — by design, not accident.
- **Private members are default-constructed dependencies, injected by
  reference.** The engine is TOLD where its dependencies live ("the
  queue is here") — QUEUE_URL, store hosts, EMBED_URL are injected
  references, and the factory's default wiring simply points them at
  members the instance hosts itself. Relocating a dependency (e.g. the
  ADR-0036 queue question) is a different injection at construction,
  never a code change in the engine or the class.
- **The ingest hub (laptop-02) is an instance's engine.** Its workers,
  corpus, and silicon execute on behalf of the instance they are bound
  to (today: ensemble-01), calling that instance's private members.
- **Model routes are injected dependencies** (#95): per-instance
  construction-time config declaring which model endpoints exist —
  constraints (public = local-only) enforced by what is injected.
- **Federation is interface calls between instances.** ensemble-02..05
  are separate constructions with their own private state; they
  interact only through each other's gateways.

## Consequences

- "Why is the queue in the VM" has one answer: it is a private member
  of the class; it lives where the instance lives.
- Scaling = constructing more instances, never sharing members.
- The public/private boundary is the security boundary: public
  deployments differ by injected config, not code.
- ADR-0036's open queue question (Redis vs PG) stays open WITHIN the
  class definition — changing it changes the constructor for all
  future instances, never one instance's privates from outside.

Supersedes the "shared data plane" framing used informally during the
rebuild. Related: #95 (injected model routes), ADR-0036 (data plane).
