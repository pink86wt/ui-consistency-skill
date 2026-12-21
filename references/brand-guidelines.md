# Optional brand guidelines

Consume brand identity as input to UI decisions; do not define or refresh the brand itself. This applies across all six modes without adding dependencies or requiring another skill. If no brand guidelines are available, continue the existing workflow; do not require or generate them.

Without brand guidelines, INIT can still propose colors, typography and other UI conventions as UI design decisions. Do not label those decisions as an approved brand identity or expand the task into defining positioning, values or tone of voice.

## Discover and establish scope

Inspect relevant project documentation and asset references, not just filenames. Candidates include BRAND.md, BRAND-GUIDELINES.md, BRAND-IDENTITY.md, brand material under docs/ or other project directories, documented visual identity, existing assets, explicitly supplied guidelines/design references, and outputs from other branding skills. No specific filename, format, directory or third-party skill is required. Use available authorized readers/tools; report unreadable or inaccessible sources instead of installing tools or claiming they were inspected.

Record relevant source paths/sections or supplied references, their project/app scope, revision when known, and status: approved, observed, proposed or unknown. A document title, asset, repeated visual pattern or another skill's output does not establish approval. Assets and undocumented styles can be observed evidence without being formal brand rules. Ask about status only when it affects a consequential decision; do not block unrelated work on missing brand documentation.

## Keep responsibilities separate

| Source | Responsibility |
|---|---|
| BRAND.md or equivalent | Brand personality, positioning, values, tone of voice and visual identity. |
| DESIGN.md or equivalent | Current implemented UI design system and approved interface conventions; report any drift from code. |
| DESIGN.next.md | Proposed UI design system and its revision/approval status. |
| UI-MIGRATION.md | Migration scope, applicable legacy/target rules, approvals and progress. |
| Source code | Actual token/component implementation and application behavior. |

Reference brand documentation instead of copying its identity narrative or duplicating palettes into every UI document. In DESIGN.md or DESIGN.next.md, record only the actionable UI interpretation and source links: for example, approved brand colors mapped to semantic roles, brand typography mapped to a UI hierarchy, or personality expressed through density, shapes, motion and feedback. Do not infer a new positioning, personality, logo, tone of voice or visual identity to fill a gap. UI-specific choices must preserve accessibility, usability, security and functional requirements.

Reuse canonical tokens and component APIs before adding UI conventions. A brand color is not automatically suitable for every text, surface or state role; use approved accessible combinations where available. If UI rules or DESIGN.md are absent in an existing project, perform scoped discovery or AUDIT, distinguish observations from approvals, and propose UI conventions through the existing workflow. Brand documents alone do not authorize a new system or a redesign. Proposed UI values and adaptations remain proposals until appropriately approved; do not rewrite brand documentation to legitimize them.

## Resolve conflicts with evidence

Identify each conflicting brand rule, design rule, implementation or external recommendation with scope, status, evidence and impact. Neither brand documentation nor DESIGN.md automatically wins every conflict: check applicable approvals, documented exceptions and migration boundaries. Do not silently override an approved brand or design system, canonize observed drift, or treat a newer file as approved.

Propose the smallest appropriate resolution, such as using an existing approved token/variant, clarifying a documented exception, adapting a UI semantic role, or requesting a separate brand decision. Do not preserve or reproduce accessibility, security or functional defects for stylistic consistency, even when a style is documented. Report the defect and propose a safe, usable alternative; implement only authorized changes. In report-only modes, return findings rather than fixes. When approval or a consequential choice remains unresolved, group numbered alternatives in ordinary chat, accept free-form feedback, and wait before dependent actions. Never infer approval from silence.

## Redesign and brand refresh

Use the approved brand as a creative foundation for UI alternatives, not as a requirement to freeze existing layouts. New UI directions can remain within the same identity. Identify which proposal decisions interpret existing brand rules and which would change the brand itself. Link those distinctions and any unresolved brand decisions from DESIGN.next.md and the migration record where relevant; keep existing DESIGN.md unchanged during the proposal phase.

A UI redesign request or direction approval does not authorize a brand refresh. Treat proposed brand changes as a separate decision requiring explicit user approval, with the affected identity, revision and scope identified. Brand exploration may be supplied by the user or another skill; this skill consumes that output rather than performing branding work or automatically creating, modifying or replacing brand documentation. Keep exploration marked proposed until approved. Brand approval alone is not UI direction approval or implementation authorization; UI preview, revision, approval and migration gates still apply.

Before a UI proposal relies on a changed identity, resolve the separate brand decision or clearly label that alternative as conditional and keep dependent implementation paused. During migration, preserve the approved brand scope/revision applicable to each legacy or target area; approval of a refresh does not migrate all consumers automatically. Update source links and proposal revisions when approved inputs change, obtain renewed approval for material UI direction changes, and retain cleanup/promotion safeguards.

## Work with other skills

Accept relevant outputs from branding, frontend design, accessibility and quality improvement skills as contextual input. Link useful recommendations and their evidence; keep approved project-specific brand/design decisions distinct from suggestions. Do not install, invoke or depend on a particular skill automatically. Another skill's aesthetic preference does not supersede approved conventions, while an evidence-backed defect must still be reported. Surface conflicting recommendations using the same resolution process instead of silently adopting them. Missing external skills never block the ordinary workflow.
