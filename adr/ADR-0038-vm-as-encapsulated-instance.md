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

## Amendment 2 (2026-12-04): two axes, and construction from an instance spec

**Axis 1 — implementation pluggability.** Dependencies bind to CONTRACTS
with multiple realizations (ADR-0024 families): queue (redis | postgres
| …), coverage (lmdb | postgres), vectors (qdrant | pgvector),
persistence. The engine speaks only the contract, never an
implementation's dialect.

**Axis 2 — internal or external placement.** Each binding points at a
member the instance hosts (internal) or an external service (managed
cloud, another box, another instance's interface). Placement is wiring
alone — invisible to the engine, decided per construction.

**Construction.** Today's wiring is static (hand-stamped env files).
The constructor argument is an **instance spec** — a single declarative
artifact (per-VM, stored on the instance's disk, written at first
construction):

```yaml
# ensemble-01.spec.yaml (the only hand-authored artifact)
queue:   {impl: redis, placement: internal}
coverage:{impl: lmdb,  placement: external, ref: "laptop-02 ledger"}
models:  {routes: [gpu-embed, enmaas(internal_only)], placement: mixed}
feed:    {impl: gateway-method, placement: internal}
```

The factory consumes the spec: it constructs ONLY the members marked
internal, and GENERATES every derived artifact (gw.env, unit
environments, secrets references) from it. Today's static files become
generated outputs, not hand-edited config. A default spec (all-internal,
today's wiring) means construction without a spec reproduces current
behavior exactly. Reboot = re-read spec + start. Re-wire = edit spec +
reconstruct derived files. The spec is the persistent wiring the
instance reboots from.

## Amendment 3 (2026-12-04): provisioners — the HOW travels with the realization

The spec declares WHAT (contract, realization, placement, params). Each
FAMILY REPO ships its realization's provisioner — the HOW: install,
configure, tune, register boot, verify:

- `queue-python-redis/provision.sh` — container creation with
  maxmemory/noeviction from spec params (tonight's lessons become the
  DEFAULT PARAMS, inherited by every future instance by construction)
- `queue-python-postgres/provision.sh` — schema, indexes, SKIP LOCKED
  tuning: a different HOW behind the same WHAT
- silo / vectordb / lexicalsearch families likewise

The FACTORY is a thin spec interpreter: dispatch to each bound
realization's provisioner with its params, then generate the derived
env/config. Today's monolithic `ensemble-vm-stack.sh` dissolves into
the per-family provisioners it currently hardcodes.

## Amendment 4 (2026-12-04): substrate is a spec axis

The instance is substrate-agnostic; the spec declares it:
`substrate: vm-with-containers | containers-on-host | systemd-vm |
chroot`. ISOLATION REQUIREMENTS pick the substrate: public instances
take the hard VM boundary (untrusted surface, model containment);
internal instances on trusted hosts can be flat containers (no VM
memory tax); edge hardware takes the chroot pattern. Containers
inside the VM are packaging convenience, not dogma (the gateway runs
as a plain systemd unit). The engine stays outside all substrates on
bare metal — silicon doesn't virtualize.
