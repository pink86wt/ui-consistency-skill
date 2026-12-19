# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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
