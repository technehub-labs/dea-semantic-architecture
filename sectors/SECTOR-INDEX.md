# Sectors — Index

> **Status:** placeholder. Sector content lands in Phase 2–3 (telecom operator + cloud service provider), Phase 6 (banking, healthcare, government).

## Queued sectors

| Sector | Status | Phase |
|---|---|---|
| `telecom-operator/` | queued | Phase 2 (paired with CR-EO-02) |
| `cloud-service-providers/` | queued | Phase 3 (paired with CR-EO-03) |
| `banking/` | queued | Phase 6 |
| `healthcare/` | queued | Phase 6 |
| `government/` | queued | Phase 6 |

The telecom-operator structure is governed by [CR-ESA-02](../change-requests/CR-ESA-02.md) and is delivered incrementally, not as a pre-created empty tree:

- `README.md` and `tenets/01-sector-declaration.md` — Phase 2.1.
- `tenets/` sector extensions — Phase 2.2.
- `vocab/`, `taxonomy/`, `thesaurus/` and `kg/`, separated by `business/` and `technology/{reusable,type,domain}/` — Phases 2.3a–2.3d.
- `tenets/04-edge-kind-inventory.md` — Phase 2.4.
- `governance/vocabulary-lifecycle.yaml` — Phase 2.5.
- `registry-entry.yaml` — Phase 2.6, coordinated with Assessment Registry.

Other sector structures are defined by their own approved sector change requests. Do not infer a common folder layout from this index.

Sector content is **authored via a sector-content CR** (e.g. `CR-ESA-02` for telecom operator), not directly into this repo without a CR.