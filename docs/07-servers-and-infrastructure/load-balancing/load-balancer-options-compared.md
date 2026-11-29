# Load Balancer Options Compared

A load balancer can be software you run on your own servers (HAProxy,
Nginx, Envoy, Traefik, Caddy, Linux IPVS), a managed regional service from
a cloud (AWS Application and Network Load Balancers, Azure Load Balancer
and Application Gateway, Google Cloud Load Balancing, and the load
balancers of DigitalOcean, Hetzner, Akamai, Vultr, OVHcloud, Scaleway, and
Oracle Cloud), a global edge service (Cloudflare Load Balancing, Azure
Front Door, Google's global external Application Load Balancer, AWS Global
Accelerator), DNS-based steering, or an enterprise application delivery
controller (ADC) such as F5 BIG-IP or NetScaler.

This lesson explains what each option is underneath, what you manage and
what the provider manages, what each is used for, how each is priced
(relatively, not in currency), and which to pick for common situations.
How these products balance internally is covered in
[load balancing algorithms](load-balancing-algorithms.md) and
[layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md); global
DNS and anycast routing is covered in
[global traffic management](../../08-devops-and-deployment/load-balancing-and-multi-server/global-traffic-management.md).

## Why it matters

The product decides which protocols you can serve, how failover feels,
how the bill grows, and who gets paged. An HTTP-only balancer cannot carry
MQTT or a database protocol; a TCP balancer cannot spread one gRPC
connection's calls; a budget provider's balancer may lack a WAF or
path-based routing; a hardware ADC brings licenses, support contracts,
and appliances to patch. Choosing late is expensive, because DNS records,
certificates, health checks, firewall rules, and infrastructure code all
grow around the balancer you picked first.

The options also retire and appear. In the last two years Azure retired
the Basic Load Balancer (September 30, 2025) and Application Gateway v1
(April 28, 2026) and announced Front Door (classic)'s retirement for
March 31, 2027; the Kubernetes community retired Ingress NGINX in March
2026; F5 refocused on BIG-IP TMOS; and AWS launched ELB for Envoy in
November 2026.

## Real-world usage

- **AWS.** The announcement
  [Elastic Load Balancing for Envoy is now generally available](https://aws.amazon.com/about-aws/whats-new/2026/11/elastic-load-balancing-for-envoy-generally-available/)
  (November 25, 2026) describes a new ELB type that "runs open-source
  Envoy proxies" on dedicated instances, where customers bring their
  existing Envoy configurations, extensions, and control planes and AWS
  handles upgrades, patching, and capacity.
- **Kubernetes.** The post
  [Ingress NGINX Retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
  announced that maintenance would halt in March 2026, after which there
  are "no further releases, no bugfixes, and no updates to resolve any
  security vulnerabilities"; the community points users to Gateway API
  implementations.
- **Microsoft.** The Azure Architecture Center guide
  [Load balancing options](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview)
  sorts Azure's services along two axes, global or regional and HTTP(S) or
  not, and gives a decision tree from "web application?" to Front Door,
  Application Gateway, or Load Balancer.
- **Stack Overflow.** Nick Craver's
  [Stack Overflow: The Architecture, 2016 edition](https://nickcraver.com/blog/2016/02/17/stack-overflow-the-architecture-2016-edition/)
  lists four HAProxy load balancers in front of the site's web tier: a
  small, well-run software tier on owned hardware.

**Popular tools and providers:** HAProxy, Nginx and NGINX Plus, Envoy and
Envoy Gateway, Traefik, Caddy, Linux IPVS and keepalived, Cilium, MetalLB;
AWS ALB, NLB, Gateway Load Balancer, ELB for Envoy, and Global
Accelerator; Azure Load Balancer, Application Gateway, and Front Door;
Google Cloud Load Balancing; Oracle Cloud Load Balancer and Network Load
Balancer; DigitalOcean, Hetzner, Akamai, Vultr, OVHcloud, and Scaleway load
balancers; Cloudflare Load Balancing; F5 BIG-IP; NetScaler.

## How it works

### The landscape

![Diagram: a grid with rows for layer 7, layer 4, and layer 3 plus DNS, and columns for software you run, regional cloud services, global edge and DNS services, and hardware ADCs; layer 7 lists HAProxy, Nginx, Envoy, Traefik, Caddy, and Gateway API controllers, then AWS ALB and ELB for Envoy, Azure Application Gateway, Google Application Load Balancers, and budget cloud balancers, then Cloudflare Load Balancing, Azure Front Door, and Google's global Application Load Balancer, then F5 BIG-IP and NetScaler; layer 4 lists HAProxy in TCP mode, Nginx stream, IPVS, Cilium, and MetalLB, then AWS NLB, Azure Load Balancer, Google Network Load Balancers, and the OCI Network Load Balancer, then Global Accelerator and Cloudflare Spectrum, then F5, NetScaler, A10, and Kemp; layer 3 and DNS lists keepalived and BGP anycast, AWS and Azure gateway load balancers, DNS steering services, and GSLB modules; a bottom row says what you manage in each column.](load-balancer-landscape.svg)

Every option sits somewhere on two axes: the **layer** it works at (which
decides protocols and features) and **who runs it** (which decides
operations and cost). Most production paths combine two: Cloudflare or
Front Door in front of a regional ALB, an NLB in front of a fleet of
Envoy or HAProxy proxies, or a DNS policy choosing between regional
balancers.

### What you pay for

Prices change; the models change less. From cheaper to more expensive for
a typical small-to-medium service:

1. **Software on servers you already run** (Nginx, HAProxy, or Caddy on the
   application VM, or a small pair of VMs): no license, but you pay in
   people time, and a single VM is a single point of failure. Oracle
   Cloud's Always Free tier includes a load balancer limited to 10 Mbps.
2. **Budget clouds' managed balancers** (Hetzner, DigitalOcean, Akamai,
   Vultr, Scaleway, OVHcloud): a flat price per balancer size or node,
   often with traffic included (Hetzner includes terabytes per balancer).
3. **Hyperscaler layer 4** (AWS NLB, Azure Load Balancer, Google passthrough
   Network Load Balancer): an hourly charge plus a small usage charge for
   connections, flows, or processed bytes.
4. **Hyperscaler layer 7** (AWS ALB, Azure Application Gateway, Google
   Application Load Balancer): an hourly charge plus capacity units that
   meter the busiest of new connections, active connections, bytes, and
   rule evaluations; a WAF is billed on top.
5. **ELB for Envoy**: an hourly charge plus capacity units whose dimensions
   include the vCPU and memory your Envoy filters consume, so heavy
   WebAssembly or Lua filters cost more.
6. **Global edge layer 7** (Azure Front Door, Cloudflare Load Balancing on
   top of a Cloudflare plan, AWS Global Accelerator): base fees plus
   per-request or per-gigabyte charges, plus edge features.
7. **Enterprise ADCs** (F5, NetScaler): hardware or virtual edition
   licenses or subscriptions, support contracts, and an HA pair, so at
   least two of everything.

Two cost drivers matter more than the balancer's own line on the bill:
**data transfer out** of a hyperscaler (often larger than the balancer
itself for media or downloads, while budget providers include generous
traffic), and **one balancer per environment or service** (ten small
target groups behind one ALB cost far less than ten ALBs).

### Software you run

**HAProxy.** A single-purpose, event-driven proxy for TCP and HTTP (HTTP/1.1,
HTTP/2, HTTP/3), written in C, known for performance, detailed logs and
statistics, and a runtime API for draining servers and changing weights
without reloads. The open source edition's long-term support line is
3.4; HAProxy Technologies sells HAProxy Enterprise, the HAProxy Fusion
control plane, and HAProxy ALOHA appliances. *You manage:* the VMs, high
availability (keepalived or a cloud L4 in front), certificates, upgrades.
*Use it for:* self-hosted L4 and L7 balancing, TLS termination, SNI
routing, rate limiting with stick tables, and as the L7 tier behind a
cloud NLB.

**Nginx.** A web server that also proxies and balances HTTP (`http` module)
and TCP or UDP (`stream` module). Open source Nginx (1.30 stable, 1.31
mainline as of November 2026) recently gained former NGINX Plus features
(`resolve`, `sticky`, `drain`, `least_time`); F5's commercial NGINX Plus
adds active health checks, slow start, and an API for live changes.
*Use it for:* a balancer that also serves static files and caches, small
self-hosted fleets, and the reverse proxy on each app server (see
[Nginx](../nginx.md)).

**Envoy.** A C++ proxy built for dynamic, API-driven configuration (xDS),
used as the data plane of service meshes, API gateways, Google Cloud's
Application Load Balancers, and Envoy Gateway (a Gateway API
implementation). It offers per-request balancing, outlier detection,
retries, circuit breaking, and rich metrics. *You manage:* a control plane
or static configuration, and the proxies. *Use it for:* Kubernetes ingress
via Gateway API, service-to-service traffic, and gateways that need
custom filters.

**Traefik and Caddy.** Traefik Proxy discovers backends from Docker,
Kubernetes, and other providers and offers `wrr`, `p2c`, `hrw`, and
`leasttime`; Traefik Labs sells Traefik Hub on top. Caddy obtains and
renews certificates automatically and balances with policies from
`random` to `cookie`. *Use them for:* small teams that want configuration
from container labels or one short file.

**Linux IPVS, keepalived, Cilium, and MetalLB.** IPVS balances TCP and UDP
in the kernel (NAT, direct routing, tunnels), keepalived adds health
checks and a floating IP with VRRP, Cilium replaces kube-proxy with eBPF,
and MetalLB gives Kubernetes `LoadBalancer` Services an address on bare
metal by announcing it over ARP/NDP or BGP. *Use them for:* on-premises
and bare-metal clusters with no cloud balancer.

### AWS

- **Application Load Balancer (ALB):** regional L7 for HTTP/1.1, HTTP/2,
  gRPC, and WebSockets, with host, path, header, and query rules,
  weighted target groups, authentication actions, mutual TLS, and AWS WAF.
  Algorithms: round robin, least outstanding requests, weighted random.
  *Use it for:* public and internal HTTP APIs and websites on EC2, ECS,
  EKS, or Lambda targets.
- **Network Load Balancer (NLB):** regional L4 for TCP, UDP, TLS, QUIC, and
  combinations, with a static IP per zone (or Elastic IPs), client IP
  preservation, PROXY protocol v2, and PrivateLink endpoint services.
  *Use it for:* non-HTTP protocols, static IPs for allowlists, very high
  connection counts, TLS passthrough, and fronting an L7 proxy fleet.
- **Gateway Load Balancer (GWLB):** L3 insertion of firewall and inspection
  appliances using GENEVE. *Use it for:* centralized third-party firewalls.
- **ELB for Envoy:** a new ELB type (generally available November 25,
  2026, in 14 Regions at launch) that runs your own Envoy configuration on
  AWS-managed, Nitro-isolated instances, with WebAssembly, Lua, and
  external processing, ACM and AWS WAF integration, and an Envoy Gateway
  provider for Kubernetes. AWS's FAQ suggests it "when you need Envoy's
  full feature set" and ALB or NLB for standard load balancing.
- **Classic Load Balancer:** the previous generation; new work belongs on
  ALB or NLB.
- **Global Accelerator:** two static anycast IPs at AWS edge locations in
  front of regional endpoints, for fast failover of TCP and UDP.

AWS lists Elastic Load Balancing as a HIPAA eligible service under its
Business Associate Addendum.

### Microsoft Azure

- **Azure Load Balancer (Standard):** regional (or cross-region, which
  Microsoft now calls the Global load balancer) L4 for
  all TCP and UDP, zone-redundant, with five-tuple hashing or client IP
  persistence and HA ports on internal balancers. The Basic SKU was
  retired on September 30, 2025.
- **Gateway Load Balancer:** chains network virtual appliances in front of
  a Standard Load Balancer.
- **Application Gateway v2:** regional L7 with TLS offload, path routing,
  autoscaling, and the WAF_v2 SKU; it can also proxy TCP and TLS at L4.
  v1 was retired on April 28, 2026.
- **Application Gateway for Containers:** L7 load balancing for
  Kubernetes workloads, configured with Gateway API or Ingress.
- **Azure Front Door (Standard and Premium):** a global L7 entry point with
  CDN caching, WAF, and latency-, priority-, or weight-based origin
  routing. Front Door (classic) retires on March 31, 2027.
- **Traffic Manager:** DNS-based global steering for any protocol.

### Google Cloud

Google Cloud Load Balancing comes in three families. **Application Load
Balancers** (global external, classic, regional external, cross-region
internal, regional internal) are Envoy-based proxies; the global external
one serves one anycast IP from Google Front Ends. **Proxy Network Load
Balancers** terminate TCP (optionally TLS) globally or regionally.
**Passthrough Network Load Balancers** forward packets without proxying:
external ones run on Maglev, internal ones on the Andromeda virtualization
stack, and a global external passthrough version is in Preview. Backend
services choose a locality policy (`ROUND_ROBIN` by default,
`LEAST_REQUEST`, `RING_HASH`, `MAGLEV`, `WEIGHTED_ROUND_ROBIN`, and
others), and global ones spill over to the next region when one is full.
Google lists Cloud Load Balancing among the services covered by its
HIPAA Business Associate Agreement. *Use it for:* one global IP for a
multi-region web service, and Maglev-based L4 for UDP or TCP at scale.

### Oracle Cloud

Oracle Cloud Infrastructure offers a **Flexible Load Balancer** (L7 and
L4 proxy with a bandwidth shape you choose) and a **Flexible Network Load
Balancer** (L3/L4 passthrough that preserves client addresses). The
Always Free tier includes a small load balancer limited to 10 Mbps,
enough for a side project or a test environment.

### Developer and budget clouds

| Provider | Product | Layers and features | Algorithms |
|---|---|---|---|
| DigitalOcean | Load Balancers: regional and global | HTTP, HTTPS, HTTP/2, HTTP/3 (entry only), TCP, UDP; Let's Encrypt certificates; PROXY protocol v1 on regional HTTP balancers; global balancers add CDN caching | DigitalOcean's own even-spreading method |
| Hetzner | Load Balancer LB11, LB21, LB31 (more services, targets, and certificates per size) | TCP, HTTP, HTTPS, TLS termination or passthrough, PROXY protocol, private networks, dedicated root servers as targets | Round robin, least connections |
| Akamai (Linode) | NodeBalancers | TCP, HTTP, HTTPS; UDP in beta on Premium NodeBalancers | Round robin, least connections, source (ring hash for UDP) |
| Vultr | Load Balancer | HTTP, HTTPS, TCP; `X-Forwarded-For` by default; PROXY protocol toggle | Round robin, least connections |
| OVHcloud | Public Cloud Load Balancer, sizes S, M, L, and XL, resizable in place | L4 and L7 listeners | Configurable per pool |
| Scaleway | Load Balancer | TCP and HTTP frontends and backends | `roundrobin` (default), `leastconn`, `first` |

They are managed (the provider runs redundant nodes) and priced flat, but
offer fewer features than hyperscalers: few or no WAF options, simpler
routing rules, and fewer compliance attestations. *Use them for:* side
projects, startups, and steady workloads on the same provider's VMs.

### Edge and DNS-based options

**Cloudflare Load Balancing** is an add-on to a Cloudflare plan. In
proxied mode it balances each HTTP request at Cloudflare's edge across
pools of origins with steering policies (failover order, weights,
latency, geography, proximity, least outstanding requests); in DNS-only
mode it answers DNS queries with healthy origins. Monitors probe from
several data centers, Private Network Load Balancing reaches private IPs
through Cloudflare Tunnel, and Spectrum extends balancing to TCP and UDP.
**AWS Global Accelerator**, **Azure Front Door**, and Google's **global
external Application Load Balancer** play the same role on their clouds.
**DNS steering** (Route 53 routing policies, Azure Traffic Manager, Google
Cloud DNS routing policies) is the cheapest global layer and works for any
protocol, but fails over only as fast as caches expire; see
[global traffic management](../../08-devops-and-deployment/load-balancing-and-multi-server/global-traffic-management.md).

### Hardware and enterprise ADCs

**F5 BIG-IP** runs the TMOS software suite on F5 hardware or as Virtual
Edition VMs in clouds, with Local Traffic Manager for L4 and L7 balancing,
iRules (Tcl scripts on traffic events), and optional WAF, DNS, and access
modules. F5 discontinued BIG-IP Next for its hardware and Virtual Edition
(BIG-IP Next for Kubernetes continues) and released BIG-IP v21.0 as the
start of a series that brings those planned capabilities to TMOS. **NetScaler ADC** (owned by Cloud Software Group,
formerly sold as Citrix ADC) ships as MPX and SDX hardware, VPX virtual
appliances, CPX containers, and BLX on bare-metal Linux, with the 14.1
release line current in 2026. A10 Thunder ADC, Progress Kemp LoadMaster,
and VMware Avi Load Balancer compete in the same space. *Use them for:*
on-premises data centers, regulated industries with existing appliance
skills, and complex traffic policies that justify licenses and support
contracts. Newer cloud-native systems rarely start here.

### Kubernetes

A `Service` of `type: LoadBalancer` asks the cloud controller (or the
AWS Load Balancer Controller) for an L4 balancer; MetalLB does the same on
bare metal. HTTP routing belongs to an ingress or, increasingly, a
**Gateway API** implementation such as Envoy Gateway, Istio, Cilium,
Traefik, HAProxy, or Azure Application Gateway for Containers. Ingress
NGINX is retired; migrate to a maintained controller.

### Options table

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| HAProxy | Software L4/L7 proxy | VMs, HA, certs, upgrades | Add nodes; L4 or DNS in front | Free open source; paid Enterprise | Yes (open source) | Fast, detailed metrics, runtime API | All operations are yours | None |
| Nginx / NGINX Plus | Web server and L4/L7 proxy | Same as HAProxy | Same | Free; Plus by subscription | Yes (open source) | Also serves and caches | Some features Plus-only | None |
| Envoy / Envoy Gateway | Dynamic L4/L7 proxy | Proxies and control plane | Add proxies | Free open source | Yes | xDS, filters, mesh-ready | Complex configuration | Low |
| Traefik / Caddy | Auto-configuring proxies | Containers, certs automated | Add replicas | Free; paid tiers | Yes | Easiest setup | Fewer advanced controls | Low |
| AWS ALB | Managed regional L7 | Rules, targets, certificates | Automatic | Hourly + LCUs | Credits for new accounts | Deep AWS integration, WAF | HTTP only; per-ALB fees add up | Medium |
| AWS NLB | Managed regional L4 | Listeners, targets | Automatic, millions of flows | Hourly + NLCUs | Credits for new accounts | Static IPs, any TCP/UDP, QUIC | No HTTP features | Medium |
| ELB for Envoy | Managed Envoy on AWS | Envoy configuration and filters | Automatic | Hourly + LCUs incl. compute | Credits for new accounts | Full Envoy, no proxy fleet to run | New; 14 Regions at launch | Medium |
| Azure Load Balancer | Managed regional or cross-region L4 | Rules, pools, probes | Automatic | Rules and data processed | Account credit | Zone-redundant, HA ports | No HTTP features | Medium |
| Azure Application Gateway v2 | Managed regional L7 (+ L4 proxy) | Listeners, rules, WAF | Autoscaling instances | Fixed + capacity units | Account credit | WAF_v2, path routing | Slower changes, regional | Medium |
| Azure Front Door | Global L7 edge and CDN | Routes, origins, WAF | Global | Base + requests + data | Account credit | Global failover, caching | Azure-specific config | Medium to high |
| Google Application LB | Envoy-based L7, global or regional | Backend services, URL maps | Automatic, global anycast | Forwarding rules + data processed | Trial credit | One global IP, spillover | Many variants to learn | Medium |
| Google Network LBs | Proxy or passthrough L4 | Backend services | Automatic | Forwarding rules + data | Trial credit | Maglev scale, UDP | Fewer L7 features | Medium |
| OCI LB / NLB | Managed L7 and L4 | Listeners, backends | Bandwidth shapes | Shape-based | Always Free 10 Mbps LB | Generous free tier | Smaller ecosystem | Medium |
| Budget cloud LBs | Managed regional L4/L7 | Rules, targets | Bigger size or more nodes | Flat per size or node | No | Simple, predictable, traffic included | Few features, no WAF | Low |
| Cloudflare Load Balancing | Edge L7 or DNS steering | Pools, monitors, policies | Global | Add-on to a plan | No | Global, multi-cloud, private origins | Requires Cloudflare in path | Medium |
| F5 BIG-IP / NetScaler | Enterprise ADC | Appliances, licenses, HA pairs | Bigger appliances or more VMs | Licenses + support | No (trials) | Depth, scripting, vendor support | Cost, specialist skills | High |
| DNS steering | Different DNS answers per client | Records, health checks | Global | Per zone + queries + checks | Varies | Any protocol, cheap | Slow failover (caches) | Low |

## When to use and when not to use

![Diagram: a decision tree; if the traffic is not HTTP, HTTPS, or gRPC, use a managed L4 balancer (AWS NLB, Azure Load Balancer, Google passthrough NLB, DigitalOcean or Hetzner TCP) on a cloud, or HAProxy in TCP mode, Nginx stream, or IPVS with keepalived on your own servers; if it is HTTP and users are on several continents or need WAF and caching at the edge, use a global L7 edge (Cloudflare Load Balancing, Azure Front Door, Google global external ALB) in front of regional balancers; otherwise choose by where servers run: AWS ALB, Azure Application Gateway, or a Google regional ALB on a hyperscaler (ELB for Envoy for custom Envoy), the provider's balancer on a budget cloud, a Gateway API controller behind a cloud L4 balancer on Kubernetes, and a HAProxy or Nginx pair with keepalived, or F5 or NetScaler for vendor support, on your own servers.](load-balancer-decision-tree.svg)

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | The platform's built-in routing, or Caddy on one VM | Oracle Always Free LB, or a Hetzner LB11 | A managed balancer costs more than the app; one VM with automatic HTTPS is enough until downtime matters |
| Early startup | The cloud's managed L7 (ALB, Google ALB, Application Gateway) or a budget provider's LB | Traefik or Caddy on a small VM pair | No balancer operations; certificates, health checks, and zones handled for you |
| Steady high traffic | NLB or a provider L4 in front of a self-run HAProxy or Envoy fleet | Managed L7 per service | At high volume, capacity units and per-balancer fees grow; a proxy fleet on committed instances is cheaper per request, with full control |
| Spiky traffic | Managed L7 (ALB, Google ALB) or a global edge | Cloudflare in front of origins | Managed balancers scale for you; an edge absorbs spikes and caches what it can |
| Global audience | Google global external ALB, Azure Front Door, or Cloudflare | Latency-based DNS to regional balancers | One anycast address, per-request failover, TLS near users |
| Compliance-heavy (healthcare, finance) | AWS ALB/NLB or Google Cloud Load Balancing under the provider's BAA and attestations | F5 or NetScaler where policy requires on-premises appliances | Covered services, audit logs, WAF, private connectivity; budget providers offer fewer attestations |
| Heavy egress, large files | A budget provider's LB with included traffic, or a CDN in front | L4 with direct server return on your own hardware | Data transfer, not the balancer, dominates the bill; keep bytes off metered paths |
| Team with no ops people | The cloud's managed L7, or a PaaS with routing built in | Cloudflare Load Balancing | Nothing to patch or scale; avoid self-run proxies and ADCs |

Do not run your own proxy fleet before you need its control; do not buy
an ADC for a cloud-native application; do not put an L4 balancer alone in
front of gRPC; and do not rely on DNS steering when failover must take
seconds.

## Practical examples

### An Application Load Balancer with the AWS CLI

```bash
# Create an internet-facing ALB in three subnets (three Availability Zones)
aws elbv2 create-load-balancer --name taskflow-alb --type application --scheme internet-facing \
  --subnets <subnet-a> <subnet-b> <subnet-c> --security-groups <alb-security-group>

# Target group for TaskFlow API tasks or pods, registered by IP, checked on /readyz
aws elbv2 create-target-group --name taskflow-api --protocol HTTP --port 3000 \
  --vpc-id <vpc-id> --target-type ip \
  --health-check-path /readyz --health-check-interval-seconds 10 \
  --healthy-threshold-count 3 --unhealthy-threshold-count 2

# HTTPS listener with an ACM certificate and a TLS 1.3 policy, forwarding to the target group
aws elbv2 create-listener --load-balancer-arn <alb-arn> --protocol HTTPS --port 443 \
  --certificates CertificateArn=<acm-certificate-arn> \
  --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 \
  --default-actions Type=forward,TargetGroupArn=<target-group-arn>

# Least outstanding requests and a 30-second drain instead of 300
aws elbv2 modify-target-group-attributes --target-group-arn <target-group-arn> \
  --attributes Key=load_balancing.algorithm.type,Value=least_outstanding_requests \
               Key=deregistration_delay.timeout_seconds,Value=30
```

### Kubernetes: an NLB for raw TCP and a Gateway API route for HTTP

```yaml
# k8s/realtime-service.yaml: an internet-facing NLB to pods by IP, with PROXY protocol v2
apiVersion: v1
kind: Service
metadata:
  name: taskflow-realtime
  namespace: taskflow
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
    service.beta.kubernetes.io/aws-load-balancer-proxy-protocol: "*"
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: taskflow-realtime
  ports:
    - name: wss
      port: 443
      targetPort: 8443          # the pods terminate TLS and parse the PROXY header
      protocol: TCP
---
# k8s/api-route.yaml: HTTP routing on a shared Gateway, with a 90/10 canary
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: taskflow-api
  namespace: taskflow
spec:
  parentRefs:
    - name: public-gateway
      namespace: infra
  hostnames:
    - api.example.com
  rules:
    - backendRefs:
        - name: taskflow-api-v1
          port: 80
          weight: 90
        - name: taskflow-api-v2
          port: 80
          weight: 10
```

The annotations are read by the AWS Load Balancer Controller, which
creates and manages the NLB; the `HTTPRoute` works with any Gateway API
implementation, so the same route moves between Envoy Gateway, Cilium,
Traefik, or a cloud's managed gateway.

### Hetzner Cloud with the hcloud CLI

```bash
# A managed certificate, a load balancer in a private network, and servers selected by label
hcloud certificate create --name api-example-com --type managed --domain api.example.com
hcloud load-balancer create --name taskflow-lb --type lb11 --location fsn1 \
  --network taskflow-net --algorithm-type least_connections
hcloud load-balancer add-target taskflow-lb --label-selector app=taskflow-api --use-private-ip
hcloud load-balancer add-service taskflow-lb --protocol https --listen-port 443 \
  --destination-port 3000 --http-certificates api-example-com --http-redirect-http \
  --health-check-protocol http --health-check-port 3000 --health-check-http-path /readyz \
  --health-check-interval 10s --health-check-timeout 5s --health-check-retries 2
```

New servers labeled `app=taskflow-api` join automatically, traffic to
them stays on the private network, and port 80 redirects to 443.

### DigitalOcean with doctl

```bash
# A two-node regional load balancer for every Droplet tagged taskflow-api
doctl compute load-balancer create --name taskflow-lb --region fra1 --size-unit 2 \
  --vpc-uuid <vpc-uuid> --tag-name taskflow-api --redirect-http-to-https \
  --forwarding-rules "entry_protocol:https,entry_port:443,target_protocol:http,target_port:3000,certificate_id:<certificate-id>" \
  --health-check "protocol:http,port:3000,path:/readyz,check_interval_seconds:10,response_timeout_seconds:5,healthy_threshold:3,unhealthy_threshold:3"
```

### A self-hosted pair: HAProxy with keepalived

On your own servers (or providers that allow VRRP or a floating IP API),
two HAProxy nodes share a virtual IP:

```text
# /etc/keepalived/keepalived.conf on lb-1 (lb-2: state BACKUP, priority 100, swapped unicast addresses)
global_defs {
    enable_script_security
    script_user keepalived_script
}

vrrp_script chk_haproxy {
    script "/usr/bin/pgrep -x haproxy"   # fail over if HAProxy stops
    interval 2
    fall 2
    rise 2
}

vrrp_instance taskflow_vip {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 110
    advert_int 1
    unicast_src_ip 10.0.0.11
    unicast_peer {
        10.0.0.12
    }
    authentication {
        auth_type PASS
        auth_pass <vrrp-pass>
    }
    virtual_ipaddress {
        192.0.2.10/24 dev eth0
    }
    track_script {
        chk_haproxy
    }
}
```

If HAProxy on `lb-1` dies, the check fails twice, `lb-1` stops
advertising, and `lb-2` claims `192.0.2.10` with gratuitous ARP within a
few seconds. Most public clouds do not let VRRP move an address; there,
use the provider's floating IP API or a managed L4 balancer in front.

## Best practices

- Choose by protocol first, then audience (regional or global), then who
  will operate it; price comes last because it changes most.
- Prefer one shared L7 balancer with many rules and target groups over
  one balancer per service.
- Put a global edge or CDN in front only when users are far away or you
  need edge WAF and caching; otherwise keep one regional layer.
- Keep the balancer in infrastructure code (Terraform, Pulumi, CLI
  scripts) so a migration is a change, not a rebuild.
- Watch provider lifecycles: migrate off retired SKUs and controllers
  (Azure Basic, Application Gateway v1, Front Door classic, Ingress NGINX)
  before their dates.
- For self-run balancers, build redundancy first (a pair, or a managed L4
  in front), then features.
- Measure the real cost drivers: capacity units, data transfer, and the
  number of balancers, not only the hourly fee.
- Keep portable layers portable: Gateway API routes, standard health
  endpoints, and the PROXY protocol move between products easily.

## In production

- **The bill grew after splitting a monolith.**
  *Detect:* cost reports show one balancer per microservice, each with an
  hourly fee. *Cause:* a new ALB per service. *Fix:* one shared balancer
  with host and path rules and one target group per service.
- **gRPC traffic lands on two of ten pods after moving to a managed L4.**
  *Detect:* per-pod request rates are very uneven. *Cause:* an NLB or
  Azure Load Balancer balances connections, not requests. *Fix:* an L7
  balancer (ALB with gRPC target groups, Envoy, Application Gateway) or
  client-side balancing.
- **A migration to a budget provider lost the WAF.**
  *Detect:* attack traffic now reaches the application logs. *Cause:* the
  provider's balancer has no WAF. *Fix:* a CDN or edge WAF in front, or a
  WAF on the self-run proxy tier.
- **A self-hosted VIP did not fail over in the cloud.**
  *Detect:* the backup keepalived node reports MASTER, but traffic still
  stops. *Cause:* the cloud network ignores gratuitous ARP and VRRP.
  *Fix:* the provider's floating IP API in a notify script, or a managed L4
  balancer.
- **The Ingress controller stopped receiving security fixes.**
  *Detect:* scanners flag Ingress NGINX as end of life. *Cause:* the
  project was retired in March 2026. *Fix:* migrate routes to a Gateway
  API implementation or another maintained controller.
- **Global failover took minutes even though the edge reacts in seconds.**
  *Detect:* traffic shifted only as DNS caches expired. *Cause:* steering
  was DNS-only (Cloudflare DNS-only mode, Traffic Manager, Route 53).
  *Fix:* proxied mode or an anycast L7 edge for HTTP, and short TTLs where
  DNS steering remains.

## Important terminology

- **ADC (application delivery controller):** An enterprise appliance or
  VM combining load balancing, TLS, WAF, and traffic scripting.
- **Capacity unit (LCU, NLCU, GLCU):** A usage unit that meters the
  busiest of several dimensions, such as connections and bytes.
- **Target group / backend pool / backend service:** The set of
  destinations a balancer sends to, in AWS, Azure, and Google terms.
- **Listener / frontend / forwarding rule:** The address, port, and
  protocol a balancer accepts traffic on.
- **Floating IP / VIP:** An address that can move between balancer nodes.
- **VRRP:** The protocol keepalived uses to elect which node holds a VIP.
- **Gateway API:** The Kubernetes API for L4 and L7 routing that
  succeeds Ingress.
- **Proxied versus DNS-only:** Balancing each request at the edge, or only
  choosing which address DNS returns.
- **Gateway load balancer:** A balancer that inserts network appliances
  into the packet path.

## Common mistakes and misconceptions

- Choosing by hourly price and forgetting data transfer and capacity
  units.
- Assuming every managed balancer has a WAF, HTTP/2 to backends, or
  path-based routing.
- Running a self-hosted proxy as a single VM in production.
- Treating DNS steering as a load balancer for fast failover.
- Buying an enterprise ADC for a cloud-native, autoscaled service.
- Expecting VRRP to work in public clouds.
- Starting new work on retired or retiring products.
- Comparing a single budget VM with a multi-zone managed service as if
  both were equally available.

## Revision questions

1. Place HAProxy, AWS NLB, Azure Front Door, Route 53, and F5 BIG-IP on the
   two axes of layer and who runs it.
2. Rank, from cheaper to more expensive, a self-run Nginx on an existing
   VM, a Hetzner LB, an AWS ALB, Azure Front Door, and a pair of F5
   appliances, and explain what each charges for.
3. A team runs 12 services, each behind its own ALB. What would you
   change, and why does it lower cost without lowering availability?
4. Which AWS load balancer fits a UDP game server with static IPs, an HTTP
   API with path routing, a firewall fleet, and a team with custom Envoy
   filters?
5. Why can an NLB in front of a fleet of HAProxy or Envoy proxies be both
   cheaper and more flexible than one managed L7 balancer at high scale?
6. What changed for Kubernetes users in March 2026, and what should they
   migrate to?
7. A healthcare startup with two developers needs an HTTPS API in one
   region. Pick a balancer and a runner-up, and justify both.
8. Why does a keepalived pair fail over on bare metal but not on most
   public clouds?

## Further learning

- [AWS: Elastic Load Balancing features and product comparison](https://aws.amazon.com/elasticloadbalancing/features/)
- [AWS: ELB for Envoy](https://aws.amazon.com/elasticloadbalancing/elbproxy/)
- [Azure: Load balancing options](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview)
- [Google Cloud: Load balancing overview](https://docs.cloud.google.com/load-balancing/docs/load-balancing-overview)
- [Cloudflare: Load Balancing](https://developers.cloudflare.com/load-balancing/)
- [HAProxy documentation](https://docs.haproxy.org/)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
- [Running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md)
  for where the servers behind the balancer run
- Next: [load balancing interview questions and answers](interview-questions-and-answers.md). Back to the [load balancing overview](../load-balancing.md).
