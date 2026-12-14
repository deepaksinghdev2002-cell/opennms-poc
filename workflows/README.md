# How to run this OpenNMS tree

Three ways to get a web UI. For development, use the first.

| | Use it when | Where the process runs | Database |
| --- | --- | --- | --- |
| **[Source build, PostgreSQL in Docker](dev-source/README.md)** | You are changing this checkout. **Recommended.** | JDK, Maven, and OpenNMS on the host. On Windows that host is **WSL2**. | `workflows/dev-source/docker-compose.yml` starts **only** Postgres. No Horizon container. |
| **[No Docker](dev-nodocker/README.md)** | You do not want Docker at all. | Same host build and the same `bin/opennms` process. | PostgreSQL from `apt` inside WSL. |
| **[Prebuilt image](dev-windows/docker-compose.yml)** | Quick demo. **Not for development.** The image is not this checkout. | `opennms/horizon:38.0.0-SNAPSHOT` in Docker. | Postgres in the same compose file. |

Windows 10/11 cannot start the assembled server natively. There is no `opennms.bat`, and the startup scripts are bash. Both development workflows are copy-paste guides for a new PC: enable WSL2, set `.wslconfig`, install JDK 25, clone onto the Linux disk (not `/mnt/c`), build, initialize, and open `http://localhost:8980/opennms` in the Windows browser.

Sign-in for a new install is `admin` / `admin`.

Kafka, Elasticsearch, and Grafana are optional integrations. None of them are required to build, start, or sign in. Do not put the OpenNMS process in a container if you are developing.

## Hardware metrics for the machine OpenNMS runs on

`workflows/monitoring-poc-vm/` is configuration only: net-snmp on the host, a requisition, a 30-second collection profile, and two extra graph definitions. No application code. It applies to this source build, to the WSL2 development setup, and to the AlmaLinux package install.

## Production on AlmaLinux

`workflows/prod-almalinux/` is the package install for AlmaLinux 10 (Horizon 37.0.0 from the stable yum repository this tree documents). It is not a source build. The stable repository does not publish this checkout's `38.0.0-SNAPSHOT` RPM.

## Verified on this machine

- Recommended path: source tree compiled and started against Docker PostgreSQL 15. UI login, home dashboard, and alarm list. Health `Everything is awesome`. Footer `38.0.0-SNAPSHOT`.
- No-Docker path: same binaries against native PostgreSQL 16, then switched back to the Docker database. UI login, dashboard, and alarms while `pg_stat_activity` showed connections to `opennms_native`.
- Full build **9 min 23 s** (4 vCPU, 6 GB Maven heap). One-module rebuild **5 s**. Karaf hot-swap **58 ms** with no restart. Startup about **30 s**.
- One OpenNMS JVM per machine. A second `install` while the first is running deletes `etc/configured`.
