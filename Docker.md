# Docker

StatsServiceBook is available as a pre-built Docker image on Docker Hub at
[`jraczek/statsservicebook`](https://hub.docker.com/r/jraczek/statsservicebook).
The image bundles all three data-source pipelines (Strava API, Strava scrape
mode, HealthSync/Google Drive) under **crond + lighttpd** on Alpine Linux.
Start the container, open the Settings page to enter your credentials, and the pages are live on port 8080 (mapped to 80 inside the container).

## Prerequisites

- Docker ≥ 20 or Podman ≥ 4
- Credentials for your chosen data source (Strava API / scrape / HealthSync) — you paste them into the Settings page; see the data-source guides

---

## Quick start (Settings page, no config file)

### 1. Start the container

```sh
# Docker
docker run -d --name statsservicebook \
  -p 8080:80 \
  -v statsservicebook_data:/data \
  -e TZ=Europe/Warsaw \
  -e RUN_ON_START=1 \
  jraczek/statsservicebook:latest \
  && echo "Started. Open http://localhost:8080/strava/me/settings.html"

# Podman (same command; rootless cannot bind port 80 anyway)
podman run -d --name statsservicebook \
  -p 8080:80 \
  -v statsservicebook_data:/data \
  -e TZ=Europe/Warsaw \
  -e RUN_ON_START=1 \
  docker.io/jraczek/statsservicebook:latest \
  && echo "Started. Open http://localhost:8080/strava/me/settings.html"

# Compose (docker compose or podman compose, uses the repo docker-compose.yml)
docker compose up -d && echo "Started. Open http://localhost:8080/strava/me/settings.html"
```

On first start the entrypoint creates the three config files in the volume
(`/data/config/`) from the Docker templates and writes the Settings page.
Until the first sync, `/strava/me/` redirects to the Settings page.

### 2. Configure on the Settings page

Open **http://localhost:8080/strava/me/settings.html** (use port 80 instead if you
mapped `-p 80:80`). Fill in the source(s) you use and save:

| Source | Required fields |
|--------|----------------|
| Strava API | `STRAVA_CLIENT_ID`, `STRAVA_CLIENT_SECRET`, `STRAVA_REFRESH_TOKEN` |
| Strava scrape | `STRAVA_MY_SOURCE=scrape`, `STRAVA_SESSION_COOKIE` |
| HealthSync | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN`, `DRIVE_FOLDER_ID` |
| Club leaderboard | `STRAVA_SESSION_COOKIE`, `STRAVA_CLUB_IDS` |

Settings are stored in the `/data` volume and survive restarts and image upgrades.
A source whose credentials are still empty is skipped quietly. Leave the folder
options (`*_WEB_DIR`, `*_STATE_DIR`) at their `/data` defaults — the **Apply paths**
button is meant for the router.

### 3. Run the first sync

```sh
docker exec statsservicebook ssb-run my          # or: leaderboard | healthsync
```

Otherwise it runs at the next cron time (and at every container start with
`RUN_ON_START=1`). Then open **http://localhost:8080/strava/me/**. For Podman replace
`docker` with `podman`.

### Advanced: mount a ready-made config instead

Copy a template from `docker/`, fill it in and bind-mount it read-only:

```sh
cp docker/strava-my-activities.conf.example my-activities.conf
docker run ... -v "$(pwd)/my-activities.conf:/etc/strava-my-activities.conf:ro" ...
```

A mounted file is copied over the volume copy at **every start**, so it overrides
whatever was saved on the Settings page — don't mount a file if you want to edit
in the browser.

---

## Configuration

### Config files

| Live file (in the volume) | Template | Purpose |
|------------|----------|---------|
| `/data/config/strava-my-activities.conf` | `docker/strava-my-activities.conf.example` | My Activities (Strava API or scrape) |
| `/data/config/strava-leaderboard.conf` | `docker/strava-leaderboard.conf.example` | Club leaderboard |
| `/data/config/healthsync-activities.conf` | `docker/healthsync-activities.conf.example` | HealthSync / Google Drive |

All three are created on first start and edited on the Settings page. Cron and
`RUN_ON_START` go through `ssb-run`, which runs only the sources that have
credentials filled in.

### Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `TZ` | (UTC) | Timezone for cron scheduling and log timestamps |
| `RUN_ON_START` | `0` | Set to `1` to sync every configured source once at container start |
| `CRON_LEADERBOARD` | `50 23 * * *` | Cron schedule for `strava-leaderboard` |
| `CRON_MY_ACTIVITIES` | `55 23 * * *` | Cron schedule for `strava-my-activities` |
| `CRON_HEALTHSYNC` | `55 23 * * *` | Cron schedule for `healthsync-activities` |

### Persistent data volume

The container writes all state (configs in `/data/config`, OAuth token cache, activity NDJSON store,
per-activity detail JSON, bike-service data) to `/data`. Mount this as a
named volume or host directory so data survives container restarts:

```yaml
volumes:
  - statsservicebook_data:/data   # named volume (docker compose)
  # or:
  - /opt/statsservicebook:/data   # host directory
```

The web output (`/www/strava/`) is regenerated on every cron run from the
state in `/data` — it does not need to be persisted separately.

---

## docker-compose.yml reference

The repo includes a ready-to-use `docker-compose.yml` (also works with `podman compose`).
No config mount is needed — configure on the Settings page. The commented mounts are
the optional advanced setup:

```yaml
services:
  statsservicebook:
    image: jraczek/statsservicebook:latest
    ports:
      - "8080:80"
    environment:
      TZ: Europe/Warsaw
      RUN_ON_START: "1"
    volumes:
      - statsservicebook_data:/data
      # - ./my-activities.conf:/etc/strava-my-activities.conf:ro
      # - ./leaderboard.conf:/etc/strava-leaderboard.conf:ro
      # - ./healthsync.conf:/etc/healthsync-activities.conf:ro
    restart: unless-stopped

volumes:
  statsservicebook_data:
```

---

## Running scripts on demand

```sh
# Run a single script now (inside the running container):
docker exec statsservicebook ssb-run my           # skips if not configured
docker exec statsservicebook ssb-run healthsync
docker exec statsservicebook ssb-run leaderboard
# or call a script directly: docker exec statsservicebook strava-my-activities
```

---

## Viewing logs

```sh
# Container startup + first-run output:
docker logs statsservicebook

# Cron job output (written by entrypoint to /var/log/ inside container):
docker exec statsservicebook tail -f /var/log/strava-my-activities.log
docker exec statsservicebook tail -f /var/log/healthsync-activities.log
docker exec statsservicebook tail -f /var/log/strava-leaderboard.log
```

---

## Image tags

| Tag | Meaning |
|-----|---------|
| `latest` | Latest release from the `main` branch |
| `v1.2.3` | Specific release tag |
| `1.2` | Latest patch for a minor version |

Images are built for **linux/amd64**, **linux/arm64**, and **linux/arm/v7**
(Raspberry Pi), so the same tag works on all three architectures.

---

## Building locally

```sh
docker build -t statsservicebook .
docker run -d --name statsservicebook \
  -p 8080:80 \
  -v "$(pwd)/my-activities.conf:/etc/strava-my-activities.conf:ro" \
  -v statsservicebook_data:/data \
  -e TZ=Europe/Warsaw \
  -e RUN_ON_START=1 \
  statsservicebook
```

---

## Publishing a new release (maintainers)

The GitHub Actions workflow `.github/workflows/docker-publish.yml` builds and
pushes to Docker Hub automatically:

```sh
# Tag the release and push — the workflow handles the rest:
git tag v1.2.3
git push origin v1.2.3
```

Required repository secrets:
- `DOCKERHUB_USERNAME` — Docker Hub username (`ocaramba`)
- `DOCKERHUB_TOKEN` — Docker Hub access token (generate at hub.docker.com → Account settings → Security)

The workflow also supports manual dispatch from the GitHub Actions UI to push
`latest` without tagging.

---

## Differences from the OpenWrt install

| Aspect | OpenWrt router | Docker |
|--------|---------------|--------|
| Web server | uhttpd (built-in) | lighttpd (in image) |
| Scheduler | OpenWrt cron | BusyBox crond (in image) |
| State storage | `/mnt/sda5/...` (USB) | `/data` volume |
| Port | 80 (served by router) | configurable (`-p HOST:80`) |
| Config | SSH to `/etc/*.conf` or the Settings page | Settings page (stored in `/data/config`) or bind-mount |

The shell scripts themselves are identical — the image ships the same POSIX sh
scripts that run on the router.
