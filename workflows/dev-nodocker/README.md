# Alternative: no Docker at all

Same source build as [the recommended workflow](../dev-source/README.md). PostgreSQL is a normal package in WSL2 instead of a container. JDK, Maven, the build, and the OpenNMS process stay on the host either way.

Follow **Fresh Windows 10/11 setup** steps 1, 2, 4, and 5 in the recommended guide (WSL2, JDK 25, jrrd2, `compile.pl` / `assemble.pl`). Skip Docker Desktop. Then use the database steps here.

## PostgreSQL in WSL

```bash
sudo apt-get install -y postgresql postgresql-contrib
sudo pg_lsclusters
```

A fresh Ubuntu 24.04 cluster listens on **5432**. If something else already has 5432, `pg_lsclusters` shows another port. Use that port in `opennms.conf`. This verification used PostgreSQL 16.16. The deployment guide accepts 14.x through 18.x. `pg_hba.conf` on this package uses `scram-sha-256` for `127.0.0.1`. No `pg_hba.conf` edit was required.

```bash
sudo pg_ctlcluster 16 main start
sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'postgres';"
sudo -u postgres psql -c "DO \$\$ BEGIN IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'opennms') THEN CREATE ROLE opennms LOGIN PASSWORD 'opennms'; END IF; END \$\$;"
sudo -u postgres psql -tAc "SELECT 1 FROM pg_database WHERE datname = 'opennms'" | grep -q 1 \
  || sudo -u postgres createdb -O opennms opennms
PGPASSWORD=opennms psql -h 127.0.0.1 -p 5432 -U opennms -d opennms -c "SELECT current_user, current_database();"
```

Replace `16` and `5432` with the cluster version and port from `pg_lsclusters`.

## Configure, install, start

Stop any OpenNMS process first. See the one-instance note in the recommended guide.

```bash
cd "$HOME/src/opennms"
ONMS_RELEASE=$(./.circleci/scripts/pom2version.sh pom.xml)
export OPENNMS_HOME="$PWD/target/opennms-${ONMS_RELEASE}"
cp workflows/dev-source/opennms.conf.example "$OPENNMS_HOME/etc/opennms.conf"
sed -i "s/^RUNAS=.*/RUNAS=$(id -un)/" "$OPENNMS_HOME/etc/opennms.conf"
# If PostgreSQL is not on 5432, set POSTGRES_PORT in that file to match.
mkdir -p "$OPENNMS_HOME/etc/opennms.properties.d"
sed "s|/home/ubuntu/opennms-dev|$HOME/opennms-dev|g" \
  workflows/dev-source/timeseries.properties.example \
  > "$OPENNMS_HOME/etc/opennms.properties.d/timeseries.properties"
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
"$OPENNMS_HOME/bin/runjava" -s
"$OPENNMS_HOME/bin/install" -dis
"$OPENNMS_HOME/bin/opennms" -v start
```

Open `http://localhost:8980/opennms/login.jsp` in the Windows browser. Sign in as `admin` / `admin`.

```bash
curl -fsS http://127.0.0.1:8980/opennms/rest/health/probe; echo
"$OPENNMS_HOME/bin/opennms" stop
sudo pg_ctlcluster 16 main stop
```

Logs are `$OPENNMS_HOME/logs/output.log` and `manager.log`.

The fast inner loop (one-module tests, `bundle:update`, JSP copy, `pnpm dev`) is the same as in the recommended guide. It does not care which PostgreSQL you used.

## What this run measured

Native PostgreSQL 16.16 was installed with `apt` and came up on port **5433** because Docker was already publishing 5432. Password login as `opennms` worked. `install -dis` against that database created the schema (142 public tables) in about **11 s**, then refused to seed users while another OpenNMS JVM was still running and deleted that other home's `etc/configured`. The marker was restored. With OpenNMS stopped, the same assembly was pointed at the native database (`POSTGRES_PORT=5433`, `OPENNMS_DBNAME=opennms_native`) and started on port **8980**. Health returned `Everything is awesome` in **18 s**. `pg_stat_activity` showed the `opennms` role connected to `opennms_native`. Login, the home dashboard, and the alarm list rendered. The process was then pointed back at the Docker database and left running.

On a PC that never starts Docker, use port 5432 and database name `opennms` as in the commands above. Do not run a second OpenNMS beside the first.
