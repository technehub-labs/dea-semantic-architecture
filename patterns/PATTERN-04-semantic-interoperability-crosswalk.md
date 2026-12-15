# Pattern 04 — Semantic interoperability and crosswalks

**Pattern family:** Semantic interoperability  
**Status:** Initial guidance, subject to review  
**Grounding:** ESA Tenets 1–3; Axioms 1–3  
**Primary concern:** Governed exchange of meaning across organisational, sector and ecosystem boundaries

## Intent

Enable two or more semantic authorities to exchange and interpret information without assuming that shared labels imply shared meaning. The pattern makes the source and target scopes, mapping semantics, authority, provenance and change responsibilities explicit.

## Context and problem

Enterprises exchange information with subsidiaries, suppliers, customers, regulators, industry bodies and technology ecosystems. Each party may use different identifiers, definitions, classification structures and ontological commitments. A direct label-to-label substitution can conceal differences in scope, granularity, temporal validity or intended use.

## Forces and decision drivers

- Semantic authorities remain independently governed.
- Mapping may be exact, broader, narrower, related or unresolved.
- Some mappings are valid only for a use case, jurisdiction, product family or time period.
- Source and target assets evolve independently.
- Consumers need to know whether a mapping is authoritative, provisional or merely proposed.

## Architecture

A crosswalk is a governed mapping asset that identifies:

- source and target semantic authorities, versions and scopes;
- source and target identifiers;
- mapping relation and its direction;
- rationale and evidence;
- mapping owner and review status;
- validity interval or applicable conditions, where relevant;
- unresolved differences and known limitations;
- impact and migration action when either side changes.

A mapping is not a replacement vocabulary and does not transfer ownership of the source or target concepts.

## Mapping semantics

| Mapping outcome | Interpretation | Consumer treatment |
|---|---|---|
| Exact / equivalent | Meaning is equivalent within the declared scope | May support substitution within that scope |
| Target broader | Source is narrower than target | Information may be aggregated; detail can be lost |
| Target narrower | Source is broader than target | Requires qualification or decomposition |
| Related | Concepts are associated but not substitutable | Preserve both identities |
| No mapping | No defensible correspondence is established | Keep distinct; do not invent a substitute |

The implementation must bind these outcomes to the relationship vocabulary of the owning Concepts Model or ontology contract. This pattern does not introduce a competing formal relation schema.

## Application procedure

1. Identify the source and target authorities and pin the versions being mapped.
2. Compare definitions, scope, granularity, context and lifecycle state, not labels alone.
3. Assign a mapping outcome and document the rationale.
4. Record provenance, accountable owner, review state and any contextual validity.
5. Identify lossy mappings and define transformation or exception handling where needed.
6. Validate the crosswalk with representative source and target cases and the intended consumers.
7. Publish the mapping as a separately governed asset or as an approved component of its owning semantic asset.
8. Reassess mappings when either authority changes; never silently carry forward a mapping after a breaking semantic change.

## Worked example

An operator maps a local `Network Service` concept to an industry vocabulary. The local concept includes both connectivity and assurance obligations, while the external concept covers connectivity only. The mapping is therefore not exact equivalence. The crosswalk records the narrower scope of the external target, explains the excluded assurance meaning and warns consumers against using the target as a lossless substitute.

## Consequences

**Benefits**
- Interoperability without forced convergence on one vocabulary.
- Traceable and reviewable mappings.
- Explicit handling of semantic loss and unresolved differences.

**Trade-offs**
- Mapping assets add maintenance obligations.
- Some correspondences remain contextual or contested.
- Independent version changes require active impact review.

## Anti-patterns

- Mapping by label similarity alone.
- Declaring all source terms equivalent to their nearest target term.
- Omitting source and target versions.
- Treating a crosswalk as permission to redefine an external authority.
- Retaining mappings after a breaking source or target change without reassessment.

## Review questions

- Are both authorities and versions identified?
- Is the mapping relation semantically precise?
- Is lossiness visible to consumers?
- Are ownership, evidence and review status recorded?
- Is there a trigger for revalidation when either side changes?

## Related OpenDEA authorities

- [Axioms](../axioms/README.md), particularly vocabulary governance and concept-graph topology.
- [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) for concept identities and mappings.
- [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology) for formal ontology alignments and axioms.
- [Assessment Registry](https://github.com/Assessment-Models/assessment-registry) where eligible mapping assets are registered.
