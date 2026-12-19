# REDESIGN

Use only for an intentional partial or complete redesign of an existing UI. Confirm the affected apps, screens and shared surfaces; clarify an ambiguous request before expanding its scope. Ordinary UI development remains ENFORCE. Use the existing [design template](design-template.md), [migration rules and template](migration-template.md) and relevant [optional tooling](optional-tooling.md).

## Phase 1 — Existing UI audit

Perform a scoped read-only audit using [AUDIT](audit.md). Inventory screens, components, layouts, navigation, interaction patterns, tokens and technical debt. Distinguish reusable structure and behavior from visual styling; classify components as candidates to reuse, adapt or replace with evidence.

Record the functional baseline: business logic, features, routes, APIs, permissions, forms, validation, navigation destinations and important state transitions. Identify relevant existing tests and unverified behavior. Separate visual concerns from business logic; redesigned navigation or interactions must preserve required destinations and workflows unless behavior changes are explicitly requested. Do not rewrite application code during this phase.

## Phase 2 — New design direction

Gather product requirements, audience/platform needs, user preferences, accessibility targets and optional visual references. Ask about consequential missing choices; offer explicit assumptions for low-risk details. Do not block source analysis on missing screenshots or design-tool access.

Propose colors, typography, spacing, shapes, layouts and interaction patterns suited to this project. Explain significant decisions and tradeoffs, including what stays familiar. Do not impose a predefined aesthetic, framework or component library. Visual references guide the proposal; they do not authorize copying behavior or adopting dependencies.

## Phase 3 — Design system proposal

Document the direction in the target project's DESIGN.next.md, adapting the design template. Keep the existing DESIGN.md unchanged. Mark the proposal revision, scope, decision status and unresolved choices. Define semantic tokens, shared components, states, accessibility and responsive conventions. Proposed values are permitted before implementation; do not present them as implemented tokens.

Include an inventory linking existing components to reuse, adaptation or replacement decisions, with rationale and intended canonical paths. Resolve shared components that serve both legacy and target areas. If design documentation is absent, record observed legacy sources in the proposal rather than inventing approved legacy conventions. If DESIGN.next.md already exists, preserve unrelated proposals and check its approval/scope before revising it.

## Phase 4 — Approval

Present the concrete direction, DESIGN.next.md revision, affected scope, significant behavior implications and open decisions. Require explicit user approval of that direction before any UI implementation. An initial redesign request, a proposal file, a merged change or approval of an earlier revision is not approval of a materially different proposal. Iterate on the proposal when requested; pause dependent implementation while approval is pending.

Record the approval reference and approved scope. Proceed only when UI implementation is also within the user's authorized task; a proposal-only request remains proposal-only. Design approval does not authorize unrelated architecture, business logic, route/API/permission changes, new dependencies or tooling. Material deviations from the approved direction require renewed approval for the affected scope.

## Phase 5 — Progressive migration

Before UI implementation, prepare UI-MIGRATION.md from the migration template. Record the approved proposal revision, functional baseline, scope map, manageable phases, verification criteria and recovery approach. Prioritize shared tokens, foundational components and layouts before screens, while isolating their effects from legacy consumers. Do not change global defaults across unmigrated areas merely to establish the new foundation.

Support temporary coexistence through scoped tokens, supported variants or the smallest needed boundary adapters. Record the applicable design system and canonical sources for each area and any mixed boundary. Keep shared business logic intact; avoid duplicating it along with presentation. Give temporary duplicates or adapters an explicit retirement condition so they do not become permanent compatibility layers. Implementing a replacement does not authorize removing obsolete components or styles; retain them pending explicit removal approval.

Implement only authorized phases. Update progress and evidence as work is completed; distinguish planned from migrated areas. Preserve business logic, features, routes, APIs, permissions and application behavior unless explicitly requested otherwise. Stop at an unresolved design boundary, regression or needed expansion of scope and resolve it before dependent work continues.

## Phase 6 — Validation and completion

Validate each migrated area against the approved target conventions and functional baseline, and check shared changes against remaining legacy consumers. Run relevant existing tests, lint, typecheck or build where feasible; report failures and checks that could not run. Use available visual tools optionally to compare equivalent screens, themes, viewports and states before and after changes. Identify functional regressions, accessibility issues and remaining inconsistencies; do not replace baselines simply to hide failures.

Report completed scope, retained legacy areas, unresolved debt, validation evidence and limitations. Obtain explicit approval before removing obsolete components or styles; prove they have no remaining consumers, including retained legacy areas. Defer cleanup when approval is absent and track it as remaining work.

Promote DESIGN.next.md to DESIGN.md only after the agreed migration scope is complete and the user explicitly approves completion and promotion. Pending required cleanup or regressions remain blockers unless the user explicitly accepts their deferral. For a partial redesign, the promoted document must preserve the rules and source links still applicable to retained legacy areas; completion of a subset is not whole-application completion. Preserve unrelated documentation, record the promotion and final scope map in UI-MIGRATION.md, and resolve or archive the superseded proposal so there is no competing active source. Subsequent ENFORCE and REVIEW use the promoted DESIGN.md and its explicit remaining scope distinctions.
