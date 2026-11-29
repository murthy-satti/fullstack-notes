# Nginx

Nginx (pronounced "engine x") is an open-source web server, reverse
proxy, content cache, load balancer, and TCP/UDP proxy, written in C
under the 2-clause BSD license. Igor Sysoev released it on 4 October
2004 to handle tens of thousands of concurrent connections per server;
F5 has developed it since acquiring NGINX, Inc. in 2019. One master
process supervises a few single-threaded workers, each running an event
loop over thousands of connections. In late November 2026 the current
versions are mainline 1.31.10 and stable 1.30.8; Ubuntu 26.04 LTS ships
1.28.3.

## What Nginx provides

- **Static files:** HTML, bundles, images, and downloads from disk with
  `sendfile`, gzip, and cache headers.
- **Reverse proxying:** HTTP/1.1, HTTP/2 (also to backends since
  1.29.4), WebSockets, gRPC, and FastCGI for PHP, with buffering that
  shields your app from slow clients.
- **TLS termination** with HTTP/2 and experimental HTTP/3 (QUIC).
- **Load balancing:** round robin, `least_conn`, hashing, `random two`,
  and `least_time` (open source since 1.31.0), passive health checks,
  and cookie stickiness (open source since 1.29.6).
- **Caching:** `proxy_cache` on disk, including one-second microcaching
  and stale copies when the backend fails.
- **Protection:** rate and connection limits, IP allow lists, basic
  auth, `auth_request`, size limits, and security headers.
- **Layer 4 proxying:** the `stream` module forwards TCP and UDP and can
  route TLS by SNI without decrypting it.

What you can use it for:

| Use | Example |
|---|---|
| Host a single-page app | `try_files $uri /index.html;` for TaskFlow Web at `app.example.com` |
| Put an API behind TLS | `proxy_pass http://taskflow_api;` for `api.example.com` |
| Run several sites on one VM | one `server` block per host name, all on port 443 |
| Cache a slow CMS or report | `proxy_cache` with `proxy_cache_use_stale updating` |
| Protect a login endpoint | `limit_req zone=login burst=5 nodelay;` |
| Serve private downloads | the app answers `X-Accel-Redirect: /protected/file.pdf`; Nginx streams the file |
| Canary release or shadow traffic | `split_clients` picks one of two upstreams; `mirror` copies requests to a test backend |
| Kubernetes ingress | F5 NGINX Ingress Controller or NGINX Gateway Fabric (community ingress-nginx was retired in March 2026) |

## How a typical Nginx server works

1. The master process (root) reads `nginx.conf`, opens ports 80 and
   443, and starts one worker per CPU core as an unprivileged user.
2. A worker accepts the browser's connection, completes the TLS
   handshake, and handles every request on it without blocking,
   switching to other connections while one waits on network or disk.
3. Nginx picks a `server` block by listening address and port, then by
   the `Host` header or TLS SNI name.
4. It picks one `location` by URI: an exact match wins at once;
   otherwise the longest prefix, unless a regular expression (checked
   in file order) also matches.
5. Phases run in a fixed order: rewrites, rate limits, access checks,
   then a content handler that reads a file or proxies to an upstream
   such as TaskFlow API's two Node.js instances.
6. The response is filtered (gzip, headers), sent, and logged. On a
   reload, new workers start with the new configuration while the old
   ones finish their requests.

![Diagram: a browser and a mobile app send HTTPS to one nginx server on port 443, a master process with N event-loop workers; each request goes through five steps: accept and terminate TLS, pick a server block by port plus Host or SNI, pick a location, run the rewrite, rate-limit, and access phases, and run the content handler; static requests are served from disk with sendfile, and API requests pass an optional proxy_cache and, on a miss, go to upstream taskflow_api with Node.js on 127.0.0.1:3001 and 3002 over kept-alive connections; every request is logged.](nginx-request-flow-overview.svg)

## Practical example

TaskFlow Web (the React build) and TaskFlow API on one server, with the
certificate files already issued:

```nginx
# /etc/nginx/conf.d/taskflow.conf: the static app and the API on one server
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
    root /srv/taskflow-web/current;

    location /assets/ {
        add_header Cache-Control "public, max-age=31536000, immutable";
        try_files $uri =404;
    }

    location / {
        add_header Cache-Control "no-cache";
        try_files $uri /index.html;
    }
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    client_max_body_size 10m;

    location / {
        proxy_pass http://taskflow_api;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Apply it with `sudo nginx -t && sudo systemctl reload nginx`. The
systemd units, certbot, and the zero-downtime deploy around this file
are in
[running apps with systemd and nginx](../08-devops-and-deployment/linux-server-operations/running-apps-with-systemd-and-nginx.md).

## Nginx topic map

**How Nginx works and how to configure it**

- [Nginx architecture and configuration](nginx/nginx-architecture-and-request-processing.md):
  master and workers, the event loop, connection math, server and
  location selection, phases, inheritance traps, `map`, `try_files`,
  rewrites, testing, and JSON logs.

**What Nginx does for your app**

- [Static files, compression, HTTP/2 and HTTP/3](nginx/static-files-compression-and-http2-http3.md):
  serving a Vite build, `sendfile`, cache headers, gzip and Brotli,
  HTTP/2, and QUIC.
- [Proxying, caching and protecting upstreams](nginx/proxying-upstreams-and-caching.md):
  `proxy_pass` URI rules, keep-alive, timeouts, buffers, retries,
  `proxy_cache`, rate limiting, access control, and security headers.

**Review:** [interview questions and answers](nginx/interview-questions-and-answers.md) · [cheat sheet](nginx/cheat-sheet.md)

## Nginx and its alternatives

Usage surveys measure different things. W3Techs (28 November 2026)
counts websites whose server it can identify: Cloudflare 35.2%, Nginx
29.6%, Apache 20.3%, LiteSpeed 13.0%, Node.js 7.8%, IIS 2.8%, Caddy
1.3%. Netcraft's November 2026 survey counts Nginx on 43.7% of
web-facing computers and Cloudflare on 19.9% of all sites ("Cloudflare"
means sites behind Cloudflare's proxy, not a server you install).

| Server | What it is | Best for | Strengths | Weaknesses |
|---|---|---|---|---|
| Nginx (open source) | Event-driven C web server and proxy | Static sites plus reverse proxy | Low memory per connection, huge ecosystem | Upstream changes need a reload; active health checks are commercial |
| NGINX Plus (F5) | Commercial Nginx build with support | Enterprises standardised on Nginx | Active health checks, REST API, JWT and OIDC auth; yearly LTS since May 2026 | Per-instance subscription |
| freenginx | Fork by core developer Maxim Dounin (February 2024) | Nginx without F5's roadmap | Same config language; 1.31.6 and 1.30.3 (November 2026) | Small team; build or package it yourself |
| Angie | Fork by former Nginx developers (late 2022) | Nginx plus built-in extras | ACME certificates, Prometheus metrics, JSON API (1.12.6) | Smaller ecosystem; active checks only in Angie PRO |
| Apache httpd | Modular server with prefork, worker, and event MPMs (2.4.71) | Legacy PHP and shared hosting | Per-directory `.htaccess`, `mod_rewrite`, many modules | `.htaccess` lookups and prefork cost CPU and memory |
| Caddy | Go server with automatic HTTPS (2.11.9) | Small teams, many customer domains | Certificates by default, short Caddyfile, HTTP/3 on by default | Plugins need a custom build |
| LiteSpeed, OpenLiteSpeed | Event-driven; Enterprise is commercial, OpenLiteSpeed GPLv3 (1.9.5) | WordPress and PHP hosting | LSCache, Apache-compatible config in Enterprise | OpenLiteSpeed takes Apache rewrite rules, not Apache config files |
| Microsoft IIS | Windows Server web server (IIS 10) | Windows and classic ASP.NET | Windows auth, GUI, URL Rewrite and ARR for proxying | Windows only |
| Traefik | Go edge router fed by Docker and Kubernetes (3.8.0) | Containers with changing backends | Service discovery, automatic Let's Encrypt | Not a file server |
| HAProxy | Dedicated TCP and HTTP load balancer (3.4 LTS) | High-volume load balancing | Runtime API, active checks, stick tables | Not a file server |
| Envoy | L4/L7 proxy configured over xDS APIs (1.40) | Service mesh and gateway data planes | Dynamic config, observability, gRPC-native | Verbose; needs a control plane |

Two more facts change real decisions: NGINX Unit (Nginx's application
server) was archived in October 2025, and the community Kubernetes
ingress-nginx controller was retired in March 2026 (see
[Kubernetes ingress and the Gateway API](../08-devops-and-deployment/kubernetes/ingress-networking-and-helm.md)).
Cost, relatively: the open-source servers are free to run (you pay only
for the machine); IIS comes with a Windows Server license; NGINX Plus,
Angie PRO, LiteSpeed Enterprise, and the commercial editions of HAProxy
and Traefik add a subscription per instance or per server, which buys
support and the extra modules.

Which to pick:

- **Static site plus an API on one VM:** Nginx; runner-up Caddy. Nginx
  is the most documented and the lightest; Caddy wins if you want
  certificates handled with zero configuration.
- **Many customer domains (a SaaS with custom domains):** Caddy with
  on-demand TLS; runner-up Nginx with the ACME module or Angie, both of
  which issue certificates themselves.
- **WordPress or PHP hosting:** LiteSpeed or OpenLiteSpeed with LSCache;
  runner-up Nginx with PHP-FPM. Keep Apache only when apps depend on
  `.htaccess`.
- **Containers or Kubernetes with backends that come and go:** Traefik or
  Envoy Gateway; runner-up NGINX Gateway Fabric. Discovery replaces
  hand-edited upstream lists and reloads.
- **A dedicated load-balancing tier:** HAProxy; runner-up Nginx. See
  [load balancer options compared](load-balancing/load-balancer-options-compared.md).
- **Enterprise support with active health checks and an API:** NGINX
  Plus; runner-up HAProxy Enterprise or Angie PRO.

## Developer perspective and common misconceptions

Treat the configuration as code: keep it in Git, run `nginx -t` in CI,
and reload rather than restart. Check `nginx -v`, because defaults
changed in 2026: upstream keep-alive and HTTP/1.1 to backends are
defaults only from 1.29.7, so Ubuntu 26.04's 1.28.3 still needs the old
explicit settings. Related subjects: [reverse proxy](reverse-proxy.md),
[load balancing](load-balancing.md), [CDN](cdn.md), and
[web servers and application servers](servers/web-servers-and-application-servers.md).

- "Nginx is fast because it is multithreaded." Each worker is a single
  thread; the speed comes from non-blocking I/O and an event loop.
- "Locations match in file order." Only regular-expression locations
  do; prefix locations are chosen by the longest match wherever they
  appear.
- "A child block adds to the parent's headers." `add_header` and
  `proxy_set_header` in a block replace everything inherited from the
  parent, unless you use `add_header_inherit merge` (1.29.3 and later).
- "`if` works like in a programming language." Inside a `location` it
  creates a hidden nested location; only `return` and `rewrite` are
  always safe in it.
- "Reload drops connections." A reload lets old workers finish their
  requests; only a restart drops them.

## Further learning

- [nginx documentation](https://nginx.org/en/docs/)
- [How nginx processes a request](https://nginx.org/en/docs/http/request_processing.html)
- [nginx CHANGES (what changed in each version)](https://nginx.org/en/CHANGES)
- [NGINX Plus releases](https://docs.nginx.com/nginx/releases/)
- [freenginx](https://freenginx.org/en/) and [Angie documentation](https://en.angie.software/angie/docs/)
- [Caddy documentation](https://caddyserver.com/docs/), [Apache HTTP Server](https://httpd.apache.org/), [HAProxy](https://www.haproxy.org/)
- [W3Techs web server usage](https://w3techs.com/technologies/overview/web_server) and [Netcraft web server survey](https://www.netcraft.com/blog/november-2026-web-server-survey)
