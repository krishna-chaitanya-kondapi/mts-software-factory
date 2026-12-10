# MTS Learning, Practice & Assessment

```yaml
artifact_id: PRODUCT-MTS
artifact_type: product
station: M1
status: draft
version: 0.10
owner: MTS / Krishna Chaitanya
approvers: []
source_ids:
  - source-material/mts/ela/product/product-2026-11-05-v1.md
  - source-material/mts/ela/product/product-2026-11-07-v1.md
  - source-material/mts/math/product/product-2026-08-23-v1.md
  - source-material/mts/math/product/product-2026-11-06-v1.md
  - source-material/mts/math/product/product-2026-11-07-v1.md
requirement_ids: []
atomic_entity_ids:
  - INT-MTS-001
  - OUT-MTS-001
  - OUT-MTS-002
  - OUT-MTS-003
  - OUT-MTS-004
  - OUT-MTS-005
  - FA-01-CUR
  - FA-02-SRC
  - FA-03-ASM
  - FA-04-MAT
  - FA-05-QLT
  - FA-06-REL
  - FA-07-IMP
delta_ids: []
supersedes: []
downstream_ids: [BUSINESS-ARCHITECTURE-MTS, ONTOLOGY-MTS, REQUIREMENT-VERIFICATION-MAPPING-MTS]
last_verified_against: []
```

[Specifications index](../README.md) · [Level 1 index](README.md) · [Next: Business Architecture](../../business-architecture.md)

## 1. Holistic Overview

### Product Intent

<a id="int-mts-001"></a>

**INT-MTS-001:** Help teachers turn approved learning goals into trustworthy educational materials, improving preparation and learning through accountable review and feedback.

MTS supports teachers in planning, preparing and delivering effective Math and ELA educational materials.

**The educational product exists to support learning. The Software Factory exists to build and improve that product.**

### Product Landscape

![MTS Product Landscape](diagrams/01-product/factory-mts-P1-product-landscape-to-be-v2.svg)

| Core offering | Purpose |
|---|---|
| Weekly Practice | Develop skills and proficiency through progressive practice. |
| Mock Assessments | Assess learning and readiness under specified conditions. |
| Topic Mastery | Develop conceptual understanding and support revision. |

Curriculum planning, source management, material production, verification, release and continuous improvement support these offerings.

Math and ELA are the current subject scope. Grade 1 Math Weekly Practice is the first proposed adoption slice, not the complete product scope.

### Educational Product Value Stream

![Educational Product Value Stream](diagrams/01-product/factory-mts-P1-value-stream-to-be.svg)

| Value dimension | Intended benefit |
|---|---|
| Educational | Improved understanding, proficiency, retention and independent application. |
| Educator | Reduced preparation effort and dependable, suitable educational materials. |
| Operational | Correct, traceable, readable and authorized deliverables. |

Correct educational materials enable learning but do not, by themselves, establish improved learning.

### Guiding Principles

| Primary area | Principle |
|---|---|
| [Curriculum](#fa-01-cur) | Progressive, age-appropriate intellectual challenge. |
| [Assessment](#fa-03-asm) | Understanding before memorization. |
| [Assessment](#fa-03-asm) | Meaningful practice and assessment that informs learning. |
| [Production](#fa-04-mat) | Clarity and readability. |
| [Quality](#fa-05-qlt) | Accuracy before publication. |

Short functional-area names link to the full canonical ID and name in Section 3. Groupings are review aids, not exclusive applicability boundaries.

These proposed educational principles guide product decisions. Binding obligations are specified through business rules, invariants and requirements.

### Scope and Status

Teachers retain ownership of learning goals. Subject reviewers assess educational suitability. A named human authorizes publication.

Standalone lessons and separate diagnostic capabilities are later offerings. Broader learner analytics and SAT/ACT score estimates are deferred. Additional subjects are not committed scope.

The product definition remains draft. Detailed subject requirements, outcome baselines, verification coverage and implementation maturity require further review.

### Detailed Reading Guide

- [Goals, Users and Intended Outcomes](#2-goals-users-and-intended-outcomes)
- [Functional Areas and Capabilities](#3-functional-areas-and-capabilities)
- [Educational Materials](#4-educational-materials)
- [Product Outcomes and Success Evidence](#5-product-outcomes-and-success-evidence)
- [Requirements, Boundaries and Decision Rights](#6-requirements-boundaries-and-decision-rights)
- [Open Decisions](#7-open-decisions)
- [Related Authoritative Artifacts](#8-related-authoritative-artifacts)

---

<a id="2-intent-and-users"></a>

<a id="goals-principles-and-requirements"></a>

## 2. Goals, Users and Intended Outcomes

<a id="product-goals-and-principles--proposed-extension"></a>

### 2.1 Proposed Product Goals

Goals express desired achievements; intended outcomes describe expected results. Actual outcomes require evidence.

| Primary area / scope | Goal | Intended outcome | Candidate success measure |
|---|---|---|---|
| [Curriculum](#fa-01-cur) | Enable progressive instruction | Materials follow appropriate curriculum progression. | Curriculum alignment and coverage |
| [Assessment](#fa-03-asm) | Develop conceptual understanding | Students explain underlying concepts. | Conceptual comprehension tasks |
| [Assessment](#fa-03-asm) | Develop independent application | Students solve unfamiliar problems. | Transfer-question performance |
| [Assessment](#fa-03-asm) | Strengthen proficiency and retention | Students accurately apply previously learned skills. | Comparable longitudinal assessments |
| Product-wide | Improve educator productivity and trust | Teachers prepare and use dependable materials with less correction effort. | Preparation time, defects and educator feedback |

Primary associations are review groupings, not exclusive applicability rules. These goals and measures are proposed. Numerical targets and observation methods require approval. They do not authorize new learner analytics or collection of student data.

### 2.2 Users and Beneficiaries

| Participant | Product value and responsibility |
|---|---|
| Teachers and curriculum owners | Define learning goals, plan instruction and prepare materials. |
| Students and families | Learn, practice and revise using dependable materials. |
| Subject reviewers | Independently assess content correctness and educational suitability. |
| Release operators | Deliver the authorized material set. |
| Product owner | Own product scope, priorities and material changes. |

Runs may be weekly, class-based, topic-based or source-based. Required formats and detail depend on the approved subject and artifact profile.

## 3. Functional Areas and Capabilities

<a id="functional-areas-and-capabilities"></a>

Functional areas describe what the product must be capable of doing.

Detailed capabilities, processes and rules remain in [Business Architecture](../../business-architecture.md#functional-areas-and-capabilities).

| Functional area | Responsibility | Capabilities (scope priority) |
|---|---|---|
| <a id="fa-01-cur"></a>FA-01-CUR — Curriculum & Run Planning | Define learner/course scope, objectives, progression and assessment plans. | [CAP-001](../../business-architecture.md#cap-001) — Scope definition (Initial)<br>[CAP-002](../../business-architecture.md#cap-002) — Curriculum progression (Initial) |
| <a id="fa-02-src"></a>FA-02-SRC — Content & Source Management | Discover, qualify, select, transform and author content. | [CAP-003](../../business-architecture.md#cap-003) — Source discovery and qualification (Initial)<br>[CAP-004](../../business-architecture.md#cap-004) — Content selection and authoring (Initial)<br>[CAP-005](../../business-architecture.md#cap-005) — Lessons and references (Later) |
| <a id="fa-03-asm"></a>FA-03-ASM — Learning, Practice & Assessment | Design practice and assessments; provide corresponding answers, solutions and rubrics. | [CAP-006](../../business-architecture.md#cap-006) — Practice and assessment design (Initial)<br>[CAP-007](../../business-architecture.md#cap-007) — Answers, solutions and rubrics (Initial)<br>[CAP-008](../../business-architecture.md#cap-008) — Diagnostics and readiness (Later)<br>[CAP-009](../../business-architecture.md#cap-009) — Learner performance analysis (Deferred)<br>[CAP-010](../../business-architecture.md#cap-010) — SAT/ACT score estimation (Deferred) |
| <a id="fa-04-mat"></a>FA-04-MAT — Educational Material Production | Compose and render student and teacher materials, including Math notation and visuals. | [CAP-011](../../business-architecture.md#cap-011) — Material composition and rendering (Initial)<br>[CAP-012](../../business-architecture.md#cap-012) — Mathematical notation and visuals (Initial) |
| <a id="fa-05-qlt"></a>FA-05-QLT — Quality & Verification | Independently review educational content and rendered artifacts. | [CAP-013](../../business-architecture.md#cap-013) — Independent verification (Initial) |
| <a id="fa-06-rel"></a>FA-06-REL — Release & Delivery | Authorize, publish and reconcile approved materials. | [CAP-014](../../business-architecture.md#cap-014) — Authorization, publication and reconciliation (Initial) |
| <a id="fa-07-imp"></a>FA-07-IMP — Coverage & Improvement | Track confirmed curriculum coverage and improve production from evidence. | [CAP-015](../../business-architecture.md#cap-015) — Confirmed curriculum coverage (Initial)<br>[CAP-016](../../business-architecture.md#cap-016) — Defect-driven improvement (Initial) |

Capability labels are concise navigation aids. Full definitions and initial, later and deferred classifications remain governed by the business architecture. Capability scope is not a claim of implementation maturity.

## 4. Educational Materials

<a id="4-educational-material"></a>

The catalog preserves the existing material types and priority sequence. Periodicity is a typical trigger rather than a fixed calendar.

| # | Material | Purpose / trigger | Math specialization | ELA specialization |
|---|---|---|---|---|
| 1 | Weekly practice worksheet | Planned practice; weekly | Grade/course, week, daily sections, approved practice mix and questions | Grade/week, passages, comprehension, vocabulary and evidence references as applicable |
| 2 | Answer and solution key | Support each applicable assessable worksheet/test | Matched answers, worked methods and scoring where applicable | Matched answers, passage evidence, rationale and acceptable responses where relevant |
| 3 | Topic cheatsheet / summary sheet | Concept review; topic, unit or revision period | Concepts, formulas, methods, checked examples and conditions | Language, reading/writing concepts, rules, examples and vocabulary |
| 4 | Mock / benchmark assessment | Assess learning; assessment window or request | Selected questions, preserve source notation and figures, timing/scoring when specified | Selected passages and items, timing/scoring when specified, answer mapping |
| 5 | Class / topic practice | Develop a targeted skill; class, topic or assignment | Learning target, examples/directions, sequenced practice and key as needed | Grammar, vocabulary, reading/writing tasks, texts/prompts and rubric/key as needed |
| 6 | Lesson plan / teaching notes | Guide instruction; lesson or unit | Objectives, teaching sequence, activities/examples and understanding checks | Objectives, teaching sequence, texts/examples, activities and understanding checks |
| 7 | Diagnostic / readiness assessment | Identify bounded readiness or learning gaps | Target skills/items, scoring assumptions, interpretation and uncertainty | Language/reading skills, diagnostic prompts, scoring rubric, interpretation and uncertainty |

All listed material types apply to Math and ELA.

The catalog includes future offerings; it does not activate later or deferred capabilities.

The initial MVP focuses on Weekly Practice, Mock Assessments and Topic Mastery. Topic Mastery includes detailed topic notes and guides, distinct from later standalone lessons. Answer and solution keys are supporting artifacts across applicable offerings.

<a id="intended-product-outcomes"></a>

## 5. Product Outcomes and Success Evidence

<a id="5-product-outcomes"></a>
<a id="product-outcomes"></a>

The following existing outcomes describe product-enabling and operational results. Their identifiers and intended meanings are preserved.

| Primary area | Outcome | Intended result | Requirement references |
|---|---|---|---|
| [Curriculum](#fa-01-cur) | <a id="out-mts-001"></a>OUT-MTS-001 — Scope fidelity | Approved objectives and artifacts are accounted for; exclusions are respected. | [REQ-001](../../requirement-verification-mapping.md#req-mts-001), [REQ-007](../../requirement-verification-mapping.md#req-mts-007) |
| [Sources](#fa-02-src) | <a id="out-mts-003"></a>OUT-MTS-003 — Source integrity | Source, permission and required fidelity are clear. | [REQ-002](../../requirement-verification-mapping.md#req-mts-002) |
| [Quality](#fa-05-qlt) | <a id="out-mts-002"></a>OUT-MTS-002 — Educational correctness | Released assessable content and its support receive independent review. | [REQ-003](../../requirement-verification-mapping.md#req-mts-003), [REQ-004](../../requirement-verification-mapping.md#req-mts-004) |
| Shared — [Production](#fa-04-mat), [Quality](#fa-05-qlt), [Release](#fa-06-rel) | <a id="out-mts-004"></a>OUT-MTS-004 — Artifact and release integrity | The approved materials are matched, checked and delivered to the confirmed destination. | [REQ-005](../../requirement-verification-mapping.md#req-mts-005), [REQ-006](../../requirement-verification-mapping.md#req-mts-006), [REQ-009](../../requirement-verification-mapping.md#req-mts-009) |
| [Improvement](#fa-07-imp) | <a id="out-mts-005"></a>OUT-MTS-005 — Improvement | Baseline evidence and observations guide approved improvements. | [REQ-008](../../requirement-verification-mapping.md#req-mts-008) |

The corresponding acceptance and verification criteria remain in the [Requirement-Verification Mapping](../../requirement-verification-mapping.md).

### Functional outcome navigation

This index follows the canonical functional-area sequence and explicit capability–requirement–outcome traces. It is not an exhaustive applicability or ownership matrix; broader coverage and cross-cutting obligations remain in the canonical mapping.

| Area | Outcome references | Related requirement references |
|---|---|---|
| [Curriculum](#fa-01-cur) | [OUT-MTS-001](#out-mts-001) | [REQ-MTS-001](../../requirement-verification-mapping.md#req-mts-001) |
| [Sources](#fa-02-src) | [OUT-MTS-003](#out-mts-003) | [REQ-MTS-002](../../requirement-verification-mapping.md#req-mts-002) |
| [Assessment](#fa-03-asm) | [OUT-MTS-002](#out-mts-002) | [REQ-MTS-003](../../requirement-verification-mapping.md#req-mts-003) |
| [Production](#fa-04-mat) | [OUT-MTS-004](#out-mts-004) | [REQ-MTS-009](../../requirement-verification-mapping.md#req-mts-009) |
| [Quality](#fa-05-qlt) | [OUT-MTS-002](#out-mts-002), [OUT-MTS-004](#out-mts-004) | [REQ-MTS-004](../../requirement-verification-mapping.md#req-mts-004), [REQ-MTS-005](../../requirement-verification-mapping.md#req-mts-005) |
| [Release](#fa-06-rel) | [OUT-MTS-004](#out-mts-004) | [REQ-MTS-006](../../requirement-verification-mapping.md#req-mts-006) |
| [Improvement](#fa-07-imp) | [OUT-MTS-001](#out-mts-001), [OUT-MTS-005](#out-mts-005) | [REQ-MTS-007](../../requirement-verification-mapping.md#req-mts-007), [REQ-MTS-008](../../requirement-verification-mapping.md#req-mts-008) |

### Output vs. Outcome — Weekly Practice Example

| Concept | Example |
|---|---|
| Learning goal | Develop independent arithmetic skills. |
| Product output | Grade 1 weekly worksheet and answer key. |
| Verification | Correct answers, matched key and approved presentation. |
| Validation | Practice is suitable for the intended learning objectives. |
| Intended educational outcome | Students independently apply the practiced skills. |
| Observed educational outcome | Student performance demonstrated through appropriate assessment (illustrative, not measured here). |

Verification establishes artifact conformance. Validation establishes fitness for intended educational use. Observation establishes evidence of realized educational benefits.

No achieved outcome or numerical target is asserted without an appropriate observation method and evidence. Set targets after measures, privacy controls and baselines are agreed.

<a id="scope-and-boundaries"></a>

## 6. Requirements, Boundaries and Decision Rights

<a id="6-boundaries-and-decision-rights"></a>

### Requirements and Traceability

Intent and goals motivate capabilities. Requirements specify the behavior, properties and constraints necessary to realize those capabilities and intended outcomes.

Acceptance and verification criteria establish the conditions and evidence for assessing requirements.

For example, trustworthy educational materials require independent review:

| Traceability entity | Existing reference |
|---|---|
| Product intent | [INT-MTS-001](#int-mts-001) |
| Intended outcome | [OUT-MTS-002](#out-mts-002) |
| Capability | [CAP-013](../../business-architecture.md#cap-013) |
| Business rule | [RULE-004](../../business-architecture.md#rule-004) |
| Invariant | [INV-004](../../ontology.md#inv-004) |
| Requirement | [REQ-MTS-004](../../requirement-verification-mapping.md#req-mts-004) |
| Acceptance criterion | [AC-MTS-004.1](../../requirement-verification-mapping.md#ac-mts-004-1) |
| Verification criterion | [VC-MTS-004](../../requirement-verification-mapping.md#vc-mts-004) |

The [Requirement and Acceptance Catalog](../../requirement-verification-mapping.md#requirement-and-acceptance-catalog) remains the authoritative home for detailed requirements and criteria.

### Boundaries and Authority

| Area / scope | Boundary or decision right |
|---|---|
| [Curriculum](#fa-01-cur) | Teachers own learning goals. |
| [Sources](#fa-02-src) | MTS does not bypass source permissions. |
| [Quality](#fa-05-qlt) | Subject reviewers judge educational suitability. |
| [Release](#fa-06-rel) | A named human authorizes publication; MTS does not treat staging as publication. |
| Product-wide | The product owner owns product scope and priorities. |
| Cross-cutting | MTS does not silently change intent. Privacy, source permission, artifact integrity and release authority govern applicable workflows. |

Factory engineering principles remain in the [Factory Strategy](../../strategy/ai-sdlc/ai-sdlc-software-factory-strategy.md#2-non-negotiable-factory-constitution).

## 7. Open Decisions

| Area / scope | Decision | Required clarification |
|---|---|---|
| [Production](#fa-04-mat) | Artifact profiles | Establish presentation, branding, readability and accessibility requirements. |
| Shared — [Quality](#fa-05-qlt), [Release](#fa-06-rel) | Quality and release | Resolve subject-specific criteria, review responsibilities, exception authority and release semantics. |
| Product-wide | Product scope | Ratify initial offering scope and subject-specific behavior. |
| Product-wide / cross-cutting | Educational outcomes | Agree observation methods, privacy safeguards, baselines and success measures. |
| Cross-cutting | Implementation maturity | Establish which capabilities are implemented, verified, released and observed. |

The [gap register](../../requirement-verification-mapping.md#gaps-and-next-decisions) remains the authoritative record of detailed gaps.

## 8. Related Authoritative Artifacts

| Artifact | Responsibility |
|---|---|
| [Business Architecture](../../business-architecture.md) | Capabilities, processes, business policies and rules |
| [Ontology](../../ontology.md) | Domain terms, entities, relationships and invariants |
| [Requirement-Verification Mapping](../../requirement-verification-mapping.md) | Requirements, acceptance criteria, verification criteria and evidence relationships |
| [Software Factory Strategy](../../strategy/ai-sdlc/ai-sdlc-software-factory-strategy.md) | Engineering methodology, principles and factory governance |
| [MVP Review Workspace](../../specs/mvp/README.md) | Progressive conceptual, logical, implementation and technical reviews |

Historical inputs and provenance remain in artifact metadata and the [source inventory](../../source-material/README.md). Historical evidence is not automatic authority.

<a id="authority-and-review-metadata"></a>

### Visual Provenance

The canonical product definition also serves as P1 Product Intent Canvas (RVC-P1-MTS; scope: factory / MTS product; state: To-Be; owner: MTS product owner; Reviewability Engineering 1.0.0). The former revision 2 was a proposed revision with earlier approval retained for the baseline only. The [historical P1 review at the pre-migration commit](https://github.com/krishna-chaitanya-kondapi/mts-software-factory/blob/fc5a35efbb56b30fd759c7aaf358896345454d42/specs/mvp/level-1-conceptual-foundation/01-product.md) preserves its full approval record, source revision 5a97d62ccc7e2e2f4b5fa2fd36932911e995bb, and conceptual evidence limits. The revision-1 landscape and value stream were human-approved on 2026-11-20. Their approved source hashes are respectively `dee7921df5ddc8d3d99fd9e7cf5b56804f7ec5ab221ff84062956161a9a31a6a` and `f17da4121f56e91b0bc9f9e4654c089fa357129e6316c2d31f3c93fac51f3bf8`. Review pattern: P1 Product Landscape + conceptual value-stream companion. This is conceptual review, not runtime verification.

For complementary review, see [architecture](../mvp/level-1-conceptual-foundation/02-architecture.md), [completion](../mvp/level-1-conceptual-foundation/03-definition-of-done.md), and [Grade 1 Math Weekly Practice](../mvp/level-2-logical-detail-and-structured-contracts/weekly-practice/README.md). Model/harness portability where feasible and agreed resource limits remain applicable factory concerns.

The revised Product Landscape SVG was explicitly approved by the human owner in conversation and persisted in commit `66375c5ca04af208637259ab4a8ef14c50fa610c`.

Approved source SHA-256:

`b26427fba2a2c34c51c05f4f92fb0a2dd5839a464373ea2a29d267db8e019eec`

The previous Product Landscape SVG and its approval history remain preserved. The existing Educational Product Value Stream is reused without modification.

Visual approval does not establish approval of the entire product definition, implementation readiness or authorization to release.
