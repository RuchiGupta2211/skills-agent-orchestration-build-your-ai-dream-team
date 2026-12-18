# Agent team

Mona's Project Pulse dashboard will be built using GitHub Copilot CLI in a Codespace to orchestrate this custom agent team.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates specialists, assigns file scopes, sequences dependent work, parallelizes independent tasks, and verifies integration without implementing changes itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and documentation; produces implementation steps, file assignments, dependencies, risks, and validation expectations without writing code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements and validates application logic within assigned files, including runnable-app support and `.vscode/launch.json` when assigned. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Creates accessible, responsive dashboard styling and interaction guidance, including project cards, status badges, priorities, and clear visual hierarchy. | `.github/agents/designer.agent.md` |

The Orchestrator gets a plan from the Planner before delegating scoped implementation and design tasks. Overlapping files and dependent tasks are handled sequentially; independent work may run in parallel. Each phase includes a progress summary, and blockers are surfaced.

No agent stages, commits, or pushes changes; the learner controls all Git operations through Copilot CLI prompts.
