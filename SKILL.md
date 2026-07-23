---
name: bilrs-integration
description: "Integrate the BILRS bill-payment API (pay bills, buy recharges from thousands of billers worldwide). Use when a project needs BILRS payments, covering the four-call lifecycle, bearer auth, webhooks, and sandbox test cases. Sandbox-only unless the user explicitly confirms live."
license: MIT
---

# Integrate BILRS

BILRS is one REST/JSON API to pay bills and buy recharges from thousands of billers
across many countries. Use this skill to add a BILRS integration to the current
project, in sandbox by default.

## Do this
1. Read the full reference first: [`llms-full.txt`](llms-full.txt) (or
   https://bilrs.com/llms-full.txt). Follow the rules in [`agents.txt`](agents.txt).
2. Ask the user for their **sandbox API key** if `BILRS_SANDBOX_TOKEN` is not already
   set. They get it from https://portal.bilrs.com (Security). Never print it, never
   commit it, keep it server-side only.
3. Scaffold a small, typed BILRS client in this project's language that implements the
   four-call lifecycle with the `verifypaymentstatus` fallback wired in.
4. Verify against a sandbox test case, then summarize what you built and how to go live.

For a scripted path you can instead run the CLI: `npx @bilrs/cli login`, `bilrs test`,
`bilrs scaffold`. Or connect the hosted MCP:
`claude mcp add --transport http bilrs https://integration.bilrs.workers.dev/mcp`.

## Rules (follow exactly)
- Every endpoint is HTTP POST with a JSON body. Base URL `https://api.bilrs.com`.
  Auth header `Authorization: Bearer <BILRS_SANDBOX_TOKEN>`.
- Success is the JSON field `ResponseCode == "00"`, NOT the HTTP status (HTTP is
  almost always 200).
- Keep the token server-side. Never place it in browser or mobile-app code; route
  mobile calls through your own backend.
- The four-call lifecycle, every time: catalog (billercatalog -> skucatalog ->
  iocatalog) -> amountdue -> processpayment -> verifypaymentstatus (mandatory on
  timeout over 60s or ResponseCode "10"). `processpayment` Inputs is the `Output1`
  string returned by amountdue; Amount is `TotalAmountDue`. Send a unique
  `EntityTransactionID` and an `EntityCustomerID` on amountdue and processpayment.
- Verify webhooks with HMAC-SHA256 over `${X-Bilrs-Timestamp}.${rawBody}`; reject if
  the timestamp is older than 5 minutes.
- NEVER call `processpayment` against live without explicit human confirmation in the
  same session.

## Sandbox test case (returns ResponseCode "00")
Vodafone Egypt Postpaid: BillerID `818000000000106`, SKU `00000000000000000001`,
Inputs `201003649211`, amount due 41.28. Full set: https://developer.bilrs.com/testcases

When done, tell the user how to run a sandbox payment and how to go live (pass the test
cases, email support@bilrs.com, add server IPs to the whitelist).
