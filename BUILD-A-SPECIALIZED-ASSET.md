# Build a Specialized ESA Asset

> **Status:** Authoring playbook delivered under CR-ESA-01 Phase 4. This is reusable architectural guidance. It does not itself approve, instantiate or publish any sector asset. Sector implementation remains subject to its own approved change request and any required paired Enterprise Ontology work.

## 1. Purpose and intended use

This playbook defines how to derive, design, author, review and maintain a specialized Enterprise Semantic Architecture (ESA) asset for a sector, industry, sub-sector or explicitly bounded enterprise context.

A specialized asset applies the common ESA discipline to a declared context. It must preserve the distinctions established by the [Charter](./CHARTER.md), [Tenets](./TENETS.md), [axioms](./axioms/README.md) and [pattern library](./patterns/PATTERN-INDEX.md), while making context-specific decisions explicit.

Use this playbook when a proposal needs to do one or more of the following:

- establish a semantic architecture for a sector or industry;
- specialise common semantic-layer patterns for a bounded context;
- define how business-area and technology-area semantic assets are separated;
- establish vocabulary, taxonomy, concept-graph or knowledge-graph architecture;
- specify reuse boundaries between general, sector-specific and organisation-specific meaning;
- prepare an asset for independent review, downstream implementation or eventual registry consideration.

Do not use it as a substitute for a concept inventory, an ontology specification, an operational data model, a system implementation plan or a registry admission decision.

## 2. The asset and its boundaries

A specialized ESA asset is an architectural package that explains how meaning is organised and governed in a declared context. It is not simply a folder of terms or a collection of diagrams.

The package should make these things inspectable:

1. **Context:** the sector, industry, sub-sector or bounded enterprise scope and the problem being addressed.
2. **Authority:** the accountable owner, contributors, decision rights and adjacent authorities.
3. **Grounding:** the base ESA tenets and axioms used, plus any justified contextual extensions.
4. **Architecture:** the semantic layers selected, their responsibilities, interfaces and dependencies.
5. **Semantic relationships:** the relationship kinds, direction, constraints and mapping rules that apply.
6. **Reuse:** what is inherited, referenced, specialised or locally owned.
7. **Lifecycle:** identifiers, versions, status, provenance, compatibility, migration and retirement.
8. **Evidence:** rationale, source material, review decisions, unresolved questions and validation results.

### 2.1 Authority boundaries

The asset must preserve the OpenDEA ownership model.

| Concern | Authority | What the specialized ESA asset does |
|---|---|---|
| Semantic architecture and its reusable patterns | This ESA repository | Defines the contextual architecture, constraints, specialisations and governance. |
| Formal ontological commitments, including OWL/RDF classes, properties and axioms | [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology) | Identifies required ontology scope and coordinates paired EO work; does not duplicate or silently define formal axioms. |
| Concept entries, concept relationships, profiles and mappings | [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) | Defines the conceptual scope and required relationships; references the canonical concept records rather than creating a competing inventory. |
| Canonical enterprise entity and relationship contracts | [Metamodel](https://github.com/technehub-labs/dea-metamodel) | Uses the allocated contracts where a formal enterprise construct is required. |
| Governed instances of allocated catalogue entity types | Relevant `dea-catalog-*` repository | Specifies what content is needed and where it belongs; does not turn architecture guidance into catalogue records. |
| Registry admission and lifecycle projection | [Assessment Registry](https://github.com/Assessment-Models/assessment-registry) | Supplies an eligible, approved asset for the applicable registration process; a local manifest alone is not registration. |

A specialized ESA asset may reference all these authorities. It must not collapse their responsibilities into one document or one repository.

### 2.2 Specialization is not duplication

For every inherited or related semantic element, classify its relationship to the specialized asset:

- **Reference:** use the authoritative external element without redefining it.
- **Reuse:** apply an existing pattern, vocabulary or concept set within its declared scope.
- **Specialize:** add a context-specific constraint or refinement while preserving the source identity and traceability.
- **Extend:** introduce a new element where a demonstrated contextual requirement is not met by the existing source.
- **Map:** relate independently governed elements using an explicit mapping relation and provenance.
- **Replace or retire:** only through an approved lifecycle transition with a declared migration or retirement path.

Do not copy a reusable element into a sector directory merely to make the package appear self-contained. Reference its authority and version. If a copy is unavoidable for distribution, record the source, version, transformation and synchronization responsibility.

## 3. Authoring sequence and decision gates

The sequence below is a disciplined workflow, not a requirement that every asset contain every possible semantic layer. A gate may conclude that a layer or deliverable is not applicable; record the rationale.

```mermaid
flowchart TD
    A["1. Bound context and purpose"] --> B["2. Establish ownership and stakeholders"]
    B --> C["3. Trace ESA / ECF grounding"]
    C --> D["4. Select semantic layers and patterns"]
    D --> E["5. Define vocabulary and concept-graph contracts"]
    E --> F["6. Specify reuse, mapping and federation"]
    F --> G["7. Assemble asset package and evidence"]
    G --> H["8. Independent architecture and cross-pillar review"]
    H --> I{"Review accepted?"}
    I -->|No| J["Resolve findings and record decisions"]
    J --> G
    I -->|Yes| K["Merge approved change and maintain lifecycle"]
    K --> L["Registry submission only when separately eligible"]
```

### Step 1 — Define the context and intended outcome

State the scope precisely before designing semantic structures.

Record:

- the selected level: sector, industry, sub-sector or bounded enterprise context;
- the included and excluded business and technology concerns;
- the organisational and ecosystem boundary;
- the intended consumers and decisions the asset is meant to support;
- the motivating semantic problems and expected outcomes;
- assumptions, constraints, dependencies and known exclusions;
- the relationship to existing sector or enterprise assets.

Avoid scope labels that are broader than the evidence or authority available. If the asset covers only a bounded business area, do not describe it as a complete sector architecture.

**Gate 1:** reviewers can identify what is in scope, what is out of scope, why the asset is needed and who is expected to use it.

### Step 2 — Establish ownership and design participation

Identify the accountable asset owner and the people or teams responsible for domain knowledge, semantic architecture, ontology, concept modelling, data/integration, security or governance as relevant.

Record:

- accountable owner and steward;
- design partners and review roles;
- decision authority for semantic definitions and lifecycle changes;
- external standards bodies, regulators or industry sources that materially shape the scope;
- the process for resolving conflicting definitions or competing authorities.

Participation does not automatically confer ownership. A source organisation may provide evidence or a standard without owning the enterprise's interpretation or implementation.

**Gate 2:** ownership, decision rights and review responsibilities are explicit. Unresolved authority conflicts are logged rather than hidden.

### Step 3 — Derive and document the ESA grounding

Start from the three foundational ESA tenets and their axiom records. For each one, state:

- whether it applies directly;
- how it affects the specialized context;
- what design rule follows;
- what evidence or contextual condition supports that rule.

If a sector-specific tenet is required, make it an extension, not a replacement of the base tenet. Record its rationale, ECF derivation, scope, operational rule, anti-patterns and relationship to the base tenets. Do not invent an ECF coordinate or claim derivation without checking the current ECF authority.

A specialized asset should include a traceability table:

| Base or extended tenet / axiom | Contextual interpretation | Resulting design rule | Evidence / rationale |
|---|---|---|---|
| ESA tenet or axiom identifier | What it means in this context | Observable architecture constraint | Source, decision or analysis reference |

**Gate 3:** every contextual rule can be traced to a base ESA principle, an explicitly proposed extension or a clearly identified external constraint.

### Step 4 — Select semantic layers and applicable patterns

Use [Pattern 01](./patterns/PATTERN-01-semantic-layer-architecture.md) to decide which layers are needed. Do not treat the layer diagram as a mandatory maturity ladder or linear implementation sequence.

For each selected layer, document:

- its purpose and scope;
- the authority that owns its content;
- its inputs and outputs;
- identifiers and namespace conventions;
- dependencies on adjacent layers;
- governance and lifecycle expectations;
- whether it is delivered in this asset or delegated to another authority.

Select other patterns only where they address a real design concern:

- [Pattern 02](./patterns/PATTERN-02-vocabulary-lifecycle-governance.md) for vocabulary ownership, versioning and lifecycle;
- [Pattern 03](./patterns/PATTERN-03-concept-graph-edge-discipline.md) for relationship semantics and graph constraints;
- [Pattern 04](./patterns/PATTERN-04-semantic-interoperability-crosswalk.md) for mappings across authorities;
- [Pattern 05](./patterns/PATTERN-05-federated-knowledge-graph-architecture.md) where distributed graph authority or federation is in scope.

For every pattern used, identify the adopted rules, deliberate deviations and any contextual extension. A reference to a pattern is not evidence that the pattern has been implemented.

**Gate 4:** selected layers and patterns have a clear rationale, ownership and declared interfaces. Non-applicable layers are explicitly excluded with reasons.

### Step 5 — Specify vocabulary and concept-graph contracts

The specialized ESA asset defines architecture and governance requirements. It does not become the authoritative home for every concept or vocabulary entry.

For vocabularies, specify:

- namespace and identifier policy;
- scope and ownership;
- preferred labels, aliases and language handling where applicable;
- definition and provenance requirements;
- versioning and compatibility policy;
- lifecycle states and transition authority;
- deprecation, replacement and migration requirements.

For concept graphs, specify:

- permitted relationship types and their intended meaning;
- source-to-target direction;
- inverse, symmetry and transitivity expectations where applicable;
- cardinality and hierarchy constraints;
- cycle handling for hierarchical relationships;
- mapping semantics and confidence/evidence requirements where applicable;
- how concept entries are referenced in the Concepts Model.

Do not infer equivalence from matching labels. Do not represent association, mapping or equivalence as a broader/narrower hierarchy edge. Use the pattern library as the design reference and the Concepts Model as the authority for actual concept records.

**Gate 5:** vocabulary and graph contracts are precise enough for an independent steward to apply consistently and for downstream consumers to interpret without guessing.

### Step 6 — Define reuse, mappings and cross-boundary behaviour

Identify the boundary between generally reusable material and context-specific material. Where a sector architecture has multiple axes or subdomains, make those axes explicit and define how they intersect.

For each reused or mapped asset, record:

- source authority and stable identifier;
- source version or effective date;
- relationship type: reference, reuse, specialization, extension, mapping or replacement;
- scope of applicability;
- semantic loss or mismatch, if any;
- owner responsible for synchronization and review;
- validity period and migration consequences.

Where independent authorities use different definitions, preserve both identities and govern the mapping. Do not force a single canonical term where the underlying concepts are materially different.

For federated graph concerns, declare domain authority, identity resolution, provenance, access policy, freshness expectations, conflict handling and partial-failure behaviour. Do not prescribe a graph product or runtime unless the change request explicitly includes that implementation concern.

**Gate 6:** reuse and cross-boundary relationships are traceable, and conflicts or lossy mappings are visible to consumers.

### Step 7 — Assemble the asset package

The following is the recommended package structure. Use only the subdirectories and files justified by the asset's scope; document omissions.

```text
sectors/<sector-or-context>/
├── README.md
├── tenets/
│   ├── README.md
│   └── <contextual-tenet-records>.md
├── semantic-architecture/
│   ├── README.md
│   ├── semantic-layer-architecture.md
│   ├── vocabulary-governance.md
│   ├── concept-graph-architecture.md
│   ├── interoperability-and-mappings.md
│   └── knowledge-graph-architecture.md
├── evidence/
│   ├── README.md
│   └── <source-and-decision-records>
└── registry-entry.yaml
```

This is a suggested structure, not a requirement to create empty files. A file should exist because it contains an actual deliverable. If a concern is out of scope, say so in the asset README rather than creating an empty placeholder.

The asset README should introduce:

1. purpose, scope and intended consumers;
2. ownership, design partners and review status;
3. sector/industry/sub-sector boundaries;
4. architectural overview and diagrams;
5. applicable base and extended tenets;
6. selected semantic layers and patterns;
7. links to the authoritative vocabulary, concepts, ontology and catalogue content;
8. reuse and mapping boundaries;
9. lifecycle, version and change history;
10. known gaps, dependencies and next decisions.

The semantic-architecture documents should contain the actual design decisions, not merely repeat the README. Include diagrams where they clarify boundaries, ownership, dependencies or flow. Label conceptual examples as examples; do not present illustrative content as approved domain truth.

### Step 8 — Record evidence and decisions

Evidence supports why the architecture is shaped as it is. It is not a substitute for the architecture itself.

Maintain an evidence register with at least:

| Field | Meaning |
|---|---|
| Evidence ID | Stable identifier within the asset. |
| Source | Exact publication, standard, filing, regulation, interview or decision record. |
| Publisher / author | Originating authority. |
| Publication / effective date | When the source was issued or became effective. |
| Retrieval / review date | When the source was checked. |
| Scope | The claim or design decision the evidence supports. |
| Evidence type | Normative, regulatory, industry guidance, empirical, stakeholder input or internal decision. |
| Status | Current, superseded, disputed, draft or historical, as appropriate. |
| Limitations | Coverage, ambiguity, jurisdiction or interpretation caveats. |

Record architecture decisions separately where useful. Each material decision should state the context, alternatives considered, decision, rationale, consequences, owner and date. A source statement must not be silently promoted into an ESA requirement; distinguish external requirements from architectural choices made by the asset owner.

**Gate 7:** material claims and decisions are traceable to their sources, and source limitations are visible.

### Step 9 — Review and approve the specialized asset

Review the asset across distinct dimensions. A single structural CI pass is not semantic approval.

| Review dimension | Review question |
|---|---|
| Scope and authority | Is the scope bounded and is every responsibility assigned to the correct OpenDEA authority? |
| ESA grounding | Are contextual rules traceable to the base tenets, axioms or explicit extensions? |
| Semantic-layer architecture | Are selected layers distinct, justified and connected by clear contracts? |
| Vocabulary governance | Are identifiers, ownership, versioning and lifecycle decisions explicit? |
| Graph semantics | Are edge kinds, direction and constraints unambiguous? |
| Interoperability | Are mappings typed, sourced and honest about semantic loss? |
| Reuse | Are source identities preserved and duplication controlled? |
| Evidence | Are material claims supported by appropriate, current sources? |
| Operability | Can stewards and downstream architects apply the guidance consistently? |
| Reversibility | Can the asset evolve, be superseded or be retired without silently breaking consumers? |

Where ontology work is required, obtain the appropriate EO review and coordinate the paired change. Where concept records or relationship instances are required, obtain Concepts Model alignment. Where metamodel or catalogue allocations are implicated, involve those owners before asserting conformance.

The change request must state the required reviews, the evidence expected for acceptance and any unresolved issues. Approval of the ESA architecture does not automatically approve a paired ontology, concept inventory, catalogue submission or registry entry.

**Gate 8:** reviewers accept the architecture and its evidence, or findings are resolved and recorded. Open material issues must remain visible with an owner and disposition.

## 4. Worked example — telecom operator context

This example demonstrates how to apply the method. It is an illustrative design exercise, not an approved telecom-sector semantic asset and not a substitute for the phase gates in [CR-ESA-02](./change-requests/CR-ESA-02.md) or paired [CR-EO-02](https://github.com/technehub-labs/dea-ontology/blob/main/change-requests/CR-EO-02.md).

### 4.1 Bound the problem

Assume a telecom operator needs consistent semantic treatment of service assurance across business operations, network technology and partner interfaces.

The design exercise would first declare whether it covers the whole telecom operator sector or only a bounded concern such as service assurance. It would identify consumers such as service operations, product/service architecture, network engineering, integration and governance. It would explicitly exclude operational event schemas, network configuration models and runtime graph deployment unless those are separately commissioned.

### 4.2 Separate concerns before defining terms

A first architecture decision is to avoid treating every assurance-related term as belonging to one undifferentiated vocabulary.

The asset could identify distinct concerns:

- **Business-facing concern:** service assurance as it relates to service commitments, customer impact, service quality and operational outcomes.
- **Technology-facing concern:** network and service-resource observations, fault concepts, topology and technical assurance.
- **Cross-boundary concern:** the governed relationships by which technical conditions are related to business-facing service concepts.

The precise decomposition must be validated through the approved telecom-sector work. This example does not prescribe the final business-area or technology-area inventory.

### 4.3 Apply the patterns

- Pattern 01 is used to decide which semantic layers are required for each concern and where their authority resides.
- Pattern 02 governs vocabulary ownership, stable identifiers and lifecycle.
- Pattern 03 prevents a technical dependency, a broader classification and an operational association from being represented as the same relationship.
- Pattern 04 governs mappings between independently owned business and technology concepts.
- Pattern 05 applies only if the target architecture federates graph assertions across separately governed domains.

### 4.4 Illustrative mapping

A business-facing concept such as a service-impact condition may need to be related to one or more technical observations. That relationship must not automatically be labelled equivalent: the business concept and technical observation have different scopes and meanings.

A mapping record would identify the source concept, target concept, mapping relation, rationale, evidence, owner, version and known loss. The canonical concept entries remain in the Concepts Model; formal ontology representation is coordinated with EO where required.

### 4.5 Expected outputs

A reviewed asset would make the following inspectable:

- a bounded telecom context and accountable owner;
- a traceable set of base and contextual ESA tenets;
- a declared business/technology semantic architecture and its boundaries;
- selected patterns and justified deviations;
- vocabulary and concept-graph contracts;
- mapping and reuse rules;
- links to canonical concept and ontology authorities;
- evidence, decisions, review findings and lifecycle declarations.

These are expected design outputs, not claims that the telecom sector implementation has already been delivered.

## 5. Registry considerations

A `registry-entry.yaml` file may be prepared as part of a sector asset when required by the approved change request. Its presence is not proof of registry admission.

Before any submission:

1. verify the current Assessment Registry contract and the applicable asset class;
2. confirm that the asset meets the required completeness, identity, provenance and versioning rules;
3. obtain the approvals required by the owning change request;
4. coordinate any cross-repository registration or paired ontology work;
5. submit through the registry's current process and retain the resulting evidence.

Do not invent registry fields from an older example or assume that a local manifest is automatically accepted by the registry. Use the current registry authority and validator as the source of truth.

## 6. Maintenance and evolution

After approval, maintain the asset as a governed architectural product.

For each release:

- update its version and change record;
- identify changed semantic decisions and affected consumers;
- preserve stable identifiers where meaning remains stable;
- classify breaking and non-breaking changes;
- update mappings and migration guidance;
- re-review external sources whose validity may have changed;
- record superseded material and replacement paths;
- keep the sector index and relevant repository documentation aligned.

A material change to scope, semantic-layer architecture, relationship semantics, ownership or compatibility should be raised through the applicable change request. A typo or editorial correction may follow the repository's approved maintenance policy, but must not be used to make an unreviewed semantic change.

## 7. Completion checklist

Use this checklist when preparing an asset for review.

- [ ] Scope, exclusions, intended outcomes and consumers are explicit.
- [ ] Accountable owner, stewards, design partners and decision rights are named by role or organisation.
- [ ] Base ESA tenets and axioms are traced to contextual design rules.
- [ ] Any contextual tenet extension has a rationale and ECF derivation.
- [ ] Selected semantic layers and patterns are justified; omissions are explained.
- [ ] Vocabulary identifiers, ownership, versioning and lifecycle are defined.
- [ ] Concept-graph edge kinds, direction and constraints are unambiguous.
- [ ] Concepts Model and EO responsibilities are preserved.
- [ ] Reuse, specialization, extension and mappings retain source identity and provenance.
- [ ] Evidence and architecture decisions are recorded with limitations.
- [ ] Diagrams and examples are labelled and consistent with the written rules.
- [ ] Review findings, paired approvals and unresolved risks are recorded.
- [ ] Version, compatibility, migration and retirement paths are declared.
- [ ] Registry status is described accurately and is not inferred from a local manifest.

## 8. Related authorities and guidance

- [ESA Charter](./CHARTER.md)
- [ESA Tenets](./TENETS.md)
- [ESA Axioms](./axioms/README.md)
- [ESA Pattern Index](./patterns/PATTERN-INDEX.md)
- [ESA Governance](./GOVERNANCE.md)
- [CR-ESA-01](./change-requests/CR-ESA-01.md)
- [CR-ESA-02 — Telecom operator proposal](./change-requests/CR-ESA-02.md)
- [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology)
- [Concepts Model](https://github.com/technehub-labs/dea-concepts-model)
- [OpenDEA Metamodel](https://github.com/technehub-labs/dea-metamodel)
- [Assessment Registry](https://github.com/Assessment-Models/assessment-registry)
