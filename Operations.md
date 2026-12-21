# Operations

## File and URL reference

| What | Where |
| ---- | ----- |
| **Club leaderboard dashboard** | `http://<router-ip>/strava/` |
| **Club activities JSON** | `http://<router-ip>/strava/activities.json` |
| **Per-club all-time JSON** | `http://<router-ip>/strava/leaderboard_<clubid>.json` |
| **Club activity store** | `$STRAVA_STATE_DIR/activities_<clubid>.ndjson` |
| **Dated leaderboard snapshots** | `$STRAVA_STATE_DIR/snapshots/YYYYMMDD_<clubid>.json` |
| **Club token state** | `$STRAVA_STATE_DIR/token.json` (chmod 600) |
| **Club leaderboard log** | `/var/log/strava-leaderboard.log` |
| **My Activities dashboard** | `http://<router-ip>/strava/me/` |
| **Activity detail page** | `http://<router-ip>/strava/me/activity.html?id=<id>` |
| **Personal stats summary** | `http://<router-ip>/strava/me/stats.html` |
| **Activity heatmap** | `http://<router-ip>/strava/me/heatmap.html` |
| **Heatmap GPS data** | `http://<router-ip>/strava/me/heatmap.json` (sampled track points) |
| **Heatmap city labels** | `http://<router-ip>/strava/me/cities.json` (generated from Overpass API each run) |
| **Bike service tracker** | `http://<router-ip>/strava/me/bike.html` |
| **Bike service CGI (read/write)** | `http://<router-ip>/cgi-bin/bike-service` |
| **Bike service data store** | `$STRAVA_MY_BIKE_DATA` (default `$STRAVA_MY_STATE_DIR/bike-service.json`) |
| **Annual goals CGI (read/write)** | `http://<router-ip>/cgi-bin/ride-goals` |
| **Settings page** | `http://<router-ip>/strava/me/settings.html` (see [Settings](Settings)) |
| **Config editor CGI (read/write)** | `http://<router-ip>/cgi-bin/config-edit` (GET: schema + values, secrets masked; `?reveal=KEY&file=ID`: one value; POST JSON `{file,set,unset}`; `file` is `leaderboard`, `my` or `healthsync`) |
| **Send email CGI** | `http://<router-ip>/cgi-bin/send-email` (POST JSON `{type, email_to?}` — triggers email in background; `email_to` overrides recipients) |
| **Annual goals data store** | `$STRAVA_MY_GOALS_DATA` / `$HEALTHSYNC_GOALS_DATA` (default `$STATE_DIR/ride-goals.json`) |
| **My activities JSON** | `http://<router-ip>/strava/me/activities.json` |
| **Per-activity detail JSON** | `$STRAVA_MY_DETAIL_DIR/<id>.json` (default `…/strava/me/details/`) |
| **My activity store** | `$STRAVA_MY_STATE_DIR/activities.ndjson` |
| **Detail backfill skip list** | `$STRAVA_MY_STATE_DIR/detail-skip.txt` |
| **GPX max-speed cache** | `$STRAVA_MY_STATE_DIR/max-speeds.json` (+ `max-speeds.sig`; delete to force a recompute) |
| **My activities token state** | `$STRAVA_MY_STATE_DIR/token.json` (chmod 600) |
| **My activities log** | `/var/log/strava-my-activities.log` |
| **HealthSync Drive auth status** | `$HEALTHSYNC_WEB_DIR/drive-status.json` (`ok:true` / `ok:false`) |
| **HealthSync re-auth CGI** | `http://<router-ip>/cgi-bin/drive-auth` (non-functional — device flow blocked for Drive scopes; use OAuth Playground + SSH instead) |
| **HealthSync log** | `/var/log/healthsync-activities.log` |

Note: on this project's router the state directories are under `/mnt/sda5/` (USB persistent storage, not flash overlay).

---

## Scripts installed to `/usr/bin/`

| Script | Type | Purpose |
| ------ | ---- | ------- |
| `strava-leaderboard` | executable (0755) | Club leaderboard main script |
| `strava-my-activities` | executable (0755) | My Activities main script |
| `healthsync-activities` | executable (0755) | HealthSync / Google Drive main script |
| `strava-cron-guard` | executable (0755) | Cron wrapper with retry + alert |
| `strava-email-monthly` | executable (0755) | Monthly summary email |
| `strava-email-weekly` | executable (0755) | Weekly summary email |
| `strava-lib.sh` | sourced (0644) | Shared library: token refresh, weather, curl retry |
| `strava-my-html-dashboard.sh` | sourced (0644) | Renders `index.html` |
| `strava-my-html-detail.sh` | sourced (0644) | Renders `activity.html` |
| `strava-my-html-bike.sh` | sourced (0644) | Renders `bike.html` + installs bike CGIs |
| `strava-my-html-stats.sh` | sourced (0644) | Renders `stats.html` |
| `strava-my-html-heatmap.sh` | sourced (0644) | Renders `heatmap.html` + generates `heatmap.json` |
| `strava-my-feed-api.sh` | sourced (0644) | Strava API feed pagination |
| `strava-my-feed-scrape.sh` | sourced (0644) | Strava scrape feed pagination + normalization |
| `strava-my-detail-backfill.sh` | sourced (0644) | Per-activity detail JSON backfill |
| `strava-my-bike-alert.sh` | sourced (0644) | Bike-service threshold email alerts |
| `strava-render-pages.sh` | sourced (0644) | Shared wrapper: sources dashboard+detail+bike+stats (used by both `strava-my-activities` and `healthsync-activities`) |
| `strava-leaderboard-html.sh` | sourced (0644) | Club leaderboard `index.html` heredoc |
| `healthsync-fit-import.sh` | sourced (0644) | Magene FIT processing + dual-source merge |

---

## Cron self-healing

Every nightly cron job is wrapped by `/usr/bin/strava-cron-guard`. In addition to sending alert emails on failure, the guard now provides two automatic recovery layers:

### 1. Network pre-flight check

Before running the script the guard pings `STRAVA_NET_CHECK_HOST` (default `1.1.1.1`). If the host is unreachable (e.g. the ISP modem is re-connecting) the guard waits, polling every `STRAVA_NET_CHECK_INTERVAL` seconds (default 15 s), for up to `STRAVA_NET_CHECK_WAIT` seconds (default 120 s = 2 min).

- If the network comes up within that window the script runs normally; the recovered delay is logged to syslog.
- If the network is still offline after `STRAVA_NET_CHECK_WAIT` seconds the guard logs `ERROR: … skipped — no network after 120s` to syslog and exits cleanly. **No alert email is sent** for a pure network-absence abort, to avoid alarm-fatigue when the ISP is simply slow to reconnect.

The check uses a bare IP address so DNS is not required for the pre-flight itself.

### 2. Automatic retry on failure

If the script exits non-zero the guard re-runs it up to `STRAVA_CRON_RETRIES` times (default 2), waiting `STRAVA_CRON_RETRY_DELAY` seconds (default 300 s = 5 min) between attempts.

- Each failed attempt is logged to syslog: `WARNING: … failed (exit N) — retry 1/2 in 300s`
- The alert email is sent only after **all** attempts have failed.
- The email subject includes the total attempt count: `[strava-cron] strava-leaderboard failed after 3 attempt(s) (exit 1)`.

### Config knobs (in `/etc/strava-leaderboard.conf`)

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `STRAVA_NET_CHECK_HOST` | `1.1.1.1` | IP to ping for connectivity check |
| `STRAVA_NET_CHECK_WAIT` | `120` | Max seconds to wait for network |
| `STRAVA_NET_CHECK_INTERVAL` | `15` | Seconds between connectivity polls |
| `STRAVA_CRON_RETRIES` | `2` | Retries after the first attempt (0 = no retry) |
| `STRAVA_CRON_RETRY_DELAY` | `300` | Seconds between retries |

All five knobs are optional and commented out in `config.example`; the defaults are used when they are absent.

---

## Limitations and notes

### Dates

The club leaderboard uses real activity dates from the Strava club feed (converted to your local calendar day via `STRAVA_TZ`). Activities that were stored by the old API mode keep their original first-seen dates.

### The store grows over time

Each club leaderboard store (`activities_<clubid>.ndjson`) is append-only and never pruned (only per-club `snapshots/` are capped by `STRAVA_KEEP_SNAPSHOTS`). The My Activities store is instead reconciled with the feed each run, so it reflects edits and deletions and can shrink.

For a club the store stays small for years, but it is the one file to watch if flash is very tight — keep `STRAVA_STATE_DIR` on roomy persistent storage.

### Names are truncated

Strava truncates last names to an initial in the club feed (e.g. `John D.`). Athletes are grouped by their **Strava athlete ID** whenever it is known, so two people who share a first name are never merged. In scrape mode the ID comes from the feed (`athleteId` on each activity) or is parsed from the avatar URL (`.../pictures/athletes/<id>/...`); it is stored as `athlete_id` on each row and backfilled onto older rows on each run. Only when no ID is available (API mode, or legacy rows whose avatar is Strava's default placeholder) does grouping fall back to `firstname|lastname`. Activities are still deduped by a content signature of the names plus the activity's shape — so two genuinely identical activities by the same person collapse into one.

The script also tries to recover full surnames for display, from other entries and from the club's leaderboard endpoint, but it does so **conservatively**: it only fills a blank surname or extends a matching initial (`K.` → full surname), never overwrites one surname with a different one, and — now that identity is keyed on the athlete ID — never copies a surname from one athlete ID onto a row with a different ID. Once it sees that a first name maps to two different full surnames it also stops auto-filling that first name for id-less rows. This keeps two athletes who share a first name from being merged — at the cost that a brand-new activity whose surname Strava hides may show as just the first name until it can be resolved. To force a surname, add it to `name-overrides.json` in `STRAVA_STATE_DIR`, keyed by first name (`{"Adrian":"Kowalski"}`) or, when two athletes share a first name, by athlete id (`{"id:12345678":"Kowalski"}` — the id key wins over the first-name key). The name/id healing passes run only when the store changed (or once per day), so edits to this file are picked up on the next run.

### Indoor / zero-distance activities are excluded

The club leaderboard ranks by distance, so activities the feed reports with no distance (indoor cycling, yoga, weights, …) are dropped and never counted. Activities with impossible distances, a zero moving time paired with a non-zero distance, or impossible average speeds (all signs of a feed stat mis-parse) are dropped too. See [Data-Source-Scrape-Mode → How stats are parsed](Data-Source-Scrape-Mode#how-stats-are-parsed-and-what-gets-dropped).

These checks run in two places: they filter **new** feed entries on the way into the store, and a **retroactive sanity-purge** re-applies them to every row already in `activities_<clubid>.ndjson` on each run. So a bad row written by an older parser (for example an indoor ride whose `1h 40m` time stat was once read as `140 km`) is removed automatically on the next `strava-leaderboard` run — no manual editing needed. The run log notes it: `club <id>: purged N implausible stored entries (zero-time/over-speed/over-distance)`.

### Rate limits

Strava allows 100 requests / 15 min, 1000 / day for a standard (non-premium) API app. A daily cron run uses a handful of requests — well within limits.

### Persistent storage

Keep `STRAVA_STATE_DIR` off `/tmp` and `/var` — both are RAM (tmpfs) on OpenWrt and are cleared on reboot. The default `/usr/lib/...` lives in the overlay and survives reboots, but for larger datasets or USB drives point the config variables accordingly.

### TLS

`ca-bundle` is required so `curl` can verify `strava.com`. This is installed by `install.sh` automatically.

### Don't run both data-source scripts simultaneously

`strava-my-activities.sh` and `healthsync-activities.sh` have separate NDJSON stores (different state directories), so there is no storage duplication. However, both write to the same web directory (`/www/strava/me`) by default — whichever runs last overwrites `activities.json` and all HTML. The dashboard ends up showing only that source's activities.

To run both side-by-side you would need to point them at different web directories and serve at different URLs. In practice: run `strava-my-activities` while you still have API access, then switch cron to `healthsync-activities` when it ends. See [Switching-Data-Sources](Switching-Data-Sources) for migration steps.

### CGI must be served

The bike page saves through `/cgi-bin/bike-service`. uhttpd serves `/www/cgi-bin` as CGI out of the box and `install.sh` ensures it (`uci set uhttpd.main.cgi_prefix=/cgi-bin`). If you only `scp` the script instead of running the installer, confirm with `uci get uhttpd.main.cgi_prefix` (should print `/cgi-bin`).

| Apply paths helper | `/usr/bin/strava-apply-paths` (no args = reconcile links/state dirs/sysupgrade.conf; `--job leaderboard\|my\|healthsync [--copy] [--sync]`); log `/tmp/strava-apply-paths.log`; status `GET /cgi-bin/config-edit?apply_status=1`; POST `{action:"apply",file,copy,sync}` |
