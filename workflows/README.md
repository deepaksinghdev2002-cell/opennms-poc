# OpenNMS dev and prod workflows

Two supported ways to run OpenNMS from this tree, using configuration only.

| | Dev | Prod |
| --- | --- | --- |
| Where it runs | Windows, with Docker Desktop (Linux containers) | AlmaLinux 10 |
| What it runs | Published image `opennms/horizon:38.0.0-SNAPSHOT` | Stable RPM `opennms-37.0.0-1` from the repository this tree's RHEL 10 docs point at |
| UI | `http://localhost:8980/opennms/login.jsp` | `http://<server>:8980/opennms/login.jsp` |
| Sign-in | `admin` / `admin` | `admin` / `admin` |

This checkout is `38.0.0-SNAPSHOT` (`pom.xml`, `docs/antora.yml`). The dev image tag is that same version. The stable yum repository used by `docs/modules/deployment/pages/repos/rhel-centos/horizon-rhel10.adoc` currently publishes Horizon **37.0.0**, which is the release the production steps install. There is no `38.0.0-SNAPSHOT` RPM on that stable repository.

The in-tree scripts `tools/local_development/dependencies.sh` and `tools/local_development/opennms.sh` stop unless `uname` is Linux or Darwin. They are the Linux and macOS source-build path. They are not the Windows workflow. Running them on native Windows would require a code change in those scripts. The workflows below do not change them.

Lab passwords below are `postgres` and `opennms`. Replace them before any shared or production host.

## Dev workflow (Windows)

Same Compose file on Windows Docker Desktop and on Linux. Commands below are PowerShell. On Linux, `cp` replaces `copy`.

### Prerequisites

- Windows 10 or 11, 64-bit
- [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) installed and running, Linux containers mode, Compose v2 (`docker compose version`)
- About 8 GB of free RAM. The stack sets the OpenNMS heap to 2 GB.
- Free TCP ports `5432`, `8980`, and `8101`

This cloud verification ran the Compose file on Linux. It did not run the Docker Desktop installer or PowerShell.

### Start

```powershell
cd workflows\dev-windows
copy .env.example .env
docker compose up -d
docker compose ps
```

The first start initializes the database. Wait until `horizon` is `healthy`. That is several minutes.

```powershell
docker compose ps
docker compose logs -f horizon
```

`workflows/dev-windows/.env` is gitignored. Defaults live in `docker-compose.yml` when `.env` is absent. Values:

| Variable | Default | Role |
| --- | --- | --- |
| `HORIZON_IMAGE_TAG` | `38.0.0-SNAPSHOT` | Matches `full-display-version` in `docs/antora.yml` |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | `postgres` / `postgres` | PostgreSQL superuser. `POSTGRES_PASSWORD` must be non-empty. |
| `OPENNMS_DBNAME` / `OPENNMS_DBUSER` / `OPENNMS_DBPASS` | `opennms` | Database the installer creates |
| `OPENNMS_DATABASE_CONNECTION_MINPOOL` | `5` | Image default is 25. The smaller pool fits a workstation. |
| `OPENNMS_DATABASE_CONNECTION_MAXPOOL` | `30` | Image default is 50 |
| `JAVA_OPTS` | `-Xms512m -Xmx2g` | Appended by the image entrypoint |
| `HORIZON_HTTP_PORT` | `8980` | Web UI |
| `HORIZON_SSH_PORT` | `8101` | Karaf shell |
| `POSTGRES_PUBLISH_PORT` | `5432` | Host port for PostgreSQL |

PostgreSQL `max_connections` is set to `200` in the Compose `command`, above the pool total the deployment guide asks for (at least 70).

### Verify

```powershell
curl http://localhost:8980/opennms/rest/health/probe
```

The body is `Everything is awesome`.

Open `http://localhost:8980/opennms/login.jsp`. Sign in as `admin` / `admin`. The first login shows a password-change page. Choose **Skip**. The home page shows pending situations, service availability, and the regional-status map. **Home / Alarms / List** shows the startup self-monitoring alarms.

`GET http://localhost:8980/opennms/rest/info` with basic auth `admin:admin` returns `"displayVersion":"38.0.0-SNAPSHOT"` and the core services as `running`.

### Stop

```powershell
docker compose stop
docker compose start
docker compose down
docker compose down -v
```

`down -v` deletes the database and the OpenNMS data volumes.

## Prod workflow (AlmaLinux 10)

Follow these steps on AlmaLinux 10 as a user who can `sudo`. They match `docs/modules/deployment/pages/core/centos-rhel10/postgresql.adoc`, `docs/modules/deployment/pages/repos/rhel-centos/horizon-rhel10.adoc`, `docs/modules/deployment/pages/core/centos-rhel10/install-core.adoc`, and `docs/modules/deployment/pages/core/centos-rhel/initialize-core.adoc`, plus the two configuration files in `workflows/prod-almalinux/`.

`opennms-37.0.0-1` requires `java-25-openjdk-devel`. AlmaLinux 10.3 provides that package. This verification used AlmaLinux 10.3.

### Prerequisites

- AlmaLinux 10, x86_64, with `dnf` and outbound HTTPS
- `sudo`
- TCP `8980` open to browsers (and `5432` only if other hosts must reach PostgreSQL)
- Enough RAM for a 2 GB heap plus PostgreSQL. The package default heap is 4 GB when `JAVA_HEAP_SIZE` is unset.

A minimal AlmaLinux container does not ship `sudo`. Install it with `dnf -y install sudo` before the `sudo` commands. A normal AlmaLinux server already has it.

### 1. PostgreSQL 15

```bash
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-10-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo dnf install -y postgresql15-server
sudo /usr/pgsql-15/bin/postgresql-15-setup initdb
```

The plain `dnf install` also installed `babelfish_postgresql18` as a weak dependency. OpenNMS uses PostgreSQL 15. To skip weak dependencies:

```bash
sudo dnf install -y --setopt=install_weak_deps=False postgresql15-server
```

The deployment guide requires `max_connections` of at least 70. Set 200 before the first start:

```bash
sudo sed -i 's/^#\?max_connections = .*/max_connections = 200/' /var/lib/pgsql/15/data/postgresql.conf
grep '^max_connections' /var/lib/pgsql/15/data/postgresql.conf
sudo systemctl enable --now postgresql-15
sudo systemctl is-active postgresql-15
```

PGDG PostgreSQL 15 initializes `pg_hba.conf` with `scram-sha-256` for `127.0.0.1/32` and `::1/128`. No `pg_hba.conf` edit was required. That matches the note in `docs/modules/deployment/pages/core/install.adoc`.

Create the roles and database. These statements are the non-interactive form of `createuser -P` and `createdb` in the deployment guide.

```bash
sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'postgres';"
sudo -u postgres psql -c "DO \$\$ BEGIN IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'opennms') THEN CREATE ROLE opennms LOGIN PASSWORD 'opennms'; END IF; END \$\$;"
sudo -u postgres psql -tAc "SELECT 1 FROM pg_database WHERE datname = 'opennms'" | grep -q 1 || sudo -u postgres createdb -O opennms opennms
PGPASSWORD=opennms psql -h 127.0.0.1 -U opennms -d opennms -c "SELECT current_user, current_database();"
```

### 2. Install Horizon

```bash
sudo dnf -y install https://yum.opennms.org/repofiles/opennms-repo-stable-rhel10.noarch.rpm
sudo rpm --import https://yum.opennms.org/OPENNMS-GPG-KEY
sudo dnf -y install opennms
sudo dnf config-manager --disable 'opennms-repo-stable-*'
rpm -q opennms opennms-core java-25-openjdk-devel
```

Verified packages: `opennms-37.0.0-1.noarch`, `opennms-core-37.0.0-1.noarch`, `opennms-webapp-jetty-37.0.0-1.noarch`, `java-25-openjdk-devel`.

### 3. Configuration files

`/opt/opennms/etc/opennms-datasources.xml` from the RPM keeps the admin password placeholder as `${scv:postgres-admin:password|env:POSTGRES_PASSWORD|}`. The default is empty, so the installer cannot log in as `postgres` until `POSTGRES_PASSWORD` is exported. `bin/install` and `bin/opennms` both source `/opt/opennms/etc/opennms.conf`.

From the root of this repository:

```bash
sudo install -o opennms -g opennms -m 640 \
  workflows/prod-almalinux/opennms.conf \
  /opt/opennms/etc/opennms.conf
sudo install -d -m 755 /etc/systemd/system/opennms.service.d
sudo install -m 644 \
  workflows/prod-almalinux/systemd/opennms.service.d/postgresql-15.conf \
  /etc/systemd/system/opennms.service.d/postgresql-15.conf
sudo systemctl daemon-reload
```

The drop-in orders `opennms.service` after `postgresql-15.service`. The unit shipped in the RPM lists PostgreSQL services through `postgresql-13.service` only.

Change the passwords in `/opt/opennms/etc/opennms.conf` to match the roles created above if you did not use the lab values.

### 4. Initialize and start

```bash
sudo /opt/opennms/bin/runjava -s
sudo /opt/opennms/bin/install -dis
sudo systemctl enable --now opennms
sudo systemctl is-active opennms
```

`install -dis` prints `Upgrade completed successfully!` on a new database. The first start takes several minutes.

### 5. Firewall on a full server

The deployment guide opens the UI with firewalld:

```bash
sudo firewall-cmd --permanent --add-port=8980/tcp
sudo systemctl reload firewalld
```

The AlmaLinux container used for verification does not run firewalld. Docker published container port `8980` on the host as `127.0.0.1:8981` so it did not collide with the dev stack. On a real AlmaLinux machine the UI listens on port `8980`.

### Verify

```bash
curl -fsS http://127.0.0.1:8980/opennms/login.jsp -o /dev/null -w '%{http_code}\n'
curl -fsS http://127.0.0.1:8980/opennms/rest/health/probe; echo
curl -fsS -u admin:admin http://127.0.0.1:8980/opennms/rest/info; echo
```

Health returns `Everything is awesome`. `/rest/info` reports `"displayVersion":"37.0.0"`.

Open `http://<server>:8980/opennms/login.jsp`. Sign in as `admin` / `admin`, choose **Skip** on the password page, and confirm the home page (status panels, availability, map). Open **Home / Alarms / List** and confirm the alarm table renders.

### Stop and start

```bash
sudo systemctl stop opennms
sudo systemctl start opennms
sudo systemctl stop postgresql-15
sudo systemctl start postgresql-15
```

Start PostgreSQL before OpenNMS. The drop-in does that at boot.

## What was executed in this environment

Both UIs were exercised in a browser: login page, `admin`/`admin`, password **Skip**, home dashboard, and the alarm list.

- **Dev, live on Linux with the Windows Compose file.** `docker compose -f workflows/dev-windows/docker-compose.yml up -d`. Horizon became healthy. `/rest/health/probe` returned `Everything is awesome`. `/rest/info` reported `38.0.0-SNAPSHOT` with Jetty, Karaf, Pollerd, Collectd, and the other core services `running`. The alarm list showed the three startup self-monitoring alarms. The page footer reads `Version: 38.0.0-SNAPSHOT`.
- **Dev, not executed here.** Installing Docker Desktop, switching it to Linux containers, and the PowerShell `copy` / `cd` commands. Those are the Windows host steps. The Compose file and the published image are the same ones those steps run.
- **Prod, live inside AlmaLinux 10.3.** Container `almalinux:10` with systemd (`/usr/sbin/init`). The steps in the prod section were run there. `/rest/info` reported `37.0.0`. The alarm list rendered the same class of startup alarms. The page footer reads `Version: 37.0.0`.
- **This VM only.** Container-to-container TCP on the Docker bridge timed out until `net.bridge.bridge-nf-call-iptables=0`. After that, `POSTGRES_HOST=database` connected. Docker Desktop on Windows does not need that sysctl. It is not part of either workflow.

The source-build scripts were not used. Compiling this snapshot into an RPM (`makerpm.sh`) needs JDK 25 and a full Maven assembly. That build was not required for the two workflows above.
