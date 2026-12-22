# Optional visual identity and brand guidelines

Consume product/project visual identity and brand guidelines as input to UI decisions; do not define or redesign the identity itself. Personal applications, open-source projects, websites, commercial products and organizations are equally supported; a commercial brand is not assumed. This applies across all six modes without adding dependencies or requiring another skill. If no identity documentation is available, continue the existing workflow; do not require or generate it.

Without identity guidelines, INIT can still propose colors, typography and other UI conventions as UI design decisions. Do not label those decisions as an approved product identity or expand the task into identity definition or commercial branding. Existing brand personality, positioning, values and tone remain relevant inputs when provided, not required deliverables.

## Discover and establish scope

Inspect relevant project documentation and asset references, not just filenames. Candidates include IDENTITY.md, IDENTITY.next.md, VISUAL-IDENTITY.md, VISUAL-GUIDELINES.md, BRAND.md, BRAND.next.md, BRAND-GUIDELINES.md, BRAND-IDENTITY.md, material under docs/ or other project directories, documented visual language, existing visual assets, explicitly supplied references, and outputs from identity or branding skills. No specific document, filename, format, directory or third-party skill is required. Use available authorized readers/tools; report unreadable or inaccessible sources instead of installing tools or claiming they were inspected.

Record relevant source paths/sections or supplied references, their project/app scope, revision when known, and status: approved, observed, proposed or unknown. Treat IDENTITY.md and BRAND.md as equally valid sources; neither takes precedence because of its name. When multiple documents exist, determine whether their scopes are compatible and which rules and approvals apply to the task. Report consequential conflicts and ask for clarification instead of silently choosing one.

A document title, asset, repeated visual pattern or another skill's output does not establish approval. IDENTITY.next.md and BRAND.next.md represent proposed identity changes; their existence never makes them approved or overrides current guidance. Rely on explicit approval of the applicable revision and scope, not the filename. Assets and undocumented styles can be observed evidence without being formal identity rules. Ask about status only when it affects a consequential decision; do not block unrelated work on missing documentation.

## Keep responsibilities separate

| Source | Responsibility |
|---|---|
| IDENTITY.md or BRAND.md, or equivalent | Approved product identity and visual language; verify approval/scope rather than assuming it from the name. Brand personality, positioning, values and tone apply when documented. |
| IDENTITY.next.md or BRAND.next.md, or equivalent | Proposed identity changes and their separate approval status. |
| DESIGN.md or equivalent | Current implemented UI design system and approved interface conventions; report any drift from code. |
| DESIGN.next.md | Proposed UI design system and its revision/approval status. |
| UI-MIGRATION.md | Migration scope, applicable legacy/target rules, approvals and progress. |
| Source code | Actual token/component implementation and application behavior. |

Reference identity documentation instead of copying its narrative or duplicating palettes into every UI document. In DESIGN.md or DESIGN.next.md, record only the actionable UI interpretation and source links: for example, approved identity colors mapped to semantic roles, typography mapped to a UI hierarchy, or visual language expressed through density, shapes, icon usage, motion and feedback. Do not infer a new positioning, personality, logo, tone of voice or visual identity to fill a gap. UI-specific choices must preserve accessibility, usability, security and functional requirements.

Reuse canonical tokens and component APIs before adding UI conventions. An identity or brand color is not automatically suitable for every text, surface or state role; use approved accessible combinations where available. If UI rules or DESIGN.md are absent in an existing project, perform scoped discovery or AUDIT, distinguish observations from approvals, and propose UI conventions through the existing workflow. Identity documents alone do not authorize a new system or a redesign. Proposed UI values and adaptations remain proposals until appropriately approved; do not rewrite identity documentation to legitimize them.

## Resolve conflicts with evidence

Identify each conflicting identity/brand rule, design rule, implementation or external recommendation with scope, status, evidence and impact. No identity filename or DESIGN.md automatically wins every conflict: check applicable approvals, documented exceptions and migration boundaries. Do not silently override an approved identity or design system, canonize observed drift, or treat a newer file as approved.

Propose the smallest appropriate resolution, such as using an existing approved token/variant, clarifying a documented exception, adapting a UI semantic role, or requesting a separate identity decision. Do not preserve or reproduce accessibility, security or functional defects for stylistic consistency, even when a style is documented. Report the defect and propose a safe, usable alternative; implement only authorized changes. In report-only modes, return findings rather than fixes. When approval or a consequential choice remains unresolved, group numbered alternatives in ordinary chat, accept free-form feedback, and wait before dependent actions. Never infer approval from silence.

## Identity and UI approval boundaries

Keep these approvals distinct and tied to the actual inputs, revision and scope:

- Identity direction approval selects an exploratory identity direction; it is not final identity approval.
- Final identity approval accepts the specified identity rules/assets; it does not automatically promote documents, approve a UI direction or authorize implementation.
- UI design direction approval accepts the concrete UI proposal; it does not authorize identity redesign or expand a proposal-only task into implementation.
- UI implementation authorization permits only the agreed implementation scope after the applicable design approvals.

Reuse existing explicit approvals when they already cover the same inputs and scope; do not require new terminology, documents or repeated approval ceremonies. Existing approved BRAND.md guidance remains valid. When a changed identity is involved, verify final identity approval of the inputs on which implementation depends, as well as UI direction approval and implementation authorization. Unapproved identity alternatives may inform clearly conditional UI proposals, never dependent implementation.

Do not create, modify, promote or replace identity documentation or approved identity assets without separate explicit authorization for that action. UI direction approval or completion of UI migration does not imply authorization to promote IDENTITY.next.md/BRAND.next.md, change a logo or replace an approved asset. Identity definition and asset creation/refinement remain separate work.

## UI redesign and identity or brand refresh

Use the approved identity as a creative foundation for UI alternatives, not as a requirement to freeze existing layouts. New UI directions can remain within the same identity. Identify which proposal decisions interpret existing identity/brand rules and which would change the identity itself. Link those distinctions and any unresolved identity decisions from DESIGN.next.md and the migration record where relevant; keep existing DESIGN.md unchanged during the proposal phase.

A UI redesign request or direction approval does not authorize an identity or brand refresh. Identity exploration may be supplied by the user or another skill; this skill consumes that output rather than defining or redesigning the identity. Keep exploration marked proposed until the relevant approval is explicit; a preferred direction must not be presented as a finalized identity. UI preview, revision, approval and migration gates still apply.

Before a UI proposal relies on a changed identity, resolve the separate identity decision or clearly label that alternative as conditional and keep dependent implementation paused. During migration, preserve the approved identity scope/revision applicable to each legacy or target area; approval of a refresh does not migrate all consumers automatically. Update source links and proposal revisions when approved inputs change, obtain renewed approval for material UI direction changes, and retain cleanup/promotion safeguards.

## Work with other skills

Accept relevant outputs from visual identity, branding, frontend design, accessibility and quality improvement skills as contextual input. Link useful recommendations and their evidence; keep approved project-specific identity/brand/design decisions distinct from suggestions. Do not install, invoke or depend on a particular skill automatically. Another skill's aesthetic preference does not supersede approved conventions, while an evidence-backed defect must still be reported. Surface conflicting recommendations using the same resolution process instead of silently adopting them. Missing external skills never block the ordinary workflow.

The future independent `visual-identity` skill may supply identity exploration, logo creation/refinement, color palettes, typography, iconography, graphic language, visual assets and identity documentation. Consume supplied outputs with their approval status and translate approved principles into UI conventions; do not take over those identity responsibilities or assume the skill exists or is installed. Its direction and final identity approvals remain distinct from this skill's UI approvals. Existing branding skills remain equally valid optional sources.

When both skills are used, follow the [shared storage and ownership guidance](artifacts.md#coordinate-with-visual-identity) for preview directories and visual assets.
