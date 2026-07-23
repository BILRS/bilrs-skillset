# Security policy

## Reporting a vulnerability
If you find a security issue in these docs, in the BILRS API, or in an integration
this skillset would produce, email **support@bilrs.com** with the subject line
**"Security"**. We aim to acknowledge within 3 business days.

Please do **not** open a public GitHub issue for security reports, and do **not**
include any real API tokens, credentials, or customer data in your report. A minimal,
redacted reproduction is enough.

## Scope
This repository contains **documentation and integration guidance only**. It ships no
runtime code, no build steps, and no credentials. Nothing here executes on your machine
beyond what your own agent chooses to run from the instructions.

In scope: incorrect or unsafe guidance in these files (for example, advice that would
leak a token or skip a required verification step). Out of scope: the third-party sites
we link to (npm, Cloudflare, the developer portal), which have their own reporting
channels.

## The BILRS integration security model
Any integration built from this skillset must follow these rules:

- **Tokens stay server-side.** Never place a BILRS token in browser code, a mobile-app
  binary, or a git commit. In a mobile app, route calls through your own backend (BFF);
  the app never holds the token.
- **Sandbox by default.** Do not run `processpayment` against live without explicit
  human confirmation. Sandbox and live tokens are separate.
- **Live traffic is IP-allowlisted** to your servers; manage IPs in the portal
  (Security). TLS 1.2 or higher is required on all endpoints.
- **Verify every webhook**: compute HMAC-SHA256 over `${X-Bilrs-Timestamp}.${rawBody}`,
  compare in constant time against `X-Bilrs-Signature`, and reject deliveries whose
  timestamp is older than 5 minutes (replay guard).
- **Success is `ResponseCode == "00"`**, not the HTTP status. Never record a payment as
  final without a successful `verifypaymentstatus` when a call times out or returns
  ResponseCode "10".
- Rotate your API token periodically (roughly every six months) in the portal.

## No secrets in this repo
These files are published as-is to the public web (the `bilrs.com` root). If you ever
find a credential committed here, treat it as compromised, report it via the address
above, and it will be rotated.
