# CDN Cheat Sheet

Quick revision of the CDN lessons, for the day before an interview or a
CDN change in production.

## Key commands

| Command | What it does |
|---|---|
| `curl -sI https://app.example.com/asset.js \| grep -iE '^(age\|x-cache\|cf-cache-status\|x-amz-cf-pop\|cf-ray)'` | Shows the cache verdict, the time in cache, and the serving PoP |
| `curl -s https://app.example.com/cdn-cgi/trace` | On Cloudflare: the PoP (`colo`), HTTP version, and TLS version |
| `dig +short app.example.com @1.1.1.1` and `@8.8.8.8` | Different answers per resolver mean DNS steering; identical answers mean anycast |
| `curl -r 0-1048575 -D - -o part.bin <url>` | Requests a byte range; expect `206` and `Content-Range` |
| `curl -C - -o file <url>` | Resumes a partial download with a `Range` header |
| `aws cloudfront create-invalidation --distribution-id <id> --paths "/index.html"` | Invalidates a path on CloudFront |
| `aws cloudfront-keyvaluestore put-key --kvs-arn <arn> --if-match <etag> --key maintenance --value on` | Changes CloudFront KeyValueStore data without deploying code |
| `npx wrangler secret put JWT_PUBLIC_JWK` then `npx wrangler deploy` | Stores a Worker secret and deploys |
| `fastly compute serve` / `fastly compute publish` | Runs a Fastly Compute app locally, then deploys it |
| `python cf_hit_ratio.py logs/*.gz` | Request and byte hit ratios from CloudFront standard logs |

```bash
# Purge one cache tag on Cloudflare after the database commit
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/${CF_ZONE_ID}/purge_cache" \
  -H "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}" -H "Content-Type: application/json" \
  --data '{"tags":["template-42"]}'
```

## Key configuration

```text
# Cache-Control by content type (origin headers every CDN understands)
/assets/app.3f9a1c2b.js     public, max-age=31536000, immutable
/index.html                 no-cache
/api/public/templates       public, max-age=0, s-maxage=60, stale-while-revalidate=300
/api/me                     private, no-store
/videos/.../seg_00042.m4s   public, max-age=31536000, immutable
/videos/.../live.m3u8       public, max-age=1   (about half the segment duration)
```

```js
// CloudFront Functions (runtime 2.0): redirect from KeyValueStore; get() throws for missing keys
import cf from "cloudfront";
const kvs = cf.kvs();
async function handler(event) {
  try {
    const target = await kvs.get("redirect:" + event.request.uri);
    return { statusCode: 301, headers: { location: { value: target } } };
  } catch (e) {
    return event.request; // not a redirect
  }
}
```

```js
// Cloudflare Worker (excerpt): cache a variant URL at the edge, resize an image
const page = await fetch(variantUrl, { cf: { cacheTtl: 300 } });
const img = await fetch(originalUrl, { cf: { image: { width: 640, format: "avif" } } });
```

Signed access on CloudFront: canned policy (`Expires`, `Signature`,
`Key-Pair-Id`) for one file, custom policy (`Policy`, wildcard resource)
for a folder; add `Hash-Algorithm=SHA256` for SHA-256; cookies are
`CloudFront-Policy`, `CloudFront-Signature`, `CloudFront-Key-Pair-Id`
(and `CloudFront-Hash-Algorithm`).

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| A free or cheap CDN with DNS, WAF, and edge code in one place | Cloudflare | Flat plans, bandwidth not metered for web content |
| Delivery for origins in AWS, or a HIPAA BAA | CloudFront | Free origin transfer from AWS, flat-rate plans, AWS BAA |
| Instant, precise purges and programmable caching | Fastly | Surrogate keys in about 150 ms, VCL or Compute |
| Largest reach and enterprise media delivery | Akamai | 4,000+ PoPs, contracts and services |
| Origins in Azure or Google Cloud | Azure Front Door, Google Cloud CDN | Same-cloud integration and billing |
| Lowest per-GB delivery for video and downloads | Bunny (Volume network) | Low per-GB, no request fees |
| Request-only logic on every request | CloudFront Functions or Workers | Sub-millisecond or millisecond starts, cheap |
| Body access, libraries, several network calls | Lambda@Edge, Workers, Fastly Compute | Fuller runtimes |
| Logic that queries a regional database | Origin or Smart Placement | Distance to data dominates |
| Folder of protected files (HLS) | Signed cookies | One grant covers every segment |
| One protected download | Signed URL or HMAC token | Simple, expires |

## Numbers and defaults to remember

- Origin load: `requests x (1 - edge hit) x (1 - shield hit)`; TTL cache
  hit ratio `rT / (1 + rT)` for rate `r` and TTL `T`.
- Latency: TCP + TLS 1.3 + request = 3 round trips on a new connection;
  a nearby PoP turns 570 ms into 30 ms for a hit and about 210 ms for a
  miss over a warm origin connection (Mumbai to Virginia example).
- CloudFront: 750+ PoPs, 15 regional edge caches; 50 GB maximum cacheable
  response; origin response timeout 1 to 120 s; 150 invalidation paths
  or tags per second; invalidations complete in under two minutes; always-free
  1 TB and 10 million requests a month.
- CloudFront Functions: 10 KB code, 2 MB memory, sub-millisecond; one
  `cf.fetch` with a 1 s limit; KeyValueStore up to 5 MB.
- Lambda@Edge: `us-east-1`, numbered versions, up to 30 s, 128 MB in
  viewer events, 40 KB (viewer) or 1 MB (origin) generated responses and
  visible bodies.
- Cloudflare: 340+ cities; caches by extension, not HTML or JSON, by
  default; 512 MB maximum cacheable file on Free, Pro, Business (5 GB on
  Enterprise); Origin Range Requests use 1 MiB chunks; partial (CNAME)
  setup on Business and Enterprise.
- Workers: Free 100,000 requests a day and 10 ms CPU; paid 30 s CPU by
  default (up to 5 min), 128 MB, 10,000 subrequests; no egress fees; KV
  changes can take 60 s or more to propagate.
- Fastly: purges about 150 ms; Compute 50 ms CPU, 2 min wall clock,
  128 MB heap, 100 MB package; 20 MB object limit without Segmented
  Caching on newer accounts.
- Azure: Front Door classic retires March 31, 2027; Azure CDN Standard
  from Microsoft (classic) September 30, 2027.
- Images: AVIF in Chrome 85+, Firefox 93+, Safari 16.4+, Edge 121+;
  JPEG XL in Chrome 155+ and Firefox 158+; Cloudflare Free includes 5,000
  unique transformations a month.

## Top mistakes

- **Purging everything on each deploy.** Version asset URLs; purge only
  entry points or tags.
- **Short TTLs instead of long TTLs plus purges.** The long tail then
  misses at every PoP.
- **Tracking parameters, cookies, or tokens in the cache key.** The hit
  ratio collapses.
- **Purging before replicas catch up.** Stale data is re-cached for a full
  TTL.
- **Moving database-bound logic to the edge.** Every call becomes a long
  round trip.
- **Free-form image widths.** Unbounded variants and transformation bills.
- **Caching live playlists like segments.** Streams fall behind or stall.
- **Assuming every plan caches multi-gigabyte files.** Check limits and
  enable chunked caching.
- **Referrer checks as access control.** Use signed URLs, cookies, or
  tokens.
- **Choosing a CDN whose pricing model fights your traffic.** Per-GB list
  prices for video, per-request fees for tiny API responses.

## Where to go deeper

- [How a CDN works](how-a-cdn-works.md)
- [CDN providers compared](cdn-providers-compared.md)
- [Edge compute](edge-compute.md)
- [Delivering images, video, and large files](delivering-images-video-and-large-files.md)
- [CDN interview questions and answers](interview-questions-and-answers.md)

Back to the [CDN overview](../cdn.md).
