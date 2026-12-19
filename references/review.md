# REVIEW
Determine the requested diff/base or inspect current working changes if no base is supplied; state the chosen scope. Do not switch branches or modify files. Read relevant design rules and compare changed code with existing consumers and analogous screens.

Look for new arbitrary values, duplicate primitives, inconsistent variants, unsupported global overrides, changed shared defaults, broken responsive or theme behavior, inaccessible interactions, missing states and unapproved dependencies. Trace impact beyond the changed file where warranted. Separate newly introduced defects from pre-existing debt. Do not flag intentional documented exceptions or mere taste as violations.

Return actionable findings ordered by severity (blocking: serious accessibility/behavior or broad unintended breakage; major: clear convention violation or duplication; minor: localized drift). Include file/line or symbol, evidence of expected pattern, impact and concrete correction. Label uncertain findings as questions. Report checks performed and coverage; if no findings, say so without claiming exhaustive compliance. Do not edit code or snapshots unless separately asked to implement fixes.
