# Imalo Education Webapp

A learning full-stack CRUD app for an afterschool program: scholars, their parents, weekly pickup times and daily attendance, priced per school. A zoneless
Angular 22 app with SSR (`src/UI/`) calls a .NET 10 Web API (`src/API/ImaloEducationApi/`), which uses inline parameterized SQL on SQL Server
(`src/DB/ImaloEducation/`).

Before non-trivial work, read `ai_docs/index.md`, then open only the docs that match the task.

## Commands (repo root unless noted)

| Task | Command |
|---|---|
| Full check, starts nothing | `./build-test.sh` (`--skip-tests` for a faster one) |
| The same checks and tests without the full build | `./test.sh` |
| Build only | `./build.sh` |
| Release files in `output/`, deploys nothing | `./publish.sh` (builds first; no checks or tests) |
| API tests | `dotnet test --solution src/API/ImaloEducationApi/ImaloEducation.slnx` |
| API format check | `dotnet format src/API/ImaloEducationApi/ImaloEducation.slnx --verify-no-changes` |
| DB project | `dotnet build src/DB/ImaloEducation/ImaloEducation.sqlproj` |
| UI checks (in `src/UI/`) | `npm run lint`, `npm run format:check`, `npm test -- --watch=false`, `npm run build` |
| Run the app | `./run.sh` (Docker database, schema, API, UI; opens a browser) |

## Environment

- UI `http://localhost:4203`, API `https://localhost:7244`, SQL Server 1433. Check a port before starting anything.
- The `azure-sql-dev` container also holds the databases of customer-management-system and employee-management-system.
- No e2e tests, no CI, no API client generator: `src/UI/src/app/interfaces/` mirrors the C# models by hand. No seed data.

## Hard rules

- No authentication, on purpose: the app runs locally only. Don't add it without asking.
- Never run `docker compose down --volumes`: it deletes the databases of all three apps. `compose.yaml` stays identical in all three repos.
- Schools are static data in `src/UI/public/assets/schools.json`. Don't add a `School` table without asking.
- All SQL is in `ScholarRepository`, inline and parameterized with explicit types; never `AddWithValue`. No stored procedures, no ORM.
- The schema changes only through the `.sqlproj`, published by `run.sh`. No migration scripts.
- Successes return the model directly (no envelope); errors are Problem Details. No try/catch in the controller, handlers or repository
  (the audit write is the one exception).
- Attendance is saved as a whole list: never save over a failed load, it would erase data.
- Parse `YYYY-MM-DD` with `parseDateOnly`, never `new Date(...)`, which can shift a day.
- UI state a template reads must be a signal: the app is zoneless.
- Before editing a file the sibling apps share, see `ai_docs/frontend/ui-conventions.md`: all copies change together.
- No test covers the repository's SQL. If you change it and didn't run the app, say so.

When code and docs disagree, trust the code and fix the doc in the same change.
