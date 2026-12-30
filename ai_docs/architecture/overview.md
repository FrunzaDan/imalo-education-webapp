# Architecture

Read when: you are new to this repo, a term is unclear, or the task crosses UI, API and database.
Last verified: 2026-12-26, 341953a0

A learning full-stack CRUD app for an afterschool program: it tracks scholars (students) and their parents, their weekly pickup times, and their daily attendance (lunch and transport, priced per school).

| Layer | Folder | Tech |
|---|---|---|
| UI | `src/UI/` | Angular 22 (zoneless, signals, Signal Forms, SSR), custom CSS |
| API | `src/API/ImaloEducationApi/` | .NET 10 ASP.NET Core Web API: Domain, BusinessLogic, DataAccess, WebAPI + tests |
| DB | `src/DB/ImaloEducation/` | SQL Server, SSDT `.sqlproj` deployed with `sqlpackage` |

- `build.sh` — build everything; starts nothing. `test.sh` — every check and test. `build-test.sh` — both.
- `publish.sh` — make the release files (API, dacpac, UI) in `output/`; deploys nothing.
- `run.sh` — start the Docker database, deploy the schema, then start the API and UI.
- `src/API/Postman/` — Postman collection for manual API calls.
- `src/UI/public/assets/schools.json` — school reference data (name, color, prices). It is not stored in the DB.

## Architecture

```
Browser ──► Angular dev server :4203 (SSR via Express in Node)
              │  JSON over HTTPS, no auth
              ▼
           ASP.NET Core API :7244 (WebAPI → BusinessLogic ← DataAccess; Domain models)
             ScholarsController (ModelState; DataAnnotations live on the BusinessLogic request contracts)
               → [FromServices] <Action>Handler (BusinessLogic/Features: guards, mapping, audit trail)
                 → IScholarRepository ⇐ ScholarRepository (DataAccess: parameterized inline SQL,
                   ADO.NET, typed SqlParameters)
              │  no stored procedures, no ORM
              ▼
           SQL Server (Azure SQL Database container "azure-sql-dev" :1433, database ImaloEducation)
```

- **No login.** The app runs on a local machine only; CORS limits browsers to the UI's origin.
- **Responses:** successes return the model directly (no envelope); errors are RFC 9457 Problem Details.
- **JSON columns:** a scholar's pickup schedule and attendance list are each one JSON column, shaped by the API's typed models.
- **Schools** live in the UI's `schools.json`, joined client-side by `schoolId`.

## A request end to end (saving a month of attendance)

1. `attendance-per-scholar` saves the month edited in its Signal Form → `AttendanceService.saveAttendance()` → `POST api/scholars/{scholarId}/attendance` with the scholar's whole attendance list.
2. `[ApiController]` validation runs, then the controller adds the cross-field rules from `AttendanceValidation` (no duplicate dates; lunch/transport only on a present day) → `400` on failure.
3. `SaveAttendanceHandler` → `ScholarRepository.SaveAttendanceAsync` updates or inserts the row in one `UPDLOCK, SERIALIZABLE` batch; an unknown scholar returns `404`.
4. The API answers `204 No Content` and the UI toasts. Attendance saves are not audit-logged; only scholar create, edit and delete are.

## Sibling apps

`customer-management-system` and `employee-management-system` share conventions on purpose: names, data types, Problem Details, logging, the database connection,
and a set of [identical UI files](../frontend/ui-conventions.md#files-shared-with-the-sibling-apps). All three share the `azure-sql-dev` container. This API's shape differs from
theirs on purpose: inline SQL and no `ResponseModel` envelope.

## Glossary

- **Scholar** — a student. The root entity.
- **School** — static client-side data keyed by `schoolId`. `Scholar.SchoolId` is not a foreign key.
- **Pickup schedule** — Monday–Friday, each an `"HH:mm"` time or null.
- **Attendance record** — one day: `present`, `lunchSelected`/`transportSelected` and their costs.
