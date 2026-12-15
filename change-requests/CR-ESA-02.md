# CR-ESA-02 — Telecom-Operator Enterprise Semantic Architecture (Phase 2)

> **Paired with [CR-EO-02](https://github.com/technehub-labs/dea-ontology/blob/main/change-requests/CR-EO-02.md)** — telecom-operator sector content lands in lock-step across both pillars. The two CRs share Phase boundaries and a single phase-pick menu; review both before proceeding.

## Status

- **State:** Proposed — paired phase plan and decision register reconciled; implementation awaits explicit phase selection and required decisions.
- **Series tag:** `CR-ESA` (Enterprise Semantic Architecture).
- **Sibling CR:** `CR-EO-02` (telecom-operator Enterprise Ontology) — same phase boundaries; this CR's semantic-layer architecture references CR-EO-02's area + reusability split.
- **Predecessors:** `CR-ESA-01` (Phase 1 MERGED — `4ffff6a` on `technehub-labs/dea-semantic-architecture`); `CR-AR-01` (Phase 1 MERGED — assessment-registry scope extension runtime enables `asset_class: semantic` registration).
- **Successors (parked):** CR-ESA-03 (cloud service provider sector — paired with CR-EO-03); CR-ESA-04 (Phase 4 promotion of `dea-catalog-ontologies` — fintech + healthcare semantic-architecture parallel); CR-ESA-05 (Phase 6 ESA Maturity Assessment on `Assessment-Models/dea-catalog-assessment-tools`).
- **Visibility target:** Private at land; promoted to public after this Phase ships (mirroring ESA-1 / EO-1 promotion pattern).
- **Phase authority:** Shared phase plan and decision register in this CR are mirrored in CR-EO-02; paired PRs are required for each phase.

## Primary objective

Deliver the first sector-specific **Enterprise Semantic Architecture asset** under [`technehub-labs/dea-semantic-architecture`](https://github.com/technehub-labs/dea-semantic-architecture) — for the **telecom operator** sector — with a structural separation between the **business-area** and the **technology-area** of the sector, and within the technology-area an explicit subset of **natively-reusable big topics** that are referenced (not redefined) from the EO-owned shared primitives at the location selected under D-06 (CR-EO-02's `reusable/` subset).

The deliverable establishes the pattern every future sector semantic-asset follows; the telecom choice is the proving ground for the area + reusability split on the semantic-architecture side.

## Why now

ESA-01 Phase 1 grounded the discipline (CHARTER + TENETS + three axioms with ECF derivation). Without a first sector, the discipline has no concrete instantiation. Telecom was chosen as the first pair because:

1. The sector has the deepest existing semantic-asset ecosystem in industry (TMForum SID/ODA, GSMA, ONF, 3GPP, MEF, ETSI ZSM).
2. The reuse-from-existing is highest here, and the cross-sector reuse case for the technology-area is strongest here (telecom radio/RAN, OSS/BSS, charging, identity, network-as-a-service primitives are reused by other sectors).
3. ESA must demonstrate it can organise meaning around the same area + reusability axes that EO formalises — otherwise the two pillars drift.

The user's 2026-08-27 directive specified the architectural split:
> "For the telecom ontology we need to separate business-area from technology-area in order to manage the evolution. Also within technology area there will be the key big topics that are natively reusable, and those that are technology type and domain specific."

This CR implements that directive on the semantic-architecture side, paired with CR-EO-02 on the ontology side.

## Architectural principle

**The telecom-operator Enterprise Semantic Architecture asset is organised along the same two orthogonal axes that CR-EO-02 uses: area (business / technology) and reusability (reusable / type / domain).**

### Axis 1 — area (business / technology)

The semantic-layer stack (vocabulary → taxonomy → thesaurus → ontology → knowledge graph) is duplicated *within each area*, not collapsed into a single asset. This mirrors EO-02's `ontology/business/` vs `ontology/technology/` split.

| Area | Semantic layers | ESA asset |
|---|---|---|
| **business-area** | `vocab/business/`, `taxonomy/business/`, `thesaurus/business/`, `kg/business/` (the ontology layer is imported from EO-02's `ontology/business/`) | `sectors/telecom-operator/business/` |
| **technology-area** | `vocab/technology/reusable/`, `vocab/technology/type/`, `vocab/technology/domain/`, plus the same taxonomy / thesaurus / kg split | `sectors/telecom-operator/technology/` |

### Axis 2 — reusability (within technology-area only)

The reusable big-topic vocabularies / taxonomies are referenced (not redefined) from the EO-owned shared primitives at the location selected under D-06. The technology-type vocabularies are sector-internal (reused across operators but not promoted cross-sector). The domain-specific vocabularies are operator-private extensions.

| Subset | ESA-side role | EO-side parallel |
|---|---|---|
| **natively-reusable big topics** | Vocabularies / taxonomies / thesauri referencing the EO shared primitives (skos:Concept + skos:broader + skos:related edges referencing the EO `owl:Class` and `owl:ObjectProperty` definitions). | EO axioms in `ontology/technology/reusable/`. |
| **technology-type** | Vocabularies / taxonomies for telecom-type concerns (3GPP NFs, TMForum SID entities, GSMA identifiers) — referenced from EO axioms in `ontology/technology/type/`. | EO axioms in `ontology/technology/type/`. |
| **domain-specific** | Operator-private vocabularies — placeholder namespace + README; populated by individual operators. | EO stubs in `ontology/technology/domain/` only. |

### Why the split (mirrored from CR-EO-02)

1. **Evolution management.** Business-area semantic assets change slowly (vocabulary additions for new products); technology-area semantic assets change faster (vocabulary additions for new network functions). Conflating them creates noisy change logs. Separating them lets each area evolve at its own cadence.
2. **Reuse factoring.** The natively-reusable subset is the *prime candidate* for cross-sector promotion on the ESA side (vocabularies that span sectors). Until you explicitly separate it, you cannot factor it out.
3. **Cross-discipline discipline.** ESA must mirror the same axes as EO. If ESA collapsed them and EO split them, the semantic-layer architecture would drift from the formal ontology. Paired CRs prevent drift.

## Scope

### In scope

- The paired phases defined in the Shared phase plan and governed by the Shared decision register.
- ESA owns the semantic-architecture organisation of telecom-sector meaning: vocabularies, taxonomies, thesauri, knowledge-graph assertions, semantic-layer metadata, concept-graph topology and vocabulary lifecycle declarations.
- EO owns formal ontology axioms, ontology imports and external ontology mappings. ESA references EO-owned formal definitions and mappings where appropriate; it does not duplicate them.

### Out of scope

- Formal OWL/RDF ontology axioms and ontology engineering decisions, owned by CR-EO-02.
- Other sectors, including cloud service providers, banking, healthcare and government, which require separate paired CRs.
- Operator-private production vocabularies, configurations and deployment-instance data. Phase 2.3d establishes extension boundaries only.
- Registry admission decisions, which remain owned by Assessment Registry even when both sector repositories provide registration material.

## Boundaries with sibling CRs

| Concern | Owner | Cross-ref |
|---|---|---|
| Telecom semantic-layer architecture (this CR) | ESA-02 | EO-02 axioms implement ESA-02 semantic-layer architecture |
| Telecom formal OWL/RDF axioms + area + reusability split | EO-02 | ESA-02 semantic-layer architecture references EO-02 area split |
| Sector upper-ontology choice + reasoning profile | EO-02 | ESA-02 vocabulary governance respects EO-02 profile |
| Sector lifecycle policy (semver + mapping-to-replacement) | EO-02 | ESA-02 vocabulary lifecycle policy aligns with EO-02 ontology lifecycle |
| Cross-sector reusable technology primitives | EO-02 (at the location selected under D-06) | ESA-02 vocabularies / taxonomies / thesauri reference the shared primitives |
| Cross-ontology mappings (TMForum SID, 3GPP, GSMA, …) | EO-02 | ESA-02 `kg/` instances reference the EO-02 mappings |
| Registry entry for telecom sector | EO-02 + ESA-02 (paired) | Both register through AR (CR-AR-01) |
| Phase 4 promotion of `dea-catalog-ontologies` (fintech + healthcare) | CR-EO-04 / CR-ESA-04 | Telecom patterns inform promotion mechanics |

## Design constraints

1. **Two-axis split is non-negotiable.** Per the 2026-08-27 directive (same as CR-EO-02). Every vocabulary / taxonomy / thesaurus / KG file declares its area and reusability classification in the asset's frontmatter / metadata.
2. **No conflation across the split.** Business-area semantic assets must not import technology-area semantic assets; technology-area semantic assets may import business-area semantic assets only when the technology serves the business. The directionality is one-way: business-area is upstream.
3. **Reusable subset is referenced, not redefined.** Per shared decision D-06, the natively-reusable big topic vocabularies are *references* to the EO shared primitives — never copies. Violations (i.e. redefined vocabularies that mirror EO primitives) are non-conformant.
4. **Concept-graph edge-kind inventory per Axiom 3.** Every sector concept graph declares its edge-kind inventory with cardinality rules. Concept graphs with no edge-kind discipline are non-conformant.
5. **Vocabulary governance per Axiom 2.** Every vocabulary declares its lifecycle policy (proposed → candidate → active → legacy → deprecated → retired), owner, deprecation path.
6. **Methodical + incremental.** Per the 2026-08-27 directive. Each phase lands in a single PR with full scorecard + verification; no big-bang rollouts.
7. **No content outside the telecom sector.** This CR ships telecom content only. Cloud-service-provider and other sectors are deferred to CR-EO-03+.
8. **Land-as-authored.** This CR doc ships verbatim into `change-requests/CR-ESA-02.md`. Sector content lands in paired ESA/EO sector folders; both follow the shared decision register and paired phase-gate review before any Phase 2.x PR is opened.

## Phasing rule (per the 2026-08-27 directive)

Every Phase 2.x PR for the telecom-operator sector MUST satisfy four explicit, visible conditions before it can be merged. These conditions are non-negotiable; they exist to ensure the area + reusability split and the evolution path are *demonstrable* in every PR, not merely declared in the CR doc. The ESA side mirrors the EO side verbatim (the corresponding shared phasing rule in CR-EO-02); both CRs enforce the same rule on their respective sides.

| # | Condition | What it produces (visible artifact) | Why |
|---|---|---|---|
| **PR-1** | **Visible deliverable.** Each PR ships a governed, reviewable artifact. For Phase 2.1, the sector README and declaration tenet are the formal declaration artifacts; later phases add semantic-layer or ontology records, mappings and manifests as specified. | The diff for the PR is the deliverable; reading the diff shows the split in action. | Splits that live only in docs drift. The artifact is the proof. |
| **PR-2** | **Visible evolution path.** Each PR's `CHANGELOG.md` entry in `sectors/telecom-operator/` shows the prior state → new state delta in tabular form, naming every vocabulary / taxonomy / thesaurus / KG assertion / edge-kind rule that changed. | A row per PR with columns `what`, `where` (ECF cell / tenet / edge kind / vocabulary), `area` (business / technology-reusable / technology-type / technology-domain), `why`, `impact on reusable subset` (none / added / reclassified / deprecated). | Evolution cannot be managed if it is not visible. The table makes the split auditable. |
| **PR-3** | **Visible split.** The PR diff must demonstrate the area + reusability classification for every new artifact: the frontmatter / metadata block on every semantic-layer file declaring the area + reusability; the directory placement under `vocab/{business,technology/{reusable,type,domain}}/`, `taxonomy/{...}/`, `thesaurus/{...}/`, `kg/{...}/`. | One PR cannot add a business-area vocabulary that *also* declares itself technology-reusable — the split is enforced by the directory + the frontmatter, not by convention. | Conflation across the split is the failure mode the directive targets; making it visible prevents it. |
| **PR-4** | **Visible evolution path before content lands.** Phase 2.1 (sector README + sector declaration tenet) explicitly shows the evolution path of the sector: the order in which subsequent phases add content, the reusability-subset boundary that gates Phase 2.3b, the cross-sector candidate list. Phase 2.2 (tenet extensions) explicitly shows the evolution path of each tenet extension: which base axiom it extends, which ECF cells it populates, what triggers a reclassification. | A reader of `sectors/telecom-operator/README.md` + `tenets/` files can answer "what changes next, and why" without reading the CR doc. | Evolution managed visibly is evolution managed. The CR is a planning artifact; the sector folder is the running record. |

### PR-gate checklist (every Phase 2.x PR)

Each PR's description MUST include:

```
## PR-gate checklist (CR-ESA-02 / CR-EO-02 Phasing rule)

- [ ] PR-1 — Visible deliverable: list every new governed artifact under `sectors/telecom-operator/...` with a one-line summary; Phase 2.1 declaration documents qualify as the formal artifacts
- [ ] PR-2 — Visible evolution path: include a CHANGELOG.md delta table (what / where / area / why / impact on reusable subset)
- [ ] PR-3 — Visible split: confirm the Phase 2.1 declaration records the classification; from Phase 2.3 onward confirm each semantic artifact has classification in metadata / directory placement
- [ ] PR-4 — Visible evolution path before content lands: confirm the previous phase's evolution-path declaration is updated by this PR (cite the file + line)
- [ ] Cross-pillar coherence: confirm any vocabulary / taxonomy / thesaurus that references an EO axiom declares the cross-reference (so the EO-02 paired PR can pick it up)
```

A PR that fails any of the four conditions is non-conformant; review is blocked until the conditions are met. The CR-EO-02 paired CR applies the same rule on the formal-ontology side.

### Reclassification protocol (Constraint 6 + Phasing rule)

When a sector semantic asset moves between reusability classifications (e.g. a vocabulary originally in `vocab/technology/type/` is later identified as cross-sector reusable and moves to `vocab/technology/reusable/`), the move is itself a Phase. It triggers:

1. A sector-tenet amendment citing the new ECF cells populated.
2. A CHANGELOG.md delta row with `impact on reusable subset: reclassified`.
3. A mapping-to-replacement declaration (Axiom 2 of ESA-01 — vocabulary governance) on the original location, so consumers that referenced the old vocabulary continue to resolve.
4. A registry entry update (CR-AR-01 §Phase 1 axes coherence).

Reclassification is **not** a silent rename; it is a first-class lifecycle event under the phasing rule. The paired EO-side reclassification follows the same protocol on the formal-ontology side.



## Shared phase plan

CR-ESA-02 and CR-EO-02 are delivered as paired, phase-aligned changes. A phase may contain repository-specific artifacts, but both sides must be reviewed together and their paired PRs must identify the same phase. There is no separate final phase in which one repository retroactively delivers the other's work.

| Phase | Shared objective | ESA deliverable | EO deliverable |
|---|---|---|---|
| **2.1** | Sector declaration and evolution path | sectors/telecom-operator/README.md; tenets/01-sector-declaration.md; sector CHANGELOG.md | sectors/telecom-operator/README.md; tenets/01-sector-declaration.md; sector CHANGELOG.md |
| **2.2** | Sector commitments and foundational declarations | Extensions to the three ESA tenets, with ECF derivations and area/reusability implications | Extensions to the three EO tenets, with ECF derivations; upper-ontology and reasoning-profile decisions recorded here |
| **2.3a** | Business-area semantic foundation | Business vocabularies, taxonomy, thesaurus and KG assertions | Business-area ontology axioms |
| **2.3b** | Natively reusable technology topics | ESA semantic-layer assets that reference, never copy, the shared primitives selected under D-06 | Reusable technology ontology axioms and their shared-primitive import/reference contract |
| **2.3c** | Telecom technology-type topics | Telecom-specific/type vocabularies and semantic-layer assets | Telecom technology-type ontology axioms |
| **2.3d** | Operator/domain-specific extension boundary | Domain-specific namespace and README stubs only; operator content remains out of scope | Domain-specific namespace and README stubs only; operator content remains out of scope |
| **2.4** | Cross-model relationships and interoperability | Concept-graph edge-kind inventory, directionality and cardinality rules | External ontology mappings, alignment assertions and mapping provenance |
| **2.5** | Lifecycle and compatibility governance | Vocabulary lifecycle declarations, ownership and deprecation/replacement paths | Ontology lifecycle, versioning and compatibility declarations |
| **2.6** | Coordinated registry publication | ESA semantic asset registration material and paired registry submission | EO ontological asset registration material and paired registry submission |

**Phase 2.1 is deliberately limited to declaration.** It does not decide the upper ontology, reasoning profile, reusable-topic membership, mapping targets, or registry schema. Those decisions are recorded in the decision register below and resolved at their assigned phase gates.

**Per-file metadata is incremental, not deferred.** Every ontology file introduced in Phases 2.3a–2.3d must carry the required oecc header from its first commit. The same applies to ESA semantic-layer metadata and area/reusability classification. Phase 2.5 governs lifecycle policy; it is not a catch-up phase for missing structural metadata.

**Paired delivery rule:** each phase is one coordinated delivery unit. Where implementation requires two PRs, both PR descriptions reference the paired PR, use the same phase identifier, and are reviewed against the same decision register and phase acceptance criteria. Phase 2.6 additionally requires coordination with Assessment Registry; a local manifest is not registry admission.

## Shared decision register

The following numbered decisions replace the informal and undefined numbered-pick references in the original drafts. The register is authoritative for both CRs. A decision is not considered selected merely because options or a recommendation are documented here. Unless marked baseline, it remains open until explicitly approved in the paired CR review.

| ID | Decision | Options / decision criteria | Decision gate | Status |
|---|---|---|---|---|
| **D-01** | Area and reusability classification | Baseline: business-area versus technology-area; only the technology area is subdivided into reusable, type and domain. Classification is mutually exclusive for each asset at a given version. | Phase 2.1 | **Baseline agreed by this paired CR** |
| **D-02** | Sector ownership and accountable design authority | Name a sector asset owner and accountable review authority; if no named design partner is available, retain an explicit unassigned/TBD state and do not imply approval or ownership. | Before Phase 2.1 merge | **Open** |
| **D-03** | Upper-ontology alignment | Options include no external upper ontology (none) or a justified alignment to a named upper ontology. Evaluate semantic fit, licensing, governance, interoperability and migration cost. No candidate is preselected. | Phase 2.2 | **Open** |
| **D-04** | Reasoning profile | Select a profile only after ontology scope, expressivity needs, expected scale and reasoner/tool support are assessed. OWL 2 EL is a candidate, not a default decision. | Phase 2.2, before Phase 2.3a ontology axioms | **Open** |
| **D-05** | Reusable technology-topic selection | Select no more than 5–8 initial topics. Each must be demonstrably cross-sector reusable or supported by a documented cross-sector roadmap; distinguish genuinely shared concepts from telecom-specific implementations. | Phase 2.3b | **Open** |
| **D-06** | Shared primitive location and authority | Choose either a dedicated eo-shared-technology-primitives repository or a governed reusable area in dea-ontology. Decide ownership, identifiers, versioning, imports and change control before reusable axioms are authored. ESA references the selected authority; it does not copy its definitions. | Before Phase 2.3b | **Open** |
| **D-07** | External mapping targets and scope | Candidate sources include TM Forum SID, 3GPP, GSMA and other justified standards. Select a bounded target set using authority, version availability, licensing, scope relevance and mapping maintenance cost. Do not infer endorsement of ODA or any candidate source. | Phase 2.4 | **Open** |
| **D-08** | Lifecycle ownership and compatibility policy | Assign accountable owners; define versioning, compatibility, deprecation, replacement and provenance rules consistently for vocabularies and ontology assets. | Phase 2.5 | **Open** |
| **D-09** | Registry publication contract | Confirm eligible asset classes, required manifest fields, compatibility axes and admission workflow with Assessment Registry. Local files do not constitute registry admission. | Phase 2.6 | **Open** |

### Decision control

1. D-01 is the agreed architectural baseline and must be reflected consistently in both sector declarations.
2. D-02 must be resolved before Phase 2.1 is merged; an explicit TBD may be recorded only if the governance authority accepts an unassigned owner state.
3. D-03 and D-04 must be resolved before formal ontology axioms are authored in Phase 2.3a.
4. D-05 and D-06 must be resolved before Phase 2.3b.
5. D-07 must be resolved before Phase 2.4 mappings are authored.
6. D-08 and D-09 must be resolved before Phase 2.5 and Phase 2.6 respectively.
7. Any change to a selected decision is a governed change recorded in both CRs and the relevant sector changelogs. A decision in one repository does not silently amend the paired repository.

## Definition of Done for this proposal PR

## Definition of Done for this proposal PR

This proposal PR ships ONLY:

1. Repository state — `technehub-labs/dea-semantic-architecture` at Phase 1 merged state (currently `4ffff6a`).
2. `change-requests/CR-ESA-02.md` (this doc, verbatim).
3. `change-requests/README.md` row linking this CR.

**Not shipped in this PR:** sector content (lives in Phase 2.1–2.7); vocabulary governance declarations (Phase 2.5); registry entry (Phase 2.6); EO-side sector content (CR-EO-02, parallel).

## Risks

1. **Over-decomposition of the reusable subset.** Risk: the natively-reusable set becomes so large it is no longer "minimal at first." Mitigation: hard cap of 5–8 topics for Phase 2.3b; selection criteria must clear "used in at least one other sector candidate" bar or be on a documented cross-sector roadmap (mirrored from CR-EO-02).
2. **Concept-graph cardinality drift.** Risk: the edge-kind inventory declared in Phase 2.4 diverges from how operators actually model their telecom-domain concepts. Mitigation: edge-kind inventory cites the same ECF cells as Axiom 3; cross-checked with TMForum SID concept-graph conventions.
3. **Reusable-reference vs redefinition.** Risk: sector semantic assets redefine vocabularies that should have referenced EO shared primitives. Mitigation: explicit Constraint 3; CI lint that flags vocabularies whose labels match EO primitive labels without a reference declaration.
4. **Cross-sector vocabulary scope creep.** Risk: TMForum SID, GSMA, ONF, 3GPP, MEF, ETSI ZSM, ODA — too many vocabularies to reference in one cycle. Mitigation: Phase 2.3b references the D-07 approved mapping-target selections only; additional references ship in a separately approved later sector phase.
5. **Drift from EO side.** Risk: ESA-02 area + reusability split diverges from EO-02 area + reusability split. Mitigation: paired CRs with shared decision D-01 (area + reusability classification scheme); the two sectors mirror each other.
6. **Empty Phase 2.1 perception.** Risk: Phase 2.1 (sector README + sector declaration tenet) looks trivial. Mitigation: the sector README carries the area + reusability classification framework, which is the structural foundation — every subsequent semantic-layer file inherits from it.

## Decision status

Decision status and approval gates are maintained in the shared decision register above. No open decision is silently treated as selected.

## References

## References

- [CR-ESA-01 — Enterprise Semantic Architecture umbrella](https://github.com/technehub-labs/dea-semantic-architecture/blob/main/change-requests/CR-ESA-01.md) (MERGED Phase 1).
- [CR-EO-02 — Telecom-Operator Enterprise Ontology (paired)](https://github.com/technehub-labs/dea-ontology/blob/main/change-requests/CR-EO-02.md).
- ECF: [`technehub-labs/dea-metaframework`](https://github.com/technehub-labs/dea-metaframework).
- Concepts Model: [`technehub-labs/dea-concepts-model`](https://github.com/technehub-labs/dea-concepts-model).
- Metamodel: [`technehub-labs/dea-metamodel`](https://github.com/technehub-labs/dea-metamodel) (CR-8; 1.0.0).
- Sibling: CR-ESA-01 (Enterprise Semantic Architecture grounding — MERGED Phase 1).
- Parallel: CR-AR-01 (assessment-registry scope extension runtime — MERGED Phase 1).
- Predecessor (Phase 4 promotion target): [`technehub-labs/dea-catalog-ontologies`](https://github.com/technehub-labs/dea-catalog-ontologies).
