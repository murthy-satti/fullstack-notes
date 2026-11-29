# API Gateways and Edge Proxies

An **API gateway** is a reverse proxy that understands API consumers. A
plain reverse proxy knows about connections, hosts, and paths; a gateway
also knows *who* is calling (an API key, a JWT, a client certificate),
*what they are allowed to do* (scopes, plans, quotas), and *what the API
looks like* (versions, schemas, transformations), and it records every
call for analytics and billing. An **edge proxy** is any proxy at the
boundary between the internet and your system: a CDN, a WAF, a load
balancer, or a gateway.

This lesson explains what a gateway adds and how its pipeline works
(authentication, rate limiting with the math, transformation,
aggregation), how gateways differ from reverse proxies, load balancers,
service meshes, and backends-for-frontends, and then compares the real
options: Kong, Tyk, Apache APISIX, KrakenD, Envoy Gateway, Traefik, and
plain Nginx that you run yourself, and AWS API Gateway, Azure API
Management, Google Cloud API Gateway and Apigee, and Cloudflare as
managed services, with use cases and a pick for each situation. The
architecture pattern itself is introduced in
[microservices patterns](../../05-application-architecture/software-architecture/microservices-patterns.md#api-gateway),
and rate-limiting algorithms in
[rate limiting and throttling](../../03-backend-development/backend-concepts/rate-limiting-and-throttling.md).

## Why it matters

As soon as an API has outside consumers (a mobile app, partners, a
public developer program), every service needs the same checks: is the
key valid, is the token signed and unexpired, is this customer over
their plan's quota, is the request well formed? Doing that in every
service duplicates code and lets the services drift apart; doing it once
at the gateway gives one place to enforce, observe, and change it.

The gateway is also a cost and failure decision. Managed gateways bill
per request, which is nearly free for a side project and a serious line
item at billions of calls; self-hosted gateways cost servers and people.
A gateway that keeps rate-limit counters only in memory lets customers
exceed their limits by a multiple of the node count. And a gateway with
too much logic becomes the monolith everyone is afraid to deploy.

## Real-world usage

- **AWS.** The guide
  [Choose between REST APIs and HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
  states that "REST APIs support more features than HTTP APIs, while HTTP
  APIs are designed with minimal features so that they can be offered at
  a lower price", and to choose REST APIs "if you need features such as
  API keys, per-client throttling, request validation, AWS WAF
  integration, or private API endpoints".
- **Kong.** The [rate-limiting plugin documentation](https://developer.konghq.com/plugins/rate-limiting/)
  offers three counter policies, `local` (in memory on each node),
  `cluster` (in Kong's database), and `redis` (shared), and warns that
  with `local`, accuracy drops as nodes are added unless a
  consistent-hashing load balancer sits in front.
- **Envoy Gateway.** The
  [global rate limit task](https://gateway.envoyproxy.io/docs/tasks/traffic/global-rate-limit/)
  for Envoy Gateway 1.10 implements shared limits with the Envoy Ratelimit
  service and a Redis instance as its counter store.
- **Kubernetes.** The Kubernetes blog post
  [Ingress NGINX Retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
  announced best-effort maintenance only until March 2026, after which
  there are no releases or security fixes, and recommends "Gateway API,
  the modern replacement for Ingress"; existing deployments keep working.
- **Azure API Management.** The
  [tier comparison](https://learn.microsoft.com/en-us/azure/api-management/api-management-features)
  lists eight tiers from Consumption to Premium v2, notes that the
  Developer tier "doesn't offer SLA", and shows the self-hosted gateway
  (to run the gateway in your own data center or cluster) only on the
  Developer and Premium tiers.
- **Google Cloud.** [API Gateway pricing](https://cloud.google.com/api-gateway/pricing)
  charges per call with the first 2 million calls a month per billing
  account free, while [Apigee pricing](https://cloud.google.com/apigee/pricing)
  offers a 60-day evaluation, pay-as-you-go billing by API calls and
  deployment environments, and subscriptions.

**Popular tools and providers:** Kong Gateway and Kong Konnect, Tyk,
Apache APISIX, KrakenD, Envoy Gateway, Traefik and Traefik Hub, NGINX
and NGINX Gateway Fabric, Amazon API Gateway, Azure API Management,
Google Cloud API Gateway and Apigee, Cloudflare (API Shield, rate
limiting rules, and Workers), and API management suites such as
Gravitee, WSO2, and MuleSoft.

## How it works

### What a gateway adds to a reverse proxy

| Capability | Reverse proxy (Nginx, Caddy) | API gateway |
|---|---|---|
| TLS, host and path routing, load balancing | Yes | Yes |
| Rate limiting | Per IP or per header value, counters per node | Per consumer, per plan, per route, often shared across nodes, plus monthly quotas |
| Authentication | Basic auth, client certificates, or an external auth call | API keys with a key store, JWT validation, OAuth introspection, mTLS identities, consumer records |
| Authorization | Allow and deny lists | Scopes, plans, per-consumer route access |
| Transformation | Header rewrites | Header and body transforms, request validation against a schema, protocol translation (REST to gRPC, gRPC-Web) |
| Aggregation | No | Some gateways fan one call out to several services and merge the results |
| Versioning and lifecycle | Separate locations | Versions, revisions, deprecation, canary routes as first-class objects |
| Developer experience | None | Developer portal, self-service keys, API documentation |
| Analytics and monetization | Access logs | Per-consumer usage, error and latency analytics, usage-based billing |

### The request pipeline

![Diagram: a client sends a request with an Authorization bearer token or an x-api-key header through six gateway stages, each of which can answer early: 1 TLS and route match, else 404; 2 authenticate with an API key, a JWT checked against cached JWKS keys, or mTLS, else 401; 3 authorize against plan, scopes, and monthly quota, else 403; 4 rate limit with a token bucket, local or in Redis, else 429; 5 validate the schema and size and transform, else 400 or 413; 6 forward with timeouts, retries, and a circuit breaker, else 502 to 504. Requests that pass reach the users, tasks, or billing service, and every stage records the key, route, status, and latency for analytics, billing, and alerts.](api-gateway-request-pipeline.svg)

Gateways run a fixed order of plugins or policies per route, cheapest
and most selective first, so that a rejected request costs a few
microseconds of gateway CPU and nothing in the backends. Each stage in
more detail:

**Authentication.**

- *API keys* identify an application, not a user. The gateway looks the
  key up (ideally by a hash, never storing the plaintext), maps it to a
  consumer and a plan, and caches the result. Keys are long-lived, so
  plan rotation (two active keys per consumer) from day one.
- *JWT validation* checks a token's signature against the issuer's
  public keys (a JWKS document the gateway downloads and caches), then
  the `exp`, `nbf`, `iss`, and `aud` claims. It needs no call per request,
  which is why gateways do it so cheaply. The gateway usually copies
  claims into headers (`x-user-id: <sub>`) for the backend, so it must
  also **delete any copy of those headers sent by the client**, and the
  backend must only accept them from the gateway.
- *Token introspection* (OAuth 2.0) asks the authorization server about
  an opaque token. That is a network call per request unless cached for a
  short time.
- *mTLS* identifies partners and devices by client certificate.
- *External authorization* sends each request (or its headers) to your
  own service that answers allow or deny: Envoy's `ext_authz`, Traefik's
  `ForwardAuth`, Nginx's `auth_request`, AWS Lambda authorizers. It is
  the most flexible and the most expensive, so cache decisions where the
  product allows.

**Rate limiting and quotas.** Most gateways implement a token bucket: a
bucket of size *b* refills at *r* tokens per second, each request takes
one token, and an empty bucket means `429 Too Many Requests`, ideally
with a `Retry-After` header. A plan of `rate 10/s, burst 20` lets a client
send 20 requests at once and then 10 per second. Quotas are the same
idea over a month and are usually enforced from a database or the
gateway's analytics store.

Where the counters live decides accuracy:

```text
Plan: 600 requests per minute per API key. The gateway has 4 nodes behind round robin.

Local counters (each node counts alone):
  each node allows 600/min, and the key's traffic is spread across 4 nodes
  worst case accepted = 4 x 600 = 2,400 requests per minute (4x the plan)
  workaround: per-node limit = 600 / 4 = 150/min, wrong again when nodes scale to 6

Shared counters (Redis, or the gateway's cluster store):
  accepted = 600 per minute however many nodes run
  cost = one round trip to the counter store per request (sub-millisecond in the same zone),
         and a dependency that needs its own availability plan
```

Choose local counters for coarse abuse protection (per IP, "no more than
100 per second from anyone"), and shared counters for anything a
customer pays for. If the shared store is down, decide in advance whether
the gateway fails open (allows) or closed (rejects); most teams fail open
for rate limits and closed for authentication.

**Validation and transformation.** Gateways can reject requests that do
not match an OpenAPI schema, cap body sizes, add or remove headers,
rename fields, and translate protocols: REST with JSON outside and gRPC
inside (Envoy's gRPC-JSON transcoder), or gRPC-Web for browsers. Keep
transformations shallow. Business rules in gateway templates are hard
to test and impossible to debug at 2 a.m.

**Aggregation.** A backend-for-frontend call such as "the dashboard"
needs the user, their tasks, and their notifications. Aggregating
gateways (KrakenD is built for it) call several services in parallel
and merge the JSON; the alternative is a small BFF service owned by the
frontend team.

**Forwarding and resilience.** Timeouts, retries for idempotent
requests, circuit breakers, and health checks work as in any proxy (see
[load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md)).

### Gateway, reverse proxy, load balancer, service mesh, and BFF

![Diagram: web, mobile, and partner clients send north-south traffic through an edge layer, a CDN with a WAF that terminates TLS near users, caches, and blocks abuse; then a load balancer across zones; then an API gateway that handles API keys, JWT, quotas and plans, versions, transforms, and a developer portal. The gateway routes to tasks, users, and billing services inside a service mesh, where sidecars carry east-west traffic between services with mTLS and retries. Summaries: a reverse proxy or load balancer handles connections, TLS, routing, health, and balancing; an API gateway handles API consumers, keys, quotas, versions, contracts, and analytics; a service mesh handles service identity, retries, timeouts, and telemetry between services.](gateway-proxy-mesh-placement.svg)

| | Reverse proxy / load balancer | API gateway | Service mesh | Backend for frontend |
|---|---|---|---|---|
| Traffic | North-south (and internal) | North-south | East-west, service to service | North-south, one client type |
| Knows about | Connections, hosts, paths, health | Consumers, keys, plans, API contracts | Service identities, retries, telemetry | One screen's data needs |
| Typical owner | Platform or ops team | API platform team | Platform team | The frontend team |
| Examples | Nginx, HAProxy, ALB, Caddy | Kong, Azure APIM, AWS API Gateway, Apigee | Istio, Linkerd | A small Node.js service per client |
| Failure mode | Single entry point outage | Becomes a logic-heavy monolith | Operational complexity everywhere | Duplicated logic across BFFs |

The categories overlap. Envoy is the data plane of a mesh (Istio) and of
a gateway (Envoy Gateway); Kong and Traefik also implement Kubernetes
ingress; a cloud load balancer can validate JWTs. Decide by the
questions you need answered per request, not by product category. The
mesh side is covered in
[service discovery and service mesh](../../08-devops-and-deployment/load-balancing-and-multi-server/service-discovery-and-service-mesh.md).

### The options

**Self-hosted, open source at the core:**

- **Nginx, Caddy, or Traefik as a light gateway.** What it is: the
  reverse proxy you already run, plus `limit_req`, `auth_request`, or
  Traefik middlewares (`RateLimit`, `ForwardAuth`, `BasicAuth`,
  `IPAllowList`). You manage everything, including any key store. Fits
  one product with a handful of routes; no portal, no consumer model.
- **Kong Gateway.** What it is: a gateway built on Nginx and OpenResty
  with Lua plugins (key auth, JWT, rate limiting, transformations,
  logging), configured through an admin API or a declarative file
  (DB-less mode). You run the data plane nodes, and either a control
  plane with Postgres or Kong's SaaS control plane, Konnect. The open
  source repository's current line is 3.9.x (3.9.5, November 2026) while
  Kong's Enterprise and Konnect editions have moved to newer versions with
  features such as OpenID Connect; check which edition a plugin needs.
- **Tyk.** What it is: a gateway written in Go, open source (MPL 2.0),
  with keys, quotas, analytics, and policies built in, and a commercial
  dashboard, developer portal, and Tyk Cloud. It keeps keys, quotas, and
  rate-limit state in Redis, which you run.
- **Apache APISIX.** What it is: an Apache Software Foundation gateway on
  Nginx and OpenResty that stores configuration in etcd, so routes and
  plugins change at runtime without reloads. You run the nodes and etcd.
- **KrakenD.** What it is: a stateless gateway in Go configured by one
  declarative JSON file, built for aggregating several backends into one
  response, filtering fields, and shaping payloads. No database to run;
  the Community Edition is open source and an Enterprise Edition adds
  features. Changes ship as a new config and a redeploy.
- **Envoy Gateway.** What it is: a CNCF project that runs Envoy proxies on
  Kubernetes configured through the standard **Gateway API** (`Gateway`,
  `HTTPRoute`, `GRPCRoute`) plus policy resources for JWT, OIDC, API key
  auth, external authorization, rate limits, retries, and circuit
  breaking. You run the controller and the Envoy fleet in your cluster;
  global rate limits need Redis. Other Gateway API implementations
  include NGINX Gateway Fabric, Traefik, Kong, and Istio.

**Managed by a cloud provider:**

- **Amazon API Gateway.** What it is: a regional, fully managed gateway
  with three products. *REST APIs* have API keys, usage plans,
  per-client throttling, request validation, caching, AWS WAF, private
  endpoints, and edge-optimized endpoints. *HTTP APIs* are cheaper and
  simpler: JWT authorizers, Lambda and private ALB or NLB integrations,
  automatic deployments, but no API keys, WAF, or caching. *WebSocket
  APIs* hold connections and invoke backends per message. You manage
  routes and settings only. Limits that shape designs: a 29-second
  integration timeout for REST APIs (Regional and private APIs can
  request more), at most 30 seconds for HTTP APIs, and 10 MB payloads.
- **Azure API Management.** What it is: a full API management service
  with policies written in XML (`validate-jwt`, `rate-limit-by-key`,
  `quota-by-key`, `set-header`, `cache-lookup`), a developer portal,
  workspaces, and a self-hosted gateway container for hybrid setups.
  Tiers range from Consumption (serverless, billed per call) through
  Developer, Basic, Standard, and Premium (billed per unit) to the v2
  tiers (Basic v2, Standard v2, Premium v2).
- **Google Cloud API Gateway.** What it is: a managed gateway for
  serverless backends (Cloud Run, Cloud Run functions, App Engine)
  defined by an OpenAPI 2.0 document, with API keys and Google-signed
  tokens. Simple and cheap; few features beyond authentication and
  routing.
- **Apigee.** What it is: Google's full API management platform: API
  proxies with a large policy library, analytics, developer portals, and
  monetization. Apigee runs fully managed in Google Cloud, or as Apigee
  hybrid with the runtime in your own Kubernetes clusters.

**At the edge:**

- **Cloudflare.** What it is: API protection on a global anycast network.
  API Shield adds endpoint discovery, schema validation, JWT validation,
  mutual TLS with client certificates from a Cloudflare-managed CA
  (which any customer can use),
  volumetric-abuse and sequence detection, mostly as an Enterprise
  add-on; rate limiting rules and the WAF work on other plans; Workers
  let you write gateway logic in JavaScript at the edge. It usually sits
  in front of a regional gateway rather than replacing it.

Several vendors also sell **AI gateways** that apply the same pipeline
to calls to model providers: keys, per-team quotas counted in tokens,
caching, and fallbacks (Cloudflare AI Gateway, Kong AI Gateway, and the
Envoy AI Gateway project).

### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| Nginx, Caddy, Traefik | Reverse proxy with auth and limit modules | Servers, config, key store | Add instances | Compute only | Yes, open source | Already there, fast, simple | No consumer model, portal, or analytics | None |
| Kong Gateway | Plugin gateway on Nginx/OpenResty | Nodes, Postgres or Konnect | Add nodes | Free core; Enterprise licence or Konnect usage | Yes, open source | Large plugin set, VMs and Kubernetes | Key features Enterprise-only; open source line on 3.9.x | Medium |
| Tyk | Go gateway with keys and quotas built in | Nodes and Redis | Add nodes | Free gateway; licence or Tyk Cloud | Yes, open source | Batteries included | Redis required; dashboard is commercial | Medium |
| Apache APISIX | OpenResty gateway with etcd config | Nodes and etcd | Add nodes | Compute only | Yes, open source | Runtime config, no reloads | etcd to operate | Low |
| KrakenD | Stateless aggregating gateway | Nodes and a JSON file | Add nodes, no shared state | Free CE; Enterprise licence | Yes, open source | Aggregation, no database | Redeploy to change; lighter API management | Low |
| Envoy Gateway | Gateway API controller for Envoy | Cluster, controller, Redis for global limits | Pod autoscaling | Compute only | Yes, open source | Standard API, Envoy features | Kubernetes only | Low |
| AWS API Gateway | Managed regional gateway (REST, HTTP, WebSocket) | Routes and settings | Automatic within account quotas | Per request (REST costs more than HTTP), WebSocket per message and connection minute, REST cache per hour, data out | New-account credits or 12-month allowance | Serverless, IAM, Lambda, Cognito, WAF | 29 to 30 s timeouts, 10 MB, cost at very high volume | High |
| Azure API Management | Managed API management | Policies, products, portal | Units or automatic (Consumption) | Per call (Consumption) or per unit (other tiers) | Consumption includes the first 1 million operations | Full lifecycle, self-hosted gateway | Higher tiers costly; Developer has no SLA | High |
| Google Cloud API Gateway | Managed gateway for serverless | OpenAPI 2.0 config | Automatic | Per call plus data out | First 2 million calls a month | Cheap, simple | OpenAPI 2.0 only, few features | Medium |
| Apigee | Enterprise API management | API proxies, policies, products | Managed | Pay-as-you-go by calls plus environment hours, or subscription | 60-day evaluation | Analytics, monetization, portals | Most expensive and complex | High |
| Cloudflare | Edge protection and programmable edge | Rules, schemas, Worker code | Global edge | Plan plus add-ons; Workers per request | Workers and basic rate limiting yes; API Shield mostly Enterprise | Global, DDoS and WAF included | Advanced API features need Enterprise | Medium |

### Pricing models, from cheaper to more expensive

The pricing model matters more than any price, because it decides how
the bill grows:

1. **Open source on servers you already run** (Nginx or Traefik
   modules, Kong or Tyk open source, APISIX, KrakenD CE, Envoy Gateway):
   only compute, plus the time of whoever operates it. Cheapest at any
   volume if you have the people.
2. **Per-request serverless gateways at low volume** (Google Cloud API
   Gateway, AWS HTTP APIs, Azure API Management Consumption): close to
   free under their monthly allowances and linear afterwards. Unbeatable
   for side projects and spiky traffic.
3. **Feature-rich per-request products** (AWS REST APIs, plus cache
   hours if enabled): the same linear model at a higher rate per request.
4. **Always-on units** (Azure API Management Basic, Standard, and v2
   tiers; Kong or Tyk enterprise licences): a fixed monthly floor, then
   cheaper per request than serverless at sustained volume.
5. **Enterprise API management** (Apigee, Azure API Management Premium,
   Cloudflare API Shield): the highest floor, justified by portals,
   analytics, monetization, multi-region, and support.

Per-request pricing has a crossover with fixed capacity, exactly like
functions versus servers in
[running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md):
below it, managed per-request gateways cost less in total; far above it
(hundreds of millions of calls a month), self-hosted gateways or unit
pricing win on the bill.

### What you can use a gateway for

| Use case | Example |
|---|---|
| Public API with keys and plans | Partners get keys in a portal; the free plan allows 1,000 calls a day, the paid plan 100 per second |
| Token validation at the edge | The mobile app sends a JWT; the gateway checks it against the identity provider's JWKS and passes `x-user-id` |
| Rate limiting and abuse protection | `429` after 20 login attempts per minute per IP; 600 requests per minute per key |
| Routing and versioning | `/v1/` and `/v2/` go to different services; header `X-Api-Version: 2026-11-01` selects behavior |
| Strangler-fig migration | `/v1/tasks` moves from the monolith to a new service by changing one route |
| Aggregation (BFF) | `GET /v1/dashboard/{user}` merges the user and their tasks into one response |
| Protocol translation | JSON over HTTP outside, gRPC inside; gRPC-Web for browsers |
| Request validation | Bodies that fail the OpenAPI schema are rejected with `400` before they reach Node.js |
| Response caching | Public catalogue responses cached for 60 s at the gateway |
| Partner access with mTLS | Each hospital system or B2B partner presents its own client certificate |
| Multi-tenant SaaS routing | `acme.example.com` and `beta.example.com` route to the right tenant shard |
| Webhook ingress | One public endpoint for payment and Git webhooks with IP allow-lists and size limits, forwarded to internal handlers |
| AI and LLM traffic | Per-team keys and token quotas, caching, and provider failover for calls to model APIs |

## When to use and when not to use

Use a gateway when the API has consumers you do not control (partners,
public developers, several client apps), when the same checks would
otherwise repeat across many services, or when you need per-consumer
quotas and analytics. Use the reverse proxy you already have when one
app serves one frontend and authentication lives comfortably in the
app.

Avoid putting business logic in the gateway, stacking two gateways that
both authenticate and rate-limit, and routing large file transfers
through a gateway with payload limits (use presigned URLs to object
storage instead).

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | No separate gateway: Caddy, Nginx, or Traefik with auth in the app | Google Cloud API Gateway or AWS HTTP API in front of serverless code | Nothing extra to run or pay; the free allowances cover hobby traffic |
| Early startup | Your cloud's gateway (AWS HTTP API, Azure APIM Consumption or Standard v2, Google API Gateway) | Kong or Traefik on the Kubernetes cluster you already run | Managed JWT checks and throttling now; revisit when partners need keys and plans |
| Steady high traffic | Self-hosted Envoy Gateway, Kong, or APISIX on your own cluster | Azure API Management v2 units or Kong Enterprise | Per-request pricing dominates at billions of calls; fixed capacity is cheaper if you can operate it |
| Spiky traffic | AWS API Gateway or Google Cloud API Gateway | Azure API Management Consumption | Scales per request with nothing to pre-provision; you pay only for the spikes |
| Global audience | Cloudflare (WAF, rate limiting rules, API Shield, Workers) in front of a regional gateway | CloudFront in front of API Gateway (edge-optimized REST endpoints use it) | Abuse is stopped near users; the API stays in one region with its data |
| Compliance-heavy (health, finance) | AWS API Gateway (on AWS's HIPAA-eligible services list, under a BAA) or a self-hosted gateway inside your VPC | Azure API Management Premium or Premium v2 with virtual network deployment | Contracts, private networking, audit logs, and keys in your own account |
| Heavy egress or large files | Keep files out of the gateway: presigned URLs to object storage plus a CDN; the gateway handles metadata only | A self-hosted Nginx or Envoy gateway that streams bodies | Managed gateways cap payloads (10 MB on AWS) and charge per request and byte |
| Team with no ops people | AWS HTTP API, Azure APIM Standard v2, or Google API Gateway | Cloudflare Workers as a programmable edge gateway | Patching, scaling, and availability are the provider's job |

![Diagram: a decision tree. If you only need TLS, routing, a few auth checks, and simple rate limits in front of one or two apps, use the reverse proxy you already run, such as Nginx, Caddy, or Traefik middlewares. Otherwise, if you sell or share APIs with outside developers and need keys, plans, a portal, and analytics, use API management such as Azure APIM, Apigee, Kong Konnect, or AWS REST APIs. Otherwise, if the backends are serverless or containers on one cloud, use that cloud's gateway: an AWS HTTP API, Google API Gateway, or Azure APIM. Otherwise, if you run Kubernetes and want the Gateway API, use Envoy Gateway, NGINX Gateway Fabric, Traefik, or Kong. Otherwise, if one client call needs data from several services, use KrakenD or a backend-for-frontend. Otherwise, run a self-hosted open-source gateway such as Kong, Tyk, or Apache APISIX. Any choice can sit behind a CDN with a WAF such as Cloudflare or CloudFront.](api-gateway-decision-tree.svg)

## Practical examples

### A light gateway with plain Nginx

API keys are checked by a small auth service through `auth_request`,
requests are limited per key and per IP, and the identity header the
backend trusts is always set by Nginx:

```nginx
# /etc/nginx/conf.d/taskflow-gateway.conf: per-key limits and external auth with plain nginx
limit_req_zone $http_x_api_key      zone=per_key:10m rate=10r/s;   # empty keys are not counted
limit_req_zone $binary_remote_addr  zone=per_ip:10m  rate=20r/s;   # so also limit per address

upstream taskflow_api  { server 127.0.0.1:3001; server 127.0.0.1:3002; }
upstream taskflow_auth { server 127.0.0.1:3900; }

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location /v1/ {
        limit_req zone=per_key burst=20 nodelay;
        limit_req zone=per_ip  burst=40 nodelay;
        limit_req_status 429;

        auth_request     /_auth;                               # 2xx allows, 401/403 deny
        auth_request_set $client_id $upstream_http_x_client_id;

        proxy_pass http://taskflow_api;
        proxy_set_header Host            $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Client-Id     $client_id;           # overwrites anything the caller sent
        proxy_set_header X-Api-Key       "";                   # the app never sees the raw key
    }

    location = /_auth {
        internal;
        proxy_pass http://taskflow_auth/verify;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
        proxy_set_header X-Api-Key      $http_x_api_key;
        proxy_set_header X-Original-URI $request_uri;
    }
}
```

`limit_req` runs in an earlier request phase than `auth_request`, so the
limit is keyed on the presented key rather than the verified client ID;
an attacker inventing keys is caught by the per-IP limit. Counters are
per Nginx instance, which is fine for abuse protection and wrong for
paid quotas.

### Kong in DB-less mode

```yaml
# kong.yml: declarative configuration for Kong Gateway 3.x in DB-less mode
_format_version: "3.0"

services:
  - name: taskflow-api
    url: http://taskflow-api.internal:3000
    routes:
      - name: tasks-v1
        paths: ["/v1/tasks"]
        strip_path: false
    plugins:
      - name: key-auth
        config:
          key_names: ["x-api-key"]
          hide_credentials: true     # do not forward the key to the service
      - name: rate-limiting
        config:
          minute: 600
          policy: local              # per node; use redis for limits customers pay for
          limit_by: consumer

consumers:
  - username: partner-a
    keyauth_credentials:
      - key: "<partner-a-api-key>"
```

Kong adds headers such as `X-Consumer-Username` for the upstream, which
the service can trust only because nothing else can reach it.

### Envoy Gateway with the Kubernetes Gateway API

```yaml
# taskflow-gateway.yaml: a Gateway, a route, JWT validation, and a shared per-user rate limit
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: taskflow
  namespace: taskflow
spec:
  gatewayClassName: eg                  # the GatewayClass created when Envoy Gateway was installed
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: api.example.com
      tls:
        mode: Terminate
        certificateRefs:
          - name: api-example-com-tls
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: taskflow-api
  namespace: taskflow
spec:
  parentRefs:
    - name: taskflow
  hostnames: ["api.example.com"]
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /v1/
      backendRefs:
        - name: taskflow-api
          port: 3000
---
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: SecurityPolicy
metadata:
  name: taskflow-jwt
  namespace: taskflow
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: taskflow-api
  jwt:
    providers:
      - name: taskflow-auth
        issuer: https://auth.example.com/
        audiences: ["taskflow-api"]
        remoteJWKS:
          uri: https://auth.example.com/.well-known/jwks.json
        claimToHeaders:
          - header: x-user-id
            claim: sub
---
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: BackendTrafficPolicy
metadata:
  name: taskflow-rate-limit
  namespace: taskflow
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: taskflow-api
  rateLimit:
    global:                             # shared counters: needs Redis configured for Envoy Gateway
      rules:
        - clientSelectors:
            - headers:
                - name: x-user-id
                  type: Distinct        # one bucket per user
          limit:
            requests: 600
            unit: Minute
```

Because the JWT filter runs before the rate limit, the `x-user-id`
header the limit is keyed on comes from a verified token, not from the
client.

### AWS API Gateway HTTP API with a JWT authorizer (Terraform)

```hcl
# apigw.tf: an HTTP API in front of TaskFlow's internal ALB, with a JWT authorizer and throttling
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

variable "private_subnet_ids" {
  type = list(string)
}

variable "vpc_link_security_group_id" {
  type = string
}

variable "internal_alb_listener_arn" {
  type        = string
  description = "HTTP listener of the internal ALB in front of the TaskFlow API tasks"
}

resource "aws_apigatewayv2_api" "taskflow" {
  name          = "taskflow-public-api"
  protocol_type = "HTTP"
}

# Private connection from API Gateway into the VPC
resource "aws_apigatewayv2_vpc_link" "taskflow" {
  name               = "taskflow-vpc-link"
  subnet_ids         = var.private_subnet_ids
  security_group_ids = [var.vpc_link_security_group_id]
}

# Validate tokens at the edge: signature (from the issuer's JWKS), issuer, audience, expiry
resource "aws_apigatewayv2_authorizer" "jwt" {
  api_id           = aws_apigatewayv2_api.taskflow.id
  name             = "taskflow-jwt"
  authorizer_type  = "JWT"
  identity_sources = ["$request.header.Authorization"]

  jwt_configuration {
    issuer   = "https://auth.example.com/"
    audience = ["taskflow-api"]
  }
}

resource "aws_apigatewayv2_integration" "taskflow" {
  api_id               = aws_apigatewayv2_api.taskflow.id
  integration_type     = "HTTP_PROXY"
  integration_method   = "ANY"
  integration_uri      = var.internal_alb_listener_arn
  connection_type      = "VPC_LINK"
  connection_id        = aws_apigatewayv2_vpc_link.taskflow.id
  timeout_milliseconds = 29000 # HTTP APIs allow at most 30 seconds
}

resource "aws_apigatewayv2_route" "v1" {
  api_id             = aws_apigatewayv2_api.taskflow.id
  route_key          = "ANY /v1/{proxy+}"
  target             = "integrations/${aws_apigatewayv2_integration.taskflow.id}"
  authorization_type = "JWT"
  authorizer_id      = aws_apigatewayv2_authorizer.jwt.id
}

resource "aws_apigatewayv2_stage" "default" {
  api_id      = aws_apigatewayv2_api.taskflow.id
  name        = "$default"
  auto_deploy = true

  default_route_settings {
    throttling_rate_limit  = 100 # steady requests per second for the whole stage
    throttling_burst_limit = 200 # token bucket size
  }
}

output "invoke_url" {
  value = aws_apigatewayv2_stage.default.invoke_url
}
```

This configuration passes `terraform validate` with Terraform 1.17 and
the AWS provider 6.x. HTTP API throttling applies to the stage or route
as a whole; per-client limits need REST APIs with usage plans, or a
shared counter in another gateway.

### Aggregation with KrakenD

The whole gateway is one file, `krakend.json` (JSON has no comments, so
the explanation follows the block):

```json
{
  "$schema": "https://www.krakend.io/schema/krakend.json",
  "version": 3,
  "timeout": "3s",
  "endpoints": [
    {
      "endpoint": "/v1/dashboard/{user}",
      "method": "GET",
      "backend": [
        {
          "host": ["http://users.internal:3000"],
          "url_pattern": "/users/{user}",
          "group": "user"
        },
        {
          "host": ["http://taskflow-api.internal:3000"],
          "url_pattern": "/tasks?owner={user}",
          "is_collection": true,
          "mapping": { "collection": "tasks" }
        }
      ]
    }
  ]
}
```

KrakenD calls both services in parallel and returns one object:
`{"user": {...}, "tasks": [...]}`. `group` nests a backend's fields
under a key so two `id` fields cannot collide, `is_collection` tells
KrakenD the tasks backend returns an array, and `mapping` renames the
default `collection` key. If one backend fails, KrakenD still returns the
other part and sets `X-KrakenD-Completed: false`.

### The backend side: trust identity headers only from the gateway

```js
// src/gateway-identity.js: accept gateway-set identity headers only from the gateway's network
import express from "express";
import proxyaddr from "proxy-addr";

const fromGateway = proxyaddr.compile(["10.0.8.0/24"]); // the gateway subnet

export function gatewayIdentity(req, res, next) {
  if (!fromGateway(req.socket.remoteAddress, 0)) {
    return res.status(403).json({ error: "requests must come through the API gateway" });
  }
  const userId = req.get("x-user-id");
  if (!userId) return res.status(401).json({ error: "missing identity" });
  req.user = { id: userId };
  next();
}

export const app = express();
app.use("/v1", gatewayIdentity);
```

Network rules (security groups, Kubernetes network policies) should
enforce the same thing; the middleware is the second lock. With a
service mesh, mTLS identities replace the subnet check.

## Best practices

- Keep the gateway thin: authentication, coarse authorization, limits,
  routing, and observability; business rules stay in services.
- Order the pipeline cheapest first: route match, authentication, then
  rate limits keyed on a verified identity.
- Strip client-supplied copies of every header the gateway sets for
  backends (`x-user-id`, `x-consumer-*`), and make backends reachable
  only through the gateway.
- Use shared counters for limits customers pay for, local counters for
  abuse protection, and decide fail-open or fail-closed in advance.
- Return `429` with `Retry-After`, and `401` versus `403` correctly, so
  clients can react.
- Treat gateway configuration as code: declarative files or Gateway API
  resources in Git, reviewed and deployed like services.
- Version APIs in the path or a header from day one, and route versions
  at the gateway.
- Do not proxy large uploads and downloads through payload-limited
  gateways; issue presigned URLs.
- Run the gateway in at least two zones; it is the front door for every
  API call.

## In production

- **Customers exceed their rate limits by about the number of gateway
  nodes.** *Detect:* billing or analytics shows 4x the plan after
  scaling to 4 nodes. *Cause:* local counters per node. *Fix:* shared
  counters (Redis policy, global rate limit service), or consistent
  hashing on the key in front of the gateway.
- **A user can act as anyone by sending `x-user-id`.**
  *Detect:* audit logs show identities that never authenticated.
  *Cause:* the backend trusts a header the gateway sets but does not
  strip, or the backend is reachable around the gateway. *Fix:* the
  gateway overwrites or removes the header on every request; network
  rules allow only the gateway to reach the backend.
- **Every request fails with `401` after the identity provider rotates
  keys.** *Detect:* sudden 401s with valid tokens; the token's `kid` is
  unknown to the gateway. *Cause:* a JWKS cache that never refreshes, or
  a static key list. *Fix:* fetch the JWKS by URL with a refresh
  interval and refetch on an unknown `kid`.
- **Long reports fail at exactly 29 or 30 seconds.**
  *Detect:* `504` from API Gateway with the backend still working.
  *Cause:* the managed gateway's integration timeout. *Fix:* return
  `202 Accepted` with a job ID and let clients poll or receive a webhook.
- **Gateway latency spikes when the rate-limit store is slow.**
  *Detect:* gateway p99 tracks Redis latency. *Cause:* a synchronous
  counter round trip on every request. *Fix:* keep Redis in the same
  zone, use connection pooling, and allow slightly stale counters
  (asynchronous sync) where exactness is not required.
- **The gateway bill grows faster than traffic.**
  *Detect:* per-request charges dominate the monthly invoice. *Cause:*
  chatty clients, health checks, or polling through a per-request
  gateway. *Fix:* cache, batch, move polling to SSE or WebSockets, and
  re-run the crossover against self-hosted capacity.

## Important terminology

- **API gateway:** A reverse proxy that handles API consumers,
  authentication, limits, transformations, and analytics.
- **Edge proxy:** Any proxy at the boundary with the internet (CDN, WAF,
  load balancer, gateway).
- **Consumer:** The gateway's record of an application or customer that
  calls the API.
- **API key:** A long-lived secret that identifies an application.
- **JWKS:** A JSON Web Key Set, the public keys used to verify JWT
  signatures.
- **Token bucket:** A rate-limiting algorithm with a capacity (burst) and
  a refill rate.
- **Quota:** A limit over a long period, such as calls per month.
- **Usage plan / product:** A bundle of APIs, limits, and quotas that
  consumers subscribe to.
- **External authorization:** Delegating the allow or deny decision to
  your own service.
- **Gateway API:** The Kubernetes standard for describing gateways and
  routes, the successor to Ingress.
- **Aggregation / BFF:** Combining several backend calls into one
  response for a client.
- **North-south / east-west:** Traffic into the system versus traffic
  between services.

## Common mistakes and misconceptions

- Treating the gateway as the only security layer; services must still
  authorize what a user may do.
- Keying rate limits on an unverified header or the raw IP behind a
  proxy.
- Trusting local counters for paid quotas.
- Building business workflows in gateway policies or templates.
- Running a mesh, a gateway, and an ingress controller that all
  authenticate and all retry, multiplying latency and retries.
- Choosing Apigee or APIM Premium for a single internal API, or a plain
  Nginx for a public developer program.
- Sending files through a gateway with a 10 MB payload limit.
- Starting new Kubernetes clusters on the retired ingress-nginx
  controller instead of a Gateway API implementation.

## Revision questions

1. What does an API gateway know about a request that a reverse proxy
   does not?
2. Walk through the pipeline stages and the status code each one returns
   when it rejects a request.
3. A plan allows 1,200 requests per minute per key. The gateway runs 6
   nodes with local counters behind round robin. What can a client
   actually get, and what are two fixes? (Up to 6 x 1,200 = 7,200 per
   minute; shared counters, or consistent hashing on the key.)
4. With a token bucket of burst 50 and rate 5 per second, how many
   requests succeed if a client sends 200 at once and then nothing for
   10 seconds? (50 immediately; 50 tokens refill over 10 seconds.)
5. Compare AWS REST APIs and HTTP APIs and give a case for each.
6. Why must a backend that trusts `x-user-id` from the gateway also be
   unreachable except through it?
7. When is a service mesh the right tool instead of a gateway, and when
   do you need both?
8. A startup has 20 million calls a month on AWS today and expects 2
   billion in two years. How should its gateway choice change, and why?

## Further learning

- [AWS: Choose between REST APIs and HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [Azure API Management: feature comparison of tiers](https://learn.microsoft.com/en-us/azure/api-management/api-management-features)
- [Google Cloud: What is Apigee?](https://docs.cloud.google.com/apigee/docs/api-platform/get-started/what-apigee)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
- [Envoy Gateway documentation](https://gateway.envoyproxy.io/)
- [Kong Gateway documentation](https://developer.konghq.com/gateway/)
- [KrakenD documentation](https://www.krakend.io/docs/overview/)
- [Cloudflare API Shield](https://developers.cloudflare.com/api-shield/)
- Next: [debugging proxy chains](debugging-proxy-chains.md). Back to the [reverse proxy overview](../reverse-proxy.md).
