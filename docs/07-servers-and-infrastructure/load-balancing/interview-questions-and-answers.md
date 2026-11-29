# Load Balancing Interview Questions and Answers

These questions review load balancing algorithms and their math, how layer
4 and layer 7 balancers move packets and requests, and how to choose
between software, cloud, edge, and hardware options. They end with
production scenarios. Questions on health checks, draining, sticky
sessions, and global routing are in the
[load balancing and multi-server interview questions](../../08-devops-and-deployment/load-balancing-and-multi-server/interview-questions-and-answers.md).

## Load balancing algorithms

### 1. Why does the algorithm change latency when utilization stays the same?

Random choice turns each backend into its own queue, so one can have a
queue while another is idle. For ten backends serving 100 requests per
second each at 80% load, each M/M/1 queue gives `1 / (100 - 80)` = 50 ms;
one shared queue (M/M/10) gives about 12 ms. Least outstanding requests
approximates the shared queue and measured 13.6 ms in a simulation.

### 2. What is Little's law, and why does it matter for balancing?

Requests in flight equal arrival rate times time in the system:
`L = lambda x W`. A backend at 80 requests per second with 50 ms latency
holds 4 requests in flight. Counting in-flight requests therefore reflects
both how busy and how slow a backend is, which is why it is a good signal.

### 3. How does smooth weighted round robin work?

Each pick, every server adds its weight to a running value, the largest
value wins, and the winner subtracts the total weight. With weights 5, 1,
1 the sequence is `a a b a c a a`: the same 5:1:1 share as `a a a a a b c`,
but without bursts. Nginx uses it for its default method.

### 4. What is earliest deadline first (EDF) scheduling?

Each backend has a virtual deadline that advances by `1 / weight` each time
it is picked; the smallest deadline wins. It handles fractional and
changing weights smoothly. Traefik documents it for its weighted round
robin, and gRPC's `weighted_round_robin` policy schedules with it.

### 5. When is plain round robin a good choice?

When backends are identical and requests are cheap and uniform. It needs
no load signal and no shared state. Start each balancer at a random
position so a fleet of balancers does not hit backend 0 together after a
deploy.

### 6. What is the difference between least connections and least outstanding requests?

Least connections counts open connections, which suits long sessions
(databases, WebSockets). Least outstanding requests counts requests in
flight, which is the honest signal for HTTP, where idle keep-alive
connections carry no work and one HTTP/2 connection can carry many
requests. AWS ALB and Envoy's `LEAST_REQUEST` use requests.

### 7. Why does a failing backend sometimes attract more traffic?

It answers errors in a millisecond, so it always has the fewest requests
in flight; least-loaded algorithms send it more. The Google SRE book calls
this sinkholing and counts recent errors as active requests; outlier
detection, which ejects backends with error spikes, solves it too.

### 8. Explain the power of two choices.

Pick two backends at random and use the less loaded. With `n` requests on
`n` backends, the busiest backend falls from about `ln n / ln ln n` with
one random choice to about `ln ln n / ln 2` with two: an exponential
improvement for one extra sample. Extra samples beyond two help little.

### 9. What is herd behavior, and how does power of two choices reduce it?

Many balancers sharing the same stale load data all send to the backend
that looked idle and flood it. In a simulation with 20 balancers and load
data 250 ms old, least outstanding requests gave 72.8 ms mean latency,
worse than random at 49 ms, while two choices gave 53 ms. Two random
samples rarely coincide across balancers, so the herd is smaller.

### 10. How does Peak EWMA balancing work?

Each backend keeps an exponentially weighted moving average of latency
that jumps to any higher sample immediately and decays toward lower ones
over a time constant (10 seconds in Finagle and Envoy's contrib policy).
The cost is `ewma x (in flight + 1)`, compared between two random
backends.

### 11. What is the downside of Peak EWMA?

It forgives slowly. In a simulation, a backend that slowed to 200 ms got
0.3% of traffic during the slowdown, but only 6.6% (a fifth of its share)
five to ten seconds after recovering. Implementations decay idle
estimates toward zero so the backend gets tried again.

### 12. How does gRPC's weighted round robin use server load reports?

Servers send ORCA reports; the client computes `weight = qps /
(utilization + (eps / qps) x error_utilization_penalty)` per endpoint and
schedules with EDF. New endpoints wait out a 10-second blackout, and
weights expire after 3 minutes without reports.

### 13. What does Prequal do differently from load-based balancing?

Clients probe a few servers for requests in flight and recent latency,
call servers above a requests-in-flight quantile "hot", and pick the
coldest server with the lowest latency. Google reported 2x lower tail
latency for a YouTube service compared with weighted round robin.

### 14. Why does modulo hashing fail when the number of servers changes?

A key stays only when `hash mod N == hash mod (N + 1)`, which is true for
`1 / (N + 1)` of keys. Going from 10 to 11 cache servers moves 10/11, about
91%, of keys, so nearly every lookup misses at once.

### 15. How do virtual nodes help a consistent hash ring?

With one point per server the arcs are very uneven; a measured ring with
10 servers put 3.28 times the average load on the busiest. Each server's
share is a sum of `v` random arcs, so the spread falls like `1 / sqrt(v)`:
1.15 times the average at 160 points (nginx's number per unit of weight).

### 16. Compare rendezvous, jump, and Maglev hashing.

Rendezvous scores every server per key: perfect balance, `O(N)` per
lookup. Jump hash needs no memory and runs in `O(log N)`, but servers can
only be added or removed at the end. Maglev fills a prime-sized table so a
lookup is one read with almost perfect balance, at the cost of rebuilding
the table and slightly more disruption than a ring.

### 17. What is consistent hashing with bounded loads?

A cap of `ceil((1 + epsilon) x average)` per server; a key whose server is
full moves clockwise to the next server with room. It protects against hot
keys at the cost of some cache misses. HAProxy's `hash-balance-factor 150`
caps servers at 1.5 times the average; Vimeo reported almost eight times
less cache bandwidth.

### 18. What is subsetting, and why use deterministic subsetting?

Each client connects to a subset of backends to limit connection counts
(3,000 clients x 400 backends = 1.2 million connections; subsets of 25 cut
it to 75,000). Random subsets are uneven (17 to 42 clients per backend in a
run); deterministic subsetting shuffles per round and hands out disjoint
slices, so every backend gets the same number.

### 19. Why is IP hashing risky for affinity?

Nginx `ip_hash` uses the first three octets of an IPv4 address, so a whole
`/24`, often one carrier-grade NAT, lands on one server; any change in the
server count also remaps most clients. Hash a better key (a cookie or user
ID) with a consistent method instead.

### 20. Which algorithm would you choose for an HTTP API, a cache tier, and a sidecar fleet?

Least outstanding requests for an API behind one balancer; consistent
hashing (ring with virtual nodes or Maglev, bounded loads for hot keys)
for caches; power of two choices or Peak EWMA for many independent
sidecars, where shared load data is always stale.

## Layer 4 and layer 7 internals

### 21. What are the four ways a balancer forwards traffic?

NAT rewrites the destination and needs the reply to come back through the
balancer. DSR rewrites only the destination MAC, and the backend replies
directly. A tunnel wraps the packet in a new IP header so backends can be
in other subnets. A full proxy terminates the connection and opens a new
one to the backend.

### 22. Why do large layer 4 tiers use direct server return?

Responses are much larger than requests. With 2 Gbit/s of requests and 30
Gbit/s of responses, a proxy carries 32 Gbit/s while a DSR balancer carries
2 Gbit/s. The price is that the balancer never sees responses, so it cannot
terminate TLS, retry, or balance per request.

### 23. What must be configured on a real server for LVS direct routing?

The VIP on the loopback interface, `arp_ignore=1` and `arp_announce=2` so
the server does not answer ARP for the VIP, the service listening on the
same port as the VIP (only the MAC is rewritten), and these settings made
persistent.

### 24. What limits a balancer that rewrites source addresses?

Source ports. For one balancer address and one backend address and port,
only the source port varies, so connections top out near 64,000; AWS
documents 55,000 simultaneous connections per unique target when NLB
client IP preservation is off. Add addresses, preserve client IPs, or
reuse connections.

### 25. Why do Maglev-style balancers keep both a connection table and consistent hashing?

The table keeps existing flows on their backend when the backend set
changes. Consistent hashing makes a node with no table entry (because ECMP
just moved the flow to it) compute the same backend as the node that had
it. Each covers the other's failure.

### 26. How disruptive is ECMP when a next hop is added or removed?

RFC 2992: with modulo-N selection, `(N - 1) / N` of flows move; with
hash-threshold, between a quarter and a half. That is why balancer tiers
behind ECMP must not depend on per-node state alone.

### 27. Why do ICMP "Packet Too Big" messages get lost behind ECMP?

They come from a router, so their addresses differ from the TCP flow they
describe, and ECMP hashes them to a different server that does not own the
connection. Path MTU discovery fails and large responses stall; Cloudflare
broadcasts such messages to every server.

### 28. How much does encapsulation cost, and what MSS should backends advertise?

IP-in-IP adds 20 bytes, GRE 24, GUE at least 32, GENEVE at least 36, and
VXLAN 50. On a 1,500-byte link with IP-in-IP, the largest TCP payload is
1,500 - 20 - 20 - 20 = 1,440 bytes. Use jumbo frames inside the data center
or clamp the MSS.

### 29. What is XDP, and why do Katran and Unimog use it?

An eBPF hook in the network driver that runs before the kernel allocates a
socket buffer and returns drop, pass, transmit, or redirect. At 10 Gbit/s
with minimum-size frames a core has about 67 ns per packet (14.88 million
per second), less than the normal kernel path costs. Both run as a "load
balancer on a stick" with `XDP_TX`.

### 30. What does Linux IPVS offer, and what is its status in Kubernetes?

In-kernel L4 balancing with NAT (`-m`), direct routing (`-g`, the default),
and tunnels (`-i`, IPIP, GUE, or GRE), and schedulers from `rr` and `wlc`
(the default) to `mh` (Maglev). kube-proxy's IPVS mode is deprecated since
Kubernetes 1.35, disabled by default from 1.40, and planned for removal in
1.43; nftables and eBPF data planes replace it.

### 31. What happens inside a layer 7 proxy for one request?

A worker accepts the connection (in Envoy it stays on that worker), runs or
resumes the TLS handshake, parses HTTP, matches routes, picks a backend,
takes a pooled upstream connection or opens one, adds forwarding headers,
forwards, and streams or buffers the response.

### 32. How many upstream connections does a proxy fleet open?

Envoy keeps pools per worker thread per upstream host, so 6 proxies x 4
workers x 100 hosts = 2,400 pools, and each host holds at least 24
connections even with HTTP/2. Nginx's `keepalive 32` caches up to 32 idle
connections per worker process for the whole upstream group.

### 33. What changes when a proxy talks HTTP/2 to backends?

Many requests share one connection up to the server's concurrent stream
limit, so far fewer connections and handshakes are needed. The cost is
TCP head-of-line blocking: one lost packet stalls every stream on the
connection.

### 34. Compare TLS termination, passthrough, and re-encryption.

Termination puts the key on the balancer and gives full HTTP features but
plaintext inside. Passthrough leaves the key on the backend and offers only
SNI routing. Re-encryption gives HTTP features and encryption on every hop
for a second handshake, which pooled connections amortize; verify the
backend certificate.

### 35. Why should balancer nodes share TLS session ticket keys?

Resumption tickets are encrypted with a server key. If each node has its
own, a client that reconnects to another node cannot resume and pays a full
handshake. Distribute one rotated key file (`ssl_session_ticket_key`,
HAProxy `tls-ticket-keys`).

### 36. Walk through a PROXY protocol v2 header.

A 12-byte signature, a version and command byte (`0x21` = version 2,
PROXY), a family byte (`0x11` = TCP over IPv4), a two-byte length, the
addresses and ports (12 bytes for IPv4, 36 for IPv6), then optional TLVs
such as `0x02` authority or AWS's `0xEA` VPC endpoint ID. Version 1 is one
text line of at most 107 bytes.

### 37. How does AWS NLB preserve client IPs, and what breaks?

Preservation is on by default for instance targets and for UDP and QUIC,
off for IP targets with TCP or TLS. With it on, NAT loopback fails: a
target connecting to its own internal NLB can be routed to itself. Use the
PROXY protocol instead in that case.

### 38. How are QUIC connections load balanced?

A QUIC connection survives address changes, so its 5-tuple can change. The
IETF QUIC-LB draft has servers encode an ID in their connection IDs so
balancers route by connection ID; AWS NLB routes QUIC by the server ID in
the connection ID and uses a flow hash only for initial packets.

### 39. When does layer 4 beat layer 7?

For non-HTTP protocols, very high packet rates, end-to-end TLS, static IPs,
client IP preservation without headers, and large responses that DSR can
keep off the balancer. Layer 7 wins for routing, per-request balancing of
HTTP/2 and gRPC, retries, WAF, and request metrics.

### 40. What is a gateway load balancer?

An L3 balancer that inserts appliances such as firewalls into the packet
path: AWS Gateway Load Balancer uses GENEVE on UDP port 6081, Azure Gateway
Load Balancer uses VXLAN. It keeps each flow on one appliance because a
stateful firewall must see every packet.

## Load balancer options compared

### 41. How would you classify load balancer products?

By layer (L7, L4, L3 or DNS) and by who runs them (software you run, a
regional cloud service, a global edge, or a hardware ADC). Most production
paths combine two, such as an edge in front of a regional L7 balancer.

### 42. When do you choose AWS ALB, NLB, GWLB, or ELB for Envoy?

ALB for HTTP and gRPC with rules, WAF, and authentication. NLB for TCP,
UDP, TLS, or QUIC, static IPs, PrivateLink, and very high connection
counts. GWLB for inline firewall appliances. ELB for Envoy when you need
Envoy's own configuration, WebAssembly or Lua filters, or an existing
Envoy control plane without running the proxies yourself.

### 43. What is ELB for Envoy?

An ELB type generally available since November 25, 2026 that runs
open-source Envoy on AWS-managed, Nitro-isolated instances. You bring the
Envoy configuration and extensions; AWS handles upgrades, CVE patches, and
capacity, and bills hourly plus capacity units that include vCPU and memory.

### 44. Which Azure services balance traffic, and what retired recently?

Load Balancer (L4, regional or cross-region, now called the Global load
balancer), Gateway Load Balancer,
Application Gateway v2 (L7 with WAF, plus TCP and TLS proxying),
Application Gateway for Containers, Front Door (global L7), and Traffic
Manager (DNS). The Basic Load Balancer retired on September 30, 2025,
Application Gateway v1 on April 28, 2026, and Front Door (classic) retires
on March 31, 2027.

### 45. How is Google Cloud Load Balancing built?

Application Load Balancers and proxy Network Load Balancers are Envoy-based
proxies (the global external ones on Google Front Ends with one anycast
IP). Passthrough Network Load Balancers forward packets: external ones on
Maglev, internal ones on Andromeda, with a global external version in
Preview.

### 46. What do budget clouds' load balancers give you, and what do they lack?

Managed, redundant L4 and L7 balancing with certificates and health checks
at a flat price, often with traffic included (Hetzner, DigitalOcean,
Akamai, Vultr). They usually lack a WAF, advanced routing, and the
compliance attestations of hyperscalers.

### 47. When is an NLB in front of your own proxy fleet better than a managed L7?

At high, steady volume, capacity units and per-balancer fees grow with
traffic, while proxies on committed instances cost a fixed amount and give
full control (filters, algorithms, observability). The price is operating
the proxies.

### 48. How are load balancers priced, from cheaper to more expensive?

Software on servers you already run; budget providers' flat-priced
balancers; hyperscaler L4 (hourly plus small usage); hyperscaler L7
(hourly plus capacity units, WAF extra); ELB for Envoy (capacity units
include compute); global edge L7 (base plus requests and data); enterprise
ADC licenses and support. Data transfer often outweighs the balancer
itself.

### 49. What is the difference between Cloudflare's proxied and DNS-only load balancing?

Proxied mode balances each HTTP request at Cloudflare's edge, so failover
is immediate for new requests. DNS-only mode only changes which address DNS
returns, so failover waits for resolver caches. Spectrum extends proxied
balancing to TCP and UDP.

### 50. When does an enterprise ADC make sense, and what is F5's current direction?

On-premises data centers, regulated environments with appliance skills, and
complex traffic scripting (F5 iRules) with vendor support. F5 discontinued
BIG-IP Next and released BIG-IP v21.0 in November 2025 as the start of
bringing those capabilities to TMOS. NetScaler (Cloud Software Group) ships
hardware, virtual, container, and bare-metal forms.

### 51. What happened to Ingress NGINX?

Kubernetes SIG Network retired it in March 2026: no further releases, bug
fixes, or security updates. Migrate to a maintained ingress controller or,
preferably, a Gateway API implementation such as Envoy Gateway, Cilium,
Traefik, or Istio.

### 52. How do you make a self-hosted balancer highly available?

Two nodes sharing a virtual IP with keepalived (VRRP) and a health script,
or an active-active L4 tier with ECMP. VRRP relies on gratuitous ARP, which
most public clouds ignore, so there you move a floating IP through the
provider's API or put a managed L4 balancer in front.

### 53. Which balancer would you pick for a compliance-heavy workload?

A hyperscaler balancer covered by the provider's BAA and attestations (AWS
lists Elastic Load Balancing as HIPAA eligible; Google lists Cloud Load
Balancing under its BAA), with WAF, access logs, and private connectivity;
enterprise ADCs where policy requires on-premises appliances.

### 54. What is MetalLB for?

Giving Kubernetes `LoadBalancer` Services an external address on bare metal,
where no cloud controller exists, by announcing it with ARP/NDP (layer 2
mode) or BGP.

## Scenario-based questions

### 55. After adding a fourth cache server, database load tripled for an hour. What happened?

**What to check first:** the hashing method in the balancer or client
library.

**How to confirm:** the cache hit ratio dropped at the moment of the
scale-out and recovered slowly; the configuration shows `hash mod N` (for
example a map-based hash).

**Likely causes and fixes:** modulo hashing moved about 75% of keys. Use
consistent hashing (`hash-type consistent`, `hash ... consistent`, Maglev),
add capacity off-peak, and warm new nodes. See
[load balancing algorithms](load-balancing-algorithms.md).

### 56. A backend that returns 500 errors is receiving the most traffic. Why?

**What to check first:** the algorithm and per-backend error and request
rates.

**How to confirm:** the failing backend's latency is the lowest and its
in-flight count near zero while it serves errors.

**Likely causes and fixes:** least-loaded balancing sinkholes into a fast
failing backend. Enable outlier detection or passive checks, count errors
as load, and fix the backend. See
[load balancing algorithms](load-balancing-algorithms.md).

### 57. Backends take turns being overloaded every few seconds in a large sidecar fleet. What is going on?

**What to check first:** how load information reaches the sidecars and how
often it refreshes.

**How to confirm:** the oscillation period matches the load-report or
health-data interval; every sidecar picks the same "idle" backend.

**Likely causes and fixes:** herd behavior on stale information. Switch to
two random choices or Peak EWMA, shorten report intervals, and add jitter.
See [load balancing algorithms](load-balancing-algorithms.md).

### 58. Newly launched instances fail within a minute of joining. Why?

**What to check first:** the algorithm and whether slow start is enabled.

**How to confirm:** the new instance's in-flight count spikes immediately
after registration while older instances are steady.

**Likely causes and fixes:** least connections sends every new request to
the instance with zero connections while its caches are cold. Enable slow
start (HAProxy `slowstart`, ALB with round robin, Envoy slow start) or use
two random choices. See
[load balancing algorithms](load-balancing-algorithms.md).

### 59. Small API calls work through a new L4 tier, but large downloads hang. What do you check?

**What to check first:** encapsulation and the path MTU.

**How to confirm:** `ping -M do -s 1472` to a backend fails while a smaller
size works; packet captures show retransmissions of full-size segments.

**Likely causes and fixes:** a tunnel lowered the MTU and ICMP "Packet Too
Big" is blocked or hashed to the wrong host. Clamp the MSS, use jumbo
frames inside, and deliver ICMP to the owning host. See
[layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md).

### 60. An NLB starts failing new connections at peak with port allocation errors. Why?

**What to check first:** client IP preservation and the number of
connections per target address and port.

**How to confirm:** port allocation error metrics rise while targets are
idle; preservation is disabled on an IP target group.

**Likely causes and fixes:** source NAT to one target port tops out near
55,000 connections. Enable client IP preservation (and handle the
hairpin case), spread over more target ports or addresses, or reuse
connections. See [layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md).

### 61. After maintenance, traffic for the VIP bypasses the LVS director. What happened?

**What to check first:** the ARP table on the router for the VIP.

**How to confirm:** the VIP maps to a real server's MAC; `arp_ignore` and
`arp_announce` are back to 0 on that server.

**Likely causes and fixes:** the ARP sysctls were set at runtime only and
lost on reboot. Persist them in `/etc/sysctl.d/`, and check them before a
real server rejoins. See
[layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md).

### 62. Connections reset every time the L4 balancer tier scales. Why?

**What to check first:** how nodes pick backends for flows they have no
state for.

**How to confirm:** resets correlate with balancer node changes, not
backend changes.

**Likely causes and fixes:** ECMP moved flows to nodes that chose a
different backend. Use consistent hashing on every node, connection
tracking, and gradual drains of balancer nodes. See
[layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md).

### 63. The database hit its connection limit right after the proxy fleet doubled. How?

**What to check first:** pool settings per worker and the number of
workers per proxy.

**How to confirm:** backend connection counts doubled with the proxy count
while request rates did not change.

**Likely causes and fixes:** per-worker pools multiply by proxies x
workers. Cap pool sizes, use HTTP/2 or a connection pooler upstream, and
budget connections before scaling. See
[layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md).

### 64. TLS handshake CPU doubled after adding balancer nodes. Why?

**What to check first:** the TLS session resumption rate.

**How to confirm:** resumption drops as clients reconnect to different
nodes; each node generates its own ticket key.

**Likely causes and fixes:** unshared session ticket keys. Distribute one
rotated key file to every node. See
[layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md).

### 65. Every request returns 400 right after enabling the PROXY protocol. What went wrong?

**What to check first:** whether both the balancer and the backend were
changed.

**How to confirm:** backend logs show request lines starting with `PROXY`
or binary bytes.

**Likely causes and fixes:** only the balancer sends the header. Enable
`accept-proxy` or `listen ... proxy_protocol` on the backend in the same
change, and accept it only from balancer addresses. See
[layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md).

### 66. After replacing an ALB with an NLB to save money, gRPC pods are unevenly loaded. Why?

**What to check first:** the protocol and connection lifetimes.

**How to confirm:** a few pods hold the long-lived HTTP/2 connections and
serve most calls.

**Likely causes and fixes:** an L4 balancer balances connections, not
calls. Return to L7 balancing (ALB gRPC target groups, Envoy) or use
client-side balancing with connection age limits. See
[load balancer options compared](load-balancer-options-compared.md).

### 67. A service that calls its own internal NLB times out intermittently. Why?

**What to check first:** whether the caller is also a target of that NLB and
whether client IP preservation is on.

**How to confirm:** failures happen only when the NLB picks the caller as
the target.

**Likely causes and fixes:** NAT loopback (hairpinning) is not supported
with client IP preservation. Call the service another way, or disable
preservation and use the PROXY protocol. See
[layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md).

### 68. The cloud bill jumped after splitting a monolith into 12 services. What do you look at?

**What to check first:** the number of load balancers and their capacity
units.

**How to confirm:** cost reports show 12 balancers, each with hourly fees
and low utilization.

**Likely causes and fixes:** one balancer per service. Consolidate onto one
L7 balancer with host and path rules and one target group per service, or
a shared Gateway API gateway. See
[load balancer options compared](load-balancer-options-compared.md).

## Further learning

- [Load balancing overview](../load-balancing.md)
- [Load balancing algorithms](load-balancing-algorithms.md) ·
  [Layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md) ·
  [Load balancer options compared](load-balancer-options-compared.md) ·
  [Cheat sheet](cheat-sheet.md)
- [Google SRE book: Load Balancing in the Datacenter](https://sre.google/sre-book/load-balancing-datacenter/)
- [Envoy: Load balancing](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancing)
