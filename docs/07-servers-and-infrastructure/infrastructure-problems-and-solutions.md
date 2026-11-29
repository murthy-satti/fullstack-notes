# Infrastructure Problems and Solutions

This guide starts from the problem, not the tool. Each scenario begins
with what users and graphs show ("traffic doubled and the server is at
100% CPU", "the certificate expired", "the bill doubled"), proves the
cause, compares the real options with their relative cost and effort,
and recommends one, including how the choice changes for a side
project, a startup, and a large company. The tools themselves are
taught in the other subjects of this section and in DevOps; every
scenario links there for the how.

## How to read a scenario

- **Symptom:** what users, dashboards, and logs show, with numbers.
- **How to confirm:** the commands, metrics, or traces that prove the
  cause before you change anything.
- **Likely causes:** ranked, most common first.
- **Options:** a table of real choices, each with when it fits, its
  trade-offs, and relative cost and effort (Low, Medium, High).
- **Recommended:** the pick and the runner-up, why, and how the pick
  changes for a side project, a startup, and a large company.
- **Watch out:** the mistake people make most often.
- **Go deeper:** the lessons that teach the tools involved.

## Where to look first

![Diagram: symptom to where to look. If the site is down or unreachable for everyone, it is an outage: check DNS, the certificate, load balancer health, the process, and the zone, on the reliability and data page. Otherwise, if there are 5xx errors for some requests, read the proxy log first, where 502 means the app was unreachable and 504 means it was too slow, then check memory and disk, on the reliability and data page. Otherwise, if it is slow or struggling with traffic, find the saturated tier among CPU, database, queueing, hot paths, and the edge, on the traffic and speed page. Otherwise, if data or files are missing or a disk is filling, stop the loss and restore from backups, on the reliability and data page. Otherwise, if it is an attack, a leaked key, or a surprising bill, contain it, on the security, cost, and operations page. If you cannot tell, add visibility first with metrics, logs, traces, uptime checks, and alerts. During an incident, restore service first, change one thing at a time, and write down what you saw and did.](infrastructure-problems-decision-flow.svg)

Walk the request path from the outside in (user, DNS, CDN, load
balancer or proxy, app, database, cache, queue, storage) and stop at the
first hop that is broken or saturated.

## Scenario index

### Traffic and speed

| Symptom | Likely layer | First fix | Scenario |
|---|---|---|---|
| CPU at 100% after traffic doubled | App servers | Use every core, then scale out | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#traffic-doubled-and-the-server-is-at-100-cpu) |
| Viral spike overwhelms the site | Edge, app, database | Cache public pages at the CDN | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#a-sudden-viral-spike-overwhelms-the-site) |
| Slow at the same peak every day | Autoscaling | Scheduled scaling before the peak | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#every-weekday-peak-slows-the-site-down) |
| One endpoint gets most traffic | App, database | Microcache or Redis with coalescing | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#one-endpoint-gets-most-of-the-traffic) |
| Database CPU high on reads | Database | Indexes, then cache, then replicas | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#the-database-is-the-bottleneck-on-reads) |
| Writes slow, replicas lag | Database, disk | Batch writes, queue bursts | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#the-database-is-the-bottleneck-on-writes) |
| "Too many connections" | App pools, database | Pool math, a pooler | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#the-database-runs-out-of-connections) |
| One server holds all WebSockets | Realtime tier | Redis backplane, heartbeats | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#websocket-connections-overload-one-server) |
| API slow while jobs run | Workers | Queue plus separate workers | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#background-jobs-slow-down-the-api) |
| Second server breaks logins | App state | Make the app stateless | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#one-server-is-no-longer-enough-the-first-scale-out) |
| Users abroad, one region | Region design | CDN, then a second region | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#users-on-several-continents-are-served-from-one-region) |
| Bots eat the capacity | Edge | CDN bot management, caching | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#bots-and-scrapers-eat-the-capacity) |
| A few clients flood the API | Gateway, proxy | Per-key limits, `429` | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#a-few-clients-send-far-too-many-requests) |
| Slow for far-away users | Network distance | CDN in front of everything | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#pages-are-slow-for-far-away-users) |
| Slow first load of the web app | Frontend, CDN | Immutable caching, compression | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#the-web-app-is-slow-on-first-load) |
| API slow, cause unknown | Any hop | Time each hop, then trace | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#api-responses-are-slow-find-the-slow-hop) |
| One page or query slow | Database | Fix the index or the N+1 | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#one-query-or-page-is-slow-missing-index-n1) |
| Images and video slow | Media delivery | Resizing service, managed video | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#images-and-video-load-slowly) |
| First request slow, later fast | TLS, connections | TLS 1.3, HTTP/2 or 3, edge TLS | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#new-connections-are-slow-tls-handshakes-and-round-trips) |
| Random 1-5 s connection waits | DNS | Anycast DNS, sane TTLs, reuse | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#dns-lookups-are-slow-or-flaky) |
| Seconds after idle on serverless | Platform | One warm instance, slimmer start | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#serverless-cold-starts-add-seconds) |
| Fast when quiet, slow at peak | Capacity (queueing) | Keep utilisation under ~70% | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#pages-are-fast-when-quiet-but-slow-under-load) |
| Random slowness on a shared VM | Host | Non-burstable instance, set IOPS | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#performance-is-uneven-on-a-shared-vm-a-noisy-neighbour) |
| Uploads slow or `413` | Proxy, storage | Direct-to-storage signed URLs | [open](infrastructure-problems-and-solutions/traffic-and-speed-problems.md#uploads-are-slow-or-fail) |

### Reliability and data

| Symptom | Likely layer | First fix | Scenario |
|---|---|---|---|
| Server crashed or process died | Process, host | Supervisor restarts, two instances | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#the-server-crashed-or-the-process-died) |
| A zone or region is down | Region design | Spread across zones, fail over | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#a-whole-availability-zone-or-region-is-down) |
| A deploy broke production | Release | Roll back, then canary | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#a-deploy-broke-production) |
| Certificate expired | TLS | Renew, automate, alert on expiry | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#the-tls-certificate-expired) |
| DNS change broke the site | DNS | Revert the record, lower TTL first | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#a-dns-change-broke-the-site) |
| A third-party API is down | Dependency | Timeouts, circuit breaker, fallback | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#a-third-party-api-is-down) |
| Memory climbs, OOM kills | App process | Heap snapshot, memory limit | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#memory-leaks-and-oom-kills) |
| 502 or 504 at the proxy | Proxy, app | Read the proxy error log | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#502-or-504-errors-at-the-proxy) |
| Disk full | Host disk | Free space, find the grower | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#the-disk-is-full) |
| Database failed over | Database | Retryable connections, test failover | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#the-database-failed-over) |
| Cache outage overloads the DB | Cache | Request coalescing, jittered TTLs | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#a-cache-outage-stampedes-the-database) |
| Unsure what can fail alone | Architecture | Single-point-of-failure audit | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#auditing-single-points-of-failure) |
| Where to keep user uploads | Storage | Object storage plus a CDN | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#where-to-store-and-serve-user-uploads) |
| Logs filling the disk | Host, logging | Rotation, ship logs off the host | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#logs-are-filling-the-disk) |
| Large files and downloads | Storage, CDN | Range requests from object storage | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#large-files-and-downloads) |
| Backups untested | Data | Automated backups, restore drills | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#backups-and-restore) |
| Data must stay in a country | Region, storage | Pin regions, block replication out | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#data-must-stay-in-one-country) |
| Servers need the same files | Storage | Object storage, or a managed share | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#several-servers-need-the-same-files) |
| Database storage keeps growing | Database | Archive, TTL, right indexes | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#database-storage-keeps-growing) |
| Data deleted by accident | Data protection | Versioning, object lock, restore | [open](infrastructure-problems-and-solutions/reliability-and-data-problems.md#someone-deleted-data-by-accident) |

### Security, cost, and operations

| Symptom | Likely layer | First fix | Scenario |
|---|---|---|---|
| Flood of traffic, DDoS | Edge | CDN or cloud DDoS protection | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#a-ddos-attack) |
| SSH brute force on open ports | Network | Close ports, private access | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#ssh-brute-force-on-exposed-admin-ports) |
| A key or secret leaked | Identity | Revoke, rotate, audit use | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#a-key-or-secret-leaked) |
| Servers in public subnets | Network | Private subnets behind a load balancer | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#servers-sit-in-public-subnets) |
| Surprise cloud bill | Billing | Cost by usage type, budgets | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#a-surprise-cloud-bill) |
| Paying for idle capacity | Billing, scaling | Rightsize, scale to zero, schedule | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#paying-for-idle-capacity) |
| Choosing a first host | Platform | Managed platform or simple VPS | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#choosing-a-first-host-for-a-new-project) |
| Outgrowing a single VPS | Architecture | Stateless app, managed database | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#moving-off-a-single-vps) |
| Too much manual server work | Operations | Infrastructure as code, managed services | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#too-much-manual-server-work) |
| Problems found by users first | Observability | Metrics, logs, uptime alerts | [open](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md#no-visibility-into-what-is-happening) |

**Review:** [traffic and speed problems](infrastructure-problems-and-solutions/traffic-and-speed-problems.md) · [reliability and data problems](infrastructure-problems-and-solutions/reliability-and-data-problems.md) · [security, cost, and operations problems](infrastructure-problems-and-solutions/security-cost-and-operations-problems.md)

## Further learning

- [Incident response and postmortems](../08-devops-and-deployment/monitoring-and-logging/incident-response-and-postmortems.md)
- [Finding bottlenecks](../08-devops-and-deployment/performance-and-reliability-testing/finding-bottlenecks.md)
- [Google SRE Book: Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
