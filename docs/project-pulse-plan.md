# Project Pulse implementation plan

## Goal

Build a lightweight, static, responsive and accessible dashboard that helps contributors understand active projects, their owners, status, recent activity, priority or risk, and a short summary. Present multiple projects as polished cards with clear hierarchy, status badges and readable spacing.

## Roles and file ownership

- **Orchestrator:** coordinate the contract, assignments, integration and validation.
- **Planner:** supply this plan, dependencies and sequencing.
- **Coder — `app/index.html`:** create the semantic page with the exact title `Project Pulse`; link `styles.css`, fetch `project-data.json`, and safely render cards and loading, empty and error states.
- **Coder — `app/project-data.json`:** provide representative project data conforming to the shared schema below.
- **Coder — `.vscode/launch.json`:** provide strict JSON without comments and a configuration named `Run Project Pulse Dashboard`, with `cwd` set to `${workspaceFolder}/app`. Serve the app over HTTP and open `index.html`.
- **Designer — `app/styles.css`:** implement the agreed hooks, responsive layout, status badges and priority styling, readable contrast, rounded corners and shadows; guide visual hierarchy and accessibility.

## Phase 1: agree on the shared contract

Before either implementation begins, the Orchestrator confirms this contract with Designer and Coder:

- Data is a JSON object with a top-level `projects` array. Each project has nonempty string fields `name`, `owner`, `status`, `recentActivity`, `priority` and `summary`. Include multiple representative projects. An empty array is valid and produces an empty state; missing or invalid required fields must not crash or yield `undefined` in the UI.
- The page has a main landmark, an exact `Project Pulse` heading and a `.dashboard` container for project cards. Each project is an article with class `.project-card`, a heading for its name, and labeled, visible owner, status, recent activity, priority and summary.
- Use `.status-badge` for status and `.priority` for priority. Use a `.dashboard-state` element for loading, empty and error messages; expose updates accessibly, such as with a polite live region. Text labels must communicate status and priority without relying on color alone.
- Coder inserts data as text (for example, via `textContent`), not HTML; avoid deriving arbitrary CSS classes from data. Designer styles these shared hooks and semantic elements without requiring unagreed markup.

Any change to this schema or markup contract must be coordinated before implementation continues.

## Phase 2: implement in parallel

Once the contract is agreed, Designer may work on `app/styles.css` in parallel with Coder's work on the three assigned files. They must not edit each other's files. The HTML depends on both the stylesheet and JSON data; styling depends on the agreed hooks, and rendering depends on the schema. The preview configuration depends on the app directory and a working local HTTP server.

Coder handles HTTP failures, malformed JSON and invalid data with a clear, accessible error state; a valid empty array gets a distinct empty state. Missing required fields should be reported as invalid data rather than silently rendered. Keep the loading state visible until the request resolves.

For the preview, step 3 specifies `python3 -m http.server 5500` and a `serverReadyAction` opening `http://localhost:%s/index.html`. Python 3 and an available port 5500 are likely prerequisites; the selected VS Code debugger, server-ready output matching and browser opening behavior must be verified in the target environment. Do not assume a particular untested launch configuration will work.

## Phase 3: sequential integration and validation

After both work streams finish, the Orchestrator coordinates integration and resolves any conflicting or shared changes sequentially, then validates:

1. Parse `app/project-data.json` and `.vscode/launch.json` as strict JSON. Check the `projects` array, required nonempty fields, launch name and working directory.
2. Check the exact title, stylesheet and data references, `.dashboard` and `.project-card` hooks, and card fields. Confirm styling includes responsive layout, `border-radius` and `box-shadow`.
3. Serve over HTTP and check that modifying project data changes the rendered cards. Exercise loading, empty array, missing fields, malformed JSON and fetch failure; verify clear, accessible states and safe rendering of text containing HTML-like characters.
4. Visually inspect desktop and narrow layouts, readable contrast, keyboard use, headings and status/priority labels. Check states are perceivable without relying on color.
5. In VS Code, actually launch **Run Project Pulse Dashboard**, confirm it serves from `app/` and opens `http://localhost:%s/index.html` with the port substituted, displaying the dashboard rather than a directory listing. Check debugger/server-ready compatibility and port conflicts; stop the preview server afterward.

Record any failed or environment-blocked checks rather than claiming they passed. In particular, local `file://` access may block fetch, and Python, debugger support, browser availability or port conflicts may prevent the launch from working until resolved.
