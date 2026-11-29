# Email Sending Services

TaskFlow sends password resets, invitations, due-date reminders, and
weekly digests, and it receives replies that should become comments on
tasks. Almost no team runs its own mail servers for this; they use an
email sending service (also called an email API or ESP) that owns IP
reputation, queues, retries, bounce processing, and feedback from mailbox
providers. This lesson explains what those services do underneath, SMTP
versus HTTP APIs, how to integrate one robustly (an outbox, idempotent
retries, signed webhooks, suppression), how inbound email works, why
self-hosting rarely pays off, and then compares Amazon SES, SendGrid,
Postmark, Mailgun, Resend, Brevo, Mailchimp Transactional, Azure
Communication Services Email, and Cloudflare Email Service.

Authentication (SPF, DKIM, DMARC), the DNS records each provider asks
for, mailbox-provider rules, unsubscribe headers, an SES sending example,
and IP warm-up are covered in
[email deliverability: SPF, DKIM and DMARC](../../08-devops-and-deployment/domains-dns-and-email/email-deliverability-spf-dkim-dmarc.md);
this lesson does not repeat them.

## Why it matters

Email is the product's identity layer: if a password reset or a login
code does not arrive in a minute, the user is locked out. Sending it well
is harder than it looks: receiving servers throttle unknown senders,
defer mail for hours, silently junk it, or reject it based on the
reputation of the sending IP and domain. A sending service absorbs most
of that, but only if the application uses it properly: sending from a
background job rather than the request, retrying without duplicating,
listening for bounces and complaints, and never sending again to
addresses that complained.

The choice of service also matters beyond price: some are built for
transactional mail and refuse bulk marketing, some for marketing teams
with campaign editors, some are cheapest at scale but leave more
tooling to you, and one major option (Azure Communication Services
Email) is now retiring.

## Real-world usage

- **Clouds block direct sending.** Google Cloud's
  [sending email guide](https://docs.cloud.google.com/compute/docs/tutorials/sending-mail)
  states that connections to TCP port 25 outside the VPC network are
  blocked and recommends a trusted provider such as SendGrid, Mailgun,
  or Mailjet; Amazon EC2's
  [quotas page](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-resource-limits.html)
  says outbound port 25 to public addresses is blocked by default until
  you request removal.
- **A retiring service.** Microsoft's
  [retirement guide for Azure Communication Services](https://learn.microsoft.com/en-us/azure/communication-services/acs-retirement-and-breaking-changes-guide)
  lists ACS Email as retiring, supported until 30 September 2028, and
  recommends migrating rather than onboarding new solutions; it points
  to Microsoft 365 High Volume Email, Exchange Online, or marketplace
  partners.
- **Idempotent sends.** Resend's
  [send email API](https://resend.com/docs/api-reference/emails/send-email)
  accepts an `Idempotency-Key` header, kept for 24 hours, so a retried
  request does not send the same email twice.
- **Transactional as an add-on.** Mailchimp's
  [transactional email page](https://mailchimp.com/features/transactional-email/)
  describes Mailchimp Transactional (formerly Mandrill) as an add-on for
  Standard and Premium plans, sold in blocks of 25,000 emails.
- **A CDN becomes an email provider.** Cloudflare's
  [Email Service documentation](https://developers.cloudflare.com/email-service/)
  combines Email Routing for inbound mail with Email Sending (in beta),
  available through a Workers binding, a REST API, or SMTP.

**Popular tools and providers:** Amazon SES, Twilio SendGrid, Postmark,
Mailgun and Mailjet (both Sinch brands), Resend, Brevo, Mailchimp
Transactional, Cloudflare Email Service; Nodemailer for SMTP in Node.js;
React Email and MJML for templates; Google Postmaster Tools and
Microsoft SNDS for reputation.

## How it works

### What a sending service does for you

- **Reputation.** It sends from IP pools whose reputation it protects by
  vetting customers and suspending abusers, and from addresses that
  mailbox providers already know.
- **Delivery mechanics.** It holds a queue per destination, opens SMTP
  connections to the recipient's MX hosts, respects their rate limits,
  and retries temporary failures (4xx replies) for hours or days.
- **Signing and bounce handling.** It signs with DKIM for your domain and
  uses its own (or your custom) Return-Path so bounces come back to it.
- **Feedback.** It processes bounces and complaint feedback loops,
  maintains a suppression list, and reports events to you by webhook.
- **Extras.** Templates, analytics, message streams or IP pools per type
  of mail, inbound processing, and regional data residency.

A `200` or `250 OK` from the provider means **accepted for delivery**,
not delivered. Delivery, deferral, and bounce arrive later as events.

### SMTP or an HTTP API

| | SMTP submission | HTTP API |
|---|---|---|
| Transport | SMTP on port 587 with STARTTLS (or 465 with implicit TLS), username and password or API key | HTTPS POST with a bearer token or API key |
| Portability | Any provider; change host and credentials | Each provider's JSON shape and SDK |
| Throughput | Persistent pooled connections; several round trips per message | One request per message, or batch endpoints |
| Errors | SMTP reply codes during the session (`4xx` retry later, `5xx` permanent; enhanced codes such as `5.1.1` for a bad mailbox) | HTTP status codes and JSON errors (`429` rate limit, `5xx` retry) |
| Features | Headers only; metadata through custom headers | Tags, metadata, templates, scheduled send, idempotency keys, batch |
| Use it for | Legacy apps, frameworks and appliances that only speak SMTP, provider-neutral code | New application code, where features and clear errors matter |

Either way, send from a background job, keep connection reuse on (an SMTP
pool or HTTP keep-alive), and put the provider behind one function in
your code so changing providers is a small change.

### Sending from an application, robustly

![Diagram: outbound, the TaskFlow API writes an outbox record and returns; an email worker reads the queue or collection, renders the message, checks the suppression list, and sends through the provider's HTTPS API or SMTP on port 587, which delivers to recipient servers such as Gmail and Outlook.com. Events, the provider posts delivered, bounced, and complained events to an event webhook that verifies the signature and updates the suppression list, which the worker checks before every send. Inbound, a customer replies to task-42@reply.example.com; the MX for reply.example.com points at the provider's inbound service, which parses the MIME message and posts it to an inbound endpoint that verifies it, strips quoted text, and adds a comment to the task.](email-sending-architecture.svg)

- **Outbox, not inline.** The request handler writes "send password reset
  to user 42" to an outbox (a collection or queue) in the same
  transaction as the business change; a worker sends it. A provider
  outage then delays mail instead of failing sign-ups, and nothing is
  sent for a transaction that rolled back. The pattern is covered in
  [background jobs and scheduling](../../03-backend-development/backend-concepts/background-jobs-and-scheduling.md).
- **Idempotency.** Workers retry, so give each logical email a stable key
  (`pwreset:<userId>:<tokenId>`) and pass it as the provider's
  idempotency key where supported, or record "sent" with the provider's
  message ID before acknowledging the job.
- **Retry only what can succeed.** Retry `429`, `5xx`, timeouts, and SMTP
  `4xx`, honouring `Retry-After`, with exponential backoff and jitter.
  Do not retry `4xx` validation errors or SMTP `5xx`; record them.
- **Rate limits.** Providers cap requests per second per account; a burst
  of 50,000 digests needs a worker with controlled concurrency, not
  `Promise.all`.
- **One suppression list you own,** keyed by address and category,
  checked before every send and fed by events; it survives a provider
  change.
- **Store the message ID** returned by the provider, so events can be
  matched to users and support can trace "I never got the email".

### Events and webhooks

| Event | Meaning | What to do |
|---|---|---|
| Accepted / processed | The provider took the message | Nothing; useful for tracing |
| Delivered | The recipient's server accepted it | Mark sent; it may still be in spam |
| Deferred | A temporary failure; the provider will retry | Alert only if it persists |
| Bounce (hard, permanent) | The address does not exist or rejects you | Suppress immediately |
| Bounce (soft, temporary) | Mailbox full, server busy | Suppress after repeated failures |
| Complaint | The recipient pressed "spam" | Suppress that category at once |
| Open, click | Tracking pixel or redirect fired | Treat opens as rough: privacy features preload images and inflate them |
| Unsubscribe | A list-unsubscribe or preference-center action | Stop that category |

Webhook endpoints are public URLs, so verify every request: Mailgun signs
with an HMAC-SHA256 over a timestamp and token, SendGrid's Signed Event
Webhook uses an ECDSA signature in the
`X-Twilio-Email-Event-Webhook-Signature` header, and SES publishes events
through SNS (signed messages) or EventBridge. Reject stale timestamps and
replayed tokens, answer `2xx` quickly, and process asynchronously;
providers retry on errors and may deliver events more than once or out of
order.

### Inbound email

Inbound mail needs an MX record pointing at a service that accepts SMTP
and hands each message to your application. Use a dedicated subdomain
(`reply.example.com`) so your staff mailboxes at `example.com` are
untouched.

| Provider | Inbound feature | What you receive |
|---|---|---|
| Amazon SES | Email receiving with receipt rules (in Regions that support it); Mail Manager as a full email gateway | The message stored in S3, plus Lambda or SNS triggers |
| SendGrid | Inbound Parse | A multipart POST with parsed fields and attachments |
| Mailgun | Routes (filters on recipient or headers, then forward or store) | A signed POST, or a stored message to fetch |
| Postmark | Inbound processing (Pro plans and above) | A JSON POST with text, HTML, attachments, and spam score |
| Resend | Inbound receiving on all plans | Parsed messages; received mail counts toward the plan's quota |
| Cloudflare | Email Routing with Email Workers | The message inside a Worker, or forwarded to an address |

For reply-by-email, put a signed token in the address
(`task-42.<signature>@reply.example.com`) or in a `Reply-To`, verify it
on receipt, strip quoted history and signatures, enforce size limits, and
treat attachments as untrusted uploads.

### Shared and dedicated IPs

Most senders should stay on the provider's shared pools; a dedicated IP
needs steady volume to keep a reputation (warm-up is covered in the
deliverability lesson). Providers gate them by volume: Postmark offers
dedicated IPs to senders of 300,000 or more emails a month on Pro plans
and above, Mailgun from its higher-volume tiers, and Resend as an add-on
for senders above 3,000 emails a day on its Scale plan; SES offers
standard and managed dedicated IPs.

### Why self-hosting a mail server rarely pays off

Running Postfix on a VM to send directly to Gmail looks cheap and is
not:

- **Port 25 is blocked** by default on AWS and Google Cloud, and on most
  Azure subscription types; you must ask, and may be refused.
- **No reputation.** A new IP, especially in a cloud range that spammers
  also rent, starts with none or a bad one; mail goes to spam or is
  rejected until you warm it up for weeks.
- **Plumbing you must own:** reverse DNS that matches forward DNS, TLS,
  DKIM signing and key rotation, bounce parsing, feedback-loop
  registration with mailbox providers, queue management, blocklist
  monitoring and delisting, and abuse handling, with someone on call.

Self-hosting makes sense for very large senders with a deliverability
team, or for regulated isolation. A local relay is fine: Postfix
accepting mail from old applications and relaying it to a provider on
port 587 (a "smarthost") keeps the provider's reputation.

### Options

**Amazon SES.** AWS's email service: API v2, SMTP endpoints, configuration
sets that publish events to SNS, EventBridge, Amazon Data Firehose, or
CloudWatch, an account-level suppression list, Virtual Deliverability
Manager, dedicated IPs, email receiving, and Mail Manager as an email
gateway. *You manage:* templates, event processing, and more of the
tooling. *Pricing:* per message (plus data and add-ons), the lowest per
message at scale. On AWS's HIPAA eligible services list.

**Twilio SendGrid.** A long-established email API plus Marketing
Campaigns, SMTP relay, Inbound Parse, a Signed Event Webhook, and
subusers for separating traffic. *Pricing:* monthly plans by volume,
with a free trial rather than a permanent free plan.

**Postmark.** Transactional-first, with separate message streams (and
infrastructure) for transactional and broadcast mail, fast delivery,
detailed logs, inbound processing on Pro plans and above, and a free
Developer plan of 100 emails a month. *Weakness:* not built for large
marketing campaigns.

**Mailgun (Sinch).** A developer email API with SMTP, Routes for inbound
mail, signed webhooks, validation tools, and US and EU regions. A free
plan allows 100 emails a day; dedicated IPs come with higher tiers.

**Resend.** A newer developer-focused API with SDKs, React Email
templates, idempotency keys, inbound receiving on all plans, and
marketing broadcasts priced by contacts. The free plan sends 3,000
emails a month (100 a day) from up to three domains.

**Brevo (formerly Sendinblue).** A marketing platform (campaigns,
automation, SMS, WhatsApp, CRM) that also sends transactional email via
SMTP relay and API. The free plan sends up to 300 emails a day.

**Mailchimp Transactional (formerly Mandrill).** Transactional email for
teams already on Mailchimp: an add-on to Standard and Premium plans,
sold in blocks of 25,000 emails, with 500 free test emails.

**Azure Communication Services Email.** Azure's email service with
Azure-managed and custom domains, SDKs, and SMTP. **Retiring:** supported
until 30 September 2028; do not start new work on it.

**Cloudflare Email Service.** Email Routing (inbound, forwarding or
processing in Workers) and Email Sending (beta) through a Workers
binding, REST API, or SMTP. On the Workers Free plan, sending is limited
to verified destination addresses; any recipient needs Workers Paid.

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| Amazon SES | AWS email service | Templates, events, tooling | Quotas raised on request | Per message | AWS Free Tier only | Lowest unit cost, AWS integration, inbound | More to build; sandbox at start | Medium (events, IAM) |
| SendGrid | Email API + marketing | Templates, webhooks | Plan tiers | Monthly by volume | Trial only | Mature, marketing included | Shared pools vary; support tiers | Medium |
| Postmark | Transactional-first API | Templates, webhooks | Plan tiers | Monthly by volume | 100 a month | Speed, logs, streams | Not for big campaigns | Low |
| Mailgun | Developer email API | Routes, webhooks | Plan tiers | Monthly by volume | 100 a day | Inbound routes, EU region | Feature split across plans | Low |
| Resend | Modern developer API | Templates, webhooks | Plan tiers | Monthly by volume; marketing by contacts | 3,000 a month | DX, idempotency, inbound | Younger | Low |
| Brevo | Marketing suite + transactional | Campaigns, lists | Plan tiers | Monthly by emails or contacts | 300 a day | Marketers and developers in one tool | Less developer-centric | Medium |
| Mailchimp Transactional | Add-on to Mailchimp | Templates, webhooks | Blocks | Blocks of 25,000 on a paid plan | No | One vendor with Mailchimp marketing | Needs a paid Mailchimp plan | Medium |
| ACS Email | Azure email service | Domains, SDK | Quotas | Per message | No | Azure-native | Retiring in 2028 | High |
| Cloudflare Email Service | Workers-native email | Workers code | Automatic | Workers plans | Verified recipients only | Inbound and outbound with Workers | Sending in beta | Medium |

Cheaper to more expensive per message at volume, roughly:

```text
Amazon SES < Mailgun, SendGrid, Resend (higher tiers) < Postmark < Mailchimp Transactional
Free to start: Resend, Brevo, Mailgun, Postmark (small free plans); SendGrid trial
Dedicated IPs add a monthly charge everywhere and need steady volume
```

## When to use and when not to use

Use a sending service for all application email; send from a background
job; separate transactional and marketing mail by subdomain and stream.
Do not send product email through a staff mailbox (Google Workspace or
Microsoft 365 user accounts have per-user sending limits and are not
built for application traffic), and do not start new projects on a
retiring service.

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | Resend free plan | Postmark Developer or Mailgun free | Quick start, good DX, enough free volume for testing |
| Early startup | Postmark for transactional | Resend | Deliverability and logs for password resets matter more than unit price |
| Steady high volume | Amazon SES | Mailgun or SendGrid higher tiers | Lowest cost per message; build event processing once |
| Spiky volume (digests, launches) | SES or Postmark with a rate-limited worker | Mailgun | Queues absorb spikes; providers handle per-domain throttling |
| Global audience, EU data | Mailgun EU region, or SES in an EU Region | Postmark | Data residency and nearby processing |
| Compliance-heavy | Amazon SES (HIPAA eligible under AWS's BAA) | A provider whose contract covers your regime | Keep sensitive data out of email bodies anyway: send a link |
| Marketing plus transactional | Brevo, or SendGrid with Marketing Campaigns | Mailchimp with Transactional | One vendor, separate streams and subdomains |
| Team with no ops people | Postmark or Resend | SendGrid | Little to build; clear dashboards and support |

![Diagram: a decision tree. On AWS with large volume and someone to run it: Amazon SES, lowest cost per message but more tooling to build. Otherwise, if password resets and receipts come first and deliverability matters more than price: Postmark, runner-up Resend. Otherwise, if a marketing team also sends campaigns: Brevo, SendGrid, or Mailchimp with Transactional, keeping marketing on its own subdomain and stream. Otherwise, if heavy inbound routing or an EU data region is needed: Mailgun. The default is Resend to start and SES as volume grows. A red note says Azure Communication Services Email is retiring on 30 September 2028 and is not for new work.](email-provider-decision.svg)

## Practical examples

### Sending through an HTTP API with retries and an idempotency key

```js
// src/email/send-api.mjs: send one transactional email through an HTTP API (Resend), safely retried
const API_URL = process.env.EMAIL_API_URL ?? "https://api.resend.com/emails";
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

export async function sendEmail({ to, subject, html, text, idempotencyKey, tags = [] }, attempts = 4) {
  for (let attempt = 1; ; attempt++) {
    const res = await fetch(API_URL, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.RESEND_API_KEY}`,
        "Content-Type": "application/json",
        // Same key on every retry: the provider sends at most one email per key (kept 24 hours)
        "Idempotency-Key": idempotencyKey,
      },
      body: JSON.stringify({
        from: "TaskFlow <notifications@mail.example.com>",
        to: [to],
        reply_to: "support@example.com",
        subject,
        html,
        text,
        tags, // e.g. [{ name: "category", value: "password_reset" }], returned in webhook events
      }),
      signal: AbortSignal.timeout(10_000),
    });

    if (res.ok) return (await res.json()).id; // store it to match delivery and bounce events

    const retryable = res.status === 429 || res.status >= 500;
    if (!retryable || attempt >= attempts) {
      throw new Error(`email API ${res.status}: ${await res.text()}`);
    }
    const retryAfter = Number(res.headers.get("retry-after")) * 1000;
    await sleep(retryAfter || 2 ** attempt * 250 + Math.random() * 250); // honour Retry-After, else backoff + jitter
  }
}
```

```js
// src/jobs/send-password-reset.mjs: the worker side; the request handler only wrote the job
import { sendEmail } from "../email/send-api.mjs";
import { isSuppressed, recordSent } from "../email/store.mjs";

export async function sendPasswordResetJob({ userId, email, tokenId, resetUrl }) {
  if (await isSuppressed(email, "security")) return; // hard-bounced or complained before
  const id = await sendEmail({
    to: email,
    subject: "Reset your TaskFlow password",
    text: `Reset your password: ${resetUrl}\nThe link expires in 30 minutes.`,
    html: `<p><a href="${resetUrl}">Reset your password</a>. The link expires in 30 minutes.</p>`,
    idempotencyKey: `pwreset:${userId}:${tokenId}`, // one logical email, however often the job retries
    tags: [{ name: "category", value: "password_reset" }],
  });
  await recordSent({ userId, kind: "password_reset", providerMessageId: id });
}
```

The send function was tested against a local server that answered `429`,
then `503`, then success: it made three requests with the same
idempotency key and returned the message ID. The job's suppression check
and the key make worker retries safe.

### The same email over SMTP with Nodemailer

```bash
# .env: SMTP relay settings from the provider's dashboard (placeholders)
SMTP_HOST=smtp.mail-provider.example.net
SMTP_PORT=587
SMTP_USER=<smtp-username-or-apikey>
SMTP_PASS=<smtp-password>
```

```js
// src/email/send-smtp.mjs: the same email over SMTP with Nodemailer (works with any provider's SMTP relay)
import nodemailer from "nodemailer";

export const transport = nodemailer.createTransport({
  host: process.env.SMTP_HOST,             // e.g. the provider's relay hostname
  port: Number(process.env.SMTP_PORT ?? 587),
  secure: false,                           // port 587: start in plain text, then STARTTLS
  requireTLS: true,                        // refuse to send credentials without STARTTLS
  auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS },
  pool: true,                              // reuse connections instead of one per message
  maxConnections: 3,
  maxMessages: 100,
});

export async function sendPasswordReset(to, resetUrl) {
  const info = await transport.sendMail({
    from: '"TaskFlow" <notifications@mail.example.com>',
    replyTo: "support@example.com",
    to,
    subject: "Reset your TaskFlow password",
    text: `Reset your password: ${resetUrl}\nThe link expires in 30 minutes.`,
    html: `<p><a href="${resetUrl}">Reset your password</a>. The link expires in 30 minutes.</p>`,
  });
  return info.messageId; // the Message-ID header; providers usually add their own ID too
}
```

- `secure: false` with `requireTLS: true` is the right pair for port 587:
  the session upgrades with STARTTLS and Nodemailer refuses to continue
  without it. Use `secure: true` only for port 465.
- Call `await transport.verify()` at startup to fail fast on wrong
  credentials or a blocked port.
- Tested with Nodemailer 10 against a local SMTP server that required
  STARTTLS and authentication.

### Receiving provider events safely (Mailgun)

```js
// src/routes/mailgun-events.mjs: verify Mailgun event webhooks, then suppress bounced and complaining addresses
import crypto from "node:crypto";
import express from "express";

export function mailgunEvents({ signingKey, suppress, seenTokens = new Map() }) {
  const router = express.Router();

  function verified({ timestamp, token, signature } = {}) {
    if (!timestamp || typeof token !== "string" || typeof signature !== "string") return false;
    const now = Date.now();
    if (Math.abs(now / 1000 - Number(timestamp)) > 15 * 60) return false; // stale or far-future
    for (const [t, seenAt] of seenTokens) {                                 // forget tokens older than the window
      if (now - seenAt <= 15 * 60 * 1000) break;
      seenTokens.delete(t);
    }
    if (seenTokens.has(token)) return false;                                // replayed request
    const expected = Buffer.from(crypto.createHmac("sha256", signingKey).update(`${timestamp}${token}`).digest("hex"));
    const received = Buffer.from(signature);
    // Compare byte lengths first: timingSafeEqual throws on buffers of different lengths
    const ok = received.length === expected.length && crypto.timingSafeEqual(expected, received);
    if (ok) seenTokens.set(token, now); // use Redis with a TTL when there is more than one instance
    return ok;
  }

  router.post("/webhooks/mailgun", express.json({ limit: "1mb" }), async (req, res) => {
    if (!verified(req.body?.signature)) return res.status(401).end();

    const event = req.body["event-data"] ?? {};
    const permanentFailure = event.event === "failed" && event.severity === "permanent";
    if (permanentFailure || event.event === "complained") {
      await suppress(event.recipient, event.event === "complained" ? "complaint" : "hard-bounce");
    }
    res.status(200).end(); // answer quickly; retries come when the response is not 2xx
  });
  return router;
}
```

```js
// src/app.mjs (excerpt): mount the webhook with the signing key from the environment
import express from "express";
import { mailgunEvents } from "./routes/mailgun-events.mjs";
import { suppress } from "./email/store.mjs";

const app = express();
app.use(mailgunEvents({ signingKey: process.env.MAILGUN_WEBHOOK_SIGNING_KEY, suppress }));
```

- The signature is the hex HMAC-SHA256 of `timestamp + token` with the
  webhook signing key (not the API key), compared in constant time.
- The handler was tested with valid, forged, replayed, stale, and
  malformed requests (a non-string or multi-byte signature): only valid
  ones were accepted, hard bounces and complaints were suppressed, and
  temporary failures were not.
- Other providers differ only in the check: SendGrid's ECDSA header,
  SNS message signatures for SES.

## Best practices

- Send from a background worker through an outbox; never call the
  provider inside the user's request.
- Give every logical email an idempotency key and store the provider's
  message ID.
- Retry `429`, `5xx`, and SMTP `4xx` with backoff and `Retry-After`; never
  retry permanent failures.
- Own the suppression list per address and category; feed it from
  verified webhooks.
- Separate transactional and marketing mail by subdomain, stream, and if
  needed provider.
- Use a dedicated inbound subdomain with signed reply addresses.
- Keep the provider behind one module; SMTP keeps a fallback provider one
  configuration change away.
- Never put secrets or sensitive personal data in email bodies; send a
  link to the app instead.

## In production

- **Users receive the same email twice.**
  *Detect:* two provider message IDs for one job. *Cause:* a worker
  retried after a timeout although the first request succeeded. *Fix:*
  idempotency keys, and record the send before acknowledging the job.
- **Password resets stop for everyone during a provider incident.**
  *Detect:* errors in the sign-in flow, not just in the worker. *Cause:*
  the request handler calls the provider synchronously. *Fix:* outbox
  and worker; optionally a second provider behind the same function.
- **The provider suspends the account.**
  *Detect:* `403` or account-paused errors; a warning email from the
  provider. *Cause:* bounce or complaint rates over its thresholds, often
  from importing an old list or ignoring bounce events. *Fix:* process
  events, suppress, clean the list, and talk to the provider's
  compliance team.
- **Bulk sends fail with 429 errors.**
  *Detect:* rate-limit errors during digests. *Cause:* unbounded
  concurrency in the worker. *Fix:* a concurrency limit matched to the
  provider's documented rate, with backoff.
- **Webhook events are missing or duplicated.**
  *Detect:* delivered counts disagree with sends. *Cause:* the endpoint
  returned errors or timed out, so the provider retried or gave up.
  *Fix:* answer `2xx` immediately, process asynchronously, and make the
  handler idempotent.
- **A self-hosted mail server's mail goes straight to spam.**
  *Detect:* headers show the IP listed on blocklists or failing reverse
  DNS. *Cause:* a cloud IP with no reputation. *Fix:* relay through a
  provider on port 587.

## Important terminology

- **ESP / email API:** A service that sends email on your behalf.
- **Transactional and marketing email:** Mail triggered by one user's
  action, and campaigns sent to lists.
- **Message stream / IP pool:** A separation of traffic types inside a
  provider, with its own reputation.
- **Suppression list:** Addresses that must not be emailed again (per
  category).
- **Hard bounce, soft bounce, complaint:** Permanent failure, temporary
  failure, and a spam report.
- **Event webhook:** The provider's HTTPS callback with delivery events.
- **Idempotency key:** A client-chosen key that makes a retried request
  safe.
- **Inbound parse / routes:** Provider features that turn received email
  into HTTP requests.
- **Smarthost:** A relay that forwards outgoing mail to a provider.

## Common mistakes and misconceptions

- Treating "accepted" as "delivered".
- Sending from the request handler with no queue.
- Ignoring bounce and complaint webhooks until the account is paused.
- Leaving webhook endpoints unauthenticated.
- Sending newsletters through the transactional stream.
- Running a mail server on a cloud VM to save money.
- Using a staff mailbox's SMTP credentials for application mail.
- Choosing a service that is closed to new work, such as ACS Email.

## Revision questions

1. What does a sending service do that an SMTP library on your server
   does not?
2. When would you choose SMTP over an HTTP API, and what do you give up?
3. A worker times out after sending a password reset and retries. How do
   you guarantee one email, with and without provider idempotency keys?
4. A digest goes to 60,000 users and the provider allows 10 requests per
   second. With one request per message and a concurrency limit that
   keeps exactly 10 requests per second, how long does the batch take?
   (6,000 seconds, 100 minutes; batch endpoints or a higher plan shorten
   it.)
5. Which events must change your suppression list, and which must not?
6. How do you verify a Mailgun webhook, and how do you stop replays?
7. Why use `reply.example.com` for inbound mail instead of `example.com`?
8. Give three reasons self-hosting outbound mail on a cloud VM fails.

## Further learning

- [Amazon SES Developer Guide](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html)
- [Postmark: Message streams](https://postmarkapp.com/message-streams)
- [Mailgun: Securing webhooks](https://documentation.mailgun.com/docs/mailgun/user-manual/webhooks/securing-webhooks)
- [Twilio SendGrid: Event Webhook security features](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/getting-started-event-webhook-security-features)
- [Resend API reference: Send email](https://resend.com/docs/api-reference/emails/send-email)
- [Nodemailer documentation](https://nodemailer.com/)
- Next: [interview questions and answers](interview-questions-and-answers.md). Back to the [domains and DNS configuration overview](../domains-and-dns-configuration.md).
