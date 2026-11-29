# Reliability and Data Problems and Solutions

This page covers what breaks and what gets lost: crashed processes, failed
zones, bad deploys, expired certificates, broken DNS, failing
dependencies, memory leaks, proxy errors, full disks, database failovers,
cache stampedes, and the data questions behind them (uploads, logs, large
files, backups, residency, shared files, growth, and accidental deletion).
Each scenario names the symptom, how to prove the cause, the options with
relative cost and effort, and a recommendation for a side project, a
startup, and a large company. The tools themselves are taught on the
linked deep pages. Start with the flow below: restore service first, then
find the root cause.

![Diagram: a decision flow that starts with something broken or data at risk; if nobody can reach the site, check from the outside in (DNS answer, certificate dates, zone status); if the proxy returns 502 or 504, the upstream died or is too slow (process died, memory leak and OOM, timeouts); if it started right after a deploy or change, roll back first and diagnose later; if only some requests fail, a dependency failed (third-party API, database failover, cache stampede); if the disk or data is at risk, free space, restore, and protect (disk full, logs, database growth, deletion, backups); otherwise design ahead for single points of failure, uploads, large files, shared files, and data residency.](reliability-and-data-decision-flow.svg)

## The server crashed or the process died

**Symptom.** The uptime check fails, Nginx answers `502`, or the load
balancer marks the target unhealthy; on a single server the whole site is
down. A container shows exit code 137 (killed) or 1 (crashed).

**How to confirm.** `systemctl status taskflow-api`,
`journalctl -u taskflow-api -n 100`, `dmesg -T | grep -i "killed process"`
for OOM kills, `kubectl describe pod` for exit codes, and the provider
console for host events.

**Likely causes.** An unhandled exception; an out-of-memory kill; a host
reboot or hardware failure; a process started by hand that nothing
restarts.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Supervisor (systemd `Restart=on-failure`, PM2, container restart policy) | Restarts the process in seconds | Always, even on one server | Useless if the machine dies | Free | Low |
| Two or more instances behind a load balancer | Health checks move traffic to survivors | Any production service | App must be stateless | Cheap to moderate | Medium |
| Self-healing group (Auto Scaling group, managed instance group, Kubernetes) | Replaces dead instances automatically | Fleets | Needs an image and health checks | Moderate | Medium |
| Managed platform (Cloud Run, App Service, ECS on Fargate, Render) | The provider restarts and replaces | Small teams | Less control | Moderate | Low |

**Recommended.** A supervisor everywhere plus at least two instances in
two zones behind a health-checked load balancer; runner-up, a managed
platform that does both for you. A side project runs one VPS with systemd
`Restart=` and an external uptime check; a startup uses a managed platform
or two instances; a large company runs self-healing groups across zones.

**Watch out.** Automatic restarts hide crash loops. Alert on the restart
count and fix the cause.

**Go deeper.** [Running apps with systemd and nginx](../../08-devops-and-deployment/linux-server-operations/running-apps-with-systemd-and-nginx.md),
[from one server to many](../../08-devops-and-deployment/load-balancing-and-multi-server/from-one-server-to-many.md),
[autoscaling server fleets](../../08-devops-and-deployment/load-balancing-and-multi-server/autoscaling-server-fleets.md).

## A whole availability zone or region is down

**Symptom.** Errors and timeouts from the instances in one zone, or every
service in a region failing; the provider's health dashboard reports an
event.

**How to confirm.** Healthy host counts per zone on the load balancer; the
AWS Health Dashboard, Azure Service Health, or Google Cloud Service
Health; requests from another region or a synthetic check elsewhere.

**Likely causes.** A zone power, cooling, or network event; a regional
control-plane outage; your own single-zone dependency (one NAT gateway,
the database primary, the cache) failing with its zone.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Multi-AZ, sized to lose a zone | Survives a zone without scaling | All production | 50% spare capacity with 3 zones | Moderate | Medium |
| Backups copied to another region | Rebuild elsewhere in hours | Hours of downtime acceptable | Slow recovery | Cheap | Medium |
| Warm standby or pilot light region | Recover in minutes | A strict recovery time objective | Replication, rehearsals | Expensive | High |
| Active-active regions | Users barely notice | Global, strict targets | Write conflicts, doubled cost | Most expensive | Highest |

**Recommended.** Multi-AZ everywhere plus backups copied to a second
region; runner-up, a warm standby when the business needs recovery in
minutes. A side project accepts one zone with off-site backups; a startup
runs two or three zones with a multi-AZ database; a large company drains
zones on demand and rehearses region evacuations.

**Watch out.** Counting on autoscaling to replace a lost zone: during a
zonal event, launches are slow or fail. Run the capacity in advance.

**Go deeper.** [Multi-AZ and multi-region architecture](../../08-devops-and-deployment/load-balancing-and-multi-server/multi-az-and-multi-region-architecture.md),
[disaster recovery, RPO, and RTO](../../08-devops-and-deployment/backups/disaster-recovery-rpo-and-rto.md),
[server hardware and sizing](../servers/server-hardware-and-sizing.md).

## A deploy broke production

**Symptom.** Error rate or latency jumps within minutes of a release; the
error tracker shows new exceptions tagged with the new version.

**How to confirm.** Overlay deploy times on the error and latency graphs;
compare the version label on failing requests; check whether only canary
instances fail.

**Likely causes.** A code bug; a configuration or environment variable
missing in production; a database migration the old or new code cannot
handle; an upgraded dependency.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Roll back to the previous artifact | Restores the last good version | First response, almost always | Blocked by destructive migrations | Free | Low |
| Turn off a feature flag | Disables the feature, no deploy | Risky features behind flags | Flag clean-up | Cheap | Low |
| Canary or blue-green with automatic rollback | Limits who sees a bad release | Prevention | Pipeline work | Moderate | Medium |

**Recommended.** Roll back first and debug afterwards (roll forward only
for tiny, obvious fixes); runner-up, a feature flag switch. A side project
keeps the previous release and a symlink; a startup uses the platform's
one-click rollback; a large company runs canaries that roll back on
alarms.

**Watch out.** A migration that drops or renames a column makes rollback
impossible. Expand first, contract in a later release.

**Go deeper.** [Rollbacks and safe releases](../../08-devops-and-deployment/deployment-strategies/rollbacks-and-safe-releases.md),
[rolling, blue-green, and canary](../../08-devops-and-deployment/deployment-strategies/rolling-blue-green-and-canary.md),
[zero-downtime database migrations](../../08-devops-and-deployment/deployment-strategies/zero-downtime-database-migrations.md).

## The TLS certificate expired

**Symptom.** Browsers show a full-page warning
(`NET::ERR_CERT_DATE_INVALID`), API clients fail with "certificate has
expired", and mobile apps stop working, all at the same moment.

**How to confirm.** Check the dates on every hop (CDN, load balancer,
origin):
`openssl s_client -connect api.example.com:443 -servername api.example.com </dev/null | openssl x509 -noout -dates`.

**Likely causes.** The renewal job failed silently (an HTTP-01 challenge
blocked by a redirect or firewall, DNS-01 credentials expired); the
certificate renewed but Nginx was never reloaded; a forgotten hop such as
an internal load balancer.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Provider-managed certificates (ACM, Cloudflare, Front Door, Google-managed) | Renews and deploys for you | TLS ends at a cloud LB or CDN | Only on that provider's endpoints | Free with the service | Low |
| ACME automation (certbot, Caddy, cert-manager) | Renews about 30 days early | Self-run servers | Needs a reload hook and monitoring | Free | Low to medium |
| Expiry monitoring for every hostname | Alerts weeks before expiry | Everyone, in addition | Does not renew anything | Free to cheap | Low |

**Recommended.** Managed certificates where TLS ends at a cloud edge,
ACME automation with a reload hook elsewhere, and external expiry
monitoring for every name. Lifetimes are shrinking (Let's Encrypt's
default drops from 90 days to 64 days on 10 February 2027 and to 45
days on 16 February 2028), so anything manual will fail. A side project uses Caddy
or a certbot timer plus an uptime check; a startup uses managed
certificates; a large company keeps a certificate inventory with alerts.

**Watch out.** Renewing the file without reloading the server.

**Go deeper.** [Obtaining and renewing certificates](../../08-devops-and-deployment/ssl-certificates/obtaining-and-renewing-certificates.md),
[TLS termination and troubleshooting](../../08-devops-and-deployment/ssl-certificates/tls-termination-and-troubleshooting.md).

## A DNS change broke the site

**Symptom.** Some users reach the old server or nothing (`NXDOMAIN`),
others are fine; email or domain verification stops after a record
change; problems spread as caches expire.

**How to confirm.** Compare the authoritative answer with public
resolvers: `dig +short api.example.com @<authoritative-server>` against
`@1.1.1.1` and `@8.8.8.8`; check the remaining TTL; `dig NS example.com`
for delegation; `dig +dnssec` after a provider move.

**Likely causes.** A wrong or deleted record (often MX or a TXT
verification); a nameserver change with a stale DNSSEC DS record; a long
TTL keeping the old value; a CNAME where it is not allowed.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Revert the record | Fixes new lookups at once | A bad value | Caches keep the bad answer until its TTL ends | Free | Low |
| Lower TTLs a day or two before planned changes | Makes changes fast and reversible | Migrations | More queries | Free | Low |
| DNS as code with review (Terraform, OctoDNS, DNSControl) | Diffs, history, rollback | Teams | Setup | Free | Medium |

**Recommended.** Revert at once, then keep the zone in code with reviewed
changes; runner-up, export the zone before every manual edit. A side
project uses the provider's UI and a zone export; a startup moves to DNS
as code; a large company adds approvals and monitoring of key records.

**Watch out.** Lowering a TTL during the incident does not help: resolvers
already cached the old, long TTL.

**Go deeper.** [DNS migrations and troubleshooting](../../08-devops-and-deployment/domains-dns-and-email/dns-migrations-and-troubleshooting.md),
[authoritative DNS hosting and DNS as code](../domains-and-dns-configuration/authoritative-dns-hosting-and-dns-as-code.md),
[DNSSEC, CAA, and DNS security](../domains-and-dns-configuration/dnssec-caa-and-dns-security.md).

## A third-party API is down

**Symptom.** Requests that call payments, email, or maps hang until they
time out; connection pools fill; then unrelated endpoints slow down too.

**How to confirm.** Traces show the time inside the outbound call; the
provider's status page; `curl -w` timings from your server rule out your
own DNS or NAT.

**Likely causes.** A provider outage; rate limiting (`429`); missing or
very long timeouts on your side; your own egress (NAT, DNS) failing.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Timeouts and a few jittered retries | Fails fast, survives blips | Every outbound call | Retries add load | Free | Low |
| Circuit breaker with a fallback | Stops calling a dead dependency | Critical paths | Fallback must be designed | Free | Medium |
| Queue the work and retry later | Accepts now, delivers later | Email, webhooks, reports | Not for answers a user waits for | Cheap | Medium |

**Recommended.** Timeouts on every call, a circuit breaker, and a queue
for anything that need not finish in the request; runner-up, a second
vendor for revenue-critical dependencies (payments, SMS). Side project:
timeouts. Startup: breakers and a job queue. Large company: bulkheads per
dependency and multi-vendor routing.

**Watch out.** Retrying at every layer multiplies load on a struggling
provider, and retrying payments without idempotency keys charges twice.

**Go deeper.** [Resilience patterns across servers](../../08-devops-and-deployment/load-balancing-and-multi-server/resilience-patterns-across-servers.md),
[timeouts, retries, and idempotency](../../03-backend-development/backend-concepts/timeouts-retries-and-idempotency.md),
[background jobs and scheduling](../../03-backend-development/backend-concepts/background-jobs-and-scheduling.md).

## Memory leaks and OOM kills

**Symptom.** Memory climbs steadily and drops only at restarts (a
sawtooth); latency rises with garbage collection; the process is killed
every few hours, or Kubernetes reports `OOMKilled` with exit code 137.

**How to confirm.** The per-process memory graph;
`dmesg -T | grep -i -E "out of memory|killed process"`;
`kubectl describe pod` (Last State); two heap snapshots taken minutes
apart (`node --heapsnapshot-signal=SIGUSR2`) compared in Chrome DevTools.

**Likely causes.** An unbounded in-process cache or map; event listeners
and timers never removed; large payloads buffered in memory; a V8 heap
limit above the container's memory limit.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Find and fix the leak with heap snapshots | Removes the cause | Always, eventually | Engineering time | Free | Medium to high |
| Bound caches (LRU with a maximum), stream large payloads | Prevents whole classes of leaks | In-process caches, uploads | Some refactoring | Free | Low |
| Limits (`--max-old-space-size`, systemd `MemoryMax=`, container limits) | Fails predictably and restarts | Containment | Still restarts | Free | Low |

**Recommended.** Contain first (limits plus at least two instances so a
restart is invisible), then find the leak with heap snapshots; a bigger
instance only as a stopgap. The same approach fits every team size; a
large company adds continuous profiling.

**Watch out.** A heap limit higher than the container limit lets the
kernel kill the process with no JavaScript error at all.

**Go deeper.** [Troubleshooting CPU, memory, disk, and network](../../08-devops-and-deployment/linux-server-operations/troubleshooting-cpu-memory-disk-and-network.md),
[web servers and application servers](../servers/web-servers-and-application-servers.md),
[memory management](../../09-operating-systems-and-linux/memory-management.md).

## 502 or 504 errors at the proxy

**Symptom.** Nginx or the load balancer answers `502 Bad Gateway` (often
in bursts during deploys or at quiet times) or `504 Gateway Timeout`
(often on slow endpoints after exactly 60 seconds).

**How to confirm.** The proxy's error log tells you which:
`connect() failed (111: Connection refused)` and `upstream prematurely
closed connection` mean 502; `upstream timed out (110: Connection timed
out)` means 504. In ALB access logs, a target status of `-` means the
target never answered.

**Likely causes.** For 502: the app is down or restarting, crashed
mid-request, or closed an idle keep-alive connection the proxy reused
(Node's default keep-alive timeout is 5 seconds). For 504: the app took
longer than the proxy's read timeout or the balancer's idle timeout (60
seconds by default in Nginx and ALB).

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Fix the upstream lifecycle (supervisor, readiness, graceful shutdown, draining) | Removes deploy-time 502s | 502 bursts | App changes | Free | Low to medium |
| App keep-alive longer than the proxy's | Removes idle-connection 502s | Sporadic 502s | None | Free | Low |
| Make slow work asynchronous (`202` plus a job) | Removes 504s at the source | Exports, reports | API change | Cheap | Medium |
| Raise the timeouts | Lets long requests finish | Requests that are long by design | Hides slowness, holds resources | Free | Low |

**Recommended.** Read the error log, then fix the lifecycle and keep-alive
for 502 and move slow work to jobs for 504; raise timeouts last and only
on specific routes. This holds for every team size.

**Watch out.** Raising every timeout to five minutes turns one slow
dependency into a pile-up of stuck connections.

**Go deeper.** [Debugging proxy chains](../reverse-proxy/debugging-proxy-chains.md),
[proxying, upstreams, and caching](../nginx/proxying-upstreams-and-caching.md),
[load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md).

## The disk is full

**Symptom.** Writes fail with `No space left on device`; the database
stops accepting writes; Nginx cannot buffer uploads; deploys fail to
unpack.

**How to confirm.** `df -h` and `df -i` (inodes can run out first);
`sudo du -xh -d1 / | sort -h | tail`; `sudo lsof +L1` for deleted files
still held open; `journalctl --disk-usage`; `docker system df`.

**Likely causes.** Logs; old releases and container images; database
growth; temporary or uploaded files; deleted files that a process still
holds open.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Free space now (rotate logs, prune images, remove old releases) | Restores writes | The emergency | Careful deletes only | Free | Low |
| Grow the cloud volume online, then the file system | More room in minutes | Cloud disks | Costs more each month | Cheap | Low |
| Move growth off the disk (uploads to object storage, logs shipped) | Stops it recurring | Structural fix | App or agent changes | Cheap | Medium |

**Recommended.** Free space safely, then add alerts and move uploads and
logs off the instance; growing a volume is the quick fix on any cloud. A
side project adds log rotation and an alert; a startup ships logs and
stores uploads in a bucket; a large company runs immutable servers with
no local state.

**Watch out.** Deleting a log file that a process still has open frees
nothing until the process reopens or restarts.

**Go deeper.** [Scheduled jobs and log rotation](../../08-devops-and-deployment/linux-server-operations/scheduled-jobs-and-log-rotation.md),
[troubleshooting CPU, memory, disk, and network](../../08-devops-and-deployment/linux-server-operations/troubleshooting-cpu-memory-disk-and-network.md),
[disks, RAID, and IOPS](../storage/disks-raid-and-iops.md).

## The database failed over

**Symptom.** A burst of write errors (MongoDB `NotWritablePrimary`, SQL
connection resets) for several seconds to a couple of minutes; then
either recovery, or errors that continue because the app still talks to
the old primary.

**How to confirm.** The database's event log (Atlas, RDS, Cloud SQL);
`rs.status()` for MongoDB members and the election time; app error
timestamps matching the event.

**Likely causes.** Planned maintenance or patching; the primary's host or
zone failed; an election after a network partition; the app caching IP
addresses or connections to the old primary.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Driver retries (MongoDB retryable writes, on by default) | Retries once after an election | MongoDB, modern SQL drivers | Only one retry | Free | Low |
| Connect by cluster endpoint or connection string, never by IP | Follows the new primary | Managed databases | None | Free | Low |
| Majority write concern | No acknowledged write is lost | Data that matters | Slightly slower writes | Free | Low |
| Idempotent operations and app-level retry with backoff | Safe recovery from longer failovers | Critical writes | Design work | Free | Medium |

**Recommended.** Let the managed database fail over and make the app
tolerant: retryable writes, `w: "majority"`, short timeouts, and retries
with jitter. MongoDB documents a median election time that "should not
typically exceed 12 seconds" with default settings; writes sent during
the election fail, and a driver with retryable writes retries them once
after it finds the new primary. A side project uses a managed replica set; a startup also
rehearses a failover; a large company tests failovers routinely.

**Watch out.** Connection pools full of dead connections, and runtimes
that cache DNS answers for a long time.

**Go deeper.** [Replication](../../04-databases/mongodb/replication.md),
[managed databases](../../08-devops-and-deployment/hosting-and-platforms/managed-databases.md),
[multi-AZ and multi-region architecture](../../08-devops-and-deployment/load-balancing-and-multi-server/multi-az-and-multi-region-architecture.md).

## A cache outage stampedes the database

**Symptom.** Redis restarts or is flushed and database CPU jumps to 100%,
queries queue, and the API times out; or the same happens every time one
very popular key expires.

**How to confirm.** The cache hit ratio drops to near zero at the moment
database load rises; Redis uptime and evictions; the slow query log shows
the same query many times per second.

**Likely causes.** A cache node restarted without persistence or a
replica; many keys set with the same TTL expire together; a hot key
expires and thousands of requests rebuild it at once.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Request coalescing (single-flight, a lock per key) | One rebuild per key, not thousands | Hot keys | More code | Free | Medium |
| TTL jitter and stale-while-revalidate | Spreads expiry, serves stale while refreshing | Bulk-loaded keys | Slightly stale data | Free | Low |
| Replicated or managed cache with failover | Cache survives a node loss | Production caches | Extra nodes | Moderate | Low |

**Recommended.** Coalescing plus TTL jitter plus a replicated cache, and a
database sized to survive a cold cache off-peak. A side project adds
jitter; a startup uses a managed cache with a replica; a large company
adds coalescing and load shedding everywhere.

**Watch out.** Calling the cache "optional" while the database cannot
serve full traffic without it.

**Go deeper.** [Cache failure modes](../../05-application-architecture/caching/cache-failure-modes.md),
[invalidation and expiration](../../05-application-architecture/caching/invalidation-and-expiration.md).

## Auditing single points of failure

**Symptom.** An outage caused by something nobody knew mattered: the one
cron box, the one NAT gateway, the one person with root access. Better,
found before the outage.

**How to confirm.** Draw the request path and side paths, ask of each
component "what if it disappears now?", and prove it on a game day.

![Diagram: the request path from users through an anycast DNS provider, a CDN, a load balancer with nodes in two zones, two API instances in two zones, and a three-member MongoDB replica set across three zones is all redundant; side paths that are often single copies are Redis on one node, one NAT gateway in one zone, cron and workers on one box, TLS renewal on one host, backups in the production account, and one person holding the root keys, each with its fix.](single-points-of-failure-map.svg)

**Likely causes.** Early shortcuts that became permanent.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Add redundancy (second instance, standby, one NAT per zone) | Removes the single copy | The request path | More resources | Moderate | Medium |
| Replace with a managed multi-AZ service | Provider handles failover | Databases, caches, queues | Lock-in, cost | Moderate | Low |
| Accept and document with a tested runbook | Fast, cheap recovery plan | Rarely used internal parts | Downtime when it fails | Free | Low |

**Recommended.** Remove single copies on the request path first, then
cover side paths with redundancy or a tested runbook; runner-up, managed
services that bring redundancy with them. A side project documents its
single points; a startup fixes the request path; a large company runs
regular game days and chaos experiments.

**Watch out.** Redundancy that was never tested is a hope, not a design.

**Go deeper.** [From one server to many](../../08-devops-and-deployment/load-balancing-and-multi-server/from-one-server-to-many.md),
[chaos engineering and game days](../../08-devops-and-deployment/performance-and-reliability-testing/chaos-engineering-and-game-days.md),
[availability and reliability](../../05-application-architecture/scalability/availability-and-reliability.md).

## Where to store and serve user uploads

**Symptom.** After a second server is added, avatars return 404 half the
time; the root disk fills; large uploads time out through the API.

**How to confirm.** Files sit in a local `uploads/` folder; the failing
requests come from the instance that does not have the file.

![Diagram: the browser asks the TaskFlow API for an upload URL, gets a presigned PUT URL, and uploads directly to the private, versioned bucket example-taskflow-uploads in an in-country region; the CDN at cdn.example.com fetches from the bucket and serves downloads with range requests; the bucket replicates to a backup bucket in another account with Object Lock.](uploads-and-data-protection.svg)

**Likely causes.** Files written to the instance's disk, which other
instances cannot see and which disappears with the instance.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Object storage with presigned URLs (S3, Google Cloud Storage, Azure Blob, R2, B2) | Browser uploads straight to a durable bucket | Almost always | App changes, eventual URLs | Cheap | Medium |
| Shared file system (EFS, Azure Files, Filestore) | Same path on every server | Software that needs a file path | Latency, cost | Moderate | Low |
| Media service (Cloudinary, Cloudflare Images, Mux) | Uploads plus transforms | Image- or video-heavy apps | Per-use pricing, lock-in | Moderate to expensive | Low |

**Recommended.** A private bucket with presigned uploads, served through
a CDN or presigned downloads; runner-up, a media service for heavy image
or video work. A side project may keep local disk with backups until it
adds a second server; a startup and a large company use object storage
from day one.

**Watch out.** Public buckets "for convenience", and trusting the file
type the client claims.

**Go deeper.** [Amazon S3 in depth](../aws/amazon-s3-in-depth.md),
[storage options across providers](../storage/storage-options-across-providers.md),
[file storage and uploads](../../03-backend-development/backend-concepts/file-storage-and-uploads.md).

## Logs are filling the disk

**Symptom.** Disk usage climbs every day; `/var/log`, the journal, or
Docker's JSON log files take tens of gigabytes.

**How to confirm.** `sudo du -sh /var/log/* | sort -h`,
`journalctl --disk-usage`, and
`sudo ls -lhS /var/lib/docker/containers/*/*-json.log`.

**Likely causes.** No rotation for an app log file; Docker's `json-file`
driver with no size limit; debug logging left on; logging whole request
bodies.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| logrotate and journald limits (`SystemMaxUse=`) | Caps local size | Every server | Old logs deleted | Free | Low |
| Docker log limits (`--log-opt max-size=10m --log-opt max-file=3`) | Caps container logs | Containers | Same | Free | Low |
| Central logging with retention tiers (CloudWatch Logs, Loki, Elastic, Datadog) | Search, alerts, logs survive instances | Fleets | Ingestion and storage bills | Moderate to expensive | Medium |

**Recommended.** Log structured lines to stdout, cap them locally, and
ship them to a central store with short default retention; cut noise
first. A side project uses journald limits; a startup ships to a managed
log service; a large company tiers retention and samples verbose logs.

**Watch out.** Central logging bills grow with volume; see the surprise
bill scenario on the
[security, cost and operations page](security-cost-and-operations-problems.md).

**Go deeper.** [Scheduled jobs and log rotation](../../08-devops-and-deployment/linux-server-operations/scheduled-jobs-and-log-rotation.md),
[structured logging](../../08-devops-and-deployment/monitoring-and-logging/structured-logging.md).

## Large files and downloads

**Symptom.** Downloads are slow or fail halfway, API servers saturate
their network, and the data transfer line of the bill grows.

**How to confirm.** Network graphs on the app servers show the file
traffic; files are streamed through Node; resuming fails because range
requests are not supported (a request with `Range: bytes=0-0` should get
`206 Partial Content`, for example
`curl -s -o /dev/null -w "%{http_code}" -H "Range: bytes=0-0" <file-url>`).

**Likely causes.** Files served through the application; no CDN; no
range support; a provider with expensive egress.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Object storage behind a CDN | Edge caching and range requests | Most downloads | Egress pricing varies by provider | Cheap to moderate | Low |
| Nginx `X-Accel-Redirect` with `sendfile` | Nginx streams, the app only authorizes | Self-hosted servers | Files must sit on the server | Cheapest | Medium |
| Low-egress storage and CDN (Cloudflare R2, Backblaze B2 with a CDN partner) | Cuts transfer costs | Heavy egress | Smaller ecosystems | Cheapest at volume | Medium |

**Recommended.** Never stream large files through the API: put a CDN in
front of the bucket (or use presigned download URLs for private files),
and use multipart uploads; runner-up, a low-egress provider when
downloads dominate the bill. The pick is the same for all sizes; large
companies add signed cookies and tiered caching.

**Watch out.** A CDN that ignores `Range` requests turns every resumed
download into a full one.

**Go deeper.** [Delivering images, video, and large files](../cdn/delivering-images-video-and-large-files.md),
[video storage and streaming](../../08-devops-and-deployment/hosting-and-platforms/video-storage-and-streaming.md).

## Backups and restore

**Symptom.** Nobody knows when the last good backup ran, how long a
restore takes, or how much data a restore would lose; or a restore just
failed during an incident.

**How to confirm.** List the newest successful backup and its age, then
restore it into a scratch environment and time it: that is your real
recovery point (RPO) and recovery time (RTO).

**Likely causes.** Backups configured once and never tested; backups in
the same account and region as production; dumps that are too slow to
restore at today's size.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Managed backups with point-in-time recovery (Atlas, RDS, Cloud SQL) | Restore to any second in the window | Managed databases | Window limited by retention | Cheap | Low |
| Logical dumps (`mongodump`, `pg_dump`) to object storage | Portable copies | Small databases, migrations | Slow at scale | Cheap | Medium |
| Immutable copies in another account or region (Object Lock, vault lock) | Survives ransomware and account loss | Every production system | Extra storage | Moderate | Medium |

**Recommended.** The 3-2-1 rule: managed point-in-time recovery, a daily
immutable copy in another account or region, and scheduled restore
drills; runner-up for self-run servers, volume snapshots plus dumps. A
side project keeps automated dumps in another provider's bucket; a
startup adds point-in-time recovery and quarterly drills; a large company
sets and audits RPO and RTO per system.

**Watch out.** A backup that has never been restored is not a backup.

**Go deeper.** [Backup fundamentals and strategies](../../08-devops-and-deployment/backups/backup-fundamentals-and-strategies.md),
[database backups and point-in-time recovery](../../08-devops-and-deployment/backups/database-backups-and-point-in-time-recovery.md),
[snapshots, replication, and durability](../storage/snapshots-replication-and-durability.md).

## Data must stay in one country

**Symptom.** A customer contract, regulator, or law requires personal data
to stay in the EU or in one country, and an audit asks where every copy
lives.

**How to confirm.** Build a data inventory: databases, replicas, backups,
logs, analytics exports, search indexes, CDN caches, support tools, and
every third-party processor.

**Likely causes.** Defaults that copy data elsewhere: a backup region on
another continent, a logging or analytics SaaS hosted abroad, global
replication.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| In-country region, with replicas and backups in the same jurisdiction | Keeps every copy local | Most requirements | Fewer regions for disaster recovery | Similar | Medium |
| Sovereign cloud offerings (AWS European Sovereign Cloud, Microsoft's EU Data Boundary) | Operations and staff controls on top of location | Public sector, strict contracts | Fewer services, higher prices | Higher | Medium |
| A regional provider (Hetzner, OVHcloud, Scaleway in the EU) | Local provider and jurisdiction | EU-only workloads | Smaller ecosystem | Cheaper | Medium |

**Recommended.** Get the exact requirement from legal counsel, then pick
an in-country region and keep replicas, backups, and logs in the same
jurisdiction; runner-up, tenant home regions once you serve several
jurisdictions. A side project picks the right region; a startup audits
third-party processors; a large company partitions data by residency.

**Watch out.** GeoDNS and edge routing are not residency controls;
enforce residency where the data is stored.

**Go deeper.** [Multi-AZ and multi-region architecture](../../08-devops-and-deployment/load-balancing-and-multi-server/multi-az-and-multi-region-architecture.md),
[cloud provider landscape](../cloud-providers/cloud-provider-landscape.md),
[compliance and audit readiness](../../08-devops-and-deployment/devsecops-and-cloud-security/compliance-and-audit-readiness.md).

## Several servers need the same files

**Symptom.** Servers see different files; an `rsync` cron job copies
uploads or configuration between machines and sometimes falls behind.

**How to confirm.** Compare file listings or checksums across servers;
find the sync job and its failures.

**Likely causes.** State on local disks that more than one server needs:
uploads, generated reports, configuration, or session files.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Object storage (S3 API) | One durable copy for every server | User files and generated output | Not a POSIX file system | Cheap | Medium |
| Managed network file system (EFS, Azure Files, Filestore) | A shared mount | Software that needs a path (CMS, legacy) | Latency, locking, cost | Moderate to expensive | Low |
| Bake files into the image or deploy them with the release | Identical read-only files | Assets, templates | Changes need a deploy | Free | Low |

**Recommended.** Object storage for user files, configuration through
environment variables and secrets, static assets in the build or a CDN;
a network file system only when software insists on a path. This holds
for every team size.

**Watch out.** A single self-run NFS server is a new single point of
failure, and hot data on NFS is slow.

**Go deeper.** [Block, file, and object storage](../storage/block-file-and-object-storage.md),
[object and file storage](../../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md).

## Database storage keeps growing

**Symptom.** Storage grows by tens of gigabytes a month; backups and
restores get slower; some queries slow down; the database line of the
bill rises.

**How to confirm.** Sizes per collection or table (MongoDB `db.stats()`
and `$collStats`, PostgreSQL `pg_total_relation_size`), growth per month,
and index sizes.

**Likely causes.** Event, log, or session data kept forever; files stored
inside the database; unused indexes; real business growth.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Expire data automatically (MongoDB TTL index, dropping old partitions) | Deletes by age | Sessions, events, logs | Needs an agreed retention | Free | Low |
| Archive cold data to object storage | Cheap long-term storage | History and analytics | Queried separately | Cheap | Medium |
| Scale storage, then shard | Holds real growth | Data that must stay online | Cost; sharding is complex | Moderate to expensive | Low to high |

**Recommended.** Agree retention and expire or archive first, keep files
in object storage, then scale storage; shard only when one node cannot
hold the working set. A side project adds a TTL index (for example
`db.events.createIndex({ createdAt: 1 }, { expireAfterSeconds: 2592000 })`
for 30 days); a startup archives monthly; a large company plans
partitioning or sharding.

**Watch out.** Storage autoscaling hides growth until the bill arrives.

**Go deeper.** [Time series and TTL](../../04-databases/mongodb/time-series-and-ttl.md),
[database scaling](../../05-application-architecture/scalability/database-scaling.md),
[sharding](../../04-databases/mongodb/sharding.md).

## Someone deleted data by accident

**Symptom.** Records or documents are gone after a mistaken
`deleteMany({})` or `DELETE` without a filter; a bucket was emptied; a
`terraform destroy` hit the wrong environment.

**How to confirm.** Audit logs (CloudTrail, database audit logs, the
MongoDB oplog) for who deleted what and when; the newest backup and the
point-in-time window; object versions in the bucket.

**Likely causes.** Broad write permissions; scripts run against
production by mistake; no deletion protection.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Point-in-time restore to a new instance, then copy back | Recovers to just before the delete | Managed databases | Restore and merge time | Cheap | Medium |
| Object versioning or soft delete (S3 versioning, Azure Blob and Cloud Storage soft delete) | Restores deleted objects | Buckets | Old versions cost storage | Cheap | Low |
| Guardrails (deletion protection, `prevent_destroy`, least privilege, soft delete in the app) | Prevents the mistake | Every production system | Some friction | Free | Low to medium |

**Recommended.** Stop writes to the affected data, restore from
point-in-time recovery into a separate instance, and copy back only the
missing records; then add versioning, deletion protection, and least
privilege. A side project relies on backups and versioning; a startup
adds deletion protection and separate production credentials; a large
company adds Object Lock retention and approvals for destructive
operations.

**Watch out.** Restoring over the production database throws away
everything written since the backup.

**Go deeper.** [Database backups and point-in-time recovery](../../08-devops-and-deployment/backups/database-backups-and-point-in-time-recovery.md),
[restore testing and runbooks](../../08-devops-and-deployment/backups/restore-testing-and-runbooks.md),
[Amazon S3 in depth](../aws/amazon-s3-in-depth.md).

## Revision questions

1. Users report a certificate warning at 09:00 although renewal ran at
   02:00. What do you check first, and what is the likely cause? (Whether
   the server was reloaded, and whether another hop such as the CDN or an
   internal balancer serves an older certificate.)
2. Nginx logs `upstream prematurely closed connection` a few times an hour
   at quiet periods. Which timeouts do you compare, and how do you fix it?
3. A zone fails and the surviving zones fall over too. What was missing in
   the design, and how much capacity do three zones need? (Static
   stability: 150% of peak, so two zones carry everything.)
4. A deploy at 14:00 raised the error rate, and the migration renamed a
   column. Why can you not simply roll back, and what process prevents
   this?
5. Redis restarted and the database hit 100% CPU for 20 minutes. Name three
   changes that prevent a repeat.
6. A developer ran `deleteMany({})` on the tasks collection at 10:42.
   Describe the restore without losing tasks created after 10:42.
7. Your backups run nightly and a restore takes four hours. What are your
   RPO and RTO, and what would cut each?
8. An EU customer requires EU-only data. List four places a copy could
   hide outside the main database.

## Further learning

- [Disaster recovery, RPO, and RTO](../../08-devops-and-deployment/backups/disaster-recovery-rpo-and-rto.md)
- [Resilience patterns across servers](../../08-devops-and-deployment/load-balancing-and-multi-server/resilience-patterns-across-servers.md)
- [Incident response and postmortems](../../08-devops-and-deployment/monitoring-and-logging/incident-response-and-postmortems.md)
- [Amazon Builders' Library: Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- [MongoDB: Replica set elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/)
- [Google SRE book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- Next: [security, cost and operations problems and solutions](security-cost-and-operations-problems.md). Back to the [infrastructure problems and solutions overview](../infrastructure-problems-and-solutions.md).
