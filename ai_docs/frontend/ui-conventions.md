# UI conventions

Read when: writing any template, CSS, message, service method or state name, or editing a file the sibling apps share.
Last verified: 2026-12-25, ab70bc75

## Naming (same in all three apps)

- **Page state:** `loading` and `loadError` for the data the page itself loads. Actions get their own: `saveError`, `deleteError` (and `loginError` in the siblings; Imalo has no login).
- **Service verbs:** `loadX()` starts a resource the service holds and returns nothing. `getX()` and `fetchX()` return an Observable. Writes are `createX`, `updateX` and `deleteX`, plus `…Silently` variants.
- **Service fields:** private resources end in `Resource`, and the base URL field is `apiUrl`.
- **Lists:** `sortColumn` and `sortDirection` (`'asc' | 'desc'`), with `SORT_LABELS` for the table caption. Bulk selection uses `selectedXIds`, `isSelected`, `toggleSelection`, `allSelected`, `toggleSelectAll` and `bulkActionInProgress`.
- **Page titles and buttons:** "Add scholar" and "Edit scholar"; the edit form's button is "Save changes".

## User feedback (same in all three apps)

- **Success:** a toast, fired by the service in `tap`. Bulk callers use the `…Silently` variants and show one summary toast.
- **Failed action:** an inline `.app-alert` (`role="alert"`), with text from `extractErrorMessage`.
- **Failed page load:** an alert in place of the content.
- **Confirmations:** `ConfirmDialogService.confirm(...)`, never `window.confirm()`.
- **API logging:** `apiLoggerInterceptor` logs API calls to the console, in the browser only. It can be toggled on the About page.

## Styling

- Custom CSS only, with no Bootstrap or Tailwind. Tokens and the `.app-button`, `.app-input`, `.app-table`, `.app-card`, `.page-title`, `.page-toolbar` and `.app-alert` classes are in `styles.css`.
- Spacing uses `gap` and `--space-*` tokens. Buttons and inputs have no margins.
- Every `.app-table` sits in a `.table-scroll` wrapper (`role="region"`, `aria-label`, `tabindex="0"`): it scrolls sideways on narrow screens and carries the table's shadow. Links in table cells use `.table-link`.
- Table alignment (all three apps): text columns left, counts and money right, actions right; only checkbox columns are centered. A school shows as a colored dot (`.school-swatch`) before its name, as on the dashboard, not as a colored cell.
- Motion (same in all three apps; tokens `--duration-*` and `--ease-*`, rules in the Motion section of `styles.css`):
  - cards (`.app-card`) rise in on appearance; sibling cards follow a beat apart;
  - table body rows carry `animate.enter="row-enter"` and `[style.--row-index]="$index"`, so added rows fade in staggered and re-sorted rows keep still;
  - hovered rows, and rows marked `is-selected` for a bulk action, show an accent bar on their left edge;
  - table links grow slightly under the pointer and press in on click; sort buttons and checkboxes press in, and the sort arrow (one `▲`, turned by `.sort-indicator--desc`) pops in and flips;
  - loading placeholders fade in after 0.2 s, so a fast load never flashes one;
  - hover transforms sit in `@media (hover: hover)`, so a tap on a phone does not leave them stuck.
- Display formats: text is sentence case, money uses the `ron` pipe, dates use `longDate`, timestamps use `medium`.
- For orange text, use `--orange-text-color`, because `--orange-main-color` fails contrast on white.
- Accessibility (WCAG 2.2 AA):
  - one `<h1>` per page, focused after navigation;
  - a skip link;
  - `prefers-reduced-motion` is respected.

## Files shared with the sibling apps

The siblings are `../customer-management-system` and `../employee-management-system`. A shared file changes in every app that has it, in the same task; if you may
not edit a sibling, say in your report which copies are now behind.

### Identical in all three apps

Under `src/UI/src/app/`, specs included:

- `app.ts`, `pipes/ron.pipe.ts`, `interfaces/iso-date.ts`, `interfaces/paged-response.ts`;
- `components/charts/`: `time-series-chart`, `donut-chart`, `kpi-tile`, and `ranked-bar-chart` without its CSS (its `.ranked-*` rules are in `styles.css`);
- `components/`: `notification` without its CSS, `confirm-dialog.component.ts`, `page-not-found.component.ts`;
- `services/`: `api-logger.interceptor`, `api-logger.service`, `confirm-dialog.service`, `health.service`, `notification.service`;
- `utils/`: `audit-action-label`, `extract-error-message`, `server-errors`, `chart-scale` (axis math: `niceMax`, `formatTick`), `chart-stats` (banding, month/year
  series, histogram, ranking), `chart-geometry` (monotone smooth curves).

Also `src/UI/src/main.ts` and `server.ts`, the ESLint, Prettier and TypeScript configs in `src/UI/`, and at the repo root `global.json` and `compose.yaml`.

To list what is identical right now, run this in the repo root:
`git ls-files src/UI/src | while read -r f; do cmp -s "$f" "../customer-management-system/$f" && echo "$f"; done`
