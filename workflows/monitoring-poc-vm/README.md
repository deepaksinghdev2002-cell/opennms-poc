# Monitor this machine in OpenNMS

This collects CPU utilization, RAM utilization, per-filesystem disk space, and per-interface network bandwidth from the host OpenNMS is running on, and shows them in the OpenNMS UI. It is configuration and an SNMP agent. It does not change application code, business rules, or the `admin` / `admin` password.

The same steps work in three places:

- This source build (`$OPENNMS_HOME` is `target/opennms-38.0.0-SNAPSHOT`).
- The WSL2 development setup in `workflows/dev-source/`. On WSL2 the interface to watch is the WSL virtual NIC (often `eth0`), not a Windows adapter. `ip -4 addr` inside WSL prints it. The Windows browser still opens `http://localhost:8980/opennms`.
- The AlmaLinux package install in `workflows/prod-almalinux/`. There `$OPENNMS_HOME` is `/opt/opennms` and `snmpd` is a systemd service.

Do this only after OpenNMS is up and you can sign in. One OpenNMS JVM per machine.

## What you get

| Metric | SNMP source | Graph in the UI |
| --- | --- | --- |
| CPU utilization, percent | UCD-SNMP-MIB `ssCpuRaw*` | `poc.cpu.utilization` |
| RAM utilization, percent | UCD-SNMP-MIB memory | stock `netsnmp.memUsageXAvail` |
| Disk space, percent, per filesystem | HOST-RESOURCES-MIB `hrStorage` | `poc.disk.utilization` |
| Bandwidth, bits/s, per interface | IF-MIB `ifHCInOctets` / `ifHCOutOctets` | stock `mib2.HCbits` |
| Bandwidth, percent of link speed | the same counters and `ifHighSpeed` | stock `mib2.HCtraffic-inout` |

Collection interval on this node is 30 seconds. The RRD step is 30 seconds. Other nodes stay on the stock 5-minute `default` profile.

## 1. Install and lock down snmpd

Debian or Ubuntu, including WSL2:

```bash
sudo apt-get update
sudo apt-get install -y snmpd snmp
```

AlmaLinux:

```bash
sudo dnf install -y net-snmp net-snmp-utils
```

Copy `snmp/snmpd.conf.example` to `/etc/snmp/snmpd.conf` and replace every `HOST_IP` with the host address:

```bash
ip -4 addr show
```

On WSL2 that address is on the WSL virtual NIC (`eth0` on current WSL, sometimes another name). On AlmaLinux it is the management NIC (`eth0` or `enp0s3`). Use that address as the node's primary interface. `127.0.0.1` works for a local agent, but the stock collectd package `example1` starts its include range at `1.1.1.1`, so a real interface address is the one the packages below match.

The agent listens on `127.0.0.1` and `HOST_IP` only, with the read-only community `pocmonitor` limited to those sources, and a view of SNMPv2-MIB system, IF-MIB, IF-MIB ifX, HOST-RESOURCES-MIB, and UCD-SNMP-MIB. Do not bind `0.0.0.0`. Do not open UDP/161 in firewalld to the public internet. If OpenNMS runs on this same host, no firewall change is required. If OpenNMS is on another machine, allow UDP/161 only from that machine's address and add a `rocommunity` line for that address.

Start it.

AlmaLinux, or Ubuntu where systemd is PID 1:

```bash
sudo systemctl enable --now snmpd
```

systemd reads `/etc/snmp/snmpd.conf` once. Do not also pass `-c /etc/snmp/snmpd.conf`. Passing `-c` with the same file opens the listen address twice and snmpd exits with `Address already in use`.

A machine with no systemd (start the binary yourself) must pass `-C` so the file is read once:

```bash
sudo snmpd -C -c /etc/snmp/snmpd.conf -LS0-6d -p /var/run/snmpd.pid
```

Port 161 is correct unless something else already has it. This proof of concept used `1161` and set that port in the OpenNMS SNMP definition. Trapd is not port 161.

Check the agent. Numeric OIDs work even when the MIB files are not installed:

```bash
snmpget -v2c -c pocmonitor -r 0 -t 2 HOST_IP .1.3.6.1.2.1.1.1.0
snmpget -v2c -c pocmonitor -r 0 -t 2 HOST_IP .1.3.6.1.4.1.2021.4.5.0
snmpwalk -v2c -c pocmonitor -r 0 -t 2 HOST_IP .1.3.6.1.2.1.31.1.1.1.1
snmpwalk -v2c -c pocmonitor -r 0 -t 2 HOST_IP .1.3.6.1.2.1.25.2.3.1.3
```

You want a sysDescr, `memTotalReal`, interface names, and filesystem descriptions including `/`. A wrong community must time out, not answer.

### Link speed of 0

`ifHighSpeed` is the denominator for percent utilization. Walk it:

```bash
snmpwalk -v2c -c pocmonitor -r 0 -t 2 HOST_IP .1.3.6.1.2.1.31.1.1.1.15
```

A WSL virtual NIC and most AlmaLinux NICs report a non-zero speed. Leave the override lines commented out.

Some virtio NICs report `0`. The percent graph is then blank. For the ifIndex that is `0`, uncomment the two `override` lines in `snmpd.conf` and set `IFINDEX`. The type token is `unsigned`. `1000` means a 1000 Mbps reference, so the graph is bits/s divided by 1 Gbit/s. Restart snmpd after the edit. Remove the overrides when the agent reports a real speed.

## 2. Tell OpenNMS the community and port

This takes effect without a restart. `PORT` is `161`, or `1161` if that is what snmpd is using.

```bash
curl -sS -u admin:admin -H 'Content-Type: application/xml' \
  -X PUT "http://127.0.0.1:8980/opennms/rest/snmpConfig/HOST_IP" \
  -d '<snmp-info><community>pocmonitor</community><port>PORT</port><retries>1</retries><timeout>1800</timeout><version>v2c</version></snmp-info>'
```

Confirm with `GET` of the same URL. The password in that command is the unchanged OpenNMS `admin` user.

## 3. A 30-second collection profile

Do not change the `default` profile's `rrdStep`. Existing RRDs were created at 300 seconds and will not accept a new step. Add a profile named `poc-vm` and point only this node at it.

`opennms/poc-vm-profile.json` is a copy of the stock `default` sources with `rrdStep` 30 and round-robin archives sized for that step:

- one sample per step, 2880 rows: 24 hours at 30 seconds
- one sample per 10 steps: 24 hours at 5 minutes
- one sample per 60 steps: about 12 days at 30 minutes

```bash
curl -sS -u admin:admin -H 'Content-Type: application/json' \
  -X POST 'http://127.0.0.1:8980/opennms/api/v2/datacollectionconf/profiles' \
  --data-binary @workflows/monitoring-poc-vm/opennms/poc-vm-profile.json
```

A `201` body is the new profile id. Creating the profile reloads the in-memory data-collection config. If a source name in the file is not in your install, `GET` `/opennms/api/v2/datacollectionconf/profiles`, copy `sourceNames` from the profile named `default`, and post that.

Trade-off of 30 seconds: this node is walked ten times as often as a 5-minute node, and the 30-second archive covers 24 hours instead of the stock primary archive's week. Disk per RRD stays bounded by the row counts above. CPU cost is one SNMP walk of this host every 30 seconds. Leave every other node on `default`.

## 4. Collect and poll only this address every 30 seconds

Edit the installed config, not the files under `opennms-base-assembly/`. The drop-ins are `opennms/collectd-package.xml` and `opennms/poller-package.xml`.

In `$OPENNMS_HOME/etc/collectd-configuration.xml`, paste the `poc-vm` package before `example1`. Inside `example1`, after every `include-range` and before the first `service`, add:

```xml
<exclude-range begin="HOST_IP" end="HOST_IP" />
```

Do the same in `$OPENNMS_HOME/etc/poller-configuration.xml`, including the `rrd step="30"` block from the drop-in. `exclude-range` has to come after `include-range`. If it sits between two `include-range` elements, the poller file fails schema validation and OpenNMS exits on startup.

This build schedules every collectd package that matches an address, not only the first one. Without the exclude, `example1` also collects the host every 5 minutes. The `poc-vm` package is what selects the `poc-vm` profile and the 30-second interval.

Reload both daemons. No process restart:

```bash
curl -sS -u admin:admin -H 'Content-Type: application/xml' \
  -X POST 'http://127.0.0.1:8980/opennms/rest/events' \
  -d '<event><uei>uei.opennms.org/internal/reloadDaemonConfig</uei><source>poc</source><parms><parm><parmName>daemonName</parmName><value type="string" encoding="text">Collectd</value></parm></parms></event>'

curl -sS -u admin:admin -H 'Content-Type: application/xml' \
  -X POST 'http://127.0.0.1:8980/opennms/rest/events' \
  -d '<event><uei>uei.opennms.org/internal/reloadDaemonConfig</uei><source>poc</source><parms><parm><parmName>daemonName</parmName><value type="string" encoding="text">Pollerd</value></parm></parms></event>'
```

`$OPENNMS_HOME/logs/collectd.log` should contain `reloadDaemonConfigSuccessful`.

## 5. Provision the node and turn collection on

A new requisition does not collect interface metrics until a policy sets SNMP collection. Post `opennms/foreign-source-policy.xml` before the import:

```bash
curl -sS -u admin:admin -H 'Content-Type: application/xml' \
  -X POST 'http://127.0.0.1:8980/opennms/rest/foreignSources/POC-VM/policies' \
  --data-binary @workflows/monitoring-poc-vm/opennms/foreign-source-policy.xml
```

Replace `HOST_IP` in `opennms/requisition.xml`, then:

```bash
curl -sS -u admin:admin -H 'Content-Type: application/xml' \
  -X POST 'http://127.0.0.1:8980/opennms/rest/requisitions' \
  --data-binary @workflows/monitoring-poc-vm/opennms/requisition.xml

curl -sS -u admin:admin -X PUT \
  'http://127.0.0.1:8980/opennms/rest/requisitions/POC-VM/import?rescanExisting=true'
```

The node label is `POC VM`. Its requisition forces the SNMP service, so collection does not wait on a detector. ICMP is not in the requisition. On a host that cannot open raw ICMP sockets, an ICMP service would sit down and, because ICMP is the critical service in the stock poller config, would suppress other polling.

Wait about a minute, then:

```bash
curl -sS -u admin:admin 'http://127.0.0.1:8980/opennms/rest/nodes?label=POC%20VM'
```

Note the `id`. The sysDescription should be this machine's `uname`. In the database, `snmpinterface.snmpcollect` for the admin-up interfaces should be `PC` (collected), not `N`. The policy does that on the scan. If you imported before adding the policy, import again with `rescanExisting=true`.

`$OPENNMS_HOME/logs/collectd.log` should show `finished collection for <id>/HOST_IP/SNMP/poc-vm` about every 30 seconds, and not `example1` for that address.

RRD files land in `$OPENNMS_HOME/share/rrd/snmp/<id>/`. `rrdtool info` on `CpuRawUser.rrd` should report `step = 30`. If a file was created earlier at step 300, delete that file only and let the next 30-second collection recreate it. Do not change the `default` profile to fix this.

## 6. Graphs

Copy `opennms/poc-vm-graph.properties` to `$OPENNMS_HOME/etc/snmp-graph.properties.d/`. Graph definitions are read when OpenNMS starts, so restart once after adding the file:

```bash
cd "$OPENNMS_HOME"
bin/opennms stop
# wait until the java process is gone
bin/opennms start
```

Stock graphs already cover RAM percent (`netsnmp.memUsageXAvail`) and both network views (`mib2.HCbits`, `mib2.HCtraffic-inout`). Two stock graphs do not draw a usable percent in the current UI:

- `netsnmp.cpuUsage` stacks raw tick rates and caps the axis at 100, so a multi-CPU host clips.
- `mib2.storage.usage` depends on `{hrStorageDescr}` substitution that the UI chart does not evaluate, so the panel stays blank.

`poc.cpu.utilization` is busy ticks divided by busy plus idle. `poc.disk.utilization` is `hrStorageUsed / hrStorageSize`. Both use only arithmetic the UI measurements API can draw. `rrdtool` can draw the stock disk graph; the UI cannot.

## 7. One page for all four

Create a graph collection (the old KSC report) after the node has resources. Resource ids use the requisition foreign source. Interface and filesystem instance names come from the resource API:

```bash
curl -sS -u admin:admin 'http://127.0.0.1:8980/opennms/rest/resources/fornode/NODE_ID'
```

Look for `node[POC-VM:poc-vm].nodeSnmp[]`, `node[POC-VM:poc-vm].hrStorageIndex[_root_fs]`, and `node[POC-VM:poc-vm].interfaceSnmp[<nic>-<mac>]`. Then `POST` `/opennms/api/v2/graph-collections` with those ids, graph types `poc.cpu.utilization`, `netsnmp.memUsageXAvail`, `poc.disk.utilization`, `mib2.HCbits`, and `mib2.HCtraffic-inout`, and `"timespan": "1_hour"`. The response `id` is the page:

```text
http://HOST:8980/opennms/ui/index.html#/graph-collections/ID
```

The node page is:

```text
http://HOST:8980/opennms/ui/index.html#/node/NODE_ID
```

Sign in as `admin` / `admin`. A new install shows a page that asks you to change that password. Choose Skip. Do not change the password if other docs say it is `admin` / `admin`.

## 8. Make the graphs move

A few samples at idle look like a flat line. Generate load for two or three minutes (several 30-second collections), then change the load so the line is not flat.

CPU, three of the cores, and about 4 GB of RAM, for four minutes:

```bash
python3 - << 'PY'
import multiprocessing, time
end = time.time() + 240
def burn():
    x = 1
    while time.time() < end:
        x = (x * 1103515245 + 12345) & 0x7fffffff
for _ in range(3):
    multiprocessing.Process(target=burn).start()
blob = bytearray(4 * 1024 * 1024 * 1024)
blob[0] = 1
time.sleep(240)
PY
```

`stress-ng --cpu 3 --vm 1 --vm-bytes 4G --timeout 240` is the same thing when the package is installed.

Disk. A few hundred megabytes will not show on a large disk. Allocate enough to move the percent, wait for two collections, then delete it:

```bash
fallocate -l 20G /tmp/poc-disk-load
sleep 70
rm -f /tmp/poc-disk-load
```

Network, out the interface you are graphing (not `lo`):

```bash
end=$((SECONDS+120))
while [ $SECONDS -lt $end ]; do
  curl -fsS -o /dev/null --max-time 20 'https://proof.ovh.net/files/10Mb.dat' || true
done
```

`collectd.log` should keep logging a successful `poc-vm` collection every 30 seconds while this runs. The health page above, timespan "Each graph's own" or 1 hour, shows the spike.

## Checked here

On the source build against Docker PostgreSQL, snmpd answered on the host address, node id 1 (`POC-VM` / `poc-vm`) collected every 30 seconds, and `rrdtool info` reported `step = 30` on the RRD files. The UI showed CPU near 94% under load, RAM moving when 4 GB was held, `/` rising to about 20% and back when a 20 GB file was allocated and removed, and `enp0s3` bits/s with percent of a 1 Gbit/s reference (that NIC reports speed 0, so the reference override above is in the live agent config).
