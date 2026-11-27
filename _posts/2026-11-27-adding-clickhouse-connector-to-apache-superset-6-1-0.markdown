---
layout: post
title: "Adding the ClickHouse Connector to Apache Superset 6.1.0 (Docker, .env-local)"
date: 2026-11-27 00:00:00 +0900
author: "@meenzoon"
categories: superset clickhouse
---

## Introduction

The official Superset 6.1.0 Docker images do not ship a ClickHouse driver. This post shows how to install it by adding one line to `docker/.env-local`.

The Superset docs say the Docker images include little to no database driver support, so you add the drivers you need. The recommended ClickHouse driver is `clickhouse-connect`, and the 6.1.0 ClickHouse engine spec requires `clickhouse-connect>=0.13.0`.

Pick one of three paths depending on where you are.

| Situation | Method | Survives container re-creation |
| --- | --- | --- |
| Before the first `docker compose up` | Method 1: `.env-local` + wrapper script | Yes |
| Already running, need it right now | Method 2-A: install with `docker exec` | No |
| Already running, keeping it long term | Method 2-B: add the Method 1 files, then `up -d` | Yes |

Reference setup: Superset 6.1.0 (git tag `6.1.0`, image `apache/superset:6.1.0-dev`), `docker-compose-image-tag.yml`, and clickhouse-connect 0.15.1 (latest at the time of writing).

## Environment and key files

The repo's `docker/` folder is mounted into the containers at `/app/docker`. `docker/.env` and `docker/.env-local` are passed as environment variables to the db container and every Superset container.

| File | Role | git |
| --- | --- | --- |
| `docker/.env` | Default environment variables. Leave it unchanged | Tracked |
| `docker/.env-local` | Loaded after `.env` and overrides its values. Skipped if missing | Ignored |
| `docker/requirements-local.txt` | Installed by `docker-bootstrap.sh` with `uv pip install -r` at container start | Ignored |
| `docker/bootstrap-local.sh` (created in this post) | Installs the packages from `.env-local`, then runs the original command | Ignored (`docker/*local*` rule) |
| `docker-compose.override.yml` (created in this post) | Swaps each service's `command` for the wrapper | Ignored |

Four facts worth knowing before you start:

- In 6.1.0, `docker-bootstrap.sh` only reads `requirements-local.txt`. It cannot install packages from `.env-local` values, so a small wrapper script is needed.
- `.env-local` sets container environment variables. Compose does not read it to substitute `${TAG}` in the compose file, so export `TAG` in your shell.
- The image's Python environment is `/app/.venv`, created by uv, and it has no pip. Always install packages with `uv pip install`.
- The official docs recommend `-dev` image tags for docker compose. They include the Postgres driver for the metadata database.

## Method 1: Add it via .env-local before the first run

Create three files before the first start. After that, the app, worker and beat containers install the drivers listed in `.env-local` every time they start.

### Step 1. Clone the 6.1.0 repo

The `docker/` scripts mounted into the containers must match the image version, so clone the release tag.

```bash
git clone --depth=1 --branch 6.1.0 https://github.com/apache/superset.git
cd superset
```

### Step 2. Create docker/.env-local

The driver is set with a single `SUPERSET_EXTRA_PIP_PACKAGES` line. Separate multiple packages with spaces.

```bash
# docker/.env-local
# Extra Python packages to install in the Superset containers (space-separated)
SUPERSET_EXTRA_PIP_PACKAGES="clickhouse-connect>=0.13.0,<1.0"

# (Optional) skip the example dashboards to speed up initialization
# SUPERSET_LOAD_EXAMPLES=no
```

The version range matches the clickhouse extra in the 6.1.0 `pyproject.toml` (`>=0.13.0, <1.0`). Quoting the value is fine: Compose strips the quotes before passing it on.

### Step 3. Create docker/bootstrap-local.sh

This script installs the packages and then runs the original command (`docker-bootstrap.sh`) unchanged. If the variable is empty, it skips the install.

```bash
#!/usr/bin/env bash
# docker/bootstrap-local.sh
# Install SUPERSET_EXTRA_PIP_PACKAGES from .env-local, then run the original command.
set -eo pipefail

if [ -n "${SUPERSET_EXTRA_PIP_PACKAGES:-}" ]; then
  echo "Installing extra packages from .env-local: ${SUPERSET_EXTRA_PIP_PACKAGES}"
  set -f  # keep [ ] in package names from expanding to file names
  # shellcheck disable=SC2086  # unquoted on purpose so spaces split into separate packages
  uv pip install ${SUPERSET_EXTRA_PIP_PACKAGES}
  set +f
fi

exec "$@"
```

Make it executable.

```bash
chmod +x docker/bootstrap-local.sh
```

### Step 4. Create docker-compose.override.yml (repo root)

Only the `command` of three services changes, so they go through the wrapper first. The trailing arguments are the original 6.1.0 commands.

```yaml
# docker-compose.override.yml
services:
  superset:
    command: ["/app/docker/bootstrap-local.sh", "/app/docker/docker-bootstrap.sh", "app-gunicorn"]
  superset-worker:
    command: ["/app/docker/bootstrap-local.sh", "/app/docker/docker-bootstrap.sh", "worker"]
  superset-worker-beat:
    command: ["/app/docker/bootstrap-local.sh", "/app/docker/docker-bootstrap.sh", "beat"]
```

`superset-init` never connects to ClickHouse, so it is left out. If you use the development `docker-compose.yml`, change the last argument of the `superset` service to `app`.

### Step 5. Start it

With `-f`, Compose no longer loads the override file automatically, so pass both files.

```bash
export TAG=6.1.0-dev

# (Optional) confirm the merged config uses the wrapper
docker compose -f docker-compose-image-tag.yml -f docker-compose.override.yml config | grep -A2 "command:"

docker compose -f docker-compose-image-tag.yml -f docker-compose.override.yml up -d
```

If typing `-f` twice gets old, set `export COMPOSE_FILE=docker-compose-image-tag.yml:docker-compose.override.yml` and just run `docker compose up -d`.

### Step 6. Verify the install

```bash
docker logs superset_app 2>&1 | grep "Installing extra packages"
docker exec superset_app python -c "import importlib.metadata as m; print(m.version('clickhouse-connect'))"
docker exec superset_worker python -c "import importlib.metadata as m; print(m.version('clickhouse-connect'))"
```

If both containers print a version such as `0.15.1`, you are done.

### Alternative: the official requirements-local.txt approach

If you don't need the package list in `.env-local`, the official approach is simpler. It is one file, with no wrapper or override, and it installs into every Superset container, including init.

```bash
echo "clickhouse-connect>=0.13.0,<1.0" >> docker/requirements-local.txt
export TAG=6.1.0-dev
docker compose -f docker-compose-image-tag.yml up -d
```

## Method 2: Add it to containers that are already running

On a running stack, `docker exec` installs the driver so you can use it right away (2-A). It disappears when the containers are re-created, so for a stack you keep, continue with 2-B.

### 2-A. Install now with docker exec (temporary)

The app and worker send queries to ClickHouse, so they must have the driver; beat gets it for consistency. Use `uv pip`, not `pip`, so the package lands in `/app/.venv`.

```bash
for c in superset_app superset_worker superset_worker_beat; do
  docker exec "$c" uv pip install "clickhouse-connect>=0.13.0,<1.0"
done

docker restart superset_app superset_worker superset_worker_beat
```

`docker restart` restarts the same containers, so the driver stays. It is gone after `docker compose down` and `up`, an image update, or any config change that re-creates the containers.

### 2-B. Make it permanent with .env-local

1. Create the files from Method 1, Steps 2 to 4 (`docker/.env-local`, `docker/bootstrap-local.sh` + `chmod +x`, `docker-compose.override.yml`).
2. To avoid reloading the examples, add `SUPERSET_LOAD_EXAMPLES=no` to `.env-local`. The init container runs again during this step.
3. Run `up -d` again with the same `TAG` as before, this time including the override.

```bash
export TAG=6.1.0-dev   # same value as the first run
docker compose -f docker-compose-image-tag.yml -f docker-compose.override.yml up -d
```

Compose re-creates only the services whose config changed. That means app, worker and beat (new `command`) plus init and db (they read `.env-local`).

Metadata such as dashboards, charts and users lives in the `db_home` volume, so it is kept. Do not use `docker compose down -v`, which deletes the volumes too. The rebuild steps in `docker/README.md` include `-v`, so following them as written wipes your data.

Finally, verify with the commands from Method 1, Step 6.

## Connect ClickHouse in the Superset UI

Once the driver is installed, ClickHouse shows up in the list of supported databases. Superset builds that list from the installed SQLAlchemy drivers, so if it is missing, the driver is missing.

1. Log in at `http://localhost:8088` (default account `admin` / `admin`).
2. Click **Settings → Database Connections → + Database** in the top right.
3. Choose **ClickHouse** from the list.
4. Enter Host, Port, Database name, Username and Password, and turn on SSL if you use TLS.
5. Click **Connect** to save.

To use a URI instead, switch the dialog to SQLAlchemy URI entry and use the formats below. The dialect name is `clickhousedb`.

| Where ClickHouse runs | Example SQLAlchemy URI |
| --- | --- |
| A `clickhouse` container on the same Docker network | `clickhousedb://default:<password>@clickhouse:8123/default` |
| The host machine running Docker | `clickhousedb://default:<password>@host.docker.internal:8123/default` |
| ClickHouse Cloud or another TLS server | `clickhousedb://<user>:<password>@<host>:8443/default?secure=true` |

clickhouse-connect talks to the HTTP interface. Use port 8123 for plain HTTP and 8443 for TLS, not the native protocol port 9000. Also remember that `localhost` inside a container is the Superset container itself.

## Troubleshooting

Most problems come down to one of two things: the driver went to the wrong place, or the override was not applied.

| Symptom | Cause | Fix |
| --- | --- | --- |
| ClickHouse is missing from the supported list, or `Could not load database driver for: ...` | That container has no driver | Check app and worker separately with the Method 1, Step 6 commands |
| Installed, but the import fails | `pip install` put it in the system Python (`/app/.venv` has no pip) | Reinstall with `uv pip install` |
| The driver disappears after a restart | Only 2-A was done and the container was re-created | Persist it in `.env-local` with 2-B |
| `permission denied: /app/docker/bootstrap-local.sh` | Script is not executable | `chmod +x docker/bootstrap-local.sh` |
| No `Installing extra packages` line in the logs | Missing `-f docker-compose.override.yml`, or a typo in the variable name | Check `command` and `SUPERSET_EXTRA_PIP_PACKAGES` with `docker compose ... config` |
| `TAG` is set in `.env-local`, but the `latest-dev` image starts | Compose does not use `.env-local` for compose-file substitution | `export TAG=6.1.0-dev` in your shell |
| `Connection refused` on Test Connection | Using `localhost` or port 9000 | Use a reachable host name and port 8123 or 8443 |
| `host.docker.internal` does not resolve on Linux | Docker Engine on Linux does not provide that name by default | Add `extra_hosts: ["host.docker.internal:host-gateway"]` to superset and worker in the override |
| Only async queries or alerts and reports fail | The worker has no driver | Confirm the worker has it installed too |

## Wrap-up

In short: put `SUPERSET_EXTRA_PIP_PACKAGES` in `.env-local` and create the wrapper and override once. After that, changing or adding drivers is a one-line edit to `.env-local` followed by `up -d`.

The docker compose setup is officially not meant for production. For production, the recommended path is a custom image built from `apache/superset:6.1.0` with the driver installed via `uv pip install` ([Docker Builds docs](https://github.com/apache/superset/blob/6.1.0/docs/admin_docs/installation/docker-builds.mdx)).

## References

- [Apache Superset 6.1.0 release](https://github.com/apache/superset/releases/tag/6.1.0)
- [docker/README.md (6.1.0)](https://github.com/apache/superset/blob/6.1.0/docker/README.md): `.env-local` and `requirements-local.txt`
- [docker/docker-bootstrap.sh (6.1.0)](https://github.com/apache/superset/blob/6.1.0/docker/docker-bootstrap.sh): package install logic at container start
- [docker-compose-image-tag.yml (6.1.0)](https://github.com/apache/superset/blob/6.1.0/docker-compose-image-tag.yml): per-service `command` and `env_file`
- [Docker Compose installation docs (6.1.0)](https://github.com/apache/superset/blob/6.1.0/docs/admin_docs/installation/docker-compose.mdx): `-dev` tag recommendation
- [superset/db\_engine\_specs/clickhouse.py (6.1.0)](https://github.com/apache/superset/blob/6.1.0/superset/db_engine_specs/clickhouse.py): ClickHouse engine spec and driver version
- [apache/superset tags on Docker Hub](https://hub.docker.com/r/apache/superset/tags): `6.1.0`, `6.1.0-dev`
- [Connect Superset to ClickHouse (ClickHouse docs)](https://clickhouse.com/docs/integrations/superset): ports 8123/8443
- [clickhouse-connect (PyPI)](https://pypi.org/project/clickhouse-connect/)
