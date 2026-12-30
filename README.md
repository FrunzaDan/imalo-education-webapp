# Imalo Education Webapp

Imalo Education Webapp is a full-stack app for the day-to-day admin of an afterschool program. It tracks the scholars (students) and their parents, the weekly schedule of when each scholar is picked up, and daily attendance, including whether they had lunch or used transport. Lunch and transport are priced per school, so the attendance pages can show what each day costs. The app is made of an Angular UI, an ASP.NET Core Web API split into four projects (Domain, BusinessLogic, DataAccess and WebAPI) and a SQL Server database, using plain ADO.NET with parameterized SQL instead of an ORM. It's a learning project meant to run on a local machine, which is why it deliberately has no login.

---

## Key Features

- **Scholar records:** Scholars can be created, viewed, edited and deleted, each with their parents' contact details and the school they attend. Deleting a scholar also removes their parents, schedule and attendance, so no orphaned data is left behind.
- **Weekly pickup schedule:** Each scholar has a pickup time for each day of the week. A Gantt-style chart shows all of them together, so it's easy to see who is still there at any point in the afternoon.
- **Attendance tracking:** A monthly grid shows attendance for every scholar at once. A per-scholar editor records presence, lunch and transport day by day for a chosen month, and fills in each day's cost from the school's prices.
- **Dashboard and charts:** The dashboard gives an overview of the current day, and the charts page summarizes the scholar and attendance data with the app's own SVG chart components (no chart library).
- **Audit log:** Every change to a scholar is logged. Each scholar has their own history, and a paged global log shows every change across the app.
- **CSV export and test data:** The scholar list and attendance can be exported to CSV. The About page generates demo scholars with random schedules and attendance, so every page has data to show.
- **One-command scripts:** `run.sh` starts the SQL Server container in Docker, deploys the schema, and runs the API and the Angular dev server. `build.sh` builds every layer (API, database project, UI), `test.sh` checks and tests them, `build-test.sh` does both, as a check before committing, and `publish.sh` makes the release files. None of these starts any services.

---

## Tech Stack

- **Frontend:** Angular 22.3 (standalone components, signals, zoneless), SSR via `@angular/ssr` + Express, TypeScript
- **Backend:** ASP.NET Core Web API on .NET 10, split into Domain ← BusinessLogic ← DataAccess projects plus a WebAPI host: one controller (`ScholarsController`), one handler per action organized by feature (`BusinessLogic/Features`) and a SQL repository (`ScholarRepository`)
- **Database / Storage:** SQL Server (Azure SQL Database container in Docker), ADO.NET with parameterized inline SQL (no ORM, no stored procedures), SSDT project deployed with `sqlpackage`
- **Tooling & Other:** OpenAPI + Swagger UI, xUnit v3 + Moq (Microsoft Testing Platform), Vitest + jsdom, ESLint (angular-eslint), Prettier, .NET analyzers (latest-recommended) + dotnet format, Postman collection

---

## Prerequisites

Before running this project, ensure you have the following installed:

- .NET 10 SDK (10.0.405 or newer, pinned in `global.json`)
- Node.js `^22.22.3`, `^24.15.0` or `>=26` with npm
- Docker Desktop with 4 GB of memory, or Docker Engine with the Compose plugin on Linux (runs the SQL Server container). On Windows, use WSL2 and run the scripts inside it.
- A trusted ASP.NET Core dev certificate: `run.sh` sets it up the first time, or run `dotnet dev-certs https --trust` once

`sqlpackage` is installed automatically as a global dotnet tool by `run.sh` if it is missing.

---

## Local Setup & Running

### 1. Clone the repository

```bash
git clone https://github.com/FrunzaDan/imalo-education-webapp.git
cd imalo-education-webapp
```

### 2. Configuration

The defaults work for local development. Settings live in `src/API/ImaloEducationApi/ImaloEducation.WebAPI/appsettings.json`:

- `ConnectionStrings:Docker` points at the container on `localhost,1433`. On Windows, the API falls back to `ConnectionStrings:LocalSqlServer` (Windows auth) if Docker doesn't answer.
- `Cors:AllowedOrigins` allows the Angular dev server on port 4203.

School reference data (name, color, lunch and transport prices) is not in the database. It lives in `src/UI/public/assets/schools.json`, so edit that file to change schools or prices.

`run.sh` reads these environment variables if you need to override the defaults: `SQL_SA_PASSWORD` (only takes effect when the database volume is first created), `SQL_PORT`, `SQL_CONTAINER_NAME`, `SQL_IMAGE`, `SQL_DATABASE` and `API_URL`. It passes the resulting connection string to the API, so a changed port or password doesn't need an `appsettings.json` edit. Its logs (API output, `sqlpackage` output) go to `.run/`.

### 3. Installation & Run

```bash
./run.sh
```

This starts Docker if needed, creates or starts the `azure-sql-dev` container, builds and publishes the database schema, starts the API in the background on `https://localhost:7244`, and then runs the Angular dev server in the foreground on `http://localhost:4203` and opens it in your browser. `Ctrl+C` stops the API and Angular; the database container keeps running. The script is safe to re-run.

To build and test everything without starting any services:

```bash
./build-test.sh
```

That runs `./build.sh`, which builds the .NET solution with warnings treated as errors, the SQL project, and the UI (`npm ci` and the production build). Then it checks the code with `dotnet format --verify-no-changes`, runs the xUnit tests, and runs the Prettier check, ESLint and the Vitest suite for the UI. Pass `--skip-tests` to skip both test steps, or run `./build.sh` to only build, or `./test.sh` to only check and test.

To make the release files:

```bash
./publish.sh
```

That builds everything (no checks or tests: run `./build-test.sh` first), then puts the API, the database schema (`.dacpac`) and the UI with its SSR server in `output/`, and prints how to start them. It deploys nothing. The settings in `output/api/appsettings.json` are for local development: override the connection string with environment variables such as `ConnectionStrings__Docker`.

---

## Database & Migrations

There are no EF migrations. The schema is an SSDT project in `src/DB/ImaloEducation` with five tables: `Scholar`, `ScholarParent`, `ScholarPickupSchedule`, `ScholarAttendance` and `ScholarAuditLog`. `run.sh` builds it into a `.dacpac` and publishes it with `sqlpackage`, which applies only the differences.

Deleting a scholar cascades to their parents, schedule and attendance. `SchoolId` on a scholar is a plain integer that matches `schools.json`; it is not a foreign key.

The container is defined in `compose.yaml`: Microsoft's Azure SQL Database container (public preview, for development only), which runs natively on x64 and ARM64. It replaced Azure SQL Edge, which Microsoft retired in September 2025. Only this computer can connect to it, and its data lives in a named volume, so removing the container doesn't delete the databases. The same `azure-sql-dev` container is shared with the Customer and Employee Management apps; each app has its own database, and `compose.yaml` is identical in all three repos.

To manage it by hand:

```bash
docker compose up -d --wait        # start it, and wait until it's ready
docker compose stop                # stop it; the data stays
docker compose down --volumes      # delete the databases of all three apps and start over
```

---

## API / App Usage

All routes are under `api/scholars`. Swagger UI is at `https://localhost:7244/swagger` in Development, and there's a Postman collection in `src/API/Postman/`.

| Method | Route | Purpose |
|---|---|---|
| POST | `/` | Create a scholar (returns `201`) |
| GET | `/` | List all scholars |
| GET / PUT / DELETE | `/{scholarId}` | Read, update or delete one scholar |
| GET | `/{scholarId}/audit-log` | One scholar's change history |
| GET / DELETE | `/audit-log/all` | Paged global audit log (`pageNumber`, `pageSize`), or clear it |
| GET | `/attendance` | Attendance for every scholar |
| GET / POST / DELETE | `/{scholarId}/attendance` | Read, replace or clear one scholar's attendance |
| GET | `/health` (root) | Liveness check, polled by the UI |

Successful responses return the model directly; errors are RFC 9457 Problem Details, with exception text only in Development.

---

## License & Notes

Personal learning project with no license file.

- There is no authentication. The app is meant to run on a local machine only, with CORS limited to the UI's origin.
- The SQL in `ScholarRepository` has no automated tests, since that would need a real SQL Server. The API tests cover the models, service, controller, endpoint contracts, error responses, startup validation and the layer dependencies.
- More detailed technical notes per layer are in [`ai_docs/`](ai_docs/index.md).
