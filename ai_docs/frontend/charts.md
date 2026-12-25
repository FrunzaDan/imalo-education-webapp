# Charts page

Read when: changing `/charts`, a chart component, or how attendance rate and revenue are counted.
Last verified: 2026-12-25, ab70bc75

Everything is in `src/UI/src/app/components/charts/`. Changing a shared component changes three apps: see [the list](ui-conventions.md#files-shared-with-the-sibling-apps).

- The charts are hand-built inline SVG/HTML, with no chart library. The pure transforms live in `charts/charts-data.ts` and the shared `utils/chart-stats.ts`, both with specs.
- **Components:** the shared `time-series-chart`, `donut-chart`, `kpi-tile` and `ranked-bar-chart` (identical in the sibling apps), plus Imalo's own `heatmap` (rows × columns of cells, shaded in 5 levels; `showValues` prints the numbers in wide cells) and `bar-chart` (bars with an optional second series, `value2`, stacked on the first and labelled by `series1Label`/`series2Label`; the axis scales to the stacked total; used for boys and girls in each class).
- **Sections:**
  - **At a glance:** a month picker and KPIs for that month: attendance rate (vs the month before), scholars per day and revenue (with 12-month sparklines), lunch take-up (and transport), scholars.
  - **The month, day by day:** scholars present each day, the weekday pattern, what the days included (lunch and/or transport), revenue split, and the eight biggest bills.
  - **The year:** a year picker; an attendance calendar heatmap, revenue by month (with the change on the same months of the year before) and scholars per day by month.
  - **Scholars:** a weekday × pickup-time heatmap (rush hour), scholars by class, boys and girls (donut), boys and girls in each class (`bar-chart`; scholars with no gender declared are left out) and the top eight schools.
- **Definitions:**
  - Attendance rate is present days ÷ (scholars × weekdays so far): days still to come don't count (`elapsedWeekdays`). The dashboard uses the same rule.
  - "Scholars per day" averages only the days anyone came, so holidays and short months compare fairly.
  - Only present days count, and a cost counts only when it is selected. The year's charts stop at the current month instead of drawing zeros.
- **Data:** one `rxResource` + `forkJoin` loads scholars, all attendance and schools.
- **Money:** whole RON through the `ron` pipe (`ron.transform(value, '1.0-0')`), as in the sibling apps.
- **Colors:** `--chartColor1..8` in `styles.css`; each is at least 3:1 against white. The shared components use the siblings' token names, so `styles.css` aliases `--spectrumColor1..4` and `--mutedText` to Imalo colors.
- **Box sizing:** Imalo has no Bootstrap reset, so the shared components set `box-sizing: border-box` where a padded box is sized to 100%.
