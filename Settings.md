# Settings page

`http://<router-ip>/strava/me/settings.html` — edit all configuration from the browser, no SSH or `vi` needed.

`install.sh` creates the config files and writes this page, so it is usable straight after install. It edits `/etc/strava-leaderboard.conf`, `/etc/strava-my-activities.conf` and `/etc/healthsync-activities.conf` in place.

## First-time setup

1. Run `install.sh` ([Installation](Installation)).
2. Open the Settings page and fill in the source(s) you use. Untick the ones you don't (e.g. HealthSync) to hide them.
3. Save, then press **Run sync now** for that source (or wait for cron).

Obtaining the credentials themselves happens outside the router — paste the results into the page:

| Source | Get credentials from |
| ------ | -------------------- |
| Strava API | [Data-Source-Strava-API](Data-Source-Strava-API) |
| Strava scrape / club leaderboard | [Data-Source-Scrape-Mode](Data-Source-Scrape-Mode) |
| HealthSync / Google Drive | [Data-Source-HealthSync](Data-Source-HealthSync) |

## What you can set

Every variable in the shipped templates (`config.example`, `config-my.example`, `config-healthsync.example`, installed to `/usr/share/strava-config/`): credentials, data source, club ids, folders, email/SMTP, bike defaults, thresholds. New template variables appear automatically — the page is generated on each request.

## Behaviour

- **Secrets** are masked ("set / not set"). Type to replace; press 👁 to reveal one value on demand.
- **Safe writes:** only changed keys are touched, comments are kept, values are escaped, the result is checked with `sh -n`, the previous file is kept as `<conf>.bak`, mode stays 600. "✕" unsets a variable.
- Saving a credential clears the cached session/token derived from the old one.
- **Changing folders** (`*_WEB_DIR`, `*_STATE_DIR`) does not move data. After saving, use **Apply paths**: it creates the folders, fixes `/www/strava` links, updates `sysupgrade.conf` and optionally copies old data into an empty new folder (never deletes the old one) and syncs. CLI equivalent: `strava-apply-paths`.
- **No authentication** — private LAN only. The page can read and write secrets; don't expose the router web server to untrusted networks.

More detail (tags, schema, CGI API): [Features](Features#settings-config-editor), [Operations](Operations).
