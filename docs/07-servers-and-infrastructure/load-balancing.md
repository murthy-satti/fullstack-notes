# Load Balancing

A load balancer gives clients one stable address and spreads their
connections or requests across a pool of servers, choosing a server for
each one with an algorithm, skipping servers that fail health checks, and
letting servers join and leave without clients noticing. It can be a few
lines of Nginx or HAProxy configuration, a managed cloud service such as
an AWS Application Load Balancer, an eBPF program on every server of a
data center, or a library inside the client. This subject explains how the
choice is made (the algorithms and their math), how packets and requests
actually travel through layer 4 and layer 7 balancers, and which product
to pick.

## What load balancing provides

- **Capacity:** N servers serve roughly N times the traffic of one, as
  long as the algorithm keeps them evenly busy.
- **Availability:** a failed server is removed in seconds, and the
  balancer itself runs as a redundant fleet.
- **Lower latency:** a good algorithm avoids queues; at 80% utilization,
  sending each request to the backend with the fewest requests in flight
  cut mean latency from 50 ms to 14 ms in the simulation on the
  algorithms page.
- **Safe change:** draining, slow start, and weights let you deploy,
  canary, and replace servers without errors.
- **One place for cross-cutting work:** TLS termination, routing by host
  or path, client address forwarding, retries, and metrics.

## How a typical load balancer works

Large services stack several balancing decisions; small ones use only the
last two:

1. **DNS or anycast** gives every client the same virtual IP address
   (VIP), here `203.0.113.10` for `api.example.com`.
2. **Routers** spread packets for the VIP across several layer 4 (L4)
   nodes with equal-cost multipath (ECMP), hashing each packet's 5-tuple.
3. **L4 nodes** pick a layer 7 proxy per connection with a consistent
   hash, so every node makes the same choice for the same connection,
   and they forward packets without terminating TCP.
4. **L7 proxies** terminate TLS, parse each HTTP request, route it by
   host and path, and pick an instance per request with an algorithm
   such as least outstanding requests, reusing pooled connections.
5. **Health checks** (active probes and passive outlier detection) keep
   failing instances out of the pool.

![Diagram: DNS returns the virtual IP 203.0.113.10 for api.example.com; clients send packets to it; routers spread them with ECMP over three layer 4 nodes that share the same hash table, so any node sends a connection to the same layer 7 proxy; three layer 7 proxies terminate TLS, choose an instance for each request, and keep pooled connections; four healthy API instances with 1 to 3 requests in flight receive traffic while a fifth, failing its checks, is ejected; the five steps are DNS or anycast, ECMP, L4 per connection, L7 per request, and healthy instances only.](load-balancing-overview.svg)

## Practical example

A working layer 7 balancer fits in a page of Node.js. It picks the backend
with the fewest requests in flight, keeps pooled connections to the
backends, ejects a backend after three failures, and fails open when none
are left:

```js
// tiny-lb.mjs: a small layer 7 load balancer for learning (Node.js 22+), localhost only
import http from "node:http";

const backends = (process.env.BACKENDS ?? "127.0.0.1:4001,127.0.0.1:4002,127.0.0.1:4003")
  .split(",")
  .map((addr) => ({ addr, inflight: 0, failures: 0, ejectedUntil: 0 }));
const agent = new http.Agent({ keepAlive: true, maxSockets: 100 }); // pooled backend connections

function pick() {
  const now = Date.now();
  const healthy = backends.filter((b) => b.ejectedUntil <= now);
  const pool = healthy.length > 0 ? healthy : backends;              // fail open
  return pool.reduce((best, b) => (b.inflight < best.inflight ? b : best)); // least outstanding
}

http.createServer((req, res) => {
  const b = pick();
  const [host, port] = b.addr.split(":");
  b.inflight++;
  const upstream = http.request(
    { host, port, method: req.method, path: req.url, agent, timeout: 2_000,
      headers: { ...req.headers, "x-forwarded-for": req.socket.remoteAddress } },
    (up) => {
      b.failures = up.statusCode >= 500 ? b.failures + 1 : 0;
      res.writeHead(up.statusCode, { ...up.headers, "x-backend": b.addr });
      up.pipe(res);
      up.on("end", () => { b.inflight--; });
    },
  );
  upstream.on("timeout", () => upstream.destroy(new Error("upstream timeout")));
  upstream.on("error", () => {
    b.inflight--;
    b.failures++;
    if (!res.headersSent) res.writeHead(502).end("bad gateway\n");
  });
  if (b.failures >= 3) b.ejectedUntil = Date.now() + 10_000;         // passive health check
  req.pipe(upstream);
}).listen(8080, "127.0.0.1");
```

With three local backends answering in 20, 20, and 200 ms and ten clients
sending 300 requests in total, a test run sent 160 and 117 requests to the
fast backends and only 23 to the slow one; round robin would have sent 100
to each and made a third of all users wait ten times longer. Production
balancers add what this sketch lacks: retries, active health checks,
timeouts per phase, TLS, and HTTP/2.

## Load balancing topic map

**How the choice is made**

- [Load balancing algorithms](load-balancing/load-balancing-algorithms.md):
  round robin to Maglev, with the math, simulations, and runnable code.

**How traffic flows**

- [Layer 4 and layer 7 internals](load-balancing/layer-4-and-layer-7-internals.md):
  NAT, direct server return, tunnels, full proxies, IPVS, XDP, ECMP,
  connection pools, TLS modes, and the PROXY protocol on the wire.

**What to run**

- [Load balancer options compared](load-balancing/load-balancer-options-compared.md):
  HAProxy, Nginx, Envoy, Traefik, cloud load balancers, budget providers,
  Cloudflare, F5, NetScaler, and DNS-based balancing.

**Operating balancers** (DevOps section)

- [Load balancing and multi-server architecture](../08-devops-and-deployment/load-balancing-and-multi-server.md):
  health checks, draining, sticky sessions, global traffic, autoscaling,
  and case studies.

**Review:** [interview questions and answers](load-balancing/interview-questions-and-answers.md) · [cheat sheet](load-balancing/cheat-sheet.md)

## Developer perspective and common misconceptions

Pick the algorithm from how your requests behave, and the product from
your protocol and your team; then test both with a load test.

- "Round robin is fair." It is fair in requests, not in work: one slow
  backend or one expensive request type creates queues that a
  load-aware algorithm avoids.
- "Least connections always wins." Many balancers acting on stale load
  numbers herd onto the same backend; power of two choices was designed
  for exactly that case.
- "Consistent hashing balances load." It keeps keys in place when servers
  change; hot keys still overload one server unless loads are bounded.
- "A layer 4 balancer is just a faster layer 7 one." It cannot see
  requests, so HTTP/2 and gRPC traffic stays pinned to one backend per
  connection.
- "The load balancer makes the app scalable." Shared state, the database,
  and timeouts still decide that; see
  [from one server to many](../08-devops-and-deployment/load-balancing-and-multi-server/from-one-server-to-many.md).

## Further learning

- [Google SRE book: Load Balancing in the Datacenter](https://sre.google/sre-book/load-balancing-datacenter/)
- [Envoy: Load balancing](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancing)
- [HAProxy configuration manual](https://docs.haproxy.org/3.4/configuration.html)
- [Nginx: Using nginx as HTTP load balancer](https://nginx.org/en/docs/http/load_balancing.html)
- [AWS: What is Elastic Load Balancing?](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- Related: [reverse proxy](reverse-proxy.md), [Nginx](nginx.md), and [CDN](cdn.md)
