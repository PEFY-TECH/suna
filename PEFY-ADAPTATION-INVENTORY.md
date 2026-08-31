# PEFY Suna Adaptation Inventory

This ledger preserves intentional PEFY changes before any reconstruction. Every PEFY-ahead commit or externally coupled adaptation must be classified before disposition.

| Item | Commit / Source | Category A/B/C/D | Provenance | PEFY IP sensitivity | Runtime dependency | Security impact | Replacement target | Upstreamable? | Disposition | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
| Pending inventory | — | — | — | — | — | — | — | — | HOLD | Commit-by-commit classification required |

## Classification rules

### A — Proprietary differentiation
PEFY-authored business logic, workflows, UI/UX, tenant logic, security controls, offline/interoperability behavior, policy, or independent product capabilities. Preserve and port only after provenance review.

### B — Deployment/configuration adaptation
Infrastructure, packaging, environment, routing, deployment, observability, or operational integration. Preserve if still needed, but refactor behind PEFY-owned contracts where possible.

### C — Generic upstreamable fix
Non-confidential fixes with no PEFY proprietary dependency. May be proposed upstream after legal/security review.

### D — Obsolete/superseded
Remove only when equivalent or better behavior is demonstrated by tests and ΩBENCH, with no regression below security floors.

## Provenance rules

- A commit being authored by PEFY does not automatically make all implementation within it independently proprietary if it is derivative of ELv2-covered code.
- Clean-room candidates must be defined from public interfaces, PEFY specifications, independent behavioral tests, and measurable requirements rather than copied implementation.
- Preserve third-party notices and attribution where required.
- Record any external code snippets, patches, generated code, or copied structures explicitly.

## Required completion evidence

- Full ahead-commit list with SHA, author, date, subject, touched paths, and classification.
- Path-level ownership map separating upstream, PEFY modifications, and independent PEFY-native components.
- Security-critical change map.
- License/provenance review for every item retained in a proprietary successor.
- ΩBENCH result for every item marked superseded or replaced.
