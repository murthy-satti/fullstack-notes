# Layer 4 and Layer 7 Internals

"Layer 4" and "layer 7" describe what a load balancer reads, but the more
useful question is what it does to each packet. A layer 4 balancer can
rewrite addresses (NAT), rewrite only the Ethernet destination and let the
backend answer the client directly (direct server return), wrap the packet
in another IP header (a tunnel), or terminate the TCP connection and open
a new one (a full proxy). A layer 7 balancer is always a full proxy: it
terminates TLS, parses HTTP, and sends each request over a pooled
connection of its own.

This lesson follows packets and requests through each design: the
addresses on every hop, connection tracking and why consistent hashing is
still needed on top of it, packet-rate math and why kernel bypass (XDP)
exists, encapsulation overhead and MTU traps, Linux IPVS, Katran and
Unimog, anycast with ECMP, the inside of an L7 proxy (workers, connection
pools, multiplexing), TLS termination, passthrough, and re-encryption, the
PROXY protocol byte by byte, UDP and QUIC, and when layer 4 is the better
choice. The comparison of L4 and L7 features, health checks, and draining
is in
[load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md),
and the company stories behind Maglev, Katran, GLB, and Unimog are in
[how top companies run at scale](../../08-devops-and-deployment/load-balancing-and-multi-server/how-top-companies-run-at-scale.md).

## Why it matters

Most hard load-balancer incidents are mechanical, not algorithmic. A
tunnel adds 20 to 36 bytes to every packet and large responses silently
stall when ICMP "fragmentation needed" messages are dropped or delivered
to the wrong server. A balancer that rewrites source addresses runs out
of ports at about 55,000 simultaneous connections per backend address and
port on AWS NLB. Direct server return needs ARP settings on every backend
or the backends start answering for the virtual IP. A pool of upstream
connections per worker turns into tens of thousands of connections on the
backends. And a TLS session ticket key that differs between balancer
nodes quietly disables session resumption for every client that lands on
another node.

Knowing the packet path is also how you choose: a 10 Gbit/s link carries
up to 14.88 million minimum-size packets per second, which no user-space
HTTP proxy parses, while a layer 7 proxy is the only place where an HTTP/2
connection's requests can be spread across backends.

## Real-world usage

- **Meta Katran.** The [Katran repository](https://github.com/facebookincubator/katran)
  describes an XDP and eBPF forwarding plane that "works only in DSR
  (direct service response) mode", encapsulates packets in IP-in-IP to
  the layer 7 balancers, selects backends with a modified Maglev hash, and
  has no fragmentation support, so backends should advertise a lower TCP
  MSS (its example: 1450 instead of 1460).
- **Cloudflare Unimog.** The post
  [Unimog: Cloudflare's edge load balancer](https://blog.cloudflare.com/unimog-cloudflares-edge-load-balancer/)
  explains forwarding with XDP's TX action, Generic UDP Encapsulation that
  turns a 1,500-byte packet into 1,536 bytes (hence jumbo frames inside
  the data center), and a second-hop slot in each bucket so established
  connections survive changes; the second hop is needed for "usually less
  than 1%" of packets.
- **Cloudflare and ICMP.** The 2015 post
  [Path MTU discovery in practice](https://blog.cloudflare.com/path-mtu-discovery-in-practice/)
  shows ECMP hashing ICMP messages only on source and destination IP, so
  "Packet Too Big" replies reached servers that did not own the
  connection; the fix was a daemon that broadcasts them to every server.
- **AWS Network Load Balancer.** The
  [target group attributes guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-target-group-attributes.html)
  documents client IP preservation, the NAT loopback (hairpinning)
  failure it causes, the 55,000 connections per unique target when it is
  off, and the PROXY protocol v2 type-length-value field `0xEA` that
  carries the VPC endpoint ID.

**Popular tools and providers:** Linux IPVS with keepalived, Katran,
Cilium, GitHub GLB Director, HAProxy (`mode tcp` and `mode http`), Nginx
`stream` and `http`, Envoy, AWS NLB, ALB, and Gateway Load Balancer, Google
Cloud passthrough (Maglev) and proxy load balancers, and Azure Load
Balancer.

## How it works

### Four ways to forward a packet

![Diagram: four rows with a client at 203.0.113.9, a VIP 192.0.2.10 on a load balancer node at 10.0.0.5, and backend api-1 at 10.0.1.11; with NAT the balancer rewrites the destination to 10.0.1.11, the backend replies through the balancer as its gateway, and the balancer rewrites the source back to 192.0.2.10; with direct server return the balancer forwards the unchanged IP packet to the backend's MAC address, and the backend, holding the VIP on loopback, replies straight to the client; with a tunnel the balancer wraps the packet in an outer header 10.0.0.5 to 10.0.1.11 and the backend decapsulates it and replies directly; with a full proxy the client's connection ends at the balancer and a second, often pooled connection from 10.0.0.5 reaches the backend.](forwarding-modes.svg)

| Mode | What changes in the packet | Return path | Requirements | Backend sees client IP | Examples |
|---|---|---|---|---|---|
| NAT (two-arm) | Destination address and port | Through the LB | LB is the backends' default gateway; per-flow state | Yes | IPVS `-m`, many appliances |
| Full NAT / SNAT (one-arm) | Destination and source | Through the LB (it is the source) | Source ports per backend address and port | No: use the PROXY protocol | AWS NLB with client IP preservation off, kube-proxy for some paths |
| DSR, MAC rewrite | Destination MAC only | Backend to client directly | Same layer 2 segment; VIP on loopback; ARP suppressed; same port | Yes | IPVS `-g` (its default), many hardware LBs |
| Tunnel (IPIP, GRE, GUE, GENEVE) | Outer IP (and UDP) header added | Directly, or back through the LB | Backends decapsulate; MTU headroom | Yes (inner header) | IPVS `-i`, Katran, Maglev (GRE), Unimog (GUE), GLB (GUE) |
| Full proxy (TCP or HTTP) | New connection | Through the LB | Memory per connection; ports per backend | No: headers or PROXY protocol | HAProxy, Nginx, Envoy, ALB, Google proxy LBs |

**Why direct server return matters.** Responses are usually much larger
than requests. If a service receives 2 Gbit/s of requests and sends 30
Gbit/s of responses, a proxy or NAT balancer must carry 32 Gbit/s; a DSR
or tunnel balancer carries only the 2 Gbit/s inbound. That is why every
large software L4 tier (Maglev, Katran, GLB, Unimog) uses DSR, and why
DSR rules out anything that needs to see the response: TLS termination,
HTTP retries, response compression, and per-request balancing.

**The source-port limit.** A balancer that rewrites the source address
opens its own connections, identified by (source IP, source port,
destination IP, destination port, protocol). For one backend address and
port, the only free field is the source port, so one balancer address
offers at most about 64,000 concurrent connections to one backend port
(28,232 with Linux's default ephemeral port range, as in
[web servers and application servers](../servers/web-servers-and-application-servers.md));
AWS documents 55,000 for an NLB with client IP preservation disabled.
The fixes are more balancer addresses, more backend ports or addresses,
connection reuse, or preserving the client address.

### Connection tracking and consistent hashing together

A stateful L4 balancer keeps a **connection table**: 5-tuple to backend.
New flows (a TCP SYN) go through the algorithm; later packets of the flow
use the table. That table has two weaknesses:

- **It is finite.** A SYN flood or a scan creates millions of entries.
  Katran uses a fixed-size table with least-recently-used eviction, so an
  evicted entry is recomputed rather than lost.
- **It lives on one node.** Routers spread packets for the VIP across
  balancer nodes with ECMP. When a node joins or leaves, the router
  rehashes some flows to a node that has no table entry for them.

RFC 2992 quantifies the second problem: with modulo-N next-hop selection
"if a next-hop is added or removed the disruption is (N-1)/N", and with
the hash-threshold method routers commonly use, between a quarter and a
half of flows move. The answer used by Maglev, Katran, GLB, and Unimog is
to make the backend a pure function of the packet header (consistent
hashing), so a node with no state computes the same backend as the node
that had it. The connection table then only protects flows whose backend
set changed; Unimog and GLB go further with a "second hop" that forwards a
packet to the previous owner when the local server has no matching socket.

ECMP also explains a classic MTU outage. ICMP "Packet Too Big" messages
come from a router, not from the client, so ECMP hashes them differently
from the TCP flow they refer to; they reach a balancer or server that does
not own the connection, and large responses stall forever.

### Packet rates and why the kernel gets bypassed

```text
Ethernet frame on the wire = frame + 8 bytes preamble + 12 bytes inter-frame gap

10 Gbit/s, 64-byte frames:   10e9 / ((64 + 20) x 8)   = 14.88 million packets/s
10 Gbit/s, 1,500-byte frames: 10e9 / ((1,518 + 20) x 8) = 0.81 million packets/s
100 Gbit/s, 64-byte frames:  148.8 million packets/s

Time per packet at 14.88 Mpps on one core: 1 / 14.88e6 = 67 ns, about 200 cycles at 3 GHz
```

A traditional kernel path allocates a socket buffer, runs netfilter hooks,
and walks the routing table for every packet, which costs more than that
budget. Three answers exist:

- **XDP (eXpress Data Path):** an eBPF program attached to the network
  driver runs before the kernel allocates anything and returns an action:
  `XDP_DROP` (DDoS filtering), `XDP_PASS` (continue into the kernel),
  `XDP_TX` (send back out of the same interface, the "load balancer on a
  stick" used by Katran and Unimog), or `XDP_REDIRECT`. Native (driver)
  mode is fastest; generic mode works everywhere at lower speed.
- **Kernel bypass with DPDK or custom stacks:** user-space drivers poll the
  NIC directly; the Maglev paper describes bypassing the Linux kernel.
- **In-kernel IPVS:** Linux Virtual Server runs inside netfilter. It is
  slower than XDP but needs no special program, and it supports NAT
  (`-m`), direct routing (`-g`, the default), and tunnels (`-i`, with
  `--tun-type ipip`, `gue`, or `gre`), with schedulers from `rr` to `mh`
  (Maglev hashing). keepalived adds health checks and VRRP failover.

Kubernetes is moving the same way: kube-proxy's `ipvs` mode has been
deprecated since Kubernetes 1.35, will be disabled by default from 1.40,
and is planned for removal in 1.43, in favour of `nftables` (and the
default `iptables`); Cilium replaces kube-proxy with eBPF, offering
`random` or `maglev` backend selection (a Maglev table of 16,381 entries
by default), `snat`, `dsr`, or `hybrid` modes, DSR dispatch by IP option,
IPIP, or Geneve, and optional XDP acceleration.

### Encapsulation overhead and MTU

| Encapsulation | Added bytes (IPv4 outer) | Used by |
|---|---|---|
| IP-in-IP | 20 (outer IP) | Katran, IPVS `-i` |
| GRE | 24 (IP 20 + GRE 4) | Maglev, IPVS `--tun-type gre` |
| GUE | 32 or more (IP 20 + UDP 8 + GUE 4, plus extensions) | GLB, Unimog (1,500 becomes 1,536), IPVS |
| GENEVE | 36 or more (IP 20 + UDP 8 + GENEVE 8, plus options) | AWS Gateway Load Balancer (UDP port 6081), Cilium DSR |
| VXLAN | 50 (IP 20 + UDP 8 + VXLAN 8 + inner Ethernet 14) | Azure Gateway Load Balancer, overlays |

```text
Link MTU 1,500. A client sends full-size TCP segments: MSS = 1,500 - 20 IP - 20 TCP = 1,460 bytes.
After IP-in-IP: 1,500 + 20 = 1,520 bytes > 1,500 -> cannot be forwarded without fragmenting.

Fix 1: jumbo frames inside the data center (MTU 9,000), so 1,520 fits.
Fix 2: clamp the MSS the backends advertise: 1,460 - 20 = 1,440 bytes.
Fix 3: make PMTU discovery work: ICMP "Packet Too Big" must reach the host
       that owns the connection (Cloudflare broadcasts it to every server).
```

The trap is that small requests and small responses work, so health checks
pass, while large downloads hang after the TCP handshake.

### Inside a layer 7 proxy

A full proxy does much more work per request than a forwarding plane:

1. A **worker** (an Nginx worker process, an Envoy worker thread, a
   HAProxy thread) accepts the connection; in Envoy a connection "is bound
   to a single worker thread for its entire lifetime".
2. It completes the **TLS handshake** (or resumes a session) and reads the
   SNI and ALPN to pick a certificate and HTTP version.
3. It **parses** HTTP/1.1 or decodes HTTP/2 or HTTP/3 frames, applies
   routing rules (host, path, headers), and picks a backend with the
   balancing algorithm.
4. It takes an idle connection from that worker's **pool** for the
   backend, or opens one, adds forwarding headers, and sends the request.
5. It **streams or buffers** the response (Nginx buffers by default;
   `proxy_buffering off` streams), then returns the connection to the
   pool.

![Diagram: without reuse, each of three requests through a proxy opens a new TCP and TLS connection to api-1, so every request pays a handshake and the backend sees a storm of short connections; with per-worker pools, worker 1 keeps two HTTP/1.1 connections to api-1 with one request at a time on each, and worker 2 sends many concurrent HTTP/2 streams to api-2 over one connection; a box shows that Envoy pools per worker thread per host, so 6 proxies x 4 workers x 100 hosts make 2,400 pools and at least 24 connections per host, and that nginx keepalive 32 caches 32 idle connections per worker process for the whole upstream group.](connection-pooling-and-multiplexing.svg)

**Connection pools.** Envoy documents that "each worker thread maintains
its own connection pools for each cluster", with at least one pool per
host and separate pools per protocol. Nginx's `keepalive` sets "the
maximum number of idle keepalive connections to upstream servers that are
preserved in the cache of each worker process" (32 by default since
1.29.7). HAProxy shares idle server connections between requests with
`http-reuse`, whose default `safe` mode sends the first request of a
client session on its own connection.

**Multiplexing.** HTTP/1.1 carries one request at a time per connection,
so a proxy needs as many upstream connections as concurrent requests.
HTTP/2 carries many concurrent streams on one connection, up to the
server's `SETTINGS_MAX_CONCURRENT_STREAMS`, after which Envoy marks the
connection busy and opens another. The price is head-of-line blocking at
the TCP layer: one lost packet stalls every stream on that connection.

**The arithmetic of reuse.** Without pooling, a request from a proxy in
`eu-west-1` to a backend in `us-east-1` (about 70 ms round trip) pays one
round trip for TCP and one for TLS 1.3 before sending anything: 140 ms of
pure waiting. With a warm pooled connection it pays none. Inside a zone
the round trip is well under a millisecond, but the TLS handshake still
costs CPU on both sides, which is why re-encryption without pooling is
expensive. Timeouts must line up across the pool: the proxy's idle timeout
must be shorter than the backend's keep-alive timeout, or the proxy reuses
a connection the backend is closing (see
[debugging proxy chains](../reverse-proxy/debugging-proxy-chains.md)).

### TLS: termination, passthrough, and re-encryption

![Diagram: in termination the client's TLS session ends at the load balancer, which holds the certificate, and plain HTTP crosses the internal network, so the balancer can route, retry, and run a WAF; in passthrough one TLS session runs from the client to the backend and the balancer reads only the SNI name, so the key stays on the backend and no layer 7 features exist; in re-encryption TLS session 1 ends at the balancer and a second TLS session, verified against an internal CA, reaches the backend, so the balancer sees HTTP and every hop is encrypted at the cost of two handshakes, which pooled connections keep warm.](tls-termination-modes.svg)

| | Termination | Passthrough | Re-encryption |
|---|---|---|---|
| Private key lives on | The balancer | The backends | Both (public cert on the LB, internal certs on backends) |
| Balancer sees | Full HTTP | SNI and ALPN in the ClientHello | Full HTTP |
| Routing, retries, WAF, header injection | Yes | No (SNI routing only) | Yes |
| Encrypted inside the network | No | Yes | Yes |
| Handshakes per new client connection | 1 | 1 (on the backend) | 1, plus one per new upstream connection |
| Client IP at backend | `X-Forwarded-For` | PROXY protocol or IP preservation | `X-Forwarded-For` |
| Typical use | Public web and APIs | Strict key custody, non-HTTP TLS, mTLS ending at the app | Compliance that forbids plaintext on the wire |

Three operational details:

- **Session resumption across a fleet.** TLS 1.3 resumption tickets are
  encrypted with a key on the server. If each balancer node uses its own
  random key, a client that lands on another node falls back to a full
  handshake. Distribute one ticket key file to every node (Nginx
  `ssl_session_ticket_key`, HAProxy `tls-ticket-keys`) and rotate it.
- **Verify the backend.** Re-encryption without certificate verification
  only stops passive eavesdropping. Turn verification on and pin the
  internal CA.
- **Client certificates.** Mutual TLS can end at the balancer (AWS ALB
  verify mode, NLB TLS listeners, HAProxy `verify required`) or pass
  through to the application; certificate handling is covered in
  [TLS termination and troubleshooting](../../08-devops-and-deployment/ssl-certificates/tls-termination-and-troubleshooting.md).

### The PROXY protocol, byte by byte

A balancer that does not preserve the client address can prepend a
header to the TCP stream. Version 1 is one text line, at most 107 bytes:

```text
PROXY TCP4 203.0.113.9 192.0.2.10 56324 443\r\n
```

Version 2 is binary. For TCP over IPv4 with the AWS VPC endpoint TLV,
the header built by the code in the practical examples starts:

```text
0d 0a 0d 0a 00 0d 0a 51 55 49 54 0a   12-byte signature ("\r\n\r\n\0\r\nQUIT\n")
21                                    version 2, command PROXY (0x20 = LOCAL, used by health checks)
11                                    family/transport: TCP over IPv4 (0x21 = TCP over IPv6, 0x12 = UDP over IPv4)
00 26                                 38 more bytes follow
cb 00 71 09  c0 00 02 0a              source 203.0.113.9, destination 192.0.2.10
dc 04  01 bb                          source port 56324, destination port 443
ea 00 17  01 76 70 63 65 ...          TLV type 0xEA (AWS), length 23, subtype 0x01, "vpce-..."
```

Standard TLV types include `0x01` ALPN, `0x02` authority (the SNI name),
`0x03` CRC32C, `0x04` no-op, `0x05` unique ID, `0x20` SSL information, and
`0x30` network namespace. AWS NLB adds rules worth knowing: it prepends the
header without removing any header a client already sent (so more than
one can arrive), health check connections carry the header without client
information, TLS listeners refuse incoming PROXY headers, and QUIC does not
support it. Which addresses to trust, and how to read them in Express and
Nginx, is covered in
[forward and reverse proxies](../reverse-proxy/forward-and-reverse-proxies.md).

### Preserving the client IP without a header

- **AWS NLB client IP preservation** is on by default for instance targets
  and for UDP and QUIC, off by default for IP targets with TCP or TLS. With
  it on, NAT loopback fails: a target that connects to its own internal
  NLB can be routed to itself and see errors.
- **Transparent proxying** (Linux `IP_TRANSPARENT` and TPROXY; HAProxy
  `source 0.0.0.0 usesrc clientip`) lets a full proxy connect to the
  backend using the client's address, but the backend's replies must be
  routed back through the proxy.
- **DSR and tunnels** keep the client address by design, because the
  original IP header is never rewritten.

### UDP and QUIC

UDP has no connection, so an L4 balancer treats a 5-tuple as a "flow" with
an idle timeout (DigitalOcean's UDP sessions, for example, time out after
one minute without traffic), and AWS NLB hashes UDP flows on protocol,
addresses, and ports. QUIC breaks that model: a QUIC connection survives
the client changing networks, so its 5-tuple can change mid-connection.
The IETF QUIC-LB draft (draft 22 in October 2026, not yet an RFC) lets
servers encode a server ID into the connection IDs they issue, so a
balancer can route by connection ID instead. AWS NLB already "selects a
target using the Server ID specified in the Connection ID" for its `QUIC`
and `TCP_QUIC` target groups, falling back to a flow hash for initial
packets.

### Layer 3: gateway load balancers

A **gateway load balancer** balances whole IP packets across inline
appliances (firewalls, intrusion detection) instead of across servers.
AWS Gateway Load Balancer wraps each packet in GENEVE on UDP port 6081
and sends it to an appliance, which returns it for delivery; Azure Gateway
Load Balancer chains appliances with VXLAN. Both keep every packet of a
flow on the same appliance, because a stateful firewall must see the
whole flow.

### When layer 4 beats layer 7

| Choose layer 4 when | Choose layer 7 when |
|---|---|
| The protocol is not HTTP (databases, MQTT, SMTP, game servers, DNS) | You route by host, path, header, or cookie |
| You need millions of packets per second or the lowest added latency | Requests on one HTTP/2 or gRPC connection must spread across backends |
| TLS must stay end to end (passthrough), or the key cannot leave the backend | You need retries, WAF, rate limits, auth, compression, or header rewriting |
| You want static IP addresses or to preserve the client IP without headers | You want per-request metrics, tracing, and access logs |
| Responses are large and DSR can keep them off the balancer | Backends speak a different protocol than clients (HTTP/1.1 behind HTTP/3) |

The common production answer is both: an L4 tier with consistent hashing
in front of a fleet of L7 proxies, as in the overview diagram on the
[load balancing page](../load-balancing.md).

## When to use and when not to use

| Situation | Use | Avoid |
|---|---|---|
| Public HTTPS API | L7 termination, pooled upstream connections, re-encryption if required | A TCP-mode balancer that cannot see requests |
| Video, downloads, large responses on your own hardware | L4 with DSR or tunnels | A proxy in the response path for every byte |
| Backends in another subnet or data center | Tunnel (IPIP, GUE) or full proxy | MAC-rewrite DSR, which needs one layer 2 segment |
| Strict key custody or end-to-end TLS | Passthrough with SNI routing | Terminating TLS on a shared balancer |
| Very many short connections to one backend port | Client IP preservation, more balancer addresses, or reuse | SNAT through one address (port exhaustion) |
| Kubernetes service routing at scale | nftables kube-proxy or eBPF (Cilium) | New deployments on IPVS mode, which is deprecated |
| Firewall appliances inline | A gateway load balancer | Hand-built policy routing |

## Practical examples

### Direct routing with Linux IPVS

```bash
# lvs-director.sh: VIP 192.0.2.10:443 on the director, direct routing to two real servers
sudo ip addr add 192.0.2.10/32 dev eth0
sudo ipvsadm -A -t 192.0.2.10:443 -s mh                     # Maglev hashing scheduler
sudo ipvsadm -a -t 192.0.2.10:443 -r 10.0.1.11:443 -g -w 1   # -g: gatewaying (direct routing)
sudo ipvsadm -a -t 192.0.2.10:443 -r 10.0.1.12:443 -g -w 1
sudo ipvsadm -L -n --stats                                  # connections and bytes per real server
```

```bash
# lvs-real-server.sh: on each real server, accept packets for the VIP without claiming it on the LAN
sudo sysctl -w net.ipv4.conf.all.arp_ignore=1     # answer ARP only for addresses on the receiving interface
sudo sysctl -w net.ipv4.conf.all.arp_announce=2   # never use the VIP as an ARP source address
sudo ip addr add 192.0.2.10/32 dev lo             # the VIP lives on loopback; replies leave with it as source
```

The director rewrites only the destination MAC, so the real server must
listen on the same port (443) and reply with the VIP as its source. Without
the two ARP settings, real servers answer ARP for the VIP and steal
traffic from the director. Make the sysctls permanent in
`/etc/sysctl.d/`, and use keepalived to health-check the real servers and
fail the director over with VRRP.

### SNI passthrough, termination, and re-encryption in HAProxy

```ini
# /etc/haproxy/haproxy.cfg (excerpt): route by SNI, then pass through or terminate and re-encrypt
frontend tls_in
    mode tcp
    bind :443
    tcp-request inspect-delay 5s
    tcp-request content accept if { req.ssl_hello_type 1 }       # wait for the ClientHello
    use_backend partner_passthrough if { req.ssl_sni -i partner.example.com }
    default_backend local_terminate

backend partner_passthrough
    mode tcp
    server partner1 10.0.2.21:8443 check send-proxy-v2            # TLS untouched; client IP in PROXY v2

backend local_terminate
    mode tcp
    server https_frontend 127.0.0.1:8443 send-proxy-v2            # hand over to the TLS frontend below

frontend https_terminate
    mode http
    bind 127.0.0.1:8443 accept-proxy ssl crt /etc/haproxy/certs/api.example.com.pem alpn h2,http/1.1
    option forwardfor
    default_backend api_reencrypt

backend api_reencrypt
    mode http
    balance leastconn
    http-reuse safe                                               # the default; reuse idle server connections
    server api1 10.0.1.11:3443 check ssl verify required ca-file /etc/haproxy/ca/internal-ca.pem sni str(api.internal.example.com)
    server api2 10.0.2.11:3443 check ssl verify required ca-file /etc/haproxy/ca/internal-ca.pem sni str(api.internal.example.com)
```

`req.ssl_sni` reads the server name from the ClientHello without
decrypting anything. The partner's traffic stays encrypted end to end; all
other traffic is terminated by the second frontend, which learns the real
client address through `accept-proxy`, and is re-encrypted to backends
whose certificates must chain to the internal CA.

### Re-encryption with a warm pool in Nginx

```nginx
# /etc/nginx/conf.d/taskflow-reencrypt.conf: terminate TLS, then re-encrypt to verified backends
upstream taskflow_api_tls {
    zone taskflow_api_tls 64k;
    least_conn;
    server 10.0.1.11:3443 max_fails=3 fail_timeout=10s;
    server 10.0.2.11:3443 max_fails=3 fail_timeout=10s;
    keepalive 32;                                  # idle connections cached per worker process
    keepalive_timeout 60s;                         # keep below the backends' own idle timeout
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate        /etc/nginx/tls/fullchain.pem;
    ssl_certificate_key    /etc/nginx/tls/privkey.pem;
    ssl_session_ticket_key /etc/nginx/tls/ticket.key;  # the same file on every node, or resumption fails across nodes

    location / {
        proxy_pass https://taskflow_api_tls;
        proxy_http_version 1.1;                        # needed for upstream keepalive before nginx 1.29.7
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_ssl_server_name on;                      # send SNI to the backend
        proxy_ssl_name api.internal.example.com;       # and expect this name in its certificate
        proxy_ssl_verify on;
        proxy_ssl_verify_depth 2;
        proxy_ssl_trusted_certificate /etc/nginx/tls/internal-ca.pem;
        proxy_ssl_session_reuse on;                    # resume TLS to backends (the default)
    }
}
```

This file passed `nginx -t` on nginx 1.31.10 (with test certificates).
Keep the upstream `keepalive_timeout` shorter than the backend's own idle
timeout, and distribute the same 80-byte ticket key file to every node.

### Reading the PROXY protocol in Node.js

```js
// src/net/proxy-v2.mjs: build and parse a PROXY protocol v2 header (TCP over IPv4 or IPv6)
import net from "node:net";

const SIGNATURE = Buffer.from([0x0d, 0x0a, 0x0d, 0x0a, 0x00, 0x0d, 0x0a, 0x51, 0x55, 0x49, 0x54, 0x0a]);

function ipBytes(ip) {
  if (net.isIPv4(ip)) return Buffer.from(ip.split(".").map(Number));
  const full = ip.includes("::")
    ? (() => {
        const [l, r] = ip.split("::");
        const left = l ? l.split(":") : [];
        const right = r ? r.split(":") : [];
        return [...left, ...Array(8 - left.length - right.length).fill("0"), ...right];
      })()
    : ip.split(":");
  return Buffer.from(full.flatMap((g) => [parseInt(g, 16) >> 8, parseInt(g, 16) & 0xff]));
}

export function buildV2({ srcIp, srcPort, dstIp, dstPort, tlvs = [] }) {
  const v6 = net.isIPv6(srcIp);
  const addr = Buffer.concat([ipBytes(srcIp), ipBytes(dstIp), Buffer.alloc(4)]);
  addr.writeUInt16BE(srcPort, addr.length - 4);
  addr.writeUInt16BE(dstPort, addr.length - 2);
  const tlvBuf = Buffer.concat(tlvs.map(({ type, value }) => {
    const t = Buffer.alloc(3);
    t.writeUInt8(type, 0);
    t.writeUInt16BE(value.length, 1);
    return Buffer.concat([t, value]);
  }));
  const head = Buffer.alloc(4);
  head.writeUInt8(0x21, 0);                    // version 2, command PROXY
  head.writeUInt8(v6 ? 0x21 : 0x11, 1);        // TCP over IPv6 or TCP over IPv4
  head.writeUInt16BE(addr.length + tlvBuf.length, 2);
  return Buffer.concat([SIGNATURE, head, addr, tlvBuf]);
}

// Returns { header, rest } or null if more bytes are needed; throws on a bad header.
export function parseV2(buf) {
  if (buf.length < 16) return null;
  if (!buf.subarray(0, 12).equals(SIGNATURE)) throw new Error("not a PROXY v2 header");
  const verCmd = buf[12];
  if (verCmd >> 4 !== 2) throw new Error("unsupported version");
  const family = buf[13];
  const len = buf.readUInt16BE(14);
  if (buf.length < 16 + len) return null;
  const body = buf.subarray(16, 16 + len);
  const header = { command: (verCmd & 0x0f) === 1 ? "PROXY" : "LOCAL", tlvs: [] };
  let offset = 0;
  if (family === 0x11) {                       // TCP over IPv4: 4 + 4 + 2 + 2 = 12 bytes
    header.srcIp = [...body.subarray(0, 4)].join(".");
    header.dstIp = [...body.subarray(4, 8)].join(".");
    header.srcPort = body.readUInt16BE(8);
    header.dstPort = body.readUInt16BE(10);
    offset = 12;
  } else if (family === 0x21) {                // TCP over IPv6: 16 + 16 + 2 + 2 = 36 bytes
    const hex = (b) => Array.from({ length: 8 }, (_, i) => b.readUInt16BE(i * 2).toString(16)).join(":");
    header.srcIp = hex(body.subarray(0, 16));
    header.dstIp = hex(body.subarray(16, 32));
    header.srcPort = body.readUInt16BE(32);
    header.dstPort = body.readUInt16BE(34);
    offset = 36;
  }
  while (offset + 3 <= body.length) {          // type-length-value extensions
    const type = body[offset];
    const vlen = body.readUInt16BE(offset + 1);
    header.tlvs.push({ type, value: body.subarray(offset + 3, offset + 3 + vlen) });
    offset += 3 + vlen;
  }
  return { header, rest: buf.subarray(16 + len) };
}

// A TCP server that requires the header, then echoes who the real client was
export function createProxyAwareServer(onConnection) {
  return net.createServer((socket) => {
    let pending = Buffer.alloc(0);
    socket.setTimeout(5_000, () => socket.destroy());  // a client that never sends a header
    const onData = (chunk) => {
      pending = Buffer.concat([pending, chunk]);
      try {
        const parsed = parseV2(pending);
        if (!parsed) return;                    // wait for the rest of the header
        socket.off("data", onData);
        socket.setTimeout(0);
        onConnection(socket, parsed.header, parsed.rest);
      } catch {
        socket.destroy();                       // reject connections without a valid header
      }
    };
    socket.on("data", onData);
  });
}
```

```js
// scripts/test-proxy-v2.mjs: a localhost round trip through a PROXY v2 aware server
import net from "node:net";
import { buildV2, parseV2, createProxyAwareServer } from "../src/net/proxy-v2.mjs";

const header = buildV2({
  srcIp: "203.0.113.9", srcPort: 56324, dstIp: "192.0.2.10", dstPort: 443,
  tlvs: [{ type: 0xea, value: Buffer.concat([Buffer.from([0x01]), Buffer.from("vpce-0123456789abcdef0")]) }],
});
console.log("header bytes:", header.length, parseV2(header).header.srcIp);

const server = createProxyAwareServer((socket, h, rest) => {
  const vpce = h.tlvs.find((t) => t.type === 0xea);
  socket.end(`client ${h.srcIp}:${h.srcPort} via ${vpce ? vpce.value.subarray(1) : "no endpoint"}; first bytes: ${rest}\n`);
});
server.listen(0, "127.0.0.1", () => {
  const c = net.connect(server.address().port, "127.0.0.1", () => {
    c.write(header.subarray(0, 10));                       // the header may arrive in pieces
    setTimeout(() => c.write(Buffer.concat([header.subarray(10), Buffer.from("GET / HTTP/1.1\r\n")])), 20);
  });
  c.on("data", (d) => process.stdout.write(d));
  c.on("close", () => server.close());
});
```

```bash
node scripts/test-proxy-v2.mjs
# header bytes: 54 203.0.113.9
# client 203.0.113.9:56324 via vpce-0123456789abcdef0; first bytes: GET / HTTP/1.1
```

The parser waits until the whole header has arrived, rejects connections
that do not start with the signature (a plain `GET` is closed at once),
and passes the remaining bytes to the application. In production, accept
the header only from your balancer's addresses, and expect a `LOCAL`
command with no addresses on health check connections.

### Finding an MTU problem

```bash
# Linux: does a full 1,500-byte packet reach the backend without fragmentation?
ping -M do -s 1472 -c 3 10.0.1.11     # 1472 + 8 ICMP + 20 IP = 1500 bytes
ping -M do -s 1452 -c 3 10.0.1.11     # 1480 bytes: what fits inside IP-in-IP on a 1,500 link
tracepath -n 10.0.1.11                # the path MTU hop by hop
# Clamp TCP MSS on a router or tunnel endpoint so segments fit the path
sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

If the 1,472-byte ping fails while the 1,452-byte one succeeds, something
on the path (often a tunnel) has an MTU of 1,480, and any TCP segment that
assumes 1,500 will be dropped.

## Best practices

- Choose the forwarding mode from the traffic: DSR or tunnels for large
  responses on your own network, full proxies for HTTP features.
- Make L4 backend selection a consistent hash of the packet header, so
  any balancer node and any restart give the same answer.
- Budget MTU for every encapsulation: jumbo frames inside, MSS clamping at
  the edges, and ICMP "Packet Too Big" delivered to the right host.
- Watch source-port usage when the balancer rewrites source addresses;
  add addresses or preserve the client IP before you hit the limit.
- Pool and reuse upstream connections, and calculate the total connection
  count (proxies x workers x hosts) against backend limits.
- Terminate TLS where you need HTTP; re-encrypt with verification when the
  network must not carry plaintext; share ticket keys across nodes.
- Enable the PROXY protocol on both sides at once, accept it only from the
  balancer, and remember health checks send it too.
- Prefer nftables or eBPF data planes to IPVS for new Kubernetes clusters.

## In production

- **Large downloads hang while small requests work.**
  *Detect:* transfers stall after a few kilobytes; `ping -M do -s 1472`
  fails. *Cause:* a tunnel or overlay lowered the path MTU and ICMP
  "Packet Too Big" is blocked or hashed to the wrong host. *Fix:* MSS
  clamping, jumbo frames, and ICMP delivered to the owning host.
- **New connections fail at peak with port allocation errors.**
  *Detect:* balancer metrics show port allocation errors while backends
  are idle. *Cause:* source NAT through one balancer address to one
  backend address and port. *Fix:* client IP preservation, more backend
  ports or addresses, or connection reuse.
- **Real servers answer ARP for the VIP after a reboot.**
  *Detect:* traffic bypasses the director; `arp -n` on the router shows a
  real server's MAC for the VIP. *Cause:* `arp_ignore` and `arp_announce`
  were set by hand and not persisted. *Fix:* put them in
  `/etc/sysctl.d/` and check them in the server's health check.
- **Connections reset whenever the L4 tier scales.**
  *Detect:* resets spike when balancer nodes are added or removed.
  *Cause:* ECMP rehashed flows to nodes with no state and a different
  backend choice. *Fix:* consistent hashing on all nodes, connection
  tracking, and gradual draining of nodes.
- **Backends hit their connection limit after adding proxies.**
  *Detect:* `too many connections` errors appear after a proxy
  scale-out, not after a traffic increase. *Cause:* per-worker pools
  multiply with every proxy. *Fix:* cap pool sizes, use HTTP/2 upstream
  where supported, or raise the backend limit.
- **TLS handshake CPU doubles after adding balancer nodes.**
  *Detect:* the resumption rate drops as nodes are added. *Cause:* each
  node has its own session ticket key. *Fix:* one shared, rotated ticket
  key file.
- **Every request returns 400 right after enabling the PROXY protocol.**
  *Detect:* backend logs show a request line starting with `PROXY` or
  binary garbage. *Cause:* only the balancer side was switched on. *Fix:*
  enable `accept-proxy` or `listen ... proxy_protocol` in the same change.

## Important terminology

- **VIP (virtual IP):** The address clients use, served by balancer nodes
  rather than one host.
- **DNAT / SNAT:** Rewriting the destination or the source address of a
  packet.
- **Direct server return (DSR):** Backends reply to clients without the
  balancer in the return path.
- **Encapsulation (IPIP, GRE, GUE, GENEVE, VXLAN):** Wrapping a packet in
  an extra header to carry it across a network.
- **MTU / MSS:** The largest packet a link carries, and the largest TCP
  payload a host will send.
- **Connection tracking:** A table mapping each flow to its chosen
  backend.
- **ECMP:** Router feature spreading flows over several next hops by
  hashing headers.
- **XDP:** An eBPF hook in the network driver that processes packets
  before the kernel networking stack.
- **IPVS:** The Linux kernel's layer 4 load balancer.
- **Full proxy:** A balancer that terminates the client connection and
  opens its own to the backend.
- **Connection pool:** Idle upstream connections kept for reuse.
- **TLS passthrough / re-encryption:** Forwarding TLS untouched, or
  decrypting and encrypting again toward the backend.
- **PROXY protocol:** A header at the start of a TCP stream carrying the
  original addresses.
- **QUIC connection ID:** An identifier that lets a QUIC connection
  survive address changes and lets balancers route it.

## Common mistakes and misconceptions

- Thinking "layer 4" means "faster in every case"; a user-space TCP proxy
  is still a full proxy with two connections.
- Expecting DSR to work across subnets with MAC rewriting.
- Forgetting that every tunnel lowers the usable MTU.
- Assuming connection tracking alone keeps flows stable when the
  balancer tier changes.
- Ignoring the source-port limit of a source-NAT balancer.
- Turning on re-encryption without verifying backend certificates.
- Counting upstream connections per proxy instead of per worker.
- Enabling the PROXY protocol on only one side, or accepting it from
  anyone.
- Assuming QUIC can be balanced by 5-tuple like TCP.

## Revision questions

1. Trace the source and destination addresses of a request and its reply
   through NAT, DSR, a tunnel, and a full proxy.
2. A service receives 1.5 Gbit/s of requests and sends 25 Gbit/s of
   responses. How much traffic does a full-proxy balancer carry, and how
   much does a DSR balancer carry? (26.5 Gbit/s; 1.5 Gbit/s.)
3. Why do Maglev and Katran hash every packet even though they keep a
   connection table?
4. A 25 Gbit/s link carries minimum-size 64-byte frames. How many packets
   per second is that, and how many nanoseconds does one core have per
   packet? (25e9 / 672 bits = 37.2 million per second; about 27 ns.)
5. With GUE adding 36 bytes on a 1,500-byte network, what TCP MSS must
   backends advertise to avoid fragmentation? (1,500 - 36 - 20 - 20 =
   1,424 bytes.)
6. Eight proxies each run four Envoy worker threads and send to 50
   backend hosts. How many connection pools exist, and how many
   connections does each backend hold at minimum? (1,600 pools; 32 per
   backend.)
7. Compare TLS termination, passthrough, and re-encryption on key
   location, features, and cost.
8. Why can a QUIC connection not be balanced reliably by 5-tuple, and how
   do connection IDs solve it?

## Further learning

- [Katran on GitHub](https://github.com/facebookincubator/katran)
- [Cloudflare: Unimog, Cloudflare's edge load balancer](https://blog.cloudflare.com/unimog-cloudflares-edge-load-balancer/)
- [ipvsadm manual page](https://man.archlinux.org/man/ipvsadm.8.en)
- [Cilium: Kubernetes without kube-proxy](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
- [HAProxy: the PROXY protocol specification](https://www.haproxy.org/download/3.4/doc/proxy-protocol.txt)
- [Envoy: Connection pooling](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/connection_pooling)
- [RFC 2992: Analysis of an Equal-Cost Multi-Path Algorithm](https://www.rfc-editor.org/rfc/rfc2992.html)
- [IETF draft: QUIC-LB, generating routable QUIC connection IDs](https://datatracker.ietf.org/doc/draft-ietf-quic-load-balancers/)
- [TCP and UDP](../../01-networking-and-protocols/tcp-and-udp.md) and
  [QUIC and HTTP/3](../../01-networking-and-protocols/quic-and-http3.md)
  in the Networking section
- Next: [load balancer options compared](load-balancer-options-compared.md). Back to the [load balancing overview](../load-balancing.md).
