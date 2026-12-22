---
name: ui-consistency
description: Maintain project-specific UI consistency across developers and coding agents. Use for creating or modifying screens, components, layouts, styles, themes, interaction states, responsive behavior, accessibility, or reviewing frontend diffs; auditing existing design conventions; initializing a design system in a new project; synchronizing design documentation after approved changes; or an explicitly requested partial or complete redesign of an existing UI. Adapt to web, mobile and desktop frameworks without imposing a visual style or component library. Reuse existing primitives and tokens, identify evidence-backed inconsistencies, and validate changes using available project tooling. Consume visual identity and brand guidelines as UI input, not to define product identity. Do not use for identity/branding-only or unrelated backend-only work.
metadata:
  version: "1.2.2"
---
# UI consistency

Use this skill with Codex, Claude Code or OpenCode. See [installation and invocation](README.md) for each agent. These agents share the same workflows and constraints; `agents/openai.yaml` provides optional OpenAI-specific UI metadata, not a requirement for other agents.

## Defaults
- Audit defaults to a report in chat. Write artifacts only when explicitly authorized. Keep application code read-only during audit.
- Store authorized artifacts in the target project by default. Follow the [artifact storage, lifecycle and version-control policy](references/artifacts.md) when locating, writing, reviewing retention or relocating artifacts. Storage and Git preferences grant no write permissions.
- Visual inspection: optional; use existing browser, simulator, screenshots or stories when available and authorized. Never require new tools or claim visual verification without performing it.
- AGENTS.md and CLAUDE.md integration: propose a patch, never create or modify either instruction file without explicit approval for that integration. In AUDIT, keep integration proposals in the response only.
- No required dependencies, connectors, network access or framework. Keep project-specific decisions in the repository, not this skill.
- Discover relevant existing preview and MCP tools when useful; visual analysis remains optional. Never install dependencies, configure MCP servers or introduce tooling without explicit user approval.
- Visual identity and brand guidelines are optional input; defining or redesigning identity is separate work. Do not create, modify, promote or replace identity documentation or approved identity assets without separate explicit authorization.

## Start every task
1. Identify repository root, affected app/package and applicable instructions, including AGENTS.md, CLAUDE.md and nested instructions where present. Inspect existing working changes; preserve unrelated edits. In monorepos, distinguish shared system from app-specific overrides.
2. Locate DESIGN.md (or equivalent established design documentation), token/theme sources, shared components, representative screens and relevant tests. Check for DESIGN.next.md and UI-MIGRATION.md to identify proposals or active migrations, and relevant visual identity/brand documentation, assets or explicitly supplied references. Read only the relevant scope. Do not assume a particular directory structure or framework.
3. Resolve conflicts: follow explicit authorized task requirements and repository instructions; distinguish approved identity/brand/design rules, external recommendations and observed code. Determine scope, approval and applicability rather than assigning precedence by filename. Report conflicts rather than silently overriding approved decisions. Ask only when a consequential choice cannot be resolved from evidence.
4. Select mode from the table; combine modes when explicitly needed. Read the corresponding reference before proceeding.

| Mode | Trigger | Reference |
|---|---|---|
| AUDIT | Inspect existing UI, establish baseline | [audit](references/audit.md) |
| INIT | New UI or no established design | [init](references/init.md) |
| ENFORCE | Implement or modify UI | [enforce](references/enforce.md) |
| REVIEW | Review changes without editing | [review](references/review.md) |
| SYNC | Update docs for approved design evolution | [sync](references/sync.md) |
| REDESIGN | Explicitly requested partial or complete redesign of an existing UI | [redesign](references/redesign.md) |

When resuming redesign or migration work, check the project’s established documentation paths and recorded artifact locations, including ignored files accessible in the local workspace. Confirm the active proposal revision and approval scope before proceeding.

Do not select REDESIGN for ordinary frontend development or minor UI improvements. A redesign request permits investigation and a proposal, not UI implementation before design approval.

For documentation use [design template](references/design-template.md). For REDESIGN planning or work touching an active migration, read [migration rules and template](references/migration-template.md). Apply its scope map to choose legacy or approved target conventions; DESIGN.next.md alone never replaces DESIGN.md. For relevant preview/tool discovery read [optional tooling](references/optional-tooling.md); continue with source analysis when visual tools are unavailable. For optional team integration use [AGENTS.md and CLAUDE.md proposal](references/agents-proposal.md).

When identity documentation, assets or external skill recommendations are relevant, read [visual identity and brand guidelines](references/brand-guidelines.md) for discovery, UI translation, distinct identity/UI approvals and conflict resolution. If no guidelines exist, continue the existing workflow without requiring identity/branding work or another skill.

## Questions and feedback — all modes
- Prefer ordinary chat messages over agent-specific interactive question tools. Never require keyboard navigation, selection widgets or a particular agent interface to answer.
- Group related questions into a single message. When alternatives exist, present clearly numbered options with enough context to compare them; accept an option number or free-form feedback, including alternatives not listed. For multiple questions, label each decision so numbered replies are unambiguous.
- Ask only for consequential choices that remain unresolved after considering the task, existing approvals and project evidence. Clearly identify pending decisions and wait for user input before dependent actions; independent analysis may continue without deciding for the user.
- Never interpret unanswered questions, silence or elapsed time as approval. Keep the existing approval gates: preferences and refinement feedback are not implementation authorization. A numbered reply answers only the stated question; when requesting approval, state the concrete action, revision and scope so any approval is explicit and unambiguous.

## Invariants
- Reuse before create: search by semantic purpose, not just component name. Prefer existing variants, composition and supported extension points.
- Use canonical tokens and semantic roles; avoid arbitrary colors, spacing, fonts, radii, shadows and breakpoints. Legitimate data visualization or domain-specific values may differ; explain exceptions.
- Preserve established layout, density, interaction and accessibility patterns outside an approved REDESIGN scope. Do not preserve accessibility, security or functional defects for stylistic consistency; report them and address only within authorized scope.
- Do not silently redesign, add dependencies, change shared defaults, or expand the task into a migration. REDESIGN is an intentional exception only within its explicit approvals; preserve business logic, features, routes, APIs, permissions and application behavior unless explicitly requested otherwise.
- Keep tokens and component APIs in code as the source of implemented values; link to them rather than duplicating tables of values in documentation. A redesign proposal may define proposed values before code exists; mark them proposed and link canonical sources once implemented.
- Distinguish approved, observed, proposed and unknown conventions. Frequency alone does not establish approval.
- Consider responsive layouts, keyboard/focus, semantic labels, contrast, loading, empty, error, disabled and theme states where applicable.
- Never overwrite unrelated changes or edit generated/vendor files. Do not expose secrets or production data in screenshots or reports.

## Completion
Report scope, relevant conventions and evidence paths, changes or findings, checks actually run and results, unverified states, and any exceptions or approvals needed. Do not claim compliance beyond inspected scope. Use existing lint/typecheck/test commands where appropriate; avoid installing tooling without permission. Report-only modes must not change source or snapshots. A skill guides behavior; it is not a CI enforcement mechanism.
