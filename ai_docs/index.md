# Index

Open only the rows that match the task.

| Read when... | File | Lines |
|---|---|---|
| New here, a term is unclear, or the task crosses UI, API and database | [architecture/overview](architecture/overview.md) | 59 |
| Endpoints, handlers, validation, 4xx/5xx errors, the repository's SQL, settings, logging | [backend/api](backend/api.md) | 116 |
| Tables, columns, JSON columns, schema deploy | [backend/database](backend/database.md) | 71 |
| Pages, routes, services, data loading, forms, attendance editing, dates, SSR | [frontend/app](frontend/app.md) | 91 |
| The `/charts` page and chart components | [frontend/charts](frontend/charts.md) | 22 |
| Any template, CSS, message or name; files shared with the sibling apps | [frontend/ui-conventions](frontend/ui-conventions.md) | 61 |
| Adding or running tests, one test only, what no test covers | [testing/testing](testing/testing.md) | 46 |
| Build or start fails; Docker, TLS certificate, SSR build; release files | [workflows/build-and-run](workflows/build-and-run.md) | 100 |
| Several agents at once, worktrees | [workflows/multi-agent](workflows/multi-agent.md) | 37 |

## Feature map

In `src/API/ImaloEducationApi/`, `Features/` and `Validations/` are in `ImaloEducation.BusinessLogic/` and `Tests/` is `ImaloEducation.Tests/`; all SQL is in `ScholarRepository.cs`.
UI paths are under `src/UI/src/app/`. Specs sit beside their UI file. Every endpoint is also called in `Tests/Endpoints/ScholarEndpointTests.cs`.

| Feature | Frontend | Backend | Tests |
|---|---|---|---|
| Dashboard | `components/dashboard/` | the list endpoints | `dashboard-data.spec.ts` |
| Scholar list, CSV | `components/scholar-list/`, `services/csv-export.service.ts` | `Features/Scholars/` | `Tests/Features/Scholars/` |
| Scholar create, edit, details | `components/scholar-form/`, `scholar-details/` | `Features/Scholars/`, `Contracts/ScholarRequest.cs` | `Tests/Contracts/`, `Tests/Features/Scholars/` |
| Pickup times | `components/gantt-chart/`, `scholar-form/` | `ImaloEducation.Domain/Models/PickupSchedule.cs` | `Tests/Models/WireFormatTests.cs` |
| Attendance | `components/attendance/`, `attendance-per-scholar/` | `Features/Attendance/`, `Validations/AttendanceValidation.cs` | `attendance-grid.spec.ts`, `Tests/Controllers/` |
| Schools and prices | `services/school.service.ts`, `src/UI/public/assets/schools.json` | none | `school.service.spec.ts` |
| Audit log | `components/global-audit-log/` | `Features/AuditLog/` | `Tests/Features/Scholars/` |
| Charts | `components/charts/` | none (grouped in the UI) | `charts-data.spec.ts` |
| Test-data generator | `components/about/`, `utils/random-scholar.ts` | the normal create endpoints | `random-scholar.spec.ts` |

For people, not for tasks: `README.md`, `ARCHITECTURE_AND_DESIGN.md`, `Documentation/`.
