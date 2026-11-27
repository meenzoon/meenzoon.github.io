---
layout: post
title:  "Apache Superset 6.1.0에서 ClickHouse 커넥터 추가하기 (Docker, .env-local)"
date: 2026-11-27 00:00:00 +0900
author: "@meenzoon"
categories: superset clickhouse
---

> **요약**
> Apache Superset 6.1.0의 공식 Docker 이미지에서 ClickHouse에 연결하려면 `clickhouse-connect` 드라이버를 추가로 설치해야 합니다.
> **`docker/.env-local`에 패키지를 지정하고 시작 스크립트를 설정**해 두면, Superset 컨테이너가 시작될 때마다 드라이버가 설치됩니다.
> 이미 실행 중이라면 `docker exec`로 바로 설치해 볼 수 있습니다. 컨테이너를 다시 만들어도 드라이버가 필요하다면 `.env-local` 방식으로 설정해 두세요.

---

## 1. 어떤 드라이버가 필요한가

Superset의 공식 Docker 이미지에는 기본으로 제공되는 데이터베이스 드라이버가 적어서, 연결하려는 데이터베이스에 맞게 드라이버를 설치해야 합니다. ClickHouse에는 **`clickhouse-connect`**를 권장하며, Superset 6.1.0의 ClickHouse 엔진은 `clickhouse-connect>=0.13.0`을 요구합니다.

Superset을 처음 띄우는지, 이미 실행 중인지에 따라 설치 방법을 고르면 됩니다.

| 상황 | 설치 방법 | 컨테이너를 다시 만들어도 유지되나 |
| --- | --- | --- |
| 처음 `docker compose up`을 실행하기 전 | 방법 1. `.env-local`과 래퍼 스크립트 설정 | 유지됨 |
| 실행 중인 컨테이너에 바로 설치할 때 | 방법 2-A. `docker exec`로 임시 설치 | 유지되지 않음 |
| 실행 중인 구성에 계속 적용할 때 | 방법 2-B. 방법 1의 설정 파일을 추가하고 `up -d` 실행 | 유지됨 |

이 글은 Superset Git 태그 `6.1.0`, Docker 이미지 `apache/superset:6.1.0-dev`, Compose 파일 `docker-compose-image-tag.yml`을 기준으로 설명합니다. 드라이버 버전은 글을 쓸 당시 최신이었던 `clickhouse-connect` 0.15.1을 예로 듭니다.

---

## 2. 설치 전에 확인할 파일

저장소의 `docker/` 디렉터리는 컨테이너 안의 `/app/docker`에 마운트됩니다. Compose는 `docker/.env`와 `docker/.env-local`에 있는 값을 DB와 모든 Superset 컨테이너에 환경 변수로 전달합니다.

| 파일 | 역할 | Git 추적 |
| --- | --- | --- |
| `docker/.env` | 기본 환경 변수 파일입니다. 그대로 둡니다. | 추적 |
| `docker/.env-local` | `.env` 뒤에 읽혀 같은 이름의 값을 덮어씁니다. 파일이 없으면 건너뜁니다. | 제외 |
| `docker/requirements-local.txt` | 컨테이너가 시작될 때 `docker-bootstrap.sh`가 `uv pip install -r`로 목록의 패키지를 설치합니다. | 제외 |
| `docker/bootstrap-local.sh` | 이번에 추가할 파일입니다. `.env-local`에 지정한 패키지를 설치한 뒤 기존 시작 명령을 실행합니다. | 제외 (`docker/*local*` 규칙) |
| `docker-compose.override.yml` | 이번에 추가할 파일입니다. 각 서비스의 `command`에 래퍼 스크립트를 적용합니다. | 제외 |

설치 전에 알아 둘 점은 네 가지입니다.

- 6.1.0의 `docker-bootstrap.sh`는 추가 패키지 목록을 `requirements-local.txt`에서 읽습니다. `.env-local`에 적은 목록을 설치하려면 래퍼 스크립트가 필요합니다.
- `.env-local`은 컨테이너 환경 변수를 설정하는 파일입니다. Compose 파일의 `${TAG}`에 넣을 값은 셸에서 `export TAG=6.1.0-dev`로 지정합니다.
- 이미지의 Python 가상 환경 `/app/.venv`는 `uv`로 만들었으며 기본 `pip` 실행 파일이 없습니다. 패키지는 `uv pip install`로 설치합니다.
- Superset 공식 문서는 Compose에서 메타데이터 DB용 PostgreSQL 드라이버가 들어 있는 `-dev` 이미지 태그를 권장합니다.

---

## 3. 설치 방법

### 방법 1. 처음 실행하기 전에 `.env-local`로 설정하기

처음 실행하기 전에 설정 파일 세 개를 만들어 둡니다. 이후에는 앱, 워커, beat 컨테이너가 시작될 때마다 `.env-local`에 지정한 드라이버를 설치합니다.

#### 1단계. Superset 6.1.0 저장소 복제

컨테이너에 마운트할 `docker/` 스크립트가 이미지 버전과 맞아야 하므로, `6.1.0` 릴리스 태그를 복제합니다.

```bash
git clone --depth=1 --branch 6.1.0 https://github.com/apache/superset.git
cd superset
```

#### 2단계. `docker/.env-local` 만들기

`SUPERSET_EXTRA_PIP_PACKAGES`에 설치할 드라이버를 적습니다. 여러 패키지를 지정할 때는 공백으로 구분합니다.

```bash
# docker/.env-local
# Extra Python packages to install in the Superset containers (space-separated)
SUPERSET_EXTRA_PIP_PACKAGES="clickhouse-connect>=0.13.0,<1.0"

# (Optional) skip the example dashboards to speed up initialization
# SUPERSET_LOAD_EXAMPLES=no
```

버전 범위는 6.1.0의 `pyproject.toml`에 정의된 `clickhouse` 추가 의존성(`>=0.13.0, <1.0`)과 같습니다. 예제처럼 따옴표를 쓰면 Compose가 따옴표를 제거하고 값을 전달합니다.

#### 3단계. `docker/bootstrap-local.sh` 만들기

이 스크립트는 추가 패키지를 설치한 뒤 기존 시작 명령인 `docker-bootstrap.sh`를 실행합니다. 환경 변수가 비어 있으면 설치를 건너뜁니다.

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

스크립트에 실행 권한을 줍니다.

```bash
chmod +x docker/bootstrap-local.sh
```

#### 4단계. 저장소 루트에 `docker-compose.override.yml` 만들기

세 서비스의 `command`를 바꿔 래퍼 스크립트부터 실행하도록 합니다. 뒤에 붙는 인자는 6.1.0에서 각 서비스가 원래 사용하던 명령입니다.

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

`superset-init`은 초기화만 담당하므로 이 설정은 앱, 워커, beat 서비스에 적용합니다. 개발용 `docker-compose.yml`을 사용한다면 `superset` 서비스의 마지막 인자를 `app`으로 바꿉니다.

#### 5단계. Superset 실행하기

`-f`를 사용하면 Compose는 지정한 파일만 읽습니다. 이미지 태그용 파일과 오버라이드 파일을 모두 넘깁니다.

```bash
export TAG=6.1.0-dev

# (Optional) confirm the merged config uses the wrapper
docker compose -f docker-compose-image-tag.yml -f docker-compose.override.yml config | grep -A2 "command:"

docker compose -f docker-compose-image-tag.yml -f docker-compose.override.yml up -d
```

두 파일을 매번 지정하는 대신 `export COMPOSE_FILE=docker-compose-image-tag.yml:docker-compose.override.yml`을 설정해 두고 `docker compose up -d`를 실행해도 됩니다.

#### 6단계. 드라이버 설치 확인하기

```bash
docker logs superset_app 2>&1 | grep "Installing extra packages"
docker exec superset_app python -c "import importlib.metadata as m; print(m.version('clickhouse-connect'))"
docker exec superset_worker python -c "import importlib.metadata as m; print(m.version('clickhouse-connect'))"
```

앱과 워커 컨테이너에서 모두 `0.15.1` 같은 버전 번호가 나오면 설치된 것입니다.

### 방법 2-A. 실행 중인 컨테이너에 `docker exec`로 임시 설치하기

실행 중인 환경에서 바로 연결을 테스트할 때 쓸 수 있는 방법입니다. ClickHouse에 쿼리를 보내는 앱과 워커에는 드라이버가 필요합니다. 여기서는 세 컨테이너의 구성을 맞추기 위해 beat에도 설치합니다. `uv pip install`을 실행하면 패키지가 `/app/.venv`에 설치됩니다.

```bash
for c in superset_app superset_worker superset_worker_beat; do
  docker exec "$c" uv pip install "clickhouse-connect>=0.13.0,<1.0"
done

docker restart superset_app superset_worker superset_worker_beat
```

`docker restart`는 같은 컨테이너를 다시 시작하므로 드라이버가 유지됩니다. `docker compose down` 후 `up`을 실행하거나 이미지 또는 설정 변경으로 컨테이너가 다시 만들어지면 드라이버가 사라집니다. 계속 사용할 환경이라면 방법 2-B를 적용하세요.

### 방법 2-B. 실행 중인 구성에 `.env-local` 적용하기

1. 방법 1의 2~4단계에 따라 `docker/.env-local`, `docker/bootstrap-local.sh`, `docker-compose.override.yml`을 만듭니다. 스크립트에 `chmod +x`로 실행 권한을 줍니다.
2. 이 과정에서 초기화 컨테이너도 다시 실행됩니다. 예제 대시보드를 다시 불러오지 않으려면 `.env-local`에 `SUPERSET_LOAD_EXAMPLES=no`를 넣습니다.
3. 처음 실행했을 때와 같은 `TAG`를 사용하고, 이번에는 오버라이드 파일도 넘겨 `up -d`를 실행합니다.

```bash
export TAG=6.1.0-dev   # same value as the first run
docker compose -f docker-compose-image-tag.yml -f docker-compose.override.yml up -d
```

Compose는 설정이 달라진 서비스를 다시 만듭니다. 이 경우 `command`가 바뀐 앱, 워커, beat 외에도 `.env-local`을 읽는 초기화 서비스와 DB가 해당합니다.

대시보드, 차트, 사용자 정보 같은 메타데이터는 `db_home` 볼륨에 남습니다. 다만 `docker/README.md`의 재빌드 절차에 나오는 **`docker compose down -v`를 실행하면 볼륨과 메타데이터가 삭제됩니다.**

마지막으로 방법 1의 6단계에 있는 명령으로 설치를 확인합니다.

### 다른 방법. `requirements-local.txt` 사용하기

패키지 목록을 `.env-local`에 둘 필요가 없다면 공식 문서대로 `docker/requirements-local.txt`에 드라이버를 추가하면 됩니다. 파일 하나로 초기화 컨테이너를 포함한 모든 Superset 컨테이너에 설치할 수 있습니다.

```bash
echo "clickhouse-connect>=0.13.0,<1.0" >> docker/requirements-local.txt
export TAG=6.1.0-dev
docker compose -f docker-compose-image-tag.yml up -d
```

---

## 4. Superset에서 ClickHouse 연결하기

Superset은 설치된 SQLAlchemy 드라이버를 기준으로 연결 가능한 데이터베이스 목록을 만듭니다. 설치가 끝나면 목록에 **ClickHouse**가 표시됩니다.

1. `http://localhost:8088`에 로그인합니다. 기본 사용자 이름과 비밀번호는 둘 다 `admin`입니다.
2. 오른쪽 위에서 **Settings → Database Connections → + Database**를 누릅니다.
3. 목록에서 **ClickHouse**를 선택합니다.
4. 호스트, 포트, 데이터베이스 이름, 사용자 이름, 비밀번호를 입력합니다. TLS를 사용한다면 SSL 옵션을 켭니다.
5. **Connect**를 눌러 저장합니다.

URI를 사용하려면 연결 화면에서 SQLAlchemy URI 입력 방식으로 전환합니다. URI는 `clickhousedb://`로 시작합니다.

| ClickHouse가 실행되는 위치 | SQLAlchemy URI 예시 |
| --- | --- |
| 같은 Docker 네트워크의 `clickhouse` 컨테이너 | `clickhousedb://default:<password>@clickhouse:8123/default` |
| Docker가 실행 중인 호스트 | `clickhousedb://default:<password>@host.docker.internal:8123/default` |
| ClickHouse Cloud 또는 TLS를 사용하는 서버 | `clickhousedb://<user>:<password>@<host>:8443/default?secure=true` |

`clickhouse-connect`는 HTTP 인터페이스를 사용합니다. 일반 HTTP는 **8123**, TLS를 쓸 때는 **8443** 포트로 연결합니다. 9000번은 ClickHouse 네이티브 프로토콜용 포트입니다. Superset 컨테이너에서 `localhost`는 Superset 컨테이너 자신을 가리킵니다.

---

## 5. 문제가 생기면

ClickHouse가 목록에 보이지 않으면 먼저 앱과 워커 컨테이너에 각각 드라이버가 설치됐는지 확인합니다. 시작할 때 자동으로 설치하도록 설정했다면 병합된 Compose 설정의 `command`도 확인해 보세요.

| 증상 | 원인 | 해결 방법 |
| --- | --- | --- |
| ClickHouse가 목록에 없거나 `Could not load database driver for: ...`가 표시됨 | 해당 컨테이너에 드라이버가 없음 | 방법 1의 6단계에 따라 앱과 워커를 각각 확인합니다. |
| 설치했는데 Python에서 불러오지 못함 | `pip install`로 시스템 Python에 설치됨 | `uv pip install`로 다시 설치합니다. |
| 컨테이너를 다시 띄웠더니 드라이버가 사라짐 | 방법 2-A로 설치한 뒤 컨테이너가 다시 만들어짐 | 방법 2-B의 `.env-local` 설정을 적용합니다. |
| `permission denied: /app/docker/bootstrap-local.sh`가 표시됨 | 스크립트에 실행 권한이 없음 | `chmod +x docker/bootstrap-local.sh`를 실행합니다. |
| 로그에 `Installing extra packages`가 없음 | `-f docker-compose.override.yml`을 빠뜨렸거나 환경 변수 이름에 오타가 있음 | `docker compose ... config`로 `command`와 `SUPERSET_EXTRA_PIP_PACKAGES`를 확인합니다. |
| `.env-local`에 `TAG`를 넣었는데 `latest-dev` 이미지가 실행됨 | `TAG`를 컨테이너 환경에만 설정함 | 셸에서 `export TAG=6.1.0-dev`를 실행합니다. |
| 연결 테스트에서 `Connection refused`가 표시됨 | `localhost` 또는 9000번 포트를 사용함 | 연결 가능한 호스트 이름과 8123번 또는 8443번 포트를 사용합니다. |
| Linux에서 `host.docker.internal`을 찾지 못함 | Linux용 Docker Engine의 기본 설정에 해당 호스트 이름이 없음 | 오버라이드 파일의 `superset`과 `superset-worker` 서비스에 `extra_hosts: ["host.docker.internal:host-gateway"]`를 추가합니다. |
| 비동기 쿼리나 알림 및 보고서만 실패함 | 워커에 드라이버가 없음 | 워커 컨테이너에도 드라이버가 설치됐는지 확인합니다. |

---

## 6. 마치며

래퍼 스크립트와 오버라이드 파일을 한 번 만들어 두면, 이후에는 `.env-local`의 `SUPERSET_EXTRA_PIP_PACKAGES` 한 줄을 수정하고 `up -d`를 실행해 드라이버를 추가하거나 바꿀 수 있습니다.

공식 Docker Compose 구성은 개발과 테스트에 쓰도록 안내되어 있습니다. 운영 환경에서는 `apache/superset:6.1.0`을 기반으로 `uv pip install`을 사용해 드라이버를 포함한 커스텀 이미지를 빌드하는 방법을 권장합니다.

### 참고 링크

- [Apache Superset 6.1.0 릴리스](https://github.com/apache/superset/releases/tag/6.1.0)
- [`.env-local`과 `requirements-local.txt` 설정 (docker/README.md)](https://github.com/apache/superset/blob/6.1.0/docker/README.md)
- [컨테이너 시작 시 패키지 설치 로직 (docker-bootstrap.sh)](https://github.com/apache/superset/blob/6.1.0/docker/docker-bootstrap.sh)
- [서비스별 `command`와 `env_file` (docker-compose-image-tag.yml)](https://github.com/apache/superset/blob/6.1.0/docker-compose-image-tag.yml)
- [Docker Compose 설치 문서의 `-dev` 이미지 태그 안내](https://github.com/apache/superset/blob/6.1.0/docs/admin_docs/installation/docker-compose.mdx)
- [Docker Builds 문서의 운영용 커스텀 이미지 예제](https://github.com/apache/superset/blob/6.1.0/docs/admin_docs/installation/docker-builds.mdx)
- [ClickHouse 엔진과 드라이버 버전 (clickhouse.py)](https://github.com/apache/superset/blob/6.1.0/superset/db_engine_specs/clickhouse.py)
- [Docker Hub의 Superset 이미지 태그](https://hub.docker.com/r/apache/superset/tags)
- [Superset에서 ClickHouse 연결하기 (ClickHouse 공식 문서)](https://clickhouse.com/docs/integrations/superset)
- [clickhouse-connect (PyPI)](https://pypi.org/project/clickhouse-connect/)

---

> ✨ **Crafted with Claude Opus 5.5**
>
> 이 글은 Anthropic의 **Claude Opus 5.5**의 도움을 받아 작성되었습니다.
