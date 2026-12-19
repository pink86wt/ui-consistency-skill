# Optional tooling discovery

Use relevant tools that are already available and authorized. No tool in this reference is required; lack of visual tools must not block source-code analysis or be presented as visual verification.

## Discover existing capabilities

Inspect scoped project manifests, scripts, existing configs, stories, preview instructions and running services. Check the agent's available browser, preview and connected MCP capabilities without assuming identical tool names or integrations across Codex, Claude Code and OpenCode. Read only relevant setup information; do not expose credentials or dump connection secrets.

| Available capability | Useful evidence |
|---|---|
| Playwright or existing browser automation | Screenshots, representative user flows, responsive viewports, keyboard and interaction states using existing tests/configuration. |
| Storybook | Existing component variants, themes, states and isolated rendering; also inspect consuming screens when possible. |
| Browser automation or Chrome DevTools MCP | Rendered pages, DOM/computed styles, layout behavior and screenshots using exposed capabilities. |
| Figma MCP | Authorized design references, component specifications and target design intent; compare with implementation without treating a reference as approval. |
| Other relevant connected MCP integrations | Use only capabilities relevant to the requested inspection or validation; state the evidence obtained. |
| Native application previews and simulators | Platform-specific screens, device sizes, navigation and applicable interaction/accessibility states. |

Do not install packages or browsers, run commands that implicitly fetch tools (such as an unavailable tool through npx), configure MCP servers, connect new integrations or introduce new tooling without explicit user approval. Existing test/preview commands may still trigger downloads or external side effects; inspect them before use. Do not alter unrelated project configuration just to enable visual analysis.

## Inspect and compare

Choose the smallest useful set of tools for the scope. Use existing local preview/test commands when authorized and feasible. Keep browser or simulator actions within the authorized environment; avoid production mutations and sensitive screenshots. Figma or other design tools provide input for analysis, not permission to modify remote designs or publish content.

Record the screen/component, source or preview, viewport/device, theme and interaction state. For redesign comparisons, compare equivalent flows and states and distinguish intentional approved visual differences from functional or accessibility regressions. Visual differences are expected during redesign; do not blindly update snapshot baselines. Screenshots alone do not prove functional or accessibility correctness.

Respect report-only modes: do not modify application code, configuration or tracked snapshots to obtain evidence. Capture files only within the authorized deliverable scope; otherwise report observations in the response.

## Proposal artifacts

In REDESIGN, keep visual proposals separate from production source, routes, builds and application assets. Use a clearly named proposal location suited to the project, for example `docs/ui-proposals/r02/index.html`, and link it from DESIGN.next.md. Do not import proposals into the application or wire them into its navigation/build. Label every artifact with its revision and a visible notice such as: "Design proposal r02 — not implemented or validated in the application." Any controls or interactions are illustrative; do not connect them to real APIs, authentication or production data. Do not publish previews or modify remote designs without authorization.

For web previews, prefer a standalone HTML file with inline CSS and, only if useful, inline JavaScript for simulated interactions. Use system fonts or embedded authorized assets; avoid CDNs, remote fonts, package installs, imports/fetches and server requirements so the file works offline when opened directly. Show relevant desktop/mobile layouts or explain how to resize the browser to the represented viewport sizes. A static proposal needs no browser automation or MCP integration to be generated. If it has not been opened or rendered, say so; inspecting the preview later still does not validate the application.

For native applications, use formats supported by available authorized tools, such as image/PDF boards, existing design-tool exports or isolated native previews. Do not change application code or add SDKs/dependencies to produce a proposal. A browser mockup can illustrate native layout when useful, but label platform fidelity and interaction limitations. If no suitable visual format can be produced, continue with the documented direction and explicitly identify the missing visual evidence.

When delivering a preview, give its exact file path or accessible download link and opening steps outside the agent interface. For a standalone HTML file, tell the user to save/download it if working remotely, then double-click it or use the browser's Open File command (Ctrl+O on Windows/Linux, Cmd+O on macOS). For image/PDF proposals, identify the file and a standard viewer; for existing platform previews, provide the relevant available tool and project-specific opening steps. Explain simulated states and any unverified rendering or device behavior. Do not require the user to start a development server for a self-contained HTML proposal.

## When visual analysis is unavailable

Continue with token/theme definitions, component APIs/imports, styles, routes, stories as source, and relevant existing tests that can run with available tooling. Report which visual capabilities were unavailable or unusable, which sources were inspected, and which rendered layouts, responsive states or visual/accessibility properties remain unverified. Distinguish checks actually run from recommendations. Do not require screenshots, a new connector or new dependencies to complete a source-only report.
