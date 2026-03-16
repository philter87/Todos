# Backend Development

Use this skill when working on the ASP.NET Core backend in `Todos.Api` and its API-level test coverage in `Todos.Tests`.

## Outcome

Produce backend changes that match this repository's architecture and quality bar:

- thin controllers in `Todos.Api/Features/Todos/`
- MediatR command and query handlers for endpoint behavior
- EF Core access through `AppDbContext`
- `TodoDto` returned from handlers instead of exposing entities
- integration-style tests in `Todos.Tests` using `TodosApiFactory`

## Project model

- The API is organized by feature folders under `Todos.Api/Features/Todos/`.
- Controllers should stay small and delegate work to MediatR.
- Commands and queries carry endpoint input into handlers.
- Query handlers should project entities to `TodoDto` in the query itself.
- The API uses SQLite and calls `EnsureCreated()` on startup. Do not introduce migrations or alternate database setup unless the task requires it.
- The frontend expects the API at `http://localhost:5157/api/todos`, so preserve endpoint shapes and local workflow unless the task explicitly changes them.

## Workflow

### 1. Find the feature boundary

- Start in the relevant folder under `Todos.Api/Features/Todos/`.
- Reuse the existing pattern before introducing any new abstraction.
- If the change affects an endpoint, keep the controller focused on routing, response codes, and MediatR dispatch.

### 2. Implement behavior in handlers

- Put request handling logic in a MediatR handler, not in the controller.
- Keep request handling asynchronous end to end.
- Pass `CancellationToken` through controller actions, MediatR calls, EF Core queries, and `SaveChangesAsync`.
- Read and write through `AppDbContext`.
- Return `TodoDto` values from handlers.
- For reads, project directly to `TodoDto` with LINQ instead of returning entities.
- For not-found cases, return `null` from the handler when that matches the existing pattern, and translate that to `NotFound()` in the controller.

### 3. Preserve API behavior

- Keep route patterns consistent with `api/[controller]` and the existing todo endpoints.
- Use `CreatedAtAction` for create operations when a new resource is returned.
- Preserve observable behaviors already present in the API, such as ordering by most recent first and keeping `CreatedAt` stable during updates.

### 4. Add integration coverage

- Add or update tests in `Todos.Tests`, not unit tests around handlers or controllers.
- Use `TodosApiFactory` and its in-memory SQLite setup.
- Exercise the API through `HttpClient` and `/api/todos` endpoints.
- Use the `Any` helpers for request objects unless the test needs specific literals.
- Assert both HTTP behavior and payload shape by checking status codes, headers when relevant, and deserialized `TodoDto` values.
- Create a dedicated `TodosApiFactory` inside a test only when isolated database state is important for that scenario.

### 5. Validate

- Run backend tests from the repository root with `dotnet test .\Todos.slnx`.
- If the change touches only API behavior, prefer verifying through the integration suite instead of adding mocks.

## Decision rules

- Add a new handler when introducing new endpoint behavior.
- Extend an existing handler when the change is part of the same endpoint responsibility.
- Prefer a small private helper inside a test class over extracting a shared abstraction when the reuse is local.
- Do not move API calling logic into the React client when the behavior belongs on the server.

## Done criteria

- Controller changes are minimal and mostly route HTTP input and output.
- Business behavior lives in MediatR handlers.
- EF Core calls are async and receive the current `CancellationToken`.
- No EF entities are returned directly from the API surface.
- Integration tests cover the observable API behavior introduced or changed.
- `dotnet test .\Todos.slnx` passes, or any failure is clearly identified as unrelated.

## Example prompts

- Add a new backend endpoint for archiving completed todos and follow the existing MediatR and integration test patterns.
- Update the todo backend so empty descriptions are normalized consistently, then add integration tests.
- Refactor the todo API to keep cancellation tokens threaded through a new query handler and its tests.