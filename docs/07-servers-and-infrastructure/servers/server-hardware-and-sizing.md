# Server Hardware and Sizing

Every server, physical or virtual, is a bundle of four resources: CPU
time, memory, storage I/O, and network I/O. A cloud instance type is a
fixed ratio of those four with a name such as `c8g.large`, and sizing
means choosing the ratio and the count that carry your peak traffic
without waste and without falling over when a zone disappears. This
lesson explains what sits behind each resource (cores, hardware threads,
caches, NUMA, memory ratios, disks, NICs), how to read instance names on
AWS, Azure, and Google Cloud, how to size the TaskFlow API from measured
numbers, and where the machine physically lives: data centers, zones,
regions, the edge, and what distance costs in latency.

Storage devices are covered in
[disks, RAID, and IOPS](../storage/disks-raid-and-iops.md), the
architecture of going from one server to many in
[from one server to many](../../08-devops-and-deployment/load-balancing-and-multi-server/from-one-server-to-many.md),
and multi-zone design in
[multi-AZ and multi-region architecture](../../08-devops-and-deployment/load-balancing-and-multi-server/multi-az-and-multi-region-architecture.md).

## Why it matters

Sizing mistakes are expensive in both directions. Too small, and requests
queue, latency explodes near full utilization, and an instance dies the
first time a zone fails over to it. Too large, and you pay every hour for
idle cores because nobody measured what a request costs. The labels
mislead: a "vCPU" is half a core on most Intel and AMD instances and a
whole core on Arm instances, "up to 12.5 Gbps" is a burst rather than a
promise, and a bigger instance does not make a single-threaded Node.js
process faster.

The machine also explains production behavior that looks mysterious from
the application: throughput that stops scaling on a larger instance,
latency that climbs at 70% CPU, packets dropped while the bandwidth graph
is flat, or 150 ms added to every call because the API runs on another
continent from its users.

## Real-world usage

- **Netflix: a bigger instance, little more throughput.** In
  [Seeing through hardware counters](https://netflixtechblog.com/seeing-through-hardware-counters-a-journey-to-threefold-performance-increase-2721924a2822)
  (November 2022), a Java service moved from `m5.4xl` (16 vCPUs) to
  `m5.12xl` (48 vCPUs) and, at the same 55% CPU target, gained only about
  25% throughput. Hardware counters showed cache-line contention (false
  sharing); after the fix it reached "a 3.5x improvement".
- **Cloudflare: cores against cache.** The
  [Gen 13 server launch](https://blog.cloudflare.com/gen13-launch)
  (March 2026) moved to AMD EPYC Turin 9965 CPUs with up to 192 cores but
  2 MB of L3 per core, "one-sixth of Gen 12's allocation", for up to 2x
  throughput and 50% better performance per watt, possible because the
  Rust-based FL2 stack "removes the dependency on the larger cache".
- **Uber: moving a fleet to Arm.**
  [Adopting Arm at Scale](https://www.uber.com/blog/adopting-arm-at-scale-bootstrapping-infrastructure)
  (February 2025) adds Arm hosts on Oracle Cloud and Google Cloud to
  "reduce costs, improve price-performance, and secure hardware
  flexibility"; the hard part was building every image for both
  architectures, which roughly doubled build cost.
- **AWS Graviton5.** The
  [M9g announcement](https://aws.amazon.com/about-aws/whats-new/2026/06/ec2-m9g-m9gd-instances-graviton5-processors-available)
  (June 2026) claims up to 25% better compute than Graviton4-based M8g:
  every hardware generation changes what a vCPU is worth, so old sizing
  goes stale.

**Popular tools and providers:** `lscpu`, `lstopo`, `numactl`, `perf`,
`ethtool`, `fio`, AWS Compute Optimizer, `aws ec2 describe-instance-types`,
`gcloud compute machine-types list`, `az vm list-skus`; CPUs from Intel
(Xeon), AMD (EPYC), and Arm Neoverse designs (AWS Graviton, Azure
Cobalt, Google Axion, Ampere).

## How it works

### The four resources

| Resource | Hardware underneath | What runs out | How it shows up |
|---|---|---|---|
| CPU | Sockets, cores, hardware threads, caches | CPU time per second | High utilization, run queue above the vCPU count, rising latency |
| Memory | DIMMs per socket, memory bandwidth | Resident memory | Shrinking page cache, swapping, OOM kills |
| Storage I/O | Local NVMe or a network block device | IOPS, throughput, burst balance | High `iowait`, long `await` in `iostat` |
| Network I/O | A physical NIC shared through the hypervisor | Bandwidth, packets per second, tracked connections | Retransmits, drops, "allowance exceeded" counters |

The provider fixes the ratio (2, 4, or 8 GiB per vCPU, for example) and
caps disk and network per size, so a workload that needs far more of one
resource than the ratio gives pays for the others it does not use.

### CPU: sockets, cores, hardware threads, and vCPUs

A **socket** holds one processor package with many **cores**; current
server parts such as AMD EPYC 9005 ("Turin") and Intel Xeon 6 reach 128
to 192 cores per socket (Xeon 6 E-core parts such as the 6900E go up to
288), and large hosts have two sockets. With
**simultaneous multithreading** (SMT, Intel's Hyper-Threading), one core
exposes two **hardware threads** that share its execution units and
caches: when one stalls on memory, the other uses the idle units. The
gain is real but well short of a second core.

A **vCPU** is what the hypervisor gives your VM, and the providers
document what it maps to:

- **AWS:** "Each vCPU is a thread of either an Intel Xeon core or an AMD
  EPYC core", except Graviton, where each vCPU is a core. AMD's 7th
  generation families also run one thread per core: `m7a.large` has 2
  cores, `m7i.large` 1 core with 2 threads.
- **Google Cloud:** on most x86 "each vCPU is implemented as a single
  hardware thread"; on Arm (Axion, Ampere) "each vCPU maps to a physical
  core with no SMT".
- **Azure:** Cobalt 200 VMs present each vCPU as a full physical core.

![Diagram: on an Intel m7i.large, one physical core with shared execution units, L1 and L2 runs two hardware threads, and each becomes a vCPU, so 2 vCPUs equal 1 core. On an Arm c8g.large, two cores with their own L1 and L2 run one thread each, so 2 vCPUs equal 2 cores, as on Graviton, Cobalt, Axion, and m7a. Below, the memory hierarchy: L1 per core, 32 to 64 KiB, about 1 ns; L2 per core, 1 to 3 MiB, about 3 to 5 ns; shared L3, tens to hundreds of MiB, about 10 to 20 ns; local DRAM, about 80 to 120 ns; and remote DRAM on another socket, slower still. Data moves in 64-byte cache lines.](cores-threads-and-vcpus.svg)

Compare instances per core and per measured request, not per vCPU label.
Per-core speed is roughly instructions per cycle (IPC) times clock
rate, so a newer 2.8 GHz core can beat an older 3.5 GHz one. Turbo
clocks apply when few cores are busy; for a busy server the sustained
all-core clock matters. Families with the `z` option on AWS (such as
`m5zn` and `r7iz`) trade core count for clock speed, which helps
single-threaded work and per-core licensed software.

### Caches, memory latency, and NUMA

Cores are far faster than memory, so each has small private caches (L1,
L2) and shares an L3. Data moves in 64-byte **cache lines**; a miss all
the way to DRAM costs on the order of a hundred L1 hits. Two
consequences for code:

- **Working set size matters.** A hot structure that fits in cache is
  dramatically faster than one scattered across gigabytes of objects,
  which is why Cloudflare could only trade cache for cores after changing
  its software.
- **False sharing.** Two cores writing different variables in the same
  cache line force it to bounce between them; more cores make it worse,
  which is what capped Netflix's bigger instance.

**NUMA.** On a two-socket host each socket has its own memory, and
reaching the other socket's memory is slower. Small and medium instances
usually sit in one socket (`NUMA node(s): 1` in `lscpu`); the largest and
bare-metal sizes span two. For latency-sensitive services, pin one
process per NUMA node with `numactl`, or prefer smaller instances.

### x86 and Arm

| Processor | Architecture | Where you rent it |
|---|---|---|
| Intel Xeon, AMD EPYC | x86-64 | Every cloud and host; the widest software compatibility |
| AWS Graviton (Graviton4, Graviton5) | Arm64 | AWS families with `g`, such as `c8g` and `m9g` |
| Azure Cobalt (100, 200) | Arm64 | Azure sizes with `p`, such as `Dpsv6` and `Dpsv7` (Cobalt 200) |
| Google Axion | Arm64 | `C4A` and `N4A` (N4A generally available since January 2026) |
| Ampere Altra, AmpereOne | Arm64 | Oracle Cloud A1, A2, and A4 shapes, Hetzner CAX, Google `T2A` |

Moving TaskFlow to Arm: Node.js has official `arm64` builds and pure
JavaScript does not care, but **native modules** (image processing,
password hashing) need `arm64` binaries, and **container images** must be
built for `linux/arm64` or as multi-architecture images; an `amd64` image
on an Arm node fails with `exec format error` (see
[images, registries, and tagging](../../08-devops-and-deployment/docker/images-registries-and-tagging.md)).
Arm instances are usually priced below comparable x86 per vCPU, but
measure CPU milliseconds per request on both before switching.

### Memory, disks, and network

**Memory.** Providers list GiB (4 GiB is 4.29 GB), and the kernel keeps
some, so a 4 GiB instance shows about 3.7 GiB in `free -h`. Families are
defined by the ratio: compute optimized gives 1 to 2 GiB per vCPU (AWS
C, Azure F, Google `highcpu`), general purpose about 4 (AWS M, Azure D,
Google `standard`), memory optimized 8 or more (AWS R and X, Azure E and
M, Google `highmem`). Server memory is ECC (it corrects bit errors), and
spare memory works as page cache, so judge by `available`, not `free`.
An idle Express process starts around 50 MB of resident memory (RSS) and
grows with the V8 heap, buffers, and native allocations: measure RSS at
peak.

**Disks.** **Instance store** (local NVMe, the `d` option on AWS such as
`m8gd`) is fast and erased when the instance stops; **network block
storage** (EBS, Azure managed disks, Persistent Disk, Hyperdisk) survives
the instance, but both the volume and the instance size cap IOPS and
throughput. Details in [disks, RAID, and IOPS](../storage/disks-raid-and-iops.md).

**Network.** The physical NIC is shared by every VM on the host. AWS's
[instance network bandwidth](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network-bandwidth.html)
rules are typical:

- **"Up to" means burst.** Sizes with 16 vCPUs or fewer usually show "up
  to" a figure, have a lower **baseline**, and burst with network I/O
  credits "typically from 5 to 60 minutes"; `c5.large` is "Up to 10
  Gigabit" with a 0.75 Gbps baseline.
- **Destination limits.** Traffic through an internet gateway is limited
  to 5 Gbps below 32 vCPUs, and one TCP flow to 5 Gbps outside a cluster
  placement group.
- **Not only bandwidth.** Packets per second, tracked connections, and
  packets to link-local services (DNS, metadata) are capped too. AWS
  queues, then drops, excess packets, and the ENA driver counts it in
  `bw_in_allowance_exceeded`, `bw_out_allowance_exceeded`,
  `pps_allowance_exceeded`, `conntrack_allowance_exceeded`, and
  `linklocal_allowance_exceeded` (`ethtool -S eth0`).

Worked example: TaskFlow sends about 8 KB per response and receives 2 KB
per request, so 1,200 requests per second is about 12 MB/s (under 100
Mbit/s) across the fleet, far below any limit. A download service sending
5 MB files at 200 requests per second needs 1,000 MB/s, about 8 Gbit/s,
above the 5 Gbps internet limit of any instance under 32 vCPUs: large
files belong in object storage behind a [CDN](../cdn.md).

### Reading an instance name

| Provider | Example | How to read it |
|---|---|---|
| AWS | `c8g.xlarge` | series `c` (compute), generation `8`, option `g` (Graviton), size `xlarge` (4 vCPUs, 8 GiB) |
| AWS | `m7i`, `m7a`, `r8gd`, `c7gn` | `i` Intel, `a` AMD, `d` local NVMe, `n` network and EBS optimized; also `e` extra memory or storage, `z` high frequency, `flex` |
| Azure | `Standard_D4ps_v6` | family `D` (general purpose), 4 vCPUs, `p` Arm, `s` Premium SSD capable, version 6 |
| Azure | `E16ads_v5` | family `E` (memory), 16 vCPUs, `a` AMD, `d` local temp disk, `s` Premium SSD capable |
| Google Cloud | `c4a-standard-4` | series `c4a` (Axion), type `standard`, 4 vCPUs |

AWS sizes double as they go up (`large` 2 vCPUs, `xlarge` 4, `2xlarge`
8, and so on), and on-demand prices within a family scale roughly
linearly with size. Series letters include `M` general, `C` compute, `R`
memory, `X` and `U` very large memory, `I` and `D` storage, `T`
burstable, and `P`, `G`, `Inf`, `Trn` accelerators
([AWS naming](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html),
[Azure naming](https://learn.microsoft.com/en-us/azure/virtual-machines/vm-naming-conventions)).

### Sizing the TaskFlow API

Sizing is arithmetic on measured numbers:

1. **Measure at peak.** From the load balancer and the middleware in the
   practical examples: 1,200 requests per second in the busiest minute,
   6 ms of CPU per request, 50 ms mean latency (mostly MongoDB), and
   350 MB peak RSS per Node.js process.
2. **CPU at a target.** `1,200 x 0.006 s = 7.2` cores busy. At a 60%
   target: `7.2 / 0.6 = 12` vCPUs, one Node.js process per vCPU because
   JavaScript runs on one thread.
3. **Survive a zone loss.** With three zones, the two left after a
   failure must carry the peak: `12 / 2 = 6` vCPUs per zone, 18 in total
   (static stability).
4. **Pick the instance.** 350 MB per process per vCPU fits a
   compute-optimized ratio. Three `c8g.large` (2 vCPUs, 4 GiB) per zone
   is nine instances; after a zone loss, six carry the peak at 60%.
5. **Check memory.** Two processes at 350 MB plus about 800 MB for the
   OS and agents is 1.5 GB of 4 GiB; the rest is page cache.
6. **Check the rest.** MongoDB connections: 9 x 2 processes x a pool of
   10 = 180. In flight (Little's law, `L = lambda x W`):
   `1,200 x 0.05 s = 60` requests across 18 processes. Then prove it with
   a load test ([load testing fundamentals](../../08-devops-and-deployment/performance-and-reliability-testing/load-testing-fundamentals.md)).

Why 60% and not 100%: a busy CPU is a queue. In the simplest model (one
server, random arrivals, M/M/1), response time is service time divided
by `1 - utilization`, so a 10 ms request takes about 25 ms at 60%,
50 ms at 80%, and 100 ms at 90%. Many-core servers bend later but just
as sharply, and a 60% average contains seconds at 90%.

![Diagram: a line chart of response time as a multiple of service time against CPU utilization. The curve 1 / (1 - utilization) is nearly flat at low load, 2x at 50% and 2.5x at 60%, then rises to 5x at 80%, 10x at 90% and 20x at 95%. Bands mark 0 to 60% comfortable, 60 to 80% watch, and above 80% queueing explodes. A note says many-core servers bend later but just as sharply.](utilization-vs-queueing-delay.svg)

### Scaling up versus out, from the hardware side

- **Resizing needs a restart.** EC2 requires stopping an EBS-backed
  instance to change its type, Compute Engine requires a stop to change
  the machine type, and Azure restarts the VM (and may need to
  deallocate it). One server cannot scale up without downtime.
- **Bigger is not linear.** Price scales with size; throughput may not,
  because of shared cache, memory bandwidth, locks, garbage collection,
  and NUMA.
- **Smaller fails smaller.** Losing one of nine instances costs 11% of
  capacity; losing one of two costs half.

So for a stateless API, scale up until one instance comfortably runs a
few processes, then scale out.

### GPUs, briefly

A GPU runs thousands of arithmetic lanes in parallel: right for model
inference and training, video encoding, and rendering, useless for a
JSON API. AWS names them by accelerator (`g6` NVIDIA L4, `g6e` L40S,
`p5` H100, `p6-b200` and `p6-b300` Blackwell, plus AWS Inferentia `inf2`
and Trainium `trn2` and `trn3`); Azure has NC and ND series and Google
A-series and G2 machine types. For inference, GPU memory is the first
limit: an 8-billion-parameter model in 16-bit precision needs about 16 GB
for weights alone. Details in
[GPU capacity and scaling](../../06-ai-and-machine-learning/deployment-cost-and-performance/gpu-capacity-and-scaling.md).

### From one machine to the data center

**Inside a data center.** A data center is a building engineered to keep
servers powered, cooled, and connected:

- **Power:** utility feeds, switchgear, UPS batteries that bridge the
  seconds until diesel generators start, and two independent feeds (A
  and B) to every rack so one path can fail or be maintained.
- **Cooling:** hot and cold aisles, air handlers or chillers, and
  increasingly liquid cooling for dense GPU racks. Efficiency is
  measured as **PUE** (total facility power / IT power): Google reports
  a fleet-wide 1.09 for 2025, against a 1.54 survey average
  ([Google efficiency](https://datacenters.google/efficiency/)).
- **Network:** top-of-rack switches, a spine-leaf fabric, and a
  meet-me room where carriers and cloud on-ramps cross-connect.
- **Tiers:** the [Uptime Institute](https://uptimeinstitute.com/tiers)
  rates facilities from Tier I (basic capacity) and II (redundant
  components) to III (concurrently maintainable: any component can be
  serviced without an outage) and IV (fault tolerant).

**Zones and regions.** AWS defines an Availability Zone as "one or more
discrete data centers with redundant power, networking, and
connectivity", places a region's zones within 100 km of each other, and
builds every region with at least three
([regions and zones](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/));
in November 2026 it lists 39 regions and 124 zones. Azure availability
zones and Google Cloud zones play the same role: separate failure
domains a few milliseconds apart. Use zone IDs (`use1-az4`) rather than
names when comparing accounts. Designing across zones and regions is in
[multi-AZ and multi-region architecture](../../08-devops-and-deployment/load-balancing-and-multi-server/multi-az-and-multi-region-architecture.md).

**Closer to users.** AWS Local Zones put selected services in a metro
near users, Wavelength Zones put compute inside 5G carrier networks,
AWS Outposts and Azure Local put cloud-managed racks in your own
building, and CDN edge locations cache content and run edge functions
in hundreds of cities.

**Owning instead of renting.**

| Model | You own | Provider owns | Fits |
|---|---|---|---|
| On-premises | Building, power, hardware, network, staff | Nothing | Existing facilities, special hardware, strict control |
| Colocation | Servers and network gear | Space, power, cooling, physical security, carrier access | Large steady workloads with an ops team |
| Bare metal rental | Software only | The machine and the facility | Full hardware access without buying it |
| Cloud | Your workloads and data | Everything below the VM | Elastic, global, or fast-moving work |
| Hybrid | Some on-premises or colocated, some cloud, linked by VPN or private links | Split | Migration periods, data gravity, residency |

Colocation is priced by rack space, power (kW per rack), and
cross-connects; it is cheaper than cloud per unit of steady compute but
needs capital, hardware lead time, and people.

![Diagram: a region such as us-east-1 holds three Availability Zones, each with one or more data centers that have their own power, cooling and network, within 100 km of each other. Closer to users: Local Zones in a nearby metro, Wavelength Zones inside 5G carrier networks, Outposts or Azure Local racks in your building, and CDN edge locations; another region is a separate failure domain 50 to 160 ms away. Bottom row of minimum round-trip times, with light in fiber covering about 200 km per ms: microseconds on the same host, well under 1 ms in a zone, around 1 ms or less across zones, at least 56 ms New York to London, at least 157 ms US East to Sydney.](region-zone-and-edge-map.svg)

**Latency by distance.** Light in fiber travels at about 200,000 km/s,
so every 100 km of fiber adds about 1 ms of round-trip time, and real
routes are longer than the straight line. Great-circle minimums:

| Path | Distance | Minimum RTT |
|---|---|---|
| Northern Virginia to Dublin | 5,462 km | 55 ms |
| Frankfurt to Mumbai | 6,564 km | 66 ms |
| Frankfurt to Singapore | 10,258 km | 103 ms |
| Northern Virginia to Sydney | 15,674 km | 157 ms |

Round trips multiply. A first HTTPS request needs a TCP handshake, a TLS
1.3 handshake, and the request itself: three round trips, so a user in
Sydney calling an API in Virginia waits at least 470 ms before the
server does any work. An API that makes ten sequential database calls
across that distance adds 1.5 seconds. Fixes, in order: put the API and
its database in the same region and zone, choose the region nearest most
users, reuse connections, terminate TLS at a nearby edge, and cache
reads at the CDN.

**Choosing a region.** Weigh latency to most users, the laws that apply
to the data (see data residency in the multi-AZ lesson; sovereign
options such as the AWS European Sovereign Cloud, generally available
since January 2026 in Brandenburg, Germany, exist for EU requirements),
whether the services and instance types you need are offered there, and
price, which differs between regions.

## When to use and when not to use

| Workload profile | Pick | Avoid |
|---|---|---|
| Typical API that waits on a database | General purpose or compute optimized, small or medium sizes, several instances; Arm if images build for it | One huge instance; memory-optimized families |
| CPU-heavy work (image resizing, PDFs, compression) | Compute optimized; benchmark x86 against Arm | Burstable instances for sustained load |
| In-memory caches, large heaps | Memory optimized (8 GiB or more per vCPU) | Compute optimized: you buy cores you do not use |
| Self-managed databases | Memory optimized with fast local or provisioned storage | Instance store for the only copy of data |
| Large downloads, media | Object storage plus a CDN | Serving files from API instances |
| Mostly idle internal tools | Burstable (T, B, E2 shared-core) | Fixed-performance sizes idling all day |
| Model inference | GPU or accelerator instances sized by GPU memory | GPUs for ordinary web traffic |

Do not size by copying another team's instance type, by the vCPU count
alone, or by daily averages; size by measured CPU and memory per request
at your busiest minute, in the region nearest your users.

## Practical examples

### Inspect the hardware you got

```bash
# hw-inspect.sh: CPU topology, NUMA, memory, disks, and NIC limits (read-only)
lscpu | grep -E 'Model name|^CPU\(s\)|Thread|Core|Socket|NUMA node|L2|L3'
lscpu -e=CPU,CORE,SOCKET,NODE           # which vCPUs share a core, a socket, a NUMA node
free -h
lsblk -d -o NAME,SIZE,ROTA,MODEL        # EBS volumes appear as NVMe devices on Nitro
ethtool -S eth0 | grep allowance        # non-zero counters mean AWS shaped your traffic
```

Example output of `lscpu -e` on an `m7i.large`:

```text
CPU CORE SOCKET NODE
  0    0      0    0
  1    0      0    0
```

Both vCPUs report `CORE 0`: they are two threads of one core. On a
`c8g.large` they report cores 0 and 1.

### Measure CPU time per request in Express

CPU time per request is the most useful sizing number. Sample the
process's CPU time and the number of finished requests over the same
interval:

```js
// src/capacity-metrics.js: CPU time per request, memory, and event-loop load, logged every 10 s
import { performance } from "node:perf_hooks";

export function capacityMetrics({ intervalMs = 10_000, log = console.log } = {}) {
  let requests = 0;
  let lastCpu = process.cpuUsage();          // user + system microseconds since process start
  let lastElu = performance.eventLoopUtilization();
  let lastTime = performance.now();

  const timer = setInterval(() => {
    const now = performance.now();
    const cpu = process.cpuUsage(lastCpu);   // delta since the last sample
    const elu = performance.eventLoopUtilization(lastElu);
    const seconds = (now - lastTime) / 1000;
    const cpuMs = (cpu.user + cpu.system) / 1000;
    const mem = process.memoryUsage();

    log(JSON.stringify({
      msg: "capacity",
      rps: +(requests / seconds).toFixed(1),
      cpuMsPerRequest: requests ? +(cpuMs / requests).toFixed(2) : null,
      cpuCoresBusy: +(cpuMs / 1000 / seconds).toFixed(3),   // 1.0 = one full core
      eventLoopUtilization: +elu.utilization.toFixed(3),
      rssMB: Math.round(mem.rss / 1048576),
      heapUsedMB: Math.round(mem.heapUsed / 1048576),
    }));

    requests = 0;
    lastCpu = process.cpuUsage();
    lastElu = performance.eventLoopUtilization();
    lastTime = now;
  }, intervalMs);
  timer.unref();                              // never keep the process alive just for metrics

  return function countRequests(req, res, next) {
    res.on("finish", () => { requests += 1; });
    next();
  };
}
```

Register it before the routes with `app.use(capacityMetrics())`.
Example output from one process under load:

```text
{"msg":"capacity","rps":198.4,"cpuMsPerRequest":5.91,"cpuCoresBusy":1.173,"eventLoopUtilization":0.884,"rssMB":312,"heapUsedMB":141}
```

`cpuCoresBusy` can exceed 1.0 because libuv's thread pool and V8's
garbage collector use extra threads. `eventLoopUtilization` near 1.0
means the JavaScript thread is saturated: add processes, not a bigger
instance.

### The sizing calculator

```js
// scripts/size-fleet.js: from measured per-request costs to an instance count that survives losing a zone
// usage: node scripts/size-fleet.js
const input = {
  peakRps: 1200,             // busiest minute of the week, from the load balancer's metrics
  cpuMsPerRequest: 6,        // measured with capacity-metrics.js under realistic traffic
  meanLatencyMs: 50,         // mostly waiting on MongoDB
  targetCpu: 0.6,            // keep queueing delay low and leave room for spikes
  rssMBPerProcess: 350,      // peak RSS of one Node.js process, with headroom
  osAndAgentsMB: 800,        // kernel, systemd, log shipper, metrics agent
  poolPerProcess: 10,        // MongoDB driver maxPoolSize
  zones: 3,
  instances: [               // vCPU and GiB from the provider's instance-type tables
    { name: "c8g.large", vcpu: 2, gib: 4 },
    { name: "c8g.xlarge", vcpu: 4, gib: 8 },
    { name: "m8g.large", vcpu: 2, gib: 8 },
  ],
};

function size(p) {
  const busyCores = (p.peakRps * p.cpuMsPerRequest) / 1000;     // vCPU-seconds per second
  const vcpuNeeded = busyCores / p.targetCpu;                    // at the target utilization
  const inFlight = p.peakRps * (p.meanLatencyMs / 1000);         // Little's law: L = lambda x W
  // Static stability: the zones that remain after one fails must carry the whole peak.
  const vcpuPerZone = vcpuNeeded / (p.zones - 1);

  console.log({ busyCores, vcpuNeeded: +vcpuNeeded.toFixed(1), inFlight, vcpuPerZone });
  return p.instances.map((t) => {
    const perZone = Math.ceil(vcpuPerZone / t.vcpu);
    const count = perZone * p.zones;
    const processes = t.vcpu;                                    // one Node.js process per vCPU
    const memNeedMB = processes * p.rssMBPerProcess + p.osAndAgentsMB;
    return {
      instance: t.name,
      perZone,
      total: count,
      totalVcpu: count * t.vcpu,
      cpuAfterZoneLoss: +(busyCores / ((count - perZone) * t.vcpu)).toFixed(2),
      memFits: memNeedMB <= t.gib * 1024 * 0.85,                // keep 15% for page cache
      memNeedMB,
      dbConnections: count * processes * p.poolPerProcess,
    };
  });
}

console.table(size(input));
```

Output with Node.js 22 (table borders trimmed):

```text
{ busyCores: 7.2, vcpuNeeded: 12, inFlight: 60, vcpuPerZone: 6 }
instance     perZone  total  totalVcpu  cpuAfterZoneLoss  memFits  memNeedMB  dbConnections
c8g.large    3        9      18         0.6               true     1500       180
c8g.xlarge   2        6      24         0.45              true     2200       240
m8g.large    3        9      18         0.6               true     1500       180
```

`c8g.xlarge` rounds up to 24 vCPUs because capacity comes in 4-vCPU
steps, and `m8g.large` buys memory the service does not use, so
`c8g.large` is the tightest fit. Re-measure `cpuMsPerRequest` after every
major release.

### Compare instance types and check zones from the CLI

```bash
# What a vCPU is, memory, and network baseline for candidate types
aws ec2 describe-instance-types \
  --instance-types c8g.large m8g.large m7i.large m7a.large \
  --query "InstanceTypes[].[InstanceType, VCpuInfo.DefaultCores, VCpuInfo.DefaultThreadsPerCore, MemoryInfo.SizeInMiB, NetworkInfo.NetworkCards[0].BaselineBandwidthInGbps]" \
  --output table

# Zone names and the IDs that are stable across accounts
aws ec2 describe-availability-zones --region us-east-1 \
  --query "AvailabilityZones[].[ZoneName, ZoneId]" --output table

# Which zones offer the instance type you picked (not every type is in every zone)
aws ec2 describe-instance-type-offerings --region us-east-1 \
  --location-type availability-zone-id \
  --filters Name=instance-type,Values=c8g.large --output table

# Rough RTT to a region: time_connect is one TCP handshake, about one round trip
curl -s -o /dev/null -w '%{time_connect}\n' https://ec2.ap-southeast-2.amazonaws.com/
```

## Best practices

- Measure CPU milliseconds and peak RSS per request for each service;
  re-measure after major releases and hardware generation changes.
- Size the busiest minute at a 60 to 70% CPU target, then add a zone's
  worth of spare capacity.
- Compare instances per core and per measured request, not per vCPU
  label or headline clock.
- Run one Node.js process per vCPU, and prefer several small or medium
  instances to one large one for stateless APIs.
- Pick the family by your measured memory-to-CPU ratio.
- Build multi-architecture images so x86 and Arm are interchangeable.
- Watch burst balances and ENA allowance counters, not only utilization.
- Run the API in the region nearest most users, with its database in the
  same region; push cacheable content to the edge.

## In production

- **CPU looks moderate but latency rises with traffic.**
  *Detect:* 50% instance CPU, but `mpstat -P ALL 1` shows one vCPU at
  100% and `eventLoopUtilization` near 1.0. *Cause:* one Node.js process
  on a multi-vCPU instance. *Fix:* one process per vCPU behind nginx or
  the cluster module, or smaller instances.
- **A larger instance brings far less throughput than expected.**
  *Detect:* three times the vCPUs, a fraction more requests at the same
  CPU target. *Cause:* locks, false sharing, garbage collection, or a
  NUMA boundary. *Fix:* profile with `perf stat`, fix the hot spot, or
  scale out with the smaller size.
- **Packets are dropped at peak while bandwidth graphs look fine.**
  *Detect:* rising `pps_allowance_exceeded` or `bw_out_allowance_exceeded`
  in `ethtool -S eth0`; one-minute averages hide microbursts. *Cause:*
  an instance allowance. *Fix:* a larger or network-optimized size,
  keep-alive and batching, or more instances.
- **The service slows after hours of good performance.**
  *Detect:* `CPUCreditBalance`, network baseline, or EBS `BurstBalance`
  hit zero. *Cause:* a burst allowance ran out. *Fix:* size for the
  baseline; move steady load off burstable types (see
  [virtualization and hypervisors](virtualization-and-hypervisors.md)).
- **OOM kills after a move to a "faster" family.**
  *Detect:* "Out of memory: Killed process" in `journalctl -k` after
  switching from `m` to `c` instances. *Cause:* half the memory per vCPU.
  *Fix:* recompute processes x RSS, or pick the family by memory ratio.
- **Every API call from Asia takes 300 ms or more.**
  *Detect:* `curl -w` from the users' region shows `time_connect` near
  150 ms; server-side latency is low. *Cause:* the API runs on another
  continent. *Fix:* reuse connections, terminate TLS at a nearby CDN
  edge, cache reads, or add a region near those users.

## Important terminology

- **Core / hardware thread / SMT:** an independent processing unit, and
  the two threads a core runs when simultaneous multithreading is on.
- **vCPU:** the CPU unit a VM gets; a thread on most x86 instances, a
  core on Arm instances.
- **Cache line:** the 64-byte unit moved between memory and caches.
- **False sharing:** cores contending for one cache line while writing
  different variables in it.
- **NUMA:** memory attached to another socket is slower to reach.
- **Instance store:** local disks that vanish with the instance.
- **Baseline and burst:** the sustained level of a resource and the
  temporary higher level allowed by credits.
- **Little's law:** items in a system = arrival rate x time in system.
- **Static stability:** enough spare capacity that losing a zone needs
  no emergency scaling.
- **Availability Zone:** one or more data centers in a region with
  independent power, cooling, and network.
- **PUE:** total facility power divided by IT power.
- **Colocation:** renting space, power, and cooling for your own servers.

## Common mistakes and misconceptions

- Treating a vCPU as a core when comparing x86 and Arm prices.
- Sizing from a daily average instead of the busiest minute, or planning
  for 90% CPU.
- Running one Node.js process on a multi-vCPU instance.
- Assuming "up to 12.5 Gbps" is sustained bandwidth.
- Buying compute-optimized instances for memory-hungry services, or the
  reverse.
- Scaling up a single server instead of adding a second one.
- Comparing zone names, not zone IDs, across AWS accounts.

## Revision questions

1. What does a vCPU map to on `m7i.large`, `m7a.large`, and
   `c8g.large`, and why does it matter for price comparisons?
2. Why can three times the vCPUs bring only 25% more throughput?
3. Calculate: an API peaks at 900 requests per second using 8 ms of CPU
   each. How many vCPUs at a 60% target, and how many 2-vCPU instances
   across three zones survive a zone loss? (900 x 0.008 = 7.2 busy; 12
   vCPUs; 6 per zone = 3 instances; 9 in total.)
4. Using M/M/1, what is the response time of a 20 ms request at 80%
   utilization? (20 / (1 - 0.8) = 100 ms.)
5. Which ENA counters show AWS dropping packets because of an instance
   limit?
6. A user 8,000 km from the API makes a first HTTPS request. What is the
   minimum time before the server starts work? (8,000 km is about 80 ms
   RTT; three round trips, about 240 ms.)
7. What is the difference between an Availability Zone, a Local Zone,
   and a CDN edge location?
8. When is colocation cheaper than cloud, and what does it cost you
   instead?

## Further learning

- [Amazon EC2 instance type naming conventions](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html)
- [Amazon EC2 instance network bandwidth](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network-bandwidth.html)
- [Compute Engine CPU platforms](https://docs.cloud.google.com/compute/docs/cpu-platforms)
- [AWS Regions and Availability Zones](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/)
- [Uptime Institute Tier Classification System](https://uptimeinstitute.com/tiers)
- Next: [virtualization and hypervisors](virtualization-and-hypervisors.md). Back to the [servers overview](../servers.md).
