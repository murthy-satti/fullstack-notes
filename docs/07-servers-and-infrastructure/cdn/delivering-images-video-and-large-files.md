# Delivering Images, Video, and Large Files

Images, video, and large downloads are where most of a CDN's bytes go,
and each breaks a different default. Images need many variants of one
original, chosen per device and browser. Video is thousands of small
segment files whose playlists change every few seconds during a live
stream. Large downloads exceed cache size limits and arrive as byte-range
requests from download managers that resume after a dropped connection.
And all three often need protection: only paying customers may watch the
course video or download the installer.

This lesson covers the CDN side of each: image formats and on-the-fly
resizing services, how HLS and DASH segments and playlists are cached,
range requests and chunked caching for huge files, and the protection
options from referrer checks to signed cookies. Encoding ladders, video
platforms, and their costs are covered in
[video storage and streaming](../../08-devops-and-deployment/hosting-and-platforms/video-storage-and-streaming.md),
and uploading large files in
[file storage and uploads](../../03-backend-development/backend-concepts/file-storage-and-uploads.md).

## Why it matters

A product photo uploaded at 4000 x 3000 pixels has 12 million pixels; a
phone that shows it 320 CSS pixels wide on a 2x screen needs 640 x 480,
40 times fewer, and a modern format saves more on top. Serving originals
wastes the user's data plan and your egress. Video multiplies the effect:
one minute of 1080p at 5 Mbps is 37.5 MB, so a few thousand viewers turn
into terabytes. Large files expose limits: a CDN plan that caches objects
only up to 512 MB will pass a 2 GB installer straight to the origin for
every download unless you configure it otherwise.

Mistakes here are expensive and visible. Free-form image widths let bots
create unlimited variants that each cost a transformation. A live stream
whose playlist is cached for a minute plays a minute behind or stalls.
An unprotected segment URL ends up embedded on another site, and you pay
for its viewers.

## Real-world usage

- **AWS's own image service runs on CloudFront.** The
  [Dynamic Image Transformation for Amazon CloudFront](https://docs.aws.amazon.com/solutions/dynamic-image-transformation-for-amazon-cloudfront/)
  solution (version 8.1.3, October 2026; formerly Serverless Image
  Handler) normalises requests with CloudFront Functions and resizes with
  the `sharp` library on Lambda behind API Gateway or on ECS Fargate
  behind a load balancer. A customer quoted on the page, Fotaflo, says it
  migrated 75% of its image transformations "at roughly ¼ of the cost" of
  its previous third-party service.
- **New image formats arrive in browsers.** Google's
  [Shipping JPEG XL in Chrome](https://developer.chrome.com/blog/jpeg-xl-in-chrome)
  (October 2026) announced decoding from Chrome 155 with the Rust `jxl-rs`
  decoder; [Can I use](https://caniuse.com/avif) shows AVIF in every major
  browser (Chrome 85, Firefox 93, Safari 16.4, Edge 121).
- **CloudFront caches files up to 50 GB, and larger ones in ranges.**
  The [range GET documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RangeGETs.html)
  explains that CloudFront caches requested ranges and that a 100 GB
  object can be cached as 20 GB parts requested with `Range` headers.
- **Fastly and Cloudflare cache large files in segments.** Fastly's
  [Segmented Caching](https://www.fastly.com/documentation/guides/full-site-delivery/caching/segmented-caching/)
  caches "resources of any size" as separate pieces (without it, accounts
  created after June 2020 cache objects only up to 20 MB), and
  Cloudflare's [range request behaviour](https://developers.cloudflare.com/cache/reference/range-requests/)
  describes Origin Range Requests aligned to 1 MiB boundaries.

**Popular tools and providers:** Cloudflare Images, Dynamic Image
Transformation for Amazon CloudFront, Fastly Image Optimizer, Akamai
Image and Video Manager, Bunny Optimizer, imgix, Cloudinary, ImageKit;
AWS Elemental MediaPackage, Media CDN, Akamai Adaptive Media Delivery,
Cloudflare Stream, Bunny Stream; hls.js, Shaka Player; CloudFront signed
URLs and cookies, Cloudflare WAF token authentication, Akamai Token
Authentication, Bunny token authentication.

## How it works

### Image formats in late 2026

| Format | Best for | Browser support | Notes |
|---|---|---|---|
| JPEG | Photos, universal fallback | All | Baseline everything else is compared with |
| PNG | Screenshots, transparency, lossless | All | Large for photos |
| WebP | Photos and transparency, smaller than JPEG | All current browsers | Safe default modern format |
| AVIF | Photos at the smallest size | Chrome 85+, Firefox 93+, Safari 16.4+, Edge 121+ | Slower to encode; resize services cache the result |
| JPEG XL | Photos, lossless recompression of existing JPEGs | Chrome 155+, Firefox 158+, partial in Safari 17+, not in Edge yet | Serve only through `Accept` negotiation, with a fallback |
| SVG | Icons, logos, illustrations | All | Text; compress with Brotli; sanitise user uploads |
| Animated GIF | Nothing new | All | Replace with a muted, looping video or animated WebP |

The browser says what it accepts in the `Accept` header (for example
`image/avif,image/webp,*/*`). An image CDN picks the best format for that
header and keys its cache on the choice, either internally or with
`Vary: Accept`.

### Choosing sizes: srcset, sizes, and client hints

The page tells the browser which widths exist, and the browser picks one
for the layout width and screen density:

```text
<!-- the HTML side: the browser chooses a width; the CDN produces it -->
<img src="https://cdn.example.com/img/640/tasks/t_42/cover.jpg"
     srcset="https://cdn.example.com/img/320/tasks/t_42/cover.jpg 320w,
             https://cdn.example.com/img/640/tasks/t_42/cover.jpg 640w,
             https://cdn.example.com/img/1280/tasks/t_42/cover.jpg 1280w"
     sizes="(max-width: 600px) 100vw, 320px"
     width="640" height="480" alt="Task cover photo" loading="lazy">
```

Client hints (`Sec-CH-DPR`, `Sec-CH-Width`, `Sec-CH-Viewport-Width`, opted
into with an `Accept-CH` response header) let the server choose instead,
and Cloudflare's `width=auto` uses them, but only Chromium-based browsers
send them, so `srcset` remains the portable approach. The HTML side is
covered in [HTML images](../../02-frontend-development/html/images.md).

### How an image CDN works

![Diagram: the browser picks 640w from srcset on a 2x screen with a 320 px slot and sends Accept: image/avif; edge logic checks the width against an allowlist and picks AVIF, WebP, or JPEG from Accept; the variant cache is keyed by path, width, and format; on a miss the resizer fetches the 4000 x 3000, 2.4 MB original from R2 or S3, decodes, resizes, and encodes once per variant, and the AVIF variant is returned and stored for 30 days. The original has 12 million pixels and the 640 x 480 variant 0.3 million, 40 times fewer; 6 widths times 3 formats give 18 variants per original, so 10,000 originals give up to 180,000 variants; without an allowlist any width is a new variant and a cache miss.](edge-image-pipeline.svg)

1. The URL names the original and the transformation, as a path
   (`/img/640/...`), query parameters (`?w=640`), or a provider prefix
   (`/cdn-cgi/image/width=640,format=auto/...`).
2. The edge validates the parameters and picks the output format from
   `Accept`.
3. The cache key includes the source and every parameter that changes the
   output. A hit returns the stored variant.
4. On a miss, the transformation service fetches the original (often from
   a shield or the original's own cache), resizes, re-encodes, strips
   metadata, and the result is cached like any other object.

The cost drivers follow: transformations (per unique variant or per
request), stored originals, and delivered bytes. Cloudflare, for example,
bills **unique transformations per calendar month**, counting a source
image plus its parameters once no matter how often it is requested, and
excluding `format` and `quality` from what makes a transformation
unique; the Free plan includes 5,000 a month and then serves only
already-cached transformations.

### Image service options

| Option | What it is | You manage | Pricing model (relative) | Fits |
|---|---|---|---|---|
| Cloudflare Images (transformations) | URL or Worker transformations on Cloudflare's edge, optional image storage | URL format or Worker, allowlist | Per unique transformation per month; storage and delivery for hosted images | Sites already on Cloudflare |
| Dynamic Image Transformation for CloudFront | AWS Solution deployed in your account: CloudFront, CloudFront Functions, Lambda or ECS with `sharp` | The deployment, updates, scaling limits | AWS usage (compute, CloudFront, S3); no per-image licence | AWS shops wanting control and their own account |
| Fastly Image Optimizer, Akamai Image and Video Manager | Add-ons inside the CDN | Configuration | Contract or add-on pricing | Existing Fastly or Akamai customers |
| Bunny Optimizer | Image optimisation add-on for a pull zone | A toggle and URL parameters | Add-on priced per zone | Budget sites on Bunny |
| imgix, Cloudinary, ImageKit | Third-party image CDNs and media APIs, sitting in front of your storage | Source connection, URL parameters | Plans with monthly usage allowances | Teams wanting a media API, transformations, and a dashboard without running anything |
| Framework image endpoints (Next.js `next/image` on Vercel or Netlify) | Built into the hosting platform | Component props, allowed sizes | Included allowances, then usage | Apps already on those platforms |

AWS's older pattern of resizing through S3 Object Lambda is no longer an
option for new accounts: S3 Object Lambda closed to new customers on
November 7, 2025, and AWS points to the Dynamic Image Transformation
solution or Lambda behind CloudFront instead.

### Video: segments, playlists, and their TTLs

An HLS or DASH stream is a set of ordinary HTTP objects: a **master
playlist** listing the renditions, a **media playlist** per rendition
listing segment URLs, and **segments** of 2 to 6 seconds each (`.ts`, or
fragmented MP4 `.m4s` with CMAF). The CDN caches them like other files,
but with different rules:

| Object | Video on demand | Live |
|---|---|---|
| Segments | Immutable: cache for days or longer | Immutable once written: cache for at least the DVR window |
| Media playlist | Complete and final: cache long, purge on re-encode | Changes every target duration: cache at most about half a segment duration (often 1 to 2 s) |
| Master playlist | Cache long | Cache moderately; it rarely changes during an event |
| Low-latency HLS playlist requests | Not used | Blocking reloads carry `_HLS_msn` and `_HLS_part` query parameters, which must stay in the cache key |

Live video is also the textbook case for request collapsing: when a new
segment appears, every viewer requests it within the same second.

```text
Live event: 10,000 concurrent viewers, 4-second segments, 4 renditions, average 3 Mbps watched
At the edge:   10,000 / 4 s = 2,500 segment requests/s + 2,500 playlist reloads/s
               10,000 x 3 Mbps = 30 Gbps delivered
At the origin, with a shield and collapsing:
               4 renditions x (1 segment + 1 playlist) per 4 s = 2 requests/s
               about 10 Mbps (one copy of each rendition)
```

Two more pieces show up in video delivery:

- **Low-latency HLS** splits segments into partial segments
  (`EXT-X-PART`), lets players block on a playlist request until the next
  part exists (`_HLS_msn` and `_HLS_part` parameters, advertised with
  `EXT-X-SERVER-CONTROL`), and hints the next part's URL with
  `EXT-X-PRELOAD-HINT`. CDNs must forward those query parameters, hold
  blocked requests open, and collapse them.
- **Common Media Client Data (CMCD, CTA-5004)** lets players send
  measurements such as encoded bitrate (`br`), buffer length (`bl`), and a
  session ID (`sid`) with each request, as a query parameter or headers,
  so CDN logs can be joined with player quality. Keep CMCD parameters out
  of the cache key.

### Large files and range requests

HTTP range requests ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#name-range-requests))
let a client ask for part of a resource:

- The server advertises support with `Accept-Ranges: bytes`.
- The client sends `Range: bytes=0-1048575` and gets `206 Partial Content`
  with `Content-Range: bytes 0-1048575/2147483648`; a range beyond the end
  returns `416 Range Not Satisfiable`; several ranges in one request return
  a `multipart/byteranges` body.
- To resume safely, the client adds `If-Range` with the strong `ETag` it
  saw earlier; if the file changed, the server sends the whole new file
  with `200` instead of splicing two versions together.

![Diagram: a download manager asks for bytes 2,500,000 to 3,600,000 of a 2 GiB file; the edge stores the file as 1 MiB chunks and maps the request to chunk 2, bytes 2,097,152 to 3,145,727, which is cached, and chunk 3, bytes 3,145,728 to 4,194,303, which is missing; it asks the origin for bytes 3145728-4194303 only, gets 206 and stores the chunk, then answers the client with 206 Partial Content and Content-Range bytes 2500000-3600000/2147483648.](range-requests-chunked-cache.svg)

How CDNs treat large objects differs, and this decides your origin
egress:

| CDN | Largest cacheable object | Range behaviour |
|---|---|---|
| CloudFront | 50 GB per response | May request a larger range than asked and caches ranges; larger files can be cached as ranged parts |
| Cloudflare | 512 MB on Free, Pro, Business; 5 GB on Enterprise by default | Origin Range Requests fetch 1 MiB-aligned chunks; without them a cacheable miss may fetch the whole file |
| Fastly | 20 MB without Segmented Caching (accounts created after June 17, 2020) | Segmented Caching stores any size as pieces and fills only missing ones |
| Your own Nginx tier | Disk size | The `slice` module splits files into fixed-size ranges ([ngx_http_slice_module](https://nginx.org/en/docs/http/ngx_http_slice_module.html)) |

Worked example: TaskFlow Desktop's 2 GiB installer is downloaded 50,000
times in launch week, about 100 TiB of delivery. With chunked caching and
a shield, the origin sends roughly one copy per shield location, a few
GiB. If the CDN cannot cache it (too large for the plan) and passes every
request through, the origin sends all 100 TiB, and if a client's resumed
range forces a full-file fetch on a miss, the origin sends even more than
the client receives.

### Protecting content

| Method | How it works | Stops | Does not stop |
|---|---|---|---|
| Referrer allowlist (hotlink protection) | Reject requests whose `Referer` is another site | Casual embedding on other sites | Direct downloads, apps, and anyone who removes or fakes the header |
| CORS | Browsers refuse cross-origin script access | Other sites reading files from scripts | Plain `<img>`, `<video>`, or downloads |
| Signed URL | URL carries an expiry and a signature checked at the edge | Sharing a link after it expires | Sharing it before it expires; one URL per file |
| Signed cookie | Cookies carry a policy (path prefix, expiry) and a signature | Access to a whole folder (an HLS video) without logging in | A logged-in user saving the stream |
| HMAC token at the edge | WAF or edge code checks a timed MAC (Cloudflare `is_timed_hmac_valid_v0`, Akamai Token Authentication, Bunny tokens) | Same as signed URLs | Same as signed URLs |
| Geo restriction | Allow or block countries at the edge | Licensing by territory, coarsely | VPN users |
| DRM | Licence server and decryption inside the device | Copying the decrypted media in normal clients | Screen capture |

Use referrer checks only as a bandwidth guard. For anything you sell,
use signed URLs or cookies with short lifetimes, generated after an
entitlement check, and add DRM when contracts require it (explained in
the [video lesson](../../08-devops-and-deployment/hosting-and-platforms/video-storage-and-streaming.md)).
CloudFront signed URLs and cookies come in two forms: a **canned policy**
(one URL, an expiry: `Expires`, `Signature`, `Key-Pair-Id`) and a
**custom policy** (a wildcard resource, optional start time and IP range,
carried in `Policy`). Signatures use RSA or ECDSA keys from a trusted key
group, with SHA-1 by default or SHA-256 when `Hash-Algorithm=SHA256` is
added.

![Diagram: the player posts to /api/videos/v_8f2c/access; the TaskFlow API checks that the user may watch, signs a policy for /videos/v_8f2c/* valid for 2 hours, and returns four signed cookies, CloudFront-Policy, CloudFront-Signature, CloudFront-Key-Pair-Id, and CloudFront-Hash-Algorithm, with Domain example.com and Path /videos/v_8f2c/; the player requests master.m3u8 with the cookies; the CloudFront PoP verifies the signature, resource, and expiry and on a miss fetches the playlist from the origin bucket through origin access control; segment requests carry the same cookies and are served from cache because the cache key ignores cookies; a request without valid cookies or after expiry gets 403 from the PoP and never reaches the origin.](signed-cookies-hls-flow.svg)

## When to use and when not to use

| Content | Approach | Avoid |
|---|---|---|
| User-uploaded photos | Store originals; resize at the edge with an allowlist of widths; `srcset` | Pre-generating every size for every upload; free-form widths |
| Icons and logos | SVG, cached for a year with hashed names | Raster sprites at several densities |
| Video on demand | HLS or DASH segments from object storage through a CDN or a video platform | One large MP4 for long videos |
| Live video | A managed live service or a packager plus a CDN with short playlist TTLs | Caching live playlists for long |
| Installers, datasets, backups for download | Object storage behind a CDN with range caching, or a signed URL straight to storage | Serving through the API process |
| Paid or private media | Signed cookies or URLs after an entitlement check; DRM if required | Referrer checks as the only control |

## Practical examples

### Resizing images on Cloudflare with an allowlist

```ts
// src/image-worker.ts: resize images on Cloudflare with an allowlist of widths and automatic format
const WIDTHS = [160, 320, 640, 960, 1280, 1920]; // the only sizes the frontend's srcset uses
const ORIGIN = "https://media-origin.example.com"; // bucket or server that holds the originals

export default {
  async fetch(request): Promise<Response> {
    const url = new URL(request.url);
    // /img/<width>/<original path>, for example /img/640/tasks/t_42/cover.jpg
    const match = /^\/img\/(\d+)\/([\w\-/]+\.(?:jpe?g|png|webp|avif))$/i.exec(url.pathname);
    if (!match) return new Response("not found", { status: 404 });
    const width = Number(match[1]);
    if (!WIDTHS.includes(width)) return new Response("unsupported width", { status: 400 });

    // Pick the best format the browser accepts; each format is cached as its own variant
    const accept = request.headers.get("accept") ?? "";
    const image: RequestInitCfPropertiesImage = { width, fit: "scale-down", quality: 80, metadata: "none" };
    if (accept.includes("image/avif")) image.format = "avif";
    else if (accept.includes("image/webp")) image.format = "webp";

    const resized = await fetch(`${ORIGIN}/${match[2]}`, { cf: { image, cacheTtl: 2592000 } });
    const response = new Response(resized.body, resized);
    response.headers.set("cache-control", "public, max-age=2592000");
    response.headers.set("vary", "Accept"); // downstream caches must not mix formats
    return response;
  },
} satisfies ExportedHandler;
```

The code type-checks against `@cloudflare/workers-types`. Run under
Node.js with a mocked `fetch` that echoes the options it receives:

```text
$ node --experimental-strip-types test-image.mjs
200 origin/tasks/t_42/cover.jpg {"width":640,"fit":"scale-down","quality":80,"metadata":"none","format":"avif"}
200 origin/tasks/t_42/cover.jpg {"width":640,"fit":"scale-down","quality":80,"metadata":"none","format":"webp"}
200 origin/tasks/t_42/cover.jpg {"width":640,"fit":"scale-down","quality":80,"metadata":"none"}
400 unsupported width
404 not found
```

A width of 641 is refused, so bots cannot mint new variants, and the
path pattern rejects anything that is not an image path.

### Signed cookies for a course video and signed URLs for downloads

The signing module uses the AWS SDK's `@aws-sdk/cloudfront-signer`. The
private key's public half is in a CloudFront key group that the video and
download behaviours trust.

```js
// src/media/cdn-signing.js: CloudFront signed cookies for a video folder, signed URLs for single files
import { getSignedCookies, getSignedUrl } from "@aws-sdk/cloudfront-signer";

const CDN = "https://cdn.example.com";
const KEY_PAIR_ID = process.env.CF_KEY_PAIR_ID ?? "";        // public key ID in the behavior's trusted key group
const PRIVATE_KEY = process.env.CF_SIGNING_PRIVATE_KEY ?? ""; // PEM, loaded from a secrets manager at startup

// Custom policy with a wildcard: one set of cookies covers the playlists and every segment of one video
/** @param {string} videoId */
export function videoCookies(videoId, seconds = 2 * 3600) {
  const expires = Math.floor(Date.now() / 1000) + seconds;
  const policy = JSON.stringify({
    Statement: [{
      Resource: `${CDN}/videos/${videoId}/*`,
      Condition: { DateLessThan: { "AWS:EpochTime": expires } },
    }],
  });
  return getSignedCookies({ policy, keyPairId: KEY_PAIR_ID, privateKey: PRIVATE_KEY, algorithm: "SHA256" });
}

// Canned policy: one file, one expiry; the URL carries Expires, Signature, Key-Pair-Id, Hash-Algorithm
/** @param {string} path */
export function downloadUrl(path, minutes = 15) {
  return getSignedUrl({
    url: `${CDN}${path}`,
    keyPairId: KEY_PAIR_ID,
    privateKey: PRIVATE_KEY,
    dateLessThan: new Date(Date.now() + minutes * 60_000),
    algorithm: "SHA256",
  });
}
```

```js
// src/routes/media-access.js: entitlement check first, then cookies or a URL
import express from "express";
import { videoCookies, downloadUrl } from "../media/cdn-signing.js";
import { requireUser, canWatch, canDownload } from "../auth/permissions.js";

export const router = express.Router();

router.post("/api/videos/:id/access", requireUser, async (req, res) => {
  const { id } = req.params;
  if (!/^v_[a-z0-9]{4,}$/.test(id) || !(await canWatch(req.user, id))) return res.sendStatus(403);
  // api.example.com may set cookies for the parent domain, so the browser sends them to cdn.example.com
  const options = { domain: "example.com", path: `/videos/${id}/`, secure: true, httpOnly: true, sameSite: "lax", maxAge: 2 * 3600 * 1000 };
  for (const [name, value] of Object.entries(videoCookies(id))) res.cookie(name, String(value), options);
  res.json({ playlist: `https://cdn.example.com/videos/${id}/master.m3u8` });
});

router.get("/api/downloads/desktop", requireUser, async (req, res) => {
  if (!(await canDownload(req.user))) return res.sendStatus(403);
  res.redirect(302, downloadUrl("/downloads/taskflow-desktop-2.4.0.dmg"));
});
```

The signing module was tested with a throwaway RSA key: the cookies'
policy and the URL's canned policy were re-built and their signatures
verified with the public key, as CloudFront does at the edge.

```text
$ node test-signing.mjs
CloudFront-Key-Pair-Id, CloudFront-Signature, CloudFront-Policy, CloudFront-Hash-Algorithm
policy: {"Statement":[{"Resource":"https://cdn.example.com/videos/v_8f2c/*","Condition":{"DateLessThan":{"AWS:EpochTime":1795895173}}}]}
cookie signature valid: true
url params: Expires, Key-Pair-Id, Signature, Hash-Algorithm | hash: SHA256
url signature valid: true
```

Three details make it work in a browser. The cookies use
`Domain=example.com`, because a response from `api.example.com` cannot
set cookies for `cdn.example.com` directly. The player must send them on
cross-origin requests: with hls.js, set
`xhrSetup: (xhr) => { xhr.withCredentials = true; }`. And the CDN must
answer those requests with `Access-Control-Allow-Origin:
https://app.example.com` and `Access-Control-Allow-Credentials: true`
(a CloudFront response headers policy can add both). Keep cookies out of
the cache key so all entitled viewers share the cached segments.

### Timed HMAC tokens on Cloudflare

On Cloudflare (Pro plan and above), a WAF custom rule can verify a timed
HMAC without any code at the edge. The rule, from Cloudflare's
documentation, blocks requests to the downloads host whose token is
missing, wrong, or older than three hours (10,800 seconds); the last
argument is the length of the `?verify=` separator:

```text
(http.host eq "downloads.example.com" and not is_timed_hmac_valid_v0(
"<secret>", http.request.uri, 10800, http.request.timestamp.sec, 8))
```

The application creates URLs with the same secret:

```js
// src/media/cf-hmac-token.mjs: URLs accepted by a Cloudflare WAF rule using is_timed_hmac_valid_v0()
import { createHmac } from "node:crypto";

// MAC = Base64(HMAC-SHA256(secret, path + timestamp)), URL-encoded, sent as the last parameter
export function signedPath(path, secret, now = Math.floor(Date.now() / 1000)) {
  const mac = createHmac("sha256", secret).update(`${path}${now}`).digest("base64");
  return `${path}?verify=${now}-${encodeURIComponent(mac)}`;
}
```

```text
# example: signedPath("/releases/taskflow-desktop-2.4.0.dmg", "<secret>", 1795800000)
/releases/taskflow-desktop-2.4.0.dmg?verify=1795800000-FfACmktdZ7VM%2F8eERfhSuf%2FLaztk67Qb%2Bv04k46RJLc%3D
```

Configure the cache to ignore the `verify` parameter (a cache rule that
ignores the query string for that host), or every token becomes a
separate cache entry.

### Range requests and resumable downloads with curl

```bash
# Ask for the first MiB only, then the last 100 bytes, then resume a partial download
curl -s -D - -o part1.bin -r 0-1048575 https://cdn.example.com/downloads/taskflow-desktop-2.4.0.dmg \
  | grep -iE '^(HTTP/|content-range|content-length|accept-ranges|etag|age|x-cache)'
curl -s -D - -o tail.bin -H 'Range: bytes=-100' https://cdn.example.com/downloads/taskflow-desktop-2.4.0.dmg \
  | grep -iE '^(HTTP/|content-range)'
curl -C - -o taskflow-desktop-2.4.0.dmg https://cdn.example.com/downloads/taskflow-desktop-2.4.0.dmg
```

```text
# example output
HTTP/2 206
accept-ranges: bytes
content-range: bytes 0-1048575/2147483648
content-length: 1048576
etag: "6c3e8f1b2a7d4e90b1f2c3d4e5f60718"
age: 812
x-cache: Hit from cloudfront

HTTP/2 206
content-range: bytes 2147483548-2147483647/2147483648
```

`curl -C -` reads the size of the partial file and sends a matching
`Range` header, which is exactly what browser download managers do. If
the CDN answers a range request with `200` and the full body, check that
the origin sends `Accept-Ranges: bytes` and a `Content-Length` and does
not use chunked transfer encoding (CloudFront then returns the whole
object).

## Best practices

- Keep one high-quality original per image and generate variants on
  demand, with an allowlist of widths and formats.
- Let the image service choose the format from `Accept`; serve AVIF or
  WebP with a JPEG fallback, and JPEG XL only through negotiation.
- Set explicit `width` and `height` on images and use `srcset` and
  `sizes`, so browsers download the right variant and the layout does not
  shift.
- For video, cache segments for a long time, live playlists for about half
  a segment duration or less, and keep `_HLS_msn` and `_HLS_part` in the
  cache key and CMCD parameters out of it.
- Put a shield in front of video and download origins and make sure the
  CDN collapses requests.
- For large files, check the plan's cacheable size limit and enable
  chunked or segmented caching; make sure the origin supports ranges and
  strong `ETag`s.
- Protect paid content with short-lived signed URLs or cookies issued
  after an entitlement check; rotate signing keys through the key group.
- Keep signatures, tokens, and session cookies out of cache keys.

## In production

- **The image bill grows every month without more users.**
  *Detect:* unique transformations far exceed images x allowed sizes;
  logs show odd widths from a few IP ranges. *Cause:* free-form
  transformation parameters scraped or abused. *Fix:* allowlist widths and
  formats at the edge and return 400 for others.
- **Safari users get broken images after enabling a new format.**
  *Detect:* errors only for some browsers; responses carry a format their
  `Accept` header did not list. *Cause:* the format was chosen without
  negotiation, or a downstream cache mixed variants. *Fix:* choose from
  `Accept`, send `Vary: Accept` (or key internally), and purge.
- **The live stream runs a minute behind or freezes.**
  *Detect:* the `Age` of media playlists in CDN responses is far above
  the segment duration. *Cause:* playlists cached with the same TTL as
  segments. *Fix:* a separate cache rule for `.m3u8` and `.mpd` with a TTL
  of about half the target duration.
- **Course videos play on another website.**
  *Detect:* CDN logs show segment requests with foreign referrers or many
  IPs on one URL. *Cause:* unsigned, permanent URLs. *Fix:* signed cookies
  scoped to the video's path with short expiry, and rotate keys.
- **Downloads of the installer hammer the origin.**
  *Detect:* origin egress for `/downloads/` matches CDN egress; CDN logs
  show `Miss` or `BYPASS` for the file. *Cause:* the file exceeds the
  plan's cacheable size, or ranges are not cached. *Fix:* enable Origin
  Range Requests or Segmented Caching, use a plan or CDN that caches large
  objects, or serve downloads from a signed storage URL.
- **Signed cookies work on desktop but videos fail in one browser.**
  *Detect:* 403 responses for segment requests that lack the cookies.
  *Cause:* the player is not sending credentials cross-origin, or the CDN
  is missing `Access-Control-Allow-Credentials`. *Fix:* enable
  `withCredentials` in the player and add the CORS headers for the app's
  origin.

## Important terminology

- **Variant (image):** One width, format, and quality of an original
  image, cached separately.
- **Unique transformation:** A source image plus a set of parameters,
  counted once per billing period by Cloudflare.
- **srcset / sizes:** HTML attributes that list image candidates and the
  layout width so the browser chooses.
- **Client hints:** Request headers such as `Sec-CH-DPR` that describe
  the device, sent by Chromium browsers when asked.
- **Master and media playlist:** The HLS file listing renditions, and the
  file listing one rendition's segments.
- **Target duration:** The maximum segment length declared in an HLS
  media playlist.
- **LL-HLS:** Low-latency HLS with partial segments and blocking playlist
  reloads.
- **CMCD:** Common Media Client Data, player measurements sent with media
  requests.
- **Range request / 206 / If-Range:** Asking for part of a file, the
  partial response status, and the condition that makes resuming safe.
- **Segmented (chunked) caching:** Storing large objects as fixed-size
  pieces filled on demand.
- **Canned and custom policy:** CloudFront's single-file and wildcard
  forms of signed URLs and cookies.
- **Hotlinking:** Another site embedding your files so you pay for its
  traffic.

## Common mistakes and misconceptions

- Serving original uploads to phones.
- Letting clients request any width or quality.
- Choosing image formats without reading `Accept`.
- Caching live playlists like segments.
- Putting tokens, signatures, or CMCD parameters in the cache key.
- Assuming every CDN plan caches multi-gigabyte files.
- Treating referrer checks as access control.
- Signing one URL per HLS segment instead of using signed cookies or a
  path-scoped token.

## Revision questions

1. A product page shows a photo in a 360 CSS pixel slot on 3x phones.
   Which width should the CDN produce, and how many times fewer pixels is
   that than a 4000 x 3000 original? (1080 x 810 = 0.87 million pixels,
   about 14 times fewer than 12 million.)
2. How does an image CDN choose between AVIF, WebP, and JPEG, and how must
   it key its cache?
3. Why must live media playlists have short TTLs while segments can be
   cached for a long time?
4. A live event has 20,000 viewers, 6-second segments, and 5 renditions.
   Estimate segment requests per second at the edge and at the origin
   with a shield and collapsing. (About 3,333 per second at the edge;
   5 per 6 seconds, under 1 per second, at the origin.)
5. Explain `Range`, `206`, `Content-Range`, and `If-Range` in a resumed
   download.
6. Why might a 2 GB file be fetched from the origin on every download,
   and how do you fix it on CloudFront, Cloudflare, and Fastly?
7. When do you choose signed cookies over signed URLs on CloudFront?
8. What does a referrer check stop, and what does it not stop?

## Further learning

- [Cloudflare Images: Transformation features](https://developers.cloudflare.com/images/optimization/features/)
- [Dynamic Image Transformation for Amazon CloudFront](https://docs.aws.amazon.com/solutions/dynamic-image-transformation-for-amazon-cloudfront/)
- [Amazon CloudFront: Decide to use signed URLs or signed cookies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-choosing-signed-urls-cookies.html)
- [Cloudflare WAF: Configure token authentication](https://developers.cloudflare.com/waf/custom-rules/use-cases/configure-token-authentication/)
- [RFC 8216: HTTP Live Streaming](https://www.rfc-editor.org/rfc/rfc8216)
- [RFC 9110: Range requests](https://www.rfc-editor.org/rfc/rfc9110#name-range-requests)
- Next: [CDN interview questions and answers](interview-questions-and-answers.md). Back to the [CDN overview](../cdn.md).
