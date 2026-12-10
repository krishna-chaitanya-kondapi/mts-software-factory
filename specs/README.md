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

## Organization and naming

- Canonical specification entry points live under `specs/level-N-descriptive-name/`; use `README.md` for the reading index and `NN-descriptive-name.md` for primary reading documents in dependency order.
- Keep one authoritative definition in one canonical home. The holistic overview serves as the conceptual review lens; deeper levels add distinct detail rather than duplicate facts.
- Group and sequence entities by functional area where appropriate. Use short linked functional names in wide tables and preserve full IDs and names in canonical definitions.
- Store static visual companions in `diagrams/<numbered-document-stem>/`. Preserve approved filenames, bytes, IDs and provenance. Retain complementary views only where they add unique review value.
- Deeper slices use descriptive kebab-case names. Create contracts or references folders only when needed; link actual executable artifacts and evidence instead of copying.
- Preserve stable IDs, anchors and historical repository-root-relative source metadata. Verify references after moves; use temporary link-only compatibility pointers where inbound references have not yet been migrated.

See [governing strategy](../strategy/ai-sdlc/ai-sdlc-software-factory-strategy.md), [Reviewability Engineering](../strategy/reviewability-engineering/REVIEWABILITY-STANDARD.md), and [legacy workspace during migration](mvp/README.md). No implementation or release authorization is implied.
