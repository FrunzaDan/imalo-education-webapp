# Imalo Education Webapp — Project Overview

## What is it?

The Imalo Education Webapp is a back-office tool for **Imalo**, an afterschool program. It covers the day-to-day admin of running the program.

It keeps track of:

- **Scholars** (the children in the program), with their birth date, class, school and gender;
- their **parents**, with names and phone numbers;
- a **weekly pickup schedule**: what time each child is collected on each weekday;
- daily **attendance**: whether the child came, and whether they had lunch and used transport that day;
- what each day **costs**, because lunch and transport are priced per school.

On top of that it has a dashboard for today, a charts page, a history of every change (audit log), CSV export, and a generator for demo data.

It runs on a single computer: a web page in the browser, a server program behind it, and a database.

## Why it exists

The goal is a simple way to see who is in the program, who is still there at any point in the afternoon, and what lunch and transport cost each day. It's also a third full-stack learning project next to the Customer and Employee Management Systems. It shares their conventions but deliberately takes a lighter approach in a few places (no login, inline SQL instead of stored procedures, JSON columns). That way I could compare the trade-offs first hand.

The public-facing website for the program is a separate project: **imalo-education-website**.

---

## The big picture

```
┌──────────────────────┐   HTTPS + JSON     ┌──────────────────────┐   parameterised SQL   ┌──────────────────────┐
│  Angular UI          │ ─────────────────► │  ASP.NET Core API    │ ────────────────────► │  SQL Server          │
│  (what you see)      │ ◄───────────────── │  (the rules)         │ ◄──────────────────── │  (the data)          │
│  localhost:4203      │    no login        │  localhost:7244      │                       │  Docker, port 1433   │
└──────────────────────┘                    └──────────────────────┘                       └──────────────────────┘
          │
          └── reads schools.json (school names, colours, lunch & transport prices)
```

1. **The UI** shows the pages and does most of the number crunching (costs, charts, dashboard).
2. **The API** stores and returns scholars, schedules, attendance and the audit log, and checks the data is valid.
3. **The database** holds everything except the list of schools, which is a static JSON file served with the UI.

---

## The building blocks

### 1. The UI — `src/UI/`

An **Angular 22** single-page application with its own custom CSS (no Bootstrap here).

| Page | What it does |
|---|---|
| Dashboard | Today at a glance: key numbers, today's pickups, upcoming birthdays and recent activity. |
| Scholars | A list with search, sorting, bulk delete and CSV export. |
| Scholar details | Parents, weekly schedule and the scholar's own change history. |
| Add / edit scholar | One form for both, including parents and the weekly pickup times. |
| Pickup time | A Gantt-style chart: days × scholars × 15-minute slots, coloured by school. You can see at a glance who is still there at 16:30 on a Wednesday. |
| Attendance | A monthly grid with every scholar at once. |
| Attendance per scholar | An editable month for one child: present, lunch and transport per day, with the costs filled in from the school's prices. |
| Charts | Monthly and yearly statistics about attendance, revenue and scholars. |
| Audit log | Every change, paged, newest first. |
| About | A switch to log API calls to the console, and a generator that adds 20 demo scholars with schedules and attendance. |

Some details worth knowing:

- **Server-side rendering (SSR):** a small Node/Express server renders the first view, so content appears immediately.
- **Signals and "zoneless":** the UI uses Angular's signals, so only what changed on the page is updated.
- **Hand-made charts:** no charting library. Besides the line, bar and donut charts shared with the sibling apps, Imalo has its own heatmap (for example "rush hour": weekday × pickup time) and a stacked bar chart (boys and girls per class).
- **Schools come from a file**, `src/UI/public/assets/schools.json`, with each school's name, colour, lunch price and transport price. The UI joins it to scholars by `schoolId`.

### 2. The API — `src/API/ImaloEducationApi/`

An **ASP.NET Core Web API** on **.NET 10**, split into four projects:

| Project | Job |
|---|---|
| `WebAPI` | The front door: one controller (`ScholarsController`), error handling, CORS, Swagger, health check. |
| `BusinessLogic` | One small "handler" per action (create scholar, save attendance, get audit log, …), plus the validation rules and the audit logger. |
| `DataAccess` | `ScholarRepository`: all the SQL, written by hand and sent with typed parameters. |
| `Domain` | The shapes of a scholar, a pickup schedule, an attendance record and an audit entry. |

There is also a `Tests` project and a **Postman** collection in `src/API/Postman/`.

### 3. The database — `src/DB/ImaloEducation/`

A **SQL Server** database defined as an SSDT project.

| Table | Holds |
|---|---|
| `Scholar` | Name, birth date, gender, class (grade) and school id. |
| `ScholarParent` | Mother and/or father: name and phone number. |
| `ScholarPickupSchedule` | One row per scholar, with the whole week stored as JSON. |
| `ScholarAttendance` | One row per scholar, with all their attendance days stored as JSON. |
| `ScholarAuditLog` | Who changed which scholar, how, and when. |

Deleting a scholar automatically deletes their parents, schedule and attendance (cascade), so nothing is left behind. The audit log is the exception: it isn't linked to the scholar, so the history stays.

---

## How the pieces talk to each other

### The API endpoints

Everything lives under `/api/scholars`:

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/` | Create a scholar |
| `GET` | `/` | List all scholars |
| `GET` / `PUT` / `DELETE` | `/{scholarId}` | Read, update or delete one scholar |
| `GET` | `/{scholarId}/audit-log` | One scholar's history |
| `GET` / `DELETE` | `/audit-log/all` | The paged global history, or clear it |
| `GET` | `/attendance` | Attendance for everyone |
| `GET` / `POST` / `DELETE` | `/{scholarId}/attendance` | Read, replace or clear one scholar's attendance |
| `GET` | `/health` | "Is the API up?" — polled by the UI |

### What goes over the wire

- **Format:** JSON, with camelCase names (`scholarId`, `birthDate`, …).
- **Successful responses** return the data directly, with no wrapper.
- **Errors** use the standard "Problem Details" format (RFC 9457), so the UI always finds the message in the same place.

What the data looks like:

```jsonc
// A pickup schedule — one time per weekday, or null
{ "monday": "15:30", "tuesday": "16:00", "wednesday": null, "thursday": "15:30", "friday": "14:00" }

// One attendance day
{ "date": "2026-10-07", "present": true, "lunchSelected": true, "transportSelected": false,
  "lunchCost": 15, "transportCost": 0 }
```

### A typical request: saving a month of attendance

```
Attendance-per-scholar page
   • you tick present / lunch / transport for each day
   • costs are filled in from the school's prices in schools.json
                  │
                  ▼
POST /api/scholars/{id}/attendance   (the scholar's whole attendance list)
                  │
                  ▼
ScholarsController — checks the rules:
   • no date twice
   • no lunch or transport on a day the child wasn't there
                  │
                  ▼
SaveAttendanceHandler ──► ScholarRepository
   • updates the row, or inserts it if it's the first time, in one locked step
                  │
                  ▼
204 No Content ──► the UI shows a "saved" message
```

---

## Packages and tools, and why they're used

### UI

| Package | Why |
|---|---|
| `@angular/*` (core, router, forms, common) | The framework, routing, and Signal Forms for the scholar and attendance forms. |
| `@angular/ssr`, `@angular/platform-server`, `express` | Server-side rendering. |
| `rxjs` | Combining several HTTP calls when a page needs more than one thing. |
| `vitest`, `jsdom` | Unit tests in Node with a simulated browser. |
| `eslint`, `angular-eslint`, `prettier` | Code style and formatting. |

### API

| Package | Why |
|---|---|
| `Microsoft.Data.SqlClient` | Connects to SQL Server and runs the hand-written SQL. |
| `Microsoft.AspNetCore.OpenApi`, `Swashbuckle.AspNetCore.SwaggerUI` | API description and a Swagger page for trying calls. |
| `Microsoft.Extensions.Options` / `Logging` / `DependencyInjection` | Settings, logging and wiring. |
| `xunit.v3`, `Moq`, `Microsoft.AspNetCore.Mvc.Testing`, `NetArchTest.Rules` | Unit tests, fakes, in-memory API tests, and a check on the project boundaries. |

### Database and tooling

| Tool | Why |
|---|---|
| **Azure SQL Database container** (Docker) | Microsoft's SQL engine for local development. Runs natively on Apple Silicon Macs, Windows (WSL2) and Linux. In public preview. |
| **SSDT / `Microsoft.Build.Sql`** | The schema as `.sql` files in source control. |
| **`sqlpackage`** | Publishes the schema, applying only the differences. |

---

## Setting it up (for future me)

### What you need installed

- .NET 10 SDK (pinned in `global.json`)
- Node.js 22, 24 or 26 with npm
- Docker Desktop
- A trusted dev certificate: `run.sh` sets it up the first time (or run `dotnet dev-certs https --trust` once)

### Run everything

```bash
./run.sh
```

It starts Docker and the `azure-sql-dev` container, builds and publishes the database, starts the API on `https://localhost:7244`, then starts the UI on `http://localhost:4203` and opens the browser. `Ctrl+C` stops the API and the UI; the database keeps running. It's safe to run again.

There is no login: the app opens straight on the dashboard. To have something to look at, go to **About** and generate demo data.

### Build and test without starting anything

```bash
./build.sh             # build only
./build-test.sh        # build, check and test; --skip-tests leaves out the tests
./test.sh              # check and test only, compiling just what changed
./publish.sh           # builds, then makes the release files in output/
```

### Useful addresses

| What | Where |
|---|---|
| UI | `http://localhost:4203` |
| API | `https://localhost:7244` |
| Swagger | `https://localhost:7244/swagger` |
| Database | `localhost,1433`, database `ImaloEducation`, user `sa` |
| Logs from `run.sh` | `.run/` |

### Where to change things

| To change… | Look in… |
|---|---|
| Schools, their colours and prices | `src/UI/public/assets/schools.json` |
| API settings (connection strings, CORS) | `src/API/ImaloEducationApi/ImaloEducation.WebAPI/appsettings.json` |
| The API address the UI calls | `src/UI/src/environments/environment.ts` |
| Tables | `src/DB/ImaloEducation/Tables/` |
| The SQL the API runs | `ScholarRepository` in `ImaloEducation.DataAccess` |

---

## Decisions and why I made them

- **No login, on purpose.** The app runs on one local machine for one person. A login would add work and no real protection. The API only accepts browser calls from the UI's own address (CORS).
- **Schools in a JSON file, not a table.** There are only a handful of schools and they rarely change. Editing one file is simpler than building admin pages for them. That's also why a scholar's `schoolId` is a plain number and not a database link.
- **Schedules and attendance as JSON columns.** A week of pickup times or a list of attendance days is always read and saved as one piece, never queried day by day in SQL. Storing it as one JSON value keeps the database small and the saves simple. The API still checks the exact shape with typed C# models, and the database checks that the value is valid JSON.
- **Inline SQL instead of stored procedures.** The sibling apps use stored procedures for everything. Here I tried the other way, with the SQL in the repository, always parameterised and typed, to compare the two approaches.
- **Saving attendance replaces the whole list.** The UI sends the scholar's complete attendance, and the API swaps it in one locked step. That avoids partial updates and makes the save idempotent: sending the same thing twice gives the same result.
- **Costs are worked out in the UI.** The prices live in `schools.json`, which the UI already has, so it fills in each day's lunch and transport cost when you tick the boxes.
- **Same conventions as the siblings.** Naming, data types, the error format, logging, the database connection and a set of shared UI files (notifications, confirm dialog, chart components) are kept identical across the three apps.

---

## Interesting bits

- **The pickup Gantt chart** turns the weekly schedule into a picture of the afternoon, so you can see the "rush hour" without reading a table.
- **The attendance rate** only counts weekdays that have already happened, so it isn't dragged down by days still to come. "Scholars per day" averages only days when someone came, so holidays and short months compare fairly.
- **Only scholar changes are audit-logged** (created, edited, deleted). Attendance saves are frequent and routine, so they aren't.
- **Dates are handled as plain calendar dates.** A `YYYY-MM-DD` value is never passed through JavaScript's `new Date(...)`, which reads it as UTC and can shift it by a day. A small helper (`parseDateOnly`) reads it instead.
- **The dashboard** also shows upcoming birthdays alongside today's pickups and recent activity.

## Glossary

| Term | Meaning |
|---|---|
| Scholar | A child in the afterschool program. |
| School | Where the scholar goes to school in the morning; defined in `schools.json`. |
| Pickup schedule | The time a scholar is collected on each weekday (`HH:mm`), or none. |
| Attendance record | One day: present or not, lunch and transport chosen or not, and their costs. |
| Audit log | The history of changes to scholars. |

For deeper per-layer notes see [`ai_docs/`](../ai_docs/index.md), and for the full architecture write-up see [`ARCHITECTURE_AND_DESIGN.md`](../ARCHITECTURE_AND_DESIGN.md).
