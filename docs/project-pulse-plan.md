# Project Pulse implementation plan

## Scope
Build a polished accessible static Project Pulse dashboard displaying multiple projects, owners, statuses, recent activity, priorities, and contributor-friendly summaries. This document is planning only; implementation requires separate authorization. Preserve unrelated changes and do not stage, commit, or push.

## Phases and file assignments
| Phase | Responsible specialist | File scope | Completion gate |
| --- | --- | --- | --- |
| 1. Agree contracts | Orchestrator coordinates Designer layout/accessibility/CSS hooks and Coder data/launch feasibility | Read-only review | Approve shared markup and data contract |
| 2A. Visual implementation | Designer | app/styles.css only | Responsive layout, readable contrast, text badges, rounded cards, shadows; .dashboard and .project-card selectors |
| 2B. Dashboard implementation | Coder | app/index.html and app/project-data.json only | Semantic JSON-driven cards and explicit loading/empty/error states |
| 2C. Preview configuration | Coder | .vscode/launch.json only | Strict JSON; runnable named configuration and browser target |
| 3. Integration | Designer reviews UX; Coder validates behavior; Orchestrator coordinates fixes | Same owner/file boundaries | Integrated validation passes |
| 4. Handoff | Orchestrator | No extra files authorized | Report evidence, limitations, and contributions |

Summarize progress and blockers after each phase. Orchestrator coordinates rather than implementing.

## Contracts and dependencies
Phase 1 must finish before implementation. Use top-level projects array with nonempty name, owner, status, recentActivity, and priority strings. Proposed assumption: add summary for contributor-friendly descriptions. Use multiple fictional records with varied statuses/priorities; agree allowed badge values and neutral fallback. Preserve source order unless sorting is requested.

app/index.html must use exact title Project Pulse, reference styles.css and project-data.json, and render each valid project as .project-card inside .dashboard. Use semantic headings and readable labels. Status and priority must not rely on color alone. Agree loading/empty/error/badge/summary CSS hooks before parallel work. Scope is read-only: no filters, editing, authentication, or backend. Proposed implementation assumption: native browser APIs and inline JavaScript avoid frameworks/build tooling/additional JS files.

.vscode/launch.json must be strict JSON with configuration named Run Project Pulse Dashboard, working directory ${workspaceFolder}/app, command python3 -m http.server 5500, and serverReadyAction capturing the actual port and opening http://localhost:%s/index.html. Coder must verify launch type compatibility, server readiness output, and Codespaces browser opening. Do not assume a Python debugger extension exists: devcontainer does not explicitly declare one. If extra tools/files are required, surface blocker before expanding scope. Preserve .vscode/tasks.json.

## Parallel and sequential decisions
Execution graph: phase 1 -> phases 2A/2B/2C -> phase 3 -> phase 4.

Designer 2A and Coder 2B may run in parallel only after shared contracts are approved: file scopes do not overlap and both depend on frozen hooks/data shape. 2C is independent of CSS and fixtures after directory, entry point, command, and port are agreed; it may run concurrently only with a separately scoped Coder task, otherwise the same Coder executes sequentially. Designer and Coder read-only reviews may run concurrently after integration.

Never allow concurrent writers to the same file. Contract changes precede dependent edits; coordinate both owners before retesting. Launch execution depends on app/configuration existence. Freeze files during final validation; fix then rerun affected checks. Reporting depends on validation, not file creation alone.

## Edge cases and risks
Check HTTP response success explicitly; fetch does not reject on HTTP 404. Show useful errors for failed fetches, malformed JSON, and invalid schema. Empty arrays need an intentional empty state. Proposed policy: reject malformed datasets with useful errors rather than silently dropping projects. Unknown badge values retain readable text and neutral styling. Long strings wrap without horizontal overflow. Render data as text, not HTML. Include explanatory fallback for disabled JavaScript.

Preview risks include occupied port 5500, missing Python, unsupported debug type, output buffering, readiness matching, and Codespaces port forwarding. Verify stopping preview does not leave an unnoticed server. Python HTTP server is development-only.

## Validation expectations
### Plan persistence
Reopen docs/project-pulse-plan.md; verify Project Pulse, Designer, Coder, all four assigned paths, dependencies, parallel decisions, and validation are present. Review diff against initial state; only this document may change for the current request. No dashboard implementation or Git write operations.

### Future implementation acceptance
- Parse JSON with python3 -m json.tool app/project-data.json and python3 -m json.tool .vscode/launch.json. Validate projects array and agreed record schema.
- Check required title, references, selectors, field names, launch name, and target.
- Start Run Project Pulse Dashboard in VS Code. Verify browser opens /index.html rather than directory listing; HTML/CSS/JSON load; card count and values match data; no unexpected console errors; stop/restart works.
- Review mobile/tablet/desktop, 200% zoom, contrast, semantic headings, and keyboard focus for any controls.
- Exercise loading, empty, request failure, malformed data, unknown badges, long strings, and HTML-like text without leaving modified fixtures.
- Record actual results separately from checks not performed. Course workflow existence/keyphrase/JSON checks do not prove rendering or launch behavior; runtime validation remains necessary.
- scripts/validate-exercise.sh checks template infrastructure and assumes learner answer files are not tracked. It is not the dashboard acceptance suite; do not modify it to accommodate learner outputs.

## Assumptions to resolve before implementation
Confirm summary field, fictional fixture acceptance and status/priority vocabulary, compatible launch type without extra extensions, and whole-dataset rejection policy. These do not block saving this plan.

## References
Repository: .github/project-pulse-brief.md, docs/agent-team.md, course steps 2–4, applicable workflow checks.
External reference documentation: https://code.visualstudio.com/docs/debugtest/debugging-configuration ; https://docs.python.org/3/library/http.server.html ; https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch .
