# Nginx Cheat Sheet

Quick revision of the Nginx lessons, for the day before an interview or
a change to a production server.

## Key commands

| Command | What it does |
|---|---|
| `sudo nginx -t` | Parses the configuration and opens the files it references |
| `sudo nginx -T` | Same, then prints the full effective configuration with every include |
| `nginx -V` | Version and configure arguments (which modules are compiled in) |
| `sudo systemctl reload nginx` (or `nginx -s reload`) | New workers with the new configuration; old ones finish their requests |
| `nginx -s reopen` | Reopens log files after rotation (`USR1`) |
| `ps -o pid,etime,cmd -C nginx` | Shows old workers still "shutting down" after reloads |
| `curl -sv --resolve api.example.com:443:127.0.0.1 https://api.example.com/` | Tests one server block without touching DNS |
| `curl -s -o /dev/null -w '%{http_version}\n' https://app.example.com/` | Shows the negotiated HTTP version |

```bash
# Server errors from a JSON access log
jq -r 'select(.status >= 500) | [.time, .status, .uri, .upstream, .upstream_time] | @tsv' \
    /var/log/nginx/access.json | tail -n 20
```

## Key configuration

```nginx
# /etc/nginx/conf.d/cheat-sheet.conf: the patterns from the lessons in one place
upstream taskflow_api {
    server 127.0.0.1:3001 max_fails=3 fail_timeout=10s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=10s;
    keepalive 32;                          # default from 1.29.7; explicit for older versions
}

limit_req_zone $binary_remote_addr zone=api_ip:10m rate=20r/s;

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    add_header_inherit merge;              # 1.29.3+: locations keep server headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
    client_max_body_size 1m;
    limit_req_status 429;

    location / {
        limit_req zone=api_ip burst=40 nodelay;
        proxy_pass http://taskflow_api;    # no URI part: the request URI passes unchanged
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Request-Id $request_id;
        proxy_connect_timeout 2s;
        proxy_read_timeout 30s;
    }
}
```

Static app: `location ^~ /assets/ { try_files $uri =404; }` with a
one-year `immutable` cache, and `location / { try_files $uri $uri/
/index.html; }` with `no-cache`.

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| A hot exact path | `location = /path` | Search stops at once |
| A static tree regexes must not steal | `location ^~ /assets/` | Skips regex checks |
| A value from a header, cookie, or IP | `map` or `geo` | Declarative; no hidden locations |
| A redirect | `return 301 https://$host$request_uri;` | No regex needed |
| Unknown host names answered safely | `default_server` with `return 444` and `ssl_reject_handshake on` | No wrong site or certificate |
| Compression of hashed assets | Precompress, `gzip_static` and `brotli_static` | Maximum ratio, `sendfile` kept |
| Compression of API JSON | `gzip_comp_level` 4 to 6, `gzip_types application/json` | Good ratio at low CPU |
| Public dynamic responses under load | Microcache: 1 s, `proxy_cache_lock`, `use_stale updating` | Stampede becomes one request |
| Login protection | Strict `limit_req` with 429 on the login path | Slows password guessing |
| SSO for internal tools | `auth_request` to an auth service | Nginx asks, the service decides |
| Active health checks, cache purge | NGINX Plus, Angie PRO, or HAProxy | Not in open-source Nginx |

## Numbers and defaults to remember

- `worker_processes 1` (use `auto`); `worker_connections 512`, counting
  upstream connections; 10,000 idle keep-alive connections take about
  2.5 MB.
- Server name priority: exact, `*.leading`, `trailing.*`, first regex,
  then `default_server`.
- Location priority: `=`, then longest prefix (stop if `^~`), then first
  regex in file order, then the remembered prefix; 10 internal
  redirects at most, then 500.
- `client_max_body_size 1m` (413); `client_header_timeout` and
  `client_body_timeout` 60s (408); `keepalive_timeout 75s`;
  `keepalive_requests 1000`; `max_headers 1000` (1.29.8).
- `proxy_connect_timeout`, `proxy_send_timeout`, `proxy_read_timeout`
  60s, measured between operations, not per request.
- `proxy_buffering on`; `proxy_buffers 8 4k|8k`; temp files up to
  1024 MB.
- `proxy_next_upstream error timeout`; POST, PATCH, LOCK never retried
  after reaching a server unless `non_idempotent`.
- From 1.29.7: `keepalive 32 local` on upstream groups,
  `proxy_http_version 1.1`, no `Connection` header. Ubuntu 26.04 ships
  1.28.3. Node.js `keepAliveTimeout` is 5 s by default: set it above
  Nginx's upstream `keepalive_timeout` (60s).
- `proxy_cache_path` key zone: about 8,000 keys per MB; `inactive`
  10 minutes. `limit_req` zone: about 8,000 states per MB on 64-bit.
- `limit_req` `rate=10r/s` means one per 100 ms; 30 requests at once
  with `burst=20 nodelay`: 21 served, 9 rejected.
- `gzip` off, level 1, `gzip_types text/html`, `gzip_min_length 20`,
  `gzip_proxied off`, `gzip_vary off`.
- `sendfile` off by default; `sendfile_max_chunk 2m`;
  `http2_max_concurrent_streams 128`; HTTP/3 is experimental and needs
  UDP 443.
- Versions (late November 2026): mainline 1.31.10, stable 1.30.8.

## Top mistakes

- **One `add_header` in a location.** It drops every inherited header;
  include a snippet or use `add_header_inherit merge`.
- **`proxy_pass http://app/v1;`** without the trailing slash produces
  `/v1tasks`.
- **`location /files { alias /data/files/; }`.** Mismatched slashes allow
  path traversal.
- **`limit_req` next to `return`.** `return` runs first; nothing is
  limited.
- **Rate limits keyed on the load balancer's address.** Configure realip.
- **Caching per-user responses.** Nginx ignores `Authorization` and
  cookies when deciding what to cache.
- **Default `gzip_types`.** JSON, JS, and CSS stay uncompressed.
- **Node.js closing keep-alive sockets before Nginx.** Intermittent 502s.
- **HTTP/3 without UDP 443** open, or without `Alt-Svc` in every
  location that sets headers.

## Where to go deeper

- [Nginx architecture and configuration](nginx-architecture-and-request-processing.md)
- [Static files, compression, HTTP/2 and HTTP/3](static-files-compression-and-http2-http3.md)
- [Proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md)
- [Nginx interview questions and answers](interview-questions-and-answers.md)

Back to the [Nginx overview](../nginx.md).
