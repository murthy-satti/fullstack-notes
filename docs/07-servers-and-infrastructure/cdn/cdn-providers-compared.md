# CDN Providers Compared

Every major CDN caches files at the edge; they differ in how they are
sold, what else runs on their network, how you configure them, and which
customers they are built for. This lesson explains what each of the
main options is underneath (Cloudflare, Amazon CloudFront, Akamai,
Fastly, Azure Front Door, Google Cloud CDN and Media CDN, Bunny CDN,
Gcore, and KeyCDN), what you manage and what the provider manages, how
each one bills (in words: this page ranks costs relatively and quotes no
prices), and which one to pick for which situation.

The mechanics they all share are in [how a CDN works](how-a-cdn-works.md).
Hosting platforms that include a CDN (Vercel, Netlify, Cloudflare Pages
and Workers static assets, Amplify) are compared in
[hosting websites and frontends](../../08-devops-and-deployment/hosting-and-platforms/hosting-websites-and-frontends.md),
and video platforms (Mux, Cloudflare Stream, Bunny Stream) in
[video storage and streaming](../../08-devops-and-deployment/hosting-and-platforms/video-storage-and-streaming.md).

## Why it matters

A CDN sits in front of everything, so switching it later touches DNS,
certificates, cache rules, edge code, signed URL formats, WAF rules, and
logging pipelines all at once. The choice also shapes the bill more than
almost any other infrastructure decision: the same 10 TB a month can be
included in a flat plan, cost a modest amount at a budget CDN, or cost
several times more at hyperscaler list prices, and the ranking flips
again for video and multi-petabyte delivery, where negotiated contracts
win.

Providers also change. Edgio, a large CDN formed from Limelight and
Edgecast, shut its platform down in January 2025 with weeks of notice to
its customers, and several cloud CDN products are being retired in 2027.
Knowing what each option is, and keeping your configuration portable,
turns a forced migration into a project instead of an emergency.

## Real-world usage

- **Market share by websites.** W3Techs'
  [reverse proxy survey](https://w3techs.com/technologies/overview/proxy)
  (28 November 2026) finds Cloudflare on 30.5% of all websites, 86.8% of
  sites that use a monitored reverse proxy, followed by CloudFront (1.8%),
  Fastly (1.0%), and Akamai (0.6%). Counting websites favours the many
  small sites on free plans; by traffic, Akamai, CloudFront, and Fastly
  carry much larger shares, because large media and software companies
  sit behind them.
- **Edgio shut down.** Microsoft's
  [Edgio retirement FAQ](https://learn.microsoft.com/en-us/azure/cdn/edgio-retirement-faq)
  records that Azure CDN from Edgio had its last day of service on
  January 14, 2025, because the Edgio platform ended service the next
  day; Microsoft moved remaining profiles to Azure Front Door.
- **Azure consolidates on Front Door.** Microsoft's
  [comparison page](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-cdn-comparison)
  lists Azure Front Door (classic) retiring on March 31, 2027 and Azure
  CDN Standard from Microsoft (classic) on September 30, 2027; neither
  accepts new profiles or domains since August 2025.
- **CloudFront leaves mainland China.** The
  [CloudFront China page](https://www.amazonaws.cn/en/cloudfront/) says
  support in the China (Ningxia) Region ends on May 31, 2027, with the four
  China PoPs decommissioned and no new customers accepted after September
  30, 2026.

**Popular tools and providers:** Cloudflare, Amazon CloudFront, Akamai,
Fastly, Azure Front Door, Google Cloud CDN and Media CDN, Bunny CDN,
Gcore, KeyCDN; multi-CDN steering with NS1, Route 53, or Cloudflare Load
Balancing; Terraform providers for all of the large CDNs.

## How it works

### What every CDN offers, and where they differ

The common core is the same everywhere: PoPs, a cache with configurable
keys and TTLs, purging, TLS with managed certificates, HTTP/2, logs, and
an API. The differences that matter are:

| Dimension | Why it matters | Range across providers |
|---|---|---|
| Pricing model | Decides the bill shape more than the list price | Flat plans, per-GB plus per-request, per-GB only, negotiated contracts |
| Configuration model | Decides how you test and review changes | Rules in a UI or API, policies and behaviours, VCL, code at the edge |
| Purge speed and granularity | Decides how long you can cache | From under a second with tags to minutes by path |
| Security bundle | WAF, DDoS, bots, rate limiting | Included, add-on, or a separate product |
| Edge compute | Logic and apps at the edge | None, light functions, full runtimes ([edge compute](edge-compute.md)) |
| Media features | Video, large files, image transformations | From basic caching to dedicated media products |
| Network reach | Latency in your users' countries | Hundreds to thousands of locations; China needs special offerings |
| Compliance | Contracts such as a HIPAA BAA, data localisation | Per provider and often per plan |

### Cloudflare

**What it is.** A global anycast network in more than 340 cities that
runs every product (DNS, CDN, WAF, DDoS mitigation, Workers, R2, Zero
Trust) on every server. You put a domain on Cloudflare by delegating its
name servers (full setup, any plan) or, on Business and Enterprise, by
pointing individual hostnames at it with CNAME records (partial setup).

**You manage:** DNS records and the proxied toggle, Cache Rules,
Configuration and Transform Rules, WAF and rate-limiting rules, Workers
code, and purges. **Cloudflare manages:** the network, certificates
(Universal SSL), DDoS mitigation, and capacity.

**How it bills.** Free, Pro, and Business are flat monthly plans per
domain, and CDN bandwidth is not metered on them; Enterprise is a
contract. Add-ons are usage-based: Workers requests and CPU time, Images
transformations, Stream minutes, Smart Shield (tiered cache, Argo Smart
Routing, Cache Reserve), and load balancing. One condition shapes media
use: the CDN's service terms let Cloudflare restrict accounts that "serve
video or a disproportionate percentage of pictures, audio files, or other
large files" through the CDN unless they use Stream, Images, or the
Developer Platform (R2, Workers), or are on Enterprise.

**Typical use.** Websites and APIs of every size, especially when a small
team wants DNS, security, caching, and edge code in one place. A BAA for
HIPAA workloads is available only to Enterprise customers.

### Amazon CloudFront

**What it is.** AWS's CDN: more than 750 PoPs and 15 regional edge caches,
reached by DNS steering, with optional Origin Shield, CloudFront Functions
and Lambda@Edge, AWS WAF, Shield, and VPC origins that reach private
subnets without a public endpoint. A distribution has ordered cache
behaviours (path patterns), each with a cache policy, an origin request
policy, and a response headers policy.

**You manage:** distributions, behaviours and policies, origins and origin
access control for S3, certificates in ACM (`us-east-1`), functions, and
invalidations; typically all in Terraform or CloudFormation. **AWS
manages:** the network, scaling, and DDoS protection (Shield Standard).

**How it bills.** Two models. Pay-as-you-go charges per GB delivered by
region plus per 10,000 requests, with an always-free monthly allowance
(1 TB, 10 million requests, 2 million CloudFront Functions invocations),
and transfer from AWS origins such as S3 to CloudFront is not charged.
Flat-rate plans (Free, Pro, Business, Premium) charge a fixed monthly
price per distribution that bundles delivery, AWS WAF, and DDoS
protection, with usage allowances rather than overage charges; AWS may
adjust delivery if usage stays far above the allowance. Large customers
negotiate private pricing.

**Typical use.** Anything whose origins are in AWS: S3 static sites,
ALB or API Gateway APIs, MediaPackage video. CloudFront is on AWS's HIPAA
eligible services list (excluding embedded PoPs), so it can be covered by
the AWS BAA.

### Akamai

**What it is.** The oldest large CDN, with more than 4,000 PoPs in over
130 countries, many inside ISP networks, steered by a DNS-based mapping
system. Products are split by use: Ion for websites, Adaptive Media
Delivery for video, Download Delivery for large files, NetStorage for
origin storage, App and API Protector and Prolexic for security, and
EdgeWorkers (JavaScript) and Akamai Functions (WebAssembly in Akamai
Cloud regions) for compute. Akamai also owns the Linode-based Akamai
Cloud for VMs and Kubernetes.

**You manage:** properties in Property Manager (rules and behaviours),
often through the Akamai CLI or Terraform provider, plus certificates and
security configurations. **Akamai manages:** the network and, on many
contracts, professional services for setup and tuning.

**How it bills.** Through sales, with committed monthly volumes per
product. There is no self-serve CDN plan.

**Typical use.** Large enterprises, banks, broadcasters, game and
software publishers, and anyone delivering very large volumes or needing
reach deep inside ISP networks.

### Fastly

**What it is.** A programmable CDN with fewer, larger PoPs. Caching logic
is written in VCL (a Varnish-derived configuration language) or in
Fastly Compute (WebAssembly from Rust, JavaScript, Go, or C++). Fastly is
known for surrogate-key purges that complete in about 150 ms on average,
soft purges, request collapsing, and shielding.

**You manage:** services, backends, VCL snippets or Compute code, and
surrogate keys in your responses. **Fastly manages:** the network,
certificates, and the Compute runtime.

**How it bills.** Usage-based self-serve pricing (per GB and per request,
by region) with a free developer tier capped by usage, and packages or
contracts for larger customers. A HIPAA BAA is available for accounts
with Fastly's HIPAA-compliant caching and delivery feature enabled.

**Typical use.** News, publishing, and commerce sites whose content
changes constantly and must be purged precisely; teams that want caching
logic in version-controlled code.

### Azure Front Door

**What it is.** Microsoft's global CDN and layer 7 load balancer in one
service, with 192 edge locations in 109 metro cities on the Microsoft
network. The Standard tier covers delivery, caching, the rules engine,
and custom WAF rules; Premium adds Microsoft-managed WAF rule sets, bot protection,
Private Link connections to origins, and mutual TLS. Front Door Standard
and Premium choose a PoP through DNS with unicast addresses; the classic
tier used anycast.

**You manage:** profiles, endpoints, routes, origin groups, rule sets,
and WAF policies, usually in Bicep or Terraform. **Microsoft manages:**
the network, managed certificates, and DDoS protection.

**How it bills.** A monthly base fee per profile (higher for Premium),
plus charges per request and per GB delivered to clients; transfer from
Azure origins to Front Door is not charged separately.

**Typical use.** Applications hosted on Azure (App Service, Container
Apps, Storage static websites) that need global delivery and failover
between regions. Azure CDN Standard from Microsoft (classic) and Front
Door (classic) are on retirement paths, so new work starts on Standard or
Premium.

### Google Cloud CDN and Media CDN

**What it is.** Cloud CDN is a setting on a backend of the global
external Application Load Balancer: Google Front Ends at the edge answer
cache hits behind one anycast IP address, and misses go to Compute
Engine, GKE, Cloud Storage buckets, Cloud Run, or external origins
attached to the load balancer. Media CDN is a separate product on
Google's media delivery infrastructure for streaming video and large
downloads, configured with `EdgeCacheService` and `EdgeCacheOrigin`
resources and enabled through Google's sales team.

**You manage:** the load balancer, backend services or buckets, cache
modes and TTLs, and signed URL keys. **Google manages:** the edge,
capacity, and certificates if you use Google-managed ones.

**How it bills.** Per GB delivered from cache by region, per GB of cache
fill, and per cache lookup, on top of the load balancer's own charges.
Media CDN is quoted by sales. Google's HIPAA BAA covers Cloud CDN, with
the advice not to cache PHI.

**Typical use.** Applications already behind Google's global load
balancer; Media CDN for broadcasters and large video platforms.

### Bunny CDN, Gcore, and KeyCDN

These three sell delivery per GB with simple self-serve pricing:

- **Bunny CDN** (bunny.net, Slovenia): a Standard network of 119 PoPs
  billed per GB by region, and a Volume network of 10 large PoPs with a
  single global per-GB rate for high-bandwidth projects. Requests are not
  billed, there is a low monthly minimum and a 14-day trial, and features
  include Origin Shield, Perma-Cache, token authentication, Bunny
  Optimizer for images, Bunny Stream for video, Edge Scripting (JavaScript
  and TypeScript on Deno), and storage zones that act as origins.
- **Gcore** (Luxembourg): more than 210 PoPs, a free first terabyte, one
  global per-GB rate that falls with volume, image optimisation, video
  streaming, DDoS protection and WAAP, and FastEdge (WebAssembly at the
  edge).
- **KeyCDN** (proinity, Switzerland): still selling in 2026, per-GB
  pricing by region group with unlimited requests and a monthly minimum,
  image processing billed per operation, Origin Shield, and secure token
  URLs. A good fit for simple static delivery; it has fewer security and
  compute products than the others.

**You manage:** pull zones (an origin URL plus rules) or storage zones,
hostnames, and cache settings. **They manage:** the network and
certificates. Their weakness is breadth: fewer enterprise security
products, smaller support organisations, and no compliance contracts
like a BAA on their public pages.

### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| Cloudflare | Anycast network with DNS, CDN, security, compute | Rules, DNS, Workers | Automatic | Flat plans; Enterprise contract; usage add-ons | Yes: Free plan | All-in-one, bandwidth not metered on plans, fast purges | Media terms on non-Enterprise plans; full setup moves DNS | Medium to high (rules, Workers, DNS) |
| CloudFront | AWS CDN, DNS-steered | Distributions, policies, functions | Automatic (quotas per distribution) | Per GB + per request, or flat-rate plans | Yes: 1 TB a month always free, Free flat-rate plan | AWS integration, free AWS origin transfer, BAA | Config complexity; invalidations slower than the fastest | Medium (policies, OAC, functions) |
| Akamai | Largest enterprise CDN, ISP-embedded | Properties via sales and tools | Automatic | Committed contracts | No (trials) | Reach, media and download products, support | No self-serve, contract minimums | High (properties, contracts) |
| Fastly | Programmable CDN | VCL or Compute code | Automatic | Per GB + per request; packages | Yes: capped developer tier | Instant purges, code-defined caching | Higher list price, VCL learning curve | High (VCL, Compute) |
| Azure Front Door | Azure CDN plus global L7 balancer | Profiles, routes, rules, WAF | Automatic | Base fee + requests + GB | No | Azure integration, Private Link origins | Fewer locations than the largest; Azure-centric | Medium |
| Google Cloud CDN | Cache on Google's global load balancer | Backends, cache modes | Automatic | Per GB + fill + lookups, plus LB | No | One anycast IP, Google network | Needs the global LB; Google-centric | Medium |
| Media CDN | Google's media delivery CDN | Edge cache services | Automatic | Sales quote | No | Video and large-file scale | Sales-enabled only | Medium to high |
| Bunny CDN | Budget per-GB CDN with storage and video | Pull zones, rules | Automatic | Per GB by region or volume tier; no request fees | Trial | Very low per-GB price, simple | Smaller enterprise feature set | Low |
| Gcore | Budget CDN with security and edge compute | CDN resources, rules | Automatic | Per GB, one global rate | Yes: first TB | Price, DDoS bundle | Smaller ecosystem | Low |
| KeyCDN | Simple per-GB CDN | Zones | Automatic | Per GB by region; minimum | Trial | Simple, unlimited requests | Few extras | Low |

### Cheaper to more expensive

![Diagram: five pricing models for a web app with cacheable content at small to medium volume, ranked from cheaper to more expensive: flat plans with bytes not metered (Cloudflare Free, Pro, Business, with video needing Stream or R2); flat bundles with allowances (CloudFront flat-rate plans from Free to Premium); low per-GB rates with no request fees (Bunny Volume then Standard, Gcore, KeyCDN); list prices per GB plus per request (CloudFront pay-as-you-go, Google Cloud CDN, Front Door with a base fee, Fastly); and negotiated contracts (Akamai and enterprise Cloudflare, Fastly, and AWS pricing), costly when small but often cheapest per GB at very large volume.](cdn-pricing-models-ladder.svg)

For ordinary web traffic, the ranking from cheaper to more expensive is:

1. Cloudflare's flat plans (bandwidth not metered).
2. CloudFront flat-rate plans, within their allowances.
3. Budget per-GB CDNs: Bunny's Volume network, Gcore, Bunny Standard,
   KeyCDN.
4. Hyperscaler pay-as-you-go: CloudFront, Google Cloud CDN, Azure Front
   Door (plus its base fee), then Fastly's list prices.
5. Enterprise contracts (Akamai, and enterprise tiers everywhere): the
   most expensive at small scale because of minimum commitments, often the
   cheapest per GB at petabyte scale.

Three things change the order. Large files and video move Cloudflare
plans to "needs Stream, R2, or Enterprise" and move budget per-GB CDNs to
the top. Origins in a hyperscaler add egress from the cloud region if you
use a CDN outside that cloud (transfer from S3 to CloudFront is free;
from S3 to another CDN it is internet egress, unless the storage is R2 or
another zero-egress store). And request-heavy workloads (APIs, small
images) are cheapest where requests are not billed.

### Multi-CDN

![Diagram: users look up cdn.example.com at a steering DNS service that answers CDN A for 70% of lookups and CDN B for 30%, using health checks and latency data; both CDNs fetch misses from one shared shield and origin; monitoring collects synthetic and real-user timings and errors and feeds the steering weights; if CDN A fails, all new lookups go to CDN B within the record's TTL.](multi-cdn-steering.svg)

Large sites use two or more CDNs behind a steering layer, usually DNS
with weights, health checks, and real-user latency data (NS1, Route 53,
Cloudflare Load Balancing in DNS-only mode, or a specialised steering
service). The benefits are surviving one provider's outage (Fastly's
June 2021 incident took sites offline for up to an hour), better
performance per country, and price leverage. The costs are real: every
cache rule, certificate, signed URL key, WAF rule, and log pipeline
exists twice, edge code must be written twice or avoided, and the hit
ratio drops because each CDN warms its own cache, which a shared origin
shield (your own cache tier, or one CDN acting as the other's origin)
offsets. Multi-CDN is worth it when an hour of CDN outage costs more than
a second team-week of configuration work every quarter.

### Delivering in mainland China

Delivering inside mainland China needs servers in China, and serving
content from them requires an ICP filing or licence for each domain.
Global CDNs serve Chinese users from PoPs outside the mainland
(Hong Kong, Singapore, Tokyo), with variable performance. Inside the
mainland, options include the
[Cloudflare China Network](https://developers.cloudflare.com/china-network/)
(an Enterprise add-on operated with JD Cloud, ICP required), Akamai's
China delivery, and domestic CDNs from Chinese cloud providers.
CloudFront's China PoPs are being decommissioned in 2027.

## When to use and when not to use

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | Cloudflare Free | CloudFront Free flat-rate plan or the always-free tier | Free, includes DNS, TLS, and basic WAF; nothing to size |
| Early startup | Cloudflare Pro or Business | CloudFront if everything already runs on AWS | One place for DNS, CDN, WAF, and Workers; predictable monthly price |
| Steady high traffic | The hyperscaler CDN of your cloud with committed pricing, or Cloudflare Enterprise | Fastly or Akamai on contract | At steady volume, negotiated per-GB rates and free origin transfer dominate |
| Spiky traffic | Cloudflare plans or CloudFront flat-rate plans | Any per-GB CDN with budget alerts | Flat pricing turns a viral spike into a non-event on the bill; every large CDN absorbs the load |
| Global audience | Cloudflare or CloudFront | Akamai for the deepest reach, multi-CDN for the largest sites | Hundreds of locations on every continent; check the countries that matter with real-user data |
| Compliance-heavy (HIPAA) | CloudFront under the AWS BAA | Cloudflare Enterprise or Fastly (BAA offered); Google Cloud CDN under Google's BAA | BAAs are documented on these providers' official pages; keep PHI out of cached responses anyway |
| Heavy egress and large files | Bunny (Volume network) or Akamai at contract scale | Cloudflare with R2 or Stream; CloudFront flat-rate plans | Per-GB price decides the bill; Cloudflare plans require its media products for this traffic |
| Team with no ops people | Cloudflare | Bunny | Few concepts, managed certificates, sensible defaults, one dashboard |

![Diagram: a decision tree. Question 1: is most traffic video or large downloads? Yes leads to Bunny with Volume or Stream, or Cloudflare with Stream or R2, and Akamai or Fastly when volume justifies a contract. No leads to question 2: are all origins in one hyperscaler? Yes leads to that cloud's CDN, CloudFront, Front Door, or Cloud CDN, for free origin transfer, one bill, and IAM. No leads to question 3: does a small team want DNS, WAF, CDN, and edge code in one place? Yes leads to Cloudflare. No leads to question 4: does content change constantly and need instant purges and programmable caching? Yes leads to Fastly; no leads to a budget per-GB CDN: Bunny, Gcore, or KeyCDN. A note adds that mainland China needs an ICP filing plus a China-capable offering on top of any choice.](cdn-provider-decision-tree.svg)

Avoid choosing on feature checklists alone; every large CDN can cache,
purge, and terminate TLS. Avoid a CDN whose pricing model punishes your
traffic shape (per-request fees for an API with tiny responses, per-GB
list prices for a video library). And avoid building on a product that
is on a retirement path (Front Door classic, Azure CDN classic,
CloudFront in China) unless the migration is already planned.

## Practical examples

### Comparing cache behaviour of two CDNs with curl

Before switching, put the same hostname on both and compare what they do
with the same request. A small script that prints the headers each CDN
uses for its verdict and PoP:

```bash
#!/usr/bin/env bash
# compare-cdns.sh: same path through two CDN hostnames, three times each
# usage: ./compare-cdns.sh /assets/index-B7x9q2Lc.js
set -euo pipefail
path="$1"
for host in cdn-a.example.com cdn-b.example.com; do
  for i in 1 2 3; do
    printf '%s try %s: ' "$host" "$i"
    curl -s -o /dev/null -D - "https://${host}${path}" -w 'ttfb=%{time_starttransfer}s\n' \
      | grep -iE '^(x-cache|cf-cache-status|x-amz-cf-pop|cf-ray|age|ttfb)' | tr '\r\n' '  '
    echo
  done
done
```

```text
# example output
cdn-a.example.com try 1: x-cache: Miss from cloudfront x-amz-cf-pop: FRA56-P3 ttfb=0.212s
cdn-a.example.com try 2: age: 1 x-cache: Hit from cloudfront x-amz-cf-pop: FRA56-P3 ttfb=0.019s
cdn-a.example.com try 3: age: 2 x-cache: Hit from cloudfront x-amz-cf-pop: FRA56-P3 ttfb=0.018s
cdn-b.example.com try 1: cf-cache-status: MISS cf-ray: 8f1c2a3b4c5d6e7f-FRA ttfb=0.198s
cdn-b.example.com try 2: cf-cache-status: HIT age: 1 cf-ray: 8f1c2a3b5d6e7f80-FRA ttfb=0.017s
cdn-b.example.com try 3: cf-cache-status: HIT age: 2 cf-ray: 8f1c2a3b6e7f8091-FRA ttfb=0.016s
```

Run it from several regions (a few small VMs, or a monitoring service's
probes) and compare time to first byte for hits and misses, not only the
marketing PoP counts.

### The same cache rule on three CDNs, in Terraform

A rule that caches `/assets/*` for a year and never caches `/api/*`,
expressed for CloudFront, Cloudflare, and Fastly. Seeing the three side
by side shows where the lock-in lives: the concepts are identical, the
configuration is not portable.

```hcl
# cdn/cloudfront.tf (excerpt): cache behaviours inside aws_cloudfront_distribution
data "aws_cloudfront_cache_policy" "optimized" {
  name = "Managed-CachingOptimized"
}
data "aws_cloudfront_cache_policy" "disabled" {
  name = "Managed-CachingDisabled"
}

resource "aws_cloudfront_distribution" "web" {
  # ... origins, default_cache_behavior, viewer_certificate, restrictions ...

  ordered_cache_behavior {
    path_pattern           = "/assets/*"
    target_origin_id       = "web-bucket"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    compress               = true
    cache_policy_id        = data.aws_cloudfront_cache_policy.optimized.id
  }

  ordered_cache_behavior {
    path_pattern           = "/api/*"
    target_origin_id       = "api-alb"
    viewer_protocol_policy = "https-only"
    allowed_methods        = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods         = ["GET", "HEAD"]
    cache_policy_id        = data.aws_cloudfront_cache_policy.disabled.id
  }
}
```

```hcl
# cdn/cloudflare.tf: Cache Rules (Cloudflare provider v5 resource cloudflare_ruleset)
resource "cloudflare_ruleset" "cache_rules" {
  zone_id = var.cloudflare_zone_id
  name    = "taskflow cache rules"
  kind    = "zone"
  phase   = "http_request_cache_settings"

  rules = [
    {
      description = "hashed assets: cache for a year at the edge"
      expression  = "starts_with(http.request.uri.path, \"/assets/\")"
      action      = "set_cache_settings"
      action_parameters = {
        cache = true
        edge_ttl = {
          mode    = "override_origin"
          default = 31536000
        }
      }
    },
    {
      description       = "API: never cache"
      expression        = "starts_with(http.request.uri.path, \"/api/\")"
      action            = "set_cache_settings"
      action_parameters = { cache = false }
    },
  ]
}
```

```text
# fastly/main.vcl (excerpt): the same rules in VCL
sub vcl_recv {
  #FASTLY recv
  if (req.url.path ~ "^/api/") {
    return(pass);
  }
}

sub vcl_fetch {
  #FASTLY fetch
  if (req.url.path ~ "^/assets/") {
    set beresp.ttl = 365d;
  }
}
```

Teams that expect to move or to run two CDNs keep these rules simple,
generate them from one source of truth, and put most caching intent in
the origin's `Cache-Control` header (with `s-maxage` for shared caches),
which every CDN understands, adding `CDN-Cache-Control` for the CDNs that
support it.

### A migration checklist between CDNs

```text
# cdn-migration-checklist.txt: moving cdn.example.com from CDN A to CDN B
1. Inventory: hostnames, certificates, cache rules per path, redirects, headers added,
   edge code, WAF and rate-limit rules, signed URL or token formats, log consumers.
2. Rebuild on CDN B in code (Terraform), on a test hostname (cdn-b.example.com).
3. Lock the origin to accept both CDNs (both IP ranges or both secret headers).
4. Compare with compare-cdns.sh and real browsers: verdicts, TTFB, headers, errors.
5. Pre-warm: request the top 1,000 URLs through CDN B from several regions.
6. Lower the DNS TTL of cdn.example.com to 60 s a day ahead.
7. Shift traffic: weighted DNS 5% -> 25% -> 100%, watching error rates and origin load.
8. Keep CDN A configured for a week as the rollback path; then remove it and its origin access.
```

## Best practices

- Choose by traffic shape and where the origins live first, then by
  features and price.
- Model the bill with your own numbers: GB, requests, regions, video
  share, and origin egress to the CDN.
- Keep CDN configuration in code and put caching intent in origin headers
  so a move is a rebuild, not a rediscovery.
- Check the provider's terms for your content type (video and large files)
  and its compliance documents before signing.
- Watch provider lifecycle notices; plan migrations off retiring products
  early.
- For critical sites, keep a tested second path: a second CDN or a direct
  origin hostname behind a short-TTL DNS record.
- Measure from your users' countries with real-user monitoring rather
  than trusting location counts.

## In production

- **The bill jumped after moving video to the CDN.**
  *Detect:* usage reports show bytes dominated by `/videos/` or large
  downloads. *Cause:* per-GB list pricing on a hyperscaler CDN, or a
  flat plan whose terms require a media product for this traffic. *Fix:*
  move media to a media product (Stream, Bunny Volume or Stream, Media
  CDN) or negotiate committed pricing; keep web assets where they are.
- **Origin egress grew even though the CDN hit ratio is high.**
  *Detect:* the cloud bill shows internet egress from the origin region.
  *Cause:* the CDN is outside the origin's cloud, so cache fills are
  internet egress. *Fix:* add a shield to cut fills, use the cloud's own
  CDN, or move objects to zero-egress storage.
- **Users in one country report slow pages after a CDN switch.**
  *Detect:* real-user monitoring by country shows higher TTFB; the PoP
  code in responses is far from the users. *Cause:* the new CDN has no
  nearby PoP or poor peering with their ISPs. *Fix:* compare PoP codes
  and latency per country before migrating, steer that country to another
  CDN, or pick a provider with local presence.
- **A provider announces a product retirement.**
  *Detect:* a retirement notice (Front Door classic, Azure CDN classic,
  CloudFront China). *Cause:* product lifecycle. *Fix:* follow the
  migration checklist above early; do not wait for the last quarter.
- **Purges are too slow for a newsroom.**
  *Detect:* editors see old headlines for minutes after publishing.
  *Cause:* path invalidations that take minutes, or short TTLs with no
  purge. *Fix:* tag-based purging (Fastly surrogate keys, Cloudflare
  cache tags, CloudFront cache-tag invalidation) triggered on publish.
- **The CDN's outage took the site down.**
  *Detect:* errors from the CDN's own error pages in every region while
  the origin is healthy. *Cause:* a single CDN dependency. *Fix:* a
  multi-CDN or direct-origin fallback with health-checked DNS, rehearsed.

## Important terminology

- **Full setup / partial (CNAME) setup:** Delegating a domain's name
  servers to the CDN versus pointing only chosen hostnames at it.
- **Flat-rate plan:** A fixed monthly price with usage allowances instead
  of per-GB billing.
- **Committed contract:** A negotiated price in exchange for a minimum
  monthly volume or spend.
- **Pull zone / storage zone:** A CDN configuration that fetches from
  your origin, versus one that stores files on the CDN itself.
- **Property (Akamai) / distribution (CloudFront) / service (Fastly) /
  profile (Front Door) / zone (Cloudflare):** Each provider's name for one
  CDN configuration.
- **VCL:** Fastly's Varnish-derived configuration language.
- **Multi-CDN:** Serving one hostname through several CDNs with a
  steering layer.
- **ICP filing:** The registration required to serve websites from
  servers in mainland China.

## Common mistakes and misconceptions

- Comparing PoP counts instead of measured latency in your markets.
- Assuming "unmetered bandwidth" covers video and large files on every
  plan.
- Forgetting origin egress when the CDN is outside the origin's cloud.
- Treating a CDN's configuration as portable; rules, edge code, and token
  formats are not.
- Signing a multi-year contract before measuring real traffic.
- Starting new work on retiring products.
- Expecting a BAA on any plan; most providers offer it only on specific
  plans or features.

## Revision questions

1. Name the four pricing models CDNs use and give an example provider for
   each.
2. Why does CloudFront usually cost less than another CDN for an origin in
   S3, even at similar per-GB list prices?
3. A site serves 20 TB a month, 60% of it video. Which pricing models
   suit it, and what condition applies on Cloudflare's self-serve plans?
4. What does Fastly offer that makes it popular with news sites, and what
   does it cost you in configuration?
5. Compare Azure Front Door Standard and Premium, and name the two Azure
   products being retired in 2027.
6. When is multi-CDN worth its cost? List three things that must exist
   twice.
7. A team on AWS needs a HIPAA BAA, global delivery, and a WAF. Which CDN
   would you choose and why?
8. What do you need to deliver content from inside mainland China?

## Further learning

- [Amazon CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Cloudflare plans](https://www.cloudflare.com/plans/)
- [Fastly documentation](https://www.fastly.com/documentation/)
- [Azure Front Door overview](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-overview)
- [Google Cloud CDN overview](https://docs.cloud.google.com/cdn/docs/overview)
- [Media CDN overview](https://docs.cloud.google.com/media-cdn/docs/overview)
- [bunny.net CDN pricing](https://bunny.net/pricing/cdn/)
- [Akamai global infrastructure](https://www.akamai.com/why-akamai/global-infrastructure)
- Next: [edge compute](edge-compute.md). Back to the [CDN overview](../cdn.md).
