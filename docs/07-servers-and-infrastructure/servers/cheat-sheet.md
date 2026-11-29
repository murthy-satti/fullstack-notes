# Servers Cheat Sheet

Quick revision of the servers lessons, for the day before an interview or
a sizing decision.

## Key commands

| Command | What it does |
|---|---|
| `lscpu -e=CPU,CORE,SOCKET,NODE` | Shows which vCPUs share a core, a socket, a NUMA node |
| `systemd-detect-virt` | Names the hypervisor: `amazon`, `kvm`, `microsoft`, `none` |
| `ethtool -S eth0 \| grep allowance` | AWS ENA counters for dropped packets (bandwidth, pps, conntrack) |
| `vmstat 1 5` | Run queue, swap activity, and `st` (steal time) |
| `mpstat -P ALL 1` | Per-vCPU load: one busy core means one busy process |
| `ss -ltn 'sport = :443'` | Listen queue: Recv-Q waiting, Send-Q its size |
| `nstat -az TcpExtListenOverflows` | Accept queue overflows since boot |
| `ss -tan state time-wait \| wc -l` | TIME_WAIT sockets (ephemeral port pressure) |
| `cat /proc/<pid>/limits` | A process's open-file limit and others |
| `aws ec2 describe-instance-types --instance-types c8g.large` | vCPUs, cores, threads, memory, network baseline |
| `aws ec2 describe-availability-zones` | Zone names and the IDs stable across accounts |
| `aws ec2 modify-instance-credit-specification` | Switch a T instance between standard and unlimited |
| `. /etc/os-release && echo "$PRETTY_NAME"` | Which OS release this is |

```bash
# On EC2: what am I running on? (IMDSv2)
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-type
```

## Key configuration

```ini
# /etc/sysctl.d/60-taskflow.conf (excerpt)
net.core.somaxconn = 8192
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.ip_local_port_range = 15000 64999
-net.netfilter.nf_conntrack_max = 262144
vm.swappiness = 10
```

```nginx
# nginx: sized for many long-lived connections
worker_processes auto;
worker_rlimit_nofile 65536;
events { worker_connections 16384; }
# in the server block: listen 443 ssl backlog=4096;
# upstream: keepalive 32; keepalive_timeout 60s;  (below Node's 65 s)
```

```js
// Node.js: idle keep-alive longer than the proxy's
http.createServer({ keepAliveTimeout: 65_000, headersTimeout: 20_000, requestTimeout: 30_000 }, app);
```

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| A WordPress or brochure site | Managed WordPress or shared hosting | No server to run |
| One app at a low fixed price | A budget or developer VPS | Bandwidth included, simple pricing |
| Managed services, regions, a BAA | A hyperscaler VM (EC2, Azure VMs, Compute Engine) | Breadth and compliance programs |
| Steady heavy load or big egress, with an ops team | Dedicated servers or colocation | Lowest unit cost at scale |
| Interruptible batch or CI work | Spot capacity | Deepest discount; can vanish |
| A typical API | General-purpose or compute-optimized, several small instances | Smaller failure domains, rolling deploys |
| Mostly idle tools | Burstable instances | Cheap until load stays above baseline |
| Untrusted code | MicroVMs, gVisor, or a VM per tenant | Containers share the host kernel |
| A Python sync app | Gunicorn behind nginx (`gthread` for I/O waits) | Sync workers need a buffering proxy |
| Most cloud servers | Ubuntu 26.04 LTS | 5 years standard, up to 15 with Pro and Legacy |
| A home server reachable from outside | Cloudflare Tunnel with Access, or a VPS + WireGuard relay | Works behind CGNAT with no open ports |
| Admin access to a home server | Tailscale or WireGuard | Nothing published to the internet |

## Numbers and defaults to remember

- vCPU: a hardware thread on most Intel and AMD instances; a core on
  Graviton, Cobalt, Axion, and AWS 7th-generation AMD.
- Latency: L1 about 1 ns, DRAM about 80 to 120 ns; fiber about 1 ms of
  round trip per 100 km; Virginia to Sydney at least about 157 ms.
- Queueing: response = service / (1 - utilization): 2.5x at 60%, 5x at
  80%, 10x at 90%. Size for 60 to 70% at peak plus a lost zone.
- AWS network: "up to" bandwidth bursts for 5 to 60 minutes; 5 Gbps to
  the internet below 32 vCPUs and 5 Gbps per flow.
- AWS zones: one or more data centers each, within 100 km, at least
  three per region; 39 regions and 124 zones (November 2026).
- Burstable: 1 credit = 1 vCPU-minute at 100%; `t4g.small` earns 24 per
  hour, holds 576, baseline 20%; unlimited is the default.
- Firecracker: under 125 ms boot, under 5 MiB overhead, 5 devices.
- Linux: `somaxconn` 4096; ephemeral ports 32768-60999 (28,232);
  TIME_WAIT 60 s; `tcp_tw_reuse` 2 (loopback only); `swappiness` 60;
  `fs.nr_open` 1,048,576; systemd `LimitNOFILE` 1024:524288.
- nginx `worker_connections` 512, backlog 511; Node backlog 511,
  `keepAliveTimeout` 5 s (65 s from Node 27, in alpha as of November
  2026), `requestTimeout` 300 s.
- Gunicorn: 1 `sync` worker, timeout 30 s, keepalive 2 s; start at
  `(2 x cores) + 1`. Tomcat `maxThreads` 200. Puma threads `0:5` on MRI.
- Spot notice: AWS 2 minutes, Azure 30 seconds, Google 0 or 120 seconds.
- OS support: Ubuntu 26.04 to May 2031 (2036 with Pro); Debian 13 LTS to
  June 2030; RHEL 10 to 2035; Amazon Linux 2023 to June 2029 (Amazon
  Linux 2 ended June 2026); Windows Server 2025 to November 2034.
- Home: CGNAT addresses are in 100.64.0.0/10; Let's Encrypt HTTP-01 needs
  port 80; Tailscale Funnel listens on 443, 8443, 10000 only; energy per
  year = watts x 8.76 kWh.

## Top mistakes

- **Comparing vCPU prices across x86 and Arm.** Compare per core and per
  measured request.
- **One Node.js process on a multi-vCPU instance.** Run one per vCPU.
- **Steady load on a burstable instance.** It throttles or bills surplus.
- **Plain containers for untrusted code.** Use a VM-class boundary.
- **Gunicorn `sync` or PHP-FPM facing the internet.** Put nginx in front.
- **App idle timeout shorter than the proxy's.** Intermittent 502s.
- **A new connection per request.** TIME_WAIT and `EADDRNOTAVAIL`.
- **Default `worker_connections` for WebSockets.** 512 is two hundred and
  fifty-six proxied clients per worker.
- **Choosing a provider on vCPU price alone.** Egress, IPv4, and disks
  decide many bills.
- **An OS release near its end of life.** Plan the upgrade early.
- **Forwarding SSH or admin ports at home.** Use Tailscale or a tunnel.

## Where to go deeper

- [Server hardware and sizing](server-hardware-and-sizing.md)
- [Virtualization and hypervisors](virtualization-and-hypervisors.md)
- [Web servers, application servers, and tuning](web-servers-and-application-servers.md)
- [Where to get a server](where-to-get-a-server.md)
- [Hosting a server at home](hosting-a-server-at-home.md)
- [Servers interview questions and answers](interview-questions-and-answers.md)

Back to the [servers overview](../servers.md).
