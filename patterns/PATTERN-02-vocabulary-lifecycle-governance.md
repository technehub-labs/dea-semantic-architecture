# Pattern 02 — Vocabulary lifecycle governance

**Pattern family:** Vocabulary governance  
**Status:** Initial guidance, subject to review  
**Grounding:** ESA Tenet 2; Axiom 2 — Vocabulary governance  
**Primary concern:** Controlled evolution of governed terms and vocabularies

## Intent

Make vocabulary ownership, change, compatibility, deprecation and retirement explicit. A vocabulary is a governed semantic asset, not an informal list whose meaning can change without notice.

## Context and problem

Vocabularies are reused by business teams, systems, catalogs, integrations and sector models. A term may be renamed, redefined, split, merged or superseded. Without an owner, version policy and migration path, consumers cannot distinguish a harmless label correction from a breaking semantic change.

## Forces and decision drivers

- Vocabulary change is inevitable; silent change is avoidable.
- Consumers may adopt different release cadences.
- A replacement term may not be semantically identical to the term it replaces.
- Deprecation must preserve traceability without encouraging indefinite use of obsolete terms.
- Registry status and local lifecycle status are related but not interchangeable.

## Required governance record

Every governed vocabulary declares at least:

| Field | Requirement |
|---|---|
| Scope | Domain, sector, business area or technology area covered |
| Owner | Accountable Actor or organisational role |
| Identifier and namespace | Stable identity policy, distinct from display labels |
| Version | Declared version and compatibility policy |
| Lifecycle state | Proposed, candidate, active, legacy, deprecated or retired |
| Change policy | What constitutes editorial, compatible and breaking change |
| Provenance | Sources and rationale for definitions and changes |
| Dependencies | Known consumers, mappings and upstream authorities |
| Deprecation path | Successor, mapping, migration guidance or retirement archive |
| Review point | Steward and next review trigger or date |

## Lifecycle model

`proposed → candidate → active → legacy → deprecated → retired`

- **Proposed:** a change or vocabulary is being considered; not an authoritative consumer contract.
- **Candidate:** content is sufficiently specified for review and controlled evaluation.
- **Active:** approved for the declared scope and available for governed use.
- **Legacy:** retained for compatibility, but new adoption is discouraged.
- **Deprecated:** a formal notice that use should cease by a declared date or condition; replacement or retirement guidance is mandatory.
- **Retired:** no longer maintained for active use; retained or archived according to the repository's retention policy.

A lifecycle transition is a governed event, not a text edit. The transition record identifies the decision, effective version/date, rationale, affected consumers and migration action.

## Change classification

| Change | Typical treatment | Consumer impact |
|---|---|---|
| Typographical correction with no meaning change | Editorial revision | No semantic compatibility impact |
| Addition of a new term or concept | Minor-compatible change where policy permits | Consumers may opt in |
| Definition clarification that preserves intended extension | Compatible or review-required | Verify interpretation |
| Identifier or namespace change | Breaking unless stable aliasing is maintained | Mappings and references require migration |
| Meaning narrowed, broadened or split | Breaking semantic change | Explicit successor and mapping required |
| Term deprecated or retired | Lifecycle transition | Consumer migration and retention plan required |

Version increments must follow the vocabulary's declared policy; this pattern does not impose a repository-wide SemVer interpretation where the owning contract defines another scheme.

## Application procedure

1. Appoint an accountable owner and operational steward.
2. Define scope, namespace, identifier policy and authoritative sources.
3. Publish the initial vocabulary with definitions and provenance.
4. Declare lifecycle and versioning policy before broad adoption.
5. Record every material change with rationale and impact assessment.
6. For deprecation, publish a successor or an explicit no-successor retirement rationale, mappings where meaningful, and a migration window.
7. Notify known consumers and update dependent taxonomies, thesauri, concept records and ontology mappings through their owning authorities.
8. Retain retired versions and transition evidence; do not silently overwrite historical meaning.

## Worked example

A sector vocabulary contains the term `Network Service`. A later architecture distinguishes `Connectivity Service` and `Network Assurance Service`. This is not a label rename: the former concept has been decomposed. The owner issues a new version, records the split, defines mappings from the legacy concept to both successors with the appropriate mapping semantics, identifies consumers requiring review, and marks the prior term legacy before deprecation.

## Anti-patterns

- Ownerless vocabularies.
- Reusing an identifier after changing its meaning.
- Marking a term deprecated without a successor, migration guidance or explicit retirement rationale.
- Treating a registry's publication status as a substitute for vocabulary lifecycle governance.
- Deleting retired terms and thereby breaking provenance or historical interpretation.

## Review questions

- Is there one accountable owner?
- Are identifiers independent of labels?
- Can consumers determine what changed between versions?
- Does every deprecated item have a documented path?
- Are mappings semantically qualified rather than assumed to mean equivalence?

## Related OpenDEA authorities

- [ESA Tenets](../TENETS.md) and [Axiom 2](../axioms/axiom-02-vocabulary-governance.md).
- [Concepts Model](https://github.com/technehub-labs/dea-concepts-model) for concept identity and mappings.
- [Assessment Registry](https://github.com/Assessment-Models/assessment-registry) for registry-level publication and lifecycle projection where applicable.
