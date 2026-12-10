# Specifications — progressive elaboration

**Status:** Option B migration in progress. Canonical Product Definition relocated and P1 consolidated; Business Architecture relocated without semantic changes. Remaining canonical documents and review levels retain their existing locations until their bounded migration increments.

## Reading sequence

| Level | Entry point |
|---|---|
| 1 — Conceptual Foundation | [Level 1 index](level-1-conceptual-foundation/README.md) |
| 2 — Logical detail and structured contracts | [Current Level 2](mvp/level-2-logical-detail-and-structured-contracts/README.md) |
| 3 — Implementation review | [Current Level 3](mvp/level-3-implementation-review/README.md) |
| 4 — Technical detail | [Current Level 4](mvp/level-4-technical-detail/README.md) |

Review depth is distinct from maturity, M0–M8 stations and convergence routes. Canonical documents may contain detailed catalogs after their conceptual overviews.

## Master document inventory and review sequence

This is the authoritative default grooming and review order for specification artifacts. It is distinct from the business process sequence, M0–M8 engineering stations, review-depth levels and convergence routes. Establish upstream intent and semantics to sufficient depth for the selected scope before reviewing dependent obligations and realization. Capture requirements and discoveries whenever identified; revisit affected upstream documents when needed. This is a dependency-driven baseline, not a mandatory waterfall.

### Level 1 — Conceptual Foundation

The first four documents form the Intent Quartet. The next two address solution realization and factory operation. A canonical document may contain a conceptual overview followed by detailed catalogs; its entry-point level does not classify every detail as conceptual.

| Order | Canonical target (relative to Level 1) | Review responsibility | Primary dependencies | Current document | Grooming / review status |
|---:|---|---|---|---|---|
| 01 | `01-product.md` | Intent, goals, principles, outcomes, scope and functional areas | Human intent | [Product Definition](level-1-conceptual-foundation/01-product.md) | v0.10 committed; latest independent rendered review pending |
| 02 | `02-business-architecture.md` | Value streams, capabilities, processes, policies, rules and business decision rights | Product | [Business Architecture](level-1-conceptual-foundation/02-business-architecture.md) | v0.6 relocated; v0.7 proposal awaits human review/approval, not committed |
| 03 | `03-ontology.md` | Terms, entities, relationships, states and invariants | Product, Business Architecture | [Ontology](../ontology.md) | Canonical relocation and grooming pending |
| 04 | `04-requirement-verification-mapping.md` | Functional and quality requirements, acceptance criteria, verification criteria, coverage and completion evidence | Product, Business Architecture, Ontology | [Requirements & Verification](../requirement-verification-mapping.md); [V1 review view](mvp/level-1-conceptual-foundation/03-definition-of-done.md) | Canonical relocation and grooming pending |
| 05 | `05-solution-architecture.md` | System context, application/technical boundaries, architecture decisions and cross-cutting realization views | Intent Quartet to sufficient depth | [Existing architecture review](mvp/level-1-conceptual-foundation/02-architecture.md) | Target document approved; consolidation and grooming pending |
| 06 | `06-factory.md` | Knowledge and context, harness, execution, convergence, observability and learning | Applicable product/solution obligations and governing strategy | [Factory review](mvp/level-1-conceptual-foundation/04-factory.md) | Target numbering approved; relocation and grooming pending |

Target filenames are plans until the respective migration increment is committed. Current links resolve to existing documents. Approval of this sequence does not ratify their contents or establish implementation readiness.

**Current next review:** Business Architecture v0.7 proposal (02); after its applicable approval and verification, proceed to Ontology (03), then Requirements & Verification (04). Review status must be updated when an approved increment is completed.

### Architecture perspectives and authoritative content placement

| Perspective | Home / responsibility |
|---|---|
| L1 — Business Process Landscape and artifact production capability | 02 — Business Architecture |
| I1 — Domain Concept Map | 03 — Ontology |
| V1 — Definition of Done and verification obligations | 04 — Requirements & Verification; factory-wide completion mechanisms referenced from 06 |
| C1 — System Context and L1/I1/C1 overview | 05 — Solution Architecture |
| Q1 — Quality | 04 for obligations and criteria; 05 for realization |
| T1 — Technology | 05 — Solution Architecture |
| B1 — Cost | 05 for architecture/resource decisions; 06 for applicable factory budgets and telemetry |
| R1 — Responsibility (legacy A1) | 02 for business authority; 05/06 for realization and execution responsibilities |
| S1 — Security | 04 for obligations; 05 for trust boundaries and design |
| K1, E1, N1, O1 — Knowledge, Execution, Convergence, Observability | 06 — Factory Operating Model |

Preserve existing qualified view IDs, atomic IDs, definitions, approved SVG bytes and revision-specific provenance. Placement is a consolidation direction, not a new approval of the views. Do not duplicate obligations or authoritative definitions across perspectives.

### Levels 2–4 — Progressive elaboration

| Level | Default grooming sequence | Representative artifacts / current entry |
|---|---|---|
| 2 — Logical detail and structured contracts | Slice scope → applicable requirements → logical workflows → information and application design → execution and completion contracts | Swimlanes, state models, RunSpec, FCC; [Grade 1 Math Weekly Practice](mvp/level-2-logical-detail-and-structured-contracts/weekly-practice/README.md) |
| 3 — Implementation review | Components → skills and tools → executable controls → integration → verification | Component mappings, skills, tests, evals; [current Level 3](mvp/level-3-implementation-review/README.md) |
| 4 — Technical detail | Interfaces → schemas → algorithms → configuration → technical verification | API contracts, schemas, code, technical tests; [current Level 4](mvp/level-4-technical-detail/README.md) |

These are review responsibilities, not mandatory separate physical files. Elaborate only when necessary for a bounded vertical slice, and reference actual authoritative code, contracts and evidence.

### Review progression and maintenance

- Consult this inventory before creating, grooming, reviewing, relocating or consolidating specifications, and before selecting the next document.
- Identify the current document, dependencies, status, applicable review/approval boundary and next increment. Follow the dependency sequence; justify and trace deviations.
- Capture discoveries affecting other authoritative artifacts as proposed deltas; revisit upstream artifacts when changed intent, semantics, obligations or decisions require it.
- Apply the governing documentation and Reviewability Engineering standards; preserve canonical facts and avoid duplicate definitions.
- Respect human decision authority and applicable review gates. A proposed revision is not an approved revision; an approved conceptual review is not implementation or release authorization.
- Update this inventory's status and current links after each approved review or relocation increment. Level-specific indexes provide navigation and refer here for sequence and status; do not maintain competing status or dependency catalogs.

## Organization and naming

- Canonical specification entry points live under `specs/level-N-descriptive-name/`; use `README.md` for the reading index and `NN-descriptive-name.md` for primary reading documents in dependency order.
- Keep one authoritative definition in one canonical home. The holistic overview serves as the conceptual review lens; deeper levels add distinct detail rather than duplicate facts.
- Group and sequence entities by functional area where appropriate. Use short linked functional names in wide tables and preserve full IDs and names in canonical definitions.
- Store static visual companions in `diagrams/<numbered-document-stem>/`. Preserve approved filenames, bytes, IDs and provenance. Retain complementary views only where they add unique review value.
- Deeper slices use descriptive kebab-case names. Create contracts or references folders only when needed; link actual executable artifacts and evidence instead of copying.
- Preserve stable IDs, anchors and historical repository-root-relative source metadata. Verify references after moves; use temporary link-only compatibility pointers where inbound references have not yet been migrated.

See [governing strategy](../strategy/ai-sdlc/ai-sdlc-software-factory-strategy.md), [Reviewability Engineering](../strategy/reviewability-engineering/REVIEWABILITY-STANDARD.md), and [legacy workspace during migration](mvp/README.md). No implementation or release authorization is implied.
