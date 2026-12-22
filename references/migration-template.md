# Active migration rules and UI-MIGRATION.md template

Read this when planning REDESIGN or when a task touches an active migration. A proposal alone does not activate a new design system. Inspect recorded approvals, the approved proposal revision, actual imports and implementation status; do not infer approval or completion from file presence or repeated usage.

## Choosing the applicable conventions

- Without an approved migration affecting the task, follow DESIGN.md (or the established equivalent) and canonical legacy sources. An unapproved DESIGN.next.md remains a proposal.
- During an approved migration, DESIGN.md governs legacy areas; the approved parts of DESIGN.next.md govern only the target areas and phases authorized in UI-MIGRATION.md. Planned areas remain legacy until their authorized migration work begins. Ordinary changes do not authorize advancing a planned phase.
- For an area in progress, state which components, states or surfaces have transitioned. A phase label alone is insufficient: use the scope map and actual code to establish the boundary. Record approved target intent separately from observed implementation drift.
- Prevent token/global-style leakage across boundaries. Resolve shared components by supported variants or scoped composition; trace both sets of consumers before changing a shared default. A component's filename alone does not establish which design system applies.
- If scope, approval, documentation or code conflict, report the discrepancy. Continue only unambiguous work; ask before making a consequential choice. Do not silently apply the target system everywhere or choose the most visually recent convention.
- After approved completion and promotion, DESIGN.md becomes the current source, including explicit rules for retained legacy areas in a partial redesign. Keep the migration record as history; an archived or superseded proposal no longer governs work.

AUDIT and REVIEW read migration records without changing them. ENFORCE updates progress only for its authorized migration work. SYNC updates only approved documentation facts; it must not treat a planned phase as completed or promote design documents early.

## Template

Use the [shared artifact policy](artifacts.md) to locate or create the project’s UI-MIGRATION.md during REDESIGN planning. Adapt this outline to the project and omit irrelevant fields. Record actual approvals, evidence, owners and dates.

```md
# UI migration

## Scope and approvals
- Partial or complete redesign; affected apps, packages, screens and shared surfaces.
- Explicitly retained legacy areas and excluded work.
- Current DESIGN.md (or equivalent) and DESIGN.next.md paths and proposal revision.
- Direction approval: user approval reference, revision and scope, or pending.
- Matching visual proposal paths (or supplied approved design), local-only or external availability where relevant, selected direction, and unresolved/deferred decisions. Preferences and feedback are not implementation authorization.
- Implementation authorization and any phase limits.
- When visual identity or brand inputs exist: source links, current/proposed status, applicable scope/revision for legacy and target areas, and any pending identity decision. Track identity direction approval and final identity approval separately from UI design direction approval and implementation authorization. Identity approval does not promote identity documents, authorize UI implementation or advance migration phases.
- Additional approvals required for dependencies, behavior changes, cleanup and promotion.

## Functional baseline
- Path to the separate baseline, if used.
- Business logic, features, routes, API contracts, permissions and workflows to preserve.
- Relevant existing tests, representative flows and evidence paths.
- Explicitly requested behavior changes, if any; unknowns and risks.

## Design-system scope map
| Area / components / states | Status | Applicable rules and canonical sources | Dependencies / boundary handling | Evidence / remaining work |
|---|---|---|---|---|

Use legacy, planned, in progress, migrated, or retained legacy as appropriate.
Map mixed areas at component/state level. Link approved target rules separately from
actual implementation paths and note conflicts. No approval or completion is implied
by an empty table or a planned entry.

## Migration phases
For each manageable phase:
- Scope, prerequisites and authorized target rules.
- Work: scoped shared tokens, foundational components, layouts, then screens as applicable.
- Components to reuse, adapt or replace, with source and target paths.
- Temporary coexistence strategy, consumers, and retirement conditions for duplicates/adapters.
- Existing validation commands and acceptance criteria, including legacy consumers.
- Recovery steps if verification fails; avoid destructive rollback over unrelated changes.
- Status, evidence, remaining work and decisions needed.

## Validation and progress
- Completed areas and evidence; next authorized phase and blockers.
- Functional, accessibility, responsive/theme and interaction-state results.
- Optional visual comparison coverage; unavailable tools and unverified states.
- Regressions, known debt, deferred work and approval of any deferrals.

## Cleanup and promotion
- Obsolete components/styles, remaining-consumer checks and explicit removal approval.
- Completion criteria for the agreed scope and any retained legacy conventions.
- Completion and DESIGN.next.md promotion approval reference, or pending.
- Final DESIGN.md path, preserved legacy rules, and proposal archive/superseded status.
- Final scope map and any accepted remaining work for subsequent ENFORCE/REVIEW.
```
