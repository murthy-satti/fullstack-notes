# Traffic and Speed Problems and Solutions

This page covers the two complaints every growing application hears:
"it falls over when traffic grows" and "it is slow". Each scenario
starts from what users and graphs show, proves the cause, lists the real
options with their relative cost and effort, and recommends one, with how
the choice changes for a side project, a startup, and a large company.
Tools are not re-taught here; **Go deeper** links lead to the lessons
that explain them. Costs are relative: Low, Medium, High.

Start with the flow below: find the saturated tier first, then jump to
the matching scenario in the page contents (the first thirteen are
scaling and traffic, the last eleven speed and latency).

![Diagram: decision flow for traffic and speed problems. Starting from "it is slow, or traffic is rising": if app servers are saturated on CPU, memory, or sockets, scale and spread the load (100% CPU, viral spikes, daily peaks, first scale-out); otherwise, if the database is slow or out of connections, fix the database tier (slow queries, read-heavy, write-heavy, connections); otherwise, if it is fast when quiet but slow only under load, it is queueing, so add headroom, limit concurrency, and shed load; otherwise, if only one endpoint or some clients such as bots are involved, protect the hot path by caching, stopping bots, and rate limiting; otherwise, if only far-away users, the first load, or media are slow, move work to the edge with a CDN, asset caching, image and video delivery, fewer TLS round trips, and faster DNS; otherwise find the slow hop with curl timings and traces, then check cold starts, noisy neighbours, and uploads. Always measure p50 and p99 latency, error rate, and saturation per tier first.](traffic-and-speed-decision-flow.svg)

## Traffic doubled and the server is at 100% CPU

**Symptom.** p95 latency climbs from 120 ms to several seconds at peak;
the host graph shows CPU pinned near 100%; some requests time out.

**How to confirm.** `mpstat -P ALL 1` (all cores busy, or one core at
100% while others idle?), `uptime` load average against the core count,
Node event-loop delay, and a CPU profile of the hot path.

**Likely causes.** 1) A Node.js process using one core on a multi-core
VM. 2) An expensive code path (JSON serialisation, regex, crypto). 3)
Genuinely too little capacity.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Use every core | PM2 cluster mode or one process per core | One core is pegged, others idle | Per-process memory; state must not live in memory | Low | Low |
| Optimise the hot path | Profile, cache, remove waste | The profile shows one hotspot | Needs measurement first | Low | Medium |
| Scale up | Bigger VM | Quick relief, stateful apps | Still one machine; downtime to resize | Medium | Low |
| Scale out | Two or more instances behind a load balancer | Growth will continue | App must be stateless | Medium | Medium |

**Recommended.** Use every core first, then scale out to two instances
behind a load balancer, which also removes the single point of failure;
runner-up: scale up as a same-day stopgap. Side project: cluster mode on
one VM. Startup: two instances plus a managed load balancer. Large
company: autoscaling groups with target tracking.

**Watch out.** Scaling out before checking whether one core is doing all
the work doubles the bill without fixing anything.

**Go deeper.** [Web servers and application servers](../servers/web-servers-and-application-servers.md) ·
[server hardware and sizing](../servers/server-hardware-and-sizing.md) ·
[finding bottlenecks](../../08-devops-and-deployment/performance-and-reliability-testing/finding-bottlenecks.md)

## A sudden viral spike overwhelms the site

**Symptom.** Traffic jumps 10 to 50 times within minutes after a post or
press mention; errors and timeouts start before autoscaling reacts.

**How to confirm.** Requests per second per path in CDN or load balancer
metrics; which tier saturates first (app CPU, database connections);
autoscaling activity lagging behind traffic.

**Likely causes.** 1) Every request reaches the origin, even for pages
that are the same for every visitor. 2) Autoscaling takes minutes while
the spike takes seconds. 3) The database becomes the ceiling.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Cache at the edge | CDN caches public pages and API GETs for seconds | Most viral traffic is anonymous reads | Needs correct `Cache-Control` and cache keys | Low | Low |
| Serverless or scale-to-zero platforms | Cloud Run, Lambda add capacity in seconds | Spiky, stateless APIs | Cold starts, database connection storms | Low to Medium | Medium |
| Queue the writes | Accept sign-ups or orders into a queue | Write bursts | Asynchronous user experience | Low | Medium |
| Waiting room or load shedding | Admit users at a rate, show a static page to the rest | Ticket drops, sales | Some users wait | Medium | Medium |

**Recommended.** Cache everything public at the edge and keep warm
headroom, then protect the database with a queue; runner-up: a waiting
room for known events. Side project: a CDN in front, free tier. Startup:
CDN plus a higher autoscaling minimum. Large company: edge caching,
waiting rooms, and load shedding by priority.

**Watch out.** Autoscaling on CPU alone reacts too late to a vertical
spike, and new instances can flood the database with connections.

**Go deeper.** [How a CDN works](../cdn/how-a-cdn-works.md) ·
[autoscaling server fleets](../../08-devops-and-deployment/load-balancing-and-multi-server/autoscaling-server-fleets.md) ·
[cache failure modes](../../05-application-architecture/caching/cache-failure-modes.md)

## Every weekday peak slows the site down

**Symptom.** Latency rises every day at the same hours (for example 09:00
to 11:00 local time) and recovers in the evening.

**How to confirm.** Overlay a week of request rate and p95 latency; the
pattern repeats, and autoscaling adds instances only after latency has
already risen.

**Likely causes.** 1) Reactive autoscaling starting too late. 2) A
static fleet sized for the average. 3) Batch jobs scheduled during the
peak.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Scheduled scaling | Raise capacity 15-30 minutes before the peak | The pattern is regular | Must be updated when patterns change | Low | Low |
| Predictive scaling | Forecasts load from history (EC2 Auto Scaling predictive scaling) | Large fleets with stable history | Needs weeks of history | Low | Low |
| Move batch work | Run reports and exports off-peak | Jobs compete with users | Later results | Low | Low |

**Recommended.** Scheduled scaling plus target tracking as a safety net;
runner-up: predictive scaling once history exists. Side project: size
for the peak; it is small. Startup: scheduled actions or a KEDA cron
scaler. Large company: predictive scaling with commitments covering the
baseline.

**Watch out.** Scaling in too fast after the peak makes the next small
bump hit a cold fleet; use a cooldown.

**Go deeper.** [Autoscaling server fleets](../../08-devops-and-deployment/load-balancing-and-multi-server/autoscaling-server-fleets.md) ·
[capacity planning](../../05-application-architecture/scalability/capacity-planning.md)

## One endpoint gets most of the traffic

**Symptom.** One route (for example `GET /api/projects/:id/summary`)
accounts for most requests and most database time; everything else is
fine.

**How to confirm.** Top routes by count and total time from access logs
or APM; database profiler shows the same query shape repeated.

**Likely causes.** 1) A dashboard or mobile app polling every few
seconds. 2) Data that is the same for many users recomputed per request.
3) No caching headers.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Cache in Redis | Cache-aside with a short TTL | Many readers, few writers | Invalidation and stale reads | Low to Medium | Medium |
| Microcache at the proxy or CDN | Cache responses for 1-10 seconds | Public or per-tenant data tolerating seconds of staleness | Must not cache private data by mistake | Low | Low |
| Precompute | Update a summary on write | Expensive aggregations | More write work | Low | Medium |

**Recommended.** Microcache or Redis cache-aside, with request
coalescing so one miss triggers one recomputation; runner-up: precompute
on write. Side project: an in-process LRU cache. Startup: Redis.
Large company: CDN caching with `stale-while-revalidate` plus precomputed
views.

**Watch out.** Caching an authenticated response without the user or
tenant in the cache key leaks data between users.

**Go deeper.** [Proxying, upstreams, and caching](../nginx/proxying-upstreams-and-caching.md) ·
[caching strategies](../../05-application-architecture/caching/caching-strategies.md) ·
[Redis as a cache](../../05-application-architecture/redis/redis-as-a-cache.md)

## The database is the bottleneck on reads

**Symptom.** Database CPU high, read latency rising, app servers mostly
waiting; adding app instances makes it worse.

**How to confirm.** Database metrics (CPU, read IOPS, cache hit ratio),
slow-query log or profiler, and `explain()` on the top queries.

**Likely causes.** 1) Missing or wrong indexes. 2) The same data read
over and over. 3) Analytics queries on the primary.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Fix indexes and queries | Compound indexes matching query shapes | Scans on hot queries | Indexes slow writes slightly | Low | Low |
| Cache reads | Redis or CDN in front | Hot, repeat reads | Staleness | Low to Medium | Medium |
| Read replicas | Send reads to secondaries | Many reads that tolerate lag | Replication lag, read-your-writes issues | Medium | Medium |
| Scale up the database | Bigger instance or tier | Quick relief | Vertical ceiling | Medium to High | Low |

**Recommended.** Indexes first, then a cache, then read replicas for
lag-tolerant reads such as reports; runner-up: scale up while you work.
Side project: indexes. Startup: indexes plus Redis. Large company:
replicas per workload (analytics nodes) and caching tiers.

**Watch out.** Reading your own write from a replica can return old
data; route "just saved" reads to the primary.

**Go deeper.** [MongoDB indexes and performance](../../04-databases/mongodb/indexes-and-performance.md) ·
[database scaling](../../05-application-architecture/scalability/database-scaling.md) ·
[managed databases](../../08-devops-and-deployment/hosting-and-platforms/managed-databases.md)

## The database is the bottleneck on writes

**Symptom.** Inserts and updates slow down during imports or busy hours;
write latency and lock or queue metrics rise; replicas lag.

**How to confirm.** Write IOPS and disk throughput at the volume limit,
write-lock or ticket metrics, profiler showing many single-document
writes.

**Likely causes.** 1) Many small writes instead of batches. 2) Too many
indexes. 3) Storage at its IOPS limit. 4) One hot document or row.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Batch writes | `insertMany`, `bulkWrite`, multi-row inserts | Imports, events | Partial-failure handling | Low | Low |
| Queue and smooth | Write through a queue at a steady rate | Bursty writes | Eventual consistency | Low | Medium |
| Faster storage or bigger primary | More IOPS, more RAM | Disk-bound | Vertical ceiling | Medium to High | Low |
| Shard or partition | Spread writes across nodes | Beyond one primary | Shard key design, operations | High | High |

**Recommended.** Batch and drop unused indexes, then queue bursts;
runner-up: more IOPS on the primary. Shard only when one primary truly
cannot keep up. Side project: batching. Startup: batching plus a queue.
Large company: sharding with a well-chosen key.

**Watch out.** A monotonically increasing shard key sends every new
write to one shard.

**Go deeper.** [Disks, RAID, and IOPS](../storage/disks-raid-and-iops.md) ·
[MongoDB bulk writes](../../04-databases/mongodb/bulk-writes.md) ·
[MongoDB sharding](../../04-databases/mongodb/sharding.md)

## The database runs out of connections

**Symptom.** Errors such as "too many connections" or connection-pool
timeouts during spikes or deploys, while database CPU is low.

**How to confirm.** Current versus maximum connections on the database;
the math: instances x pool size per instance. Twenty instances with the
MongoDB Node driver's default `maxPoolSize` of 100 can open 2,000
connections.

**Likely causes.** 1) Large default pools multiplied by many instances
or function environments. 2) Rolling deploys briefly doubling instances.
3) Leaked connections.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Size pools | Small pools per instance (for example 5-20) | Always | Requests queue in the pool if too small | Low | Low |
| Connection pooler | PgBouncer, RDS Proxy | PostgreSQL or MySQL with many clients | Session features limited in transaction mode | Low to Medium | Medium |
| Cap concurrency | Limit function concurrency or max instances | Serverless APIs | Throttled requests | Low | Low |

**Recommended.** Do the pool math and size pools to fit the database
limit with deploy headroom, plus a pooler for PostgreSQL; runner-up: cap
serverless concurrency. Side project: one small pool. Startup: explicit
pool sizes and alerts at 80% of the limit. Large company: a pooler tier
in front of every relational database.

**Watch out.** PostgreSQL's default `max_connections` is 100; each
connection is a process using memory, so raising it is not free.

**Go deeper.** [MongoDB connections](../../04-databases/mongodb/connections.md) ·
[managed databases](../../08-devops-and-deployment/hosting-and-platforms/managed-databases.md) ·
[finding bottlenecks](../../08-devops-and-deployment/performance-and-reliability-testing/finding-bottlenecks.md)

## WebSocket connections overload one server

**Symptom.** One instance holds most live connections and runs hot after
a deploy; users disconnect every few minutes; broadcasts reach only some
users.

**How to confirm.** Open connections per instance, `ss -s`, file
descriptor limits (`ulimit -n`), load balancer idle timeout, and whether
messages are published only to the local process.

**Likely causes.** 1) Long-lived connections stay on old instances after
scale-out. 2) No shared pub/sub between instances. 3) Idle timeouts
(load balancers often default to 60 seconds) without heartbeats.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Pub/sub backplane | Socket.IO Redis adapter or Redis pub/sub between instances | Self-hosted realtime | Redis becomes critical | Low | Medium |
| Managed realtime | API Gateway WebSocket APIs, Azure Web PubSub, Ably, Pusher | Many connections, small team | Per-message pricing, lock-in | Medium | Low |
| Server-sent events | One-way push over HTTP | Server-to-client updates only | No client-to-server channel | Low | Low |

**Recommended.** A Redis backplane with least-connections balancing and
heartbeats under the idle timeout; runner-up: a managed realtime
service. Side project: one instance. Startup: Redis adapter. Large
company: a dedicated realtime tier or managed service.

**Watch out.** A deploy that restarts all instances at once reconnects
every client together; drain gradually with jittered reconnects.

**Go deeper.** [Proxying WebSockets, SSE, and gRPC](../reverse-proxy/proxying-websockets-sse-and-grpc.md) ·
[real-time communication](../../03-backend-development/backend-concepts/real-time-communication.md) ·
[load balancing algorithms](../load-balancing/load-balancing-algorithms.md)

## Background jobs slow down the API

**Symptom.** API latency spikes whenever exports, emails, or image
processing run; the event loop stalls.

**How to confirm.** Event-loop delay and CPU profile during job runs;
API and job work share the same process or instance.

**Likely causes.** 1) CPU-heavy work on the request path. 2) Jobs running
inside the web process. 3) Batch schedules colliding with peak traffic.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Queue plus workers | BullMQ, SQS, RabbitMQ with separate worker processes | Most background work | More moving parts | Low to Medium | Medium |
| Worker threads | Move CPU work off the event loop | Short CPU-heavy tasks | Same machine's CPU | Low | Low |
| Serverless jobs | Cloud Run jobs, Lambda, Functions | Spiky or scheduled work | Duration limits | Low | Medium |

**Recommended.** A queue with separate workers, returning `202 Accepted`
and a status URL for long tasks; runner-up: worker threads for short CPU
work. Side project: worker threads or a separate process. Startup:
BullMQ on Redis or a cloud queue. Large company: dedicated worker fleets
autoscaled on queue depth.

**Watch out.** Jobs must be idempotent; queues deliver at least once.

**Go deeper.** [Background jobs and scheduling](../../03-backend-development/backend-concepts/background-jobs-and-scheduling.md) ·
[messaging fundamentals](../../05-application-architecture/message-queues/messaging-fundamentals.md) ·
[worker threads and cluster](../../03-backend-development/nodejs/worker-threads-child-processes-and-cluster.md)

## One server is no longer enough: the first scale-out

**Symptom.** You add a second app server and users are logged out at
random, uploads disappear, and cron jobs run twice.

**How to confirm.** Sessions stored in memory, files written to local
disk, timers or cron on every instance.

**Likely causes.** State on the instance: sessions, uploads, caches,
schedules.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Make the app stateless | Sessions in Redis or signed tokens, uploads to object storage, run-once scheduling | Always, before scaling out | A refactor | Low | Medium |
| Sticky sessions | The load balancer pins a user to one instance | A short bridge | Uneven load, lost sessions on failure | Low | Low |
| Managed platform | PaaS or serverless containers enforce statelessness | Small teams | Platform limits | Low to Medium | Medium |

**Recommended.** Make the app stateless (Redis sessions, object storage,
one scheduler or a lock), then add a load balancer with health checks;
runner-up: sticky sessions only as a temporary bridge. Side project: stay
on one server with backups. Startup: two instances in two zones. Large
company: stateless services everywhere, by design.

**Watch out.** A second server in the same zone does not protect against
a zone outage.

**Go deeper.** [From one server to many](../../08-devops-and-deployment/load-balancing-and-multi-server/from-one-server-to-many.md) ·
[stateless services and autoscaling](../../05-application-architecture/scalability/stateless-services-and-autoscaling.md) ·
[load balancer options compared](../load-balancing/load-balancer-options-compared.md)

## Users on several continents are served from one region

**Symptom.** The product grows abroad; overseas users see slow pages and
a regional outage takes everyone down.

**How to confirm.** Latency by country in real-user monitoring; all
compute and data in one region.

**Likely causes.** Distance (every round trip crosses an ocean) and a
single-region design.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| CDN and edge caching | Static and cacheable responses served near users | Read-heavy apps | Dynamic writes still travel | Low | Low |
| Second region, active-passive | Standby region with replicated data and DNS or global load balancer failover | Disaster recovery | Idle capacity, failover drills | Medium to High | Medium |
| Regional read copies | Read replicas and API instances per region, writes to a home region | Read-mostly global apps | Write latency, lag | High | High |
| Active-active | Writes in every region with a globally distributed database | Global, write-heavy, strict uptime | Conflicts, complexity | High | High |

**Recommended.** CDN first, then a second region for recovery;
active-active only with a data store built for it (Spanner, Cosmos DB,
DynamoDB global tables, MongoDB Atlas global clusters); runner-up:
regional read copies. Side project: a CDN. Startup: CDN plus backups in
another region. Large company: multi-region with traffic management.

**Watch out.** Multi-region compute with a single-region database moves
the latency, it does not remove it.

**Go deeper.** [Multi-AZ and multi-region architecture](../../08-devops-and-deployment/load-balancing-and-multi-server/multi-az-and-multi-region-architecture.md) ·
[global traffic management](../../08-devops-and-deployment/load-balancing-and-multi-server/global-traffic-management.md)

## Bots and scrapers eat the capacity

**Symptom.** Traffic grows without new users; logs show a few user
agents, IP ranges, or ASNs requesting every page, often with
cache-busting query strings.

**How to confirm.** Top user agents, IPs, and ASNs in access logs or CDN
analytics; ratio of HTML requests to asset requests; requests ignoring
`robots.txt`.

**Likely causes.** Search and AI crawlers, price scrapers, credential
stuffers, and broken bots retrying.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| `robots.txt` and crawl rules | Asks polite bots to slow down or skip paths | Well-behaved crawlers | Ignored by bad bots | Low | Low |
| CDN bot management | Cloudflare Bot Fight Mode or Bot Management, AWS WAF Bot Control | Mixed bot traffic | Some false positives | Low to Medium | Low |
| Cache and normalise keys | Ignore unknown query strings in the cache key | Cache-busting scrapers | Must keep needed parameters | Low | Low |

**Recommended.** Put a CDN with bot management in front and make bot
traffic cheap with caching; runner-up: rate limits at the edge. Side
project: free CDN bot protection. Startup: managed bot rules plus rate
limits. Large company: bot management with verified-bot allowlists.

**Watch out.** Blocking verified search crawlers can drop you from
search results.

**Go deeper.** [Edge protection: WAF, DDoS, and bots](../../08-devops-and-deployment/devsecops-and-cloud-security/edge-protection-waf-ddos-and-bots.md) ·
[CDN providers compared](../cdn/cdn-providers-compared.md)

## A few clients send far too many requests

**Symptom.** A handful of API keys or IPs produce most of the load; other
customers see slow responses.

**How to confirm.** Requests per minute grouped by API key, user, and IP;
one or two dominate.

**Likely causes.** Retry loops without backoff, polling scripts,
misbehaving integrations, or abuse.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Proxy rate limit | Nginx `limit_req` per IP with a burst | Coarse protection | IP-based only | Low | Low |
| Per-key limits in a gateway | Usage plans and quotas per API key | Public or partner APIs | A gateway to run or pay for | Medium | Medium |
| App-level limiter | Token bucket or sliding window per user in Redis | Per-user fairness | Code and Redis | Low | Medium |

**Recommended.** Per-identity limits (API key or user) in a gateway or a
Redis limiter, plus a coarse per-IP limit at the edge, returning `429`
with `Retry-After`; runner-up: Nginx `limit_req` alone. Side project:
`limit_req`. Startup: a Redis limiter. Large company: gateway quotas per
plan.

**Watch out.** Per-IP limits punish many users behind one corporate NAT
or mobile carrier.

**Go deeper.** [Rate limiting and throttling](../../03-backend-development/backend-concepts/rate-limiting-and-throttling.md) ·
[API gateways and edge proxies](../reverse-proxy/api-gateways-and-edge-proxies.md) ·
[rate limiter case study](../../05-application-architecture/system-design/case-study-rate-limiter.md)

## Pages are slow for far-away users

**Symptom.** Users near the origin see 200 ms pages; users on another
continent see more than a second, even for small pages.

**How to confirm.** Real-user timings by country; `curl -w` from a
distant location shows connect and TLS times roughly equal to the round
trip time.

**Likely causes.** Physics: light in fibre covers about 200 km per
millisecond, so a round trip between continents costs roughly 70-300 ms
depending on distance and routing, and a new HTTPS connection needs
several.

![Diagram: time to first byte for a user on another continent, illustrative. A new connection straight to the origin with a 250 ms round trip costs one round trip for TCP, one for the TLS 1.3 handshake, and one for the request plus 50 ms of server work, about 800 ms. A kept-alive connection to the origin needs only the request round trip and server work, about 300 ms. Through a CDN edge 10 ms away, a cache hit takes about 30 ms, and a cache miss adds one origin round trip over the edge's warm connection plus server work, about 330 ms.](request-time-breakdown.svg)

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| CDN for static assets | Serves files from nearby edges | Always | Cache headers needed | Low | Low |
| CDN in front of the API | Terminates TLS near users, reuses warm origin connections, caches GETs | Global users | Cache rules for APIs | Low to Medium | Low |
| Edge compute | Runs logic at the edge | Personalisation, redirects, auth checks | Runtime limits | Low to Medium | Medium |

**Recommended.** Put a CDN in front of everything, API included; runner-up:
edge compute for simple dynamic logic. Side project: a free CDN plan.
Startup: CDN plus cache rules for public API reads. Large company: CDN
plus regional deployments.

**Watch out.** A CDN that caches nothing for the API still helps (TLS
near the user), but measure it; private responses must stay uncached.

**Go deeper.** [How a CDN works](../cdn/how-a-cdn-works.md) ·
[edge compute](../cdn/edge-compute.md) ·
[performance and latency](../../05-application-architecture/scalability/performance-and-latency.md)

## The web app is slow on first load

**Symptom.** First visits take several seconds before the app is usable;
repeat visits are fast.

**How to confirm.** Lighthouse or the browser's network panel: large
JavaScript bundles, render-blocking resources, uncompressed responses,
missing cache headers on hashed assets.

**Likely causes.** 1) One large bundle. 2) Assets served from the origin
without compression. 3) No long-lived caching on fingerprinted files.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| CDN plus immutable caching | `Cache-Control: public, max-age=31536000, immutable` on hashed assets, `no-cache` on `index.html` | Every SPA | Requires hashed file names | Low | Low |
| Compression | Brotli or gzip for text assets | Always | CPU at build or edge | Low | Low |
| Code splitting | Load routes and heavy libraries on demand | Large bundles | More requests | Low | Medium |
| Server rendering or static generation | Send HTML first | Content and landing pages | Server or build complexity | Medium | Medium |

**Recommended.** Static hosting behind a CDN with immutable caching and
compression, then code splitting; runner-up: static generation for
landing pages. Side project: a static host with a CDN. Startup: the same
plus a performance budget in CI. Large company: per-route budgets and
real-user monitoring.

**Watch out.** Caching `index.html` for a long time keeps users on an old
release that points to deleted assets.

**Go deeper.** [Static files, compression, and HTTP/2 and HTTP/3](../nginx/static-files-compression-and-http2-http3.md) ·
[deploying frontends and static sites](../../08-devops-and-deployment/deployment-strategies/deploying-frontends-and-static-sites.md) ·
[HTTP and CDN caching](../../05-application-architecture/caching/http-and-cdn-caching.md)

## API responses are slow: find the slow hop

**Symptom.** Some API calls take 1-3 seconds, but nobody knows whether
DNS, the network, the proxy, the app, or the database is to blame.

**How to confirm.** Time each hop:
`curl -o /dev/null -s -w "dns %{time_namelookup} connect %{time_connect} tls %{time_appconnect} ttfb %{time_starttransfer} total %{time_total}\n" https://api.example.com/tasks`;
compare Nginx `$request_time` with `$upstream_response_time`; follow one
trace through the app and database.

**Likely causes.** Ranked by frequency: database queries, calls to other
services, connection setup (no keep-alive), proxy buffering or queueing,
DNS.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Distributed tracing | OpenTelemetry spans per hop | Several services | Instrumentation work | Low to Medium | Medium |
| Timing logs at the proxy | `$request_time` versus `$upstream_response_time` | Proxy or app? | Coarse | Low | Low |
| Keep-alive and pooling | Reuse connections to upstreams and databases | Connect time dominates | Idle timeout tuning | Low | Low |

**Recommended.** Proxy timing logs today, OpenTelemetry tracing next;
fix the biggest span, usually a query or a remote call; runner-up:
`Server-Timing` for single services. Side project: curl and proxy logs.
Startup: tracing on the API and database. Large company: tracing with
tail-based sampling across all services.

**Watch out.** Averages hide the problem; look at p95 and p99 per route.

**Go deeper.** [Debugging proxy chains](../reverse-proxy/debugging-proxy-chains.md) ·
[distributed tracing](../../08-devops-and-deployment/monitoring-and-logging/distributed-tracing.md) ·
[timeouts, retries, and idempotency](../../03-backend-development/backend-concepts/timeouts-retries-and-idempotency.md)

## One query or page is slow (missing index, N+1)

**Symptom.** One page takes seconds; the trace shows one long database
call or hundreds of short ones.

**How to confirm.** MongoDB `explain("executionStats")` showing
`COLLSCAN` and `totalDocsExamined` far above `nReturned`, or PostgreSQL
`EXPLAIN ANALYZE` showing a sequential scan; traces with one query per
list item (N+1).

**Likely causes.** 1) No index for the filter and sort. 2) N+1 queries
from a loop or an ORM. 3) Fetching whole documents to use one field.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Add the right index | Compound index in equality, sort, range order | Scans | Write overhead, memory | Low | Low |
| Batch the N+1 | One `$in` query or a `$lookup`, DataLoader-style batching | Loops over lists | Code change | Low | Low |
| Cache or denormalise | Store the computed view | Expensive joins | Consistency work | Low to Medium | Medium |

**Recommended.** Fix the index or the N+1 first, they are the usual
cause; runner-up: denormalise for read-heavy views. Side project, startup,
and large company alike: put a slow-query alert and an N+1 test in CI.

**Watch out.** Adding an index for every query slows writes and wastes
memory; design indexes for the top query shapes.

**Go deeper.** [MongoDB query plans and explain](../../04-databases/mongodb/query-plans-explain.md) ·
[MongoDB indexes and performance](../../04-databases/mongodb/indexes-and-performance.md) ·
[finding bottlenecks](../../08-devops-and-deployment/performance-and-reliability-testing/finding-bottlenecks.md)

## Images and video load slowly

**Symptom.** Pages wait on multi-megabyte images; videos buffer or start
slowly, especially on mobile.

**How to confirm.** Image transfer sizes and formats in the network
panel; video served as one large MP4 from the app server.

**Likely causes.** Original-size images, old formats, no resizing per
device, video without adaptive bitrate, media served by the app.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Responsive modern images | AVIF or WebP, `srcset` and `sizes`, lazy loading | Every site | Build or upload pipeline | Low | Low |
| Image CDN or resizing service | Resize and convert on request at the edge | Many user uploads | Per-image or per-request pricing | Low to Medium | Low |
| Adaptive streaming | HLS or DASH renditions behind a CDN | Any video | Encoding pipeline | Medium | Medium |
| Managed video platform | Upload, encode, deliver (Cloudflare Stream, Mux) | Small teams with video | Per-minute pricing | Medium | Low |

**Recommended.** An image resizing service with modern formats, and a
managed video platform for video; runner-up: your own encoding pipeline
with HLS behind a CDN at scale. Side project: pre-resized images on a
CDN. Startup: an image CDN and managed video. Large company: in-house
pipelines with per-title encoding.

**Watch out.** Lazy-loading the main above-the-fold image delays the
largest contentful paint; load it eagerly with high priority.

**Go deeper.** [Delivering images, video, and large files](../cdn/delivering-images-video-and-large-files.md) ·
[video storage and streaming](../../08-devops-and-deployment/hosting-and-platforms/video-storage-and-streaming.md)

## New connections are slow: TLS handshakes and round trips

**Symptom.** The first request on a page or from a mobile app is slow;
later requests on the same connection are fast.

**How to confirm.** `curl -w` shows large `time_connect` and
`time_appconnect`; the browser waterfall shows several new connections
and redirects before the first byte.

**Likely causes.** No keep-alive, many separate hostnames, redirect
chains (`http` to `https` to `www`), TLS 1.2 without resumption, long
distances.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| TLS 1.3 and resumption | One round trip for a full handshake; resumption for repeat visitors | Always | 0-RTT data can be replayed, so only for safe requests | Low | Low |
| HTTP/2 and HTTP/3 | One multiplexed connection; QUIC combines transport and TLS setup | Many small requests, mobile networks | UDP blocked on some networks (falls back) | Low | Low |
| Fewer hostnames and redirects | Reuse connections; HSTS preload removes the first redirect | Redirect chains | Domain changes | Low | Low |
| Terminate TLS at the edge | Handshakes happen near the user | Distant users | CDN in front | Low to Medium | Low |

**Recommended.** TLS 1.3, HTTP/2 or HTTP/3, keep-alive, and TLS
terminated at a CDN edge; runner-up: preconnect hints for unavoidable
third-party origins. Same pick at every size; large companies also tune
connection reuse between their own services.

**Watch out.** Short keep-alive timeouts on the origin force the CDN or
load balancer to reconnect constantly.

**Go deeper.** [TLS and SSL](../../01-networking-and-protocols/tls-and-ssl.md) ·
[QUIC and HTTP/3](../../01-networking-and-protocols/quic-and-http3.md) ·
[TLS termination and troubleshooting](../../08-devops-and-deployment/ssl-certificates/tls-termination-and-troubleshooting.md)

## DNS lookups are slow or flaky

**Symptom.** Occasional requests wait 1-5 seconds before connecting;
outbound calls from the app stall intermittently.

**How to confirm.** `dig api.example.com` shows the query time;
`dig +trace` follows delegation; in Node, slow `dns.lookup` calls show up
under load because they run on the libuv thread pool (four threads by
default).

**Likely causes.** Slow authoritative provider, long CNAME chains, very
short TTLs, an overloaded resolver, and in Kubernetes the default
`ndots:5` causing several extra lookups per name.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Anycast DNS provider | Fast authoritative answers worldwide | Public domains | Provider change | Low | Low |
| Sensible TTLs | Minutes to hours, lowered only before changes | Always | Slower changes | Low | Low |
| Cache lookups in the app or host | Keep-alive, a caching resolver, or a DNS cache in the client | Many outbound calls | Stale entries if TTLs ignored | Low | Low |
| Fewer hops | Flatten CNAME chains, fully qualified names in clusters | Chains, Kubernetes | Configuration care | Low | Low |

**Recommended.** An anycast DNS provider with sensible TTLs, plus
connection reuse so the app rarely resolves; runner-up: a local caching
resolver on servers. Same pick at every size.

**Watch out.** A 30-second TTL "for fast failover" multiplies lookups and
helps little if clients cache longer anyway.

**Go deeper.** [Authoritative DNS hosting and DNS as code](../domains-and-dns-configuration/authoritative-dns-hosting-and-dns-as-code.md) ·
[DNS](../../01-networking-and-protocols/dns.md) ·
[DNS migrations and troubleshooting](../../08-devops-and-deployment/domains-dns-and-email/dns-migrations-and-troubleshooting.md)

## Serverless cold starts add seconds

**Symptom.** The first request after a quiet period takes 1-5 seconds on
Lambda, Cloud Run, or Functions; warm requests are fast.

**How to confirm.** `Init Duration` in Lambda `REPORT` logs, instance
start events on Cloud Run, latency spikes only after idle time.

**Likely causes.** Scale to zero, large dependency trees, slow work at
module load (connecting to databases, loading SDKs).

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Keep warm capacity | Provisioned Concurrency, Cloud Run minimum instances, always-ready instances | User-facing APIs | Paid while idle | Low to Medium | Low |
| Smaller, lazier start | Trim dependencies, initialise lazily, startup CPU boost | Every function | Code work | Low | Medium |
| Always-on containers | Move the hot path off scale-to-zero | Steady traffic | Idle cost | Medium | Medium |

**Recommended.** One warm instance for user-facing services plus a
smaller start-up; runner-up: always-on containers once traffic is
steady. Side project: accept cold starts. Startup: minimum instances of
one. Large company: provisioned capacity sized from traffic history.

**Watch out.** Warm instances do not help a burst that needs ten new
ones; each still pays its own cold start.

**Go deeper.** [Compute on AWS](../aws/compute-on-aws.md) ·
[running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md) ·
[serverless architecture](../../05-application-architecture/software-architecture/serverless-architecture.md)

## Pages are fast when quiet but slow under load

**Symptom.** 50 ms at night, 800 ms at peak, with no errors and no
single slow query; CPU at 85-95%.

**How to confirm.** Plot latency against utilisation: it stays flat,
then bends sharply. Little's law (requests in flight = throughput x
latency) shows work piling up in queues.

![Diagram: response time against utilisation for one server needing 10 ms of work per request, from the formula time equals work divided by one minus utilisation: 20 ms at 50%, 33 ms at 70%, 50 ms at 80%, 100 ms at 90%, and 200 ms at 95%; above 80% is shaded as the zone where queueing dominates.](queueing-latency-knee.svg)

**Likely causes.** Queueing: as a server nears 100% busy, each request
waits for the ones ahead of it, and waiting time grows much faster than
load.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Add headroom | Scale so peak utilisation stays around 60-70% | Always | Capacity cost | Medium | Low |
| Reduce work per request | Caching, query fixes, less serialisation | Profiles show waste | Engineering time | Low | Medium |
| Limit concurrency and shed load | Bounded queues, fast `503` with `Retry-After` when full | Overload protection | Some requests rejected | Low | Medium |
| Scale on the right signal | Autoscale on latency, concurrency, or queue depth | CPU lags the problem | Tuning | Low | Low |

**Recommended.** Keep peak utilisation below about 70% and scale on
request concurrency or latency; runner-up: cut work per request. Side
project: a bigger instance. Startup: autoscaling on request count per
target. Large company: load shedding by priority on top.

**Watch out.** Unbounded queues turn overload into timeouts for
everyone; reject early instead.

**Go deeper.** [Load testing fundamentals](../../08-devops-and-deployment/performance-and-reliability-testing/load-testing-fundamentals.md) ·
[resilience patterns across servers](../../08-devops-and-deployment/load-balancing-and-multi-server/resilience-patterns-across-servers.md) ·
[capacity planning](../../05-application-architecture/scalability/capacity-planning.md)

## Performance is uneven on a shared VM: a noisy neighbour

**Symptom.** Latency jumps at random times unrelated to your traffic;
the same code runs fine on another instance.

**How to confirm.** CPU steal (`st` in `vmstat 1` or `top`), a burstable
instance's CPU credit balance at zero, disk latency (`iostat -x`) rising
while your I/O is flat, or burst credits exhausted on the volume.

**Likely causes.** Other tenants on the host, an exhausted CPU or disk
burst budget, or your own batch jobs sharing the node.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Non-burstable or dedicated vCPU | General-purpose or dedicated-CPU instances | Steady load on burstable types | Higher hourly price | Medium | Low |
| Provisioned disk performance | gp3 with set IOPS, Premium SSD v2, Hyperdisk | Disk-bound | Cost per IOPS | Medium | Low |
| Separate your own workloads | Separate node pools, Kubernetes requests and limits | Batch next to web | More nodes | Medium | Medium |

**Recommended.** Move steady workloads off burstable instances and
provision disk performance; runner-up: dedicated vCPU plans on budget
providers. Side project: burstable is fine. Startup: general-purpose
instances. Large company: dedicated hosts only where steal is proven.

**Watch out.** A burstable instance looks fast in testing because it
starts with credits.

**Go deeper.** [Virtualization and hypervisors](../servers/virtualization-and-hypervisors.md) ·
[disks, RAID, and IOPS](../storage/disks-raid-and-iops.md)

## Uploads are slow or fail

**Symptom.** Large uploads crawl, time out, or fail with `413 Request
Entity Too Large`; API instances run out of memory during uploads.

**How to confirm.** Proxy logs (`413`, `client_max_body_size`, which
defaults to 1 MB in Nginx), request duration on upload routes, memory on
app instances, and whether files pass through the app at all.

**Likely causes.** Uploads proxied through the app, proxy limits and
buffering, single-request uploads of large files on poor networks, a
bucket far from users.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Direct-to-storage URLs | Presigned (S3), SAS (Azure), signed URLs (Google Cloud) | Almost always | URL expiry and validation logic | Low | Low |
| Multipart or chunked uploads | Parallel parts (S3: 5 MiB minimum part, up to 10,000 parts) | Large files | Client complexity | Low | Medium |
| Resumable uploads | tus protocol or resumable multipart | Mobile and unreliable networks | Server or library support | Low | Medium |
| Nearer endpoint | Regional buckets, S3 Transfer Acceleration | Users far from the bucket | Extra per-GB fee for acceleration | Medium | Low |

**Recommended.** Direct-to-storage signed URLs with multipart for large
files; runner-up: resumable uploads for mobile. Side project: presigned
single-part uploads. Startup: presigned multipart. Large company:
resumable uploads plus regional buckets.

**Watch out.** Raising `client_max_body_size` and proxying gigabytes
through Node is the most common anti-pattern; it ties up memory and
connections.

**Go deeper.** [Amazon S3 in depth](../aws/amazon-s3-in-depth.md) ·
[file storage and uploads](../../03-backend-development/backend-concepts/file-storage-and-uploads.md) ·
[object and file storage](../../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md)

## Revision questions

1. A Node.js API on a 4-core VM is at 100% CPU on one core and idle on
   the others. What do you do first, and what next?
2. Twenty API instances each use the default MongoDB pool of 100. A
   deploy briefly doubles the instances. How many connections can the
   database see, and how would you size the pools?
3. A server needs 10 ms of work per request. What is the expected
   response time at 50% and at 90% utilisation, and what does that tell
   you about autoscaling targets? (Answer: 20 ms and 100 ms; keep peak
   utilisation around 60-70%.)
4. Users in another continent see 800 ms to first byte with a 250 ms
   round trip. Which round trips does a CDN remove, and what remains on a
   cache miss?
5. Your second app server logs users out at random. What state is still
   on the instance, and how do you remove each piece?
6. Bots account for half your traffic. Which three changes make that
   traffic cheap or block it, and which bots must you never block?
7. When do read replicas help, and when do they cause wrong answers?
8. A video upload page fails with `413` for large files. Which two
   changes fix it properly?

## Further learning

- [Load balancing](../load-balancing.md) and [CDN](../cdn.md) subjects
- [Load balancing and multi-server (08)](../../08-devops-and-deployment/load-balancing-and-multi-server.md)
- [Scalability (05)](../../05-application-architecture/scalability.md)
- [Google SRE Book: Handling Overload](https://sre.google/sre-book/handling-overload/)
- [web.dev: Learn performance](https://web.dev/learn/performance)
- Next: [reliability and data problems and solutions](reliability-and-data-problems.md). Back to the [infrastructure problems and solutions overview](../infrastructure-problems-and-solutions.md).
