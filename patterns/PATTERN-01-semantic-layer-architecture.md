# Pattern 01 — Semantic-layer architecture

**Pattern family:** Semantic layer architectures  
**Status:** Initial guidance, subject to review  
**Grounding:** ESA Tenet 1; Axiom 1 — Semantic-layer discipline  
**Primary concern:** Deliberate separation of semantic artefacts by purpose and commitment

## Intent

Establish an explicit architecture for the semantic artefacts used within a bounded enterprise, sector or domain. The pattern prevents terms, vocabularies, classifications, associative structures, formal ontologies and knowledge graphs from being treated as interchangeable representations.

## Context and problem

A domain may contain labels, definitions, classification schemes, synonym relationships, formal constraints and instance assertions. When these are placed in one undifferentiated model, their distinct purposes become unclear. Changes to a label can be mistaken for changes to a concept; a taxonomy may be treated as an ontology; and instance data may become coupled to an unstable vocabulary.

## Forces and decision drivers

- Different artefacts have different owners, change rates and assurance requirements.
- Consumers need stable identifiers and explicit semantic contracts.
- Not every domain requires every layer.
- Layers must be related without implying that each implementation is a mandatory sequential transformation.
- Formal ontological commitments must remain under the Enterprise Ontology authority.

## Structure

The architecture distinguishes the following concerns:

| Concern | Responsibility | Boundary |
|---|---|---|
| Terms | Lexical forms, labels, aliases and identifiers | Not sufficient by themselves to establish a governed concept |
| Vocabulary | Defined terms and preferred labels in a bounded scope | Does not itself impose a classification hierarchy |
| Taxonomy | Classification through broader/narrower relations | Does not represent every associative or logical relation |
| Thesaurus | Associative and equivalence relationships | Does not replace formal logical constraints |
| Ontology | Classes, properties, axioms and formal commitments | Formal assertions are owned by EO |
| Knowledge graph | Connected assertions and instances | Graph storage, query and runtime are implementation concerns |

Cross-cutting governance applies to each governed artefact: scope, owner, identifier policy, version, provenance, lifecycle, compatibility and replacement path.

## Application procedure

1. Define the subject scope, intended consumers and authoritative source boundaries.
2. Inventory the semantic artefacts already in use; identify duplicates and overloaded structures.
3. Assign each artefact to a semantic concern and state its purpose.
4. Select only the layers needed. Record omitted layers and the reason for omission.
5. Declare the interfaces between layers, including identifiers, reference rules and transformation or mapping responsibilities.
6. Assign an owner and lifecycle policy to every governed artefact.
7. Place concept definitions in the Concepts Model, formal axioms in EO, and instantiated catalogue content in its owning catalogue.
8. Review the architecture whenever a new consumer, sector boundary or formal commitment changes the dependency structure.

## Worked example

A telecom operator distinguishes a **Service vocabulary** containing preferred terms and definitions, a **Service taxonomy** classifying service families, a **Service thesaurus** connecting related concepts such as service assurance and service quality, an EO-owned ontology expressing formal classes and properties, and a knowledge graph connecting those concepts to service instances and operational assertions.

The layers share identifiers and declared mappings. The taxonomy does not absorb associative edges, and the graph does not redefine the ontology's formal meaning.

## Consequences

**Benefits**
- Clearer ownership and change impact.
- Reduced ambiguity between classification, formalisation and instance assertion.
- Easier reuse across business and technology areas.

**Trade-offs**
- More explicit design and governance work.
- Cross-layer consistency must be maintained.
- Small domains may need only a subset of the architecture.

## Anti-patterns

- A single "semantic model" file containing labels, hierarchies, axioms and runtime instances without separation.
- Treating the layer names as a maturity ladder that every project must complete.
- Using "ontology" as a generic synonym for any structured vocabulary.
- Duplicating EO axioms inside ESA documentation or catalog records.

## Review questions

- Can a reader identify the purpose and owner of each semantic artefact?
- Are the selected layers and their interfaces explicit?
- Are identifiers stable across the layer boundaries?
- Are formal ontological assertions maintained by EO?
- Can a change be traced to affected consumers and dependent artefacts?

## Related OpenDEA authorities

- [ESA Tenets](../TENETS.md) and [Axiom 1](../axioms/axiom-01-semantic-layer-discipline.md).
- [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology) for formal ontological commitments.
- [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) for concept definitions and conceptual relationships.
- [Metamodel](https://github.com/technehub-labs/dea-metamodel) for canonical enterprise entity and relationship contracts.
