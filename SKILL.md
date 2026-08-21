---
name: google-workspace-mail-domain-health
description: >-
  Diagnose and improve Google Workspace email-domain health, Gmail delivery,
  bounce and spam signals, authentication, and Postmaster Tools data. Use when
  email delivery drops, bounces rise, Gmail messages go to spam, a sending
  domain is being configured, or a user asks about Google sender requirements.
version: 1.0.0
license: MIT
compatibility: Claude Code, Claude Desktop, Claude Cowork, Codex, Hermes, Windsurf, OpenCode
metadata:
  author: Scott Hepburn
  category: email-deliverability
  tags: [google-workspace, gmail, deliverability, postmaster-tools, bounce-rate, spam-rate, SPF, DKIM, DMARC, unsubscribe]
  sources:
    - https://support.google.com/mail/answer/81126
    - https://support.google.com/mail/answer/14229414
    - https://support.google.com/a/answer/9981691
    - https://developers.google.com/gmail/postmaster
    - https://developers.google.com/gmail/postmaster/reference/rest
---

# Google Workspace Mail Domain Health

Use this skill for evidence-based diagnosis and operating guidance for domains
that send mail through Google Workspace or other authorized senders to Gmail.
The goal is not to produce a magical "deliverability score." It is to connect
observable signals to likely causes, protect sender reputation, and avoid
unsafe DNS or sending changes.

## Scope and important distinction

Google's sender requirements and Postmaster Tools data described here concern
mail sent to **personal Gmail accounts** ending in `@gmail.com` or
`@googlemail.com`. They do not directly cover inbound mail to Google Workspace
accounts or intra-domain Workspace mail. A Workspace organization can still
use these practices for outbound mail, but do not claim that Postmaster Tools
represents all Workspace-to-Workspace traffic.

Treat the following as different signals:

- **Delivery rate:** Whether the receiving system accepted the message. A
  delivered message can still land in spam, so delivery is not inbox placement.
- **Bounce rate:** Sender or provider events showing failed delivery. Separate
  permanent failures, temporary failures, policy blocks, and invalid recipients.
- **Spam rate:** Google's Postmaster metric for messages delivered to an
  engaged recipient's inbox and then manually marked as spam. It is not the
  percentage of all sent mail that Gmail automatically classified as spam.
- **Reputation:** Gmail's domain and IP quality signals. Good reputation does
  not guarantee inbox placement, and a low observed spam rate can be misleading
  if Gmail is already routing much of the traffic to spam.
- **Open rate:** Google says it does not track open rates and cannot validate
  third-party open-rate accuracy. Do not use open rate alone to diagnose
  deliverability.

## When to activate

Activate when the user asks to:

- Check email domain health or Gmail deliverability.
- Investigate bounces, blocks, throttling, spam placement, or declining inbox
  performance.
- Configure or audit SPF, DKIM, DMARC, TLS, PTR, or sender alignment.
- Set up, interpret, or automate Gmail Postmaster Tools.
- Understand Google's bulk-sender rules or one-click unsubscribe.
- Create a monitoring checklist, incident runbook, or remediation plan.

Do not silently change DNS, mail routing, Google Admin settings, provider
configuration, unsubscribe behavior, or sending volume. Diagnose first, show
the proposed change, and obtain approval before any side effect.

## Intake: ask only what changes the diagnosis

Collect these facts before drawing conclusions:

1. Sending domain(s), including subdomains and the visible `From:` domain.
2. Sending path: Google Workspace SMTP/Gmail, relay, CRM, ESP, marketing
   platform, or a mixture.
3. Approximate daily volume to personal Gmail, volume by domain, and whether
   the sender is near or above 5,000 Gmail messages in 24 hours.
4. Time window and symptoms: hard bounces, soft bounces, SMTP codes, spam
   placement, throttling, missing mail, or recipient complaints.
5. Whether the domain is verified in Postmaster Tools and which dashboards have
   data.
6. Current SPF, DKIM selector, DMARC record, sending IP/PTR ownership, and
   whether forwarding is involved.
7. Whether traffic is transactional, subscription, marketing, or mixed.

Never ask the user to paste passwords, OAuth client secrets, API tokens, or
private message contents. Ask for redacted SMTP codes, aggregate metrics, or
screenshots with sensitive data removed.

## Baseline sender requirements

For mail sent to personal Gmail:

### All senders

- Authenticate with SPF or DKIM. In practice, configure and monitor both.
- Use valid forward and reverse DNS for sending infrastructure where applicable.
- Transmit using TLS.
- Follow RFC 5322 and use valid, accurate headers, including `Message-ID`.
- Keep user-reported spam rate below 0.3%. Google recommends keeping it below
  0.10% and avoiding 0.30% or higher.
- Do not impersonate Gmail or use misleading display names, headers, or links.

### Senders at about 5,000 or more Gmail messages per 24 hours

- SPF, DKIM, and DMARC are required.
- The `From:` domain must align with either the SPF domain or the DKIM domain
  for direct mail, satisfying DMARC alignment.
- Marketing and subscribed messages must provide RFC 8058 one-click
  unsubscribe, plus a clearly visible body link.
- Honor unsubscribe requests within 48 hours.

A DMARC policy of `p=none` can satisfy Google's minimum bulk-sender policy
requirement, but it is monitoring, not enforcement. Do not recommend
`p=quarantine` or `p=reject` merely because a record is missing. First confirm
all legitimate senders through aggregate reports and alignment evidence.

## Authentication and infrastructure audit

Run or request evidence in this order:

1. **Inventory senders.** List every Google Workspace route, relay, CRM, ESP,
   ticketing system, scanner, application, and forwarding service that sends
   as the domain.
2. **SPF.** Confirm there is one SPF TXT record, every legitimate sender is
   represented, and the record stays within the RFC DNS lookup limit. Do not
   replace or simplify an SPF record without knowing every sender it authorizes.
3. **DKIM.** Confirm Google Workspace or the relevant provider signs mail for
   the actual sending domain, the selector is published, and messages pass.
   Prefer 2048-bit keys when supported.
4. **DMARC.** Check `_dmarc.example.com`, the `From:` alignment, reporting
   address, and policy. Use aggregate reports to find unknown senders and
   forwarding effects.
5. **PTR and forward DNS.** For self-hosted or dedicated SMTP infrastructure,
   confirm the sending IP PTR resolves to a hostname and that hostname resolves
   back to the same IP. The IP operator, not ordinary domain DNS, controls PTR.
6. **TLS.** Confirm the outbound path negotiates TLS. A Google Workspace admin
   may need routing or compliance rules to require secure transport.
7. **Message construction.** Inspect redacted headers for single `From:`,
   `To:`, `Date:`, `Subject:`, valid `Message-ID`, accurate display name, and
   aligned `Return-Path`/DKIM domain.

When possible, validate published records from authoritative DNS and a public
resolver. A local DNS result is not proof that all receivers see the same data.

## Bounce and delivery analysis

Use provider logs or ESP exports with at least: timestamp, recipient domain,
SMTP response code, enhanced status code, sending stream, sending IP, message
category, and retry outcome.

Classify events:

- **Permanent hard bounce, usually 5xx:** invalid recipient, nonexistent
  domain, policy rejection, authentication failure, or block. Suppress invalid
  recipients promptly. Do not repeatedly retry permanent failures.
- **Temporary soft bounce, usually 4xx:** rate limiting, greylisting, mailbox
  full, transient server failure, or temporary policy failure. Apply bounded
  exponential backoff. Repeatedly hammering a 4xx response can turn throttling
  into stronger blocking.
- **Policy or reputation block:** distinguish content, domain reputation, IP
  reputation, blocklist, DMARC, PTR, and rate-limit responses. The SMTP reason
  matters more than a single aggregate percentage.
- **Spam complaint:** not a bounce. Track it separately because complaints can
  damage reputation even when messages were technically accepted.

Calculate at minimum:

- `bounce_rate = all failed deliveries / attempted deliveries`
- `hard_bounce_rate = permanent recipient failures / attempted deliveries`
- `temporary_failure_rate = transient failures / attempted deliveries`
- `block_rate = policy or reputation blocks / attempted deliveries`
- `complaint_rate = recipient spam reports / delivered-to-inbox messages`, when
  the source defines the denominator.

Always state the denominator, time window, provider mix, and whether retries
are counted once or multiple times. Do not compare a vendor's "bounce rate"
with Postmaster's spam rate as if they were the same metric.

Use patterns, not one number:

- A sudden same-day spike across many recipients suggests a DNS, provider,
  authentication, reputation, or rate-limit event.
- A rising hard-bounce rate suggests list decay, bad acquisition, or missing
  validation and should trigger suppression and source review.
- A rising temporary-failure rate suggests throttling or infrastructure stress.
- A low bounce rate with poor inbox placement suggests filtering or reputation,
  not successful delivery in the meaningful business sense.

## Postmaster Tools: setup and interpretation

### Manual setup

1. Sign in to Postmaster Tools with a Google or Google Workspace account.
2. Add the authentication domain, either the DKIM `d=` domain or the SPF
   Return-Path domain. If both are the same, Google can use either or both.
3. Verify ownership using the TXT or CNAME record Google provides.
4. Add subdomains separately when independent subdomain dashboards are needed.
5. Grant dashboard access only to named Google accounts that need it.
6. Allow for delay. Verification is usually quick, but can take about 10
   minutes. Compliance changes can take about 7 days to appear because the
   dashboard uses rolling data. Low-volume days may omit data for privacy.

### Dashboards and what Google collects/displays

Postmaster Tools can expose these sender-side aggregate signals for mail to
personal Gmail accounts:

- **Compliance status:** SPF, DKIM, DMARC policy and alignment, message
  formatting, DNS records, encryption, user-reported spam rate, one-click
  unsubscribe, and honor-unsubscribe status. Some requirements apply only to
  bulk senders.
- **Spam rate:** user reports on messages delivered to engaged inboxes. It can
  understate the problem when Gmail is already sending substantial traffic to
  spam.
- **IP reputation and domain reputation:** quality ratings for sending IPs and
  domains, not a complete explanation of every filtering decision.
- **Authentication:** percentages passing SPF, DKIM, and DMARC.
- **Encryption:** percentage sent over SSL/TLS.
- **Delivery errors:** percentage of authenticated messages rejected or
  temporarily failed, with error categories such as rate limit, suspected
  spam, low reputation, DMARC policy, bad PTR, or public RBL.
- **Feedback Loop:** campaign-level messages recipients marked as spam when
  campaign identifiers are configured.
- **Deliverability analysis:** Google's recommendation or verdict may indicate
  low volume, SMTP errors, noncompliance, high spam rate, or negative/positive
  recipient feedback.

Google limits or withholds data when volume is too low to protect Gmail-user
privacy. Treat an empty chart as insufficient data, not as proof of health.
Google also says it does not track open rates.

### Postmaster Tools API

The REST API provides programmatic access to traffic metrics and compliance
status. The documented service endpoint is:

`https://gmailpostmastertools.googleapis.com`

The API supports domain registration/listing, daily traffic statistics, and
v2 compliance status. The compliance endpoint is:

`GET /v2/domains/{domain}/complianceStatus`

The traffic statistics endpoint is:

`GET /v1/domains/{domain}/trafficStats`

Use Google's client libraries or the official discovery/API documentation.
OAuth scopes differ by operation, including read-only traffic access and
compliance access. Never invent credentials or ask a user to send an OAuth
token in chat. A safe automation design stores tokens in the user's approved
secret store, reads only the required domains/date ranges, and logs aggregate
results without raw message content.

## Remediation playbooks

### If spam rate is high

1. Stop treating the dashboard as a complete spam-placement measurement.
2. Confirm the sender meets SPF, DKIM, DMARC, TLS, formatting, and unsubscribe
   requirements.
3. Segment transactional, subscription, and marketing streams.
4. Remove recipients who did not opt in, suppress hard bounces, and honor
   unsubscribes immediately, no later than 48 hours for bulk subscription or
   marketing traffic.
5. Investigate the Feedback Loop by campaign and message type.
6. Reduce or pause the affected stream if the platform is throttling or
   complaints are rising. Resume gradually at a steady rate after the cause is
   corrected.
7. Recheck trends after several days. Do not promise instant reputation repair.

### If bounce rate is high

1. Preserve redacted SMTP evidence before changing configuration.
2. Separate hard, soft, and policy failures by provider and sending stream.
3. Suppress invalid addresses and stop retrying permanent failures.
4. Back off on temporary failures and stop sending briefly if Google is rate
   limiting, then resume at a slower, steady rate.
5. Audit list acquisition, consent, domain age, recent volume changes, DNS,
   authentication, PTR, and provider reputation.
6. Compare the provider's bounce denominator with Postmaster delivery errors.

### If mail is accepted but lands in spam

Check domain/IP reputation, complaint rate, authentication alignment, content
and link reputation, recipient engagement, stream mixing, and sending volume
spikes. Do not “fix” this by rotating domains, hiding links, misleading display
names, or sending to unconsented recipients. Those actions usually make the
underlying reputation problem worse.

### If setting up a new domain or stream

Authenticate before sending, separate transactional and promotional streams,
use clear From identities, collect confirmed consent, begin with wanted
recipients, increase volume gradually, monitor complaints and temporary
failures, and keep a rollback or pause path. Do not warm up by sending to
purchased or stale lists.

## Decision rules and safety rails

- Never infer inbox placement from delivery rate alone.
- Never infer health from a low Postmaster spam rate when reputation is poor or
  Gmail is auto-routing traffic to spam.
- Never use open rate as Google-verified evidence.
- Never recommend removing an SPF include until the sender inventory proves it
  is unused.
- Never recommend `p=reject` without alignment and DMARC aggregate-report
  evidence.
- Never treat Postmaster Tools data as representative of Workspace intra-domain
  traffic.
- Never expose raw recipient addresses, message bodies, OAuth tokens, or
  private DMARC report payloads in a report unless explicitly authorized and
  necessary.
- When evidence is missing or contradictory, say what cannot be concluded and
  request the smallest next artifact, such as a redacted SMTP response or a
  7-day dashboard export.

## Recommended output format

When diagnosing, return:

1. **Scope and confidence:** domains, Gmail audience, period, data sources, and
   known gaps.
2. **Observed signals:** delivery, bounce, complaint, spam, reputation,
   authentication, encryption, and errors, with denominators.
3. **Likely causes:** ranked, tied to evidence rather than generic advice.
4. **Immediate containment:** pause, backoff, suppression, or routing action.
5. **Remediation:** DNS, provider, list, message, or process changes.
6. **Verification plan:** what to check, when to recheck, and what result would
   confirm recovery.
7. **Sources:** link to the relevant Google documentation and any provider data.

## Sources

- [Gmail Email sender guidelines](https://support.google.com/mail/answer/81126)
- [Gmail Email sender guidelines FAQ](https://support.google.com/mail/answer/14229414)
- [Set up Postmaster Tools](https://support.google.com/a/answer/9981691)
- [Postmaster Tools API overview](https://developers.google.com/gmail/postmaster)
- [Postmaster Tools REST reference](https://developers.google.com/gmail/postmaster/reference/rest)
- [Example community Claude deliverability skill](https://github.com/leadmagic/gtm-skills/blob/main/skills/analytics/deliverability-monitoring/SKILL.md)
- [Example DNS-focused Claude plugin](https://github.com/dnsdoctor/claude-plugin)
- [Example Postmaster Tools MCP server](https://github.com/optipub/gmail-postmaster-tools-mcp)

Third-party examples were consulted for workflow and skill-structure ideas,
not treated as authoritative for Google's requirements. Google documentation
controls when a third-party recommendation conflicts with it.

## Maintenance

Review this skill when Google changes sender requirements, Postmaster Tools
metrics, API versions, or compliance thresholds. Verify current Google URLs and
API schemas before changing operational instructions.

<!-- No secrets, OAuth tokens, or domain-specific credentials belong in this file. -->
