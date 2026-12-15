# Patterns — Index

**Status:** Five initial architectural guidance patterns were delivered under CR-ESA-01 Phase 4 (PR #4). They operationalise the Phase 1 grounding and remain initial guidance subject to sector review; they are not a separately approved normative standard.

## How to use this library

Start with the pattern whose architectural concern matches the design decision. Each pattern defines intent, context, forces, structure or rules, an application procedure, a worked example, consequences, anti-patterns, review questions and links to the relevant OpenDEA authorities.

Patterns are reusable guidance, not mandatory implementation blueprints. Apply only the elements justified by the scope and record deliberate deviations. A sector asset may specialise a pattern, but must preserve its underlying semantic distinctions or explain why a controlled extension is needed.

## Pattern families and published guidance

| Family | Pattern | Architectural concern |
|---|---|---|
| Semantic layer architectures | [Pattern 01 — Semantic-layer architecture](./PATTERN-01-semantic-layer-architecture.md) | Distinguishes terms, vocabularies, taxonomies, thesauri, ontologies and knowledge graphs; declares interfaces and governance. |
| Vocabulary governance | [Pattern 02 — Vocabulary lifecycle governance](./PATTERN-02-vocabulary-lifecycle-governance.md) | Defines ownership, identifiers, versions, lifecycle transitions, compatibility and deprecation paths. |
| Concept-graph topology | [Pattern 03 — Concept-graph edge discipline](./PATTERN-03-concept-graph-edge-discipline.md) | Declares relationship kinds, direction, symmetry, cardinality and hierarchy constraints. |
| Semantic interoperability | [Pattern 04 — Semantic interoperability and crosswalks](./PATTERN-04-semantic-interoperability-crosswalk.md) | Governs mappings across independent semantic authorities without assuming equivalence from labels. |
| Knowledge-graph architecture | [Pattern 05 — Federated knowledge-graph architecture](./PATTERN-05-federated-knowledge-graph-architecture.md) | Defines domain authority, semantic contracts, identity, provenance, access and federation behaviour. |

## Common grounding

All five patterns are grounded in the three ESA tenets and their axiom records:

1. **Semantic-layer discipline** — semantic artefacts have distinct architectural roles.
2. **Vocabulary governance** — shared meaning evolves through explicit ownership and lifecycle.
3. **Concept-graph topology** — relationships are typed and governed, not reduced to generic links.

A pattern may reference more than one tenet because semantic architecture concerns overlap. Cross-references identify the primary grounding for each pattern.

## Authority boundaries

- ESA owns the architectural patterns and the organisation/governance of semantic assets.
- The [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) owns concept entries and conceptual relationships.
- [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology) owns formal ontological commitments, including OWL/RDF classes, properties and axioms.
- The [Metamodel](https://github.com/technehub-labs/dea-metamodel) owns canonical enterprise entity and relationship contracts.
- The owning dea-catalog-* repository holds governed instances of its allocated catalogue entity types.

**Important distinction:** these documents are ESA architectural guidance patterns. They are not ArchitecturePattern catalogue records and do not replace the entity admission, evidence and provenance requirements of [dea-catalog-patterns](https://github.com/technehub-labs/dea-catalog-patterns). If a particular reusable pattern is to be represented as a governed catalogue entity, that record belongs in the catalogue and must conform to its own metamodel allocation and record standard.

## Status and evolution

These are initial guidance versions. They should be reviewed against sector application, cross-pillar consistency with EO, and practical use in the Concepts Model and catalogues. Material changes are made through repository change control; pattern changes must preserve traceability to the tenets, axioms and affected consumers.

CR-ESA-01 Phase 4 documentation delivery is complete: the five-pattern library (PR #4), [specialized-asset playbook](../BUILD-A-SPECIALIZED-ASSET.md) (PR #5) and [governance guide](../GOVERNANCE.md) (PR #6) are published. Pattern review, sector validation and any future normative promotion remain separate governance decisions.
