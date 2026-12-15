# Enterprise Semantic Architecture (ESA)

**The OpenDEA architectural discipline for organising, governing and evolving meaning across an enterprise.**

[![OpenDEA](https://img.shields.io/badge/OpenDEA-compatible-2563EB?style=flat-square)](https://github.com/technehub-labs/dea-architecture-framework)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)](./LICENSE)

This repository is the canonical grounding point for **Enterprise Semantic Architecture (ESA)** in the OpenDEA federation. It defines the architectural principles and reusable methods for structuring enterprise meaning: semantic layers, vocabularies, taxonomies, thesauri, concept-graph topologies, semantic interoperability, and federated knowledge-graph architectures.

ESA addresses a specific architectural problem:

> How can an enterprise keep the meaning of its concepts, terms, classifications and relationships coherent across business areas, technology domains, sectors, systems and time?

The answer is not a single glossary, ontology or data model. It is an explicit architecture for how semantic assets are separated, related, governed, reused, mapped, evolved and retired.

**ESA owns the organisation of semantic assets.** Its sibling discipline, [Enterprise Ontology (EO)](https://github.com/technehub-labs/dea-ontology), owns formal ontological assertions. The [OpenDEA Concepts Model](https://github.com/technehub-labs/dea-concepts-model) owns the conceptual entries and their conceptual relationships. The [OpenDEA Metamodel](https://github.com/technehub-labs/dea-metamodel) supplies the formal enterprise entity and relationship contract used by downstream models and catalogs.

---

## 1. What this repository is for

Enterprises accumulate meaning across products, services, business capabilities, operating units, information systems, technology platforms, partners, regulators and industry ecosystems. The same term may be used differently by different teams; different terms may describe the same concept; taxonomies may be mistaken for ontologies; and local semantic assets may evolve without a declared mapping or migration path.

Those are architecture and governance problems, not simply documentation problems.

ESA provides a common discipline for addressing them. It establishes:

- **Semantic-layer architecture** — explicit roles and boundaries for terms, vocabularies, taxonomies, thesauri, ontologies and knowledge graphs.
- **Vocabulary and classification governance** — ownership, identifiers, versioning, lifecycle, mappings, deprecation and retirement.
- **Concept-graph topology** — explicit relationship kinds and cardinality rules rather than untyped links or tree-only structures.
- **Semantic interoperability** — controlled mappings and exchange across organisational, sector and ecosystem boundaries.
- **Knowledge-graph architecture** — structural patterns for organising and federating semantic graphs, without claiming ownership of a graph runtime.
- **Sector-specific semantic architecture** — a repeatable way to derive sector assets from the common ESA grounding while preserving reusable and sector-specific distinctions.

The repository is therefore both a **discipline specification** and the intended **home for reusable architectural patterns and sector ESA assets** as those deliverables are developed through governed change requests.

### What ESA makes possible

| Without an explicit semantic architecture | With ESA |
|---|---|
| Teams create local vocabularies with inconsistent meanings and identifiers. | Semantic assets have declared scope, ownership, identifiers and architectural placement. |
| A hierarchy is used to represent every kind of relationship. | Taxonomic, associative, equivalence and mapping relationships are distinguished. |
| Ontology, taxonomy, vocabulary and knowledge graph are used interchangeably. | Each semantic layer has a defined role and a controlled relationship to adjacent layers. |
| Changes to terms and classifications are silent or difficult to trace. | Versioning, lifecycle transitions, mappings and deprecation paths are explicit. |
| Sector assets are designed independently and cannot be compared or reused reliably. | Sector assets derive from common tenets and patterns and declare their extensions. |
| Interoperability depends on informal interpretation. | Mappings, namespaces and semantic boundaries become deliberate architecture decisions. |

---

## 2. Position in the OpenDEA architecture

ESA is a cross-cutting architectural discipline within OpenDEA. It is grounded in the enterprise logic of the [Enterprise Concept Framework (ECF)](https://github.com/technehub-labs/dea-metaframework), operates alongside Enterprise Ontology, and informs how concepts and semantic assets are represented and consumed by the rest of the federation.

It does **not** replace the root architecture, the concepts model, the metamodel or the catalogs. Each has a distinct authority.

### 2.1 Federation view

```mermaid
flowchart TB
    O["OpenDEAM · dea-architecture-framework<br/>Root enterprise architecture authority"]
    ECF["ECF · dea-metaframework<br/>Enterprise axiom · Domain × Stage · 7×7 context"]
    ESA["ESA · this repository<br/>How meaning is organised architecturally"]
    EO["Enterprise Ontology · dea-ontology<br/>What is formally asserted · OWL/RDF"]
    CM["Concepts Model · dea-concepts-model<br/>Concept definitions · concept relationships · profiles"]
    MM["Metamodel · dea-metamodel<br/>Canonical enterprise entity and relationship contract"]
    CAT["dea-catalog-* repositories<br/>Governed, typed catalogue content and reusable assets"]
    AR["Assessment-Models / assessment-registry<br/>Cross-federation asset registration and lifecycle projection"]

    O --> ECF
    O --> ESA
    O --> EO
    ECF --> ESA
    ECF --> EO
    ESA <--> EO
    ESA --> CM
    EO --> CM
    CM --> MM
    MM --> CAT
    ESA -. "asset manifest / registration when admitted" .-> AR
    EO -. "asset manifest / registration when admitted" .-> AR
    CAT -. "registered assets where applicable" .-> AR
```

The diagram expresses responsibilities and dependencies, not a single linear production pipeline. ESA and EO are complementary disciplines with a deliberate cross-reference relationship; the Concepts Model remains the owner of concrete concept entries.

### 2.2 Repository responsibilities and boundaries

| Repository / authority | Owns | Does not own |
|---|---|---|
| [OpenDEAM](https://github.com/technehub-labs/dea-architecture-framework) | Enterprise architecture frame, layers, building blocks and root architectural allocation. | Detailed semantic-layer patterns or the formal ontology of every concept. |
| [ECF / dea-metaframework](https://github.com/technehub-labs/dea-metaframework) | Axiom-derived enterprise organising framework: Domains, Stages and their 7×7 coordinates. | The semantic asset architecture or the canonical concept inventory. |
| **ESA / this repository** | Semantic-layer architecture, vocabulary governance, concept-graph topology, interoperability and knowledge-graph architecture patterns, plus sector ESA assets. | Formal OWL/RDF axioms, canonical concept entries, operational data schemas or runtime graph operations. |
| [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology) | Formal ontological commitments: classes, properties, axioms, restrictions and reasoning profiles. | The overall architecture and governance patterns for organising all semantic assets. |
| [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) | Concept definitions, concept relationships, concept areas/profiles, external mappings and the path to formalisation. | A competing foundational metamodel or the semantic architecture discipline itself. |
| [Metamodel](https://github.com/technehub-labs/dea-metamodel) | Canonical enterprise entity and relationship types, attributes, constraints, schemas and formal conformance contracts. | Sector-specific vocabulary content or the semantic architecture pattern library. |
| **dea-catalog-* repositories** | Governed, typed content and reusable assets instantiated against the applicable contracts. | Redefinition of the foundational semantic or metamodel authorities. |
| [Assessment Registry](https://github.com/Assessment-Models/assessment-registry) | Registry-level publication and lifecycle projection for eligible assets. | Authoring the semantic architecture or the underlying content. |

### 2.3 The ESA–EO boundary

The distinction is fundamental:

- **ESA asks:** Which semantic layers are needed? How are they separated? How are vocabularies governed? Which relationship kinds are permitted? How do semantic assets map and interoperate?
- **EO asks:** What classes, properties, restrictions and axioms are formally true within an ontology? What logical commitments and reasoning behaviour does the ontology express?

For example, ESA can define the architectural rule that a concept graph distinguishes **broader**, **narrower**, **related**, **equivalent** and **mapped-from** relationships. EO defines the formal ontology terms and axioms used where those relationships require ontological representation. The Concepts Model owns the actual concept records and their declared conceptual relationships.

This separation prevents a semantic architecture pattern from silently becoming an ontology, and prevents an ontology repository from becoming the owner of every vocabulary, taxonomy and knowledge-graph design decision.

---

## 3. The semantic architecture ESA governs

ESA treats semantic assets as a connected architecture. The following is a conceptual view of the layers described by the ESA grounding. It is not a mandatory implementation sequence: a particular asset declares the layers it needs and the contracts between them.

```mermaid
flowchart TB
    T["Terms and lexical forms<br/>Words, labels, identifiers and aliases"]
    V["Vocabulary<br/>Defined terms and preferred labels"]
    TX["Taxonomy<br/>Classification and broader / narrower structure"]
    TH["Thesaurus<br/>Associative and related-term structure"]
    ON["Ontology<br/>Formal classes, properties and axioms · EO authority"]
    KG["Knowledge graph<br/>Connected semantic assertions and instances"]

    T --> V --> TX --> TH --> ON --> KG
    GOV["Cross-cutting governance<br/>Ownership · identifiers · versioning · mappings<br/>lifecycle · provenance · deprecation · retirement"]
    GOV -. governs .-> V
    GOV -. governs .-> TX
    GOV -. governs .-> TH
    GOV -. governs .-> ON
    GOV -. governs .-> KG
```

The layers are related but not interchangeable:

| Layer | Architectural purpose | ESA's concern |
|---|---|---|
| Terms | Raw lexical forms, labels, aliases and identifiers. | How lexical material is admitted and related to governed vocabulary. |
| Vocabulary | Defined terms and preferred labels for a bounded scope. | Ownership, definition, namespace, version and lifecycle. |
| Taxonomy | Classification through hierarchical broader/narrower relations. | Classification rules, hierarchy constraints and change control. |
| Thesaurus | Semantic associations beyond hierarchy. | Explicit relationship kinds and their intended meaning. |
| Ontology | Formal representation of classes, properties and logical commitments. | Architectural placement and its relationship to other layers; formal assertions belong to EO. |
| Knowledge graph | Connected assertions and instances represented as a graph. | Graph topology, federation, semantic interoperability and governance; runtime execution belongs elsewhere. |

A semantic asset may use only a subset of these layers. The important requirement is that its architecture declares the selected layers, their purpose, dependencies and governance rather than allowing the distinctions to emerge accidentally.

### 3.1 Three foundational ESA tenets

The Phase 1 grounding establishes three tenets, each derived from the ECF and expanded into an axiom with an operational rule and anti-patterns.

1. **Semantic layers are architectural, not accidental.** The organisation of meaning into layers is an explicit design decision.
2. **Vocabulary governance is a first-class discipline.** Vocabularies are versioned, mapped, deprecated and retired; they are never silently evolved.
3. **Concept graphs admit multiple edge kinds, not just hierarchies.** A graph must preserve the distinction between hierarchical, associative, equivalence and mapping relationships.

Read the full derivations in [TENETS.md](./TENETS.md) and the individual [axiom records](./axioms/README.md).

### 3.2 ECF grounding

ESA is grounded in the ECF enterprise axiom and its 7×7 Domain × Stage framework. The ECF provides the organising context and derivation source for ESA tenets; it is not a substitute for ESA patterns or for the formal concepts and relationships held elsewhere in OpenDEA.

Each base tenet and axiom identifies the ECF principles, constructs or coordinates from which its operational rule is derived. Sector extensions are expected to retain that traceability rather than introducing ungrounded rules.

---

## 4. What this repository contains

The repository separates discipline grounding, reusable architectural guidance, sector-specific assets, change governance and federation metadata.

| Path | Purpose | Current state |
|---|---|---|
| [CHARTER.md](./CHARTER.md) | Canonical definition, scope, non-scope, OpenDEA position, authority boundaries, reversibility and naming principles. | Phase 1 grounding complete. |
| [TENETS.md](./TENETS.md) | The three foundational ESA tenets and their ECF derivations. | Phase 1 grounding complete. |
| [axioms/](./axioms/) | Individual axiom records with derivation, operational rule, anti-patterns and cross-references. | Three foundational axioms present. |
| [patterns/](./patterns/) | Reusable semantic architecture patterns: semantic layers, vocabulary governance, concept-graph topology, interoperability and knowledge-graph architecture. | Five initial guidance patterns and a complete index are published for review; they are not yet a separately approved normative standard. |
| [sectors/](./sectors/) | Sector-, industry- and sub-sector-specific semantic architecture assets. | Sector index and planned scope present; sector assets are not yet populated. |
| [BUILD-A-SPECIALIZED-ASSET.md](./BUILD-A-SPECIALIZED-ASSET.md) | End-to-end playbook for deriving, authoring, reviewing and maintaining a specialized sector or industry ESA asset. | Full Phase 4 authoring playbook delivered; sector implementations remain governed by their own change requests. |
| [GOVERNANCE.md](./GOVERNANCE.md) | Governance policy for contribution, change classification, CR and PR review, lifecycle, versioning, evidence, cross-federation coordination, exceptions and validation. | Full Phase 4 governance guide delivered. |
| [change-requests/](./change-requests/) | The controlled evolution record for ESA. | Umbrella CR and telecom-sector proposal present. |
| [registry-manifest.yaml](./registry-manifest.yaml) | Machine-readable declaration of repository identity, contract and dependencies. | Candidate manifest; registry publication is a separate step. |
| [.github/workflows/ci.yml](./.github/workflows/ci.yml) | Structural checks and lightweight registry-manifest validation. | CI workflow present. |
| [CHANGELOG.md](./CHANGELOG.md) | Record of delivered and pending repository evolution. | Maintained by change-request tranche. |

### 4.1 Current delivery status

The README distinguishes completed grounding from proposed or not-yet-authored content. A planned directory or phase is not evidence that its semantic assets have already been delivered.

| Workstream | Status | What that means |
|---|---|---|
| CR-ESA-01 bootstrap | Landed | Repository and initial structure established. |
| CR-ESA-01 Phase 1 | **Landed** | Charter, three tenets and three ECF-derived axiom records are present. |
| CR-ESA-02 telecom proposal | Proposal merged | The two-axis business-area / technology-area design and technology reusability split are specified; this does not mean the sector content is implemented. |
| Telecom sector implementation | Pending phase picks | Sector README, tenet extensions and semantic-layer artifacts are governed by CR-ESA-02's incremental phases and paired EO work. |
| Cloud service provider sector | Planned | Future paired ESA / EO work. |
| Pattern library | Initial guidance delivered | Five pattern bodies and the index are present. They are reusable architectural guidance, not ArchitecturePattern catalogue records or a claim of final normative approval. |
| Specialized-asset playbook | Delivered | Full authoring sequence, decision gates, package guidance, evidence requirements, review criteria, registry considerations and lifecycle maintenance are documented. |
| Full governance guide | Delivered | Governance roles, decision rights, change classification, CR/PR controls, asset lifecycle, semantic versioning, evidence, cross-federation coordination, pattern governance, exceptions and validation boundaries are documented. |
| Registry publication | Not claimed | The local manifest declares candidate status; it is not, by itself, proof of registry admission or publication. |

The five initial patterns are indexed in [patterns/PATTERN-INDEX.md](./patterns/PATTERN-INDEX.md). They establish reusable guidance for semantic-layer selection, vocabulary lifecycle, relationship topology, crosswalks and graph federation. They remain subject to review and sector validation. They are not ArchitecturePattern records in [dea-catalog-patterns](https://github.com/technehub-labs/dea-catalog-patterns); that catalogue has a separate entity and evidence-admission contract.

The governing detail and exact phase boundaries are in [CR-ESA-01](./change-requests/CR-ESA-01.md), [CR-ESA-02](./change-requests/CR-ESA-02.md), and the [change-request index](./change-requests/README.md). The [changelog](./CHANGELOG.md) records delivered and pending work.

---

## 5. How to use ESA

Use this repository when designing or reviewing the semantic architecture of an enterprise, sector, industry or bounded part of an ecosystem. It is not necessary to wait for every planned pattern or sector asset to be complete: the landed charter, tenets and axioms already provide the discipline's current grounding. Where a reusable pattern or sector implementation is not yet present, treat it as a gap to be proposed through the change-request process, not as an existing standard.

### 5.1 A practical application path

```mermaid
flowchart TD
    A["Define the enterprise / sector scope"] --> B["Identify the semantic concern<br/>vocabulary · taxonomy · concept graph · ontology · KG"]
    B --> C["Apply ESA Charter, Tenets and Axioms"]
    C --> D["Declare layers, boundaries, identifiers,<br/>relationship kinds and lifecycle"]
    D --> E["Reference the Concepts Model<br/>for concept definitions and relationships"]
    E --> F["Coordinate formal assertions with EO"]
    F --> G["Formalise applicable enterprise constructs<br/>against the OpenDEA Metamodel"]
    G --> H["Instantiate governed content in<br/>the appropriate catalog or sector asset"]
    H --> I["Record change, provenance, mappings<br/>and registry status as applicable"]
```

1. **Bound the scope.** Identify the enterprise, sector, business area or technology area being modelled and the intended consumers.
2. **Classify the semantic concern.** Establish whether the work concerns terms, vocabulary, classification, associative relationships, formal ontology, graph architecture or interoperability.
3. **Apply the grounding.** Use the [Charter](./CHARTER.md), [Tenets](./TENETS.md) and [Axioms](./axioms/) to make the architectural decisions explicit.
4. **Declare the architecture.** State which layers are in scope, how they relate, which identifiers and relationship kinds are used, and who owns lifecycle decisions.
5. **Coordinate adjacent authorities.** Put concept definitions in the Concepts Model; coordinate formal ontological assertions with EO; use the Metamodel for formal enterprise entity and relationship constructs.
6. **Instantiate and govern.** Place actual content in the appropriate sector asset or catalog, preserve provenance and mappings, and use the applicable registry process when the asset is eligible.
7. **Evolve through change control.** Record material changes, compatibility effects, replacements and retirement paths. Do not silently redefine shared meaning.

### 5.2 Example: distinguishing a taxonomy from a concept graph

Suppose an enterprise classifies its services.

- A **taxonomy** can express that a managed connectivity service is a kind of connectivity service.
- A **thesaurus or concept graph** can additionally express that managed connectivity is related to network assurance, or that a local concept is equivalent to a concept in an external vocabulary.
- An **ontology** can formally define the classes and properties and state the logical constraints that apply to them.
- A **knowledge graph** can connect those formal concepts to enterprise assertions and instances.

ESA governs the architectural separation and the semantic relationship rules. It does not take ownership of the service concept definition, the ontology axioms or the runtime that stores and queries graph instances.

### 5.3 Telecom sector design as the first application

[CR-ESA-02](./change-requests/CR-ESA-02.md) defines the first sector-specific proving ground. Its proposed architecture separates:

- **Business area** — semantic assets concerning the telecom operator's business.
- **Technology area** — semantic assets concerning the technology domain.
- **Technology reusability subsets** — natively reusable big topics, telecom technology-type concerns and operator/domain-specific extensions.

The split is intended to manage different evolution rates and prevent reusable semantic material from being copied into sector-specific assets. It is a governed design proposal; implementation proceeds through the explicit phase gates in CR-ESA-02 and in coordination with the sibling [CR-EO-02](https://github.com/technehub-labs/dea-ontology/blob/main/change-requests/CR-EO-02.md).

---

## 6. Who should use this repository

| Persona | Why ESA matters | Primary starting point |
|---|---|---|
| **Enterprise architects** | Establish semantic architecture as a coherent enterprise-wide concern and align it with the OpenDEAM architecture. | [Charter](./CHARTER.md), [OpenDEAM](https://github.com/technehub-labs/dea-architecture-framework) |
| **Semantic architects** | Design semantic layers, vocabularies, concept graphs, mappings and knowledge-graph topologies. | [Tenets](./TENETS.md), [Axioms](./axioms/README.md), [Patterns index](./patterns/PATTERN-INDEX.md) |
| **Ontology engineers** | Coordinate the architectural placement of ontologies while keeping formal axioms and reasoning in the EO authority. | [ESA–EO boundary](./CHARTER.md#4-relationship-to-sibling-disciplines), [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology) |
| **Concept-model stewards** | Keep concept definitions and relationships distinct from architecture patterns and metamodel entities. | [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) |
| **Sector and domain architects** | Apply common ESA grounding to sector-specific semantic assets without losing reusable content or local boundaries. | [Sector index](./sectors/SECTOR-INDEX.md), [CR-ESA-02](./change-requests/CR-ESA-02.md) |
| **Catalog owners and information architects** | Implement vocabulary and classification governance consistently in the repositories that own actual content. | [Patterns index](./patterns/PATTERN-INDEX.md), [Metamodel](https://github.com/technehub-labs/dea-metamodel) |
| **Data, knowledge-graph and integration architects** | Align semantic exchange and graph topology with the enterprise's semantic contracts without conflating architecture with runtime implementation. | [Charter scope](./CHARTER.md#3-scope-and-non-scope) |
| **Governance and registry stewards** | Trace asset ownership, lifecycle, change control and candidate/registered status. | [Governance](./GOVERNANCE.md), [Registry manifest](./registry-manifest.yaml), [Assessment Registry](https://github.com/Assessment-Models/assessment-registry) |
| **Tooling and AI-agent developers** | Consume stable semantic boundaries and governed references rather than infer meaning from inconsistent labels or undocumented structures. | [Concepts Model](https://github.com/technehub-labs/dea-concepts-model), [Metamodel](https://github.com/technehub-labs/dea-metamodel) |

---

## 7. Governance, lifecycle and contribution

ESA assets are expected to evolve reversibly. The charter establishes the lifecycle vocabulary:

**proposed → candidate → active → legacy → deprecated → retired**

A lifecycle transition must be explicit and traceable. In particular, deprecation requires a declared replacement or retirement path and mappings sufficient to preserve the meaning needed by consumers. A vocabulary or semantic asset must not be silently changed in a way that breaks downstream interpretation.

The repository evolves through numbered change requests:

1. Read the relevant grounding documents and existing change requests.
2. Identify the owning authority: ESA, EO, Concepts Model, Metamodel, a catalog or the registry.
3. State the architectural rationale, scope, dependencies, compatibility impact and verification approach.
4. For cross-pillar work, coordinate the paired change with the sibling repository before implementation.
5. Deliver visible artifacts and update the relevant index and changelog.
6. Validate the repository checks and preserve the evidence of the change.

Start with [change-requests/README.md](./change-requests/README.md) and [CR-ESA-01.md](./change-requests/CR-ESA-01.md). For a new sector or industry asset, follow the [specialized-asset authoring playbook](./BUILD-A-SPECIALIZED-ASSET.md) and [ESA Governance](./GOVERNANCE.md).

### Repository checks

The current GitHub Actions workflow checks required repository structure and performs lightweight YAML validation of the registry manifest. It is a structural safeguard, not a semantic conformance validator for future vocabularies, patterns, sector assets or ontology content.

---

## 8. Repository relationships at a glance

| Need | Go to |
|---|---|
| Enterprise architecture layers and building blocks | [dea-architecture-framework](https://github.com/technehub-labs/dea-architecture-framework) |
| Enterprise axiom and 7×7 Domain × Stage framework | [dea-metaframework](https://github.com/technehub-labs/dea-metaframework) |
| Semantic architecture discipline (this repository) | [dea-semantic-architecture](https://github.com/technehub-labs/dea-semantic-architecture) |
| Formal ontology engineering and OWL/RDF assertions | [dea-ontology](https://github.com/technehub-labs/dea-ontology) |
| Concept definitions, relationships and profiles | [dea-concepts-model](https://github.com/technehub-labs/dea-concepts-model) |
| Canonical enterprise entity and relationship definitions | [dea-metamodel](https://github.com/technehub-labs/dea-metamodel) |
| Governed catalog content | [technehub-labs catalog repositories](https://github.com/orgs/technehub-labs/repositories?q=dea-catalog) |
| Cross-federation asset registration | [Assessment-Models/assessment-registry](https://github.com/Assessment-Models/assessment-registry) |

## License

This repository is licensed under the [Apache License 2.0](./LICENSE).
