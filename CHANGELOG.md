# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.2] - 2026-12-22

### Added

- Shared guidance for project-local artifact storage, artifact classes, external storage exceptions and adaptable directory layouts.
- Independent Git tracking choices, approval requirements for ignore-file edits and checks for tracked files that match proposed rules.
- Guidance for discovering active artifacts in later sessions, keeping proposal revisions aligned, verifying preview relocation and coordinating storage with `visual-identity`.

### Changed

- Wired the shared artifact policy into audit output, redesign, migration records and optional preview tooling. Existing mode permissions and implementation, cleanup and promotion approvals still apply.

## [1.2.1] - 2026-12-22

### Added

- Explicit discovery of IDENTITY.md, IDENTITY.next.md, VISUAL-IDENTITY.md, VISUAL-GUIDELINES.md and BRAND.next.md alongside existing brand documents, alternative formats and visual assets.
- Optional interoperability with outputs from the future independent visual-identity skill, retaining support for existing branding skills without dependencies.
- Identity-specific approval guidance and examples for personal projects and proposed identity changes.

### Changed

- Extended the existing brand-guidelines reference and mode guidance to include visual identity for personal, open-source and commercial projects without assuming a commercial brand.
- Identity sources are assessed by scope, approval status and applicability, without filename precedence; proposed documents are never approved by existence alone.
- Identity direction approval, final identity approval, UI design direction approval and implementation authorization are explicitly distinct. Identity documents and approved identity assets require separate explicit authorization to create, modify, promote or replace.

## [1.2.0] - 2026-12-20

### Added

- Optional discovery and consumption of project brand guidelines, documented visual identity, assets and explicitly supplied references without prescribing filenames, formats or directories.
- Shared brand-guidelines guidance separating brand definition from UI design systems, proposals, migration records and implemented code.
- Contextual interoperability with branding, frontend design, accessibility and quality improvement skills without requiring their installation or invocation.
- Brand integration examples for new UI, existing UI audits and redesign with external brand exploration.

### Changed

- All six modes now translate or check applicable approved brand inputs while preserving their existing workflows and continuing normally when brand documentation is absent.
- Conflicting brand/design/code recommendations are reported with evidence and approval status; consequential decisions wait for user input, and accessibility, security or functional defects are not preserved for stylistic consistency.
- REDESIGN distinguishes UI evolution within a brand from a proposed brand refresh, requiring a separate brand decision while retaining UI previews, approval gates and progressive migration safeguards. Brand identity documentation is never automatically created, modified or replaced.

## [1.1.0] - 2026-12-19

### Added

- Explicit REDESIGN mode for partial or complete UI redesigns, with audit, design direction, proposal, approval, progressive migration and validation phases.
- DESIGN.next.md proposal guidance and a UI-MIGRATION.md template covering scope, approvals, functional preservation, coexistence, progress, cleanup and promotion.
- Optional discovery of existing Playwright, Storybook, browser automation, Chrome DevTools MCP, Figma MCP, other relevant MCP tools, native previews and simulators, with a source-analysis fallback.
- Partial and complete redesign usage examples and documentation of approval requirements and limitations.
- Visual direction proposals with appropriate alternatives, palettes, typography, component states and screen mockups; isolated standalone HTML previews for web projects, platform-adapted native previews and instructions for opening artifacts outside the agent interface.

### Changed

- AUDIT, INIT, ENFORCE, REVIEW and SYNC now respect the applicable legacy or target design system during active migrations.
- Design preservation remains the default; redesign requires explicit intent and design approval before UI implementation. Component/style removal and final design-document promotion require explicit approval.
- Visual proposals and DESIGN.next.md now track matching revisions, changes and unresolved decisions. Preferences and refinement feedback remain distinct from direction approval and implementation authorization, with ordinary chat available for responses and existing approved designs reused where sufficient.
- All modes now prefer grouped ordinary-chat questions with numbered alternatives and free-form replies, without requiring interactive widgets or keyboard navigation. Consequential unresolved decisions wait for user input; unanswered questions never imply approval.

## [1.0.0] - 2026-12-19

### Added

- Initial release with AUDIT, INIT, ENFORCE, REVIEW and SYNC modes.
- Framework-agnostic workflows using project-specific design documentation, existing components and design tokens, with no mandatory dependencies.
- Codex, Claude Code and OpenCode installation and invocation instructions, including optional installation through the skills CLI.
- Propose-only AGENTS.md and CLAUDE.md integration requiring explicit approval before creating or modifying either file.
- Optional visual analysis using available tools, including Playwright, Storybook and MCP tools.
- Design documentation template, mode references and optional OpenAI UI metadata and icon.
- MIT license with Mirella Cetronio as copyright holder.
