# Pattern 03 — Concept-graph edge discipline

**Pattern family:** Concept-graph topology  
**Status:** Initial guidance, subject to review  
**Grounding:** ESA Tenet 3; Axiom 3 — Concept-graph topology  
**Primary concern:** Explicit semantics and constraints for relationships between concepts

## Intent

Ensure that a concept graph uses declared, semantically distinct relationship kinds with explicit direction, inverse behaviour and cardinality constraints. The pattern prevents all relationships from collapsing into generic links or a single parent/child hierarchy.

## Context and problem

A graph can connect concepts in many ways. A hierarchical relationship, an association, an equivalence assertion and a mapping to an external concept do not mean the same thing. If they are represented as an untyped `relatedTo` edge, consumers cannot reliably classify, navigate, compare or reason over the graph.

## Relationship vocabulary

The initial ESA edge-kind inventory is:

| Edge kind | Meaning | Direction and constraint |
|---|---|---|
| `broader` | Target concept is broader in scope than the source concept (the source is narrower) | Directed; inverse of `narrower`; avoid cycles in a strict taxonomy |
| `narrower` | Target concept is narrower in scope than the source concept (the source is broader) | Directed; inverse of `broader`; avoid cycles in a strict taxonomy |
| `related` | Concepts are associated without asserting hierarchy or equivalence | Symmetric for an undirected association unless a more specific relation is defined |
| `equivalent` | Concepts are asserted to have equivalent meaning within a declared scope | Symmetric; transitivity must be justified by the equivalence policy |
| `mapped-from` | Source concept is mapped from an identified external or prior concept | Directional provenance/mapping assertion; not equivalence by default |

The inventory is a starting contract, not a mandate that every graph use every edge kind. A graph declares its permitted subset and any domain-specific refinements.

## Structural rules

1. **Type every edge.** Generic unqualified links are not sufficient for governed semantic relationships.
2. **Declare direction.** State source and target semantics, including inverse properties where applicable.
3. **Declare cardinality.** Specify whether zero, one or many targets are permitted for each edge kind and the scope in which the rule applies.
4. **Constrain hierarchy.** A strict broader/narrower hierarchy should be acyclic. If polyhierarchy is permitted, declare it; do not imply a single-parent tree.
5. **Do not infer equivalence from similarity.** Relatedness, lexical similarity and crosswalk correspondence do not establish equivalence.
6. **Preserve mapping provenance.** A mapped-from edge identifies source scheme, source identifier, mapping authority and confidence or review status where relevant.
7. **Keep concept identity separate from edge identity.** A relationship assertion has its own provenance and lifecycle where the implementation supports it.

## Application procedure

1. Identify the graph's purpose, scope and intended queries.
2. Select the edge kinds required by actual use cases.
3. Define each edge's source/target meaning, direction, inverse, symmetry and cardinality.
4. Establish hierarchy constraints and cycle-detection policy.
5. Define equivalence criteria and mapping provenance requirements.
6. Record the edge-kind inventory as part of the graph's schema or architecture declaration.
7. Validate representative assertions and negative cases against the declared rules.
8. Review the inventory when new consumers or interoperability requirements emerge.

## Worked example

A service concept graph may state that `Managed Connectivity Service` is narrower than `Connectivity Service`; that `Network Assurance Service` is related to `Connectivity Service`; and that a local `Connectivity Service` concept is mapped from a term in an external industry vocabulary. These are three different assertions. The mapping does not automatically declare the two concepts equivalent, and the related edge does not create a taxonomic parent-child relationship.

## Consequences

**Benefits**
- Better semantic precision and more reliable graph navigation.
- Clearer validation and change impact.
- Explicit distinction between classification and interoperability mappings.

**Trade-offs**
- Edge vocabularies require stewardship.
- Cardinality and cycle rules may differ by graph purpose.
- Legacy untyped relationships may require staged migration.

## Anti-patterns

- A graph containing only `parent` and `child` when associative and mapping relationships are required.
- A generic `relatedTo` predicate used for hierarchy, equivalence and mapping alike.
- Treating lexical similarity as equivalence.
- Allowing hierarchy cycles without declaring their interpretation.
- Creating local substitutes for canonical concept identifiers.

## Review questions

- Is every edge type defined and scoped?
- Are direction and inverse semantics unambiguous?
- Are hierarchy cycles and polyhierarchy handled explicitly?
- Are equivalence and mapping assertions supported by evidence?
- Can a consumer distinguish a concept relationship from a formal ontological axiom?

## Related OpenDEA authorities

- [ESA Tenets](../TENETS.md) and [Axiom 3](../axioms/axiom-03-concept-graph-topology.md).
- [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) for concept relationships and profiles.
- [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology) for formal property and axiom definitions.
