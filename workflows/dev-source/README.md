# Recommended: develop OpenNMS on the host, PostgreSQL in Docker

This is the development workflow. JDK, Maven, Node, the OpenNMS build, and the OpenNMS process all run in Linux. On Windows that Linux is WSL2. Docker runs **only** PostgreSQL. There is no Horizon container in `docker-compose.yml`.

A fresh Windows PC cannot compile or start this tree natively. `bin/opennms`, `bin/install`, and `bin/runjava` are bash. There is no `opennms.bat`. `tools/local_development/*.sh` exit unless `uname` is Linux or Darwin. Those scripts are not modified here. Use Ubuntu in WSL2 and open `http://localhost:8980/opennms` in the Windows browser. WSL2 forwards localhost.

Do the whole checkout on the Linux filesystem (`~/src/opennms`), not under `/mnt/c`. Builds on the Windows drive are much slower.

Lab passwords below are `postgres` and `opennms`. The web sign-in is `admin` / `admin`. Change them before any shared machine.

## Fast inner loop

Use this after the server from the sections below is up. A one-module change does not need another 10 minute build or a restart.

Measured on this 4-vCPU, 15 GB machine with a warm Maven cache:

| Step | Time |
| --- | --- |
| Full `compile.pl` + second Karaf pass + `assemble.pl` | 9 min 23 s |
| `./maven/bin/mvn -pl features/vaadin-components/extender-service -DskipTests install` | 5 s |
| `./maven/bin/mvn -pl core/xml test -Dtest=NumberAdapterTest` | 6 s (the test method itself was 0.014 s; the rest is Maven startup) |
| Karaf `bundle:update` of that bundle | 58 ms, same JVM pid, health stayed `Everything is awesome` |
| Server start until `/opennms/rest/health/probe` | about 30 s once jrrd2 is configured. The first start without jrrd2 exited in about 9 s |

### One module's tests

From the repository root, with `JAVA_HOME` on JDK 25:

```bash
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
./maven/bin/mvn -pl core/xml test -Dtest=NumberAdapterTest
```

`-Dtest=` limits Surefire to that class. `-pl` is the module directory. Add `-am` when the module needs a sibling that you also changed rebuilt first:

```bash
./maven/bin/mvn -pl features/vaadin-components/extender-service -am -DskipTests install
```

Without `-am`, Maven uses the jars already in `~/.m2` from the full build. That is the fast path.

### Rebuild one module and hot-swap it

```bash
./maven/bin/mvn -pl features/vaadin-components/extender-service -DskipTests install
```

Karaf shell is `admin` / `admin` on `127.0.0.1:8101` (localhost only):

```bash
ssh -p 8101 admin@127.0.0.1
```

```text
bundle:list -s | grep extender-service
bundle:update <id>
```

`bundle:watch <id>` reloads that bundle when the jar changes. `bundle:update` reloads it once from `~/.m2`. Neither restarts the JVM. Core jars on the bootstrap classpath (not OSGi bundles) still need a restart. Web assets below do not.

### JSP and static files

Copy a changed JSP or HTML file into the running webapp. A new file is served on the next request:

```bash
OPENNMS_HOME="$HOME/src/opennms/target/opennms-38.0.0-SNAPSHOT"
cp my-page.jsp "$OPENNMS_HOME/jetty-webapps/opennms/my-page.jsp"
```

This run confirmed a file dropped in `jetty-webapps/opennms/` was returned by Jetty with no restart. An already-compiled JSP can stay cached until a reload. Prefer the Vue dev server for UI work.

### Vue dev server

`ui/` is pnpm, not Yarn. `package.json` sets `"packageManager": "pnpm@10.33.0"` and `"engines.node": ">=22.13.0"`. The `preinstall` script rejects npm and Yarn.

With OpenNMS on port 8980:

```bash
cd "$HOME/src/opennms/ui"
corepack enable
corepack prepare pnpm@10.33.0 --activate
pnpm install
pnpm dev
```

Open `http://localhost:3001/opennms/`. Vite serves `/opennms/ui/` with live reload and proxies the rest of `/opennms` to port 8980. The menu bundle embedded in legacy pages has no dev server. Build it and copy the assets:

```bash
pnpm run build:all
OPENNMS_HOME="$HOME/src/opennms/target/opennms-38.0.0-SNAPSHOT"
cp -a src/main/dist/. "$OPENNMS_HOME/jetty-webapps/opennms/ui/"
cp -a src/menu/dist-menu/. "$OPENNMS_HOME/jetty-webapps/opennms/ui-components/"
```

The full `./compile.pl` run downloads its own Node. You only need a system Node and pnpm for this loop.

## Fresh Windows 10/11 setup

### 1. WSL2

In an elevated PowerShell:

```powershell
wsl --install -d Ubuntu-24.04
```

Reboot if Windows asks. Create the Linux user when Ubuntu opens.

Create `C:\Users\<you>\.wslconfig`:

```ini
[wsl2]
memory=12GB
processors=4
swap=8GB
localhostForwarding=true
```

Then:

```powershell
wsl --shutdown
```

Open Ubuntu again. Everything below is inside that Ubuntu shell.

### 2. Packages

```bash
sudo apt-get update
sudo apt-get install -y openjdk-25-jdk git curl ca-certificates perl python3 rrdtool librrd8 unzip
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
java -version
```

`java -version` must be 25. The enforcer range in the root `pom.xml` is `[25,26)`.

The build uses the Maven shipped in `maven/bin/mvn`. A distro `mvn` package is optional and can be a different version. Do not put it ahead of `JAVA_HOME`.

For the Vue loop only:

```bash
sudo apt-get install -y nodejs npm
sudo npm install -g corepack
corepack enable
corepack prepare pnpm@10.33.0 --activate
node -v
```

Node must be 22.13 or newer. If Ubuntu's `nodejs` package is older, install Node 22 from NodeSource or `nvm`, then run `corepack prepare` again.

### 3. Docker Desktop, PostgreSQL only

Install Docker Desktop for Windows and turn on **Settings → Resources → WSL integration** for Ubuntu-24.04. Quit and reopen the Ubuntu shell so `docker` works.

```bash
mkdir -p "$HOME/src"
cd "$HOME/src"
git clone https://github.com/deepaksinghdev2002-cell/opennms-poc.git opennms
cd opennms
git checkout cursor/opennms-dev-prod-workflows-9842
docker compose -f workflows/dev-source/docker-compose.yml up -d
docker compose -f workflows/dev-source/docker-compose.yml ps
```

Wait until `database` is healthy. Nothing else in that compose file starts.

Create the database the installer expects:

```bash
docker exec opennms-dev-postgres psql -U postgres -c "CREATE ROLE opennms LOGIN PASSWORD 'opennms';"
docker exec opennms-dev-postgres psql -U postgres -c "CREATE DATABASE opennms OWNER opennms;"
```

If the role or database already exists, those statements error. That is fine on a second run.

### 4. jrrd2

The default RRD strategy loads `org.opennms.netmgt.rrd.jrrd2.api.JRrd2` from a jar that is not in the source tree. Without it, Eventd exits and OpenNMS shuts down.

```bash
mkdir -p "$HOME/opennms-dev/jrrd2/lib" /tmp/jrrd2
cd /tmp/jrrd2
curl -fsSL -O https://debian.opennms.org/dists/stable/main/binary-amd64/jrrd2_2.1.0-9_amd64.deb
mkdir extract && cd extract
ar x ../jrrd2_2.1.0-9_amd64.deb
tar -xf data.tar.*
cp -a usr/share/java/jrrd2.jar "$HOME/opennms-dev/jrrd2/jrrd2.jar"
cp -a usr/lib/jni/libjrrd2.so "$HOME/opennms-dev/jrrd2/lib/libjrrd2.so"
ldd "$HOME/opennms-dev/jrrd2/lib/libjrrd2.so"
```

`ldd` must resolve `librrd.so.8`. That comes from the `rrdtool` package installed above.

### 5. Build

```bash
cd "$HOME/src/opennms"
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
export MAVEN_OPTS="-Xmx6g -XX:ReservedCodeCacheSize=1g -XX:+TieredCompilation -XX:TieredStopAtLevel=1 -XX:+UseParallelGC"
ulimit -n 20000 || true
KARAF=$(grep -Ev '^[[:space:]]*(#|$)' tools/karaf-assemblies.txt | paste -sd, -)
EXCL="!${KARAF//,/,!}"
./compile.pl -DskipTests=true -Dbuild.skip.tarball=true -Ddisable.checkstyle=true --threads 4 install --projects "$EXCL"
./compile.pl -DskipTests=true -Dbuild.skip.tarball=true -Ddisable.checkstyle=true --threads 1 install --projects "$KARAF"
./assemble.pl -DskipTests=true -p dir -Dbuild.skip.tarball=true -Dbuild.skip.coretar=true
```

The second `compile.pl` exists because a parallel build can assemble Karaf features before their bundles exist. `tools/karaf-assemblies.txt` lists those modules.

`compile.pl` prints `Can't exec "ulimit"` on some shells. Ignore it when `ulimit -n` is already at least 20000.

On this machine the three commands together took **9 min 23 s**. `~/.m2` was about 4.1 GB and `target/` about 1.2 GB. Leave at least 40 GB free inside WSL.

### 6. Configure and start

```bash
cd "$HOME/src/opennms"
ONMS_RELEASE=$(./.circleci/scripts/pom2version.sh pom.xml)
export OPENNMS_HOME="$PWD/target/opennms-${ONMS_RELEASE}"
cp workflows/dev-source/opennms.conf.example "$OPENNMS_HOME/etc/opennms.conf"
sed -i "s/^RUNAS=.*/RUNAS=$(id -un)/" "$OPENNMS_HOME/etc/opennms.conf"
mkdir -p "$OPENNMS_HOME/etc/opennms.properties.d"
sed "s|/home/ubuntu/opennms-dev|$HOME/opennms-dev|g" \
  workflows/dev-source/timeseries.properties.example \
  > "$OPENNMS_HOME/etc/opennms.properties.d/timeseries.properties"
"$OPENNMS_HOME/bin/runjava" -s
"$OPENNMS_HOME/bin/install" -dis
"$OPENNMS_HOME/bin/opennms" -vt start
```

`-t` opens JDWP on port **8001**. Attach a debugger there. Drop `-t` if you do not want it.

`install -dis` took **12 s** on an empty database. The following start reached a healthy UI in about **30 s**.

### 7. Open it from Windows

In the Windows browser:

`http://localhost:8980/opennms/login.jsp`

Sign in as `admin` / `admin`. The first login offers a password change. **Skip** reaches the home page (pending situations, availability, map). **Home / Alarms / List** is the alarm table.

From WSL:

```bash
curl -fsS http://127.0.0.1:8980/opennms/rest/health/probe; echo
curl -fsS -u admin:admin http://127.0.0.1:8980/opennms/rest/info; echo
```

Health is the text `Everything is awesome`. `/rest/info` reports `"displayVersion":"38.0.0-SNAPSHOT"`. The process command line contains `-Dopennms.home=` pointing at `target/opennms-38.0.0-SNAPSHOT`, which is how you tell this process from a container image.

Logs:

```bash
tail -f "$OPENNMS_HOME/logs/output.log"
tail -f "$OPENNMS_HOME/logs/manager.log"
```

### 8. Stop and start

```bash
"$OPENNMS_HOME/bin/opennms" stop
"$OPENNMS_HOME/bin/opennms" start
docker compose -f "$HOME/src/opennms/workflows/dev-source/docker-compose.yml" stop
docker compose -f "$HOME/src/opennms/workflows/dev-source/docker-compose.yml" start
```

Start PostgreSQL before OpenNMS. Run only one OpenNMS process. See Troubleshooting.

## Troubleshooting

### First start exits after a few seconds

`logs/manager.log` contains `ClassNotFoundException: org.opennms.netmgt.rrd.jrrd2.api.JRrd2` and `Invalid RRD configuration useQueue: true, useTcp: false`. Eventd then shuts the JVM down. Install jrrd2 and write `timeseries.properties` as in the steps above, then start again.

`Unable to initialize IPv4 Pinger` / `Operation not permitted` in the same log is ICMP raw sockets. It was not fatal here. Graphs and the web UI still come up. A desktop WSL2 usually allows ICMP. If ping discovery matters, the process needs `CAP_NET_RAW`.

`Invalid locale provider adapter "COMPAT"` and `Unknown module: org.apache.karaf.specs` are warnings. The server still starts.

### HTTPS proxy or tunnel says Access denied after admin/admin

Jetty sees plain HTTP from the proxy, so login redirects to `http://<public-host>/...`. The session cookie is `SameSite=Strict`. The browser drops it on the http hop and the next page is `accessDenied.jsp` ("You do not have permission to access this page") even though the password was correct.

Copy `workflows/dev-source/public-base-url.properties.example` to `$OPENNMS_HOME/etc/opennms.properties.d/public-base-url.properties` and restart once:

```properties
opennms.web.base-url=https://%x%c/
```

Do not set this for a normal `http://localhost:8980` session. It would send the browser to `https://127.0.0.1`, which has no certificate.

### One OpenNMS process per machine

`bin/opennms` treats any JVM with `-D_OPENNMS_LAUNCH` as "already running" and will not start a second copy. `bin/install` asks the running controller for status. If that controller is up, upgrade tasks that must run while OpenNMS is stopped are skipped, the install fails, and it **deletes `etc/configured`** on the home it attached to. The live process keeps serving, but the next start refuses until `install -dis` succeeds.

Stop the one instance, confirm `pgrep -af opennms_bootstrap` is empty, then install or start. If `etc/configured` was removed and the database is already initialized, run `install -dis` again with OpenNMS stopped. That recreates the marker.

### Port already in use

| Port | What |
| --- | --- |
| 5432 | PostgreSQL. The Docker compose file publishes it. A native PostgreSQL install will pick another port (this machine's cluster came up on 5433) or fail to start. |
| 8980 | Web UI |
| 8101 | Karaf SSH, bound to 127.0.0.1 |
| 8001 | JDWP, only when started with `-t` |

`ss -lnt | grep 8980` shows the listener. Stop the other program or change `org.opennms.netmgt.jetty.port` in `etc/opennms.properties` before start. Trapd and syslogd also bind ports from `etc/trapd-configuration.xml` and `etc/syslogd-configuration.xml`.

### `etc/configured does not exist`

`install -dis` has not finished. Run it with OpenNMS stopped.

## What this run measured

- Host: 4 vCPU, 15 GB RAM, JDK 25.0.5, bundled Maven, `MAVEN_OPTS=-Xmx6g`, 4 compile threads.
- Full build: 05:21:07Z to 05:30:30Z, **563 s**. Disk use of the VM went from 16 GB to 29 GB.
- `install -dis` on an empty database: **12 s**.
- Cold start without jrrd2: process exit in about **9 s**.
- Start with jrrd2, until health `Everything is awesome`: about **30 s**.
- Single-module rebuild and `bundle:update`: **5 s** and **58 ms**, JVM pid unchanged.
- UI checked in a browser: login, home dashboard, alarm list. Footer `Version: 38.0.0-SNAPSHOT`. The process home was `target/opennms-38.0.0-SNAPSHOT`.
