# ui-consistency

Version 1.2.2. A reusable, framework-agnostic skill for Codex, Claude Code and OpenCode that maintains a project's own design conventions, consumes optional visual identity and brand guidelines, and supports explicitly requested UI redesigns. No mandatory dependencies or framework-specific setup.

## Modes

| Mode | Purpose |
|---|---|
| AUDIT | Report existing inconsistencies in chat by default. File output requires explicit authorization. |
| INIT | Establish a design system for a new UI. |
| ENFORCE | Preserve conventions while implementing UI changes. |
| REVIEW | Report inconsistencies in a diff without editing files. |
| SYNC | Update design documentation for approved changes. |
| REDESIGN | Propose and progressively implement an explicitly requested partial or complete UI redesign, subject to approval. |

Reuse existing components and tokens. Keep project-specific rules in the project's DESIGN.md or established equivalent. Material design changes require approval. Visual inspection is optional; Playwright, Storybook and MCP tools can be used when already available, relevant and authorized.

## Install

This directory is the root of the independent [ui-consistency-skill repository](https://github.com/pink86wt/ui-consistency-skill). The skill and local directory remain named `ui-consistency`. A parent SKILLS directory is only a local container for separate repositories.

### Install with the skills CLI

Once the repository is published, install it with:

```sh
npx skills add https://github.com/pink86wt/ui-consistency-skill --skill ui-consistency
```

Run this from the target project. To choose the agent directly without an interactive installer prompt, use `--agent`; for Claude Code:

```sh
npx skills add https://github.com/pink86wt/ui-consistency-skill --skill ui-consistency --agent claude-code
```

Use `--agent codex` or `--agent opencode` for the other supported agents, and add `--global` for a personal installation. See the [skills CLI documentation](https://github.com/vercel-labs/skills) for installation options. The CLI discovers the SKILL.md at this repository's root; no package manifest is needed for this skill.

This optional installer uses Node.js and npx. Manual installation below remains available without them; the skill itself has no mandatory dependencies.

### Manual installation

Copy the skill into one location for your agent:

| Agent | Project installation | Personal installation |
|---|---|---|
| Codex | `.agents/skills/ui-consistency/` | `~/.agents/skills/ui-consistency/` |
| Claude Code | `.claude/skills/ui-consistency/` | `~/.claude/skills/ui-consistency/` |
| OpenCode | `.opencode/skills/ui-consistency/` | `~/.config/opencode/skills/ui-consistency/` |

Each destination must contain SKILL.md directly, with `references/`, `agents/` and `assets/` beside it. Keep README.md as the linked installation guide. Avoid an extra nested `ui-consistency` folder and duplicate installations of the same skill for an agent. The `agents/openai.yaml` file and icon are optional OpenAI UI metadata; Claude Code and OpenCode use the shared SKILL.md and references.

For example, from a target project's root, install for Claude Code with the following POSIX shell commands. Replace `/absolute/path/to/ui-consistency` with this repository's actual path. Use a destination that does not already exist; review an existing installation before replacing it.

```sh
mkdir -p .claude/skills/ui-consistency
cp /absolute/path/to/ui-consistency/SKILL.md /absolute/path/to/ui-consistency/README.md .claude/skills/ui-consistency/
cp -R /absolute/path/to/ui-consistency/references /absolute/path/to/ui-consistency/agents /absolute/path/to/ui-consistency/assets .claude/skills/ui-consistency/
```

For a personal Claude Code installation, use `~/.claude/skills/ui-consistency` as the destination instead. For Codex or OpenCode, substitute the corresponding destination from the table. No package installation, MCP server or additional agent configuration is required by this skill.

Installation locations follow the official [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills), [Claude Code skill documentation](https://code.claude.com/docs/en/skills) and [OpenCode skill documentation](https://opencode.ai/docs/skills/).

## Invoke

Open the agent in the target project after installation. Specify the mode and scope in the prompt:

**Codex**

```text
$ui-consistency AUDIT the settings UI. Report findings only.
```

**Claude Code**

```text
/ui-consistency AUDIT the settings UI. Report findings only.
```

**OpenCode**

```text
Use the ui-consistency skill in AUDIT mode for the settings UI. Report findings only.
```

OpenCode loads skills through its skill tool. The example asks it to load `ui-consistency`; it does not require a custom slash command. Invocation follows the official skill documentation linked above. Agents may also select the skill automatically when their discovery settings allow it. If discovery fails, check the exact destination and SKILL.md filename, agent permissions and duplicate installations; restart the agent if needed.

Use INIT for a new UI, ENFORCE with an implementation request, REVIEW with the intended diff/base, or SYNC with the approved design changes. The workflow and approval rules are identical across agents.

## Optional visual identity and brand guidelines

The skill discovers relevant identity documents, visual assets and explicitly supplied references without requiring a filename, format or directory. Examples include IDENTITY.md, IDENTITY.next.md, VISUAL-IDENTITY.md, VISUAL-GUIDELINES.md, BRAND.md, BRAND.next.md, BRAND-GUIDELINES.md, BRAND-IDENTITY.md, material under docs/, and outputs supplied by other skills. If no guidelines exist, all existing workflows continue normally, including INIT for a new UI. Personal applications, open-source projects, websites, commercial products and organizations are equally supported; commercial branding is not required. Repeated styles and undocumented assets are observed evidence, not automatically approved identity rules.

Identity definition stays separate from UI design: IDENTITY.md or BRAND.md can describe approved product identity and visual language; IDENTITY.next.md or BRAND.next.md describe proposed identity changes; DESIGN.md owns the implemented UI system; DESIGN.next.md owns the UI proposal; UI-MIGRATION.md tracks UI scope, approvals and progress; source code remains the actual implementation. Document names do not establish approval or precedence. When multiple identity documents exist, the skill checks scope, status and applicability, reporting consequential conflicts instead of silently choosing one. A proposal's existence never makes it approved.

The skill references identity sources and translates approved principles into semantic tokens, typography hierarchy, components and interaction conventions. It does not take responsibility for defining or redesigning identity. Existing brand personality, positioning, values and tone remain relevant when documented, without being required. See [visual identity and brand guidelines guidance](references/brand-guidelines.md); the existing reference filename is retained for compatibility.

| Mode | Identity/brand integration when guidelines are available |
|---|---|
| AUDIT | Report evidence-backed identity deviations separately from ordinary UI inconsistencies, without changing code or identity documents/assets. |
| INIT | Translate approved identity inputs into usable, accessible UI conventions; link the source. |
| ENFORCE | Respect the applicable identity and design system while reusing tokens/components. |
| REVIEW | Identify conflicting changes with evidence and concrete recommendations, distinguishing approved interpretations from accidental drift. |
| SYNC | Check identity/design/code alignment and update authorized UI documentation; report identity discrepancies. |
| REDESIGN | Explore new UI directions within the identity; keep identity refresh decisions separate from UI approval. |

Conflicting identity/brand rules, design documentation, code or external skill recommendations are reported with their scope and approval status. IDENTITY.md and BRAND.md are equally valid sources; neither they nor design documents silently override another approved source. The skill proposes resolutions, waits for consequential decisions through ordinary chat and preserves all existing approval gates. Accessibility, security and functional defects must not be copied for stylistic consistency; report them and address only authorized scope.

Visual identity, branding, frontend design, accessibility and quality improvement skills can supply contextual input without becoming dependencies. This includes outputs supplied by the future independent `visual-identity` skill: identity exploration, logos, palettes, typography, iconography, graphic language, visual assets and identity documentation. UI Consistency consumes those outputs and their approval status; it does not create that skill, require it to be installed or assume its recommendations override approved decisions. Existing branding skills remain supported without additional installation.

Identity direction approval, final identity approval, UI design direction approval and UI implementation authorization remain distinct. Selecting an identity direction does not finalize identity or approve UI changes. Before implementing UI that depends on a changed identity, the relevant identity inputs must have final approval, the UI direction must be approved and implementation must be authorized. Existing explicit approvals remain valid for the same inputs and scope; no new documentation or terminology is required. Identity documents and approved identity assets require separate explicit authorization to create, modify, promote or replace, even after final identity approval or UI migration completion. Existing previews, revision tracking, migration boundaries and cleanup/promotion gates remain in effect.

New UI with approved brand documentation, using Codex:

```text
$ui-consistency INIT the new UI using our approved docs/BRAND.md. Translate the relevant colors, typography and visual language into proposed UI conventions in DESIGN.md. Preserve accessibility and leave brand documentation unchanged.
```

Existing UI with brand and design rules, using Claude Code:

```text
/ui-consistency AUDIT the settings UI against the approved BRAND-GUIDELINES.md and DESIGN.md. Separate brand deviations from UI inconsistencies, report conflicting sources and make no code or brand-document changes.
```

Personal project with visual identity guidance:

```text
$ui-consistency INIT the interface for my personal app using the approved docs/IDENTITY.md. Translate its visual language into UI conventions without defining commercial positioning or changing identity documents/assets.
```

External identity exploration during redesign, using OpenCode:

```text
Use ui-consistency in REDESIGN mode for the dashboard. Treat IDENTITY.next.md and the supplied visual-identity exploration as proposals, not approvals. Keep the approved identity as the baseline, label refresh-dependent alternatives as conditional, and track identity direction, final identity, UI direction and implementation approvals separately. Do not edit or promote identity documents/assets.
```

## Questions and feedback

All six modes prefer ordinary chat messages over agent-specific interactive question tools. Related questions are grouped into a single message, with clearly numbered options when alternatives are available. You can answer with an option number or free-form feedback, including an alternative not listed. When several decisions are grouped, each is labeled so your answers can identify the relevant question. No keyboard navigation or interactive selection widget is required; the workflow is the same in Codex, Claude Code and OpenCode.

The agent identifies consequential unresolved decisions and waits for your response before taking dependent actions; independent analysis may continue. Unanswered questions, silence and elapsed time never count as approval. A numbered answer applies only to the stated question: choosing a visual preference does not authorize implementation. Approval requests identify the concrete action, revision and scope, and all existing approval gates remain in effect.

## Redesign and migration

REDESIGN is an intentional exception to preserving the current visual identity. It is selected only for an explicit redesign request, never automatically for ordinary frontend development or minor UI improvements. The five existing modes remain available with their existing defaults.

The [REDESIGN workflow](references/redesign.md) has six phases:

1. Audit the existing UI, reusable components/tokens and technical debt. Record required features, business logic and workflows separately from visual concerns.
2. Gather requirements, preferences and optional references, then propose a project-specific design direction with rationale and useful visual previews.
3. Document proposed tokens, components and reuse/adaptation/replacement decisions in DESIGN.next.md, keeping it synchronized with the current proposal revision. Keep DESIGN.md unchanged during the proposal.
4. Refine the visual proposal iteratively and obtain explicit user approval of the selected direction and revision before implementing application UI changes.
5. Prepare UI-MIGRATION.md and migrate in manageable phases, prioritizing scoped shared tokens, foundational components and layouts before screens. Track boundaries, validation, temporary coexistence and remaining work.
6. Validate against the approved design system and functional baseline. Obtain approval for obsolete component/style removal and, after agreed completion, promotion of DESIGN.next.md to DESIGN.md.

Use the [migration rules and template](references/migration-template.md) for UI-MIGRATION.md. Partial redesigns explicitly retain unaffected legacy areas; their conventions must survive promotion. Once promoted, DESIGN.md guides subsequent ENFORCE and REVIEW work.

### Artifact storage and version control

Authorized reports, documentation, previews and other artifacts are stored in the target project by default, using its existing documentation and directory conventions. Exploratory work stays separate from production code. External storage is reserved for explicit requests, actual write restrictions or authorized external design workflows. The agent reports the reason, exact location and any feasible relocation into the project.

Git tracking is a separate choice. Permanent design documentation is generally a good candidate for tracking. Active migration documents stay available throughout the work, whether tracked or local-only. Exploratory previews default to local-only while supporting versioned previews when the project prefers them. Ignored documentation remains usable locally and needs a separate way to reach collaborators or other machines. The skill can propose ignore rules and flag tracked matches. Editing ignore files requires explicit approval, and Git mutations remain the user’s responsibility.

The [artifact policy](references/artifacts.md) includes an adaptable directory example, retention and relocation steps, and guidance for sharing preview locations with `visual-identity` while preserving document and asset ownership.

### Visual proposals before implementation

When useful for choosing a direction, proposals can include a board comparing distinct alternatives, color palettes and semantic roles, typography/hierarchy examples, representative components and interaction states, and mockups of representative screens with desktop/mobile previews where relevant. The content follows the project's needs without imposing an aesthetic or component library. If an approved design already covers the scope, the skill reuses it instead of generating unnecessary previews.

For web projects, the preferred format is a self-contained HTML file with embedded styles and any illustrative interactions, without external assets, additional dependencies or a development server. Native proposals adapt to available tools and platform formats. Artifacts stay outside production code/builds, are labeled with their proposal revision and unimplemented/unvalidated status, and never connect to real application APIs or production data. Browser automation and MCP integrations remain optional; an unrendered preview is identified as such.

The agent provides an exact file path or download link and opening instructions. To view an HTML proposal outside the agent interface, save/download the file if needed, then double-click it or use your browser's Open File command (Ctrl+O on Windows/Linux, Cmd+O on macOS). Image/PDF or native previews include suitable viewer/platform instructions and any fidelity limitations. See [proposal artifact guidance](references/optional-tooling.md#proposal-artifacts).

Each refinement updates DESIGN.next.md and the matching previews together, recording the revision, selected or pending alternative, changes and unresolved decisions. Ordinary chat is the preferred way to give feedback or approval, using numbered options or free-form responses. Preferences and refinement feedback do not authorize implementation, and silence is not approval. Approval applies to the explicit direction, revision and scope; newer drafts do not silently replace an approved baseline.

### Usage examples

Partial redesign with Codex:

```text
$ui-consistency REDESIGN only the account settings screens. Keep the rest of the UI legacy. Preserve all features, routes, APIs and permissions. Propose DESIGN.next.md and a standalone HTML preview of useful alternatives for approval before implementation.
```

Complete redesign with Claude Code:

```text
/ui-consistency REDESIGN the application's full UI. Gather my preferences, audit the current workflows and propose a new design system with representative desktop/mobile mockups. Preserve business logic and behavior. Wait for design approval before application UI implementation, then migrate progressively with UI-MIGRATION.md.
```

Continuing an approved migration with OpenCode:

```text
Use the ui-consistency skill in ENFORCE mode to implement the already approved settings phase in UI-MIGRATION.md. Follow DESIGN.next.md for that scope and preserve DESIGN.md conventions in legacy areas. Report validation and remaining work.
```

### Other modes during migration

| Mode | Active migration behavior |
|---|---|
| AUDIT | Report which areas are legacy, planned, in progress or migrated, using the applicable conventions; do not edit migration records. |
| ENFORCE | Respect the scope map and phase authorization; an ordinary change does not authorize migrating a legacy area. |
| REVIEW | Distinguish approved target changes and temporary coexistence from accidental drift or regressions. |
| SYNC | Update approved facts in the appropriate documents without prematurely replacing DESIGN.md or claiming migration completion. |

DESIGN.next.md alone never activates a new system. Ambiguous or conflicting boundaries require resolution before dependent changes; shared tokens and styles must not leak target defaults into legacy areas.

### Approvals and limitations

A redesign request authorizes discovery and a proposal, not UI implementation before design approval. Implementation must also be within the user's authorized task; approving a proposal does not expand a proposal-only request. Material changes to the approved direction require renewed approval. Design approval does not authorize unrelated architecture changes, new dependencies or tooling, or changes to business logic, features, routes, APIs, permissions and existing application behavior unless explicitly requested otherwise.

Obsolete components or styles require explicit removal approval. Document promotion requires explicit completion and promotion approval after the agreed migration scope is complete. Any accepted deferrals and retained legacy areas must remain visible. Neither AGENTS.md nor CLAUDE.md integration becomes automatic during redesign.

## Optional tooling discovery

The skill inspects existing project scripts/configuration, stories, preview instructions and available agent capabilities for useful tools. It can use Playwright, Storybook, browser automation, Chrome DevTools MCP, Figma MCP, other relevant connected MCP integrations, and native application previews or simulators. Available tools can help inspect screens/components, capture screenshots, validate responsive states and compare visual results.

All tooling is optional and subject to existing permissions. The skill does not install dependencies, configure MCP servers or introduce new tooling without explicit user approval. When visual tools are unavailable, it continues with source-code analysis and existing runnable checks, and reports what remains visually unverified. Screenshots do not prove functional or accessibility correctness. See [optional tooling guidance](references/optional-tooling.md).

## AGENTS.md and CLAUDE.md integration

Integration is optional and propose-only. The skill can suggest a minimal patch to the applicable AGENTS.md or CLAUDE.md using the [shared proposal](references/agents-proposal.md). It must not create or modify either file without explicit approval for that integration. AUDIT returns integration suggestions in its response only.

Inspect existing instruction files and their scope first, keeping guidance consistent if the project maintains both. See the [Claude Code memory documentation](https://code.claude.com/docs/en/memory) for CLAUDE.md behavior. Do not add a generic instruction file to this skill repository as a substitute for project-specific integration.

## Release history and license

See [CHANGELOG.md](CHANGELOG.md) for release history. Distributed under the [MIT License](LICENSE), copyright (c) 2026 Mirella Cetronio.
