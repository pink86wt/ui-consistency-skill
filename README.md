# ui-consistency

Version 1.0.0. A reusable, framework-agnostic skill for Codex, Claude Code and OpenCode that maintains a project's own design conventions. No mandatory dependencies or framework-specific setup.

## Modes

| Mode | Purpose |
|---|---|
| AUDIT | Report existing inconsistencies; never change application code. |
| INIT | Establish a design system for a new UI. |
| ENFORCE | Preserve conventions while implementing UI changes. |
| REVIEW | Report inconsistencies in a diff without editing files. |
| SYNC | Update design documentation for approved changes. |

Reuse existing components and tokens. Keep project-specific rules in the project's DESIGN.md or established equivalent. Material design changes require approval. Visual inspection is optional; Playwright, Storybook and MCP tools can be used when already available, relevant and authorized.

## Install

This directory is the root of the independent [ui-consistency-skill repository](https://github.com/pink86wt/ui-consistency-skill). The skill and local directory remain named `ui-consistency`. A parent SKILLS directory is only a local container for separate repositories.

### Install with the skills CLI

Once the repository is published, install it with:

```sh
npx skills add https://github.com/pink86wt/ui-consistency-skill --skill ui-consistency
```

Run this from the target project and select the desired agent interactively. To target Claude Code directly:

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

## AGENTS.md and CLAUDE.md integration

Integration is optional and propose-only. The skill can suggest a minimal patch to the applicable AGENTS.md or CLAUDE.md using the [shared proposal](references/agents-proposal.md). It must not create or modify either file without explicit approval for that integration. AUDIT returns integration suggestions in its response only.

Inspect existing instruction files and their scope first, keeping guidance consistent if the project maintains both. See the [Claude Code memory documentation](https://code.claude.com/docs/en/memory) for CLAUDE.md behavior. Do not add a generic instruction file to this skill repository as a substitute for project-specific integration.

## Release history and license

See [CHANGELOG.md](CHANGELOG.md) for release history. Distributed under the [MIT License](LICENSE), copyright (c) 2026 Mirella Cetronio.
