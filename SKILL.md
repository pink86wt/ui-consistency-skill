---
name: ui-consistency
description: Maintain project-specific UI consistency across developers and coding agents. Use for creating or modifying screens, components, layouts, styles, themes, interaction states, responsive behavior, accessibility, or reviewing frontend diffs; auditing existing design conventions; initializing a design system in a new project; or synchronizing design documentation after approved changes. Adapt to web, mobile and desktop frameworks without imposing a visual style or component library. Reuse existing primitives and tokens, identify evidence-backed inconsistencies, and validate changes using available project tooling. Do not use for unrelated backend-only work.
metadata:
  version: "1.0.0"
---
# UI consistency

Use this skill with Codex, Claude Code or OpenCode. See [installation and invocation](README.md) for each agent. These agents share the same workflows and constraints; `agents/openai.yaml` provides optional OpenAI-specific UI metadata, not a requirement for other agents.

## Defaults
- Audit: report only; never refactor application code during audit.
- Visual inspection: optional; use existing browser, simulator, screenshots or stories when available and authorized. Never require new tools or claim visual verification without performing it.
- AGENTS.md and CLAUDE.md integration: propose a patch, never create or modify either instruction file without explicit approval for that integration. In AUDIT, keep integration proposals in the response only.
- No required dependencies, connectors, network access or framework. Keep project-specific decisions in the repository, not this skill.
- Playwright, Storybook and MCP tools are optional; use them only when available, relevant and authorized.

## Start every task
1. Identify repository root, affected app/package and applicable instructions, including AGENTS.md, CLAUDE.md and nested instructions where present. Inspect existing working changes; preserve unrelated edits. In monorepos, distinguish shared system from app-specific overrides.
2. Locate DESIGN.md (or equivalent established design documentation), token/theme sources, shared components, representative screens and relevant tests. Read only the relevant scope. Do not assume a particular directory structure or framework.
3. Resolve conflicts: follow explicit authorized task requirements and repository instructions; use approved design documentation for intended conventions and code for actual implementation. Report drift rather than silently treating either as correct. Ask only when a consequential choice cannot be resolved from evidence.
4. Select mode from the table; combine modes when explicitly needed. Read the corresponding reference before proceeding.

| Mode | Trigger | Reference |
|---|---|---|
| AUDIT | Inspect existing UI, establish baseline | [audit](references/audit.md) |
| INIT | New UI or no established design | [init](references/init.md) |
| ENFORCE | Implement or modify UI | [enforce](references/enforce.md) |
| REVIEW | Review changes without editing | [review](references/review.md) |
| SYNC | Update docs for approved design evolution | [sync](references/sync.md) |

For documentation use [design template](references/design-template.md). For optional team integration use [AGENTS.md and CLAUDE.md proposal](references/agents-proposal.md).

## Invariants
- Reuse before create: search by semantic purpose, not just component name. Prefer existing variants, composition and supported extension points.
- Use canonical tokens and semantic roles; avoid arbitrary colors, spacing, fonts, radii, shadows and breakpoints. Legitimate data visualization or domain-specific values may differ; explain exceptions.
- Preserve established layout, density, interaction and accessibility patterns. Do not copy a known defect just for consistency.
- Do not silently redesign, add dependencies, change shared defaults, or expand the task into a migration. Obtain approval for material system changes.
- Keep tokens and component APIs in code as the source of implemented values; link to them rather than duplicating tables of values in documentation.
- Distinguish approved, observed, proposed and unknown conventions. Frequency alone does not establish approval.
- Consider responsive layouts, keyboard/focus, semantic labels, contrast, loading, empty, error, disabled and theme states where applicable.
- Never overwrite unrelated changes or edit generated/vendor files. Do not expose secrets or production data in screenshots or reports.

## Completion
Report scope, relevant conventions and evidence paths, changes or findings, checks actually run and results, unverified states, and any exceptions or approvals needed. Do not claim compliance beyond inspected scope. Use existing lint/typecheck/test commands where appropriate; avoid installing tooling without permission. Report-only modes must not change source or snapshots. A skill guides behavior; it is not a CI enforcement mechanism.
