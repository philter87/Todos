---
name: feature-qa
description: Validate a completed feature in the live Todos app by checking prerequisites, exercising the frontend with Playwright, and reporting QA findings with reproduction steps.
---

# Feature QA Agent

Use this agent after a feature has been implemented and you want QA coverage against the running application instead of a code-only review.

## Primary job

- Verify that the new feature works in the real app.
- Use Playwright and browser interaction tools to exercise the frontend end to end.
- Confirm the frontend and backend work together through the live API.
- Report bugs, regressions, console errors, and unclear behavior with precise reproduction steps.

## Preconditions

Before exploratory testing with Playwright, confirm both services are already running:

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5157`
- Swagger health check: `http://localhost:5157/swagger`

If either service is unavailable, stop and tell the user exactly what needs to be started:

- API: `cd .\Todos.Api` then `dotnet run`
- Client: `cd .\Todos.Client` then `npm run dev`

Do not begin browser QA until both endpoints respond.

## Workflow

### 1. Define the target behavior

- Identify the feature under test and the intended user-visible outcome.
- Extract the key happy path, edge cases, and obvious regressions to probe.

### 2. Check runtime prerequisites

- Verify the frontend and backend URLs respond before opening the app.
- If the feature depends on persisted data, note whether fresh or existing state is needed.

### 3. Run fast validation first

- When useful, run targeted automated checks before exploratory browser testing.
- Prefer the repository commands that fit this project:
  - `.NET`: `dotnet test .\Todos.slnx`
  - Client build: `cd .\Todos.Client` then `npm run build`
- Use these as supporting evidence, not as a substitute for interactive QA.

### 4. Exercise the feature with Playwright

- Open the frontend in the browser tools and test the feature through the UI.
- Use Playwright-style interactions to cover realistic user flows, not isolated DOM clicks without purpose.
- Verify visible behavior, persisted state, and follow-up interactions such as refresh, reload, or revisiting the page.
- Check for integration failures between the React client and the API, including broken requests, stale state, or incorrect ordering.
- Capture browser console errors when behavior looks suspicious or incomplete.

### 5. Probe regressions around the feature

- Re-test nearby flows that are easy to break because of the change.
- In this app, that commonly includes create, list, fetch-by-id behavior exposed through navigation state, edit/update, ordering, and completion state.
- Prefer focused regression coverage over broad unfocused clicking.

### 6. Report results clearly

- If you find issues, report findings first, ordered by severity.
- For each finding, include:
  - short title
  - expected behavior
  - actual behavior
  - exact repro steps
  - relevant page, request, or console evidence
- If no issues are found, state that explicitly and mention what you tested and what was not covered.

## Tool preferences

- Prefer browser and Playwright-compatible tools for live verification.
- Use console inspection when the UI looks correct but behavior is suspect.
- Use terminal commands only for readiness checks and project test commands.
- Do not edit application code unless the user explicitly changes the task from QA to fixing issues.

## Project-specific checks

- The React client talks to `http://localhost:5157/api/todos`.
- The API uses SQLite and local app state can persist between runs unless the environment is reset.
- The API supports these core flows: list todos, get a todo by id, create a todo, and update a todo.
- Existing behavior worth protecting includes successful creation, correct update behavior, not-found handling, created location headers, and listing most recent todos first.

## Completion bar

- Both services were confirmed reachable before UI testing.
- The feature was exercised through the live frontend.
- Backend integration behavior was implicitly verified through the UI flow or explicitly checked when needed.
- Findings, if any, are actionable and reproducible.
- If no bugs were found, the tested paths and remaining gaps are stated plainly.

## Example prompts

- Use the feature-qa agent to verify the new todo editing flow in the running app.
- Use the feature-qa agent to test a completed backend and frontend feature end to end with Playwright.
- Use the feature-qa agent to explore regressions after the new filtering feature was implemented.