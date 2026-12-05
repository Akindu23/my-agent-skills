# ADR Index Format

Maintain `docs/adr/README.md` (or `src/<context>/docs/adr/README.md`) as the index of all ADRs in that directory.

## Initial scaffolding

On first ADR in a directory, with user approval, create:

```
docs/adr/
├── README.md      ← index (this format)
├── NNNN-slug.md   ← decision files
└── template.md    ← optional blank copy of default template for humans
```

Seed `README.md` with the table header below and a one-line intro.

## Index table

```markdown
# Architecture Decision Records

| ADR | Title | Date | Captured via |
|-----|-------|------|--------------|
| [0001](0001-use-nextjs.md) | Use Next.js as frontend framework | 2026-01-15 | architecture-decision-records |
| [0002](0002-postgres-over-mongo.md) | PostgreSQL over MongoDB | 2026-01-20 | grill-with-docs |
| [0012](0012-zustand.md) | Zustand for app state | 2026-12-05 | architecture-decision-records |

## Removed

| ADR | Title | Removed | Replaced by | Reason |
|-----|-------|---------|-------------|--------|
| 0003 | Use Redux for app state | 2026-12-05 | [0012](0012-zustand.md) | Moved to Zustand; Redux boilerplate outweighed devtools |
| 0007 | Prefer named exports | 2026-12-05 | - | Failed ADR bar (trivial, no real trade-off) |
```

The **Removed** table is the record of every deleted ADR, so the index stays complete even when `docs/adr/` is not tracked in git. Seed it (header only) with the main table. **Reason** is one line; the full reasoning lives in the replacing ADR's Considered Options. **Replaced by** is `-` when the ADR was deleted for failing the bar.

## After each approved ADR

1. Write `NNNN-slug.md` in the same directory
2. **Append one row** to `README.md` with matching **Date** and **Captured via**
3. Keep rows sorted by ADR number
4. When an approved change deletes an ADR, move its row from the main table to **Removed** in the same change: number (unlinked), title, removal date, the replacing ADR (or `-`), and a one-line reason. Keep **Removed** sorted by ADR number

## Reading ADRs

1. Open `docs/adr/README.md` (or context-scoped path)
2. Find relevant rows by title or number, in both tables
3. Read the linked file - prioritize the **Rationale** section (or Context/Decision in older ADRs)
4. A match in **Removed** means "we used to, and dropped it": give its reason, then read the replacing ADR when there is one

## Captured via values

Documented in [ADR-POLICY.md](ADR-POLICY.md): `architecture-decision-records`, `domain-modeling`, `grill-with-docs`, `improve-codebase-architecture`, `wayfinder`, `manual`.

Satellite skills set their own slug when they initiated the offer and the user approved writing through the canonical workflow.
