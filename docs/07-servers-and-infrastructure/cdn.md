# Content Delivery Networks (CDNs)

A content delivery network is a fleet of reverse proxy caches spread across
hundreds of locations (points of presence, or PoPs) near the world's users.
Your domain points at the CDN instead of at your server; each user is sent
to a nearby PoP, which terminates TLS, runs security rules and small
programs, and answers from its cache when it can. Only the requests it
cannot answer travel on, usually through a second cache tier, to your
origin: an object storage bucket, a load balancer, or a single server. For
TaskFlow, that means the React build at `app.example.com`, uploads and
media at `cdn.example.com`, and even the API at `api.example.com` all sit
behind one.

## What CDNs provide

- **Lower latency.** A cache hit travels tens of kilometres instead of
  thousands, and even a miss starts its TCP and TLS handshakes with a
  nearby PoP that keeps warm connections to your origin.
- **Origin offload.** With a 95% hit ratio the origin serves one request in
  twenty; an origin shield cuts that further, so a small server or a
  per-request-billed bucket survives large audiences.
- **Absorbing spikes and attacks.** Launch traffic, viral posts, and DDoS
  floods are spread over the whole network instead of one data centre.
- **A programmable edge.** Redirects, header rules, A/B bucketing, token
  checks, image resizing, and whole applications run in the PoP.
- **Cheaper bytes.** CDN egress is usually priced lower than cloud egress
  from a region, and some providers bundle or do not meter it at all.
- **Media at scale.** Video segments, large downloads, and resized images
  are ordinary cacheable HTTP objects to a CDN.

## How a typical CDN works

1. TaskFlow's DNS names are CNAME or alias records that point at the CDN.
2. The CDN steers each user to a nearby PoP, either with DNS (the CDN's
   name server answers with addresses of a PoP close to the user's
   resolver, as CloudFront does) or with anycast (every PoP announces the
   same addresses and internet routing picks the closest, as Cloudflare
   does).
3. The PoP terminates TLS with TaskFlow's certificate, applies the WAF and
   rate limits, and may run edge code on the request.
4. It builds a cache key from the host, path, and the chosen query
   parameters and headers, and looks it up. A hit is answered at once.
5. A miss goes to a mid-tier cache (an origin shield or regional tier),
   which collapses simultaneous misses for the same object into one fetch.
6. Only the shield's misses reach the origin. The response is stored in
   the shield and the PoP according to `Cache-Control` and the CDN's rules,
   until it expires, is evicted to make room, or is purged.

![Diagram: users in Europe, the US, and Asia resolve app.example.com, api.example.com, and cdn.example.com to the CDN and are sent to nearby edge PoPs in Frankfurt, Virginia, and Singapore; each PoP terminates TLS, applies the WAF and edge code, and answers cache hits itself; misses go to one origin shield, a regional cache tier that fetches each object once; only the shield's misses reach the origins, object storage for the web build and uploads and the API load balancer; responses are stored in the shield and the PoP on the way back.](cdn-overview.svg)

## Practical example

Two questions you can answer from any terminal: which PoP served me, and
was it a hit?

```bash
# which-pop.sh: find the serving PoP and the cache verdict
# Cloudflare: every proxied hostname answers /cdn-cgi/trace with its colo (PoP) code
curl -s https://app.example.com/cdn-cgi/trace | grep -E '^(colo|http|tls)='

# CloudFront: the PoP code and the verdict are response headers
curl -sI https://app.example.com/assets/index-B7x9q2Lc.js \
  | grep -iE '^(x-amz-cf-pop|x-cache|age|cache-control):'
```

```text
# example output (Cloudflare)
colo=FRA
http=http/3
tls=TLSv1.3

# example output (CloudFront)
cache-control: public, max-age=31536000, immutable
age: 4127
x-cache: Hit from cloudfront
x-amz-cf-pop: FRA56-P3
```

Run the same commands from a server on another continent and the PoP code
changes while the hostname stays the same: that is request steering at
work. `age: 4127` says this copy has sat in the edge cache for about 69
minutes, so the origin did no work for this request.

## CDN topic map

**How it works**

- [How a CDN works](cdn/how-a-cdn-works.md): PoPs, anycast and DNS
  steering, tiered caching, cache keys, request collapsing, hit ratio
  math, purging, TLS at the edge, and dynamic traffic.

**Choosing and using one**

- [CDN providers compared](cdn/cdn-providers-compared.md): Cloudflare,
  CloudFront, Akamai, Fastly, Azure Front Door, Google Cloud CDN and Media
  CDN, Bunny, Gcore, KeyCDN; pricing models and which to pick.
- [Edge compute](cdn/edge-compute.md): Workers, CloudFront Functions,
  Lambda@Edge, Fastly Compute, EdgeWorkers, and platform edge functions,
  with runnable examples.
- [Delivering images, video, and large files](cdn/delivering-images-video-and-large-files.md):
  image formats and resizing services, HLS and DASH at the edge, range
  requests, signed URLs and cookies, and hotlink protection.

**Elsewhere on this site**

- [CDN setup and edge caching](../08-devops-and-deployment/domains-dns-and-email/cdn-setup-and-edge-caching.md):
  the operator's checklist for cache rules per path, CloudFront Terraform,
  and purging from code.
- [HTTP and CDN caching](../05-application-architecture/caching/http-and-cdn-caching.md):
  `Cache-Control`, revalidation, and private versus shared caches.
- [Edge protection: WAF, DDoS, and bots](../08-devops-and-deployment/devsecops-and-cloud-security/edge-protection-waf-ddos-and-bots.md)
  and [video storage and streaming](../08-devops-and-deployment/hosting-and-platforms/video-storage-and-streaming.md).

**Review:** [interview questions and answers](cdn/interview-questions-and-answers.md) · [cheat sheet](cdn/cheat-sheet.md)

## Developer perspective and common misconceptions

A CDN is part of your application, not a switch you flip. Every response
needs a deliberate `Cache-Control` header, every cache rule is production
code that applies to all users at once, and the origin must be locked so
that the CDN is the only way in. Measure the hit ratio, the origin request
rate, and the error rate at the edge as first-class service metrics.

- "A CDN only helps static sites." Uncacheable API calls still gain TLS
  termination near the user, warm origin connections, and DDoS absorption.
- "Once it is behind a CDN, the origin is safe." Not if the origin's
  address is reachable directly; attackers skip the CDN.
- "Purging clears every copy." Purges reach CDN caches, never browsers.
- "Nearest PoP means nearest on a map." Anycast follows routing policy and
  DNS steering follows the resolver's location; both can pick a farther
  PoP.
- "A hit ratio of 90% means the origin sees 10% of traffic." Only if every
  miss goes there; a shield, request collapsing, and byte-weighted hit
  ratios change the answer (worked in [how a CDN works](cdn/how-a-cdn-works.md)).
- "Edge functions make everything faster." Code that needs a database in
  one region runs faster next to the database.

## Further learning

- [Cloudflare Learning Center: What is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)
- [Amazon CloudFront: How CloudFront delivers content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- [Fastly: Shielding](https://www.fastly.com/documentation/guides/concepts/shielding/)
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [MDN: HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)
- Related subjects: [domains and DNS configuration](domains-and-dns-configuration.md),
  [reverse proxy](reverse-proxy.md), [load balancing](load-balancing.md),
  and [storage](storage.md).
