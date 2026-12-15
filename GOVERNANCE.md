# ESA Governance

> **Status:** Phase 4 governance guide. This document defines the repository's governance policy for ESA grounding, patterns and specialized assets. It does not supersede the owning change request, the OpenDEA authority boundaries, or the current contracts of sibling repositories and the Assessment Registry.

## 1. Purpose and scope

This guide establishes how Enterprise Semantic Architecture (ESA) content is proposed, reviewed, approved, versioned, published, changed and retired.

It applies to:

- the ESA charter, tenets and axiom records;
- reusable architectural patterns in `patterns/`;
- sector, industry, sub-sector and bounded-context assets in `sectors/`;
- supporting evidence, decision records, indexes and repository metadata;
- changes that affect ESA's relationships with Enterprise Ontology (EO), the Concepts Model, the Metamodel, catalogue repositories or the Assessment Registry.

It governs the architecture and lifecycle of semantic assets. It does not define the operational governance of every vocabulary or concept repository that implements ESA guidance. Those repositories retain their own ownership, approval and release processes, subject to applicable ESA contracts and patterns.

This guide is authoritative for the ESA repository once merged. A change request may introduce a scoped exception or a more specific rule; it must identify the conflict, explain the rationale, name the approving authority and state whether the exception is temporary or permanent.

## 2. Governance principles

ESA governance follows these principles.

1. **Authority before convenience.** A change is made in the repository that owns the affected semantic concern. Cross-references do not transfer ownership.
2. **Explicit decisions.** Material semantic or architectural changes require a recorded rationale, scope, decision and accountable owner.
3. **Traceable grounding.** New rules trace to the ESA tenets and axioms, the Enterprise Concept Framework (ECF), or a clearly identified external constraint. Contextual extensions are labelled as extensions.
4. **Stable identity.** Identifiers are not silently reused for a different meaning. Replacements and mappings preserve the lineage of the superseded asset.
5. **Reversible evolution.** Consumers receive notice, compatibility information and a migration or retirement path for material changes.
6. **Evidence proportional to impact.** The evidence and review depth match the semantic, operational and federation impact of the change.
7. **Federated coordination.** A change crossing repository boundaries is coordinated with each affected authority; one repository's approval does not imply approval in another.
8. **Status honesty.** Proposed, candidate, active, legacy, deprecated and retired states are not interchangeable. A merged document, local manifest or passing structural check does not by itself confer registry admission or semantic conformance.
9. **No silent normative promotion.** Guidance, examples, proposals and approved requirements are labelled distinctly. A pattern is not a mandatory standard merely because it is present in the repository.

## 3. Governance roles and decision rights

Roles are assigned by responsibility, not inferred from GitHub permissions or commit authorship. One person may perform more than one role where appropriate, but the accountable decision must remain clear.

| Role | Responsibility | Decision right |
|---|---|---|
| ESA authority / repository owner | Maintains the integrity, scope and coherence of the ESA discipline. | Accepts repository-level policy and architecture decisions; resolves ESA ownership questions. |
| Change proposer | Defines the problem, scope, rationale, affected assets and proposed change. | Submits a proposal; does not self-approve solely by authorship. |
| Asset owner | Accountable for a particular pattern or specialized asset and its lifecycle. | Recommends asset-level acceptance, release, change or retirement. |
| Semantic architecture reviewer | Reviews layer boundaries, vocabulary architecture, graph semantics, mappings and pattern application. | Provides a recorded technical review and identifies blocking findings. |
| Domain / sector reviewer | Validates contextual accuracy, scope, domain evidence and stakeholder implications. | Confirms or qualifies domain-specific claims within their remit. |
| Cross-pillar authority | Owns the affected adjacent concern, such as EO, Concepts Model, Metamodel or a catalogue contract. | Approves changes to its own authority; identifies required paired work. |
| Registry steward | Owns registry admission and lifecycle projection under the registry's own contract. | Determines registry acceptance and registry status; ESA cannot grant this status unilaterally. |

The change request and pull request should identify the accountable owner and required reviewers by role, team or named reviewer as appropriate. A reviewer comment is not an approval unless the decision is clear in the review record.

### 3.1 Separation of decisions

The following decisions are distinct and must not be conflated:

- approval of an ESA architectural rule;
- acceptance of a specialized sector asset;
- approval of a formal ontology change by EO;
- acceptance of concept entries or mappings by the Concepts Model;
- conformance to a Metamodel or catalogue contract;
- merge of a GitHub pull request;
- admission or publication by the Assessment Registry.

A PR can merge while a separate registry or sibling-repository action remains pending. The relevant status must say so.

## 4. Change classification

Classify each proposed change before implementation. If a change spans categories, apply the highest-impact classification and explain the reason.

| Class | Typical changes | Minimum governance treatment |
|---|---|---|
| **Editorial** | Typographical correction, formatting, broken internal link, clarification that does not change meaning. | PR review; confirm no semantic or normative effect; update affected links or indexes. |
| **Patch** | Corrective change that preserves intended meaning and compatibility, such as fixing an erroneous example or non-breaking metadata correction. | PR with rationale, affected assets and regression checks. |
| **Minor** | Additive pattern guidance, new non-breaking constraint, new sector asset or extension that preserves existing identities and consumer expectations. | Numbered CR, impact analysis, relevant asset-owner and domain review, evidence and migration assessment. |
| **Major** | Change to ESA scope, foundational tenets or axioms, semantic-layer responsibilities, relationship semantics, identifiers, compatibility rules, lifecycle policy or cross-repository authority. | Numbered CR, explicit alternatives and consequences, cross-pillar review where applicable, consumer impact and migration plan, explicit ESA authority decision. |
| **Retirement** | Deactivation, replacement or removal of a published or consumed asset. | Numbered CR or retirement proposal, dependency and consumer analysis, replacement/mapping or justified no-replacement path, retention and communication plan. |

A change must not be labelled editorial or patch merely to avoid the review required for a semantic change. If reviewers disagree about classification, pause implementation and resolve the classification in the CR.

## 5. Change request (CR) process

Numbered change requests are the control mechanism for material evolution of the ESA discipline and its assets.

### 5.1 When a CR is required

Create or update a CR for:

- new or materially revised patterns;
- new sector, industry, sub-sector or bounded-context assets;
- changes to tenets, axioms, semantic-layer contracts or graph relationship semantics;
- changes to shared identifiers, namespaces, versioning or lifecycle rules;
- deprecation, replacement or retirement of an asset;
- changes that affect a sibling repository, shared contract or registry submission;
- exceptions to this governance guide or to an approved architectural rule.

Editorial corrections that do not alter meaning may proceed through a PR without a new CR. The PR should still state that classification and why the change is non-semantic.

### 5.2 Required CR content

A CR should contain, proportionate to its scope:

1. **Identity and status:** stable CR identifier, title, proposer, accountable owner, date and current decision state.
2. **Context and problem:** the observed issue, opportunity or requirement and why action is needed.
3. **Objectives and non-objectives:** intended outcomes and explicit exclusions.
4. **Authority allocation:** owning repository and all affected sibling authorities.
5. **Grounding:** relevant ESA tenets, axioms, ECF derivation and external requirements.
6. **Proposed design:** assets, contracts, diagrams, identifiers and lifecycle implications.
7. **Alternatives:** credible options considered and why the selected option is preferred.
8. **Impact analysis:** affected consumers, dependencies, compatibility, security or policy implications where relevant.
9. **Evidence:** source register, decision records, assumptions and limitations.
10. **Delivery plan:** sequenced PRs, paired changes, migration steps and dependencies.
11. **Acceptance criteria:** observable outcomes and required verification evidence.
12. **Risks and open decisions:** unresolved matters, owner and intended resolution point.

A CR is a decision proposal, not proof that its planned deliverables have been implemented. Update its status and the change-request index when the decision and delivery state change.

### 5.3 CR decision states

Use explicit states in the CR and its index. Recommended states are:

- **Draft:** being prepared; not yet submitted for decision.
- **Proposed:** submitted for review; no approval is implied.
- **Accepted:** the decision authority has approved the scope and approach.
- **In delivery:** approved work is being implemented through identified PRs.
- **Partially delivered:** some planned deliverables have merged; remaining scope is listed.
- **Completed:** all acceptance criteria within the CR's scope are satisfied and verified.
- **Superseded:** replaced by a later decision; preserve the successor reference.
- **Rejected / withdrawn:** not proceeding; retain the rationale and decision record.

Do not use a PR's open/merged state as a substitute for the CR's decision state. An umbrella CR may remain a historical proposal record while its phase deliverables are merged; explain the relationship rather than rewriting history.

## 6. Pull requests, review and merge

A pull request is the implementation and review unit. It should be small enough to review coherently and trace to a CR or a clearly classified maintenance change.

### 6.1 PR requirements

Every PR should state:

- the CR or maintenance classification;
- the problem and intended outcome;
- the exact assets changed and their owning authority;
- the semantic and compatibility impact;
- evidence and design decisions added or changed;
- sibling-repository dependencies and whether paired changes are required;
- validation performed and known validation limitations;
- outstanding work that is intentionally excluded.

Keep unrelated editorial cleanup separate from semantic redesign where doing so improves reviewability. Do not mix sector implementation with a pattern-library change merely because both concern the same domain.

### 6.2 Review dimensions

Reviewers should consider the dimensions applicable to the change:

| Dimension | Review questions |
|---|---|
| Authority | Is the change in the correct repository? Are adjacent responsibilities preserved? |
| Grounding | Can the rule be traced to an ESA tenet, axiom, ECF derivation or explicit external constraint? |
| Semantic precision | Are definitions, identifiers, relationship types and direction unambiguous? |
| Architecture | Are layers, dependencies, boundaries and interfaces coherent? |
| Domain validity | Are contextual claims supported and appropriately bounded? |
| Interoperability | Are mappings typed, versioned, sourced and honest about loss? |
| Lifecycle | Are status, compatibility, deprecation and replacement handled? |
| Evidence | Are sources authoritative, current enough for the claim and accurately represented? |
| Documentation | Are README, indexes, diagrams, examples and changelog consistent? |
| Verification | Do checks cover the claimed properties, and are their limitations stated? |

### 6.3 Approval and merge

The accountable authority must be clear before merge. Required reviews depend on impact:

- editorial changes require ordinary repository review;
- pattern and specialized-asset changes require ESA architecture review and the relevant asset/domain review;
- foundational or cross-pillar changes require the affected authority's explicit review;
- registry admission requires the registry's own decision and process.

Follow the repository's configured branch protection and review requirements. This guide does not claim that GitHub settings enforce a particular number of approvals or that a workflow performs semantic validation.

After merge, verify the merge commit, intended file set and relevant CI result. Update CR status, indexes and changelog when the merge changes delivery status. If a post-merge check fails, record and resolve it; do not describe the delivery as verified until the failure is addressed.

## 7. Asset lifecycle governance

ESA uses the lifecycle vocabulary established in the Charter:

**proposed → candidate → active → legacy → deprecated → retired**

These states describe an asset's governance standing, not its Git branch or registry status.

| State | Meaning | Entry expectation | Exit / transition expectation |
|---|---|---|---|
| **Proposed** | An asset or material revision is being designed and has no approved standing. | Scope, rationale and owner are identifiable. | Accepted into candidate development, rejected, withdrawn or superseded. |
| **Candidate** | A sufficiently complete asset is available for structured review or controlled evaluation, but is not yet approved for general reliance. | Identity, scope, owner, grounding and review criteria are recorded. | Promoted to active after required review, returned for revision, or withdrawn. |
| **Active** | The asset is approved for use within its declared scope and version. | Required reviews and acceptance criteria are satisfied; dependencies and lifecycle are explicit. | Remains active, becomes legacy, is deprecated or is retired under change control. |
| **Legacy** | The asset remains available for existing consumers but is no longer the preferred current asset. | Successor or reason for retaining the older line is documented. | Consumers migrate; the asset may be deprecated and then retired. |
| **Deprecated** | The asset is no longer recommended for new use; consumers are expected to migrate or follow the declared retirement plan. | Reason, effective date or review point, successor/mapping where applicable, and migration guidance are published. | Retired after the declared transition conditions are met, or reinstated by an explicit decision. |
| **Retired** | The asset is no longer maintained or approved for use. Its historical identity and record are retained. | Retirement decision, impact review, retention and successor/no-successor rationale are recorded. | No ordinary reactivation; a new proposal is required for renewed use. |

Not every asset must pass through every state in a rigid sequence. For example, a proposed item may be withdrawn, or a candidate may be superseded. Record the actual transition and rationale.

### 7.1 Lifecycle transition record

For every material transition, record:

- asset identifier and current version;
- previous and new lifecycle state;
- decision authority and accountable owner;
- effective date or review point;
- reason and supporting evidence;
- affected consumers and known dependencies;
- successor, replacement or explicit no-replacement rationale;
- mapping and migration instructions;
- retention and archival location;
- communication and follow-up responsibilities.

Do not reuse a retired identifier for a different semantic object. A replacement receives its own identity and declares its relationship to the predecessor.

### 7.2 Deprecation and retirement

Deprecation is a managed transition, not a deletion notice. A deprecation record should state:

- why the asset is being deprecated;
- whether a successor exists and how it differs;
- which consumers are affected;
- how mappings preserve or qualify meaning;
- what consumers must change;
- the expected transition period or review date;
- where the historical version remains accessible.

If no replacement exists, state that explicitly and explain the consequences. Do not claim a lossless migration where semantics have changed or information is unavailable.

Retired content should remain traceable in version control and in any applicable archive or registry history. Removal from a current index does not justify deleting the historical decision record.

## 8. Versioning and compatibility

Versioning must communicate semantic compatibility, not just file-edit history.

### 8.1 Version format

For versioned ESA assets, use semantic versioning:

`MAJOR.MINOR.PATCH`

- **MAJOR:** incompatible semantic or architectural change, including changed meaning, removed or redefined identifiers, altered relationship semantics, changed required constraints or a migration that consumers must perform.
- **MINOR:** backward-compatible addition, such as a new optional pattern rule, a new scoped asset or an additive mapping that preserves existing meanings.
- **PATCH:** backward-compatible correction that does not change the intended semantic contract.

Use pre-release labels (for example, `0.3.0-draft.1`) for work that is not approved for active use. A `0.x` version is not a promise of stable compatibility. Use `1.0.0` only when the asset has an identified owner, a declared scope and contract, completed required review, and an explicit active-release decision.

This versioning policy applies to released semantic assets and contracts. It does not require every Markdown file or repository commit to carry an independent version number. The repository commit and PR provide source history; the asset version identifies the governed semantic release.

### 8.2 Compatibility statement

Every versioned asset should declare:

- its current version and lifecycle state;
- the scope and contract covered by that version;
- compatible predecessor versions, if known;
- breaking changes and affected identifiers or relationships;
- migration requirements and mappings;
- dependencies on other asset versions or repository contracts.

A release note should distinguish additions, corrections, deprecations, removals and known limitations. Never infer compatibility solely from a version number or a successful CI run.

### 8.3 Identity, namespace and provenance

Identifiers should be stable, unambiguous within their declared namespace and independent of mutable display labels. Record the authority that issues them and the policy for aliases, redirects and replacement identifiers.

A mapping or copied representation must preserve source identity and provenance. At minimum, record source authority, source identifier, source version or effective date, mapping relation, target identity, rationale, owner and validity where applicable.

## 9. Evidence, sources and decision records

Material semantic claims require evidence proportionate to their impact. Evidence may include standards, regulations, authoritative industry publications, empirical observations, stakeholder decisions or internal architecture records. Label the evidence type; do not imply that all evidence has equal normative force.

For each material source, record as applicable:

- stable evidence identifier;
- exact title and publisher or issuing authority;
- source location or citation;
- publication, effective and retrieval/review dates;
- jurisdiction and scope;
- the claim or decision it supports;
- status (current, draft, superseded, disputed or historical);
- limitations, interpretation caveats and known gaps.

Distinguish three kinds of statement:

1. **External requirement:** a requirement imposed by a regulator, standard or other external authority.
2. **Observed evidence:** a reported condition, practice, data point or stakeholder position.
3. **ESA design decision:** the architectural rule selected by the accountable owner in response to requirements and evidence.

A source does not become an ESA rule merely by being cited. Where sources conflict, preserve the conflict, identify the relevant authority and record the resolution or open decision.

For material decisions, use an architecture decision record (ADR) or an equivalent section in the CR. State context, decision, alternatives, rationale, consequences, owner and date. Link the record from the affected asset.

## 10. Cross-federation coordination

ESA is part of a federation of repositories with distinct authorities. Cross-repository changes must be coordinated deliberately.

| Affected concern | Required coordination |
|---|---|
| Formal ontology classes, properties, axioms, restrictions or reasoning profiles | Open or update the paired EO change; EO approves its formal ontology content. |
| Concept definitions, concept relationships, profiles or mappings owned by the Concepts Model | Coordinate with the Concepts Model owner and its change process. |
| Canonical enterprise entity or relationship contracts | Coordinate with the Metamodel owner and use its current contract and validation process. |
| Typed catalogue records or reusable catalogue assets | Coordinate with the owning `dea-catalog-*` repository; ESA guidance is not a substitute for a catalogue record. |
| Registry admission, asset class, publication or registry lifecycle | Follow the Assessment Registry's current contract and decision process. |
| ECF derivation or foundational enterprise axiom | Verify against the current `dea-metaframework` authority; do not locally redefine the ECF. |

### 10.1 Paired changes

When two repositories must change together:

1. identify the shared requirement and the owner of each deliverable;
2. record both CR identifiers and the dependency relationship;
3. agree the semantic contract and sequence before landing incompatible halves;
4. make the PRs independently reviewable while retaining explicit cross-links;
5. verify each repository's checks and acceptance criteria;
6. update both delivery records with the actual merge and release state.

A paired CR is not a claim that both repositories have merged. Record partial delivery when only one side has landed. Do not publish an asset as complete if a required paired contract remains unresolved.

### 10.2 Registry boundary

The ESA repository may maintain a candidate `registry-manifest.yaml` and prepare evidence for submission. The manifest is a local declaration, not an admission token. Only the Assessment Registry can confirm acceptance, publication, registry version or registry lifecycle state under its current rules.

Do not invent registry fields, status transitions or admission criteria. Check the live registry contract and validator at the time of submission. Keep repository lifecycle and registry lifecycle distinct, and cross-reference the registry record once one exists.

## 11. Pattern governance

Patterns are reusable architectural guidance maintained by ESA. Their presence in `patterns/` does not automatically make them normative requirements or ArchitecturePattern catalogue records.

Each pattern should identify:

- stable pattern identifier and title;
- status and version where governed as a released asset;
- intent, applicability and exclusions;
- context and forces;
- architectural rules, components and relationships;
- application procedure and a clearly labelled example;
- consequences, trade-offs and anti-patterns;
- review questions and evidence expectations;
- related ESA tenets, axioms, patterns and external authorities;
- owner and change history.

A pattern may be marked as guidance, candidate for adoption, approved for use, superseded or retired. The pattern index must reflect the actual status. Adoption by a sector asset should identify the pattern version and any deliberate deviation.

Changes to a pattern that alter its semantic contract require a CR and compatibility assessment. A pattern that is superseded remains historically traceable. The [dea-catalog-patterns](https://github.com/technehub-labs/dea-catalog-patterns) repository remains the authority for its own ArchitecturePattern catalogue records and admission requirements.

## 12. Repository structure, documentation and publication

Maintain the repository as an inspectable architecture product.

- Keep the README as the authoritative entry point for purpose, boundaries, status and navigation.
- Keep `patterns/PATTERN-INDEX.md` aligned with the pattern files and their actual status.
- Keep `sectors/SECTOR-INDEX.md` aligned with sector assets and their lifecycle state.
- Keep `change-requests/README.md` aligned with CR state and delivery progress.
- Update `CHANGELOG.md` for material delivered changes and known pending work.
- Keep `registry-manifest.yaml` accurate and distinguish candidate metadata from actual registration.
- Link evidence and decisions from the asset they support.
- Avoid empty placeholder files that imply a deliverable exists when it does not.

A published or merged README must not claim that a planned sector, validator, registry entry or normative pattern is delivered. Use explicit states such as planned, proposed, candidate, delivered, active, pending review or not registered.

## 13. Validation and assurance

Validation has several levels. State which level was performed and what it proves.

| Validation level | Examples | What it establishes |
|---|---|---|
| Structural | Required paths, naming conventions, expected files. | Repository layout meets the tested structural rules. |
| Syntax | YAML, JSON, Markdown link or diagram syntax checks. | Files parse or render under the tested tooling. |
| Contract | Schema or validator checks against an authoritative contract. | The tested artifact conforms to that specific contract and version. |
| Semantic review | Human or tool-assisted review of meaning, scope, relationships, grounding and evidence. | Reviewers have assessed the semantic claims and architecture; record the scope and findings. |
| Cross-federation review | Paired repository and owner review. | The affected authorities have considered the coordinated change. |
| Registry admission | Registry validator and steward decision. | The registry has accepted the asset under its own process. |

The current repository CI is a lightweight structural and manifest check. It is not a semantic reasoner, a complete ESA conformance validator, a domain-content validator or an Assessment Registry admission process.

Do not write "conformant" when only structural CI passed. Use precise statements such as "structural checks passed" and identify any manual review or contract validation separately. A failed check must be resolved or explicitly accepted as a documented exception before the PR is described as verified.

## 14. Exceptions and governance review

An exception is a deliberate, bounded departure from an approved ESA rule. It must not be introduced silently in an example or sector asset.

An exception request should record:

- the rule and asset affected;
- the reason compliance is not feasible or appropriate;
- the scope and consumers affected;
- risks and compensating controls;
- whether the exception is temporary or permanent;
- the accountable approver;
- an expiry date or review trigger for temporary exceptions;
- the plan to remove or formalise the exception.

Exceptions affecting another repository require that authority's agreement. An ESA exception cannot waive EO, Metamodel, catalogue or registry requirements.

Review this guide when the ESA authority model, CR process, lifecycle policy, versioning approach or federation contracts materially change. Propose revisions through a numbered CR and preserve the previous policy in Git history.

## 15. Practical governance checklist

Before submitting a material ESA change, confirm:

- [ ] The owning authority and accountable asset owner are identified.
- [ ] The change is classified and a CR exists where required.
- [ ] Scope, objectives and exclusions are explicit.
- [ ] Relevant tenets, axioms, ECF derivation and external constraints are traced.
- [ ] Alternatives, consequences and compatibility impact are documented.
- [ ] Identifiers, provenance, version and lifecycle implications are addressed.
- [ ] Required domain and cross-pillar reviewers are identified.
- [ ] Evidence and decision records are linked and limitations are visible.
- [ ] Paired changes and dependencies are sequenced and tracked.
- [ ] README, indexes, changelog and manifests reflect actual delivery status.
- [ ] Validation claims accurately describe the checks performed.
- [ ] Migration, deprecation, replacement or retirement guidance exists where needed.
- [ ] Registry status is confirmed by the registry rather than inferred locally.

## 16. Related ESA authorities

- [ESA Charter](./CHARTER.md)
- [ESA Tenets](./TENETS.md)
- [ESA Axioms](./axioms/README.md)
- [ESA Pattern Index](./patterns/PATTERN-INDEX.md)
- [Specialized-Asset Authoring Playbook](./BUILD-A-SPECIALIZED-ASSET.md)
- [Change Request Index](./change-requests/README.md)
- [CR-ESA-01](./change-requests/CR-ESA-01.md)
- [CR-ESA-02 — Telecom Operator](./change-requests/CR-ESA-02.md)
- [Enterprise Ontology](https://github.com/technehub-labs/dea-ontology)
- [Concepts Model](https://github.com/technehub-labs/dea-concepts-model)
- [OpenDEA Metamodel](https://github.com/technehub-labs/dea-metamodel)
- [Assessment Registry](https://github.com/Assessment-Models/assessment-registry)
