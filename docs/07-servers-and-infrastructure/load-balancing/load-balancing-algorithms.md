# Load Balancing Algorithms

A load balancing algorithm answers one question many thousands of times a
second: which backend gets this connection or this request? The answer can
ignore load entirely (round robin, random), count work in progress (least
connections, least outstanding requests), measure latency (EWMA), ask the
servers (reported utilization, probes), or hash something about the
request so the same key keeps reaching the same server (IP hash,
consistent hashing, rendezvous, jump, Maglev).

This lesson goes underneath the algorithm table in
[load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md):
the queueing math that explains why the choice matters, how smooth
weighted round robin and earliest-deadline scheduling interleave weights,
why least-loaded balancing herds when information is stale, how Peak EWMA
reacts to a slow server, how each hashing scheme trades balance against
disruption and lookup cost, subsetting, and bounded loads. Every algorithm
comes with runnable Node.js code and measured results, and a matrix shows
which proxies and clouds implement which. The step-by-step walk through
Maglev's table and shuffle sharding is in
[how top companies run at scale](../../08-devops-and-deployment/load-balancing-and-multi-server/how-top-companies-run-at-scale.md).

## Why it matters

The algorithm decides how much hardware a latency target needs. In the
simulation on this page, ten backends at 80% utilization gave a mean
latency of 50 ms with random choice and 14 ms with least outstanding
requests; with a heavy-tailed request mix the p99 was 1.7 s against
0.28 s. The wrong algorithm feels exactly like too few servers.

Hashing mistakes cost differently: with `hash(key) mod N`, adding an
eleventh cache server moves 91% of keys, and the database takes the
misses. And many balancers acting on stale load numbers turn the "smart"
algorithm into the worst one.

## Real-world usage

- **Google SRE book.** The chapter
  [Load Balancing in the Datacenter](https://sre.google/sre-book/load-balancing-datacenter/)
  shows why random subsetting is uneven ("the least loaded backend has
  just 63% of the average load"), gives the deterministic subsetting
  algorithm used on this page, and describes "sinkholing" by failing
  backends that answer errors fast.
- **YouTube and Prequal.** The NSDI 2024 paper
  [Load is not what you should balance: Introducing Prequal](https://www.usenix.org/conference/nsdi24/presentation/wydrowski)
  describes choosing servers by probed requests in flight and latency,
  and reports "dramatically decreased tail latency" for a YouTube service
  that previously used weighted round robin.
- **Vimeo and HAProxy.** Google's research blog post
  [Consistent Hashing with Bounded Loads](https://research.google/blog/consistent-hashing-with-bounded-loads/)
  (2017) explains that Vimeo implemented the algorithm in HAProxy and
  that it helped "decrease the cache bandwidth by a factor of almost 8".

**Popular tools and providers:** Nginx and NGINX Plus, HAProxy, Envoy,
Traefik, Caddy, Linux IPVS, Cilium, gRPC client libraries, Linkerd and
Finagle, AWS Application and Network Load Balancers, Google Cloud Load
Balancing, and Azure Load Balancer.

## How it works

### What every algorithm decides

| Question | Options | Consequence |
|---|---|---|
| What is balanced? | Connections (L4) or requests (L7) | One HTTP/2 connection can carry thousands of requests; per-connection balancing cannot split them |
| Does it use load? | Static (round robin, hashing) or dynamic | Static is predictable and stateless; dynamic reacts to slow or busy servers |
| Which load signal? | Open connections, requests in flight, latency, server-reported utilization, probes | Each signal is a proxy for "how long will my request wait here?" |
| Where is it measured? | Locally by each balancer, or shared | Local counts are exact but partial; shared counts are complete but stale |
| Does a key need a home? | No, or yes (cache, shard, session) | Hashing keeps keys in place but cannot react to load unless bounded |

### Why the choice matters: a little queueing theory

Treat each backend as a queue that serves `mu` requests per second while
`lambda` arrive. For a single queue with random (Poisson) arrivals and
random service times (an M/M/1 queue), the mean time in the system is:

```text
W = 1 / (mu - lambda)

10 backends, each mu = 100 req/s (10 ms per request), total load 800 req/s (80%)

Random choice: each backend is its own M/M/1 queue with lambda = 80
  W = 1 / (100 - 80) = 0.050 s = 50 ms

Perfect pooling (one shared queue, 10 servers, an M/M/10 queue, Erlang C):
  probability of waiting C = 0.409
  W = 1/mu + C / (10 x mu - lambda) = 10 ms + 0.409 / 200 s = 12.0 ms

Little's law ties the signals together: requests in flight L = lambda x W
  a backend at 80 req/s with W = 50 ms holds 4 requests in flight on average
```

Random choice wastes capacity because one backend can have a queue while
another sits idle. An algorithm that sends each request to the backend
with the fewest requests in flight ("join the shortest queue")
approximates the shared queue. A deterministic simulation of exactly this
setup (the script is in the practical examples) gives:

| Algorithm | Exponential service times: mean, p99 | Heavy tail (2% take 250 ms): mean, p99 |
|---|---|---|
| Random | 49.7 ms, 236 ms | 290.9 ms, 1,661 ms |
| Round robin | 29.5 ms, 135 ms | 234.8 ms, 1,269 ms |
| Power of two choices | 21.0 ms, 81 ms | 71.5 ms, 501 ms |
| Least outstanding requests | 13.6 ms, 59 ms | 26.3 ms, 276 ms |

Random matches the M/M/1 formula, and least outstanding requests lands
close to the pooled bound of 12 ms. Round robin spaces arrivals out but
cannot see a backend stuck behind a 250 ms request, so with a heavy tail
it is barely better than random.

### Round robin and weighted round robin

Plain round robin keeps a pointer and moves it on each pick. Two details
matter in practice:

- **Many balancers start together.** If every balancer or worker starts
  its pointer at backend 0, the first requests after a deploy all land
  there. Start at a random position.
- **State is per balancer.** Nginx keeps it per worker process unless the
  upstream has a shared `zone`; ten balancers each doing perfect round
  robin still produce a random-looking mix at the backend.

**Weights** let a server with twice the capacity take twice the requests.
The naive way (send `a` five times, then `b`, then `c`) sends bursts.
Nginx uses **smooth weighted round robin**, visible in its source as
`current_weight += effective_weight` for every peer, then
`best->current_weight -= total` for the winner:

![Diagram: a table of seven picks for servers a, b, and c with weights 5, 1, and 1; each step every server adds its weight, the largest value wins, and the winner subtracts the total of 7; the winners are a, a, b, a, c, a, a, and after seven steps every value is back to 0; a side panel states the three-step rule; two strips compare plain weighted round robin, a a a a a b c, with the smooth sequence a a b a c a a.](smooth-weighted-round-robin.svg)

Nginx adds one more trick in the same file: when a request to a peer
fails, its `effective_weight` drops by `weight / max_fails`, and it climbs
back by one on every later selection, so a flaky server loses traffic
gradually and regains it gradually.

Other weighted schedulers:

- **Earliest deadline first (EDF).** Each backend has a "deadline" that
  advances by `1 / weight` every time it is picked; the smallest deadline
  wins. Traefik documents EDF for its weighted round robin, and gRPC's
  `weighted_round_robin` policy uses an EDF scheduler. It handles
  fractional and frequently changing weights well.
- **Weighted random.** Pick with probability proportional to weight. No
  state at all, and many balancers together still converge on the right
  shares; AWS ALB's `weighted_random` works this way.
- **HAProxy** offers `roundrobin` (dynamic weights, "limited by design to
  4095 active servers per backend") and `static-rr` (no limit, static
  weights). Since HAProxy 3.3, a backend without `balance` uses `random`
  with two draws; up to 3.2 the default was `roundrobin`.

### Least connections and least outstanding requests

These algorithms pick the backend with the least work in progress:

| Variant | Score (lowest wins) | Where |
|---|---|---|
| Least connections | Open connections | Nginx `least_conn`, HAProxy `leastconn`, IPVS `lc` |
| Weighted least connections | Connections / weight | IPVS `wlc` (its default), Nginx and HAProxy with weights |
| Shortest expected delay | (connections + 1) / weight | IPVS `sed` |
| Least outstanding requests | Requests in flight | AWS ALB `least_outstanding_requests`, Envoy `LEAST_REQUEST`, Caddy `least_conn` |

Connections and requests are different signals: an idle keep-alive
connection carries no work, and one HTTP/2 connection can carry a hundred
requests, so for HTTP "requests in flight" is the honest measure. HAProxy's manual
says `leastconn` suits very long sessions (LDAP, SQL) but is "not very
well suited for protocols using short sessions such as HTTP".

Three failure modes to know:

- **The new-server burst.** A backend that just joined has zero
  connections and gets every new request while its caches are cold. Slow
  start or two random choices soften this.
- **Sinkholing.** A broken backend that returns `500` in one millisecond
  always has the fewest requests in flight and attracts more traffic. The
  Google SRE book's fix is to "count recent errors as if they were active
  requests"; outlier detection (ejecting a backend with too many errors)
  does the same job.
- **Weights with Envoy.** Envoy's least request balancer samples two hosts
  when all weights are equal; with unequal weights it switches to a
  weighted schedule where each host's effective weight is
  `weight / (active_requests + 1) ^ active_request_bias` (bias 1.0 by
  default; 0 turns it into weighted round robin).

### Random and the power of two choices

Throw `n` requests at `n` backends at random and the busiest one ends up
with about `ln n / ln ln n` of them. Pick two at random and use the less
loaded, and the maximum drops to about `ln ln n / ln 2`, an exponential
improvement; `d` choices give `ln ln n / ln d`, so the second choice does
almost all the work. This is the result surveyed in
[The Power of Two Random Choices](https://www.eecs.harvard.edu/~michaelm/postscripts/handbook2001.pdf).

On one balancer with exact counts, two choices lose to a full least-loaded
scan (21.0 ms against 13.6 ms above). Their real value appears with
**many balancers and stale information**. Each balancer knows its own
requests exactly, but it only learns about everyone else's through
periodic load reports or health check data. In the simulation below, 20
balancers each receive a refreshed view of the backends' queue lengths
every 50, 250, or 1,000 ms and add only their own sends in between:

![Diagram: mean latency for random, power of two choices, and least outstanding requests: 49.7, 21.0, and 13.6 ms with exact counts; 49.9, 27.8, and 24.9 ms with counts 50 ms old; 49.0, 53.0, and 72.8 ms with counts 250 ms old; and 49.8, 143.3, and 318.5 ms with counts 1 s old, so stale information makes the load-aware algorithms worse than random.](herd-behavior-stale-load.svg)

This is **herd behavior**: every balancer sees the same backend as least
loaded and floods it until the next refresh. Michael Mitzenmacher's paper
[How useful is old information?](https://www.eecs.harvard.edu/~michaelm/postscripts/tpds2000.pdf)
(IEEE Transactions on Parallel and Distributed Systems, 2000) shows the
same effect analytically.
Two random choices herd much less, because two balancers rarely sample the
same pair; but with stale information they lose to plain random too,
slightly at 250 ms (53.0 against 49.0 ms in the chart above) and badly
at 1 s.
That is why Envoy's least request balancer, HAProxy's `random`, Nginx's
`random two`, Traefik's `p2c`, and Caddy's `random_choose 2` all sample
two backends instead of scanning all of them.

### Latency-aware balancing: EWMA and Peak EWMA

Counting requests in flight treats all backends as equally fast. A
**latency-aware** balancer keeps an exponentially weighted moving average
(EWMA) of each backend's response time, in which older samples fade:

```text
w     = exp(-elapsed / tau)               tau: decay time, 10 s in Finagle and Envoy's peak_ewma
ewma  = ewma x w + rtt x (1 - w)          when the new sample is lower (slow to trust improvement)
ewma  = rtt                               when the new sample is higher (a peak is believed at once)
cost  = ewma x (in flight + 1)            pick the lower cost of two random backends
```

The "peak" rule makes the balancer pessimistic: one slow response raises
the estimate immediately, while good responses lower it gradually. Twitter's
Finagle offers "P2C + Peak EWMA", Linkerd balances HTTP and gRPC requests
with an EWMA of latency, Envoy ships a contrib `peak_ewma` policy (marked
work in progress) with
exactly the cost above, and Tower (the Rust library under the Linkerd
proxy) decays an idle backend's estimate toward zero so it gets tried
again. A three-backend simulation in which backend `c` slows from 20 ms to
200 ms for ten seconds, at 200 requests per second:

| Algorithm | Share sent to the slow backend | Mean latency during the spike | Share 5 to 10 s after it recovered |
|---|---|---|---|
| Round robin | 33.4% | 80 ms | 33.4% |
| Two choices, requests in flight | 7.6% | 34 ms | 33.9% |
| Two choices, Peak EWMA (tau 10 s) | 0.3% | 21 ms | 6.6% |

Peak EWMA protects users almost perfectly and pays by forgiving slowly:
ten seconds after recovery the backend still gets a fifth of its share.
Other latency-aware options: Nginx `least_time header | last_byte` (open
source since 1.31.0, NGINX Plus before) and Traefik's `leasttime`, which
scores `(average response time x (1 + active connections)) / weight`.

### Server-reported load and probing

Counts and latencies are measured from the outside. The next step is to
let servers report how loaded they are:

- **Google's weighted round robin** (SRE book): backends report query
  rate, errors, and utilization; clients score each backend.
- **gRPC `weighted_round_robin`**: servers send ORCA load reports; the
  client computes `weight = qps / (utilization + (eps / qps) x
  error_utilization_penalty)` and schedules with EDF. A new endpoint's
  weight is ignored for a 10-second blackout period, and weights expire
  after 3 minutes without reports.
- **Google Cloud** backend services offer `WEIGHTED_ROUND_ROBIN` from
  custom metrics and, for passthrough Network Load Balancers,
  `WEIGHTED_MAGLEV`, where health check responses carry an
  `X-Load-Balancing-Endpoint-Weight` header.
- **AWS ALB Automatic Target Weights:** with `weighted_random`, anomaly
  mitigation compares each target's error rate with its peers (it needs
  at least three healthy targets) and reduces traffic to anomalous ones,
  adjusting every five seconds.
- **Prequal** (YouTube): clients probe a few servers per query, keep a
  pool of recent replies, call a server "hot" if its requests in flight
  exceed a quantile threshold, and pick the "cold" server with the lowest
  latency (or, if all are hot, the one with the fewest requests in flight).

### Hashing for affinity

Some traffic needs a home: a cache server that already holds the object,
a shard that owns the tenant, a server holding a session. Hashing gives
every balancer the same answer with no shared state.

**Simple hashes.** Nginx `ip_hash` uses "the first three octets of the
client IPv4 address, or the entire IPv6 address", so a whole `/24`
network (often one carrier-grade NAT) lands on one server. HAProxy can
hash `source`, `uri`, `url_param`, `hdr(name)`, `rdp-cookie`, or any
sample expression with `hash`.

**Modulo hashing** (`hash mod N`) is perfectly balanced but unstable: going
from `N` to `N + 1` servers keeps a key in place only when
`hash mod N == hash mod (N + 1)`, which is true for `1 / (N + 1)` of keys.
From 10 to 11 servers, 10/11 = 91% of keys move; the measurement below
shows 90.9%.

**Consistent hashing on a ring** (Karger and others, 1997) places servers
at points on a circle of hash values; a key belongs to the first point
clockwise from its own hash. Adding a server moves only the keys in the
arcs it takes over, about `1 / N`. One point per server gives very uneven
arcs, so each server gets many **virtual nodes**; a server's share is then
a sum of `v` random arcs with a relative spread of about `1 / sqrt(v)`.
Measured with 10 servers, the busiest held 3.28, 1.82, 1.20, 1.15, and
1.06 times the average with 1, 10, 100, 160, and 1,000 points. Nginx uses
160 points per unit of weight (its `hash ... consistent` method is
ketama-compatible, built with CRC32). HAProxy's `hash-type consistent`
uses a tree of server occurrences and warns that every balancer must use
the same server IDs to agree.

**Rendezvous (highest random weight) hashing** (Thaler and Ravishankar)
scores every server with `hash(key, server)` and picks the highest: no
ring and near-perfect balance, but one hash per server per lookup. For
weights, `score = -weight / ln(u)` with `u` the hash scaled into (0, 1).
Traefik's `hrw` and GitHub's GLB Director use it; shuffle sharding keeps
the top `k` servers.

**Jump consistent hash** (Lamping and Veach, Google, 2014) is a seven-line
loop that maps a 64-bit key to a bucket number in `O(ln n)` time with no
memory. Its limit: buckets are numbered `0..n-1` and can only be added or
removed at the end, so it suits data shards, not a pool where any server
can fail.

**Maglev hashing** (Google, NSDI 2016) fills a fixed lookup table whose
size is a prime much larger than the number of backends; each backend
takes turns claiming slots in its own pseudo-random order. Lookups are one
array read and balance is almost perfect, at the cost of rebuilding the
table on every change and slightly more disruption than a ring: Envoy's
documentation says removing a host moves "about double" the keys of ring
hash. Envoy uses a 65,537-entry table by default, Cilium 16,381, and Linux
IPVS offers it as the `mh` scheduler.

![Diagram: a hash ring with points for servers A, B, and C, where key k belongs to the next point clockwise; a new server D takes only the keys in the short arc before its point; beside it, a table for 10 servers and 200,000 keys: modulo moves 90% of keys when one server leaves, while a ring with 160 points, rendezvous, jump hash, and Maglev move about 10%, with max to mean load from 1.01 to 1.15, and a ring with one point per server reaches 3.28.](consistent-hashing-compared.svg)

### Bounded loads: consistent hashing that respects capacity

Consistent hashing ignores load. With popular keys (a viral video, a
large tenant) one server takes far more than its share. **Consistent
hashing with bounded loads** (Mirrokni, Thorup, and Zadimoghaddam) caps
every server at `ceil((1 + epsilon) x average load)`; a key whose server
is full moves clockwise to the next server with room. Each insertion or
removal moves only `O(1 / epsilon^2)` other keys, independent of the
number of servers.

A run with 20,000 requests in flight for 1,000 keys with Zipf-like
popularity, on 10 servers:

| Mapping | Busiest server / average | Requests sent past their first choice |
|---|---|---|
| Ring, 160 points | 2.26 | 0% |
| Bounded, epsilon = 0.5 | 1.50 | 10.4% |
| Bounded, epsilon = 0.25 | 1.25 | 21.0% |

A tighter bound protects the hot server but sends more requests to a
server that has not cached the object yet. HAProxy implements it as
`hash-balance-factor` ("Reasonable values are from 125 to 200", where 150
means 1.5 times the average) and Envoy as `hash_balance_factor` for ring
hash and Maglev.

### Subsetting: not every client talks to every backend

With 2,000 client instances and 500 backends, full mesh connectivity
means 1,000,000 connections, each costing memory and health checks at
both ends. **Subsetting** gives each client a subset; the Google SRE book
reports subsets of 20 to 100 backends. Random subsets are uneven: with
300 clients, 300 backends, and subsets of 30, a run gave backends between
17 and 42 clients each. **Deterministic subsetting** groups clients into
rounds; every round shuffles the backend list with the round number as
the seed and hands out disjoint slices, so every backend gets exactly the
average. Google Cloud internal load balancers
offer backend subsetting for large backend counts.

### Which proxies implement which

| Balancer | Algorithms | Notes |
|---|---|---|
| Nginx (open source) | Smooth weighted round robin (default), `least_conn`, `ip_hash`, `hash` (`consistent` = ketama), `random [two least_conn]`, `least_time` (1.31.0+) | `random two least_time` remains NGINX Plus; `slow_start` is NGINX Plus only |
| HAProxy 3.4 | `random` (default, 2 draws), `roundrobin`, `static-rr`, `leastconn`, `first`, `source`, `uri`, `url_param`, `hdr`, `hash`, `rdp-cookie` | `hash-type map-based` or `consistent`; `hash-balance-factor` for bounded loads |
| Envoy | `ROUND_ROBIN`, `LEAST_REQUEST` (P2C), `RANDOM`, `RING_HASH`, `MAGLEV`, extensions (client-side weighted round robin, contrib Peak EWMA) | Panic threshold 50% |
| Traefik v3 | `wrr` (default, EDF), `p2c`, `hrw`, `leasttime` | Strategy per service |
| Caddy | `random` (default), `random_choose n`, `round_robin`, `weighted_round_robin`, `least_conn`, `first`, `ip_hash`, `client_ip_hash`, `uri_hash`, `query`, `header`, `cookie` | `least_conn` counts requests |
| AWS ALB | `round_robin` (default), `least_outstanding_requests`, `weighted_random` (with anomaly mitigation) | Slow start only with round robin |
| AWS NLB | Flow hash of protocol, addresses, ports, and TCP sequence number; QUIC by connection ID | One target per connection |
| Google Cloud | `ROUND_ROBIN` (default), `LEAST_REQUEST`, `RING_HASH`, `RANDOM`, `MAGLEV`, `WEIGHTED_MAGLEV`, `WEIGHTED_ROUND_ROBIN`, `ORIGINAL_DESTINATION` | Support differs by load balancer type |
| Azure Load Balancer | Five-tuple hash; Client IP (2-tuple) or Client IP and protocol (3-tuple) | Recomputed when the pool changes |
| Linux IPVS | `rr`, `wrr`, `lc`, `wlc` (default), `lblc`, `lblcr`, `dh`, `sh`, `sed`, `nq`, `fo`, `ovf`, `mh` | Per connection, in the kernel |
| gRPC clients | `pick_first` (default), `round_robin`; per language also `weighted_round_robin`, `ring_hash` | Per request |
| Linkerd | EWMA of latency, per request for HTTP and gRPC | Per connection for plain TCP |

## When to use and when not to use

| Situation | Use | Avoid |
|---|---|---|
| HTTP API, request costs vary, one or few balancers | Least outstanding requests | Round robin |
| Many independent balancers or sidecars | Power of two choices, or Peak EWMA | Global least-loaded on stale data |
| Backends of different speeds or generations | Weights, latency-aware (EWMA, `least_time`), or reported utilization | Equal shares |
| Long-lived connections (WebSockets, databases) | Least connections | Per-request metrics that do not apply |
| Identical, cheap, uniform requests | Round robin or random | Complex signals you do not need |
| Cache tier or sharded state | Consistent hashing (ring or Maglev), with bounded loads for hot keys | Modulo hashing; IP hash behind NAT |
| Numbered storage shards that only grow | Jump hash | Jump hash for a pool where any server can fail |
| Thousands of clients and backends | Deterministic subsetting plus a dynamic algorithm | Full mesh of connections |

## Practical examples

### The algorithms as one module

The algorithms as a plain ES module with no dependencies (least
outstanding requests is inline in the simulation below and in the tiny
balancer on the [overview page](../load-balancing.md)):

```js
// lb-lab/algorithms.mjs: balancing algorithms as small, testable functions (Node.js 22+)
// 32-bit hash of a string: FNV-1a plus the MurmurHash3 finalizer for good bit mixing.
// Real proxies use xxHash, MurmurHash, or CRC32; any well-mixed hash works.
export function h32(text) {
  let h = 0x811c9dc5;
  for (let i = 0; i < text.length; i++) {
    h ^= text.charCodeAt(i);
    h = Math.imul(h, 0x01000193);
  }
  h ^= h >>> 16; h = Math.imul(h, 0x85ebca6b);
  h ^= h >>> 13; h = Math.imul(h, 0xc2b2ae35);
  h ^= h >>> 16;
  return h >>> 0;
}

// 1. Round robin with a random starting point, so many balancers do not start in lockstep
export function roundRobin(backends) {
  let next = Math.floor(Math.random() * backends.length);
  return () => backends[next++ % backends.length];
}

// 2. Smooth weighted round robin (the method in nginx's ngx_http_upstream_round_robin.c)
export function smoothWeighted(weights) {
  const peers = Object.entries(weights).map(([name, weight]) => ({ name, weight, current: 0 }));
  const total = peers.reduce((sum, p) => sum + p.weight, 0);
  return () => {
    let best = null;
    for (const p of peers) {
      p.current += p.weight;                       // everyone earns its weight
      if (!best || p.current > best.current) best = p;
    }
    best.current -= total;                         // the winner pays the total back
    return best.name;
  };
}

// 3. Power of two choices: sample two distinct backends, keep the less loaded one
export function powerOfTwo(backends, load) {
  const i = Math.floor(Math.random() * backends.length);
  let j = Math.floor(Math.random() * (backends.length - 1));
  if (j >= i) j++;
  const a = backends[i];
  const b = backends[j];
  return load(a) <= load(b) ? a : b;
}

// 4. Peak EWMA (Finagle, Linkerd, Envoy contrib): cost = latency estimate x (in flight + 1)
export class PeakEwma {
  constructor({ decayMs = 10_000, initialMs = 100 } = {}) {
    this.decayMs = decayMs;
    this.initialMs = initialMs;
    this.stats = new Map(); // backend -> { ewma, stamp, inflight }
  }
  #get(b) {
    if (!this.stats.has(b)) this.stats.set(b, { ewma: this.initialMs, stamp: 0, inflight: 0 });
    return this.stats.get(b);
  }
  observe(b, rttMs, now) {
    const s = this.#get(b);
    if (rttMs > s.ewma) {
      s.ewma = rttMs;                              // a peak is believed at once
    } else {
      const w = Math.exp(-(now - s.stamp) / this.decayMs); // older estimate counts less
      s.ewma = s.ewma * w + rttMs * (1 - w);       // improvements decay in slowly
    }
    s.stamp = now;
  }
  cost(b, now) {
    const s = this.#get(b);
    s.ewma *= Math.exp(-(now - s.stamp) / this.decayMs); // decay toward 0 while idle (as Tower does),
    s.stamp = now;                                         // so a recovered backend is tried again
    return s.ewma * (s.inflight + 1);
  }
  start(b) { this.#get(b).inflight++; }
  finish(b) { this.#get(b).inflight--; }
  pick(backends, now) { return powerOfTwo(backends, (b) => this.cost(b, now)); }
}

// 5. Modulo hashing (for comparison only)
export const modulo = (backends) => (key) => backends[h32(key) % backends.length];

// 6. Consistent hashing ring with virtual nodes (ketama style: nginx uses 160 points per weight)
export function ring(backends, vnodes = 160) {
  const points = [];
  for (const b of backends) {
    for (let v = 0; v < vnodes; v++) points.push({ at: h32(`${b}#${v}`), b });
  }
  points.sort((x, y) => x.at - y.at);
  const ats = points.map((p) => p.at);
  return (key) => {
    const k = h32(key);
    let lo = 0;
    let hi = ats.length;                           // binary search: first point >= k
    while (lo < hi) {
      const mid = (lo + hi) >>> 1;
      if (ats[mid] < k) lo = mid + 1; else hi = mid;
    }
    return points[lo % points.length].b;           // wrap past the top of the ring
  };
}

// 7. Rendezvous (highest random weight); weighted with the logarithmic method
export function rendezvous(weights) {
  const entries = Object.entries(weights);
  return (key) => {
    let best = null;
    let bestScore = -Infinity;
    for (const [b, w] of entries) {
      const u = (h32(`${key}|${b}`) + 0.5) / 2 ** 32;   // uniform in (0, 1)
      const score = -w / Math.log(u);                    // larger weight, larger score
      if (score > bestScore) { bestScore = score; best = b; }
    }
    return best;
  };
}

// 8. Jump consistent hash (Lamping and Veach, 2014): bucket 0..n-1, no memory, O(log n)
export function jump(key64, buckets) {
  let key = BigInt.asUintN(64, key64);
  let b = -1;
  let j = 0;
  while (j < buckets) {
    b = j;
    key = BigInt.asUintN(64, key * 2862933555777941757n + 1n);
    j = Math.floor((b + 1) * (2 ** 31 / (Number(key >> 33n) + 1)));
  }
  return b;
}
export const key64 = (text) => (BigInt(h32(text)) << 32n) | BigInt(h32(`${text}#`));

// 9. Maglev lookup table (Eisenbud et al., NSDI 2016); size must be prime and much larger than N
export function maglev(backends, size = 65_537) {
  const offset = backends.map((b) => h32(`o:${b}`) % size);
  const skip = backends.map((b) => (h32(`s:${b}`) % (size - 1)) + 1);
  const next = backends.map(() => 0);
  const table = new Int32Array(size).fill(-1);
  for (let filled = 0; ;) {
    for (let i = 0; i < backends.length; i++) {
      let slot = (offset[i] + next[i] * skip[i]) % size;
      while (table[slot] >= 0) { next[i]++; slot = (offset[i] + next[i] * skip[i]) % size; }
      table[slot] = i;
      next[i]++;
      if (++filled === size) return (key) => backends[table[h32(key) % size]];
    }
  }
}

// 10. Consistent hashing with bounded loads (Mirrokni, Thorup, Zadimoghaddam):
// a server may hold at most ceil((1 + eps) x average); a full server passes the key clockwise
export function boundedRing(backends, eps = 0.25, vnodes = 160) {
  const points = [];
  for (const b of backends) {
    for (let v = 0; v < vnodes; v++) points.push({ at: h32(`${b}#${v}`), b });
  }
  points.sort((x, y) => x.at - y.at);
  const load = new Map(backends.map((b) => [b, 0]));
  let total = 0;
  return {
    assign(key) {
      const cap = Math.ceil(((total + 1) / backends.length) * (1 + eps));
      const k = h32(key);
      let i = points.findIndex((p) => p.at >= k);       // a linear scan keeps the sketch short
      if (i < 0) i = 0;
      while (load.get(points[i].b) + 1 > cap) i = (i + 1) % points.length;
      const b = points[i].b;
      load.set(b, load.get(b) + 1);
      total++;
      return b;
    },
    release(b) { load.set(b, load.get(b) - 1); total--; },
    load,
  };
}

// 11. Deterministic subsetting (Google SRE book): each client talks to subsetSize backends
export function deterministicSubset(backends, clientId, subsetSize) {
  const subsetCount = Math.floor(backends.length / subsetSize);
  const round = Math.floor(clientId / subsetCount);
  const shuffled = seededShuffle(backends, round);      // every client in a round shares one shuffle
  const subsetId = clientId % subsetCount;
  return shuffled.slice(subsetId * subsetSize, (subsetId + 1) * subsetSize);
}
function seededShuffle(items, seed) {
  const out = items.slice();
  let s = (seed * 2654435761 + 1) >>> 0;
  const rand = () => ((s = (Math.imul(s, 1664525) + 1013904223) >>> 0) / 2 ** 32);
  for (let i = out.length - 1; i > 0; i--) {
    const j = Math.floor(rand() * (i + 1));
    [out[i], out[j]] = [out[j], out[i]];
  }
  return out;
}
```

### Measuring balance and disruption

```js
// lb-lab/compare-hashing.mjs: balance, disruption, and lookup cost of key-to-server mappings
import { modulo, ring, rendezvous, jump, key64, maglev, deterministicSubset } from "./algorithms.mjs";

const KEYS = Array.from({ length: 200_000 }, (_, i) => `user:${i}`);
const servers = (n) => Array.from({ length: n }, (_, i) => `10.0.1.${11 + i}:3000`);
const pct = (x) => `${((100 * x) / KEYS.length).toFixed(1)}%`;

function measure(name, build) {
  const f10 = build(servers(10));
  const before = KEYS.map(f10);
  const counts = new Map();
  for (const s of before) counts.set(s, (counts.get(s) ?? 0) + 1);
  const f9 = build(servers(9));                       // the last server leaves
  const f11 = build(servers(11));                     // one server joins
  let removed = 0;
  let added = 0;
  KEYS.forEach((k, i) => {
    if (f9(k) !== before[i]) removed++;
    if (f11(k) !== before[i]) added++;
  });
  const t0 = process.hrtime.bigint();
  for (const k of KEYS) f10(k);
  const ns = Number(process.hrtime.bigint() - t0) / KEYS.length;
  const balance = Math.max(...counts.values()) / (KEYS.length / 10);
  console.log(`${name.padEnd(18)} max/mean ${balance.toFixed(3)}  remove 1 of 10: ${pct(removed)} moved  ` +
    `add 1: ${pct(added)} moved  ${ns.toFixed(0)} ns/lookup`);
}

measure("modulo", modulo);
measure("ring, 1 point", (s) => ring(s, 1));
measure("ring, 160 points", (s) => ring(s, 160));
measure("rendezvous", (s) => rendezvous(Object.fromEntries(s.map((b) => [b, 1]))));
measure("jump", (s) => (k) => s[jump(key64(k), s.length)]);
measure("maglev, M=65537", (s) => maglev(s));

// Subsetting: 300 clients, 300 backends, 30 backends per client
const backends = servers(300);
function spread(subsetOf) {
  const clients = new Map(backends.map((b) => [b, 0]));
  for (let c = 0; c < 300; c++) for (const b of subsetOf(c)) clients.set(b, clients.get(b) + 1);
  return `min ${Math.min(...clients.values())}, max ${Math.max(...clients.values())} clients per backend`;
}
const randomSubset = () => backends.map((b) => [Math.random(), b]).sort((x, y) => x[0] - y[0]).slice(0, 30).map((x) => x[1]);
console.log("random subsets:       ", spread(randomSubset));
console.log("deterministic subsets:", spread((c) => deterministicSubset(backends, c, 30)));
```

```bash
node lb-lab/compare-hashing.mjs
# modulo             max/mean 1.007  remove 1 of 10: 90.0% moved  add 1: 90.9% moved  66 ns/lookup
# ring, 1 point      max/mean 3.276  remove 1 of 10: 13.0% moved  add 1: 5.8% moved  65 ns/lookup
# ring, 160 points   max/mean 1.151  remove 1 of 10: 11.2% moved  add 1: 9.2% moved  115 ns/lookup
# rendezvous         max/mean 1.008  remove 1 of 10: 10.1% moved  add 1: 9.0% moved  2439 ns/lookup
# jump               max/mean 1.009  remove 1 of 10: 10.0% moved  add 1: 9.2% moved  308 ns/lookup
# maglev, M=65537    max/mean 1.010  remove 1 of 10: 10.3% moved  add 1: 9.3% moved  48 ns/lookup
# random subsets:        min 17, max 42 clients per backend
# deterministic subsets: min 30, max 30 clients per backend
```

Lookup times come from one laptop run in JavaScript, so compare them with
each other only. Random subsets change on every run; deterministic ones do
not.

### Simulating queues and stale information

```js
// lb-lab/simulate-queues.mjs: how the algorithm changes latency at 80% utilization
// 10 single-worker backends, Poisson arrivals, FIFO queues, a fixed seed (Node.js 22+)
let seed = 42;
const rand = () => ((seed = (Math.imul(seed, 1664525) + 1013904223) >>> 0) + 0.5) / 2 ** 32;
const exp = (mean) => -mean * Math.log(rand());

const N = 10;
const REQUESTS = 400_000;
const RATE = 0.8;                        // requests per ms in total: 800 req/s
const services = {
  exponential: () => exp(10),           // mean 10 ms, so capacity 100 req/s per backend
  "heavy tail": () => (rand() < 0.02 ? 250 : exp(5.1)), // 2% take 250 ms; mean ~10 ms
};

function run(policy, service, { balancers = 1, refreshMs = 0 } = {}) {
  const done = Array.from({ length: N }, () => []);   // completion times, FIFO so sorted
  const head = new Array(N).fill(0);
  const freeAt = new Array(N).fill(0);
  const outstanding = (s, now) => {
    const q = done[s];
    while (head[s] < q.length && q[head[s]] <= now) head[s]++;
    return q.length - head[s];
  };
  // each balancer sees a snapshot refreshed every refreshMs, plus its own sends since then
  const views = Array.from({ length: balancers }, () => ({ at: -Infinity, counts: new Array(N).fill(0) }));
  let rr = 0;
  let now = 0;
  const latencies = new Float64Array(REQUESTS);
  for (let i = 0; i < REQUESTS; i++) {
    now += exp(1 / RATE);
    const view = views[Math.floor(rand() * balancers)];
    if (refreshMs > 0 && now - view.at >= refreshMs) {
      view.at = Math.floor(now / refreshMs) * refreshMs;
      for (let s = 0; s < N; s++) view.counts[s] = outstanding(s, view.at);
    }
    const load = (s) => (refreshMs > 0 ? view.counts[s] : outstanding(s, now));
    let s;
    if (policy === "random") s = Math.floor(rand() * N);
    else if (policy === "round robin") s = rr++ % N;
    else if (policy === "least outstanding") {
      let best = Infinity;
      const ties = [];
      for (let k = 0; k < N; k++) {
        const l = load(k);
        if (l < best) { best = l; ties.length = 0; ties.push(k); } else if (l === best) ties.push(k);
      }
      s = ties[Math.floor(rand() * ties.length)];
    } else {                                              // power of two choices
      const a = Math.floor(rand() * N);
      let b = Math.floor(rand() * (N - 1));
      if (b >= a) b++;
      s = load(a) <= load(b) ? a : b;
    }
    if (refreshMs > 0) view.counts[s]++;
    const start = Math.max(now, freeAt[s]);
    freeAt[s] = start + service();
    done[s].push(freeAt[s]);
    latencies[i] = freeAt[s] - now;
  }
  const sorted = latencies.slice(20_000).sort();          // drop the warm-up
  const mean = sorted.reduce((x, y) => x + y, 0) / sorted.length;
  return { mean, p99: sorted[Math.floor(sorted.length * 0.99)] };
}

const fmt = ({ mean, p99 }) => `mean ${mean.toFixed(1).padStart(6)} ms  p99 ${p99.toFixed(0).padStart(5)} ms`;
for (const [name, service] of Object.entries(services)) {
  console.log(`\n${name} service times, one balancer with exact counts`);
  for (const p of ["random", "round robin", "power of two", "least outstanding"]) {
    console.log(`  ${p.padEnd(18)} ${fmt(run(p, service))}`);
  }
}
for (const refreshMs of [50, 250, 1000]) {
  console.log(`\nexponential service, 20 balancers, counts refreshed every ${refreshMs} ms (stale)`);
  for (const p of ["random", "power of two", "least outstanding"]) {
    console.log(`  ${p.padEnd(18)} ${fmt(run(p, services.exponential, { balancers: 20, refreshMs }))}`);
  }
}
```

The output is the queueing table and the herd chart above. Set `RATE` to
0.5 or 0.95 to watch the gap shrink at low load and explode near
saturation.

### The same choices in HAProxy and Envoy

```ini
# /etc/haproxy/haproxy.cfg (excerpt): weighted random choices, and a bounded consistent hash
backend taskflow_api
    balance random(2)                    # power of two choices; the default since 3.3
    default-server check inter 2s fall 3 rise 2 slowstart 30s
    server api1 10.0.1.11:3000 weight 100
    server api2 10.0.2.11:3000 weight 100
    server api3 10.0.3.11:3000 weight 200   # a larger instance takes twice the share

backend thumbnail_cache
    balance uri                          # the path selects the cache server
    hash-type consistent sdbm avalanche  # only about 1/N of paths move when a server changes
    hash-balance-factor 150              # bounded loads: no server above 1.5x the average
    server cache1 10.0.5.11:8080 check id 1
    server cache2 10.0.5.12:8080 check id 2
    server cache3 10.0.5.13:8080 check id 3
```

In Envoy the same choices are cluster settings: `lb_policy: LEAST_REQUEST`
with `least_request_lb_config` (`choice_count: 2`, `slow_start_config`),
and `lb_policy: MAGLEV` or `RING_HASH` with
`common_lb_config.consistent_hashing_lb_config.hash_balance_factor: 150`.
A hashing cluster also needs a `hash_policy` on the route (for example on
a header), or Envoy hashes every request to a random value.

## Best practices

- Default to least outstanding requests (or two random choices) for HTTP
  and gRPC; use round robin only for uniform, cheap requests.
- Sample two backends instead of scanning all when several balancers
  choose independently; add slow start so new servers are not flooded.
- Count fast errors as load, or use outlier detection, so a failing
  backend does not become a sinkhole.
- Use weights for unequal hardware, and latency-aware or reported-load
  algorithms when speed varies over time.
- Use consistent hashing only when a key needs a home, with 100 to 200
  virtual nodes per server or Maglev, and bounded loads for hot keys.
- Make every balancer compute the same hash: same server IDs or names,
  same hash function, same order.
- Subset connections when clients times backends grows into the hundreds
  of thousands.
- Validate a choice with a load test or simulation at the utilization you
  actually run, not at idle.

## In production

- **A newly added server falls over within a minute.**
  *Detect:* the new instance's in-flight count and latency spike right
  after registration; older ones are fine. *Cause:* least connections sends
  every new request to the server with zero connections while its caches
  and JIT are cold. *Fix:* slow start (HAProxy `slowstart`, ALB with round
  robin, Envoy `slow_start_config`) or two random choices.
- **A broken backend receives more traffic than the healthy ones.**
  *Detect:* one backend's 5xx rate and request rate are both the highest.
  *Cause:* it fails fast, so it always has the fewest requests in flight.
  *Fix:* outlier detection or passive health checks, and count errors as
  load.
- **Cache hit ratio collapses after adding one cache node.**
  *Detect:* misses and database load jump at the moment of the scale-out,
  then recover slowly. *Cause:* modulo hashing moved almost every key.
  *Fix:* consistent hashing (`hash ... consistent`, `hash-type
  consistent`, Maglev), and add nodes off-peak.
- **One cache server is saturated while the rest idle.**
  *Detect:* per-server request rates differ several-fold; one key or
  tenant dominates the logs. *Cause:* a hot key on plain consistent
  hashing. *Fix:* bounded loads (`hash-balance-factor` 125 to 200), or
  replicate hot keys to several servers.
- **Users of one mobile carrier all hit the same server.**
  *Detect:* one server's traffic tracks one client network. *Cause:* IP
  hash on the first three octets, behind carrier-grade NAT. *Fix:* hash a
  better key (a user ID or cookie), or balance without affinity.

## Important terminology

- **Outstanding (in-flight) requests:** Requests sent to a backend and not
  yet answered.
- **Power of two choices (P2C):** Sample two backends at random, pick the
  less loaded.
- **Herd behavior:** Many balancers sending to the same backend because
  they share stale information.
- **EWMA / Peak EWMA:** A moving average of latency where old samples fade;
  the peak variant jumps up at once and decays slowly.
- **Consistent hashing:** A key-to-server mapping where adding or removing
  one of N servers moves about 1/N of keys.
- **Rendezvous (HRW) hashing:** Pick the server with the highest
  `hash(key, server)`.
- **Bounded loads:** Consistent hashing with a per-server cap of
  `(1 + epsilon)` times the average.
- **Subsetting:** Each client connects to a subset of backends.

## Common mistakes and misconceptions

- Believing round robin spreads work evenly when request costs differ.
- Using least connections for short HTTP requests on keep-alive
  connections, where connections say little about work.
- Expecting a "least loaded" algorithm to stay best when many balancers
  share old load numbers.
- Calling modulo hashing "consistent"; it moves `N / (N + 1)` of keys.
- Using jump hash for a server pool where any member can fail.
- Assuming consistent hashing balances load; it only keeps keys in place.
- Trusting IP hash for stickiness behind NAT or mobile networks.

## Revision questions

1. Ten backends each serve 100 requests per second and receive 900 in
   total at random. What is the mean time in the system, and why does
   least outstanding requests do so much better? (Each is an M/M/1 queue
   at 90 per second: 1 / (100 - 90) = 100 ms; it approximates one shared
   queue, which avoids idle servers next to queues.)
2. Walk through smooth weighted round robin for weights 3, 1 and give the
   first four picks. (Totals 4: a(3,1 → -1,1), a(2,2 → -2,2), b(1,3 →
   1,-1), a(4,0 → 0,0): a a b a.)
3. Why do two random choices beat a full least-loaded scan when 20
   balancers share load numbers that are 250 ms old?
4. From 12 to 13 cache servers, what share of keys moves with modulo
   hashing and with consistent hashing? (12/13, about 92%; about 1/13,
   about 8%.)
5. Compare a ring with virtual nodes, rendezvous hashing, jump hash, and
   Maglev on balance, lookup cost, memory, and allowed changes.
6. What does Peak EWMA do when a backend suddenly slows down, and what is
   the cost of its pessimism?
7. What problem does consistent hashing with bounded loads solve, and what
   does `hash-balance-factor 150` mean?
8. 3,000 clients each connect to all 400 backends. How many connections is
   that, and how many with subsets of 25? (1,200,000; 75,000.)

## Further learning

- [Google SRE book: Load Balancing in the Datacenter](https://sre.google/sre-book/load-balancing-datacenter/)
- [Envoy: Supported load balancers](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)
- [HAProxy 3.4 configuration manual: balance](https://docs.haproxy.org/3.4/configuration.html#balance)
- [Nginx: ngx_http_upstream_module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- [Lamping and Veach: A Fast, Minimal Memory, Consistent Hash Algorithm](https://arxiv.org/abs/1406.2294)
- [gRPC proposal A58: client-side weighted round robin](https://github.com/grpc/proposal/blob/master/A58-client-side-weighted-round-robin-lb-policy.md)
- Next: [layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md). Back to the [load balancing overview](../load-balancing.md).
