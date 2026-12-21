# ENFORCE
Respect applicable approved [brand guidelines](brand-guidelines.md) alongside the design system and reuse existing tokens/components. Report conflicts before dependent changes; do not silently introduce a new visual identity or use brand alignment as permission to expand scope.

For work touching an active migration, apply the [migration scope rules](migration-template.md) before editing. Follow legacy rules for legacy or merely planned areas, and approved target rules only within authorized migration work or already migrated areas. Do not advance migration phases under an ordinary UI request. For mixed areas, resolve component/state boundaries and shared consumers before changing tokens or defaults. Update UI-MIGRATION.md progress only for authorized migration work actually completed, including validation and remaining work.

Before editing, identify analogous screens, existing components and variants, canonical token files, responsive behavior and relevant states. If documentation is missing, perform a scoped read-only discovery and suggest a full audit later; do not block a straightforward change or invent a new system.

Plan the smallest change: reuse a primitive, compose existing primitives, extend a variant only if necessary, create a new component only if no suitable alternative exists. Keep local domain logic local. Assess shared-component changes for impact on other consumers; ask before changing global visual defaults or introducing dependencies.

Implement within requested scope. Use semantic tokens and existing APIs; preserve accessibility and behavior. Avoid inline arbitrary styles when equivalent tokens exist. Handle applicable loading, empty, error, focus, disabled, responsive and theme states. Do not introduce unsupported themes or breakpoints just to satisfy a checklist.

Inspect the resulting diff for new hardcoded values, duplicated primitives, global overrides and unrelated changes. Run relevant existing tests, lint, typecheck or build where feasible. Optionally compare rendered output with analogous screens using existing tools. Never update visual baselines merely to hide regressions. Report reused components, deviations and validation limits. Suggest SYNC only for intentional approved changes to system conventions.
