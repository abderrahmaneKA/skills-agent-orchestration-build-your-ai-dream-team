# Agent team

Orchestrator, Planner, Coder, and Designer.
The model assigned to each agent.
The responsibility of each agent.
The .github/agents/ file for each agent.
How the team will work together to build Project Pulse.

This team builds Mona's **Project Pulse** dashboard using the custom definitions in [`.github/agents/`](/.github/agents/).

| Agent | Target model | Responsibility |
| --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Coordinates the work, delegates to specialist agents, separates overlapping file scopes into phases, verifies the integrated result, and reports the final outcome. |
| Planner | Claude Opus 5.5 | Researches the repository and requirements, then creates an implementation plan with ordered steps, file assignments, dependencies, parallel work, edge cases, and validation expectations. |
| Designer | Gemini 3.7 Flash | Defines the dashboard UX and visual direction, including information hierarchy, accessibility, interaction flow, responsive behavior, project cards, status badges, and clear priority treatment. |
| Coder | GPT-5.5 | Implements the static app and support configuration with clear, predictable, testable code. It may create or update `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` when assigned. |

## How the team builds Project Pulse

1. The learner gives the Orchestrator the dashboard goal and relevant requirements.
2. The Orchestrator asks the Planner to research the codebase and produce a practical plan for Project Pulse.
3. The Orchestrator turns the plan into explicit, non-overlapping file assignments.
4. The Designer and Coder work in parallel only when their assigned files are independent. The Designer owns design and styling guidance; the Coder owns implementation and launch support.
5. The Orchestrator reviews the integrated dashboard, resolves dependencies and blockers, and asks for validation of the app and launch configuration.
6. The team verifies that the dashboard shows a polished Project Pulse frontend and that **Run Project Pulse Dashboard** opens `app/index.html` instead of a directory listing.

Each specialist stays within its assigned scope and reports the files changed and validation performed. The agent definitions are stored in:

- [`.github/agents/orchestrator.agent.md`](/.github/agents/orchestrator.agent.md)
- [`.github/agents/planner.agent.md`](/.github/agents/planner.agent.md)
- [`.github/agents/designer.agent.md`](/.github/agents/designer.agent.md)
- [`.github/agents/coder.agent.md`](/.github/agents/coder.agent.md)
