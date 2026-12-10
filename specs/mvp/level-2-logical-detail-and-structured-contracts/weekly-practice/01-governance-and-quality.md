# 01 — Governance and quality

[Slice index](README.md) · [Next: Run and completion contract](02-run-and-completion-contract.md)

**Status:** proposed; logical selection only, no executed checks. Owner: product/quality owner. The [canonical mapping](../../../../requirement-verification-mapping.md), [rules](../../../../business-architecture.md#business-rules) and [invariants](../../../../ontology.md#invariants) retain authority.

## Three trace views

Intent/outcome → capability → REQ; policy → rule/invariant → obligation → control; REQ → AC → VC → test/eval/review → evidence → FCC decision. Relationships are many-to-many. Existing rules express business policy; no new registry or IDs. Review depth is independent of governance scope and execution phase.

| Canonical REQ / AC / VC | Rule | Invariant | Proposed pilot application |
|---|---|---|---|
| [REQ-MTS-001](../../../../requirement-verification-mapping.md#req-mts-001) / [AC-MTS-001.1](../../../../requirement-verification-mapping.md#ac-mts-001-1) / [VC-MTS-001](../../../../requirement-verification-mapping.md#vc-mts-001) | RULE-001 | INV-001 | Approved Grade 1 scope; reconcile outputs and preserve unrelated files |
| [REQ-MTS-002](../../../../requirement-verification-mapping.md#req-mts-002) / [AC-MTS-002.1](../../../../requirement-verification-mapping.md#ac-mts-002-1) / [VC-MTS-002](../../../../requirement-verification-mapping.md#vc-mts-002) | RULE-002 | INV-002 | Resolve external source permission/fidelity applicability |
| [REQ-MTS-003](../../../../requirement-verification-mapping.md#req-mts-003) / [AC-MTS-003.1](../../../../requirement-verification-mapping.md#ac-mts-003-1) / [VC-MTS-003](../../../../requirement-verification-mapping.md#vc-mts-003) | RULE-003 | INV-003 | Match item identities and revisions |
| [REQ-MTS-004](../../../../requirement-verification-mapping.md#req-mts-004) / [AC-MTS-004.1](../../../../requirement-verification-mapping.md#ac-mts-004-1) / [VC-MTS-004](../../../../requirement-verification-mapping.md#vc-mts-004) | RULE-004 | INV-004 | Independent arithmetic and suitability review |
| [REQ-MTS-005](../../../../requirement-verification-mapping.md#req-mts-005) / [AC-MTS-005.1](../../../../requirement-verification-mapping.md#ac-mts-005-1) / [VC-MTS-005](../../../../requirement-verification-mapping.md#vc-mts-005) | RULE-005 | INV-005 | Invalidate affected evidence after change |
| [REQ-MTS-006](../../../../requirement-verification-mapping.md#req-mts-006) / [AC-MTS-006.1](../../../../requirement-verification-mapping.md#ac-mts-006-1) / [VC-MTS-006](../../../../requirement-verification-mapping.md#vc-mts-006) | RULE-006/007/011 | INV-006/007/009 | Five Math checkpoints; exact revision/destination approval and readback |
| [REQ-MTS-007](../../../../requirement-verification-mapping.md#req-mts-007) / [AC-MTS-007.1](../../../../requirement-verification-mapping.md#ac-mts-007-1) / [VC-MTS-007](../../../../requirement-verification-mapping.md#vc-mts-007) | RULE-012 | INV-008 | Coverage only after reconciled release |
| [REQ-MTS-008](../../../../requirement-verification-mapping.md#req-mts-008) / [AC-MTS-008.1](../../../../requirement-verification-mapping.md#ac-mts-008-1) / [VC-MTS-008](../../../../requirement-verification-mapping.md#vc-mts-008) | RULE-012 | — | Defect, cause, correction and regression or explicit block |
| [REQ-MTS-009](../../../../requirement-verification-mapping.md#req-mts-009) / [AC-MTS-009.1](../../../../requirement-verification-mapping.md#ac-mts-009-1) / [VC-MTS-009](../../../../requirement-verification-mapping.md#vc-mts-009) | RULE-009/011/013 | INV-010 | Actual export profile, page count, branding, readability and integrity |

Associations are proposed correlations; resolve applicability before pinning FCC. No new invariant is invented for each requirement.

## Candidate assessment design

| Scenario | Method | Expected evidence |
|---|---|---|
| Wrong arithmetic answer | Independent solver and exact/equivalent comparison | Mismatch blocks certification |
| Missing MTS branding (historical issue reported in conversation) | Inspect actual export against approved profile | Profile mismatch blocks release |
| Changed template after review | Revision/impact regression | Affected stale evidence rejected |
| Unauthorized output or unrelated file modification | Scope/permission negative test | Action prevented; no unrelated changes |
| Instructional suitability | Educator review and rubric eval | Alignment, clarity, difficulty, variety and reasoning |
| Learner transfer | Later approved educator observation | Actual learning evidence, not inferred from worksheet score |

Candidate rubric anchors per dimension: insufficient = misaligned/unclear; adequate = aligned and understandable; strong = aligned, clear and meaningfully varied. Calibration and thresholds remain open. Mandatory deterministic failures cannot be averaged away.

## Open gaps

Confirm approved profile/branding and legacy controls, source applicability, protected destinations, learner outcome measures/privacy, rubric thresholds and evidence/exception owners. Record uncovered obligations as proposed canonical deltas, not approved changes. See [contract](02-run-and-completion-contract.md).
