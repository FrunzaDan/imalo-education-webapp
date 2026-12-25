# Frontend app

Read when: adding a page, route, service or form, or changing data loading, attendance editing, dates or SSR.
Last verified: 2026-12-25, ab70bc75

The Angular 22 app under `src/UI/`: zoneless, standalone components, signals, SSR, no login. Naming, feedback and styles: [ui-conventions](ui-conventions.md). Charts: [charts](charts.md).

## Where things go

- `src/environments/environment.ts` — `apiUrl` (`https://localhost:7244`), `phoneNumberRegex`.
- `src/app/app.config.ts`, `app.config.server.ts`, `app.routes.ts`, `app.routes.server.ts`, `app.ts` (the shell).
- `src/app/services/`: `scholar`, `school`, `attendance`, `audit-log`, `global-audit-log`, `sorting`, `csv-export`, and the shared helpers. `src/app/components/`: one folder per page or widget.
- `src/app/interfaces/`: mirrors of the API's JSON, written by hand.
- `src/app/utils/`: `weekday-dates.ts` (date helpers, `parseDateOnly`, `DEFAULT_MONTH`), `contrast-color.ts`, `gender-label.ts`, `random-scholar.ts` (the About page's
  test-data generator), and the shared helpers.
- `src/app/constants/week-days.ts` — `WEEK_DAYS` and the `WeekDay` type.
- `public/assets/schools.json` — school data. `SchoolService` loads it once (`shareReplay`) and returns `[]` if it fails.

## Config

- **Zoneless:** there's no `zone.js` and no zoneless provider; zoneless change detection is the Angular default.
- `app.config.ts` sets up:
  - `provideBrowserGlobalErrorListeners()`;
  - the router, with component input binding, in-memory scrolling (scroll to top, anchors), `canceledNavigationResolution: 'computed'` and view transitions (initial one skipped);
  - `AppTitleStrategy` as the `TitleStrategy`;
  - hydration with event replay and no incremental hydration;
  - `provideHttpClient(withFetch(), withInterceptors([apiLoggerInterceptor]))`.
- **Render modes:** `create-scholar` and `about` are prerendered; everything else renders on the server per request.
- Every route is lazy and has a `title` (" · Imalo Education Webapp").

## Routes

| Route | Component |
|---|---|
| `/` → `/dashboard` | `dashboard` (KPIs, today's pickups, upcoming birthdays, recent activity) |
| `/scholars` | `scholar-list` (client-side search, sort, bulk delete, CSV) |
| `/scholars/:scholarId` | `scholar-details` (parents, schedule, delete, audit trail — latest 10, then "…" to show the rest) |
| `/create-scholar`, `/scholars/update/:scholarId` | `scholar-form` (one component for add and edit) |
| `/pickup-time` | `gantt-chart` (days × scholars × 15-min slots, colored by school) |
| `/attendance` | `attendance` (monthly grid for every scholar) |
| `/attendance/:scholarId` | `attendance-per-scholar` (editable month) |
| `/charts` | `charts` (KPI band, month, year and scholar charts) |
| `/audit-log` | `global-audit-log` |
| `/about` | `about` (API-logging toggle, 20-scholar test-data generator) |
| `**` | `page-not-found` |

## Data loading

- **Every read is a resource.** `subscribe()` is only for one-off actions such as save, delete and export.
- **Pages** load with `rxResource({ stream: () => forkJoin({...}) })`:
  - values are `computed`s guarded by `hasValue()`;
  - `loading` is `isLoading`;
  - `loadError` comes from `extractErrorMessage`.
- **`scholar-list`:**
  - `loading` is the first load only, so a reload keeps the table on screen;
  - `selectedScholarIds` is a `linkedSignal` that clears whenever the rows reload;
  - a bulk delete calls `data.reload()`;
  - the sort signals survive the reload.
- **`attendance-per-scholar`:**
  - one `rxResource` keyed on `scholarId` loads the scholar, then (with `switchMap`) its attendance;
  - a second `rxResource` loads the school;
  - a failed load shows an alert, never an empty grid. Saving replaces the whole list, so saving over a failed load would erase data.
- **`scholar-details` and `scholar-form`:** use `rxResource` keyed on the route id. The form's model is a `linkedSignal` over the loaded scholar.
- **`AuditLogService` and `GlobalAuditLogService`:**
  - built on `httpResource`, keyed on a signal;
  - a newer request cancels the older one;
  - a `linkedSignal` keeps the last page on screen while the next loads.
- **Health banner:** `HealthService` polls `/health` every 15 s, in the browser only.

## Forms (Signal Forms)

- `form()`, `[formField]` and `[formRoot]`. There is no Reactive Forms and no `ngModel`.
- **Scholar form:** `scholar-form.ts` holds `ScholarFormModel`, `scholarFormSchema`, `toFormModel` and `toScholar`.
- **Attendance grid:** `attendance-form.ts` holds the attendance form.
  - `days` is a `linkedSignal`, so unsaved edits survive a month change.
  - Lunch and Transport are disabled unless Present is checked. Unchecking Present clears both.
  - "Both" is a plain checkbox that sets both fields.
- **Unsaved changes:** `unsavedChangesGuard` plus `beforeunload` on the scholar form and on the per-scholar attendance page.

## Gotchas

- The app is zoneless, so any state the template reads must be a signal.
- `value()` throws while a resource is in error. Guard reads with `hasValue()`.
- **Dates:**
  - Parse `'YYYY-MM-DD'` with `parseDateOnly`, never `new Date(...)`, which reads it as UTC and can shift a day.
  - Month pickers default to `DEFAULT_MONTH` (`'2026-09'`).
- **Signal Forms:**
  - native controls update on the `input` event;
  - build API payloads field by field, because array items carry a hidden symbol-keyed property.
- **SSR response size:** `app.config.server.ts` raises the SSR fetch limit to 10 MB. `GET /attendance` outgrew the default 1 MB.
- **Gantt chart:** its `cellsByKey` must stay a `computed`, for performance.
