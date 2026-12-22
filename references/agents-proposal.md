# Team integration proposal
Inspect existing AGENTS.md, CLAUDE.md and nested instructions where present. Propose a minimal addition to the instruction file appropriate for the project's agent and scope; avoid duplicate or conflicting rules. Adapt the path to the actual design documentation. Never create or modify either file without explicit approval for the integration. In AUDIT, return the proposal in the response only.

For Codex and OpenCode, propose AGENTS.md integration where applicable. For Claude Code, propose CLAUDE.md integration where applicable. Respect the project's existing instruction setup; do not assume that every agent or version automatically reads both filenames. If both files are maintained, propose consistent guidance without adding a second copy unnecessarily. Approval for one file does not authorize editing the other.

Suggested block for either file:

```md
## UI consistency
- For UI implementation, design audits and frontend reviews, use the ui-consistency skill when available.
- Read the applicable DESIGN.md and canonical token/component sources before editing UI.
- When visual identity or brand guidelines exist, use their approved scope as UI input; report conflicts without redefining identity. Identity documentation and approved identity assets require separate explicit authorization to create, modify, promote or replace.
- During an active redesign, read UI-MIGRATION.md and the approved DESIGN.next.md scope before choosing legacy or target conventions.
- Reuse existing components and semantic tokens; preserve layout, interaction and accessibility conventions outside explicitly approved redesign changes.
- Do not introduce new UI libraries, global visual defaults or redesigns without approval.
- Run relevant existing checks and report exceptions or unverified states.
- If the skill is unavailable, follow these rules directly.
```

Recommend versioning the skill and project design documentation together with the repository or pinning a shared skill revision. Do not assume all team members have identical agent versions. Keep project-specific design rules outside the reusable skill. Recommend CI checks only when appropriate; do not add them automatically.
