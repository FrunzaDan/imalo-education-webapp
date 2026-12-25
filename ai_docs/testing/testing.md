# Testing

Read when: adding or running tests, or deciding what a change still needs checked by hand.
Last verified: 2026-12-25, ab70bc75

## Commands

| What | Command |
|---|---|
| All API tests (repo root) | `dotnet test --solution src/API/ImaloEducationApi/ImaloEducation.slnx` |
| One API test class | the same, plus `--filter-class '*ScholarChangesTests'` |
| All UI tests (in `src/UI/`) | `npm test -- --watch=false` |
| One UI spec | the same, plus `--include='src/app/utils/chart-scale.spec.ts'` |

Run `dotnet test` from inside the repo, so the root `global.json` selects Microsoft Testing Platform.

There are no browser (e2e) tests and no CI workflow, whatever comments in `build.sh` suggest: `./build.sh` is the full check.

## API tests

- `Contracts/` — the request validation attributes (`ScholarRequestValidationTests`, `ScholarRequestRuleTests`).
- `Models/WireFormatTests`, which pin the JSON shapes.
- `Features/Scholars/ScholarChangesTests`.
- `DataAccess/SqlConnectionFactoryTests`, with a faked probe.
- `Features/Scholars/ScholarHandlersTests` — audit entries and empty-id guards, against a Moq `IScholarRepository`.
- `Architecture/LayerDependencyTests` — NetArchTest: Domain references no other layer, ASP.NET Core or SqlClient; BusinessLogic references neither DataAccess, WebAPI, ASP.NET Core nor SqlClient; DataAccess references neither WebAPI nor ASP.NET Core; the controller references neither DataAccess nor SqlClient.
- `Controllers/ScholarsControllerTests` — real handlers over a Moq `IScholarRepository`.
- In-memory pipeline tests with `WebApplicationFactory`:
  - `ErrorHandling/ErrorResponseTests` and `GlobalExceptionHandlerTests`;
  - `Configuration/StartupValidationTests`;
  - `Endpoints/ScholarEndpointTests`: every endpoint called the way the UI calls it, with only `IScholarRepository` (the SQL layer) replaced by a Moq. It checks routes, status codes (201 with `Location`, 204, 404), the JSON wire format (`HH:mm` pickup times, dates, gender as a number) and model validation.
- Setup: `xunit.v3.mtp-v2`, Moq, NetArchTest and `FakeLogger`, with versions in `Directory.Packages.props`.

## UI tests

- Vitest through `@angular/build:unit-test`, using the default `ng new` setup.
- **Pure units:** tested with `new`.
- **Component specs:** use `TestBed` with plain-object service fakes and `setInput('scholarId', …)`, then `await fixture.whenStable()` for resources. List and details pages click the real buttons, so a miswired template fails a test.
- **Components with specs:**
  - `scholar-list`, `scholar-details`, `scholar-form`;
  - `attendance`, `attendance-per-scholar`;
  - `dashboard`, `gantt-chart`;
  - `about` (the test-data generator);
  - `notification`, `confirm-dialog`.
- **Pure helpers with specs:** `attendance/attendance-grid.ts` and `dashboard/dashboard-data.ts`.
- **Services:** the scholar, attendance, school and audit services are tested with `HttpTestingController`.
