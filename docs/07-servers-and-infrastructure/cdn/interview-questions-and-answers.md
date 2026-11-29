# CDN Interview Questions and Answers

These questions review how a CDN works, the provider landscape, edge
compute, and delivering images, video, and large files. Try answering
each one before reading the answer; the scenario questions at the end
follow the order an on-call engineer would check things.

## How a CDN works

### 1. What does a CDN do, in one minute?

It puts reverse proxy caches in hundreds of points of presence (PoPs)
near users. DNS steering or anycast sends each user to a nearby PoP,
which terminates TLS, applies WAF rules and edge code, and answers from
cache when it can. Misses go through a mid tier (a shield or regional
cache) to the origin. The results are lower latency, far less origin
load, absorption of spikes and attacks, and usually cheaper bytes.

### 2. Walk through a cache miss on a CDN with an origin shield.

The PoP computes the cache key and misses. It forwards to the shield (or
regional cache), which checks its own, larger cache. On a shield hit the
object flows back and is stored at the PoP. On a shield miss, the shield
sends one request to the origin, collapsing concurrent misses for the
same key, stores the response, and returns it; the PoP stores it too.

### 3. How do DNS steering and anycast differ, and who uses which?

With DNS steering the CDN's name server returns addresses of a PoP chosen
for the querying resolver (CloudFront, Akamai, Azure Front Door Standard
and Premium). With anycast every PoP announces the same prefix and BGP
routing delivers packets to one of them (Cloudflare, Google Cloud CDN,
Front Door classic). DNS steering is more load-aware; anycast fails over
without waiting for DNS caches and spreads attacks across all PoPs.

### 4. Why can a DNS-steered CDN send a user to a distant PoP?

The CDN's name server sees the recursive resolver, not the user. If the
user's resolver is on another continent and does not send EDNS Client
Subnet, the CDN picks a PoP near the resolver. Azure's documentation
says the same for Front Door: without the user's location, routing is
"based on the location of the DNS resolver".

### 5. What is inside a PoP, and why hash cache keys to owner servers?

Routers announcing the prefixes, a layer 4 balancer that spreads
connections, and many identical servers that terminate TLS and run the
cache. Hashing each key to one owner server (Fastly calls it clustering)
stores each object once per PoP, so 40 servers with 2 TB each hold up to
80 TB of distinct objects instead of 2 TB, and each object costs one
upstream fetch per PoP rather than one per server.

### 6. What is a cache key, and what are the defaults?

The set of request properties that decides whether two requests share a
stored response. CloudFront's default is the distribution domain and the
URL path (query strings, headers, and cookies only if the cache policy
adds them); Cloudflare's is scheme, host, path, and the full query
string; Fastly's is host and URL. Every extra input multiplies variants
and lowers the hit ratio; every missing input that changes the response
serves the wrong content.

### 7. What is request collapsing, and when does CloudFront not do it?

Holding simultaneous misses for the same key until one origin response
arrives, then serving it to all of them. CloudFront collapses only
requests with the same cache key, not with the `CachingDisabled` policy,
and not for objects with a minimum TTL of 0 and `Cache-Control: private`,
`no-store`, `no-cache`, `max-age=0`, or `s-maxage=0`.

### 8. How can request collapsing make an uncacheable endpoint slow?

On Fastly, queued requests cannot reuse an uncacheable response, so they
go to the origin one after another rather than in parallel. An endpoint
that returns `private` responses but is not marked as pass sees latency
grow with concurrency. Mark such paths to bypass the cache up front.

### 9. With an edge hit ratio of 94% and a shield hit ratio of 75%, how much traffic reaches the origin out of 5,000 requests per second?

`5,000 x 0.06 x 0.25 = 75` requests per second, 1.5% of the traffic.
Without the shield, 300 per second. The formula is
`requests x (1 - edge hit) x (1 - shield hit)`.

### 10. What is the difference between request hit ratio and byte hit ratio?

Request hit ratio counts requests served from cache; byte hit ratio
counts bytes. A site can hit 90% of requests and only 42% of bytes when
the misses are large downloads. Byte hit ratio decides origin egress and
bandwidth; request hit ratio decides origin request load.

### 11. Why does the long tail miss even with a CDN?

For one object at one cache with random requests at rate `r` and TTL
`T`, the hit ratio is `rT / (1 + rT)`. A page requested once every 10
minutes at a PoP with a 60-second TTL has `rT = 0.1`, about 9%. A shield
receives the misses of all PoPs together, so its `rT` is hundreds of times
higher and the same object hits there.

### 12. Why prefer long TTLs with purging over short TTLs?

Raising the TTL raises `rT` and therefore the hit ratio at every PoP: a
page at one request per minute per PoP goes from 50% hits with a
60-second TTL to 98% with an hour. Purging by tag on change keeps it
correct. Short TTLs trade a permanent cost (misses everywhere) for
avoiding a purge call.

### 13. What is the difference between a hard purge and a soft purge, and how fast are purges?

A hard purge deletes the cached object; a soft purge (Fastly) or
invalidation marks it stale so the next request revalidates and can
reuse it after a `304`. Fastly reports about 150 ms for surrogate-key
purges, Cloudflare's Instant Purge reported a median of about 150 ms for
tag, hostname, and prefix purges (about 235 ms for single files), and
CloudFront documents invalidations as completing in under two minutes.

### 14. What is the purge race with read replicas?

The app writes to the primary and purges at once; the next request
misses, the origin reads a replica that has not caught up, and the CDN
caches the old version for a full TTL. Fix it by reading from the primary
for those paths, purging again after the replica lag window (better as a
delayed job), or versioning the content.

### 15. Does a CDN speed up uncacheable API calls?

Partly. TCP and TLS handshakes happen with a nearby PoP (split TCP), and
the PoP reuses warm connections to the origin, so a cold request from
Mumbai to Virginia drops from about 570 ms to 210 ms in the worked
example. On a connection the app already holds open, an uncached request
costs the same round trip with or without the CDN, unless the CDN's
backbone routing is faster than the public internet.

### 16. What should you know about TLS at the edge?

The CDN holds a certificate and key for your domain (managed
certificates, or Cloudflare Keyless SSL to keep the key on your own
server). The origin connection is a second TLS session and needs a valid
certificate for the name the CDN uses. Hybrid post-quantum key agreement
(`X25519MLKEM768`) is on by default at large CDNs for TLS 1.3 viewers;
origins lag behind.

## CDN providers compared

### 17. What pricing models do CDNs use?

Flat plans where bandwidth is not metered (Cloudflare Free, Pro,
Business), flat bundles with allowances (CloudFront flat-rate plans),
per-GB with no request fees (Bunny, Gcore, KeyCDN), per-GB plus
per-request list prices (CloudFront pay-as-you-go, Google Cloud CDN,
Azure Front Door plus a base fee, Fastly), and negotiated contracts
(Akamai and enterprise tiers everywhere).

### 18. What is the difference between Cloudflare full and partial setup?

Full setup delegates the domain's name servers to Cloudflare (any plan).
Partial (CNAME) setup keeps your DNS provider authoritative and points
chosen hostnames at Cloudflare; it is available only on Business and
Enterprise.

### 19. What condition applies to video on Cloudflare's self-serve plans?

The CDN service terms let Cloudflare restrict accounts that serve video
or a disproportionate share of large files through the CDN unless they
use Stream, Images, or the Developer Platform (for example R2), or are
Enterprise customers. Bandwidth is not metered, but the content type
matters.

### 20. Why is CloudFront often the cheapest choice for origins in AWS?

Transfer from AWS origins such as S3 to CloudFront is not charged, while
a third-party CDN in front of S3 pays internet egress on every cache
fill. CloudFront also offers an always-free allowance (1 TB, 10 million
requests a month), flat-rate plans with no overage charges, and the AWS
BAA for HIPAA workloads.

### 21. What is Fastly known for, and what does it cost you?

Programmable caching (VCL, or Fastly Compute in WebAssembly), purges by
surrogate key in about 150 ms, soft purges, request collapsing, and
shielding. The cost is a steeper configuration model and higher list
prices than budget CDNs; it fits sites whose content changes constantly.

### 22. Who is Akamai for?

Large enterprises, media companies, banks, and software publishers that
need the largest network (more than 4,000 PoPs, many inside ISPs),
dedicated media and download products, security, and professional
services. It is sold through contracts with committed volumes; there is
no self-serve CDN plan.

### 23. What are Azure Front Door Standard and Premium, and what is retiring?

Front Door is Azure's CDN and global layer 7 balancer. Standard covers
delivery, rules, and custom WAF rules; Premium adds managed WAF rule
sets, bot protection, Private Link to origins, and mutual TLS. Front Door
(classic) retires on March 31, 2027 and Azure CDN Standard from Microsoft
(classic) on September 30, 2027.

### 24. How do Google Cloud CDN and Media CDN differ?

Cloud CDN is a setting on backends of the global external Application
Load Balancer, serving from Google Front Ends behind one anycast IP.
Media CDN is a separate product for streaming video and large downloads,
configured with `EdgeCacheService` resources and enabled through sales.

### 25. What is the difference between Bunny's Standard and Volume networks?

Standard has 119 PoPs and per-GB prices by region; Volume has 10 large
PoPs and a single global per-GB rate that drops with volume, aimed at
high-bandwidth delivery such as video and downloads. Requests are not
billed on either.

### 26. When is multi-CDN worth it?

When an hour of CDN outage costs more than maintaining a second
configuration. Benefits: surviving one provider's outage, better
performance per country, price leverage. Costs: cache rules,
certificates, token keys, WAF rules, and logs exist twice, edge code is
duplicated or avoided, and each CDN warms its own cache unless a shared
shield sits behind both.

### 27. Which CDNs document a HIPAA BAA?

CloudFront is on AWS's HIPAA eligible services list (excluding embedded
PoPs). Cloudflare signs BAAs with Enterprise customers. Fastly offers a
BAA for accounts with its HIPAA-compliant caching and delivery feature.
Google's BAA covers Cloud CDN, with the advice not to cache PHI.

### 28. What do you need to deliver content inside mainland China?

Servers in mainland China, and an ICP filing or licence for each domain.
Options include the Cloudflare China Network (an Enterprise add-on run
with JD Cloud), Akamai's China delivery, and domestic CDNs. CloudFront's
China PoPs are being decommissioned in 2027.

### 29. What did the Edgio shutdown teach CDN customers?

Edgio's platform ended service on January 15, 2025, giving customers
(including Azure CDN from Edgio users) only weeks to migrate. Keep CDN
configuration in code, caching intent in origin headers, and a tested
path to another provider.

## Edge compute

### 30. What are the two models of edge compute?

Hooks around the cache (CloudFront's viewer and origin events, Akamai
EdgeWorkers' five events), where viewer hooks run on every request and
origin hooks only on misses; and code in front of everything (Cloudflare
Workers, Fastly Compute), where your program receives every request and
its `fetch()` calls go through the cache.

### 31. When do you use CloudFront Functions and when Lambda@Edge?

CloudFront Functions for request-only logic on every request: redirects,
rewrites, headers, cache key normalisation, token checks; sub-millisecond,
2 MB of memory, 10 KB of code, KeyValueStore lookups, and since late 2026
one `cf.fetch()` to an origin on the distribution. Lambda@Edge when you
need the body, libraries, several network calls, or origin-side events;
up to 30 seconds, larger memory, at higher cost and with cold starts.

### 32. Compare V8 isolates, WebAssembly sandboxes, and microVMs.

Isolates (Workers, EdgeWorkers) are separate JavaScript heaps in one
process: they start in milliseconds and use little memory but expose Web
APIs, not full Node.js. Wasm sandboxes (Fastly Compute, Akamai Functions)
run compiled modules with a fresh sandbox per request. MicroVMs
(Lambda@Edge on Firecracker) run full runtimes and libraries, with cold
starts of hundreds of milliseconds.

### 33. What are the main Cloudflare Workers limits and how is it billed?

Free: 100,000 requests a day and 10 ms CPU per request. Paid: 30 seconds
CPU by default, up to 5 minutes, 128 MB of memory, and 10,000
subrequests. HTTP requests have no wall-clock limit. Billing is requests
plus CPU time, with no egress charges; time spent waiting on `fetch()` or
the cache is not billed as CPU.

### 34. What are Fastly Compute's limits?

Code compiled to WebAssembly and run in Wasmtime, a new sandbox per
request by default, 50 ms of CPU per execution, a 2-minute wall clock,
128 MB of heap, a 100 MB package, and 32 backend requests per execution.

### 35. What events does Akamai EdgeWorkers offer, and what is Akamai Functions?

`onClientRequest`, `onOriginRequest`, `onOriginResponse`,
`onClientResponse`, and `responseProvider`, in JavaScript on V8 with tight
per-tier CPU and memory limits. Akamai Functions runs WebAssembly (Spin)
in Akamai Cloud regions for heavier application logic, with access to
databases.

### 36. Why can an edge function be slower than the origin?

Every sequential call to a distant database costs a full long round trip.
From Sydney to Virginia, three queries add about 600 ms, while forwarding
once to code next to the database costs about 200 ms plus a few
milliseconds of local queries. Edge code wins only when the data it needs
is already at the edge.

### 37. What do Smart Placement and placement hints do?

Smart Placement measures a Worker's request duration in different
locations and forwards requests to a location near the back end when
that is significantly faster. Placement hints pin the Worker near a
known resource, for example `region = "aws:us-east-1"` for a
single-homed database.

### 38. Where can state live at the edge, and how consistent is it?

Workers KV is eventually consistent (writes can take 60 seconds or more
to appear elsewhere) and suits configuration and flags. Durable Objects
are strongly consistent single instances for counters and coordination.
CloudFront KeyValueStore holds up to 5 MB for CloudFront Functions.
Fastly has KV and Config Stores, Akamai has EdgeKV.

### 39. What must an edge JWT check verify?

The signature with a pinned algorithm (never the token's `alg` choice),
`exp`, `nbf` with a small skew, `iss`, and `aud`. Then forward the user ID
in a header the edge overwrites, never appends, and lock the origin to
CDN traffic so clients cannot send that header themselves.

### 40. How do you run an A/B test at the edge without losing caching?

Assign a variant with a sticky cookie, then fetch a distinct URL per
variant (or put the variant in the cache key), so each variant is cached
once and shared by everyone in the bucket. Never vary the response at one
cache key by cookie.

### 41. Why does Vercel now recommend Node.js over its edge runtime?

Its documentation recommends migrating from edge to Node.js for
performance and reliability, Next.js 16.3 drops `runtime = 'edge'`, and
Routing Middleware runs on Node.js by default. For application code,
running next to the database beats running in every PoP.

### 42. Name four Lambda@Edge restrictions.

Functions are created in `us-east-1` and associated as numbered versions
(not `$LATEST` or aliases); no environment variables, VPC access, layers,
or arm64; generated responses are limited to 40 KB in viewer events and
1 MB in origin events; request bodies are visible only with "Include body"
and truncated at 40 KB or 1 MB.

## Images, video, and large files

### 43. How should an image CDN choose the output format?

From the request's `Accept` header: AVIF if listed, else WebP, else JPEG,
and JPEG XL only where negotiated. It must key the cache on the chosen
format internally or send `Vary: Accept`, or downstream caches will serve
the wrong format.

### 44. Why allowlist image widths?

Each width and format is a separate variant, transformation, and cache
entry. Six widths and three formats give 18 variants per original;
free-form widths give unbounded variants, transformation charges, and
misses, and invite abuse.

### 45. How does Cloudflare bill image transformations?

Per unique transformation per calendar month: a source image plus its
parameters counts once however often it is requested, and `format` and
`quality` do not create new unique transformations. The Free plan
includes 5,000 a month and then serves only cached transformations.

### 46. How would you resize images on AWS today?

Deploy the Dynamic Image Transformation for Amazon CloudFront solution
(CloudFront Functions to normalise requests, `sharp` on Lambda or ECS
Fargate, optional signatures), or Lambda behind CloudFront yourself. S3
Object Lambda closed to new customers on November 7, 2025.

### 47. How do you cache HLS for video on demand versus live?

Segments are immutable in both cases and can be cached for a long time.
VOD playlists are final and can be cached long too. Live media playlists
change every target duration, so cache them for about half a segment
duration or less; master playlists can be cached moderately.

### 48. What does low-latency HLS require from a CDN?

Forwarding and keying the `_HLS_msn` and `_HLS_part` parameters of
blocking playlist reloads, holding those requests open until the part
exists, caching partial segments, and collapsing the burst of identical
requests. Players may also send CMCD data, which belongs in logs, not in
the cache key.

### 49. A live event has 10,000 viewers with 4-second segments. What load hits the edge and the origin?

About 2,500 segment requests per second plus a similar number of playlist
reloads at the edge, and 10,000 x average bitrate in bandwidth. With a
shield and collapsing, the origin sees one request per rendition per
segment and playlist update: for 4 renditions, about 2 per second.

### 50. Explain range requests and safe resumption.

The client sends `Range: bytes=start-end`; the server answers `206 Partial
Content` with `Content-Range`, or `416` if the range is invalid. To resume,
the client adds `If-Range` with the strong `ETag`; if the file changed, it
gets the whole new file with `200` instead of a corrupted mix.

### 51. What are the cacheable size limits for large files?

CloudFront caches responses up to 50 GB and larger files as ranged parts.
Cloudflare caches up to 512 MB on Free, Pro, and Business and 5 GB on
Enterprise by default. Fastly caches up to 20 MB on accounts created
after June 2020 unless Segmented Caching is enabled.

### 52. What is chunked or segmented caching?

Storing a large object as fixed-size pieces (Cloudflare's Origin Range
Requests use 1 MiB alignment) and fetching only the missing pieces with
range requests. Any client range can then be served from cache, and the
origin never has to send a whole file to satisfy a small range.

### 53. When do you use CloudFront signed cookies instead of signed URLs?

Signed cookies for many files under one path, such as all playlists and
segments of an HLS video, or when you cannot change URLs. Signed URLs for
single files such as an installer, or clients that do not support
cookies. A signed URL takes precedence if both are present.

### 54. What is the difference between canned and custom policies?

A canned policy covers one URL with an expiry, carried as `Expires`,
`Signature`, and `Key-Pair-Id`. A custom policy can use a wildcard
resource, a start time, and an IP range, and is carried in `Policy`. Both
can be signed with RSA or ECDSA keys, with SHA-256 when
`Hash-Algorithm=SHA256` is added.

### 55. Why must signed cookies use the parent domain, and what else must be configured?

A response from `api.example.com` cannot set cookies for
`cdn.example.com`, so they use `Domain=example.com` and the video's path.
The player must send credentials (`withCredentials` in hls.js) and the CDN
must return `Access-Control-Allow-Origin` for the app and
`Access-Control-Allow-Credentials: true`. Cookies stay out of the cache
key.

### 56. What does hotlink protection stop, and what does it not?

Checking `Referer` stops other sites from casually embedding your images
and saves bandwidth. It does not stop direct downloads, apps, or anyone
who strips or forges the header, so it is not access control; use signed
URLs, cookies, or HMAC tokens for that, and DRM when contracts require it.

## Scenario-based questions

### 57. After launch, the CDN hit ratio is stuck at 30% for public pages. What do you check?

**What to check first:** the number of distinct cache keys per path in
CDN logs or analytics.

**How to confirm:** the same path appears with many query strings
(`utm_*`, `gclid`), cookies, or header values in the key, or the origin
sends `Vary: User-Agent`; per-PoP hit ratios are low on small PoPs.

**Likely causes and fixes:** unnecessary key inputs, short TTLs, and the
long tail. Remove tracking parameters and cookies from the key, normalise
headers at the edge, lengthen `s-maxage` with tag purges, and enable a
shield. See [how a CDN works](how-a-cdn-works.md).

### 58. The API's origin falls over a minute after every deploy. Why?

**What to check first:** origin requests per second around deploy times,
and the deploy script's purge step.

**How to confirm:** a "purge everything" or `/*` invalidation right before
the spike, and misses across every PoP at once.

**Likely causes and fixes:** every PoP went cold together. Version asset
URLs so deploys need no purge, purge only entry points or tags, enable a
shield, and use `stale-while-revalidate`. See
[how a CDN works](how-a-cdn-works.md).

### 59. Users in one country are served from a PoP on another continent. What do you check?

**What to check first:** the PoP code in their responses (`x-amz-cf-pop`,
`cf-ray`) and which resolver they use.

**How to confirm:** traceroutes and `dig` from their network; a DNS-steered
CDN answering for a distant resolver without ECS, or BGP routes from
their ISP preferring a distant anycast PoP.

**Likely causes and fixes:** resolver location (DNS steering) or ISP
routing (anycast). Report it to the CDN with evidence, test another CDN's
latency there with real-user data, and steer that country separately if
needed. See [how a CDN works](how-a-cdn-works.md).

### 60. An editor fixed a price, the purge succeeded, but users still see the old price. What happened?

**What to check first:** the `Age` header and the content of the cached
response after the purge.

**How to confirm:** a small `Age` (re-cached after the purge) with old
content, and database replica lag at that moment; or old content with no
CDN involvement because the browser cached it.

**Likely causes and fixes:** the purge race with a lagging replica, or a
long browser `max-age`. Read from the primary for purge-sensitive paths,
purge again after the lag window, and keep browser `max-age` short for
changing content. See [how a CDN works](how-a-cdn-works.md).

### 61. One user reports seeing another user's dashboard. What do you do?

**What to check first:** whether the response for the personal endpoint
carries `Age` or a `HIT` status.

**How to confirm:** CDN logs show hits on a personalised path; the cache
behaviour has a minimum TTL above zero or the origin omitted `private,
no-store`; or a URL like `/account/profile.css` was cached (web cache
deception).

**Likely causes and fixes:** treat it as a security incident: purge,
switch the path to a no-cache policy, send `private, no-store`, return
404 for unexpected paths, and test with two users. See
[CDN setup and edge caching](../../08-devops-and-deployment/domains-dns-and-email/cdn-setup-and-edge-caching.md).

### 62. Moving authorisation logic into an edge function made the API slower. Why?

**What to check first:** traces of the edge function's upstream calls.

**How to confirm:** several sequential calls from the PoP to a database
or auth service in one region, each costing a long round trip.

**Likely causes and fixes:** distance to data. Verify tokens locally
with a public key instead of calling a service, replicate what the edge
reads, move data-bound logic back to the origin, or use Smart Placement
or a region hint. See [edge compute](edge-compute.md).

### 63. Right after publishing a CloudFront Function, every request returns 503. What happened?

**What to check first:** the function's logs and the compute utilisation
metric.

**How to confirm:** an exception in the logs, unsupported syntax (such as
`for...of` or optional chaining in a runtime that does not support them),
a missing KeyValueStore key read without `try`, or utilisation near 100.

**Likely causes and fixes:** an unhandled error or too much work for the
runtime. Roll back to the previous function version, test with the
`TestFunction` API and real event samples, wrap store reads, and move
heavy logic to Lambda@Edge. See [edge compute](edge-compute.md).

### 64. A live stream runs a minute behind real time or freezes every few seconds. What do you check?

**What to check first:** the `Age` and TTL of media playlist responses at
the edge.

**How to confirm:** playlists with an `Age` far above the segment
duration, or a low-latency stream whose `_HLS_msn` parameters are stripped
from the key.

**Likely causes and fixes:** playlists cached like segments, or LL-HLS
parameters removed. Add a separate rule for `.m3u8` and `.mpd` with a TTL
of about half a segment duration, keep the LL-HLS parameters in the key,
and confirm the shield collapses requests. See
[delivering images, video, and large files](delivering-images-video-and-large-files.md).

### 65. The image transformation bill doubled in a month with flat traffic. What do you do?

**What to check first:** the number of unique transformations and the
widths and quality values requested.

**How to confirm:** many unusual widths (`w=1001`, `w=1002`) from a few
networks, or a frontend change that generates new sizes.

**Likely causes and fixes:** free-form parameters abused by bots or a
frontend regression. Allowlist widths and formats at the edge, return 400
for others, and rate-limit transformation paths. See
[delivering images, video, and large files](delivering-images-video-and-large-files.md).

### 66. Every download of the 2 GB installer reaches the origin. Why?

**What to check first:** the cache status of `/downloads/` responses and
the plan's maximum cacheable size.

**How to confirm:** `Miss` or `BYPASS` on every request; the object is
above the plan's limit (512 MB on Cloudflare's self-serve plans, 20 MB on
newer Fastly accounts without Segmented Caching); range requests trigger
full-file fetches.

**Likely causes and fixes:** a size limit or no range caching. Enable
Origin Range Requests or Segmented Caching, use a CDN or plan that caches
large objects, or redirect to signed object storage URLs. See
[delivering images, video, and large files](delivering-images-video-and-large-files.md).

### 67. A course video with signed cookies plays in one browser but fails with 403 in another. What do you check?

**What to check first:** whether the failing segment requests carry the
`CloudFront-*` cookies.

**How to confirm:** browser developer tools show the cookies missing on
cross-origin requests, or a CORS error about credentials.

**Likely causes and fixes:** the player does not send credentials, the
cookie's domain or path does not match `cdn.example.com/videos/<id>/`, or
the CDN lacks `Access-Control-Allow-Credentials`. Enable `withCredentials`,
set `Domain=example.com` and the right path, and add the CORS headers for
the app's origin. See
[delivering images, video, and large files](delivering-images-video-and-large-files.md).

### 68. The whole site is down, the origin is healthy, and the CDN's status page shows an incident. What do you do?

**What to check first:** whether errors come from the CDN's own error
pages in many regions.

**How to confirm:** direct requests to the origin (from an allowed
network) succeed, while every PoP fails.

**Likely causes and fixes:** a CDN outage, as in Fastly's June 2021
incident. Fail over to a second CDN or a direct-origin hostname with
health-checked, short-TTL DNS, if you prepared one; afterwards, decide
whether the outage cost justifies multi-CDN. See
[CDN providers compared](cdn-providers-compared.md).

### 69. After moving video delivery to the CDN, the bill tripled or the provider warned about the account. Why?

**What to check first:** bytes by path in CDN analytics and the provider's
terms for media.

**How to confirm:** `/videos/` dominates bytes; the account is on a
hyperscaler's per-GB list price, or on a Cloudflare self-serve plan
without Stream or R2.

**Likely causes and fixes:** a pricing model that does not fit video.
Move media to a media product (Stream, Bunny Volume or Stream, Media CDN),
negotiate committed pricing, or move to a per-GB budget CDN for the video
paths only. See [CDN providers compared](cdn-providers-compared.md).

## Further learning

- [CDN overview](../cdn.md)
- [How a CDN works](how-a-cdn-works.md) ·
  [CDN providers compared](cdn-providers-compared.md) ·
  [Edge compute](edge-compute.md) ·
  [Delivering images, video, and large files](delivering-images-video-and-large-files.md)
- [CDN setup and edge caching](../../08-devops-and-deployment/domains-dns-and-email/cdn-setup-and-edge-caching.md)
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Cloudflare cache documentation](https://developers.cloudflare.com/cache/)
