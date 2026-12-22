# AUDIT

Return findings in chat by default. When the user explicitly authorizes report or evidence files, apply the [artifact storage policy](artifacts.md) within that scope.

When identity inputs are available, apply [visual identity and brand guidelines](brand-guidelines.md). Compare scoped UI conventions with applicable approved identity/brand rules; report evidence-backed identity deviations separately from ordinary UI inconsistencies, proposed interpretations and unknowns. Keep findings in the report; do not edit identity documents/assets or infer a new identity. Proposed identity documents remain proposals unless the applicable approval is explicit.

If a redesign is in progress, apply the [migration scope rules](migration-template.md). Report migrated, in-progress, planned and retained legacy areas separately; compare each with its applicable approved conventions. Flag boundary leakage or undocumented drift without treating approved temporary coexistence as an inconsistency. Do not update migration records during AUDIT.

1. Inventory scoped apps, framework, styling approach, manifests, theme/token definitions, shared components, stories, tests and representative routes. Exclude generated, vendor and build output. Sample common screens plus edge states; state coverage.
2. Trace actual imports and token usage. Compare equivalent controls and layouts across screens. Inspect semantic colors, typography, spacing, shapes, icons, density, responsiveness, interaction states, accessibility and theming. Distinguish intentional variants from duplication. Identify unused or competing primitives only when supported by evidence.
3. Classify each convention as approved (documented), observed (repeated with evidence), proposed or unknown. Record contradictions with paths and line/symbol references. Do not canonize the most common pattern automatically.
4. Optionally inspect rendered screens using available local tools; record viewport, theme, state and limitations. Avoid production mutations, credentials and sensitive screenshots.
5. Return a report: scope/coverage, current system inventory, findings sorted by severity, evidence, impact, suggested canonical pattern and migration scope. Mark accessibility or interaction regressions separately from cosmetic drift. Identify unresolved decisions and confidence.
6. Produce a draft DESIGN.md using the template in the response; write it only if the user requested a documentation deliverable. During an active migration, keep legacy and target conventions distinct and do not replace or promote design documents. Never change application code, tokens, snapshots, AGENTS.md or CLAUDE.md in audit. Propose applicable AGENTS.md or CLAUDE.md integration separately in the response if absent.
