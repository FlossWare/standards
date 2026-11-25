# ADR-0034: Runtime Function Namespaces and Service Exposure

## Status
Proposed

## Date
2026-11-25

## Deciders
Flossy

## Context

The FlossWare state root (`~/.FlossWare`, per ADR-0023) grew organically:
function state, data stores, shared infrastructure, and loose one-off
artifacts interleaved at the root; scraper engine scripts copied into a
data-store directory; systemd user units named after the data store
rather than the function that owns them (`corpus-gmail-sync` is a
scraper — harvest-side — that happens to write into the corpus). Two
names existed for one store (a legacy `sources` alias chained through a
symlink), and a second naming pass (`flossware-*` → `corpus-*`) was
applied to units without a convention to anchor it.

At the same time, more FlossWare functionality is being introduced
(harvest-side scrapers and timers, silo-side store verification, a
future ingestion pipeline), and some of it needs to be exposed as
long-running services (REST plus local socket) rather than batch CLIs.
Without a rule, each addition risks another round of "dirs all over the
place" and another unit-rename churn.

## Scope

Applies to the FlossWare persistent state root layout, systemd user
unit names, local socket locations, and the decision of when
functionality is exposed as a service vs. run as a batch job. Covers
all FlossWare runtime components that live under the state root or run
as user units on a workstation.

## Non-goals

- Does not define wire protocols, contract schemas, or REST
  representation rules — see ADR-0031 and ADR-0032.
- Does not apply to Claude Ensemble (separate project with its own
  contracts) or to non-FlossWare tooling (`rh-*` units).
- Does not move Git working trees into the state root (ADR-0023
  non-goal preserved).
- Does not mandate orchestration, supervision, or fleet deployment.

## Decision

### 1. Function/data separation

FlossWare runtime concerns are divided into four namespaces:

| Namespace | Is | Is not |
|---|---|---|
| `harvest` | everything that pulls data in (scrapers, cloners, account syncs, the email monitor that launches scrape lanes) | store verification, ingestion |
| `silo` | store-side verification and query (manifests, URL master index, change detection, the query service over those artifacts) | pulling data, owning the data |
| `corpus` | the store itself — data at rest, organized by vertical (public/ + private/\<vertical\>/) | a service, a process, a unit name |
| `ingest` | consumption of the corpus into downstream indexes/pipelines | pulling, verification |

The `corpus` namespace SHALL NOT name any service, process, or systemd
unit: the store does not run. Components act on it and belong to the
function that owns them.

### 2. State-root layout

Each function gets exactly one self-contained directory, flat at the
state root — code, config, and run state together:

```text
~/.FlossWare/
├── harvest/                        # function: pulling
├── silo-*/                         # function: store verification/query
├── ingest-*/                       # function: consumption (future)
├── corpus/                         # DATA: the store, by vertical
├── models/, personal-records/      # DATA: separate regime, not corpus
├── secrets/, venvs/, backups/, logs/, tools/   # shared infrastructure
└── docs/                           # the root holds zero loose files
```

New functionality SHALL create one new directory at this level and
SHALL NOT write loose files to the root or into another function's
directory. Function directories SHALL NOT be nested under a common
parent (e.g. `functions/`): the state root is already the namespace,
and running services reference these paths.

Data whose access regime differs (re-downloadable runtime dependencies
like model weights; PII-regime records) SHOULD live outside `corpus/`
in their own store directories.

### 3. systemd user unit names

Units SHALL be named `flossware-<function>-<name>`:

- `flossware-harvest-gmail-sync.timer`
- `flossware-harvest-email-monitor.service`
- `flossware-silo-query.service`
- `flossware-silo-manifest.timer`

The `flossware-` prefix groups the whole estate in one
`systemctl --user list-units 'flossware-*'`; the function segment
matches the state-root directory that owns the unit, so a unit's name
tells you where its code lives. `flossware-corpus-*` SHALL NOT be used
(see §1).

### 4. Local sockets

FlossWare service sockets SHALL live under
`$XDG_RUNTIME_DIR/flossware/` (per-user, auto-cleaned at logout),
not `/tmp`: e.g. `$XDG_RUNTIME_DIR/flossware/silo.sock`.

### 5. Batch vs. service exposure

Expensive whole-store operations (manifest builds, URL-master rebuilds,
PDF sweeps) SHALL remain batch CLIs run via timers or finishers that
write artifacts. Only thin, read-only query layers over those artifacts
MAY be exposed as long-running services (REST on localhost plus the
socket above, hot-reloading artifacts on mtime change). A request
SHALL NOT invoke whole-store walks inline.

## Consequences

### Positive
- A unit's or directory's name identifies its owner and function
  without lookups; the estate lists as one `flossware-*` group.
- The store stays pure data (no scripts, no services named after it),
  which keeps access boundaries (public/private/verticals) legible.
- Batch/service split keeps hour-long walks out of request/response
  paths while still giving programmatic consumers cheap queries.
- Future functionality has an obvious home; no more rename churn.

### Negative
- Existing `corpus-*` units (renamed from `flossware-*` one day before
  this ADR) require one more rename pass; batched into the pending
  state-root restructure.
- Slightly longer unit names.

## Alternatives Considered

### `flossware-corpus-*` unit prefix
Rejected — perpetuates naming services after the data store; loses the
function signal; most existing `corpus-*` units are harvest-side.

### Nested `functions/` parent directory
Rejected — running services hardcode state-root paths; nesting adds a
path segment with no behavioral boundary, and the state root already
is the namespace.

### A single `data/` root for all stores
Rejected — `corpus/` already is the common store; merging
re-downloadable runtime dependencies and PII-regime records into it
would blur access, backup, and retention policies that differ per data
class.

### REST for everything, including manifest builds
Rejected — hour-long whole-store walks behind request/response either
time out or require async operation tracking for no consumer benefit;
timers plus artifacts plus a query layer achieve the same outcome.

## Related ADRs
- [ADR-0023](ADR-0023-canonical-flossware-ai-state-root.md) — canonical
  `~/.FlossWare` state root; this ADR extends its layout convention to
  all runtime functions.
- [ADR-0024](ADR-0024-contract-centric-repository-layering-and-naming.md)
  — repository-level naming; this ADR is the runtime counterpart.
- [ADR-0031](ADR-0031-rest-representation-contracts-and-api-evolution.md)
  — REST representation contracts for exposed services.
- [ADR-0032](ADR-0032-language-neutral-multi-protocol-service-contracts.md)
  — multi-protocol service contracts (REST + socket exposure follows
  these).

## Notes

- The corpus layout convention (account-owned verticals, credentials
  never inside the store) is documented in the
  [FlossWare/silo](https://github.com/FlossWare/silo) README.
- The pending state-root restructure (kill legacy `sources` alias,
  relocate scraper engine into `harvest/`, fold the catalog into the
  corpus store, rename units per §3) is tracked locally and executes
  as one pass after running scrape lanes drain.
