# Artifact storage, lifecycle and version control

## Choose a location within the authorized scope

Store authorized generated artifacts in the target project by default. This includes audit reports approved for file output, design documentation, redesign proposals, functional baselines, migration plans, HTML previews, screen mockups, screenshots, visual comparison boards and intermediate revisions. Use dedicated project-local locations for exploratory work, separate from production source, builds and application assets. AUDIT defaults to chat, and other read-only tasks retain their existing write restrictions.

Reuse the project’s documentation and asset conventions, including app or package boundaries. For a small task, use an appropriate existing location or the minimum structure needed. A project may use a layout like this:

```text
project/
├── DESIGN.md
├── DESIGN.next.md
├── UI-MIGRATION.md
└── docs/
    └── redesign/
        ├── functional-baseline.md
        ├── r01/
        │   ├── index.html
        │   └── assets/
        └── r02/
```

Use external storage only at the user’s explicit request, when actual environment or write-access restrictions prevent project-local storage, or when an authorized external design workflow requires it. Documents, Desktop, Downloads and external temporary workspaces are outside the default. Verify that the artifact write itself is authorized and the destination is permitted. Explain the reason for external storage, report the exact path or authorized design location, and propose relocation into the project when feasible.

## Classify by purpose and choose tracking separately

Apply project preferences for artifact directories and tracking independently. Classify reports and proposals according to their intended use and approval status.

| Category | Examples | Retention and tracking |
|---|---|---|
| Permanent documentation | `DESIGN.md`, established design system documentation, approved UI conventions | Keep discoverable across sessions. Recommend version control when appropriate for the project. |
| Active working documentation | `DESIGN.next.md`, `UI-MIGRATION.md`, functional baselines, pending decisions, active migration records | Retain throughout redesign and migration. Follow the user’s choice of versioned or local-only storage. Untracked status gives no reason to delete an active document. |
| Exploratory artifacts | Standalone HTML previews, alternative screen designs, screenshots, moodboards, rejected proposals, intermediate revisions, temporary mockup assets | Recommend local, non-versioned storage by default. Honor project-specific alternatives, including versioned preview directories. Keep artifacts outside production source and builds. |
| Approved production assets | Approved icons, illustrations, fonts and other application assets | Follow the project’s asset locations and tracking conventions. Obtain authorization before moving or replacing approved assets. |

Generated files carry no expectation of a commit. Ignored files remain usable by agents with local access and retain their lifecycle status. When required documentation is ignored, tell the user that it remains usable locally and will only reach collaborators or other machines through a separate transfer or a change to the tracking decision. Keep permanent tracked documentation and production code independent of ignored exploratory files. Working records may identify local-only previews as such, with enough revision and scope information to make the record usable when the files are absent.

## Propose ignore rules when useful

Tailor any proposal to the actual paths and chosen tracking policy. A directory rule is suitable when every item in that directory should be local-only:

```gitignore
# Local UI redesign exploration
/docs/redesign/
```

In the example layout this rule also covers `functional-baseline.md`. If the baseline or any other content should be versioned, propose narrower rules for the local-only preview paths or use a dedicated exploratory subdirectory. If the user prefers local-only working documentation, optionally propose rules matching the actual paths, such as:

```gitignore
/DESIGN.next.md
/UI-MIGRATION.md
```

Review existing ignore rules and check whether proposed patterns match any tracked paths using read-only inspection. Identify any matches and explain that tracked files remain tracked when a matching ignore rule is added. Never automatically ignore permanent design documentation or edit `.gitignore` or `.git/info/exclude` without explicit approval for that change. Leave staging, commits, untracking and other Git mutations to the user. Do not remove or delete files as part of applying a tracking preference.

## Keep active work discoverable

Use stable project-relative paths where practical. In the existing proposal or migration record, identify the active design and preview paths, functional baseline, matching revision and approval status. Label local-only or external locations when their availability matters. Report those locations at handoff. On resumption, look up the paths directly in the local workspace, including ignored files that may be absent from default search results. Report missing material when it affects the next decision or validation.

Update the current proposal and its matching previews together. Label each preview with the recorded proposal revision. Preserve the revision that an existing approval applies to. Retain rejected proposals and historical revisions unless cleanup is separately authorized. Apply the existing [migration completion and promotion gates](redesign.md#phase-6--validation-and-completion). At promotion, keep the current design guidance usable without ignored exploratory assets and preserve the applicable migration history.

For authorized relocation, check the destination for conflicts and copy the artifacts and their required assets to unused paths. Preserve the originals through verification. Update affected links in documents and relative references in the preview, including its styles, images and other local assets. Check that the references resolve and open the relocated standalone preview directly to verify rendering and relevant illustrative interactions when an authorized viewer is available. If rendering cannot be checked, report that limit and retain the original. Report the resulting paths and any remaining original copies. Handle removal of originals or historical revisions as separate cleanup.

## Coordinate with visual identity

When `visual-identity` is also used, agree on artifact locations using existing project conventions. Reuse an appropriate existing preview directory and reference authorized visual assets where practical to avoid duplicate directories and unnecessary copies. Respect `IDENTITY.md`, `IDENTITY.next.md`, `BRAND.md` and equivalent sources. The identity workflow owns identity documentation, and UI Consistency owns UI design documentation. Obtain separate authorization to modify identity documentation or approved identity assets. Apply the [identity and UI approval boundaries](brand-guidelines.md#identity-and-ui-approval-boundaries).
