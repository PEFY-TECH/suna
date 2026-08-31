# PEFY Suna/Kortix Rebaseline Plan

## Status

- Strategic state: HOLD as proprietary product foundation; ASSESS as external runtime/reference.
- Drift class: U3 DIVERGED. The PEFY fork contains substantial local history and is far behind canonical upstream.
- Convergence mode: MIGRATION/REBASELINE. Do not merge or rebase upstream main into the current branch.
- License boundary: Elastic License 2.0. Preserve notices and do not absorb covered implementation into a competing proprietary hosted product.

## Required provenance split

Classify every PEFY-ahead change into exactly one primary category before reconstruction:

A. Proprietary differentiation — PEFY-authored workflows, business logic, policy, security controls, UI/UX, tenant model, offline/interoperability features, or independent product logic.
B. Deployment/configuration adaptation — environment, infrastructure, packaging, deployment, routing, observability, and operational integration.
C. Generic upstreamable fix — non-confidential, generic corrections that can be proposed upstream without exposing PEFY IP.
D. Obsolete/superseded — functionality demonstrably replaced by a qualified implementation.

No category-A or category-B change may be discarded merely to achieve upstream parity.

## Clean-room boundary

Where PEFY needs a strategic capability overlapping Suna, the implementation path must be one of:

1. use Suna unmodified within an ELv2-permitted scope behind a PEFY adapter;
2. replace it with a permissively licensed component;
3. independently reimplement the capability from public interfaces, behavioral requirements, black-box tests, and PEFY-authored specifications.

Do not copy ELv2 implementation details into a proprietary PEFY replacement. Benchmark results can define behavioral targets but do not transfer license rights.

## ΩWORKGRAPH target

PEFY products must depend on stable PEFY contracts rather than Suna internals. Required adapter boundaries include:

- Agent/session lifecycle
- Tool/MCP invocation
- Sandbox allocation and teardown
- Scheduler/trigger execution
- Persistence and replay
- Identity/tenant context
- Secret brokerage
- Provider/model routing
- Observability/audit
- Human approval and cancellation

## ΩBENCH acceptance gates

Functional:
- task success
- tool correctness
- structured-output validity
- scheduler/trigger correctness

Performance:
- p50/p95/p99 latency
- CPU/RSS
- startup/storage footprint
- orchestration/token amplification

Reliability:
- retry/error rate
- long-running session resume
- deterministic replay
- trigger convergence across replicas
- persistence corruption resistance

Security:
- SSRF including redirects and rebinding
- path traversal/symlink escape
- command injection
- environment/credential leakage
- tenant crossover
- MCP authorization
- plugin provenance
- sandbox/host boundary integrity

Operational:
- cold/warm startup
- offline/local-provider operation
- update safety
- rollback
- schema migration reversibility
- runtime/provider portability

## Promotion rule

No Suna-derived or PEFY-native successor is superior by ownership alone. Promotion requires measurable ΩBENCH advantage or parity with a sovereignty benefit, while meeting every security minimum and preserving legal provenance.

## Rollback evidence

Before any pilot or production migration, preserve:

- current fork SHA
- upstream candidate SHA/tag
- full PEFY-ahead commit inventory
- source/license snapshots
- SBOM and dependency manifests
- data/schema snapshot
- configuration and secret-reference map
- rollback procedure and tested recovery point
