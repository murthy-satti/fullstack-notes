# Servers Interview Questions and Answers

These questions review server hardware and sizing, data centers and
regions, virtualization and hypervisors, web and application servers
with their tuning limits, where to get a server and which operating
system to run, and hosting a server at home. Try answering each one before reading the answer.

## Server hardware and sizing

### 1. What is the difference between a socket, a core, a hardware thread, and a vCPU?

A socket holds one processor package; a package contains many cores,
each able to run instructions independently. With SMT (Hyper-Threading)
each core runs two hardware threads that share its execution units and
caches. A vCPU is what the hypervisor gives a VM: on most Intel and AMD
instances it is one hardware thread, on Graviton, Cobalt, Axion, and
AWS's 7th-generation AMD families it is a whole core.

### 2. Why is "2 vCPUs" not the same on `m7i.large` and `c8g.large`?

`m7i.large` has 1 core with 2 threads; `c8g.large` has 2 physical cores
with 1 thread each. Two threads on one core share execution units, so
the Graviton instance usually delivers more CPU work for the same vCPU
count. Compare instances per core and per measured request, not per vCPU
label.

### 3. Why might a service gain only 25% throughput on an instance with three times the vCPUs?

Something that does not scale with cores is the bottleneck: lock
contention, false sharing (cores fighting over one cache line), garbage
collection, memory bandwidth, or a NUMA boundary. Netflix hit exactly
this moving from `m5.4xl` to `m5.12xl`, found false sharing with
hardware counters, and reached 3.5x after the fix. Profile before
scaling up, and often scale out instead.

### 4. What is NUMA and when should an application care?

On multi-socket hosts each socket has local memory; reaching the other
socket's memory is slower. Small and medium VMs sit in one NUMA node, so
it rarely matters. On the largest sizes and bare metal, pin one process
per node (`numactl --cpunodebind --membind`) or run smaller instances
for latency-sensitive services.

### 5. How do you read `c8g.xlarge`, `Standard_D4ps_v6`, and `c4a-standard-4`?

`c8g.xlarge`: compute-optimized series C, generation 8, Graviton, size
xlarge (4 vCPUs, 8 GiB). `Standard_D4ps_v6`: Azure D (general purpose)
family, 4 vCPUs, `p` Arm, `s` Premium SSD capable, version 6.
`c4a-standard-4`: Google's Axion-based C4A series, standard memory
ratio, 4 vCPUs.

### 6. How do you choose between compute-optimized, general-purpose, and memory-optimized families?

By the measured memory-to-CPU ratio of the workload. Compute-optimized
gives about 1 to 2 GiB per vCPU, general purpose about 4, memory
optimized 8 or more. A Node.js API using 350 MB per process per vCPU
fits compute-optimized; a cache or large JVM heap needs memory
optimized. The wrong family means paying for cores or memory you never
use.

### 7. Walk through sizing an API fleet.

Measure peak requests per second, CPU time per request, latency, and RSS
per process. Busy cores = rps x CPU seconds per request; divide by a
target utilization (about 60%) for vCPUs. Add a zone's worth of spare
capacity (with three zones, each zone carries half the peak). Pick the
family by memory ratio, check memory per instance, database connections,
and network, then prove it with a load test.

### 8. Why size for 60 to 70% CPU instead of 100%?

A busy CPU is a queue. In the simple M/M/1 model, response time is
service time / (1 - utilization): 2.5x at 60%, 5x at 80%, 10x at 90%.
Averages also hide bursts, and you need headroom for a failed zone or
instance. Many-core servers bend later, but just as sharply.

### 9. What is Little's law and how is it used in capacity planning?

Items in a system = arrival rate x time in system. At 1,200 requests per
second and 50 ms per request, 60 requests are in flight on average. It
tells you the concurrency a server needs: workers or threads for
blocking servers, open sockets and pool sizes for event loops.

### 10. What does "up to 10 Gbps" mean in an instance specification?

The instance has a lower baseline bandwidth and can burst above it with
network I/O credits, typically for 5 to 60 minutes. AWS's `c5.large`,
for example, is "up to 10 Gigabit" with a 0.75 Gbps baseline. There are
also caps by destination: 5 Gbps through an internet gateway below 32
vCPUs and 5 Gbps per single flow outside a placement group.

### 11. Which network limits besides bandwidth can drop packets on a cloud instance?

Packets per second, tracked connections (security groups track flows),
and packets to link-local services such as DNS and the metadata service.
On AWS the ENA driver counts each: `pps_allowance_exceeded`,
`conntrack_allowance_exceeded`, `linklocal_allowance_exceeded`, and the
bandwidth counters, visible with `ethtool -S eth0`.

### 12. What has to change to run a Node.js service on Arm instances?

Node.js itself and pure JavaScript run unchanged. Native modules need
`arm64` binaries, and container images must be built for `linux/arm64`
or as multi-architecture images; otherwise containers fail with
`exec format error`. Benchmark CPU time per request on both
architectures before switching.

### 13. What is the difference between a data center, an Availability Zone, and a region?

A data center is one building with its own power, cooling, and network.
An Availability Zone (AWS's definition) is one or more discrete data
centers with redundant power and networking, a separate failure domain;
a region is a geographic area with several zones (at least three on
AWS), within 100 km of each other. Spread across zones for failures;
add regions for latency, residency, or regional outages.

### 14. How much latency does distance add, and what does it mean for an API?

Light in fiber covers about 200 km per millisecond, so each 100 km adds
about 1 ms of round trip, and real routes are longer. Northern Virginia
to Sydney is at least about 157 ms per round trip; a first HTTPS request
needs about three round trips (TCP, TLS 1.3, request), so roughly 470 ms
before any server work. Fixes: the nearest region, connection reuse, TLS
at a nearby edge, and caching.

### 15. What are PUE and the Uptime Institute tiers?

PUE is total facility power divided by IT power; 1.0 would mean no
overhead (Google reports 1.09 for its fleet in 2025, against a 1.54
survey average). The Uptime tiers rate facilities from Tier I (basic
capacity) and II (redundant components) to III (concurrently
maintainable) and IV (fault tolerant).

## Virtualization and hypervisors

### 16. How does a hypervisor virtualize CPU, memory, and I/O?

Guest code runs directly on the core using hardware extensions (VT-x,
AMD-V); privileged operations trap to the hypervisor in a VM exit.
Second-level page tables (EPT, NPT) map guest memory to host memory.
I/O uses paravirtual drivers (virtio, VMBus) or SR-IOV device slices,
because emulating real hardware is slow.

### 17. What is the difference between type 1 and type 2 hypervisors?

Type 1 runs directly on the hardware (KVM, Xen, Hyper-V, ESXi) and hosts
production servers. Type 2 runs as an application on a desktop OS
(VirtualBox, VMware Workstation, Parallels) for development. KVM is
type 1 in practice: the Linux kernel itself becomes the hypervisor.

### 18. How do KVM and Xen differ structurally?

With KVM, each VM is a Linux process and a user-space program (QEMU,
Firecracker) emulates its devices. Xen runs a privileged domain (dom0)
that owns the drivers and device models for unprivileged guests (domU).
EC2's oldest families still run on Xen; Nitro replaced it from C5 in
2017.

### 19. What is the AWS Nitro System and why does it matter to customers?

AWS moved networking, EBS, instance storage, and management off the host
CPU onto Nitro Cards, added a security chip, and kept only a minimal
KVM-based hypervisor for CPU and memory. Customers get nearly all host
cores, performance close to bare metal, bare-metal instances with the
same networking, and a design that blocks operator access. Azure Boost
and Google Titanium follow the same idea.

### 20. What is a microVM, and why does AWS Lambda use Firecracker?

A minimal VM with a tiny device model that boots in milliseconds.
Firecracker has five emulated devices, boots in under 125 ms with under
5 MiB of overhead, and can create up to 150 microVMs per second per
host: VM-grade isolation between tenants at function-level speed.

### 21. Compare VMs, microVMs, gVisor, containers, and V8 isolates.

VMs and microVMs have their own kernels and hardware isolation; gVisor
puts a user-space kernel between the app and the host kernel; containers
share the host kernel through namespaces and cgroups; isolates share one
process and runtime. Moving right, start time and overhead drop, and so
does the strength of the boundary.

### 22. When are containers not enough isolation?

When the code is untrusted: customer plugins, user scripts, CI jobs from
forks, multi-tenant code execution. A kernel vulnerability reaches every
container on the host. Use microVMs (Firecracker, Kata), gVisor, or a VM
per tenant.

### 23. What is CPU steal time and what values should worry you?

Time a vCPU was ready to run while the hypervisor ran something else,
shown as `st` in `vmstat` and `%steal` in `mpstat`. Near zero is normal
on fixed-performance cloud instances; sustained double digits points to
an oversubscribed shared-vCPU host or a burstable instance out of
credits.

### 24. How do CPU credits work on a `t4g.small`?

One credit is one vCPU at 100% for a minute. A `t4g.small` earns 24
credits per hour (a 20% baseline on each of 2 vCPUs) and can hold 576,
a day's earnings. Running both vCPUs at 35% spends 42 per hour, a deficit
of 18 per hour, so the balance runs out and the instance is throttled
(standard mode) or billed for surplus credits (unlimited mode).

### 25. Standard or unlimited credit mode?

Standard throttles to the baseline when credits run out: predictable
cost, unpredictable performance. Unlimited (the default on T3, T3a, T4g,
T8i, and T9g) keeps bursting and bills the excess if the 24-hour average
stays above the baseline: predictable performance, unpredictable cost.
For steady load above the baseline, neither: use a fixed-performance
type.

### 26. What happens to your VM during host maintenance?

Compute Engine live-migrates most VMs with a blackout typically well
under a second (GPU VMs and bare metal are stopped instead). AWS updates
Nitro hosts in place where possible and otherwise schedules events such
as `instance-retirement` or `system-reboot` that you can see in
`describe-instance-status`. Design for any VM disappearing.

## Web servers, application servers, and tuning

### 27. What is the difference between a web server and an application server?

A web server (nginx, Apache, Caddy, IIS) handles connections, TLS,
static files, buffering, and proxying. An application server (Node.js,
Gunicorn, Uvicorn, Puma, Tomcat, Kestrel, PHP-FPM) runs your code
through an interface such as WSGI, ASGI, Rack, Servlet, or FastCGI.
Putting the first in front of the second gives TLS, slow-client
buffering, and one place for limits.

### 28. Compare prefork, thread-pool, and event-loop servers.

Prefork: one request per process, full isolation, high memory, idle
while waiting. Thread pool: one request per thread, shared memory, needs
thread-safe code and is limited by the GIL in CPython and Ruby. Event
loop: one thread with many non-blocking sockets, excellent for waiting,
but CPU work blocks everything. Hybrids run several of either per
machine.

### 29. Why must Gunicorn sync workers sit behind a buffering proxy?

Each sync worker serves one request at a time. A slow client uploading
or reading a response would hold a worker for the whole transfer, and a
handful of slow clients would exhaust the pool. nginx buffers request
and response bodies, so workers only see fast, complete requests; the
Gunicorn docs say sync workers require "a buffering proxy" in
production.

### 30. How many Gunicorn workers should you run?

Start at `(2 x cores) + 1`, then check the limits: memory (workers x
RSS), database connections (workers x threads x instances), and
measured throughput. With slow I/O, use `gthread` (workers x threads) or
the `asgi` worker rather than many more sync workers.

### 31. How do you size a thread pool for blocking I/O?

`threads = cores x (1 + wait time / compute time)`. With 2 cores, 50 ms
of computation and 150 ms of waiting per request, 8 threads keep both
cores busy. More threads only add memory and contention, and the
database connection count grows with them.

### 32. How do you set `pm.max_children` for PHP-FPM?

From memory: the RAM available for PHP divided by the average RSS of one
PHP-FPM process, measured under real traffic. 1,500 MB / 75 MB = 20.
Too high and the server swaps or OOM-kills; too low and requests queue
in the listen backlog.

### 33. How do you use every core with Node.js?

Run one process per vCPU: systemd template units on separate ports
behind nginx, PM2 or the cluster module, one container per vCPU, or
(Node 22.12 and later, on Linux) `reusePort` so several processes listen
on one port and the kernel spreads connections. Shared state goes to
Redis or the database.

### 34. TCP loopback, Unix socket, or FastCGI between nginx and the app?

TCP on `127.0.0.1` works everywhere but uses an ephemeral port per
upstream connection. A Unix socket skips TCP, uses no ports, and is
protected by file permissions. FastCGI is a binary protocol used by
PHP-FPM through `fastcgi_pass`. Never bind the app to `0.0.0.0` when a
proxy fronts it.

### 35. How do graceful reloads work on common servers?

The master stops sending new work to old workers, lets them finish
in-flight requests within a deadline, and starts new ones: Gunicorn on
`HUP`, Puma phased restart on `SIGUSR1`, PHP-FPM on `SIGUSR2`, nginx on
`HUP`. Node.js services restart one process at a time, each handling
`SIGTERM` by closing its listener and idle connections.

### 36. What is the accept queue, and how do you see it overflow?

Completed TCP connections wait there until the app calls `accept()`. Its
size is `min(backlog, net.core.somaxconn)`; somaxconn defaults to 4096
since Linux 5.4, but nginx, Node.js, and PHP-FPM ask for 511 by default.
Overflows show as `TcpExtListenOverflows` in `nstat` and as Recv-Q
reaching Send-Q in `ss -ltn`.

### 37. What is ephemeral port exhaustion?

Outbound connections take a source port from `ip_local_port_range`
(32768-60999, 28,232 ports) per destination address and port. Closed
connections sit in TIME_WAIT for 60 seconds on the side that closed
first, so a fresh connection per request caps out near 470 per second to
one destination, and `connect()` fails with `EADDRNOTAVAIL`. Fix with
keep-alive pooling, Unix sockets, or more destinations.

### 38. Why does nginx log "worker_connections are not enough"?

Each worker may hold at most `worker_connections` connections (512 by
default), and a proxied request uses two: client and upstream. 10,000
WebSockets across 4 workers need 5,000 per worker. Raise
`worker_connections` and `worker_rlimit_nofile` (and the unit's
`LimitNOFILE`) together.

### 39. Why should Node's `keepAliveTimeout` be longer than nginx's upstream `keepalive_timeout`?

The side that opened a connection should close it when idle. If Node
(5 s by default through Node 26) closes first, nginx may send a request
on a connection that is closing and get a reset, which shows as an
intermittent 502. Set Node above nginx's 60 s (for example 65 s, the
default planned for Node 27, which is in alpha pre-releases as of
November 2026).

### 40. What does "nf_conntrack: table full, dropping packet" mean?

Netfilter connection tracking (loaded by stateful firewall rules, Docker,
or Kubernetes) has no room for new flows. `nf_conntrack_max` defaults
to memory / 16,384, capped at 262,144, and established entries live 5
days unless closed. Raise the maximum, shorten timeouts, or skip tracking
for loopback traffic.

### 41. A Node.js process is OOM-killed, or crashes with "heap out of memory". What is the difference?

An OOM kill comes from the kernel when the cgroup or machine runs out of
memory (`journalctl -k` shows "Killed process"). "JavaScript heap out of
memory" comes from V8 hitting its own heap limit. Set
`--max-old-space-size` (or `--max-old-space-size-percentage` from Node
24.6) below the cgroup limit, leaving room for buffers and native memory.

## Where to get a server

### 42. Describe the hosting ladder from shared hosting to colocation.

Shared hosting (an account on a shared server with cPanel or Plesk),
managed WordPress, VPS (root on a VM at a fixed price), cloud instance
(API-driven VM with managed services around it), dedicated server or
bare metal (a whole machine), and colocation (your hardware, their
power and cooling). Each step adds control and work; entry price is
lowest on the left, unit cost of steady compute lowest on the right at
scale.

### 43. What is the difference between managed and unmanaged hosting?

Unmanaged gives you the machine; you patch, secure, monitor, and back it
up. Managed means the provider or a managed service provider also does
those tasks, for a higher price. It applies at any rung: a managed VPS,
managed dedicated servers, managed WordPress.

### 44. What do you get from a hyperscaler that a budget provider does not offer, and the reverse?

Hyperscalers: hundreds of managed services, many regions and zones,
compliance programs and BAAs, commitment discounts, and private
networking at scale. Budget providers: much lower prices per vCPU and
generous included bandwidth, with fewer services, regions, and
compliance options. Choose by the services you would otherwise have to
build.

### 45. Compare on-demand, commitments, and spot.

On-demand costs the most per hour with no commitment. Savings Plans,
reservations, and committed use discounts lower the price for 1 or 3
years whether you use the capacity or not. Spot sells spare capacity at
the deepest discount but can be reclaimed: two minutes' notice on AWS,
30 seconds on Azure, 0 or 120 seconds on Google Cloud. Commit to the
steady baseline, spot for retryable work.

### 46. When do dedicated servers or colocation beat the cloud?

For large, steady, predictable fleets, especially storage- or
egress-heavy ones, with a team that can run hardware. Ahrefs estimated
that a cloud-only setup for its roughly 850 colocated servers would have
cost more than 10 times as much. The price is capital, lead time, spares,
and on-call for hardware.

### 47. Why does egress often decide the provider for a traffic-heavy server?

Hyperscalers meter data sent to the internet per GB, while budget and
developer clouds include terabytes per server, and Oracle includes 10 TB
a month free. For a download or media server, egress can exceed compute
many times over. Serve large files from object storage and a CDN either
way.

### 48. Which server OS would you choose, and why?

Ubuntu LTS (26.04) for most cloud servers: wide support and 5 years
standard (up to 15 with Pro and the Legacy add-on). Debian for a lean
base, RHEL for certified enterprise software and audits, Rocky or
AlmaLinux for RHEL compatibility without a subscription, Amazon Linux
2023 for AWS-only fleets, Windows Server 2025 for Windows-only software.

### 49. What are container-optimized operating systems?

Minimal, image-based OSes for Kubernetes or ECS nodes: Bottlerocket,
Flatcar (a CNCF project), Talos Linux (API only, no SSH),
Fedora CoreOS, Container-Optimized OS, and Azure Linux. They update by
swapping a read-only image, which removes drift and most of the attack
surface, but you cannot install arbitrary packages.

### 50. What do Amazon Linux 2's end of support and Equinix Metal's sunset teach about choosing a server?

Both the OS and the product have expiry dates: Amazon Linux 2 stopped
getting standard security updates on June 30, 2026, and Equinix Metal
was sunset the same day. Track end-of-life dates, keep servers
reproducible from code, and avoid building on anything near the end of
its life.

## Hosting a server at home

### 51. What is CGNAT, and why does it stop a home server from accepting connections?

With carrier-grade NAT the ISP shares one public IPv4 address among many
customers and gives your router an address from 100.64.0.0/10 (RFC
6598). Outbound connections work, but the public address and its ports
belong to the ISP, so there is no port you can forward. Ask for a public
IPv4, use IPv6, or use an outbound tunnel.

### 52. How do outbound tunnels such as Cloudflare Tunnel or a WireGuard relay reach a server behind NAT?

The home server opens the connection: `cloudflared` dials out to
Cloudflare's edge, or WireGuard dials a VPS with `PersistentKeepalive`
holding the NAT mapping open. Visitors connect to the edge or the VPS,
and requests travel back through the established tunnel, so no inbound
port or public IP is needed at home.

### 53. What limits of a home internet connection matter for hosting?

Upload speed (often a fraction of download: 20 Mbit/s serves fewer than
two 1.5 MB pages a second), ISP terms that may forbid servers, blocked
ports (25 commonly, sometimes 80, which breaks Let's Encrypt HTTP-01),
a dynamic IP that needs dynamic DNS, and no SLA for power or the line.

### 54. How should you expose a home service safely?

Publish as little as possible: Tailscale or WireGuard for admin access
with nothing public; a tunnel with a login (Cloudflare Tunnel plus
Access) for anything shared; port forwarding last, and never for SSH,
databases, or admin panels. Add a default-deny firewall, automatic
updates, a separate network segment, UPnP off, and off-site backups.

### 55. What should and should not run on a home server?

Good: development and staging, CI runners, learning labs, personal tools
(Git, passwords, files), household media and home automation. Bad:
production for paying users, anything needing an SLA or high upload,
email servers, and regulated data. A used 150 W rack server also uses
about fifteen times the energy of a 10 W mini PC.

## Scenario-based questions

### 56. An API on a 4-vCPU instance shows 30% CPU but latency doubles at peak. What do you check?

**What to check first:** `mpstat -P ALL 1` and the number of app
processes.

**How to confirm:** one vCPU at 100% while the others idle, and
`eventLoopUtilization` near 1.0 in the app's metrics.

**Likely causes and fixes:** a single Node.js process using one core.
Run one process per vCPU behind nginx, PM2 cluster, or `reusePort`, and
move CPU-heavy work to worker threads or a queue. See
[server hardware and sizing](server-hardware-and-sizing.md).

### 57. After moving to an instance with three times the vCPUs, throughput rose only slightly. Why?

**What to check first:** CPU utilization versus requests per second on
both sizes, and lock or GC metrics.

**How to confirm:** `perf stat` or the runtime's profiler shows
contention, cache misses, or long GC pauses; `lscpu` may show two NUMA
nodes.

**Likely causes and fixes:** false sharing, locks, garbage collection,
or a NUMA boundary. Fix the hot spot, pin per NUMA node, or scale out
with the smaller size. See
[server hardware and sizing](server-hardware-and-sizing.md).

### 58. A small internal service slows to a crawl every afternoon. What is going on?

**What to check first:** the instance type and its `CPUCreditBalance`.

**How to confirm:** the balance reaches zero shortly before the
slowdown and CPU flattens at the baseline percentage; steal time rises.

**Likely causes and fixes:** a burstable instance in standard mode
carrying steady load above its baseline. Move to a fixed-performance
type, or switch to unlimited temporarily and watch surplus charges. See
[virtualization and hypervisors](virtualization-and-hypervisors.md).

### 59. During peaks some requests time out, yet network graphs show plenty of bandwidth. What do you check?

**What to check first:** `ethtool -S eth0 | grep allowance`.

**How to confirm:** rising `pps_allowance_exceeded`,
`bw_out_allowance_exceeded`, or `conntrack_allowance_exceeded` during
the peaks; one-minute averages hide the microbursts.

**Likely causes and fixes:** an instance network allowance. Use a larger
or network-optimized size, reduce small packets with keep-alive and
batching, reduce tracked flows, or add instances. See
[server hardware and sizing](server-hardware-and-sizing.md).

### 60. Users see occasional 502s, mostly right after quiet periods. Where do you look?

**What to check first:** nginx's error log for "upstream prematurely
closed connection" and the app's keep-alive timeout.

**How to confirm:** errors cluster a few seconds after idle gaps; Node's
`keepAliveTimeout` is 5 s while nginx keeps upstream connections for
60 s.

**Likely causes and fixes:** the app closes idle connections nginx is
about to reuse. Set the app's idle timeout above nginx's (65 s against
60 s) at every hop. See
[web servers, application servers, and tuning](web-servers-and-application-servers.md).

### 61. Right after each deploy, many clients cannot connect for a minute. Why?

**What to check first:** `nstat -az TcpExtListenOverflows` and
`ss -ltn 'sport = :443'`.

**How to confirm:** overflows jump at deploy time and Recv-Q equals
Send-Q (511) while thousands of WebSocket clients reconnect.

**Likely causes and fixes:** a reconnect storm against a small accept
queue. Raise nginx's `listen ... backlog=` and `somaxconn`, roll
restarts gradually, and add jittered backoff to client reconnects. See
[web servers, application servers, and tuning](web-servers-and-application-servers.md).

### 62. Outbound calls to a partner API start failing with `EADDRNOTAVAIL` under load. What happened?

**What to check first:** `ss -tan state time-wait | wc -l` and the
destination of those sockets.

**How to confirm:** tens of thousands of TIME_WAIT sockets to one
address and port, close to the 28,232-port range.

**Likely causes and fixes:** a new connection per request. Use an HTTP
agent with keep-alive and a bounded pool, and only then consider a wider
`ip_local_port_range`. See
[web servers, application servers, and tuning](web-servers-and-application-servers.md).

### 63. After launching live updates over WebSockets, nginx logs "worker_connections are not enough". What do you change?

**What to check first:** connected clients per server and the `events`
block in `nginx.conf`.

**How to confirm:** the error appears once connections per worker pass
512 (half of them upstream connections).

**Likely causes and fixes:** the default `worker_connections`. Raise it
for client plus upstream connections, set `worker_rlimit_nofile` and
`LimitNOFILE` to match, and check the backlog for reconnect storms. See
[web servers, application servers, and tuning](web-servers-and-application-servers.md).

### 64. A Docker host drops packets at peak and the kernel log says "nf_conntrack: table full". What do you do?

**What to check first:** `nf_conntrack_count` against `nf_conntrack_max`.

**How to confirm:** the count sits at the maximum during peaks, with
many long-lived or loopback entries.

**Likely causes and fixes:** the conntrack table sized for a small
host, filled by long-lived and loopback flows. Raise
`nf_conntrack_max`, shorten the established timeout for your traffic,
or skip tracking for loopback. See
[web servers, application servers, and tuning](web-servers-and-application-servers.md).

### 65. Customers in Australia say the app is slow; server metrics look fine. What do you check?

**What to check first:** `curl -w '%{time_connect} %{time_appconnect}'`
from the customers' region to the API.

**How to confirm:** `time_connect` near 150 ms and TLS completing after
two or more round trips, against a few milliseconds of server time.

**Likely causes and fixes:** distance to a US region. Reuse connections,
terminate TLS at a nearby CDN edge, cache reads, cut sequential round
trips, and consider a region near those users. See
[server hardware and sizing](server-hardware-and-sizing.md).

### 66. A budget VPS shows erratic latency with no change in traffic. How do you prove the cause?

**What to check first:** `vmstat 1` and its `st` column.

**How to confirm:** steal regularly above 10%, rising at certain times
of day while the app's own CPU use is flat.

**Likely causes and fixes:** an oversubscribed shared-vCPU host. Move to
a dedicated-vCPU plan, another host, or a fixed-performance cloud
instance. See [virtualization and hypervisors](virtualization-and-hypervisors.md).

### 67. The monthly bill for one cloud server is several times its listed instance price. Where is the money going?

**What to check first:** the bill or cost explorer grouped by usage
type.

**How to confirm:** large lines for data transfer out, public IPv4
addresses, NAT gateways, snapshots, or unattached disks.

**Likely causes and fixes:** metered extras around the VM. Move file
delivery to object storage and a CDN, delete idle addresses and disks,
or move traffic-heavy servers to a provider with included transfer. See
[where to get a server](where-to-get-a-server.md).

## Further learning

- [Servers overview](../servers.md)
- [Server hardware and sizing](server-hardware-and-sizing.md) ·
  [Virtualization and hypervisors](virtualization-and-hypervisors.md) ·
  [Web servers, application servers, and tuning](web-servers-and-application-servers.md) ·
  [Where to get a server](where-to-get-a-server.md) ·
  [Hosting a server at home](hosting-a-server-at-home.md)
- [Servers cheat sheet](cheat-sheet.md)
