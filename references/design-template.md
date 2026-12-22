# DESIGN.md template
Adapt headings to the actual project; omit irrelevant sections. Prefer repository-relative paths and symbols. For each rule mark status: approved, observed, proposed, unknown. Never fill gaps with invented values.

For DESIGN.next.md in REDESIGN, explicitly propose new values and decisions with rationale rather than presenting them as observed or approved. Include proposal revision, affected scope, approval status and links to the UI-MIGRATION.md scope map when available. Keep existing DESIGN.md unchanged during the proposal; replacing it requires approved completion and promotion.

For visual proposals, also record the current revision, selected or pending direction, matching preview paths and opening instructions, significant changes since the previous revision, and unresolved/deferred decisions. Keep previews and documentation synchronized. Tie approval to the exact direction, revision and scope; record preferences/refinement feedback separately from direction approval and implementation authorization. Reuse a supplied approved design when it already covers the scope.

# Design system
## Scope and principles
Apps/packages, intended users/platforms, visual principles, ownership, approval process.
## Sources of truth
Theme/token files, shared component entrypoints, documentation/stories, tests; precedence and app overrides.
When visual identity or brand inputs exist, link their applicable scope, revision and approval status, including whether inputs are current or proposed. Record only actionable UI interpretations and approved exceptions, not duplicated identity content. Distinguish identity direction approval, final identity approval, UI design direction approval and implementation authorization.
## Foundations
Semantic color roles and themes; typography hierarchy; spacing and density; borders, radius, elevation; icons and motion. Link canonical definitions and describe usage, not duplicate values.
## Layout and responsiveness
Containers, grids, breakpoints, navigation, platform adaptations.
## Component catalog
For each relevant primitive: purpose, import path/symbol, supported variants, example consumer, when not to use it. Include buttons, inputs, tables, dialogs, cards and navigation only where applicable.
## Interaction and feedback
Focus, hover, pressed, disabled, loading, empty, error, success, validation and confirmation patterns.
## Accessibility
Applicable standards/targets, keyboard and assistive technology behavior, labels, contrast, reduced motion and touch targets. Distinguish verified from intended.
## Exceptions and anti-patterns
Approved exceptions with scope/rationale; prohibited duplication or arbitrary styles; known legacy debt (not a convention).
## Validation and evolution
Existing check commands, optional visual review, how to propose and approve new tokens/variants, documentation update process.
## Open decisions
Unresolved conflicts, missing evidence, coverage limitations.
