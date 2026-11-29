# How a CDN Works

This lesson opens up a CDN and follows one request through it: how the
user is steered to a point of presence (PoP), what happens inside that
PoP, how the cache key is built, why a thousand simultaneous misses turn
into one origin request, how a second cache tier protects the origin, and
how purges travel to hundreds of locations in a fraction of a second. It
then does the arithmetic that decides whether a CDN helps you at all: hit
ratios per PoP and per shield, byte hit ratio versus request hit ratio,
and the latency saved, or not saved, for uncacheable API calls.

Two neighbouring lessons cover the parts you configure:
[HTTP and CDN caching](../../05-application-architecture/caching/http-and-cdn-caching.md)
explains `Cache-Control`, freshness, and revalidation, and
[CDN setup and edge caching](../../08-devops-and-deployment/domains-dns-and-email/cdn-setup-and-edge-caching.md)
walks through origins, cache rules per path, and purging from code. This
lesson is about the machinery underneath, so you can predict what those
settings will do.

## Why it matters

A CDN's behaviour follows from a few mechanisms: steering, cache keys,
tiering, collapsing, TTLs, eviction, and purge propagation. If you know
them, you can predict the origin's load before a launch ("95% edge hit
ratio, 70% shield hit ratio, so 1.5% of 4,000 requests per second, about
60, reach the API"), explain why a popular page is a hit in London and a
miss in Lagos, see why a 90% hit ratio still leaves most of the egress
bill at the origin, and know that an uncacheable API call is not faster
through a CDN once the connection is warm.

Without that model, CDN problems look random: a purge that "did not
work" because a lagging replica refilled the cache, or users routed to
another continent because their resolver is there. Each has a mechanical
cause and a mechanical fix.

## Real-world usage

- **Cloudflare: every server does everything.** The
  [Unimog post](https://blog.cloudflare.com/unimog-cloudflares-edge-load-balancer/)
  describes a layer 4 load balancer that makes every server in a data
  centre a load balancer, because Cloudflare runs the same software, and
  almost every service, on every edge server: a PoP is a pool of
  identical machines, not specialised appliances.
- **Fastly: one owner per object inside a PoP.** Fastly's
  [clustering guide](https://www.fastly.com/documentation/guides/full-site-delivery/fastly-vcl/clustering-in-vcl/)
  explains that the delivery node that accepts a request hashes it to a
  fetch node, the object's primary storage location in the PoP, which
  also aggregates simultaneous misses into one origin request.
- **CloudFront: popular objects stay at the PoP, the rest one tier up.**
  The [CloudFront documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
  says PoPs "might remove" objects that become less popular to make room,
  and that regional edge caches, which have larger caches, keep them
  longer. AWS lists more than 750 PoPs and 15 regional edge caches on its
  [features page](https://aws.amazon.com/cloudfront/features/) (November
  2026).
- **Cloudflare: purging hundreds of cities in milliseconds.**
  [Instant Purge](https://blog.cloudflare.com/instant-purge/) (September 2024)
  reported a median global purge time under 150 ms for purges by tag,
  hostname, and prefix, after Cloudflare rebuilt purge so that every data
  centre processes requests itself instead of relaying through a core.

**Popular tools and providers:** Cloudflare, Amazon CloudFront, Akamai,
Fastly, Azure Front Door, Google Cloud CDN and Media CDN, Bunny CDN,
Gcore; for running your own caching tier, Varnish, Nginx, and Apache
Traffic Server; for checking behaviour, `curl`, `dig`, CDN logs, and
WebPageTest.

## How it works

### Data plane and control plane

The **data plane** is the PoPs, the mid-tier caches, and the backbone
between them and the origin regions; it carries every request. The
**control plane** steers users to PoPs and pushes configuration,
certificates, and purges to every location, and collects logs. A
configuration push reaches every PoP within seconds, so a bad rule
becomes a global outage within seconds too.

### Inside a point of presence

![Diagram: inside one PoP. Users connect over TLS or HTTP/3; border routers speak BGP and filter attack packets; a layer 4 balancer spreads connections with ECMP and a hash per connection; the connection lands on any of four identical servers, each terminating TLS, applying the WAF, running edge code, and holding a cache shard in RAM and SSD; server 1 hashes the request's cache key and forwards it to server 3, which owns the key; server 3 answers from its cache or, on a miss, fetches from the shield or the origin; because each object is stored once per PoP, four servers with 2 TB of SSD each hold up to 8 TB of distinct objects.](cdn-pop-anatomy.svg)

A PoP is a cluster of commodity servers behind routers:

1. **Routers** announce the CDN's address prefixes over BGP and drop
   obvious attack traffic.
2. **A layer 4 balancer** spreads TCP connections and QUIC flows across
   servers by hashing each connection's addresses and ports, so every
   packet of one connection reaches the same server. Cloudflare's Unimog
   runs on the servers themselves; the general techniques (ECMP, Maglev
   hashing, XDP) are covered in
   [layer 4 and layer 7 internals](../load-balancing/layer-4-and-layer-7-internals.md).
3. **The receiving server** terminates TLS, parses HTTP, runs the WAF and
   any edge code, and computes the cache key.
4. **The owner of the key** is found by consistent hashing over the
   PoP's servers. If the receiving server is not the owner, it forwards
   the request inside the PoP. The owner checks its memory and SSD tiers
   and, on a miss, fetches from upstream.

Why the owner step matters: without it, every server caches whatever its
connections happened to request. Forty servers with 2 TB of SSD each then
hold forty copies of the popular objects and only about 2 TB of distinct
content. With one owner per key, the same PoP holds up to 80 TB of
distinct objects, and each object costs one upstream fetch per PoP
instead of one per server. The cost is one extra hop inside the data
centre, which is well under a millisecond.

Inside each server the cache is tiered too: the hottest objects in RAM,
the rest on SSDs, and eviction picks objects to drop when the space is
needed (usually a variant of least recently used). That is why a TTL is
a maximum, not a promise: CloudFront's documentation notes that "an object
that is seldom requested is evicted" and can no longer be served, even as
a stale fallback.

### Steering users to a PoP: DNS or anycast

![Diagram: two panels. DNS steering, used by CloudFront, Akamai, and Azure Front Door Standard and Premium: a user in Berlin asks an ISP resolver in Berlin, which queries the CDN's name server; the name server maps the resolver or the ECS client subnet to the Frankfurt PoP and answers with its unicast address 203.0.113.10; the user connects to that address; answers can follow load and health, but the CDN sees the resolver, not the user, and failover waits for resolver caches. Anycast, used by Cloudflare, Google Cloud CDN, and Front Door classic: DNS returns 198.51.100.7 to everyone; PoPs in London, Frankfurt, and Singapore all announce 198.51.100.0/24; the user's packets follow the best BGP path to Frankfurt, or to London if Frankfurt fails and withdraws its route; one address and no DNS cache delay, attack traffic spread across PoPs, but routing policy rather than distance picks the PoP.](cdn-steering-dns-vs-anycast.svg)

Every CDN has to answer "which PoP serves this user?" before the first
byte moves. There are two families of answers, and the general behaviour
of each (resolver location, EDNS Client Subnet, BGP convergence) is
explained in
[global traffic management](../../08-devops-and-deployment/load-balancing-and-multi-server/global-traffic-management.md).
What matters for a CDN:

| | DNS steering | Anycast |
|---|---|---|
| How a PoP is chosen | The CDN's name server returns addresses of a PoP picked for the querying resolver (or the client subnet it forwards) | Every PoP announces the same prefix; internet routing delivers packets to one of them |
| Who uses it (late 2026) | CloudFront, Akamai, Azure Front Door Standard and Premium | Cloudflare, Google Cloud CDN (through the global load balancer's anycast address), Azure Front Door classic |
| Load awareness | High: answers can change per resolver as PoPs fill up | Lower: the CDN shifts load by adjusting route announcements |
| Failover | Next DNS answer, after resolver caches expire | Withdraw the route; routers converge in seconds |
| Weak spot | Users behind distant resolvers without ECS | Long-lived flows if routes change mid-connection; distance is not guaranteed |
| Fixed IP for allowlists | No (addresses change) unless the CDN sells static IPs | Yes |

Real providers blend the two. Azure Front Door Standard and Premium pick
a unicast PoP address at DNS resolution with a Traffic Manager based load
architecture and, per Azure's documentation, fall back to "the location
of the DNS resolver" when the user's location is unknown. CloudFront, a
DNS-steered network, sells
[Anycast static IP lists](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/request-static-ips.html)
for customers who need fixed addresses for firewall allowlists or zone
apex records.

### Cache keys and variants

The cache key decides which requests share a stored response. Each CDN
starts from a default and lets you change it:

| CDN | Default key | Where you change it |
|---|---|---|
| CloudFront | Distribution domain and URL path; query strings, headers, and cookies only if the cache policy adds them | Cache policy (key) versus origin request policy (forwarded only) |
| Cloudflare | Scheme, host, path, and the full query string | Cache Rules: sort or ignore the query string and key by device type on any plan; include or exclude named parameters, headers, cookies, host, country, or language on Enterprise |
| Fastly | Host and URL | VCL `vcl_hash` or Compute code |

Within one key, a CDN may also keep several **variants** of a response,
for example one per `Accept-Encoding` value, which CloudFront normalises
to gzip, Brotli, or neither before using it. Every extra input multiplies
the number of objects:

```text
2,000 public template pages
x raw Accept-Language values seen in a week (about 900)    = 1,800,000 objects, most requested once
x 5 supported languages after normalising at the edge      =    10,000 objects, each requested often
```

Normalising at the edge (an edge function or rule that maps the header to
one of five values before the lookup) keeps the response correct and the
hit ratio high. The rules for what belongs in the key, and the security
traps of unkeyed inputs (cache poisoning, web cache deception), are in
[HTTP and CDN caching](../../05-application-architecture/caching/http-and-cdn-caching.md).

### Request collapsing

When a popular object expires, or a new one is published, many users ask
for it within the same few hundred milliseconds. Without coordination,
every one of those requests misses and goes to the origin: a **cache
stampede** (or thundering herd).

**Request collapsing** (also called request coalescing) lets the first
miss go upstream and parks the others until the response arrives:

- **CloudFront** pauses additional requests with the same cache key until
  the first response arrives, sends that response to all of them, and logs
  the first as `Miss` and the collapsed ones as `Hit`. It collapses only
  requests that share a key, and you can turn it off per object with a
  minimum TTL of 0 and `Cache-Control: no-store`, `no-cache`, `private`,
  or `max-age=0`.
- **Fastly** queues misses on a waiting list by default. If the response
  turns out to be uncacheable, it cannot be shared, so the queued requests
  go to the origin **one after another**, not in parallel; Fastly
  recommends marking such requests as "pass" up front so they skip the
  queue.
- **Cloudflare** streams one origin response to every waiting client
  ("Concurrent Streaming Acceleration") and collapses per data centre.
- **Nginx** does it with `proxy_cache_lock`, covered in
  [proxying, caching and protecting upstreams](../nginx/proxying-upstreams-and-caching.md).

Worked example: a template page expires while 2,000 requests per second
arrive worldwide across 50 busy PoPs (40 per second each), and the origin
takes 300 ms to render it.

```text
No collapsing, no shield:  each PoP sends every request during the 300 ms fetch
                           40/s x 0.3 s = 12 per PoP x 50 PoPs = 600 origin requests at once
Collapsing at each PoP:    1 per PoP                           =  50 origin requests
Collapsing plus a shield:  the shield collapses the 50         =   1 origin request
```

The second rule from the Fastly behaviour matters for correctness: an
edge must never hand one user's uncacheable response to the other users
who waited for it. The mini edge in the practical examples below shows
both behaviours.

### Tiered caching and origin shields

A second cache layer between the PoPs and the origin turns many
independent misses into one. Every large CDN has one: CloudFront regional
edge caches plus the optional Origin Shield, Cloudflare Tiered Cache
(Smart topology on all plans, more topologies on Enterprise), Fastly
shielding, Akamai Tiered Distribution, and Bunny's Origin Shield. The
provider-by-provider table is in
[CDN setup and edge caching](../../08-devops-and-deployment/domains-dns-and-email/cdn-setup-and-edge-caching.md#origin-shield-and-tiered-caching).

Two details are worth knowing:

- **Not everything goes through the tier.** CloudFront sends `PUT`,
  `POST`, `PATCH`, `OPTIONS`, and `DELETE` and "dynamic requests, as
  determined at request time" straight from the PoP to the origin, and
  skips the regional cache when the S3 origin is in the same AWS Region
  as that regional cache.
- **A persistent tier is a separate product.** Cloudflare
  [Cache Reserve](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/)
  stores eligible objects (cacheable, with a freshness TTL of at least
  10 hours and a `Content-Length`) in R2-backed storage for 30 days by
  default, so rarely requested objects stop being evicted and refetched.

The arithmetic for why a shield helps is the next section.

### Hit ratio math

Three numbers describe a CDN's effect:

- **Request hit ratio:** the share of requests answered from cache.
- **Byte hit ratio:** the share of bytes answered from cache. It decides
  your origin egress bill and your origin bandwidth.
- **Origin offload:** the share of requests (or bytes) that never reach
  the origin, counting every tier.

With an edge hit ratio `h1` and a shield hit ratio `h2` on the edge's
misses, the origin sees `(1 - h1) x (1 - h2)` of all requests.

**Worked origin-load example (TaskFlow launch day).** Marketing expects
4,000 requests per second at peak across the web app, public API, and
media.

```text
Without a CDN:                                      4,000 requests/s at the origin
Edge hit ratio 92%:      4,000 x 0.08             =   320 requests/s reach the next tier
No shield:                                            320 requests/s at the origin
Shield hit ratio 75%:      320 x 0.25             =    80 requests/s at the origin
Share of traffic at the origin: 0.08 x 0.25        =   2%
```

So the API tier needs capacity for about 80 requests per second plus
headroom, not 4,000, as long as the hit ratios hold. The two ways they
fail are purges (every PoP goes cold together) and the long tail.

**Why the long tail misses.** For one object at one cache, with requests
arriving at random at `r` per second and a TTL of `T` seconds, each miss
is followed on average by `rT` hits before the copy expires. The hit
ratio is therefore `rT / (1 + rT)`:

![Diagram: a chart of hit ratio against requests per TTL window on a log scale from 0.01 to 1,000, following the curve rT divided by 1 plus rT: about 9% at 0.1, 50% at 1, 91% at 10, and 99% at 100; a long-tail object requested once every 10 minutes at one PoP with a 60 second TTL sits at 9%; a popular object requested once a minute at one PoP sits at 50%; the same object at a shield receiving the misses of 300 PoPs, 2.5 per second, sits at 99%.](cdn-ttl-hit-ratio-curve.svg)

A page that gets 5 requests per second worldwide sounds popular, but
spread over 300 PoPs it is one request per minute per PoP. With a
60-second TTL, each PoP hits only half the time, and without a shield
the origin sees 150 requests a minute for that one page. The shield sees
the 2.5 misses per second of all PoPs together, so it hits 99% of the
time and the origin sees about one request a minute. The
[TTL model](#modelling-ttls-and-shields) below prints this table for
several TTLs. Two lessons follow:

- **Longer TTLs plus purging beat short TTLs.** Raising `T` from 60
  seconds to an hour takes the per-PoP hit ratio for that page from 50%
  to 98%. Use a long `s-maxage` and purge by tag when the content changes.
- **Tiering matters more for the long tail than for the head.** The top
  1% of objects hit everywhere anyway; the shield rescues the millions of
  objects that each PoP sees too rarely.

**Byte hit ratio.** A site can hit 90% of requests and still send most of
its bytes from the origin, because the misses are often the large files.
The log analysis in the practical examples gives exactly that result on
sample data: 90% of requests are hits but only 42% of bytes, because one
50 MB download misses more often than the small scripts. Watch both
numbers, and give large files their own cache rules (see
[delivering images, video, and large files](delivering-images-video-and-large-files.md)).

### Purging and invalidation mechanics

A purge is a control-plane message that must reach every location that
might hold the object:

1. Your API call reaches the CDN's purge service and is authorised.
2. The purge is fanned out to every PoP and tier, either through a
   central queue or, as in Cloudflare's redesign, by letting each data
   centre handle purge requests directly.
3. Each cache server either deletes the matching objects (a **hard
   purge**) or marks them stale (a **soft purge** or invalidation), so
   the next request revalidates with `If-None-Match` and can reuse the
   copy if the origin answers `304`.
4. Tag purges need an index from each tag to the cache keys that carry it,
   built when responses with `Cache-Tag` or `Surrogate-Key` headers were
   stored.

Typical speeds: Fastly reports about 150 ms on average for surrogate-key
purges; Cloudflare's Instant Purge (September 2024) reported a median of
about 150 ms for tag, hostname, and prefix purges and about 235 ms for
single-file purges; CloudFront documents invalidations as completing in
under two minutes. Limits apply:
CloudFront processes 150 paths or tags per second per account and one
wildcard invalidation per second; Cloudflare rate-limits purge requests
per plan.

**The purge race.** Purging is only half of a content update. If the
application purges right after writing to the primary database, the next
request may be served by a read replica that has not caught up yet, and
the CDN stores the old version again for a full TTL:

```text
t = 0 ms     API writes template 42 (primary) and purges tag template-42
t = 50 ms    CDN miss for template 42; origin reads a replica still 200 ms behind
t = 60 ms    the stale version is cached for s-maxage = 3,600 s
```

Fixes: read your own writes from the primary for purge-related paths,
purge a second time after the replica lag window (shown in the
practical examples), or version the content so the URL itself changes.

**Purge everything** is the most expensive button on a CDN: every PoP and
tier becomes cold at once, and the first minute after it looks like the
"no CDN" line of the launch-day example. Version asset URLs so deploys
never need it.

### TLS at the edge

Every PoP terminates TLS for your domain, which has consequences:

- **The CDN holds a key for your domain.** Most teams let the CDN issue
  and rotate it (ACM certificates from `us-east-1` for CloudFront,
  Cloudflare Universal SSL, Front Door managed certificates); Cloudflare
  Keyless SSL instead asks your key server to sign each handshake.
- **The origin connection is a second TLS session.** It needs its own
  certificate valid for the name the CDN connects to. Modes that send
  plain HTTP to the origin (Cloudflare's "Flexible") cause redirect loops
  when the origin also redirects to HTTPS; see
  [debugging proxy chains](../reverse-proxy/debugging-proxy-chains.md).
- **Proving the request came from the CDN.** Origin authentication with
  client certificates (Cloudflare Authenticated Origin Pulls, CloudFront
  origin mutual TLS) or a secret header, plus allowlisting the CDN's
  ranges, is covered in
  [edge protection: WAF, DDoS, and bots](../../08-devops-and-deployment/devsecops-and-cloud-security/edge-protection-waf-ddos-and-bots.md).
- **New protocols arrive at the edge first.** HTTP/3 over QUIC and hybrid
  post-quantum key agreement reach CDNs before most origins. Cloudflare
  negotiates post-quantum key agreement with browsers that support it;
  CloudFront supports `X25519MLKEM768` with TLS 1.3 viewers and can pass
  the negotiated group to the origin in the `CloudFront-Viewer-TLS-Details`
  header. The origin side lags far behind, which is one more reason to let
  the edge terminate.

### What a CDN does for dynamic and API traffic

![Diagram: time to first byte for a user in Mumbai and an origin in Virginia, assuming 190 ms user-to-origin, 10 ms user-to-PoP, and 180 ms PoP-to-origin round trips. Direct on a new connection: TCP 190, TLS 190, request 190, total 570 ms. CDN hit on a new connection: three 10 ms round trips, 30 ms. CDN miss with a warm PoP-to-origin connection: 10 for TCP, 10 for TLS, then 10 plus 180 for the request, 210 ms. Direct on a reused connection: 190 ms. CDN miss on reused connections: 10 plus 180, 190 ms. Handshakes with a nearby PoP save the most; on an already-open connection an uncached request gains nothing.](cdn-latency-direct-vs-edge.svg)

An uncacheable API call still benefits from a CDN, but only in specific
ways:

- **Split TCP and TLS.** The handshakes, which take one round trip each
  for TCP and TLS 1.3, happen with a PoP 10 ms away instead of an origin
  190 ms away. Azure's Front Door documentation calls this split TCP: the
  "short connection" to the PoP takes a few short round trips and the
  "long connection" to the origin "can be pre-established and then
  reused".
- **Warm, pooled origin connections.** The PoP keeps connections open to
  the origin, so a miss pays one long round trip, not three.
- **Better paths.** Route optimisation over the provider's backbone
  (Cloudflare Argo Smart Routing, now part of Smart Shield; Akamai's
  route optimisation; the AWS backbone for CloudFront) avoids congested
  public internet paths.
- **Protection and policy.** WAF, rate limiting, bot rules, and DDoS
  absorption happen before your servers see the request.
- **Micro-caching.** Semi-dynamic, non-personal responses (a public
  leaderboard, a product's stock level) cached for 1 to 5 seconds with
  `s-maxage` remove most origin load at peak while staying fresh enough.

What the CDN does not do: on a connection the app already holds open, an
uncached request costs the same 190 ms with or without it. And it adds
constraints: request body limits (100 MB on Cloudflare's Free and Pro
plans, 64 GB on CloudFront), origin timeouts (CloudFront's response
timeout is configurable from 1 to 120 seconds, more on request;
Cloudflare returns `524` when its proxy read timeout expires), and
WebSocket idle timeouts (CloudFront closes a WebSocket after 10 minutes
without bytes from the origin).

## When to use and when not to use

| Traffic | What the CDN adds | Verdict |
|---|---|---|
| Hashed static assets, images, fonts | Near-100% hit ratio, lower latency, lower egress | Always |
| HTML of public pages | Hits with short TTLs or revalidation, tag purges on publish | Usually |
| Public, read-heavy API responses | Micro-caching, collapsing, shield | Usually |
| Personalised API calls | TLS near the user, warm connections, WAF, DDoS absorption | Often, with caching disabled |
| Video segments and large downloads | Offload of the heaviest bytes | Yes, with large-file settings |
| WebSockets, gRPC streams | Protection only; idle timeouts apply | Check limits first |
| Internal or single-region traffic | Little; adds a hop and a dependency | Usually not |
| Data that must stay in one jurisdiction | Only with region-restricted caching | Check the CDN's data localisation options |

## Practical examples

### A mini edge you can run locally

This 100-line Node.js program implements the core of an edge cache: a
cache key that keeps only the query parameters that matter, TTLs from
`s-maxage`, request collapsing that never shares an uncacheable
response, and `Age` and `X-Cache` headers. It starts its own slow origin
on port 8081, so nothing leaves your machine.

```js
// mini-edge.mjs: a tiny CDN edge (cache key, TTLs, request collapsing) in front of a slow local origin
// Run with Node 22+: node mini-edge.mjs   then: curl -i "http://127.0.0.1:8080/api/public/templates?page=2&utm_source=mail"
import http from "node:http";

const ORIGIN = "http://127.0.0.1:8081";
const KEY_PARAMS = new Set(["page", "lang"]); // only these query parameters change the response
const HOP_BY_HOP = ["connection", "keep-alive", "transfer-encoding", "content-length", "content-encoding"];
const cache = new Map();    // cache key -> { status, headers, body, storedAt, ttl }
const inFlight = new Map(); // cache key -> promise of one origin fetch (request collapsing)
const stats = { hits: 0, collapsed: 0, misses: 0, originRequests: 0 };

// Cache key: host + path + allowed query parameters in a fixed order (utm_* and friends are dropped)
function cacheKey(req) {
  const url = new URL(req.url, `http://${req.headers.host ?? "localhost"}`);
  const kept = [...url.searchParams]
    .filter(([name]) => KEY_PARAMS.has(name))
    .sort(([a], [b]) => a.localeCompare(b));
  return `${url.host}${url.pathname}?${new URLSearchParams(kept)}`;
}

// Shared-cache TTL from Cache-Control: s-maxage wins over max-age; private, no-store, no-cache mean 0
function sharedTtl(cacheControl) {
  const cc = cacheControl.toLowerCase();
  if (/(^|,)\s*(private|no-store|no-cache)\b/.test(cc)) return 0;
  const match = /s-maxage=(\d+)/.exec(cc) ?? /max-age=(\d+)/.exec(cc);
  return match ? Number(match[1]) : 0;
}

async function fetchFromOrigin(key, req) {
  stats.originRequests += 1;
  const res = await fetch(ORIGIN + req.url, { headers: { "x-forwarded-host": req.headers.host ?? "" } });
  const headers = Object.fromEntries(res.headers);
  for (const name of HOP_BY_HOP) delete headers[name];
  const entry = {
    status: res.status,
    headers,
    body: Buffer.from(await res.arrayBuffer()),
    storedAt: Date.now(),
    ttl: res.status === 200 ? sharedTtl(res.headers.get("cache-control") ?? "") : 0,
  };
  if (entry.ttl > 0) cache.set(key, entry);
  return entry;
}

function send(res, entry, verdict, method) {
  const age = Math.floor((Date.now() - entry.storedAt) / 1000);
  res.writeHead(entry.status, { ...entry.headers, age: String(age), "x-cache": verdict });
  res.end(method === "HEAD" ? undefined : entry.body);
}

const edge = http.createServer(async (req, res) => {
  if (req.url === "/__stats") return res.end(JSON.stringify(stats) + "\n");
  if (req.method !== "GET" && req.method !== "HEAD") {
    // A real edge forwards these to the origin without caching; this demo keeps it short
    return res.writeHead(405, { allow: "GET, HEAD" }).end();
  }
  const key = cacheKey(req);
  const stored = cache.get(key);
  if (stored && (Date.now() - stored.storedAt) / 1000 < stored.ttl) {
    stats.hits += 1;
    return send(res, stored, "HIT", req.method);
  }

  let pending = inFlight.get(key);
  const leader = !pending;
  if (leader) {
    pending = fetchFromOrigin(key, req).finally(() => inFlight.delete(key));
    inFlight.set(key, pending);
  }
  try {
    let entry = await pending;
    if (!leader && entry.ttl === 0) {
      // Never hand an uncacheable (possibly personal) response to the requests that waited on it
      entry = await fetchFromOrigin(key, req);
    }
    stats[leader ? "misses" : "collapsed"] += 1;
    send(res, entry, leader ? "MISS" : "HIT-COLLAPSED", req.method);
  } catch {
    res.writeHead(502, { "content-type": "text/plain" }).end("origin unreachable\n");
  }
});

// The origin: 300 ms per response, cacheable by shared caches for 30 seconds
const origin = http.createServer((req, res) => {
  setTimeout(() => {
    res.writeHead(200, {
      "content-type": "application/json",
      "cache-control": "public, max-age=0, s-maxage=30",
    });
    res.end(JSON.stringify({ url: req.url, generatedAt: new Date().toISOString() }) + "\n");
  }, 300);
});

origin.listen(8081, "127.0.0.1");
edge.listen(8080, "127.0.0.1", () => console.log("edge on http://127.0.0.1:8080, origin on :8081"));
```

A test that fires 100 simultaneous requests, each with a different
tracking parameter, then asks for another page:

```js
// test-mini-edge.mjs: 100 concurrent requests that differ only in a tracking parameter
const base = "http://127.0.0.1:8080/api/public/templates";
const verdicts = await Promise.all(Array.from({ length: 100 }, (_, i) =>
  fetch(`${base}?utm_source=mail${i}&page=2`).then((res) => res.headers.get("x-cache"))));
const counts = {};
for (const v of verdicts) counts[v] = (counts[v] ?? 0) + 1;
console.log(counts, (await fetch(`${base}?page=3`)).headers.get("x-cache"));
console.log(await (await fetch("http://127.0.0.1:8080/__stats")).text());
```

```text
$ node test-mini-edge.mjs
{ MISS: 1, 'HIT-COLLAPSED': 99 } MISS
{"hits":0,"collapsed":99,"misses":2,"originRequests":2}
```

One origin request served 100 users, because the 100 different
`utm_source` values were removed from the key and the 99 later requests
waited for the first; `page=3` is a different key, so it costs the
second origin request. Change the
origin's header to `private, no-store` and the stats show 101 origin
requests (100 for `page=2`, 1 for `page=3`): each request that waited is
refetched on its own (in parallel here; Fastly sends them one after
another, as described above), and no one receives anyone else's
response.

### Modelling TTLs and shields

```js
// ttl-hit-ratio.mjs: expected hit ratio of a TTL cache, per PoP and at a shield (Node 22+)
// For Poisson arrivals at rate r per second and a fixed TTL T, each miss is followed by r*T hits on average,
// so hit ratio = rT / (1 + rT) and the origin sees one fetch per (1 + rT) requests.
const hitRatio = (rate, ttl) => (rate * ttl) / (1 + rate * ttl);
const missRate = (rate, ttl) => rate / (1 + rate * ttl); // fetches per second sent upstream

const globalRate = 5;  // requests per second for one object, worldwide
const pops = 300;      // PoPs that receive a share of those requests
const perPop = globalRate / pops;

console.log("TTL(s)  PoP hit   origin fetches/min   origin fetches/min");
console.log("                  (no shield)          (with shield)");
for (const ttl of [10, 60, 300, 3600]) {
  const noShield = missRate(perPop, ttl) * pops * 60;
  const withShield = missRate(missRate(perPop, ttl) * pops, ttl) * 60;
  console.log(
    String(ttl).padEnd(8) +
      (hitRatio(perPop, ttl) * 100).toFixed(1).padStart(6) + "%" +
      noShield.toFixed(1).padStart(15) +
      withShield.toFixed(2).padStart(21),
  );
}
```

```text
$ node ttl-hit-ratio.mjs
TTL(s)  PoP hit   origin fetches/min   origin fetches/min
                  (no shield)          (with shield)
10        14.3%          257.1                 5.86
60        50.0%          150.0                 0.99
300       83.3%           50.0                 0.20
3600      98.4%            4.9                 0.02
```

The model treats the shield's input as random arrivals, which is close
enough for planning. The table makes the two levers visible: a longer TTL
raises the per-PoP hit ratio, and a shield divides origin traffic by
roughly the number of PoPs for anything that is not extremely popular.

### Measuring hit ratios from CloudFront logs

CloudFront's standard logs are tab-separated files with a `#Fields:` header
that names each column. This script reads them (gzipped or not) and
reports request and byte hit ratios, how many edge misses Origin Shield
answered, the hit ratio per PoP, and the most-missed paths:

```python
# cf_hit_ratio.py: request and byte hit ratios from CloudFront standard (W3C, tab-separated) log files
# usage: python cf_hit_ratio.py logs/*.gz
import collections
import gzip
import sys

HIT_TYPES = {"Hit", "RefreshHit"}  # RefreshHit = served from cache after a 304 from the origin


def rows(path):
    opener = gzip.open if path.endswith(".gz") else open
    fields = []
    with opener(path, "rt", encoding="utf-8") as f:
        for line in f:
            if line.startswith("#Fields:"):
                fields = line.split()[1:]  # the header names the columns; do not hard-code positions
                continue
            if line.startswith("#") or not line.strip():
                continue
            yield dict(zip(fields, line.rstrip("\n").split("\t")))


def main(paths):
    total = hits = shield_hits = 0
    total_bytes = hit_bytes = 0
    by_type = collections.Counter()
    missed_paths = collections.Counter()
    by_pop = collections.defaultdict(lambda: [0, 0])  # PoP -> [requests, hits]

    for path in paths:
        for r in rows(path):
            result = r["x-edge-result-type"]
            size = int(r["sc-bytes"])
            pop = r["x-edge-location"].split("-")[0][:3]  # FRA56-P3 -> FRA (airport code)
            total += 1
            total_bytes += size
            by_type[result] += 1
            by_pop[pop][0] += 1
            if result in HIT_TYPES:
                hits += 1
                hit_bytes += size
                by_pop[pop][1] += 1
            elif result == "Miss":
                missed_paths[r["cs-uri-stem"]] += 1
                if r.get("x-edge-detailed-result-type") == "OriginShieldHit":
                    shield_hits += 1

    if not total:
        sys.exit("no log lines found")
    misses = by_type["Miss"]
    print(f"requests {total:,}  request hit ratio {hits / total:.1%}  byte hit ratio {hit_bytes / total_bytes:.1%}")
    if misses:
        print(f"edge misses answered by Origin Shield: {shield_hits / misses:.1%}")
    print("result types:", dict(by_type.most_common()))
    print("hit ratio by PoP:", {p: f"{h / n:.0%} of {n}" for p, (n, h) in sorted(by_pop.items())})
    print("most-missed paths:")
    for p, n in missed_paths.most_common(5):
        print(f"  {n:>6}  {p}")


if __name__ == "__main__":
    main(sys.argv[1:])
```

Output on a synthetic log of 2,000 requests (small scripts plus one 50 MB
download):

```text
$ python cf_hit_ratio.py sample.gz
requests 2,000  request hit ratio 89.8%  byte hit ratio 41.9%
edge misses answered by Origin Shield: 68.6%
result types: {'Hit': 1763, 'Miss': 204, 'RefreshHit': 33}
hit ratio by PoP: {'FRA': '89% of 697', 'IAD': '90% of 681', 'SIN': '90% of 622'}
most-missed paths:
      60  /downloads/taskflow-desktop.zip
      12  /assets/app-12.js
      12  /assets/app-11.js
      11  /assets/app-20.js
       9  /assets/app-7.js
```

The headline 90% hides a 42% byte hit ratio: the download is the problem,
not the scripts. For large volumes, query the same fields with Athena
instead of a script; CloudFront's newer standard logging (v2) can also
deliver JSON or Parquet to S3, CloudWatch Logs, or Firehose.

### Purging after a write without re-caching stale data

```js
// src/cache/purge-after-write.js: purge a Cloudflare cache tag after a commit, then again after replica lag
const ZONE_ID = process.env.CF_ZONE_ID;
const API_TOKEN = process.env.CLOUDFLARE_API_TOKEN; // token scoped to "Cache Purge" on this zone only

async function purgeTags(tags) {
  const res = await fetch(`https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/purge_cache`, {
    method: "POST",
    headers: { Authorization: `Bearer ${API_TOKEN}`, "Content-Type": "application/json" },
    body: JSON.stringify({ tags }),
  });
  const body = await res.json();
  if (!body.success) throw new Error(`purge failed: ${JSON.stringify(body.errors)}`);
}

// Call only after the database write has committed. The second purge removes any copy that a
// request raced in from a lagging read replica between the first purge and the replica catching up.
export async function purgeAfterWrite(tags, { replicaLagMs = 2000 } = {}) {
  await purgeTags(tags);
  setTimeout(() => {
    purgeTags(tags).catch((err) => console.error(JSON.stringify({ level: 50, msg: err.message, tags })));
  }, replicaLagMs).unref();
}
```

Call it right after the commit, for example
``await purgeAfterWrite([`template-${id}`, "templates"])``. A timer in the web
process is lost if the process restarts; where staleness matters,
enqueue the second purge as a delayed job instead (see
[message queues](../../05-application-architecture/message-queues.md)).

## Best practices

- Estimate origin load as `requests x (1 - edge hit) x (1 - shield hit)`
  and size the origin for the cold-cache case as well as the steady state.
- Track request hit ratio, byte hit ratio, and origin requests per second
  separately, per path group.
- Keep cache keys minimal and normalise inputs (language, device class,
  query parameter order) at the edge before the lookup.
- Prefer long shared TTLs with tag purges over short TTLs.
- Turn on tiered caching or a shield for global audiences, expensive
  origins, and long-tail catalogues.
- Mark personal or uncacheable requests as uncacheable up front so they
  are not queued behind request collapsing.
- Purge after the commit, from code, and handle replica lag; never rely on
  "purge everything" for deploys.
- Let the CDN terminate TLS with managed certificates, authenticate the
  CDN at the origin, and keep origin TLS valid for the name the CDN uses.
- Check how your CDN steers (DNS or anycast) before promising latency or
  fixed IP addresses to customers.

## In production

- **The origin's request rate spikes every hour on the hour.**
  *Detect:* origin requests per second jump at :00 while CDN traffic is
  flat; logs show misses across many PoPs at once. *Cause:* objects were
  cached at the same moment (after a deploy or purge) with the same TTL,
  so they expire together everywhere. *Fix:* enable a shield, use
  `stale-while-revalidate`, add jitter to TTLs set by the origin, or purge
  on change instead of short TTLs.
- **A page is fast in London and slow in Lagos.**
  *Detect:* per-PoP hit ratio in logs is high for the big PoPs and low for
  small ones. *Cause:* the long tail: smaller PoPs see each object too
  rarely within one TTL. *Fix:* tiered cache or a shield, longer TTLs with
  purging, and a persistent tier such as Cache Reserve for rarely
  requested objects.
- **Users in one country are served from a PoP on another continent.**
  *Detect:* the `x-amz-cf-pop` or `cf-ray` code for those users does not
  match their location; latency maps show the gap. *Cause:* their resolver
  is far away and sends no EDNS Client Subnet (DNS steering), or an ISP's
  routing prefers a distant PoP (anycast). *Fix:* report it to the CDN
  with traceroutes and resolver details; for DNS steering, check the
  resolver; for important markets, consider a CDN with local PoPs there.
- **A purge "did not work"; users still see the old version.**
  *Detect:* the response's `Age` is small (it was re-cached after the
  purge) and the content is old. *Cause:* a request between purge and
  replica catch-up stored stale data, or browsers still hold their own
  copy. *Fix:* purge after commit and again after the lag window, read
  from the primary for those paths, and keep browser `max-age` short for
  content that changes.
- **Collapsed requests make an uncacheable endpoint extremely slow.**
  *Detect:* p99 latency on an endpoint grows with concurrency while the
  origin is idle; Fastly logs show waiting-list delays. *Cause:* the
  endpoint returns `private` responses but is not marked as pass, so
  concurrent requests queue and go to the origin one at a time. *Fix:*
  bypass the cache for that path in the CDN configuration.
- **The edge returns 5xx while the origin looks healthy.**
  *Detect:* CDN logs show `OriginConnectError`, `OriginDnsError`, or
  Cloudflare 52x codes; origin logs show nothing. *Cause:* firewall rules
  blocking the CDN's ranges, a certificate that does not match the origin
  name, or an origin slower than the CDN's response timeout. *Fix:* see
  [debugging proxy chains](../reverse-proxy/debugging-proxy-chains.md).

## Important terminology

- **Point of presence (PoP):** A CDN site serving nearby users; also
  called an edge location or data centre.
- **Request steering:** The mechanism that picks a PoP for a user, by DNS
  answers or anycast routing.
- **Anycast:** Announcing the same IP prefix from many PoPs so that
  routing picks one.
- **Clustering:** Hashing each cache key to one owner server inside a PoP
  so the object is stored once there.
- **Cache key / variant:** The request properties that identify a stored
  response, and the versions stored under one key.
- **Request collapsing:** Holding simultaneous misses for the same key
  until one origin response arrives.
- **Cache stampede (thundering herd):** Many misses for one object
  reaching the origin together.
- **Origin shield / tiered cache:** A cache layer between PoPs and the
  origin that merges their misses.
- **Request hit ratio / byte hit ratio:** Shares of requests and of bytes
  served from cache.
- **Origin offload:** The share of traffic that never reaches the origin.
- **Hard purge / soft purge:** Deleting cached objects versus marking them
  stale for revalidation.
- **Split TCP:** Terminating the client's connection at the PoP and using
  a separate, reused connection to the origin.

## Common mistakes and misconceptions

- Treating the TTL as a guarantee; unpopular objects are evicted earlier.
- Quoting a request hit ratio as the cost saving; bytes decide egress.
- Assuming 90% hit ratio means 10% origin traffic without a shield, at
  every PoP, for every object.
- Expecting an uncacheable API call on a warm connection to be faster
  through a CDN.
- Assuming anycast or DNS steering always picks the geographically nearest
  PoP.
- Using short TTLs "to be safe" instead of long TTLs plus purges.
- Letting uncacheable responses queue behind request collapsing.
- Purging before the data change is visible to every reader.
- Purging everything as part of every deploy.

## Revision questions

1. Walk through what happens inside a PoP from the moment a TCP SYN
   arrives to the moment a cache miss is sent upstream.
2. Compare DNS steering and anycast on failover speed, load awareness,
   and accuracy for users behind distant resolvers.
3. Why does hashing cache keys to owner servers inside a PoP increase the
   number of distinct objects the PoP can hold?
4. An object gets 0.2 requests per second at one PoP and has a TTL of 30
   seconds. What hit ratio do you expect there? (rT = 6, so 6 / 7 = 86%.)
5. A site receives 6,000 requests per second with an edge hit ratio of 94%
   and a shield hit ratio of 80%. How many requests per second reach the
   origin, and how many would without the shield? (6,000 x 0.06 x 0.2 =
   72; without the shield 360.)
6. Explain the purge race with read replicas and two ways to prevent it.
7. Why can request collapsing make an uncacheable endpoint slower, and
   what is the fix?
8. A user in Mumbai calls an uncacheable API in Virginia. When does
   putting a CDN in front save time, and when does it not?

## Further learning

- [Amazon CloudFront: Request and response behavior for custom origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorCustomOrigin.html)
- [Fastly: Request collapsing](https://www.fastly.com/documentation/guides/concepts/edge-state/cache/request-collapsing/)
- [Cloudflare: Tiered Cache](https://developers.cloudflare.com/cache/how-to/tiered-cache/)
- [Cloudflare blog: Unimog, Cloudflare's edge load balancer](https://blog.cloudflare.com/unimog-cloudflares-edge-load-balancer/)
- [Azure Front Door: Traffic acceleration](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-traffic-acceleration)
- [RFC 4786: Operation of Anycast Services](https://www.rfc-editor.org/rfc/rfc4786)
- Next: [CDN providers compared](cdn-providers-compared.md). Back to the [CDN overview](../cdn.md).
