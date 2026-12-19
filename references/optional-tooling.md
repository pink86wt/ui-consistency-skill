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

## When visual analysis is unavailable

Continue with token/theme definitions, component APIs/imports, styles, routes, stories as source, and relevant existing tests that can run with available tooling. Report which visual capabilities were unavailable or unusable, which sources were inspected, and which rendered layouts, responsive states or visual/accessibility properties remain unverified. Distinguish checks actually run from recommendations. Do not require screenshots, a new connector or new dependencies to complete a source-only report.
