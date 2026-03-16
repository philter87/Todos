---
applyTo: "Todos.Tests/**"
---

# Integration testing in Todos.Tests

- Write tests in `Todos.Tests` as integration tests against the real API surface, not as unit tests around controllers, handlers, or EF Core.
- Use `TodosApiFactory` and `WebApplicationFactory<Program>` to boot the application with the test SQLite setup.
- Exercise behavior through `HttpClient` and the public `/api/todos` endpoints instead of calling handlers or data access code directly.
- Keep test methods asynchronous and return `Task` from xUnit `[Fact]` tests.
- Use the `Any` helpers to build request objects, overriding only the values that matter for the scenario under test.
- Assert both the HTTP contract and the response body by checking status codes, headers when relevant, and deserializing `TodoDto` or `List<TodoDto>` with `ReadFromJsonAsync`.
- Prefer arranging test data through API calls so tests cover the full request pipeline. Create a fresh `TodosApiFactory` instance inside a test only when you specifically need isolated database state.
- Keep repeated setup inside small private helper methods in the test class when it improves readability, such as creating a todo before an update or get-by-id assertion.
- When adding new coverage, favor end-to-end scenarios that verify observable behavior such as ordering, not-found handling, created resource headers, and persisted updates.
- Run the integration suite from the repository root with `dotnet test .\Todos.slnx`.