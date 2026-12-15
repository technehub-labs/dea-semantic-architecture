# Pattern 05 — Federated knowledge-graph architecture

**Pattern family:** Knowledge-graph architecture  
**Status:** Initial guidance, subject to review  
**Grounding:** ESA Tenets 1–3; Axioms 1–3  
**Primary concern:** Coherent graph federation across independently governed semantic domains

## Intent

Provide an architectural approach for connecting knowledge graphs across business areas, technology domains, organisations or sectors while preserving the authority, identity, provenance and lifecycle of each contributing graph.

## Context and problem

A large enterprise rarely has one graph with one owner and one lifecycle. Business units, platforms, partners and sector ecosystems maintain graph-shaped information for different purposes. A centralised graph can simplify some queries but may create ownership bottlenecks, duplicate authoritative data and obscure provenance. Uncontrolled federation creates identifier collisions and incompatible interpretations.

## Forces and decision drivers

- Domain authorities need autonomy over their own graph content.
- Cross-domain queries require stable identity and explicit mappings.
- Data residency, privacy, security and contractual boundaries may constrain federation.
- Graph freshness and availability vary across sources.
- A federated view must not imply that all sources have equal authority or quality.

## Architectural components

| Component | Responsibility |
|---|---|
| Domain graph | Holds assertions for a bounded domain under a named owner and semantic contract |
| Semantic contract | Declares vocabularies, ontology references, identifiers, edge kinds and version dependencies |
| Identity and mapping service | Resolves cross-domain identifiers and governed mappings; does not silently merge identities |
| Federation interface | Defines query, exchange or event access and the security boundary |
| Provenance and lineage | Identifies source, assertion authority, time, transformation and confidence/review state |
| Policy and access control | Enforces purpose, authorisation, privacy, residency and disclosure constraints |
| Federation catalogue | Describes participating graphs, owners, contracts, endpoints and operational characteristics |

These are logical responsibilities. They may be implemented by one platform or several services; ESA does not prescribe a graph database, query engine or deployment topology.

## Federation principles

1. **Domain authority is explicit.** Each graph has an owner and a declared source-of-truth boundary.
2. **Identity is not inferred from labels.** Cross-graph identity uses governed identifiers and mappings.
3. **Contracts precede integration.** Participants declare semantic versions, edge kinds, access rules and change notifications.
4. **Provenance survives federation.** Consumers can distinguish source assertions from derived or federated views.
5. **Federation is purpose-bound.** Query and exchange rights follow policy, not mere technical reachability.
6. **Failure is contained.** A participant's outage or stale state must be visible and must not be represented as complete current knowledge.
7. **Lifecycle is coordinated.** Breaking changes trigger compatibility review and consumer notification.

## Application procedure

1. Identify the use case and the minimum participating domains.
2. Select authoritative domain graphs and document their owners and semantic contracts.
3. Establish identifier resolution and crosswalk policies before joining data.
4. Define the federation interface, access controls, purpose limitation and operational expectations.
5. Specify provenance, freshness, conflict resolution and partial-failure behaviour.
6. Decide whether the use case needs live federation, materialised views, event exchange or a hybrid; document the trade-offs.
7. Test identity collisions, conflicting assertions, stale sources, access denial and participant outage.
8. Monitor contract changes and graph participation status; remove or quarantine non-conformant sources through a governed process.

## Worked example

A telecom operator federates a business graph containing customers, products and services with a technology graph containing network resources and service-impact assertions. A governed identity and mapping layer connects service concepts across the graphs. The federated view retains the originating graph and timestamp for each assertion. A network-source outage is shown as unavailable or stale rather than interpreted as proof that no network condition exists.

## Consequences

**Benefits**
- Domain autonomy with controlled cross-domain interpretation.
- Better provenance and clearer authority boundaries.
- Incremental federation without requiring immediate consolidation.

**Trade-offs**
- Identity resolution and mapping require stewardship.
- Query completeness and freshness are harder to guarantee.
- Security and policy enforcement span multiple authorities.
- Conflicting assertions require explicit resolution rules.

## Anti-patterns

- A central graph that silently copies and overrides domain authorities.
- Joining graphs by display labels or ungoverned string matching.
- Dropping source provenance when producing a federated view.
- Treating missing or unavailable data as a negative assertion.
- Exposing a graph endpoint without a semantic contract or access policy.
- Claiming real-time consistency when participants provide only eventual or batch updates.

## Review questions

- Is every participating graph's authority and owner known?
- Are identities and mappings governed?
- Does provenance survive every federation operation?
- Are freshness, conflict and partial-failure semantics visible?
- Are access and purpose constraints enforced across the federation?
- Can a participant evolve or withdraw without corrupting other domains?

## Related OpenDEA authorities

- [ESA Tenets](../TENETS.md) and [Axioms](../axioms/README.md).
- [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology) for formal graph semantics.
- [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) for concept identity and relationships.
- [Metamodel](https://github.com/technehub-labs/dea-metamodel) for canonical enterprise entity and relationship contracts.
