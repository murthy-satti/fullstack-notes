# Nginx Interview Questions and Answers

These questions review Nginx's architecture and configuration, static
files, compression, HTTP/2 and HTTP/3, proxying, caching, and
protection, and how Nginx compares with other web servers. Try
answering each one before reading the answer.

## Architecture and configuration

### 1. Describe Nginx's process model.

One master process, running as root, reads and validates the
configuration, binds the listening ports, opens logs, and starts,
replaces, and stops workers. Worker processes (usually one per core,
`worker_processes auto`) run as an unprivileged user and do all request
work. A cache manager and a cache loader maintain `proxy_cache` on disk.
Workers share only shared-memory zones.

### 2. How can a single-threaded worker serve thousands of connections?

It never waits on one connection. Every socket is non-blocking, and the
worker asks the kernel (`epoll` on Linux, `kqueue` on BSD) which sockets
are ready, runs a short handler for each, and loops. An idle keep-alive
connection costs only memory: nginx.org quotes about 2.5 MB for 10,000
inactive connections.

### 3. What breaks the event-loop model, and how do you mitigate it?

Any blocking call stalls every connection on that worker: disk reads
that miss the page cache, expensive regular expressions, embedded Perl,
or DNS lookups at startup. Mitigations: `aio threads` for disk reads,
simple locations, njs instead of Perl, and the `resolver` directive with
`resolve` for upstream names that change.

### 4. What does `worker_connections` limit, and how do you size it?

The maximum simultaneous connections per worker, including connections
to upstreams. A proxied request holds two (client and upstream), idle
keep-alive clients hold one each, and HTTP/2 puts up to 128 requests on
one connection. Size it from in-flight requests (Little's law: rate x
duration) times two, plus idle connections, and set `worker_rlimit_nofile`
at least that high per worker.

### 5. How does Nginx choose a server block?

First by the address and port the connection arrived on, then by
comparing `Host` (or the TLS SNI name) with `server_name`: exact name,
then the longest leading wildcard (`*.example.com`), then the longest
trailing wildcard (`www.example.*`), then the first matching regex in
file order. With no match, the `default_server` for that port answers,
or the first server listed for it.

### 6. What happens to an HTTPS client that sends an unknown name or no SNI?

The certificate is chosen during the handshake, before any `Host`
header exists, so it gets the default server's certificate.
`ssl_reject_handshake on` in a catch-all default server makes such
handshakes fail instead of presenting a wrong certificate.

### 7. Explain the location matching algorithm.

An exact `=` match wins immediately. Otherwise Nginx finds the longest
matching prefix and remembers it; if it has `^~`, it is used. Otherwise
regex locations (`~`, `~*`) are tried in file order and the first match
wins; if none matches, the remembered prefix is used. Mainline 1.31.5
added predicate locations, checked after regexes.

### 8. With `location /api/v2/` and `location ~ ^/api/v[0-9]+/admin`, which handles `/api/v2/admin/users`?

The regex. `/api/v2/` is the longest prefix and is remembered, but a
matching regex beats a plain prefix. Only `^~` on the prefix would
prevent the regex check.

### 9. Why does `location /user/ { proxy_pass ...; }` redirect `/user`?

A prefix location ending in a slash, handled by `proxy_pass` (or
FastCGI, uwsgi, SCGI, memcached, gRPC), answers the same path without
the slash with a 301 to the slashed version. Add `location = /user` if
that path needs its own handling.

### 10. What is an internal redirect, and which directives cause one?

A URI change inside Nginx that restarts location selection: the last
parameter of `try_files`, `index`, `error_page`, `rewrite ... last`, and
`X-Accel-Redirect` from a backend. After 10 cycles Nginx returns 500
("rewrite or internal redirection cycle").

### 11. Name the request phases in order and a directive in each that matters.

POST_READ (realip), SERVER_REWRITE (server-level `rewrite`, `return`),
FIND_CONFIG (location selection), REWRITE (location-level `rewrite`,
`return`, `set`), POST_REWRITE, PREACCESS (`limit_req`, `limit_conn`),
ACCESS (`allow`/`deny`, `auth_basic`, `auth_request`), POST_ACCESS
(`satisfy any`), PRECONTENT (`try_files`, `mirror`), CONTENT
(`proxy_pass`, static files), LOG (`access_log`).

### 12. Why does `limit_req` do nothing in `location /x/ { limit_req zone=z; return 200; }`?

`return` runs in the REWRITE phase, which comes before PREACCESS, so
the request is answered before the limiter runs. Measured: 30
simultaneous requests all got 200. The same limit in front of a file
returned one 200 and twenty-nine 503s.

### 13. Explain the `add_header` inheritance trap and two fixes.

Repeatable directives (`add_header`, `proxy_set_header`, `limit_req`,
`access_log`, `error_page`) are inherited only if the current block
defines none of its own. A location adding `Cache-Control` loses the
server's HSTS. Fixes: include a shared snippet in every such location,
or (1.29.3 and later) `add_header_inherit merge;`.

### 14. `$host`, `$http_host`, and `$server_name`: what is the difference?

`$host` is the request-line host, else the `Host` header without its
port, else the matching server's name, so it always has a value.
`$http_host` is the raw `Host` header including any port, empty if
missing. `$server_name` is the first `server_name` of the matched block.

### 15. `$uri` or `$request_uri`?

`$request_uri` is the original URI with its query string and never
changes. `$uri` is the current normalized path without arguments and
changes with rewrites, `index`, and `try_files`. Use `$request_uri` for
redirects and cache keys of the original request.

### 16. Why prefer `map` to `if`?

`map` is a declarative lookup evaluated only when its variable is used,
with exact, wildcard (`hostnames`), and regex keys and a default. `if`
inside a location creates a hidden nested location whose behaviour
with non-rewrite directives is surprising. Inside a location, the only
fully safe things in an `if` are `return` and `rewrite ... last`; at
server level, `if` with rewrite-module directives such as `set` and
`return` is fine.

### 17. What does `try_files $uri $uri/ /index.html` do?

It checks for a file at the URI, then a directory, relative to `root`
or `alias`, and serves the first that exists in the current location;
otherwise it makes an internal redirect to `/index.html`. The last
parameter can also be `=404` or a named location.

### 18. What happens during `nginx -s reload`?

The master re-reads the configuration and tries to open its logs and
sockets. If that fails, the old configuration keeps running. If it
succeeds, new workers start and old ones stop accepting, finish their
requests, and exit. Long-lived connections keep old workers alive,
which `worker_shutdown_timeout` caps.

### 19. What do `nginx -t`, `nginx -T`, and `nginx -V` do?

`-t` parses the configuration and opens referenced files (certificates,
logs). `-T` does the same and prints the full effective configuration
with every include. `-V` prints the version and configure arguments,
which show the compiled modules.

### 20. How do you make access logs machine-readable?

`log_format name escape=json '{...}'` escapes values for JSON. Include
`$request_id`, `$request_time`, `$upstream_addr`, `$upstream_status`,
`$upstream_response_time` (quoted, since retries produce lists), and
`$upstream_cache_status`; use `buffer=` and `flush=`, and `if=` to skip
health checks.

## Static files, compression, HTTP/2 and HTTP/3

### 21. What is the difference between `root` and `alias`?

`root` appends the whole URI to the path; `alias` replaces the part of
the URI that matched the location. For `/assets/app.js`, `root
/srv/web;` opens `/srv/web/assets/app.js`.

### 22. Explain the `alias` off-by-slash vulnerability.

With `location /files { alias /data/files/; }`, the request
`/files../secret.txt` matches the prefix `/files`, which is replaced,
and Nginx opens `/data/files/../secret.txt`. It served the secret in a
test on 1.31.10. Keep trailing slashes identical on both, or use `root`.

### 23. What does `sendfile` do, and when can't Nginx use it?

The kernel sends file pages from the page cache to the socket with no
copy into Nginx's memory and fewer system calls. On-the-fly compression
and TLS without kernel TLS need the bytes in user space, so they cannot
use it; precompressed files (`gzip_static`) and kTLS (OpenSSL 3) can.

### 24. What do `tcp_nopush` and `tcp_nodelay` do together?

`tcp_nopush` (`TCP_CORK` on Linux, with sendfile) sends the header and
the start of the file in full packets. `tcp_nodelay` (default on) sends
the final partial packet immediately on keep-alive connections. Fewer
packets, no delayed last packet.

### 25. Does `open_file_cache` cache file contents?

No. It caches open file descriptors, sizes, modification times, and
lookup errors. Contents are cached by the kernel's page cache. With
symlinked releases it can serve the old release until
`open_file_cache_valid` expires.

### 26. Which cache headers go on a Vite build?

Hashed files under `/assets/`: `public, max-age=31536000, immutable`.
`index.html` and SPA routes: `no-cache`, so every visit revalidates and
gets a `304` if nothing changed. Serve `/assets/` with `try_files $uri
=404` so missing chunks are real 404s.

### 27. Why does `gzip on` alone not compress an API?

`gzip_types` defaults to `text/html`, so JSON, JavaScript, and CSS are
skipped. Also `gzip_proxied` defaults to `off`, which skips requests
that arrived through another proxy with a `Via` header, and
`gzip_comp_level` defaults to 1.

### 28. Which gzip level would you choose, and why?

Levels 4 to 6 on the fly. Measured on a 114 KB minified bundle, level 5
gave 30.9% of the original size and level 9 30.6%, at half the speed.
Maximum levels belong at build time, written as `.gz` files.

### 29. When is Brotli worth it, and how do you get it in Nginx?

Brotli 11 shrank the same bundle to 27.5% (versus 30.6% for gzip 9) but
ran at about 1 MB/s, so precompress with it and serve with
`brotli_static`; on the fly, use level 4 to 5. It needs Google's
ngx_brotli module (distribution packages exist; nginx.org's do not
include it).

### 30. What is BREACH, and does it affect static files?

An attack that recovers a secret from compressed HTTPS responses that
also reflect attacker input, by watching response sizes. Static files
contain no per-user secrets, so they are safe; protect dynamic pages by
masking tokens per response or not compressing them.

### 31. What does HTTP/2 change, and what was removed from it in Nginx?

Many concurrent streams on one connection, HPACK header compression,
and frame interleaving, enabled with `http2 on;` (1.25.1+). Server push
was removed in 1.25.1; `103 Early Hints` (`early_hints`, 1.29.0) is the
replacement.

### 32. What problems does HTTP/3 solve that HTTP/2 does not?

HTTP/2 still runs on one TCP connection, so one lost packet stalls all
streams. QUIC makes streams independent, combines the transport and
TLS 1.3 handshakes (one round trip instead of two before the first
request), and supports connection migration between networks.

### 33. What is needed for browsers to use HTTP/3 with Nginx?

A build with `ngx_http_v3_module` (experimental, not available on
Windows), `listen 443 quic reuseport;` next to `listen 443 ssl;`, an
`Alt-Svc: h3=":443"` header on HTTPS responses (with `always`, and in
every location that sets headers), and UDP 443 open in every firewall.

### 34. Why is 0-RTT risky?

Early data can be replayed by an attacker. Allow it only for safe
requests: pass `$ssl_early_data` to the app and have it reject unsafe
methods with `425 Too Early`.

## Proxying, caching and protection

### 35. What URI does the backend receive for `location /api/ { proxy_pass http://app/v1; }` and `/api/tasks`?

`/v1tasks`: the matched prefix `/api/` is replaced by `/v1`, with no
slash between. Use `http://app/v1/`. Without any URI part
(`http://app`), the backend gets `/api/tasks` unchanged.

### 36. What headers does Nginx send to the upstream by default?

`Host: $proxy_host` (the upstream group name or address) and, before
1.29.7, `Connection: close`; the client's own `Host` and `Connection`
are not passed, while its other headers are. Production configs set
`Host $host`, `X-Forwarded-For`, `X-Forwarded-Proto`, and
`X-Request-Id`.

### 37. What changed in 1.29.7, and does it apply to every `proxy_pass`?

Upstream keep-alive became the default (`keepalive 32 local`),
`proxy_http_version` became 1.1, and `Connection` is no longer sent.
Measured on 1.31.10, connections were reused for an `upstream` group
but not for a bare address in `proxy_pass`, and 1.28.3 still used
HTTP/1.0 with `Connection: close` unless configured.

### 38. Why do intermittent 502s appear with keep-alive to Node.js?

Node closes idle sockets after `keepAliveTimeout` (5 seconds by
default). If Nginx keeps them for 60 seconds, it sometimes writes to a
socket Node just closed. Set Node's timeout above Nginx's upstream
`keepalive_timeout`.

### 39. What does `proxy_read_timeout 60s` actually limit?

The time between two successive reads from the upstream, not the whole
response. A stream that sends something every 20 seconds can last
hours; a handler silent for 61 seconds before its first byte gets a
504.

### 40. Why does Nginx buffer responses by default?

So the app hands its response to Nginx at loopback speed and is free
again, while Nginx feeds slow clients. A 2 MB response to a 1 Mbit/s
phone takes 16 seconds; buffering moves that wait from the app to
Nginx. Disable it for SSE and streaming (`proxy_buffering off` or
`X-Accel-Buffering: no`).

### 41. When does Nginx retry on another upstream, and what is the risk?

`proxy_next_upstream` (default `error timeout`) retries failures before
the response header arrives. It never retries POST, PATCH, or LOCK after
they reached a server unless `non_idempotent` is set, and never after
sending anything to the client. A timeout retry can still repeat a side
effect of a slow GET, and retries at several layers multiply load.

### 42. What does Nginx refuse to cache by default?

Methods other than GET and HEAD, responses with `Set-Cookie`, `Vary:
*`, or `Cache-Control: private`, `no-cache`, or `no-store`. It does not
consider the request's `Authorization` or cookies, so caching a
per-user endpoint is your responsibility to avoid.

### 43. What is microcaching, and what makes it safe under load?

Caching public dynamic responses for about a second. `proxy_cache_lock`
lets one request refill a missing entry (measured: 100 simultaneous
misses became 1 backend request), and `proxy_cache_use_stale updating`
with `proxy_cache_background_update` answers from the old copy while one
request refreshes it.

### 44. How do you purge Nginx's cache?

`proxy_cache_purge` exists only in NGINX Plus. With open source, use
short TTLs, a version in the cache key, deleting files out of band, or a
CDN with purge APIs.

### 45. Explain `rate`, `burst`, `nodelay`, and `delay` in `limit_req`.

`rate=10r/s` allows one request per 100 ms per key. `burst=20` lets 20
requests be ahead of that schedule; beyond it they are rejected (503 by
default, set 429). Without `nodelay` the accepted excess is spaced 100
ms apart; `nodelay` serves it at once; `delay=8` serves 8 at once and
spaces the rest.

### 46. Thirty simultaneous requests hit `rate=10r/s burst=20 nodelay`. What happens?

21 succeed immediately (one within the rate plus 20 of burst) and 9 are
rejected; afterwards one more request is allowed every 100 ms. Without
`nodelay`, the same 21 succeed but the last finishes after about 2
seconds.

### 47. How do you rate-limit correctly behind a load balancer?

Restore the client address with the realip module (`set_real_ip_from`
the balancer's ranges, `real_ip_header X-Forwarded-For`), then key on
`$binary_remote_addr`. Otherwise every user shares the balancer's
address and one bucket. Exempt networks with a `geo` that produces an
empty key.

### 48. How does `auth_request` work?

For each request, Nginx sends a header-only subrequest to an internal
location. A 2xx allows the request, 401 or 403 denies it, anything else
is a 500. `auth_request_set` copies headers from the auth response into
variables to forward to the app. OAuth2 Proxy and custom session checks
use it.

### 49. Which security headers would you set, and why `always`?

HSTS, a Content-Security-Policy (`default-src 'none'; frame-ancestors
'none'` for an API), `X-Content-Type-Options: nosniff`,
`Referrer-Policy`, `Permissions-Policy`, and `X-Frame-Options`. Without
`always`, `add_header` skips error responses such as 404 and 500.

### 50. Which request limits protect the app, and what do clients see?

`client_max_body_size` (1m, then 413), `large_client_header_buffers`
(414 or 400), `max_headers` (1000 since 1.29.8, then 400), header and
body timeouts (60s, then 408), and `limit_conn` for concurrent
requests. Set upload limits per location.

## Nginx and its alternatives

### 51. When would you choose Caddy over Nginx?

When automatic HTTPS matters most: Caddy obtains and renews certificates
by default, supports on-demand TLS for customer domains, and enables
HTTP/3 by default. Nginx wins on ecosystem, documentation, and memory
use, and now has an official ACME module too.

### 52. What do NGINX Plus, freenginx, and Angie add?

NGINX Plus is F5's commercial build: active health checks, a REST API,
JWT and OIDC auth, cache purging, and support, with yearly LTS releases
since May 2026. freenginx is a fork by a former core developer aiming
at independent open development. Angie, by former Nginx developers,
adds built-in ACME, Prometheus metrics, and a JSON API.

### 53. Why do Apache and LiteSpeed still matter?

Apache's `.htaccess` per-directory configuration and modules keep it in
shared hosting and legacy PHP. LiteSpeed is event-driven like Nginx,
reads Apache configuration in its Enterprise edition, and its LSCache
makes it common for WordPress hosting.

### 54. Why not use Traefik or HAProxy as your static file server?

Neither serves files. Traefik is an edge router that discovers backends
from Docker or Kubernetes; HAProxy is a dedicated load balancer with a
runtime API and active health checks. Pair them with Nginx or object
storage for static content.

### 55. What changed for Nginx in Kubernetes?

The community ingress-nginx controller was retired in March 2026.
Options are the Gateway API with Envoy Gateway or other
implementations, F5's NGINX Gateway Fabric, or the F5 NGINX Ingress
Controller.

## Scenario-based questions

### 56. A new customer domain shows a different customer's site.

**What to check first:** whether any `server_name` lists the domain, and
which server block is the default for port 443.

**How to confirm:** `nginx -T | grep -n server_name`; `curl -sv
--resolve new.example.com:443:127.0.0.1 https://new.example.com/`
shows which certificate and page come back.

**Likely causes and fixes:** the domain fell through to the first server
loaded for that port. Add its server block, and add an explicit
catch-all with `default_server` and `ssl_reject_handshake on`. See
[architecture and configuration](nginx-architecture-and-request-processing.md).

### 57. HSTS is present on `/` but missing on `/assets/` and on 404 pages.

**What to check first:** whether `/assets/` has its own `add_header`,
and whether the HSTS line has `always`.

**How to confirm:** `curl -sI` on `/`, `/assets/app.js`, and a missing
path; `nginx -T` for the location blocks.

**Likely causes and fixes:** inheritance replaced the server's headers
in that location, and missing `always` dropped them on errors. Include
a header snippet or use `add_header_inherit merge;`, and add `always`.
See [architecture and configuration](nginx-architecture-and-request-processing.md).

### 58. The error log says "worker_connections are not enough" during a sale.

**What to check first:** `worker_processes`, `worker_connections`, the
open-file limit, and how many connections are idle keep-alives.

**How to confirm:** `ss -s` and `stub_status` (active, reading,
writing, waiting); `cat /proc/<worker pid>/limits`.

**Likely causes and fixes:** proxied requests use two connections and
idle clients fill slots. Raise `worker_connections` and
`worker_rlimit_nofile` together, shorten `keepalive_timeout` if waiting
connections dominate. See
[architecture and configuration](nginx-architecture-and-request-processing.md).

### 59. Users get a blank page after a frontend deploy.

**What to check first:** the console error (404 for a chunk, or a MIME
type error) and the `Cache-Control` on `index.html`.

**How to confirm:** `curl -s -o /dev/null -w '%{http_code}
%{content_type}' https://app.example.com/assets/<old-chunk>.js`.

**Likely causes and fixes:** HTML cached too long, old chunks deleted,
or the SPA fallback returning HTML for assets. Serve HTML with
`no-cache`, keep old assets, and use `location ^~ /assets/ { try_files
$uri =404; }`. See [static files](static-files-compression-and-http2-http3.md).

### 60. JSON responses are not compressed, but HTML is.

**What to check first:** `gzip_types` and `gzip_proxied`.

**How to confirm:** `curl -sI -H 'Accept-Encoding: gzip'` on an API
path shows no `Content-Encoding`; check whether requests carry `Via`
from a CDN.

**Likely causes and fixes:** default `gzip_types text/html`, or
`gzip_proxied off` behind a CDN. Add `application/json` and friends,
`gzip_proxied any`, `gzip_vary on`. See
[static files](static-files-compression-and-http2-http3.md).

### 61. HTTP/3 is configured, but every request still uses HTTP/2.

**What to check first:** UDP 443 in the cloud firewall and host
firewall, and the `Alt-Svc` header on the page's response.

**How to confirm:** `curl -sI https://app.example.com/ | grep -i
alt-svc`; `nginx -V` shows `--with-http_v3_module`; `ss -ulpn` shows
Nginx on UDP 443.

**Likely causes and fixes:** UDP blocked, `Alt-Svc` lost in a location
that sets its own headers, or a build without HTTP/3. Open UDP 443, add
the header with `always`, use a build with the module. See
[static files](static-files-compression-and-http2-http3.md).

### 62. Sporadic 502s on an API, more after quiet minutes.

**What to check first:** the exact error log message and the app's
keep-alive timeout.

**How to confirm:** `upstream prematurely closed connection` or
`Connection reset by peer` while reading the response header, at times
that follow idle periods.

**Likely causes and fixes:** Node.js closes idle keep-alive sockets
(5 s default) before Nginx (60 s). Raise `server.keepAliveTimeout` to
65 s or lower Nginx's upstream `keepalive_timeout`. See
[proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md).

### 63. Report downloads fail with 504 after exactly one minute.

**What to check first:** `proxy_read_timeout` and how long the handler
takes before its first byte.

**How to confirm:** `upstream timed out (110) while reading response
header` in the error log; `$upstream_header_time` near 60 in the access
log.

**Likely causes and fixes:** the default 60 s read timeout. Raise it for
that location only, stream progress, or make the export asynchronous
(202 plus a status URL). See
[proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md).

### 64. After enabling a rate limit, all users get 429 at once.

**What to check first:** what `$remote_addr` contains in the access log.

**How to confirm:** every line shows the load balancer's or CDN's
address.

**Likely causes and fixes:** the limit key is the balancer's address.
Configure realip (`set_real_ip_from`, `real_ip_header`) and key on
`$binary_remote_addr`; exempt health checks. See
[proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md).

### 65. The database falls over every time a popular cached page expires.

**What to check first:** whether the cache has `proxy_cache_lock` and
`proxy_cache_use_stale updating`.

**How to confirm:** `$upstream_cache_status` shows many `MISS` or
`EXPIRED` in the same second; backend request counts spike every TTL.

**Likely causes and fixes:** a cache stampede. Add the lock, stale
serving while updating, and `proxy_cache_background_update on`;
measured, 100 simultaneous misses became 1 backend request. See
[proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md).

### 66. A user reports seeing another user's dashboard.

**What to check first:** whether the endpoint is behind `proxy_cache`,
and the cache key.

**How to confirm:** `X-Cache: HIT` on a personal endpoint; the key lacks
any user component.

**Likely causes and fixes:** a per-user response cached in a shared
cache. Remove caching there or add `proxy_no_cache` and
`proxy_cache_bypass` on the session cookie and `Authorization`; purge
by deleting the cache directory. See
[proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md).

### 67. Memory grows after every deploy and never comes back.

**What to check first:** `ps -o pid,etime,cmd -C nginx` for old workers
"shutting down".

**How to confirm:** several generations of workers alive hours after
reloads, often holding WebSocket connections.

**Likely causes and fixes:** long-lived connections keep old workers
alive. Set `worker_shutdown_timeout` and make clients reconnect
cleanly. See
[architecture and configuration](nginx-architecture-and-request-processing.md).

## Further learning

- [Nginx overview](../nginx.md)
- [Nginx architecture and configuration](nginx-architecture-and-request-processing.md)
- [Static files, compression, HTTP/2 and HTTP/3](static-files-compression-and-http2-http3.md)
- [Proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md)
- [Nginx cheat sheet](cheat-sheet.md)
- [nginx documentation](https://nginx.org/en/docs/)
