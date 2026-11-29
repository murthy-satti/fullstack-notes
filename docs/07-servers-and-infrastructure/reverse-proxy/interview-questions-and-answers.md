# Reverse Proxy Interview Questions and Answers

These questions review forward and reverse proxies, proxying WebSockets,
SSE, and gRPC, API gateways and edge proxies, and debugging proxy
chains. Try answering each one before reading the answer.

## Forward and reverse proxies

### 1. What is the difference between a forward proxy, a reverse proxy, and a transparent proxy?

A forward proxy is chosen by the client (`HTTPS_PROXY`, browser
settings) and works for the clients behind it, hiding them from origins.
A reverse proxy is chosen by the site owner, is the address clients
connect to, and hides the servers behind it; RFC 9110 calls it a
"gateway". A transparent (interception) proxy is inserted by the network
without anyone configuring it, as in captive portals and corporate
filters.

### 2. How does a forward proxy handle HTTPS?

The client sends `CONNECT host:443`; after a `200` the proxy relays bytes
both ways and sees only the TLS handshake's SNI host name, never paths
or bodies. It can allow or deny by host and port. Reading the traffic
requires TLS interception with a CA certificate installed on every
client.

### 3. Name the main jobs of a reverse proxy.

TLS termination, routing by host and path, load balancing and failover,
buffering slow clients, request limits (size, time, rate), compression
and caching, header handling (removing hop-by-hop headers, adding
forwarding headers and request IDs), connection pooling to backends,
static files, and one access log for everything.

### 4. Why does a buffering proxy help synchronous app servers?

Without it, a worker sends a response at the client's speed: a 1 MB
response at 50 KB/s holds a worker for 20 s, so 8 workers serve 0.4
requests per second. With buffering the worker finishes in about 50 ms
and the proxy's event loop does the waiting, so the same 8 workers serve
160 requests per second. Gunicorn's documentation requires a buffering
proxy for its default sync workers for this reason.

### 5. What are hop-by-hop headers, and why do they matter?

Headers that describe one connection: `Connection` and every header it
names, `Keep-Alive`, `Proxy-Connection`, `TE`, `Transfer-Encoding`, and
`Upgrade`. RFC 9110 requires intermediaries to remove them before
forwarding. That is why a WebSocket upgrade needs explicit proxy
configuration: the `Upgrade` header is stripped by default.

### 6. What does Nginx send as the `Host` header by default, and why does it matter?

`$proxy_host`, the host from `proxy_pass`, which for an upstream group
is the group's name (for example `taskflow_api`). Backends that serve
several virtual hosts or build URLs from `Host` then misbehave, so you
almost always set `proxy_set_header Host $host`. Caddy and Traefik pass
the client's `Host` unchanged by default.

### 7. What are `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host`?

De facto headers a proxy adds because the backend's TCP peer is now the
proxy: the client and proxy addresses (appended at each hop), the scheme
the client used, and the host it asked for. They were never
standardized, so formats vary (ALB can append ports; Google Cloud
appends the client and the load balancer's own address in one step).

### 8. What is the `Forwarded` header, and why is it less common?

RFC 7239's standard header with `for`, `by`, `proto`, and `host`
parameters, one comma-separated element per proxy, for example
`Forwarded: for=192.0.2.60;proto=https`. IPv6 addresses must be quoted
and bracketed. It is cleaner, but Express's `trust proxy` reads only
`X-Forwarded-For` and Nginx has no built-in variable for it, so most
stacks still rely on the `X-Forwarded-*` family.

### 9. How do you find the real client IP safely?

Start from the TCP peer; if it is not your proxy, it is the client and
headers are ignored. Otherwise walk `X-Forwarded-For` from the right,
skipping addresses of your own proxies; the first address that is not
one of them is the client. Everything to its left was supplied by the
client. Never take the leftmost entry.

### 10. What does Express's `trust proxy` setting accept, and which value is dangerous?

`false` (default), `true`, a hop count, addresses and CIDR ranges
including the names `loopback`, `linklocal`, and `uniquelocal`, or a
function. `true` trusts everything and takes the leftmost, client-typed
address. A hop count is unsafe if the app is reachable on a shorter path.
Ranges must never include real clients: in a test with `"loopback"`, a
client connecting from the same machine could set any `req.ip`.

### 11. Which `req` properties change when Express trusts a proxy?

`req.ip` and `req.ips` (from `X-Forwarded-For`), `req.protocol` and
`req.secure` (from `X-Forwarded-Proto`), and `req.hostname` (from
`X-Forwarded-Host`). So the last trusted proxy must overwrite all three,
or a client can change the protocol and host name your app believes in.

### 12. How does the Nginx realip module work, and what does `real_ip_recursive` change?

`set_real_ip_from` lists trusted proxies, `real_ip_header` names the
header, and Nginx replaces `$remote_addr` (keeping the original peer in
`$realip_remote_addr`). With recursion off it takes the last address in
the header; with it on it skips trusted addresses and takes the first
untrusted one. Put the directives at `http` or `server` level: the module
runs before location matching.

### 13. What is the PROXY protocol, and when do you need it?

A header at the start of a TCP connection that carries the original
client and destination addresses: a text line in version 1 (at most 107
bytes, for example `PROXY TCP4 203.0.113.66 10.0.1.20 51234 443`) or a
binary block with a 12-byte signature in version 2. You need it behind
layer 4 balancers and TLS passthrough, where nobody can add HTTP headers.

### 14. What rules make the PROXY protocol safe?

The receiver must not guess whether a header is present: a port always
expects it or never does. Only trusted proxies may connect to that port.
And it must not be used on multiplexed connections that carry several
clients' requests. Enable it on the sender and the receiver in one
change, or connections fail.

### 15. Should a reverse proxy keep or strip a path prefix such as `/api`?

Keeping it (`proxy_pass http://upstream;` with no URI part) means the
same path appears in browser, proxy, and app logs, and the app mounts
its router at `/api`. Stripping it (`proxy_pass http://upstream/;`,
Caddy `handle_path`, Traefik `stripPrefix`) means the app must learn its
public prefix, for example from `X-Forwarded-Prefix`, to build links.

## Proxying WebSockets, SSE, and gRPC

### 16. How does a WebSocket connection pass through a reverse proxy?

The client sends a `GET` with `Upgrade: websocket` and `Connection:
Upgrade`. The proxy must forward both (they are hop-by-hop), the backend
answers `101 Switching Protocols`, and the proxy switches to tunnel mode,
copying bytes both ways without parsing HTTP until either side closes or
an idle timeout fires.

### 17. Show the Nginx configuration for WebSockets and explain the `map`.

```nginx
# fragment inside a location
proxy_set_header Upgrade    $http_upgrade;
proxy_set_header Connection $connection_upgrade;
proxy_read_timeout 90s;
```

The `map $http_upgrade $connection_upgrade` sets `upgrade` when the
client asked for it and an empty value otherwise. On Nginx 1.29.7 and
later, map the empty case to `''` rather than `close`, so normal
requests keep upstream keep-alive.

### 18. Why do WebSocket connections drop after exactly 60 seconds of silence?

An idle timeout: Nginx's `proxy_read_timeout` and an AWS ALB's idle
timeout both default to 60 seconds. Fix it with a heartbeat more often
than the shortest idle timeout on the path (server pings every 25 s), and
raise the timeout only on the WebSocket route.

### 19. What happens if the upgrade headers are not forwarded?

The backend receives a plain `GET` for the WebSocket path. In a local
test, Express answered `404` because no HTTP route existed, and the
browser's WebSocket client reported only a generic connection error,
which is why the symptom is confusing.

### 20. What does SSE need from a proxy?

No buffering, no compression, and no caching on the stream; a heartbeat
comment (`: ping`) every 15 to 30 seconds; HTTP/2 to browsers so many tabs
do not exhaust the six-connection HTTP/1.1 limit; and no whole-response
timeout shorter than the stream's life. The app can send
`X-Accel-Buffering: no` so Nginx stops buffering even if a location was
not configured.

### 21. In a test, `proxy_buffering on` alone did not batch SSE events. What did?

Nginx's buffering delayed only the response headers until the first
event; it still forwarded each event as it arrived. Turning on gzip for
`text/event-stream` was what batched them: all four events arrived
together after 4 seconds. With buffering off, events flowed even with
gzip on.

### 22. What does gRPC require from a proxy?

HTTP/2 on both sides (TLS with ALPN `h2`, or cleartext h2c to the
backend), passing trailers (`grpc-status` arrives after the body),
per-call rather than per-connection balancing, and stream-friendly
timeouts. In Nginx that is `grpc_pass grpc://...` (or `grpcs://`) with
`grpc_read_timeout` raised for streaming calls.

### 23. A gRPC client logs `UNAVAILABLE` with an HTML body. What happened?

A proxy answered with an HTTP error and no `grpc-status`, and the client
mapped it: gRPC maps `502`, `503`, `504`, and `429` to `UNAVAILABLE`.
The backend was down, or the proxy spoke HTTP/1.1 to it. An Nginx
`error_page` can return `grpc-status 14` so clients get a proper gRPC
error.

### 24. Why do gRPC keep-alive pings not keep a stream alive through a load balancer?

HTTP/2 `PING` frames are hop-by-hop: the proxy answers them itself, and
AWS documents that ALBs do not count them as activity for the idle
timeout. A quiet long-lived stream needs application messages or a
longer idle timeout.

### 25. Which timeouts limit a whole response rather than idle time, and why does that matter?

Envoy's route timeout (15 s by default) and Google Cloud's backend
service timeout (30 s by default) end a response after that total time
even if data keeps flowing, so SSE streams and server-streaming gRPC are
cut. Heartbeats do not help; set Envoy's route `timeout: 0s` for stream
routes, raise the backend service timeout, or make clients reconnect.

### 26. When does a WebSocket deployment need sticky sessions?

Only when a session spans several HTTP requests, such as Socket.IO's
long-polling fallback; Socket.IO's documentation says sticky sessions are
not required when clients use only the WebSocket transport. Stickiness
does not deliver messages between instances; that needs a pub/sub
backplane such as Socket.IO's Redis adapter.

### 27. How do long-lived connections complicate deploys?

They never finish, so draining has to end them: the load balancer's
deregistration delay cuts them when it expires, an Nginx reload leaves
old workers running until their connections close (bounded by
`worker_shutdown_timeout`), and the app should close sockets with code
`1001` spread over a few seconds so clients reconnect to other
instances. Slack described keeping old HAProxy processes for hours to
drain WebSockets.

### 28. How many connections does Nginx need for 20,000 WebSocket clients?

Each proxied socket uses two Nginx connections (client and upstream), so
40,000, spread across workers and counted against `worker_connections`
(default 512) and the open-file limit. Also check ephemeral ports: Linux
uses 32768 to 60999 by default, about 28,232 ports, which caps
connections from one Nginx to a single backend address and port.

### 29. What is a reconnect storm, and how does full jitter fix it?

When many clients lose connections at once and retry immediately or on
the same schedule, reconnects arrive in waves larger than the servers can
handle, and failures cause more waves. Full jitter waits a random time
between 0 and the backoff cap: 50,000 clients spread over 30 s arrive at
about 1,670 per second.

## API gateways and edge proxies

### 30. What does an API gateway add to a reverse proxy?

A consumer model: API keys and credentials, JWT validation, plans,
quotas and per-consumer rate limits, request validation and
transformation, aggregation, versioning, a developer portal, and
per-consumer analytics and billing. A reverse proxy knows connections,
hosts, and paths; a gateway knows who is calling and what they may do.

### 31. Compare a gateway, a load balancer, a service mesh, and a backend-for-frontend.

A load balancer spreads connections and checks health. A gateway handles
north-south API concerns for outside consumers. A mesh handles east-west
traffic between services: mTLS identities, retries, telemetry. A BFF is
a small service owned by a frontend team that shapes data for one client
type. Products overlap (Envoy is used in all of them), so choose by the
questions you need answered.

### 32. Describe the order of a gateway's request pipeline.

Route match, authentication, authorization and quota, rate limiting,
validation and transformation, then forwarding with timeouts, retries,
and circuit breaking, logging at every stage. Cheap and selective checks
come first, so rejected requests (`404`, `401`, `403`, `429`, `400`)
never cost the backends anything.

### 33. Why is JWT validation cheap at a gateway, and what must the gateway also do?

The gateway verifies the signature with cached public keys from the
issuer's JWKS document and checks `exp`, `iss`, and `aud`, with no call
per request. When it copies claims into headers such as `x-user-id`, it
must remove any copy sent by the client, and backends must be reachable
only through the gateway.

### 34. Compare API keys, JWTs, token introspection, and mTLS at a gateway.

API keys identify an application and are looked up in a key store. JWTs
carry signed claims about a user and are validated locally. Introspection
asks the authorization server about an opaque token, a network call per
request unless cached. mTLS identifies a partner or device by its client
certificate during the TLS handshake.

### 35. How does a token bucket rate limit work? Give numbers.

A bucket holds up to *b* tokens and refills at *r* per second; each
request takes a token and an empty bucket returns `429`. With burst 20
and rate 10 per second, a client can send 20 requests at once and then 10
per second. A `Retry-After` header tells clients when to try again.

### 36. Why do local rate-limit counters break when a gateway scales out?

Each node counts alone, so a 600-per-minute plan behind 4 round-robin
nodes allows up to 2,400 per minute. Kong's documentation notes that
local counters lose accuracy as nodes are added. Use shared counters
(Redis, a global rate-limit service) for paid limits, or consistent
hashing on the key in front of the gateway.

### 37. What is the trade-off of shared rate-limit counters?

Exact limits across nodes, at the cost of a round trip to the store on
each request and a dependency that can fail. Decide in advance whether
to fail open (allow) or closed (reject) when the store is down; most
teams fail open for rate limits and closed for authentication.

### 38. When would you choose AWS REST APIs over HTTP APIs?

When you need API keys and usage plans, per-client throttling, request
validation, AWS WAF, caching, private endpoints, or edge-optimized
endpoints. HTTP APIs are cheaper and simpler, with JWT authorizers,
private ALB, NLB, and Cloud Map integrations, and automatic deployments.
HTTP APIs allow at most 30 seconds per integration; REST APIs default to
29 seconds.

### 39. Name self-hosted gateway options and what distinguishes each.

Kong (Lua plugins on OpenResty; open-source line on 3.9.x, Enterprise and
Konnect newer), Tyk (Go, keys and quotas built in, needs Redis), Apache
APISIX (OpenResty with etcd, runtime config without reloads), KrakenD
(stateless, declarative JSON, aggregation), Envoy Gateway (Envoy driven
by the Kubernetes Gateway API), and Nginx, Caddy, or Traefik middlewares
for light needs.

### 40. Name managed gateway options and how they are billed.

AWS API Gateway (per request, REST more than HTTP; WebSocket per message
and connection minute), Azure API Management (per call on Consumption,
per unit on other tiers), Google Cloud API Gateway (per call, first 2
million a month free), Apigee (pay-as-you-go by calls and environment
hours, or subscription), and Cloudflare (plans plus add-ons such as API
Shield).

### 41. Rank gateway pricing models from cheaper to more expensive.

Open source on servers you already run; per-request serverless gateways
at low volume (Google API Gateway, AWS HTTP APIs, APIM Consumption);
feature-rich per-request products (AWS REST APIs plus cache hours);
always-on units (APIM Basic, Standard, v2, enterprise licences);
enterprise API management (Apigee, APIM Premium). Per-request pricing has
a crossover with fixed capacity at high volume.

### 42. What replaced ingress-nginx for new Kubernetes clusters?

The Kubernetes project announced that ingress-nginx received best-effort
maintenance only until March 2026, with no releases or security fixes
after that, and recommended the Gateway API, implemented by Envoy
Gateway, NGINX Gateway Fabric, Traefik, Kong, Istio, and others. Existing
deployments keep working, but should migrate.

### 43. What should never go into an API gateway?

Business logic, large file transfers through payload-limited gateways,
and the only copy of authorization rules that services also need.
Gateways should stay thin: authentication, coarse authorization, limits,
routing, and observability.

## Debugging proxy chains

### 44. How do you tell which hop generated an error?

Read the response: status code, `Server` and `Via` headers, vendor IDs
(`cf-ray`, `x-amz-cf-id`, `X-Cache: Error from cloudfront`), and the body
format. `Server: awselb/2.0` means the ALB made it, an Nginx HTML page
means Nginx made it, and a JSON body with your request ID means the app
did. Then follow the request ID inward through each hop's logs.

### 45. What does a 502 mean at Nginx, and at an ALB?

At Nginx: the upstream refused the connection, closed or reset it, sent
an invalid or too-large header, or no upstream was available; the error
log says which. At an ALB: the target sent RST or FIN with a request
outstanding, a malformed response, more than 32 KB of response headers,
or a TLS error, or the deregistration delay elapsed mid-request.

### 46. What do 504, 499, and 460 tell you?

`504` means a proxy waited too long for the next hop (Nginx
`upstream timed out ... while reading response header`; ALB target
silent past the idle timeout). `499` (Nginx) and `460` (ALB) mean the
client or the hop in front closed the connection first, so the timeout
that fired is one hop further out.

### 47. Why might Nginx return 503 for rate limiting, and why does it matter?

`limit_req` and `limit_conn` reject with `503` by default. Clients and
dashboards then treat throttling as an outage. Set `limit_req_status
429;` so clients back off correctly and monitoring separates throttling
from failure.

### 48. State the two timeout-ordering rules.

Request timeouts grow outward: each hop waits a little longer than the
hop inside it, so the innermost hop fails first with a clear error.
Keep-alive idle timeouts grow inward: each server keeps idle connections
longer than the client in front of it, so the client always closes first.

### 49. Explain the keep-alive race.

A proxy reuses a pooled connection at the moment the server's idle timer
closes it; the request crosses the server's FIN and is answered with a
TCP reset, so the proxy returns `502`. It is intermittent and follows
quiet periods. The fix is a server keep-alive timeout longer than the
proxy's idle timeout, such as Node's `keepAliveTimeout` 65 s behind an
ALB's 60 s.

### 50. Why did a local keep-alive race test fail only POST requests?

Nginx retries a request on another connection when the connection fails
(`proxy_next_upstream error`), but not a non-idempotent `POST` that
already reached the upstream. In 300 requests each, one `POST` got `502`
while all `GET`s succeeded, although the error log showed three resets
for `GET`s that Nginx retried silently.

### 51. What are Node.js's server timeout defaults?

`keepAliveTimeout` 5 s (plus `keepAliveTimeoutBuffer` 1 s, added in
24.6), `headersTimeout` 60 s, `requestTimeout` 300 s (since Node.js 18),
and `maxHeaderSize` 16 KB, answered with `431`. Behind a load balancer the
5-second keep-alive default is the one that bites.

### 52. What keep-alive timeout must a backend use behind Google Cloud's Application Load Balancer?

More than 600 seconds: Google fixes the backend keep-alive at 600 s and
documents that backends must use a longer HTTP keep-alive timeout, for
example Node's `keepAliveTimeout` 620 s.

### 53. A request with large headers fails. How do you find the hop that rejected it?

Compare limits and status codes: Nginx answers `400` "Request Header Or
Cookie Too Large" for one header over 8 KB, Node answers `431` above 16
KB in total, an ALB `400` above 16 KB per header or 64 KB in total. In a
test, three 7 KB headers passed Nginx and failed with `431` from Node;
Nginx's access log showed an upstream status of `431`, which proves the
app, not Nginx, rejected the request.

### 54. Why does Nginx return 502 "upstream sent too big header"?

The upstream's response headers did not fit `proxy_buffer_size` (one
memory page, 4 or 8 KB). Large `Set-Cookie` headers or debug headers are
typical. Shrink the headers, or raise `proxy_buffer_size` (and
`proxy_buffers`) for that location.

### 55. Why does Nginx keep proxying to an old IP address of a load balancer?

It resolves host names in `proxy_pass` and `upstream` blocks once, at
startup or reload. Use the `resolve` parameter on an upstream `server`
(open-source Nginx 1.27.3+, with a `resolver` and a `zone`), or a
variable in `proxy_pass` with a `resolver`, so names are re-resolved.

### 56. How do you bisect a proxy chain with curl?

Test each hop from the outside in: through the CDN, then the load
balancer with `--connect-to`, then one proxy instance with `--resolve`,
then the app on loopback with the `Host` and `X-Forwarded-Proto` headers
the proxy would add. `-w` with `time_connect`, `time_appconnect`, and
`time_starttransfer` shows where the time goes. The first hop where the
symptom disappears is just outside the culprit.

## Scenario-based questions

### 57. After adding a CDN, rate limiting stopped working: one attacker appears as thousands of IPs. What do you check?

**What to check first:** how the app or Nginx derives the client
address, and the raw `X-Forwarded-For` values in the logs.

**How to confirm:** the attacker's requests carry a different leftmost
`X-Forwarded-For` value each time, and the app uses `trust proxy: true`
or `split(",")[0]`.

**Likely causes and fixes:** the leftmost, client-controlled entry is
trusted. Trust exactly the CDN's published ranges (realip with
`real_ip_recursive on`, or `trust proxy` with those ranges) and lock the
origin so only the CDN can reach it. See
[forward and reverse proxies](forward-and-reverse-proxies.md).

### 58. All users share one rate limit after the API moved behind a load balancer. Why?

**What to check first:** `req.ip` in the app's logs.

**How to confirm:** every request shows the load balancer's private
address, such as `10.0.1.5`.

**Likely causes and fixes:** `trust proxy` is unset, or Nginx behind the
balancer lacks `set_real_ip_from`. Trust the balancer's range in the app
or configure the realip module in Nginx, and key rate limits on the
resulting client address. See
[forward and reverse proxies](forward-and-reverse-proxies.md).

### 59. A chat feature disconnects every user after exactly one minute without messages. What do you do?

**What to check first:** close codes in the browser (`1006`) and the
idle timeouts on each hop.

**How to confirm:** disconnects happen 60 seconds after the last frame;
Nginx's `proxy_read_timeout` or the ALB's idle timeout is 60 seconds.

**Likely causes and fixes:** no heartbeat. Send server pings every 25
seconds and raise the timeout on the WebSocket route only; check every
hop in the path, including the CDN and load balancer. See
[proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md).

### 60. A progress bar powered by SSE jumps from 0 to 100% at the end. How do you debug it?

**What to check first:** `curl -N` against the stream through each hop,
watching when lines arrive.

**How to confirm:** events arrive together at the end through the proxy
but one by one directly from the app.

**Likely causes and fixes:** compression on `text/event-stream`, a
proxy cache, buffering in a CDN, or Express's `compression` middleware.
Turn off buffering and compression for the stream, send
`X-Accel-Buffering: no`, and call `res.flush()` if compression middleware
stays. See [proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md).

### 61. SSE streams behind an Envoy-based gateway close after 15 seconds even though events flow every second. Why?

**What to check first:** the route's `timeout` setting.

**How to confirm:** every stream ends at the same duration regardless of
activity, and the access log shows `UT` (upstream request timeout).

**Likely causes and fixes:** Envoy's route timeout (15 s default) limits
the whole response. Set `timeout: 0s` with an `idle_timeout` for the
stream route, and let clients resume with `Last-Event-ID`. See
[proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md).

### 62. After a deploy, the new WebSocket servers fall over and the deploy turns into an outage. What happened?

**What to check first:** the rate of connection attempts and
authentication calls around the deploy.

**How to confirm:** waves of reconnects at 1, 2, 4, and 8 seconds after
the old instances closed their sockets, each far above capacity.

**Likely causes and fixes:** a reconnect storm with no jitter. Add
exponential backoff with full jitter in clients, spread close frames
during draining, and rate-limit upgrades at the proxy. See
[proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md).

### 63. Partners exceed their plan by about 4x after the gateway was scaled to 4 nodes. Why?

**What to check first:** the rate-limit plugin's counter policy.

**How to confirm:** counters are local (Kong `policy: local`, or Nginx
`limit_req`), and traffic is spread round robin.

**Likely causes and fixes:** each node enforces the full limit. Use
shared counters (Redis policy, Envoy Gateway global rate limits) for paid
plans, or consistent hashing on the key. See
[API gateways and edge proxies](api-gateways-and-edge-proxies.md).

### 64. A security review finds that any user can impersonate another by sending `x-user-id`. How did this happen?

**What to check first:** whether the gateway removes client-supplied
identity headers, and whether the backend is reachable without the
gateway.

**How to confirm:** a request sent directly to the service, or through
the gateway on a route without the auth policy, with a forged header is
accepted.

**Likely causes and fixes:** the gateway sets the header from the
verified token but does not strip incoming copies, or network rules let
traffic bypass it. Overwrite or remove the header on every route, and
allow only the gateway (or mesh identities) to reach the service. See
[API gateways and edge proxies](api-gateways-and-edge-proxies.md).

### 65. The API returns a few 502s per hour, mostly on POST and after quiet periods. What do you check?

**What to check first:** the app's keep-alive timeout compared with the
proxy's idle timeout, and the proxy's error log.

**How to confirm:** ALB logs show `502` with target status `-`; Nginx
logs connection resets while reading the response header; Node runs with
the 5-second default.

**Likely causes and fixes:** the keep-alive race. Set
`server.keepAliveTimeout` above the proxy's idle timeout (65 s behind
60 s; 620 s behind Google Cloud). See
[debugging proxy chains](debugging-proxy-chains.md).

### 66. An export endpoint runs three times per click and the user still gets 504. Why?

**What to check first:** the timeouts and retry behaviour of every hop
in front of the app.

**How to confirm:** the app logs the export starting every 30 seconds;
CloudFront's response timeout is 30 s with 3 connection attempts, and the
request is a `GET`.

**Likely causes and fixes:** the CDN gives up first and retries the
`GET`. Make the export asynchronous (`202` with a job URL), or order
timeouts inside out and stop work when the client disconnects. See
[debugging proxy chains](debugging-proxy-chains.md).

### 67. Some users get 400 errors on every page, others never. What do you look for?

**What to check first:** the error page and the size of those users'
`Cookie` headers.

**How to confirm:** Nginx's "Request Header Or Cookie Too Large" page,
or `431` from the app; the affected users carry many or large cookies.

**Likely causes and fixes:** a header limit at one hop (Nginx 8 KB per
header, Node 16 KB total, ALB 16 KB per header). Remove or shrink cookies
and tokens; raise limits from the outside in only if needed. See
[debugging proxy chains](debugging-proxy-chains.md).

### 68. After moving TLS to the load balancer, the browser reports too many redirects. How do you fix it?

**What to check first:** the `Location` header of the redirects and
whether the app sees `X-Forwarded-Proto`.

**How to confirm:** every response is a `301` to the same HTTPS URL, and
the app's `req.secure` is false.

**Likely causes and fixes:** the app redirects HTTP to HTTPS but sees
plain HTTP from the balancer, or a CDN in "Flexible" mode talks HTTP to
an origin that forces HTTPS. Trust the balancer's `X-Forwarded-Proto`,
redirect only at the edge, or use strict TLS to the origin. See
[debugging proxy chains](debugging-proxy-chains.md).

### 69. Hours after an internal load balancer was recreated, Nginx in front of it times out until someone reloads it. Why?

**What to check first:** the upstream address in Nginx's error log
compared with what the name resolves to now.

**How to confirm:** `connect() failed` or `upstream timed out` to an IP
that the name no longer returns.

**Likely causes and fixes:** Nginx resolved the name once. Add
`resolve` to the upstream server with a `resolver` and `zone`, or use a
variable in `proxy_pass`. See [debugging proxy chains](debugging-proxy-chains.md).

### 70. During an outage, backend traffic is several times higher than client traffic. What is going on?

**What to check first:** retry settings at the client, the CDN, the
gateway, and the proxy.

**How to confirm:** multiple upstream attempts per request in proxy logs
(comma-separated `$upstream_status` values), repeated request IDs, and
CDN retries for `GET`s.

**Likely causes and fixes:** retry amplification: 3 client attempts x 3
CDN attempts x 2 proxy tries = up to 18 backend requests per action.
Retry at one layer with a budget, backoff, and jitter. See
[debugging proxy chains](debugging-proxy-chains.md).

## Further learning

- [Reverse proxy overview](../reverse-proxy.md)
- [Forward and reverse proxies](forward-and-reverse-proxies.md) ·
  [Proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md) ·
  [API gateways and edge proxies](api-gateways-and-edge-proxies.md) ·
  [Debugging proxy chains](debugging-proxy-chains.md)
- [Reverse proxy cheat sheet](cheat-sheet.md)
- [Load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md)
