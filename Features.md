# Features

---

## My Activities dashboard

![my-activities](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/my-activities.png)

The `/athlete/activities` endpoint returns full activity objects with real Strava IDs and real `start_date_local` dates — no approximation. Activities are deduped by Strava ID.

- **Sortable table** — distance, time, stopped time, elevation, avg/max speed, **VAM** (vertical ascent rate in m/h), avg HR, avg power, work in kJ. Power / HR / VAM columns show "—" when the activity doesn't carry that data.
- **Year / month / sport-type filters** — all client-side; the page fetches a single `activities.json` and filters in the browser.
- **Period "bests" strip** — longest ride, most climbing, fastest avg speed, best VAM, most work — recomputed for the current filter selection. The "Longest climb" tile shows the best single continuous climb computed from GPX files; it displays "—" when no GPX data is available for the filtered set.
- **Max speed column (GPX fallback)** — when a record carries no `max_speed` (typical for scrape mode), the render step computes it server-side from the GPX track (distance ÷ time over a ~6 s centred window, same as the detail page card) and caches it in `max-speeds.json`. It is computed once per activity, in batches (`STRAVA_CLIMB_BATCH`, default 50 per run, checkpointed every 10), and discarded automatically if the algorithm version changes; failed results are retried on later runs.
- **Monthly bar charts** — distance, time, and elevation per month for the selected year.

---

## Activity detail page

![activity-detail](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/activity-detail.png)

Once an activity has its cached detail file (`GET /activities/{id}`), its name in the dashboard links to `activity.html?id=<id>`.

**Stat cards:** distance, time, stopped time, pace/speed, elevation gain, **VAM**, climb per km, avg/max HR, avg/max cadence, avg power, **normalized power**, **variability index**, work (kJ), calories, relative effort, temperature + weather icon + feels-like + source badge (`hist` / `fcst` / `device`), wind speed + direction arrow, precipitation, gear name.

Cycling-specific metrics (VAM, power, work) appear only when present. The temperature badge distinguishes device-sensor readings from Open-Meteo historical/forecast values.

Walk and Hike activities show an extra **Steps** card — estimated total steps computed as `avg_cadence × 2 × moving_time` (or `distance ÷ 0.75 m` when there is no step/cadence data), with a tooltip explaining the formula.

**Charts** (each shown only when the activity carries that data):
- Interactive **route map** — Leaflet + OpenStreetMap tiles; needs internet in the viewing browser. On touch devices it uses **cooperative gestures**: a one-finger swipe scrolls the page (and briefly shows a "Use two fingers to move the map" hint overlay) instead of being captured by the map, while two fingers pan and zoom. This keeps the page scrollable past the map, which is especially important in landscape where the map can fill the viewport. On non-touch devices the map pans with a normal mouse drag as before.
- **Per-km splits** bar chart
- **Elevation** profile chart
- **Heart rate** chart
- **Cadence** chart
- **Temperature** chart — device/air temperature (°C) from the GPX track (`<gpxtpx:atemp>` or `<temp>`), on the same distance x-axis as the other charts, with a Min / Avg / Max summary. The **first 3 km are dropped**, because a device temperature sensor starts at the storage (e.g. garage) temperature and only settles to ambient once riding; on rides shorter than 3 km all readings are kept.
- **Heart-rate zones** — six descriptive zones by % of HRmax: Relaxed (<50%), Healthy (50–60%), Fat Burn (60–70%), Aerobic (70–80%), Strength Training (80–90%), Red-line (≥90%), each with time and percentage of the activity spent in it. HRmax is `220 − age` (when `BIRTH_YEAR` is set) or the activity's peak recorded HR.
- **Maximum average heart rate** curve — for GPX activities with recorded HR samples, the best average HR sustained over each window length (5 s … 180 min), shown on its own log-scaled duration axis, separate from the distance-based charts

**Route map extras** — direction chevrons are drawn along the route (constant on-screen spacing, rebuilt on zoom), and a **Hide climbs** button next to **Full route** toggles all climb overlays.

**Climb detection** — when a GPX file is available the route map highlights **every** qualifying continuous climb (blue segment, green start marker, red end marker). A stat card shows the gain/avg-grade/distance and, when more than one climb qualifies, carries ‹ › arrows and an N/M counter to flip between them — opening on the longest. The algorithm is sport-aware: a climb must exceed a minimum elevation gain, minimum horizontal distance (100 m), and a minimum average grade before it qualifies. A drop of more than 30 m from the highest point reached resets the climb window.

![climb detection on map](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/activity-detail-climbing.png)

**Climbing analysis chart** — a dedicated per-climb elevation profile (Magene-style), driven by the same ‹ › switcher as the climb card and map. Its x-axis runs 0 → the selected climb's own distance in km, and the profile is filled by **gradient band**: HC (>12 %, red), Cat1 (9–12 %, orange), Cat2 (6–9 %, yellow), Cat3 (3–6 %, green), Cat4 (0–3 %, blue). Stat tiles above the chart show average gradient, maximum gradient, climb distance, accumulated climb, and the climb's route position (km into the activity). The **currently-selected** climb is redrawn on the route map in those same gradient colours (over a dark casing so the bands stay legible on map tiles), kept in sync with the switcher; the other detected climbs stay plain blue. The map opens zoomed to the shown climb (the **Full route** button zooms back out to the whole ride).

![climbing analysis chart](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/activity-detail-climb-profile.png)

**Gradient distribution** — a donut chart that breaks the **whole activity** (not just the detected climbs) down by gradient band, so you can see at a glance how much of the ride was spent climbing hard versus rolling or descending. It uses the same colours as the climbing-analysis chart, with flat/descending terrain split out as its own slice: HC (>12 %, red), Cat1 (9–12 %, orange), Cat2 (6–9 %, yellow), Cat3 (3–6 %, green), Cat4 (0–3 %, blue), and Other (<0 %, grey). The centre of the donut shows the total distance, and a legend lists the kilometres in each band. The distribution is built from the full GPX track — elevation smoothed into ~100 m blocks so the bands reflect real terrain rather than per-point GPS noise — or, for Strava-API activities that carry only per-km splits, from the splits' distance and elevation change. It appears whenever the activity has elevation data, independent of whether any climb qualified. On desktop it sits next to the climbing analysis (which takes the wider column); on mobile it drops to its own full-width row. Like every other chart on the page, it is computed entirely in the browser — the router does no extra work.

![gradient distribution chart](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/activity-detail-gradient-dist.png)

Default thresholds (all configurable in `/etc/strava-my-activities.conf`):

| Sport | Min gain | Min grade |
| ----- | -------- | --------- |
| Ride  | 25 m     | 3 %       |
| Run   | 5 m      | 2 %       |
| Hike  | 10 m     | 2 %       |
| Walk  | 3 m      | 1 %       |
| Other | 10 m     | 2 %       |

Config keys: `STRAVA_MY_CLIMB_MIN_GAIN_RIDE`, `_RUN`, `_HIKE`, `_WALK`, `_OTHER` (metres); `STRAVA_MY_CLIMB_MIN_DISTANCE` (metres, default 100); `STRAVA_MY_CLIMB_MIN_GRADE_RIDE`, `_RUN`, `_HIKE`, `_WALK`, `_OTHER` (percent); `STRAVA_MY_CLIMB_DESCENT_RESET` (metres, default 30).

**Links:** "Raw JSON" and "Open on Strava" are always shown.

### Weather data

For each activity, temperature (actual + feels-like), wind speed + direction, WMO weather code (rendered as an emoji), and precipitation are fetched from [Open-Meteo](https://open-meteo.com/) using the activity's date and GPS start location.

- The ERA5 archive API is tried first (covers dates up to ~5 days ago); the forecast API is the fallback for very recent activities.
- Device-sensor temperature from Strava is preserved as-is with a "device" badge.
- Both Strava and HealthSync / Magene activities receive weather fields.

---

## Club leaderboard

![club-dashboard](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/club-dashboard.png)

Strava removed the Club Activities API, so the leaderboard reads the same club feed Strava's web app uses, authenticated with your browser session cookie. The feed carries real activity dates and Strava activity IDs; the script accumulates them in a persistent NDJSON store (one store per club).

- **Month / year filter** — defaults to the current month; filter back through full accumulated history.
- **Multiple clubs** — set `STRAVA_CLUB_IDS="123456,789012"` (comma-separated); each club gets its own store and per-club leaderboard JSON; the dashboard lets you switch between them.
- **Ranking** — grouped by athlete, summed distance / time / elevation, ranked by total distance, avg speed in km/h. Athletes are keyed on their **Strava athlete ID** (recovered from the feed or the avatar URL in scrape mode), so two members who share a first name are never merged; grouping falls back to first + last name only when no ID is available. See [Operations → Names are truncated](Operations#names-are-truncated).
- **Edited activities are refreshed** — Strava lets athletes edit an activity after posting it (e.g. corrected elevation). Every run compares the feed with the store by activity ID and updates the stored distance, time, elevation, title and sport of rows that changed. A feed elevation of `0` never overwrites a stored value, and `firstSeen`/athlete fields are left alone. Only activities still visible in the feed (roughly the last 3–4 weeks) are refreshed; older rows stay as stored.
- **Scrape-only** — there is no API mode any more. An old `STRAVA_SOURCE="api"` config line is ignored with a warning in the log.

Each club block contains up to six sections (all reorderable — see [Section reordering](#section-reordering)):

| Section | When shown | Content |
| :------ | :--------- | :------ |
| **Leaderboard table** | always | Ranked athlete list for the selected period |
| **Top 5 year** | year has data | Top 5 athletes by distance for the full selected year, with a proportional bar |
| **Period tiles** | selected period has data | km / activities / elevation / athletes / avg km/h for the month+year filter |
| **Highlights** | period has data | Single-activity bests: fastest (km/h), longest (km), most elevation (m) |
| **This year** | current-year data exists | Running totals for the current calendar year |
| **All-time** | any data exists | Club all-time totals (km, activities, elevation, athletes) |

### Monthly top 3 page

![monthly-top3](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/monthly-top3.png)

`/strava/monthly.html` (linked from the club leaderboard) summarises the podium finishers per club:

- **Podium standings** — top five athletes per club by podium points across the last 12 completed calendar months (3 points for 1st, 2 for 2nd, 1 for 3rd), with stacked points bars. Clubs with fewer than 12 covered months show their first available month and the coverage count.
- **Monthly table** — one row per month with a top-three-by-distance column per club.
- **Year in review** — one card per club for the year chosen in the dropdown (defaults to the latest year with data): total km as a share of Earth's circumference and elevation as multiples of Everest, a 12-bar km-per-month chart, month champions with win counts, milestones (club totals passing 1 000 / 2 500 / 5 000 / 10 000 … km, athletes reaching 1 000 / 2 500 / 5 000 km) and a hall of fame (longest, fastest, highest-climb activity).

Everything is computed in the browser from the club `activities.json`; no extra files or config.

---

## Personal stats

![stats](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/stats.png)

A separate page at `/strava/me/stats.html` (linked from the My Activities header).

- **KPI cards** — total distance, time, elevation, activity count, avg speed for the selected sport + year filter.
- **Annual Goals & Progress** — visible when a specific year and the Ride sport are selected. Set a yearly ride distance target per year; the section shows a progress bar (% done), projected year-end km based on pace so far, and a 12-month mini-bar breakdown. Past months are colour-coded green (target hit) or blue (partial); the current month is orange; future months are grey. Monthly targets are distributed proportionally based on the previous year's per-month distances. Goals are saved through a CGI (`/cgi-bin/ride-goals`) to `ride-goals.json`.
- **Personal records** — shown above the year overview; all-time across the selected sport + year. Records: longest ride (km), longest time, most climbing, fastest avg speed (≥ 20 km rides), max speed (top `max_speed` value across all activities), best VAM (≥ 100 m elevation), most power (W), most energy (kJ), most steps (Walk/Hike — from cadence), best week (km), best month (km and by activity count), longest consecutive-day streak. Each record links to the activity detail page.
- **Top 10 leaderboard** — ranked table (1–10) of your best activities for a chosen metric. A dropdown in the section heading switches between: Distance, Moving time, Elevation, Avg speed (≥ 20 km rides), Max speed, Power (W), Work (kJ), VAM, Longest climb, and Steps (Walk/Hike). Default metric is **Longest climb**. Respects the active sport and year filters. Each row shows date, activity name, metric value, distance, time, and a "View →" link to the activity detail page.
- **Year overview table** — one row per year.
- **Monthly breakdown** — bar chart + table. When a specific past year is selected, **‹ / › navigation buttons** appear to step through months without reopening the year dropdown.
- **Year-over-year km/month heatmap** — all years × all months in a single grid.
- **Sport breakdown** — distance and time per sport type.
- **Day-of-week chart** — average distance per day of week.

All computed client-side from `activities.json`.

---

## Settings (config editor)

(Short guide: [Settings](Settings).) `/strava/me/settings.html` edits `/etc/strava-leaderboard.conf`, `/etc/strava-my-activities.conf` and `/etc/healthsync-activities.conf` from the browser.

- **Generated from the templates.** On every request the `/cgi-bin/config-edit` CGI parses the shipped `config.example`, `config-my.example` and `config-healthsync.example` (installed to `/usr/share/strava-config/`) into a schema — key, section, description (the comment block above the variable), type and default — and merges in the current values. Add a variable to a template and it appears on the page; the page itself never needs editing.
- **Tags in the templates** (optional, in the comment block above a variable, or inline after it): `# @secret` / `# @public` (masked or never masked; without a tag, names containing SECRET, TOKEN, PASSW, COOKIE or API_KEY are treated as secrets), and `# @type: number | bool | date | text | select(a|b|c)` (drives the input control and server-side validation).
- **Secrets** are never sent to the browser by the normal load; they show as "set / not set". Type a new value to replace one, or press 👁 to fetch the current value on demand.
- **Hide sources you don't use.** Each source (club leaderboard, My Activities, HealthSync) has a checkbox. By default a source is shown only if its config differs from the untouched template (all are shown when none does); the choice is remembered in the browser.
- **Safe writes.** Only changed keys are touched; the edit is done in place (comments and inline comments are kept), values are written as `KEY="value"` with backslash, double quote, dollar sign and backtick escaped, so nothing typed is ever executed, the result is checked with `sh -n`, the previous file is kept as `<conf>.bak`, and the file is replaced atomically with mode 600. Keys that are not in the template but exist in the file are listed under "Other". "✕" unsets a variable (comments the line out).
- Saving a credential also deletes the cached session/token derived from the old one (cookie + CSRF cache, Strava `token.json`, Google `gdrive-token.json`), so the next run uses the new value.
- Changes apply on the next sync run; each source has a "Run sync now" button.
- Like the other CGIs there is **no authentication** (private LAN only). Because this page can read and write secrets, don't expose the router's web server to untrusted networks.

---

## Data completeness

A diagnostic page at `/strava/me/data-quality.html` (linked from the My Activities navigation bar).

- **Activity audit** — lists activities that are missing GPS data, heart-rate data, or a cached detail JSON. The issue list can be filtered by type (GPS / heart rate / details); heart-rate-only issues are hidden by default and can be shown with the toggle.
- **Sync health** — shows the timestamp and outcome of the last Strava, HealthSync, and club leaderboard run. Imports that failed, are disabled, have not run in more than 48 hours, or have not reported at all are flagged in amber/red. HealthSync keepalive checks (runs without importing any new activities) do not count as successful activity imports.
- **Sync now** — each source card has a "↻ Sync now" button that POSTs to `/cgi-bin/trigger-sync` (dispatched with `setsid` so the CGI returns immediately). A "↻ Sync all" button fires all three sources at once. While a run is in progress the button polls `*-sync-live.log` (written continuously by the script) and displays a live log. A `*-sync-running` flag file is present during the run and deleted on exit; a background `setInterval` watches for it so cron-triggered runs are also reflected automatically.
- **Email status & send** — an "Email" section is always visible. When `email-monthly-status.json`, `email-weekly-status.json`, or `email-yearly-status.json` are present in `/strava/`, the section shows status cards with the last subject line, recipient and sent counts, and the run log for each mode. A **"Send email now"** card lets you trigger any email type (Monthly / Weekly / Yearly) on demand: select the type, optionally enter an override recipient address (leave blank to send to the configured default recipients), and click Send. The button POSTs JSON to `/cgi-bin/send-email`, which runs the script in the background via `setsid` using `STRAVA_EMAIL_TEST_TO` when an override is given.
- **Cookie management** — when scrape mode is active, a "Session cookie" section shows green / amber / red status for the `_strava4_session` cookie validity for My Activities and/or the club leaderboard. An inline textarea lets you paste a fresh `_strava4_session` value; saving calls `/cgi-bin/update-cookie`, which writes the new value into both My Activities and leaderboard configs and clears the cached session age and CSRF files so the next run re-verifies it. Previously the cookie banner appeared on the My Activities dashboard and the club leaderboard page; it now lives exclusively on this page.
- **Re-auth banner** — a Drive re-authorization banner appears when `drive-status.json` reports a token failure; clicking it opens the OAuth device-flow CGI at `/cgi-bin/drive-auth`.
- Status is read from `strava-sync-status.json`, `healthsync-sync-status.json`, `/strava/leaderboard-sync-status.json`, and (when present) `email-{monthly,weekly,yearly}-status.json` in the web root.
- The page matches the style of all other pages (dark mode, theme toggle, icon header, leaderboard link via HEAD probe).

---

## Activity heatmap

![heatmap](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/heatmap.png)

A full-viewport page at `/strava/me/heatmap.html` (linked from the My Activities header and footer).

- **Leaflet.heat overlay** — all GPS-tracked activities rendered as a heat layer. Routes you ride frequently appear brighter (blue → orange → yellow gradient).
- **Period filter** — Last 3 months (default), Last 30 days, Last 7 days, All time, or individual years built dynamically from your data.
- **Sport-type filter** — defaults to Ride; built dynamically from unique sport types in your data; "All sports" shows everything.
- **City label overlay** — city/town dot labels (from `cities.json`) are rendered on a separate Leaflet pane above the heat layer. `cities.json` must be pre-populated; it is no longer regenerated automatically from Overpass on each run.
- **Dark basemap** — Esri World Dark Gray Base (free, no API key required); falls back to OSM on tile error.
- **Activity + point count** shown in the top bar; map auto-fits to the visible tracks.

`heatmap.json` is generated alongside the other pages on each cron run. Every 10th GPS track point is sampled (~11 m precision) to keep the file small. Generation runs last so the dashboard, stats, and other pages are available immediately. As an optimisation, if no GPX file in the web directory is newer than the existing `heatmap.json` and the heatmap script itself has not changed, regeneration is skipped — `heatmap.html` is always rewritten.

---

## Bike service tracker
![bike-service](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-service.png)
A read/write page at `/strava/me/bike.html`. All other pages are static; this one saves data through a CGI.

### Mileage

Every mileage figure is computed live in the browser from `activities.json`: cumulative distance of outdoor `Ride` activities up to a chosen date. A calendar picker (default: today) lets you pick any date and mileage auto-recomputes instantly. Map a bike to a Strava **gear** and only that bike's rides count; leave it unmapped and all rides are attributed.

### Parts and service history
![bike-modal-service-part](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-modal-service-part.png) ![bike-modal-replace-part](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-modal-replace-part.png)
Each part records the date it was fitted and the bike's mileage at that moment. You can:

- **Service** a part — logs date, current mileage, a free-text note, and an optional service cost.
- **Replace** a part — the old part moves to an **Archived** section with final mileage and calendar duration ("1 year 5 months 2 weeks"); optionally a successor is fitted on the same day with its purchase cost recorded.



### Multiple service types per part
![bike-modal-add-part](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-modal-add-part.png) ![bike-modal-edit-part](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-modal-edit-part.png)
Each part can have one or more named service types — e.g. a chain can have "Clean & Lube" (every 500 km) and "Replace" (every 2 000 km). Each type has its own independent thresholds:

- **km threshold** — distance since last service of that type
- **hours threshold** — riding time since last service
- **calendar-time threshold** — N weeks / months / years (useful for suspension, cables, or time-based intervals regardless of riding distance)

All three thresholds combine: the highest percentage of the three drives the progress bar. Once any type exceeds 100 % its row is highlighted in yellow. Existing single-threshold parts are migrated to a single "Service" type automatically on first load.

### Cost tracking

Each part has an optional **purchase cost** field, and each service record has an optional **service cost** field. When any cost is recorded the bike header shows a **Total cost** summary. When costs span more than one year a collapsible **By year** breakdown appears.

The currency code is set by `STRAVA_MY_CURRENCY` in `/etc/strava-my-activities.conf` (default `PLN`). It is appended to every displayed amount — e.g. `25.00 PLN` or `12.50 EUR`. Costs are stored as plain numbers in `bike-service.json`; changing the currency config only changes the label shown in the browser.

### Multiple bikes and bike comparison

![bike-modal-add-bike](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-modal-add-bike.png) ![bike-modal-edit-bike](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-modal-edit-bike.png)

Track as many bikes as you like; each is a separate tab. The initial bike name is set by `STRAVA_MY_DEFAULT_BIKE_NAME` in the config and is used only as a seed when no bikes are stored yet.

When two or more bikes have any recorded data, a **Bike Statistics** section appears at the bottom of the panel, comparing all bikes side by side in a single table:

| Metric | Description |
| :----- | :---------- |
| Distance | Total km ridden on this bike |
| Ride Time | Total riding hours |
| Elevation | Total metres climbed |
| Avg Ride | Mean distance per ride |
| Services | Total number of service events recorded |
| Current Parts | Number of active (non-archived) parts |

The currently selected bike is highlighted in the table (bold accent color, outline header). The comparison table is the "Bike statistics" section and can be reordered like any other section on the page.

![bike-stats-multi](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-stats-multi.png)

### Service work queue

When at least one part reaches **90 %** of a service interval (the same threshold as the email WARNING tier), a **Service work queue** section appears at the top of the page. It is shown whether or not email alerts are enabled. It lists every service type across all bikes at ≥ 80 %, sorted by urgency (Overdue ≥ 100 %, Upcoming otherwise), plus parts flagged as needing replacement. **View bike** jumps to that bike's tab.

### Email alerts

The **"Email alert when service threshold is reached"** checkbox is always visible in the *Add / Edit part* modal. Tick it for any part you want to be notified about. Emails are only sent when `STRAVA_MY_BIKE_EMAIL` is set in `/etc/strava-my-activities.conf`; until then the checkbox shows a small grey hint `(set STRAVA_MY_BIKE_EMAIL to enable)`.

| Threshold % | Behaviour |
| ----------- | --------- |
| ≥ 90 %      | **WARNING** email — service due soon |
| ≥ 100 %     | **ALERT** email — service overdue; re-sends every 7 days while still overdue |

Each tier fires exactly once per threshold crossing — you won't receive the same warning every day. When a part is serviced and the % drops back below 90 %, the tier resets so you'll be warned again next cycle.

Notification state is tracked in `$STATE_DIR/bike-email-state.json`. Requires `STRAVA_EMAIL_SMTP` and `STRAVA_EMAIL_USER` to be set (same format as the monthly leaderboard email). See [Email Notifications](Email-Notifications) for SMTP setup.

### CGI and data store

The page reads and writes `bike-service.json` through a tiny POSIX-sh CGI installed to `STRAVA_MY_CGI_DIR` (default `/www/cgi-bin`). The CGI is the only writer — daily cron runs that regenerate `bike.html` never touch your data. No auth: open-on-the-LAN, intended for a private home router only.

---

## Section reordering

Every section on the **Personal stats**, **Activity detail**, **Bike service**, and **Club leaderboard** pages can be dragged to a new position.

> **Desktop only.** The drag handle and reset button are hidden on touch/mobile devices. The HTML5 Drag and Drop API does not fire on touch screens, so reordering is unavailable there; the saved order from a desktop visit is still applied on mobile.

### How to reorder

1. Hover over any section heading — a **⠿ drag handle** appears on the left.
2. Click and drag the handle to move the section above or below its neighbours.
3. Release to drop it in place.

The reordered layout is saved in `localStorage` and restored on the next page load.

### Resetting the order

A **↺ Reset section order** button appears above the section list. Clicking it clears the saved order and restores the page to its default layout.

### Sections per page

| Page | Default order | `localStorage` key |
| :--- | :------------ | :----------------- |
| Personal stats | KPI tiles → Annual Goals → Weekly Goals → Records → **Top 10** → Year overview → Monthly chart → Monthly table → Year-over-year heatmap → Sport breakdown → Day-of-week | `ssb-stats-sec` |
| Activity detail | Stat cards → Map → Elevation → Heart rate → Cadence → Power → HR zones → Max avg HR → Splits | `ssb-detail-sec` |
| Bike service | Parts in use → Archived parts → Bike statistics | `ssb-bike-sec` |
| Club leaderboard | Leaderboard table → Top 5 year → Period tiles → Achievements → This year → All-time tiles | `ssb-lb-sec` |

> **Bike service** and **Club leaderboard** sections are conditional — a section only appears (and is reorderable) if data for it exists. Saved order entries for absent sections are silently ignored.

| Stats reordered | Activity detail reordered |
| :-------------: | :-----------------------: |
| ![Stats section reorder](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/stats-section-reorder.png) | ![Detail section reorder](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/detail-section-reorder.png) |

---

## Dark mode

Every page except the heatmap (which is already dark by design) has a **🌙 / ☀️ toggle button** fixed to the top-right corner of the screen.

| Light | Dark |
| :---: | :--: |
| ![My Activities light](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/my-activities.png) | ![My Activities dark](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/my-activities-dark.png) |
| ![Stats light](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/stats.png) | ![Stats dark](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/stats-dark.png) |
| ![Activity detail light](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/activity-detail.png) | ![Activity detail dark](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/activity-detail-dark.png) |
| ![Bike service light](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-service.png) | ![Bike service dark](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/bike-service-dark.png) |
| ![Club leaderboard light](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/club-dashboard.png) | ![Club leaderboard dark](https://raw.githubusercontent.com/raczeja/StatsServiceBook/main/test/screenshots/club-dashboard-dark.png) |

**How it works:**

- The default theme follows the OS `prefers-color-scheme` setting — no configuration needed.
- Clicking the toggle manually overrides the OS preference and stores the choice in `localStorage`, so it persists across page loads and browser restarts.
- The chosen theme is applied immediately via an anti-FOUC inline script in `<head>` — there is no flash of the wrong theme on page load.
- All colours are CSS custom properties; SVG chart fills and strokes use `var(--accent)`, `var(--chart-grid)`, etc., so charts adapt without re-rendering.
- Weather source badges (`.wx-arch`, `.wx-fcst`, `.wx-dev`) have distinct dark-mode palettes that maintain sufficient contrast.

---

## Auto-refresh after a sync

The My Activities dashboard, Stats page and club leaderboard update themselves when a sync finishes — no manual reload.

- The shared `offline.js` sends a `HEAD` request for `activities.json` every 60 s while the tab is visible, and again when you switch back to the tab. It compares `ETag` / `Last-Modified` / `Content-Length` with the previous check (the first check only records the baseline).
- On a change the page refetches `activities.json` and re-renders in place, then shows a "Data updated" toast. Year / month / sport selections (and sort order on the dashboard) are preserved where still valid.
- Coming back online after being offline also triggers a refresh, because the page may have been drawn from the offline cache.
- Not active on the bike page (read/write — unsaved edits must never be overwritten), the activity detail page, heatmap or data-quality page.
- Cost: one tiny HEAD per minute per open tab; nothing runs on the router besides uhttpd.

---

## Data management

### Historical sync

Each run reconciles the activity store against the feed:

- Renamed rides, corrected sport types, recalculated distance/time are updated in place.
- Activities deleted on Strava are pruned from the dashboard (cached detail file removed; changed activities have their detail re-fetched).
- Deletion is conservative — only happens when the run reached the end of the feed, or within the date window actually fetched on a capped run. An empty feed never prunes.
- Set `STRAVA_MY_PRUNE_DELETED=0` to disable deletions (additions and in-place updates still apply).

### Per-activity detail backfill

Beyond the summary feed, each run fetches the full activity object for activities that don't yet have a detail file. Because Strava's read API is rate-limited (100 req / 15 min, 1 000 / day), it fetches at most `STRAVA_MY_DETAIL_MAX_PER_RUN` new files per run (newest first). History backfills gradually; activities Strava reports gone (HTTP 404/410) are recorded in a skip list and not retried.

### Scrape mode — GPX export, cookie health, and health alerts

In scrape mode the script fetches each activity's HTML page and extracts stats from Strava's embedded bootstrap data. It also downloads the GPX export per activity so the Leaflet route map works.

The My Activities dashboard shows a **colour-coded banner** indicating when the `_strava4_session` cookie was last verified and when it will expire (~30 days). Green = fresh, amber = expiring soon, red = expired.

**Walk / Run / Hike detail pages** — per-km splits are computed client-side from the downloaded GPX track (haversine distance + timestamps + elevation + HR + cadence), so these activity types show a pace/speed bar chart instead of "no splits". The steps card shows the **actual device step count** from the scraped page when available; otherwise it falls back to a cadence estimate.

**Health alert emails** — three silent failure conditions in scrape mode now trigger a consolidated alert email (once per day, rate-limited via `$STATE_DIR/scrape-alert.txt`):

| Trigger | Condition |
|---------|-----------|
| Strava layout change | Detail page parse produced no usable data |
| Cookie expired mid-run | Session cookie rejected during detail backfill |
| Normalization failure | `jq` could not parse an activity list page |

The email is sent to `STRAVA_MY_BIKE_EMAIL` (same address used for bike-service alerts). No new config key needed — set that address and both alert types activate.

### HealthSync + Magene dual-source detection

When both a Magene FIT file and a HealthSync watch export cover the same ride (start times within ±10 min, end times within ±5 min), the two records are **merged**:

- Watch record keeps its **heart-rate data** (which the Magene doesn't have).
- Watch record gains the Magene's **wheel-sensor–accurate distance**, speed, cadence, and elevation.
- Merged record carries `dual_source: true` and a `magene_id` back-reference.

For a standalone Magene activity (no matching watch record), distance is extracted directly from the FIT binary's odometer field — wheel-sensor accuracy. Falls back to GPS Haversine if the FIT doesn't contain usable odometer data.

### Changing folders from Settings

Folder options (`*_WEB_DIR`, `*_STATE_DIR`) are typed as paths. Changing one does **not** move existing data; the page warns about it under each path field. After saving, a banner lists each `old → new` change with an **Apply paths** button. It runs `strava-apply-paths` in the background: creates the new folders, fixes the `/www/strava` links, adds the state dirs to `/etc/sysupgrade.conf`, optionally copies the old data (only into an empty new folder; the old folder is never deleted) and optionally runs a sync. The old value is remembered on the router (`<conf>.paths-from`), so the browser cannot choose what gets copied. Reverting the value before applying drops the banner.
