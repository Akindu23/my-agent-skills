# ADR Policy

Canonical policy for when and how to record architecture decision records in a project.

## When to record

### Implicit offer (this skill suggests an ADR)

Offer to record only when **all three** are true:

1. **Hard to reverse** - changing course later has meaningful cost
2. **Surprising without context** - a future reader will wonder why it was done this way
3. **Real trade-off** - genuine alternatives existed and one was chosen for specific reasons

If any criterion is missing, do not offer an ADR.

### Manual invocation

When the user says **"ADR this"**, **"record this decision"**, or explicitly invokes `/architecture-decision-records`:

- If the decision seems too small (reversible, obvious, no real alternative), **challenge once** with a short reason.
- If they confirm, proceed with the canonical workflow.

### What not to record

- Trivial choices (formatting, naming without architectural impact)
- Obvious defaults with no rejected alternatives
- Decisions already fully captured elsewhere with no risk of re-litigation

## Where ADRs live

| Scope | Path |
|-------|------|
| System-wide | `docs/adr/` |
| Bounded context (when `GLOSSARY-MAP.md` (or legacy `CONTEXT-MAP.md`) exists) | `src/<context>/docs/adr/` |

Create directories **lazily** on first ADR, with user consent for scaffolding.

## Numbering

- Files: `NNNN-slug.md` (four-digit zero-padded, e.g. `0007-rest-over-graphql.md`)
- Take the highest number among the target directory's ADR files and both index tables (main and **Removed**), and increment by one. Never reuse a deleted ADR's number
- Number per directory (system ADRs and context ADRs have independent sequences)

## Approval before write

**Never** write an ADR file or update the index without **explicit user approval** of the draft.

If the user declines, discard the draft. Do not create `docs/adr/` or index rows without consent.

## Captured via (provenance)

Every new ADR and every index row must record how it was captured:

| Value | When |
|-------|------|
| `architecture-decision-records` | Default for this skill (implicit offer accepted or manual via this skill) |
| `domain-modeling` | User accepted an ADR offer during a domain-modeling session |
| `grill-with-docs` | User accepted an ADR offer during a grill-with-docs session |
| `improve-codebase-architecture` | User accepted an ADR offer after rejecting an ICA deepening candidate |
| `wayfinder` | User accepted an ADR offer on wayfinder ticket close (Work through the map) |
| `manual` | User supplied content or insisted on recording outside satellite skills |

In the ADR file, use YAML frontmatter when present:

```yaml
---
date: YYYY-MM-DD
captured-via: architecture-decision-records
---
```

If the project uses no frontmatter, add a single line under the title: `Captured via: architecture-decision-records`.

## When a decision changes

The code says _what_ the app does, and stays the source of truth for it. An ADR adds _why_. ADRs carry no status: every ADR on disk is in effect.

When the code moves on from an ADR, write a new ADR for the new decision, list the old approach in its **Considered Options** ("we did this, and dropped it, because..."), and delete the old ADR. Also delete any ADR you find that fails the three criteria above.

Every deletion moves the ADR's index row to the **Removed** table with a one-line reason ([ADR-INDEX.md](ADR-INDEX.md)). Do not rely on git history: `docs/adr/` may not be tracked, and the index is what readers check.

Deleting an ADR follows the same rule as writing one: only after explicit user approval.
