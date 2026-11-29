# Reverse Proxy

A reverse proxy is a server that accepts requests on behalf of one or more
backend servers and forwards them over its own connections. To the client
it looks like the website itself: the client resolves `api.example.com`,
opens a TLS connection to the proxy, and never learns that the response
came from a Node.js process on `127.0.0.1:3001`. HTTP's own specification
calls it a "gateway (a.k.a. 'reverse proxy')": an intermediary that acts
as the origin server toward clients and forwards requests inward. Nginx,
HAProxy, Caddy, Traefik, Envoy, every cloud load balancer, every CDN, and
every API gateway are reverse proxies with different extras on top.

## What a reverse proxy provides

- **One front door:** one IP address, one certificate, and one place to
  route `app.example.com`, `api.example.com`, and `/ws/` to different
  backends, which stay on private addresses.
- **TLS termination:** the proxy holds the certificate and decrypts, so
  application servers speak plain HTTP on a private network (or are
  re-encrypted to; see
  [TLS termination](../08-devops-and-deployment/ssl-certificates/tls-termination-and-troubleshooting.md)).
- **Protection for the application:** buffering of slow clients, request
  size limits, timeouts, rate limits, and a place to drop bad traffic
  before it costs a Node.js event-loop turn.
- **Load balancing and failover:** spreading requests over instances and
  retrying when one refuses connections.
- **Performance:** compression, caching, HTTP/2 and HTTP/3 toward
  clients, and pooled keep-alive connections toward backends.
- **Observability:** one access log with timings for every request, and
  a request ID that follows the request through every service.

## How a typical reverse proxy works

1. DNS for `api.example.com` points at the proxy (or at a CDN or load
   balancer in front of it).
2. The client opens TCP and TLS to the proxy; the proxy picks a
   certificate by SNI and finishes the handshake.
3. The proxy reads the request and picks a route by host name and path.
4. It rewrites the request for the backend: removes hop-by-hop headers
   such as `Connection`, sets `Host`, appends the client address to
   `X-Forwarded-For`, and sets `X-Forwarded-Proto` and a request ID.
5. It sends the request over a pooled connection to one backend instance,
   waiting at most the connect and read timeouts.
6. It reads the response (usually into buffers), may compress or cache
   it, and sends it to the client at whatever speed the client can take.

![Diagram: a client sends HTTPS on port 443 to a reverse proxy that terminates TLS, routes by host and path, adds X-Forwarded headers, buffers slow clients, compresses and caches, enforces limits and timeouts, and pools upstream connections; requests for app.example.com go to the static web build, requests for api.example.com go to the TaskFlow API pool on 127.0.0.1 ports 3001 and 3002, and requests for /ws/ with an Upgrade header go to the realtime WebSocket service; responses return through the proxy; each upstream request carries X-Forwarded-For, X-Forwarded-Proto, and X-Request-Id; clients see one host and one certificate while backends stay private.](reverse-proxy-overview.svg)

## Practical example

TaskFlow Web and TaskFlow API on one host name, so the browser calls
`/api/` on its own origin and needs no CORS:

```nginx
# /etc/nginx/conf.d/app.example.com.conf: static SPA plus a same-origin API route
upstream taskflow_api {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

server {
    listen 443 ssl;
    http2 on;
    server_name app.example.com;
    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    root /srv/taskflow-web/current;            # the Vite build output
    location / {
        try_files $uri /index.html;            # SPA fallback for client-side routes
    }

    location /api/ {
        proxy_pass http://taskflow_api;        # no URI part: /api/tasks arrives as /api/tasks
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;   # overwrite: Express trusts it once it trusts the proxy
        proxy_set_header X-Request-Id      $request_id;
    }
}
```

In the Express app, `app.set("trust proxy", "loopback")` makes `req.ip`
the real client address and `req.protocol` `https`, because the only
peer it trusts is the proxy on `127.0.0.1`; the proxy overwrites
`X-Forwarded-Host` so a client cannot change `req.hostname`. Check the result from
outside with `curl -sv https://app.example.com/api/health`: the response
comes from the proxy's TLS endpoint, and the app's log line shows the
same `X-Request-Id` the proxy wrote to its access log.

## Reverse proxy topic map

**How proxies work**

- [Forward and reverse proxies](reverse-proxy/forward-and-reverse-proxies.md):
  forward, reverse, and transparent proxies, the headers a proxy changes,
  the PROXY protocol, real client IPs without spoofing, and host and
  path routing.

**Long-lived connections**

- [Proxying WebSockets, SSE, and gRPC](reverse-proxy/proxying-websockets-sse-and-grpc.md):
  upgrades, buffering, HTTP/2 and gRPC, idle timeouts in every proxy and
  cloud load balancer, and scaling real-time servers.

**Gateways at the edge**

- [API gateways and edge proxies](reverse-proxy/api-gateways-and-edge-proxies.md):
  what a gateway adds, gateway versus proxy versus mesh, and Kong, Tyk,
  Envoy Gateway, Traefik, KrakenD, APISIX, AWS, Azure, Google, and
  Cloudflare compared.

**Operations**

- [Debugging proxy chains](reverse-proxy/debugging-proxy-chains.md):
  which hop sent the 502, 503, or 504, timeout ordering, keep-alive
  races, header limits, redirect loops, and the tools.

**Review:** [interview questions and answers](reverse-proxy/interview-questions-and-answers.md) · [cheat sheet](reverse-proxy/cheat-sheet.md)

## Developer perspective and common misconceptions

Most production requests cross three or four proxies (CDN, cloud load
balancer, Nginx or an ingress, sometimes a sidecar) before they reach
your code. Each one has its own timeouts, header limits, buffering, and
idea of who the client is, and most "the API is broken" incidents are a
disagreement between two of them. Know what each hop changes, configure
the app to trust exactly the hops you own, and log a request ID at every
hop. The proxy software itself is covered in [Nginx](nginx.md),
balancing across many servers in [load balancing](load-balancing.md),
and edge caching in [CDN](cdn.md).

- "A reverse proxy is a security product." It hides backend addresses
  and can enforce limits, but authentication, authorization, and input
  validation still belong to the application.
- "`X-Forwarded-For` tells me the client's IP." Its leftmost entry is
  whatever the client typed; only the entries your own proxies appended
  are facts.
- "The proxy adds latency, so skip it." On a warm keep-alive connection
  over loopback the extra hop costs well under a millisecond, and
  buffering, pooling, and compression usually make the whole request
  faster.
- "Forward and reverse proxies are the same software." Often they are
  (Nginx can be both), but a forward proxy works for clients that chose
  it, while a reverse proxy works for servers and is invisible to
  clients.
- "A 502 means the app crashed." It means some proxy got an invalid
  response or a closed connection from the next hop, which is just as
  often a keep-alive timeout mismatch.

## Further learning

- [RFC 9110, section 3.7: Intermediaries](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.7)
- [nginx: ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [Express: Behind proxies](https://expressjs.com/en/guide/behind-proxies.html)
- [Cloudflare: What is a reverse proxy?](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)
- [Load balancers in depth](../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md)
- [Reverse proxy interview questions and answers](reverse-proxy/interview-questions-and-answers.md)
