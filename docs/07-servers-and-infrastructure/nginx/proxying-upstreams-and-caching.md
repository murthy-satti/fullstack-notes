# Proxying, Caching and Protecting Upstreams

Most Nginx servers exist to sit in front of an application. This lesson
covers that role for TaskFlow API: how `proxy_pass` rewrites the URI and
headers, how upstream groups, keep-alive, timeouts, buffers, and retries
behave (including what changed in 2026), how `proxy_cache` and
one-second microcaching absorb load, and how Nginx protects the app with
rate and connection limits, IP rules, basic auth, `auth_request`,
security headers, and request size limits. The rate-limit and cache
numbers on this page were measured on nginx 1.31.10.

Neighbouring lessons go deeper on related ground:
[forward and reverse proxies](../reverse-proxy/forward-and-reverse-proxies.md)
(trusting `X-Forwarded-For`, the realip module),
[proxying WebSockets, SSE and gRPC](../reverse-proxy/proxying-websockets-sse-and-grpc.md),
[load balancing algorithms](../load-balancing/load-balancing-algorithms.md),
[rate limiting and throttling](../../03-backend-development/backend-concepts/rate-limiting-and-throttling.md)
(the algorithms and app-level limits), and
[edge protection: WAF, DDoS, and bots](../../08-devops-and-deployment/devsecops-and-cloud-security/edge-protection-waf-ddos-and-bots.md).

## Why it matters

The proxy layer decides whether a slow phone ties up a Node.js process,
whether a deploy produces 502s, whether a cache stampede takes the
database down, whether a credential-stuffing bot gets 10 or 10,000
guesses a minute, and whether one location quietly drops HSTS. Each of
those is a single directive. Getting them right needs the mechanism:
what a timeout actually measures, when a retry is safe, what `burst`
really allows, and which headers are lost by inheritance.

## Real-world usage

- **nginx 1.29.7 (March 2026)** changed proxy defaults: "now the
  keepalive directive in the upstream block is enabled by default",
  `proxy_http_version` defaults to 1.1, and the `Connection` header is
  no longer sent ([nginx CHANGES](https://nginx.org/en/CHANGES)).
  Ubuntu 26.04 still ships 1.28.3, so both behaviours are in production
  today.
- **The nginx limit_req documentation** describes the "leaky bucket"
  method and sizes it: a state takes 64 bytes on 32-bit and 128 bytes
  on 64-bit platforms, so one megabyte holds about 16,000 or 8,000
  states
  ([ngx_http_limit_req_module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)).
- **The nginx cache documentation** sizes the key zone at "about 8
  thousand keys" per megabyte, and reserves cache purging
  (`proxy_cache_purge`) for the commercial NGINX Plus
  ([ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)).
- **F5** ended its packaged NGINX ModSecurity WAF on 31 March 2024 and
  now sells F5 WAF for NGINX (formerly NGINX App Protect WAF), so
  open-source Nginx users rely on Nginx's own limits plus a CDN or
  cloud WAF for application-layer attacks.

**Popular tools and providers:** Nginx and NGINX Plus, HAProxy, Envoy,
Traefik, Varnish (a dedicated HTTP cache), Cloudflare and other CDN
WAFs, AWS WAF, OAuth2 Proxy (behind `auth_request`), and the MDN HTTP
Observatory for checking security headers.

## How it works

### How proxy_pass builds the upstream request

![Diagram: six verified cases from client request through location and proxy_pass to the URI the upstream receives: /api/tasks?x=1 with location /api/ and proxy_pass http://app becomes /api/tasks?x=1 unchanged; with proxy_pass http://app/ the prefix is replaced by a slash, giving /tasks?x=1; with proxy_pass http://app/v1/ it becomes /v1/tasks?x=1; with proxy_pass http://app/v1 and no trailing slash it becomes /v1tasks, a trap; a regex location with proxy_pass http://app/x/$1 sends /x/tasks and loses the query string, a trap; and rewrite with break plus proxy_pass without a URI sends the rewritten /internal/tasks?x=1.](nginx-proxy-pass-uri-mapping.svg)

The rule: if `proxy_pass` contains a URI part (anything after the host,
even a single `/`), the part of the normalized URI that matched the
`location` is replaced by it; without a URI part, the request URI is
passed as the client sent it. Regex and named locations cannot have a
URI part, and when `proxy_pass` contains variables the value is used
as written, so `proxy_pass http://app/x/$1$is_args$args;` is needed to
keep the query string. All six rows were checked against a backend that
echoed the URI it received.

Headers are rewritten too:

| Header to the upstream | Default | Usually set to |
|---|---|---|
| `Host` | `$proxy_host` (the upstream name, such as `taskflow_api`) | `$host` |
| `Connection` | `close` before 1.29.7; not sent from 1.29.7 | nothing on 1.29.7+, `""` before |
| `X-Forwarded-For` | not added | `$proxy_add_x_forwarded_for` |
| `X-Forwarded-Proto` | not added | `$scheme` |
| `X-Request-Id` | not added | `$request_id` |

Verified: with no `proxy_set_header`, a Node.js backend behind an
upstream named `echo` received `Host: echo`, which breaks virtual
hosting and absolute URLs in the app. From the response,
Nginx strips `Date`, `Server`, `X-Pad`, and `X-Accel-*` headers
(`proxy_hide_header` adds more, such as `X-Powered-By`) and rewrites
`Location` redirects that point at the upstream (`proxy_redirect
default`).

### Upstream groups and keep-alive

```nginx
# /etc/nginx/conf.d/taskflow-upstream.conf: two local instances with keep-alive
upstream taskflow_api {
    zone taskflow_api 64k;                          # state shared by all workers
    server 127.0.0.1:3001 max_fails=3 fail_timeout=10s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=10s;
    keepalive 32;                                   # the default from 1.29.7; explicit for 1.28
    keepalive_timeout 60s;                          # below Node's keepAliveTimeout
}
```

Server parameters: `weight` (default 1), `max_fails` (default 1) failed
attempts within `fail_timeout` (default 10 s) mark a server unavailable
for `fail_timeout`; `backup`, `down`, `max_conns`; `resolve` to follow
DNS changes (open source since 1.27.3); `route` and `drain` with
`sticky` (open source since 1.29.6). Health checking in open-source
Nginx is passive (real requests failing); active probes need NGINX
Plus, Angie PRO, or HAProxy. Balancing methods are compared in
[load balancing algorithms](../load-balancing/load-balancing-algorithms.md).

Keep-alive to upstreams avoids a TCP handshake per request. Measured
with four sequential requests to a Node.js backend that reported the
source port of each connection:

| Version and configuration | HTTP to backend | `Connection` header | Connections used |
|---|---|---|---|
| 1.28.3, `upstream` block, defaults | 1.0 | `close` | 4 (new port each time) |
| 1.28.3, `keepalive 8`, `proxy_http_version 1.1`, `Connection ""` | 1.1 | none | 1 |
| 1.31.10, `upstream` block, defaults | 1.1 | none | 1 |
| 1.31.10, `proxy_pass http://127.0.0.1:3001` (no upstream block) | 1.1 | none | 4 |

So the new default applies to `upstream` groups: a bare address in
`proxy_pass` still opens a connection per request. Two more rules:

- The `keepalive` number is the **idle connections cached per worker**,
  not a cap on connections.
- **Close order matters.** Node.js closes idle connections after
  `keepAliveTimeout`, 5 seconds by default. If Nginx keeps them for 60
  seconds, it sometimes sends a request on a socket Node is closing, and
  the client gets a 502 (`upstream prematurely closed connection`). Set
  Node's `keepAliveTimeout` above Nginx's upstream `keepalive_timeout`
  (TaskFlow uses 65 seconds), so Nginx always closes first.

`proxy_http_version 2` (1.29.4) speaks HTTP/2 to backends, useful for
gRPC-style services; WebSockets, SSE, and `grpc_pass` are covered in the
reverse proxy subject.

### Timeouts

| Directive | Default | What it measures |
|---|---|---|
| `proxy_connect_timeout` | 60s (cannot usually exceed 75 s) | Establishing the TCP connection |
| `proxy_send_timeout` | 60s | Between two successive writes to the upstream |
| `proxy_read_timeout` | 60s | Between two successive reads from the upstream |
| `client_header_timeout`, `client_body_timeout` | 60s | Reading the request header; between two body reads (then 408) |
| `send_timeout` | 60s | Between two successive writes to the client |
| `keepalive_timeout` | 75s | Idle client keep-alive connection |

None of these is a total request deadline. Worked example: a CSV export
that streams one line every 20 seconds for 10 minutes never hits a 60 s
`proxy_read_timeout`, while a report that computes for 90 seconds before
sending its first byte gets a 504 at 60 seconds. On loopback, a 2 s
`proxy_connect_timeout` fails over quickly when an instance is down.
Order timeouts so the outer hop waits longest (CDN, then load balancer,
then Nginx, then the app's own deadline); the full chain is worked
through in
[debugging proxy chains](../reverse-proxy/debugging-proxy-chains.md).

### Buffering

With `proxy_buffering on` (the default), Nginx reads the response from
the app as fast as the app sends it, into `proxy_buffer_size` (one
memory page, 4 or 8 KB, for the header) and `proxy_buffers` (8 x 4 or
8 KB), spilling to a temporary file up to `proxy_max_temp_file_size`
(1024 MB), and then feeds the client at the client's speed.

```text
A 2 MB report to a phone on a 1 Mbit/s link:
  sending to the client takes 2 x 8 / 1 = 16 s
  without buffering: the Node.js response stays open for 16 s
  with buffering: loopback delivers 2 MB to Nginx in milliseconds,
                  the app is free, Nginx spends 16 s feeding the phone
```

`proxy_request_buffering on` similarly reads the whole upload before
contacting the app, so a slow upload never occupies it (and a request
can be retried on another server). Turn response buffering off for
Server-Sent Events and streaming AI responses (`proxy_buffering off`,
or the app sends `X-Accel-Buffering: no`), and request buffering off
only for very large streamed uploads. An app that sends a large header
(big cookies or JWTs) triggers `upstream sent too big header`: raise
`proxy_buffer_size`.

### Retries and their idempotency risk

`proxy_next_upstream` (default `error timeout`) sends a failed request
to the next server when connecting, sending, or reading the response
**header** fails. Rules worth knowing:

- Non-idempotent requests (POST, LOCK, PATCH) are not retried once
  they reached an upstream, unless you add `non_idempotent`.
- Nothing is retried after Nginx started sending the response to the
  client.
- `http_502`, `http_503`, `http_504`, `http_500`, and `http_429` are
  retry (and failure) conditions only if listed; `http_404` and
  `http_403` never count as failures.
- `proxy_next_upstream_tries` and `_timeout` default to 0 (no limit
  other than the number of servers); set them.

The risk is in `timeout`: a GET whose handler has side effects (sends an
email, increments a counter) can run twice if the first server was just
slow. Retries also multiply: three layers (CDN, load balancer, Nginx)
with three attempts each can turn one user request into 27 database
calls during an outage. Retry in one layer, once, for connection
failures, and make writes idempotent with idempotency keys.

### proxy_cache and microcaching

`proxy_cache_path` defines an on-disk cache plus a shared-memory key
zone (about 8,000 keys per MB); the cache manager evicts files beyond
`max_size` and entries unused for `inactive` (default 10 minutes, even
if still fresh). The default key is `$scheme$proxy_host$request_uri`.

What gets cached: `GET` and `HEAD` responses, for the time set by, in
priority order, `X-Accel-Expires`, then `Cache-Control` or `Expires`,
then `proxy_cache_valid`. Responses with `Set-Cookie`, `Vary: *`, or
`Cache-Control: private`, `no-cache`, or `no-store` are not cached.
Nginx does **not** look at the request's `Authorization` or `Cookie`
headers when deciding (verified: a response fetched with one bearer
token was served as a `HIT` to a request with another), so caching a
per-user endpoint leaks data unless you exclude it with
`proxy_no_cache` and `proxy_cache_bypass`, or only cache public paths.

![Diagram: 100 simultaneous requests for one URL with a 300 ms backend and proxy_cache_valid 200 1s; with a cold cache and no lock, all 100 are misses and all 100 reach the backend; with proxy_cache_lock on, 1 miss goes to the backend while 99 wait for the lock and are then hits, all done by about 570 ms; with an expired entry, proxy_cache_use_stale updating and proxy_cache_background_update answer all 100 from the old copy within about 100 ms, 1 as STALE and 99 as UPDATING, while 1 background request refreshes the entry; backend requests: 100, 1, and 1 per expiry.](nginx-cache-lock-and-stale.svg)

**Microcaching** caches dynamic but public responses for about a second.
Measured with 100 simultaneous requests and a 300 ms backend:

| Setup | Backend requests | Client experience |
|---|---|---|
| Cold cache, no lock | 100 | Every request waited for the backend |
| `proxy_cache_lock on` | 1 | 99 `HIT` after waiting for the lock, done by about 570 ms |
| Expired entry, `proxy_cache_use_stale updating` + `proxy_cache_background_update on` | 1 (in the background) | All 100 answered from the stale copy within about 100 ms |

In steady state, a public endpoint receiving 2,000 requests a second
reaches the app about once a second when cached for 1 second: a 2,000x
reduction, at the price of data up to a second old. Nginx also honours
`stale-while-revalidate` and `stale-if-error` in `Cache-Control` (since
1.11.10), and `proxy_cache_use_stale error timeout http_5xx` keeps
serving the last good copy while the app is down. `proxy_cache_revalidate
on` refreshes expired entries with conditional requests (`304`).
`$upstream_cache_status` reports `MISS`, `HIT`, `EXPIRED`, `STALE`,
`UPDATING`, `REVALIDATED`, or `BYPASS`. Open-source Nginx has no purge
directive: use short TTLs, put a version in the key, or move purge-heavy
content to a CDN. HTTP caching rules in general are in
[HTTP and CDN caching](../../05-application-architecture/caching/http-and-cdn-caching.md).

### Rate limiting with limit_req

`limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;` keeps, per
key, how far the client is ahead of the allowed rate, with millisecond
precision; `rate=10r/s` means one request per 100 ms, not ten at the
start of each second. `burst` is how many requests may be ahead of
that schedule; `nodelay` serves them at once instead of spacing them
out; `delay=N` serves the first N at once and spaces the rest. Excess
beyond the burst is rejected with `limit_req_status` (default 503; use
429).

![Diagram: 30 requests at once from one IP with limit_req_zone rate=10r/s, which frees one slot every 100 ms; with no burst, 1 is served and 29 rejected; with burst=20 nodelay, 21 are served at once and 9 rejected; with burst=20 and no nodelay, 1 is served at once and 20 are queued and released one every 100 ms until about 2.0 s, and 9 rejected; with burst=20 delay=8, 9 are served at once, 12 are paced one every 100 ms until about 1.2 s, and 9 rejected.](nginx-limit-req-burst.svg)

Measured with 30 simultaneous requests from one address at
`rate=10r/s`:

| Directive | Served | Rejected | Last success |
|---|---|---|---|
| `limit_req zone=rl;` | 1 | 29 | immediately |
| `limit_req zone=rl burst=20 nodelay;` | 21 | 9 | immediately |
| `limit_req zone=rl burst=20;` | 21 | 9 | about 2.0 s (one every 100 ms) |
| `limit_req zone=rl burst=20 delay=8;` | 21 (9 at once) | 9 | about 1.2 s |
| `limit_req` in a location that only does `return 200` | 30 | 0 | not limited: `return` runs before the limiter |

Worked capacity: a 10 MB zone holds about 80,000 client addresses on a
64-bit server; when it fills, the least recently used state is dropped.
Requests with an empty key are not counted, which is how to exempt
networks (a `geo` that yields an empty key). Behind a CDN or load
balancer, `$binary_remote_addr` is the balancer's address unless the
realip module restores the client's, otherwise every user shares one
bucket. Several `limit_req` lines can apply at once (per IP and per
server), and `limit_req_dry_run on` measures before enforcing.

`limit_conn` counts concurrent connections that have a request in
progress (in HTTP/2 and HTTP/3, each concurrent request counts), for
example `limit_conn per_ip 10;` on downloads; `limit_rate 500k;` caps
bandwidth per response, after `limit_rate_after`.

### Access control and authentication

All of these run in the ACCESS phase, after rate limits:

- **`allow` and `deny`** are checked in order, first match wins: list
  the allowed ranges, then `deny all;`.
- **`auth_basic`** with `auth_basic_user_file` checks a password file
  (crypt, Apache's `apr1` MD5, or `{SSHA}` formats; create entries with
  `htpasswd` or `openssl passwd -apr1`). Use it over HTTPS only, for
  internal tools, not end users.
- **`auth_request /_auth;`** sends a subrequest (headers only) to an
  internal location: 2xx allows, 401 or 403 denies with that code, any
  other status is an error (500). `auth_request_set` copies values from
  the auth response, for example the user ID, into variables. It is how
  OAuth2 Proxy, SSO gateways, and custom session checks plug into
  Nginx. It is not built by default from source; check `nginx -V` for
  `--with-http_auth_request_module`.
- **`satisfy any;`** lets a request through if any access check passes,
  for example "office network or valid session".

### Security headers and request limits

| Header | Value for TaskFlow | Protects against |
|---|---|---|
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` | Downgrade to HTTP, cookie theft on Wi-Fi |
| `Content-Security-Policy` | API: `default-src 'none'; frame-ancestors 'none'`; Web: `default-src 'self'; connect-src 'self' https://api.example.com; frame-ancestors 'none'` | Cross-site scripting, clickjacking |
| `X-Content-Type-Options` | `nosniff` | MIME sniffing of uploads |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Leaking full URLs to other sites |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Unwanted browser features |
| `X-Frame-Options` | `DENY` | Clickjacking in old browsers |

Add them with `always`, from one snippet or with `add_header_inherit
merge;`, and hide what helps attackers: `server_tokens off;` removes the
version from `Server` and error pages, and `proxy_hide_header
X-Powered-By;` removes Express's banner.

| Limit | Default | When exceeded |
|---|---|---|
| `client_max_body_size` | 1m | 413 Request Entity Too Large |
| `client_header_buffer_size`, `large_client_header_buffers` | 1k; 4 x 8k | 414 for a long request line, 400 for a long header |
| `max_headers` (1.29.8) | 1000 | 400 |
| `client_header_timeout`, `client_body_timeout` | 60s | 408 |
| `keepalive_requests` | 1000 | Connection closed after that many requests |
| `http2_max_concurrent_streams` | 128 | Further streams refused |

Against common attacks: short header and body timeouts plus
`limit_conn` blunt slowloris-style connection hoarding; a catch-all
default server stops host-header tricks; `location ~ /\.(?!well-known/)
{ deny all; }` hides `.git` and `.env` on static sites; never build
`proxy_pass` from user input without an allow-list `map` (that is
SSRF); and keep Nginx patched, because request parsing is where 2026's
security releases concentrated (for example, header lines without a
colon are rejected since 1.31.9). Volumetric DDoS and bot management
belong at a CDN or cloud WAF, not on the origin.

## When to use and when not to use

| Need | Use in Nginx | Use elsewhere when |
|---|---|---|
| Per-IP request limits | `limit_req` with 429 | Limits must be global across many proxies: Redis-backed limits in the app or gateway |
| Per-user or per-plan quotas | `map` from an API key to a zone key | You need billing-grade quotas: an API gateway |
| Caching public responses | `proxy_cache`, microcaching | Global audience: a CDN |
| Caching per-user responses | Avoid | The app, with Redis |
| Login protection | Strict `limit_req` on the login path | Distributed credential stuffing: a WAF with bot detection |
| SSO for internal tools | `auth_request` with OAuth2 Proxy | End-user authentication: the app |
| Active health checks | Not in open source | NGINX Plus, HAProxy, Envoy, cloud load balancers |

## Practical examples

### TaskFlow API behind Nginx

```nginx
# /etc/nginx/snippets/taskflow-proxy.conf: headers every proxied location needs
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Request-Id $request_id;
```

```nginx
# /etc/nginx/snippets/security-headers.conf: response headers for every API response
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
add_header Content-Security-Policy "default-src 'none'; frame-ancestors 'none'" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header X-Frame-Options "DENY" always;
```

```nginx
# /etc/nginx/conf.d/taskflow-api.conf: proxying, microcache, rate limits, auth, and limits
proxy_cache_path /var/cache/nginx/taskflow levels=1:2 keys_zone=taskflow:10m
                 max_size=1g inactive=10m use_temp_path=off;

# Office network is exempt: an empty key is not counted
geo $is_office { default 0; 198.51.100.0/24 1; }
map $is_office $limit_key { 0 $binary_remote_addr; 1 ""; }

limit_req_zone $limit_key zone=api_ip:10m rate=20r/s;
limit_req_zone $limit_key zone=login_ip:1m rate=10r/m;
limit_conn_zone $binary_remote_addr zone=conn_ip:10m;

upstream taskflow_api {
    zone taskflow_api 64k;
    server 127.0.0.1:3001 max_fails=3 fail_timeout=10s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=10s;
    keepalive 32;
}

upstream taskflow_auth {
    server 127.0.0.1:3005;
    keepalive 8;
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    server_tokens off;
    proxy_hide_header X-Powered-By;
    add_header_inherit merge;                   # 1.29.3+: locations keep these headers
    include snippets/security-headers.conf;

    client_max_body_size 1m;
    client_header_timeout 15s;
    client_body_timeout 15s;
    limit_conn conn_ip 50;
    limit_req_status 429;
    limit_conn_status 429;

    proxy_connect_timeout 2s;
    proxy_send_timeout 30s;
    proxy_read_timeout 30s;
    proxy_next_upstream error timeout http_502 http_503;
    proxy_next_upstream_tries 2;
    proxy_next_upstream_timeout 5s;

    error_page 429 = @rate_limited;

    location / {
        limit_req zone=api_ip burst=40 nodelay;
        include snippets/taskflow-proxy.conf;
        proxy_pass http://taskflow_api;
    }

    location = /auth/login {
        limit_req zone=login_ip burst=5 nodelay;    # 10 per minute, bursts of 5
        include snippets/taskflow-proxy.conf;
        proxy_pass http://taskflow_api;
    }

    location /attachments/ {
        client_max_body_size 25m;                   # uploads only here
        limit_req zone=api_ip burst=10;
        include snippets/taskflow-proxy.conf;
        proxy_pass http://taskflow_api;
    }

    # Public and identical for every user: cache for one second
    location = /public/status {
        include snippets/taskflow-proxy.conf;
        proxy_cache taskflow;
        proxy_cache_valid 200 1s;
        proxy_cache_lock on;
        proxy_cache_use_stale updating error timeout http_500 http_502 http_503;
        proxy_cache_background_update on;
        add_header X-Cache $upstream_cache_status always;
        proxy_pass http://taskflow_api;
    }

    # Admin: office network, or a session the auth service accepts
    location /admin/ {
        satisfy any;
        allow 198.51.100.0/24;
        deny all;
        auth_request /_auth;
        auth_request_set $auth_user $upstream_http_x_auth_user;
        include snippets/taskflow-proxy.conf;
        proxy_set_header X-Auth-User $auth_user;
        proxy_pass http://taskflow_api;
    }

    location = /_auth {
        internal;
        proxy_pass http://taskflow_auth/auth/verify;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
        proxy_set_header X-Original-URI $request_uri;
    }

    location @rate_limited {
        default_type application/json;
        add_header Retry-After 1 always;
        return 429 '{"error":"rate_limited","detail":"Too many requests, retry shortly"}';
    }

    location = /nginx_status {
        stub_status;                                # active connections, accepts, requests
        allow 127.0.0.1;
        deny all;
    }
}
```

- `proxy_set_header` lines live in a snippet because a location that
  sets one (`X-Auth-User`) would otherwise lose the rest; the include
  and the extra line sit at the same level, so both apply.
- The login limit allows 10 attempts a minute per address with a burst
  of 5, and the 429 body is JSON with `Retry-After`, which clients can
  act on.
- On Nginx before 1.29.7, add `proxy_http_version 1.1;` and
  `proxy_set_header Connection "";` to the snippet, and drop
  `add_header_inherit merge;` (before 1.29.3) in favour of including
  the header snippet in every location that adds a header.
- The configuration passes `nginx -t` on 1.30.8 and 1.31.10.

### The auth service endpoint

```js
// src/auth-verify.js: answers Nginx auth_request subrequests (200 allows, 401 denies)
import express from "express";
import { createHmac, timingSafeEqual } from "node:crypto";

const SECRET = process.env.SESSION_SECRET; // shared with the app that issues the cookie
const app = express();

// Cookie format: tf_admin=<userId>.<expiresEpochSeconds>.<hex HMAC-SHA256 of "userId.expires">
function verify(cookieHeader = "") {
  const raw = cookieHeader.split(/;\s*/).find((c) => c.startsWith("tf_admin="))?.slice(9);
  if (!raw) return null;
  const [userId, expires, sig] = raw.split(".");
  if (!userId || !expires || !sig || Number(expires) < Date.now() / 1000) return null;
  const expected = createHmac("sha256", SECRET).update(`${userId}.${expires}`).digest();
  const given = Buffer.from(sig, "hex");
  return given.length === expected.length && timingSafeEqual(given, expected) ? userId : null;
}

app.get("/auth/verify", (req, res) => {
  const userId = verify(req.headers.cookie);
  if (!userId) return res.sendStatus(401);
  res.set("X-Auth-User", userId).sendStatus(200);
});

app.listen(3005, "127.0.0.1");
```

The subrequest carries the client's headers (cookies included) but no
body, and Nginx copies `X-Auth-User` into the proxied request. Keep the
check fast: it runs on every admin request, and its latency adds to
each one.

### Measure your limits locally

```js
// scripts/burst.mjs: fire N concurrent GETs at one URL and summarize statuses and finish times
import http from "node:http";

const [url, n = "30"] = process.argv.slice(2);
const agent = new http.Agent({ keepAlive: false, maxSockets: Infinity });
const t0 = performance.now();
const one = () =>
  new Promise((resolve) => {
    http
      .get(url, { agent }, (res) => {
        res.resume();
        res.on("end", () => resolve({ s: res.statusCode, t: Math.round(performance.now() - t0) }));
      })
      .on("error", (e) => resolve({ s: "ERR " + e.code, t: Math.round(performance.now() - t0) }));
  });
const results = await Promise.all(Array.from({ length: Number(n) }, one));
const by = {};
for (const r of results) (by[r.s] ??= []).push(r.t);
for (const [s, ts] of Object.entries(by)) {
  ts.sort((a, b) => a - b);
  console.log(`${s}: ${ts.length} requests, done at ms: ${ts.join(" ")}`);
}
```

Example output against `burst=20 delay=8` on a test server (localhost
only; never point load at hosts you do not own):

```text
200: 21 requests, done at ms: 14 15 15 16 16 17 18 18 19 130 218 328 426 517 628 717 821 916 1029 1127 1219
503: 9 requests, done at ms: 20 20 20 20 20 20 20 20 20
```

```bash
# Is the cache working? Watch X-Cache go MISS -> HIT -> STALE/UPDATING
for i in 1 2 3; do curl -s -o /dev/null -D - https://api.example.com/public/status | grep -i x-cache; sleep 0.6; done

# Which upstream answered, and how long each hop took (from the JSON access log)
jq -r '[.status, .upstream, .upstream_status, .upstream_time, .request_time] | @tsv' /var/log/nginx/access.json | tail
```

## Best practices

- Use `upstream` blocks (not bare addresses) so keep-alive applies;
  make the app's keep-alive timeout longer than Nginx's.
- Put shared `proxy_set_header` lines in a snippet; always send `Host`,
  `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Request-Id`.
- Short connect timeouts on local upstreams; read timeouts just above
  the slowest normal endpoint; move long work to queues.
- Retry once, for connection errors and 502/503, with tries and a time
  budget; never add `non_idempotent` without idempotency keys.
- Cache only public responses; add `proxy_cache_lock` and
  `proxy_cache_use_stale updating` to every cache.
- Rate-limit with `$binary_remote_addr` restored by realip, return 429,
  and put stricter zones on login and password reset.
- Send security headers with `always` from one place; hide versions and
  framework banners.
- Keep upload limits per location and timeouts short for headers and
  bodies.

## In production

- **502 Bad Gateway on a small share of requests, more after idle
  periods.** *Detect:* error log shows `upstream prematurely closed
  connection` or `recv() failed (104: Connection reset by peer)`.
  *Cause:* the app closes idle keep-alive sockets before Nginx does.
  *Fix:* raise Node's `keepAliveTimeout` above Nginx's upstream
  `keepalive_timeout`.
- **504 Gateway Timeout on reports.** *Detect:* `upstream timed out
  (110: Connection timed out) while reading response header`, at
  exactly 60 s. *Cause:* `proxy_read_timeout` default. *Fix:* raise it
  for that location only, or make the job asynchronous (202 plus a
  status URL).
- **Everyone is rate-limited at once.** *Detect:* 429s from many users
  together; the access log shows the load balancer's address as
  `remote_addr`. *Cause:* all traffic shares one key. *Fix:* realip
  with `set_real_ip_from` for the balancer's ranges.
- **One user sees another user's data.** *Detect:* reports of wrong
  accounts; `X-Cache: HIT` on a personal endpoint. *Cause:*
  `proxy_cache` on a path whose response depends on the cookie or
  token. *Fix:* remove caching there, or bypass and skip the cache when
  `$http_authorization` or the session cookie is present.
- **Duplicate orders during an incident.** *Detect:* two upstream
  attempts for one POST in `$upstream_addr`. *Cause:*
  `proxy_next_upstream ... non_idempotent`. *Fix:* remove it, add
  idempotency keys in the API.
- **Uploads fail with 413.** *Detect:* Nginx's own error page, no app
  log line. *Cause:* `client_max_body_size 1m` default. *Fix:* raise it
  on the upload location only.
- **HSTS missing on cached or error responses.** *Detect:* `curl -sI`
  on a 404 or a cached path lacks it. *Cause:* no `always`, or a
  location with its own `add_header`. *Fix:* `always` plus a snippet or
  `add_header_inherit merge`.

## Important terminology

- **Upstream:** A named group of backend servers.
- **Implicit upstream:** An address written directly in `proxy_pass`.
- **Keep-alive pool:** Idle upstream connections cached per worker for
  reuse.
- **Passive health check:** Marking a server down after real requests
  fail (`max_fails`, `fail_timeout`).
- **Response buffering:** Reading the upstream response quickly into
  memory or a temp file and feeding the client separately.
- **Idempotent request:** One that has the same effect if repeated.
- **Cache key:** The string that identifies a cached response.
- **Microcaching:** Caching dynamic public responses for about a second.
- **Cache lock:** Letting one request fill a missing entry while others
  wait.
- **Leaky bucket:** The limit_req model: requests drain at a fixed rate
  and a burst may queue.
- **Subrequest:** An internal request Nginx makes on its own, as
  `auth_request` does.

## Common mistakes and misconceptions

- `proxy_pass http://app/v1;` without the trailing slash.
- Regex locations with `$1` in `proxy_pass` that drop the query string.
- Assuming keep-alive works with a bare address in `proxy_pass`.
- Reading `proxy_read_timeout` as a total request timeout.
- Turning on `non_idempotent` retries for POST endpoints.
- Caching endpoints whose output depends on the logged-in user.
- Reading `rate=10r/s` as "ten at the start of each second".
- Forgetting that `burst` without `nodelay` delays, which can look like
  a slow app.
- Rate-limiting by `$remote_addr` behind a load balancer.
- Setting security headers without `always`.

## Revision questions

1. What URI does the upstream receive for `/shop/cart?id=3` with
   `location /shop/ { proxy_pass http://app/store/; }`, and with
   `proxy_pass http://app;`?
2. Why does `proxy_pass http://127.0.0.1:3001` not reuse connections on
   1.31.10, while an `upstream` block does?
3. A Node app uses the default `keepAliveTimeout`. What error appears
   in Nginx's log, and what are two fixes?
4. A client sends 50 requests at once against `rate=5r/s burst=10
   nodelay`. How many succeed immediately, how many are rejected, and
   when is the next request allowed? (11 succeed, 39 are rejected, and
   one slot frees every 200 ms.)
5. Explain `proxy_cache_lock`, `proxy_cache_use_stale updating`, and
   `proxy_cache_background_update`, and what each changed in the
   measurements above.
6. Which responses does Nginx refuse to cache by default, and which
   dangerous case does it not detect?
7. Why can a retry on `timeout` still be unsafe for a GET request?
8. Design access for `/admin/`: office network or valid SSO session,
   and pass the user ID to the app.

## Further learning

- [nginx: ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [nginx: ngx_http_upstream_module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- [nginx: ngx_http_limit_req_module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) and [limit_conn](https://nginx.org/en/docs/http/ngx_http_limit_conn_module.html)
- [nginx: ngx_http_auth_request_module](https://nginx.org/en/docs/http/ngx_http_auth_request_module.html)
- [nginx: ngx_http_headers_module (add_header_inherit)](https://nginx.org/en/docs/http/ngx_http_headers_module.html)
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/)
- [MDN: Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)
- Next: [Nginx interview questions and answers](interview-questions-and-answers.md). Back to the [Nginx overview](../nginx.md).
