# BILRS agent setup prompt

You are setting up a BILRS bill-payment integration in the user's current project.
Do it now, sandbox only. BILRS is one REST/JSON API to pay bills and buy recharges
from thousands of billers across many countries.

## Steps
1. Read the full reference first: https://bilrs.com/llms-full.txt
2. Ask the user for their BILRS **sandbox API key** if `BILRS_SANDBOX_TOKEN` is not
   already set in the environment. They get it from https://portal.bilrs.com (Security).
   Never print it, never commit it, keep it server-side only.
3. Scaffold a small, typed BILRS client in this project's language that implements the
   four-call payment lifecycle, with the verifypaymentstatus fallback wired in.
4. Verify against a sandbox test case, then summarize what you built.

## Rules (follow exactly)
- Every endpoint is HTTP POST with a JSON body. Base URL: https://api.bilrs.com.
  Auth header: `Authorization: Bearer <BILRS_SANDBOX_TOKEN>`.
- Success is the JSON field `ResponseCode == "00"`, NOT the HTTP status (HTTP is
  almost always 200). See the ResponseCode table in llms-full.txt.
- Keep the token server-side. Never place it in browser or mobile-app code. In a
  mobile app, route calls through your own backend.
- The four-call lifecycle, every time:
  1. Catalog: billercatalog -> skucatalog -> iocatalog (iocatalog gives the exact
     Inputs a SKU needs; do not hard-code them).
  2. amountdue: send a unique EntityTransactionID (UUID) and an EntityCustomerID.
  3. processpayment: Inputs is the `Output1` string returned by amountdue; send Amount
     and a fresh EntityTransactionID.
  4. verifypaymentstatus: MANDATORY on timeout (over 60s) or ResponseCode "10".
- Pagination (Page, PageSize) goes in the JSON body; default 50, max 1000, loop over
  TotalPages. Cache catalogs and refresh only when CatalogVersion changes.
- Webhooks: verify HMAC-SHA256 over `${X-Bilrs-Timestamp}.${rawBody}`, reject if the
  timestamp is older than 5 minutes.

## Sandbox test case (returns ResponseCode "00")
- Biller: Vodafone Egypt Postpaid. BillerID `818000000000106`, SKU
  `00000000000000000001`, Inputs `201003649211`, amount due 41.28.
- Run amountdue (with EntityCustomerID + a unique EntityTransactionID), then
  processpayment using the returned `Output1` as Inputs, and confirm ResponseCode "00".
- Full test set: https://developer.bilrs.com/testcases

## Faster options: the bilrs CLI or the hosted MCP
Instead of hand-writing every HTTP call, you can use either tool:
- CLI (npm): `npm i -g @bilrs/cli` (or `npx @bilrs/cli`), then `bilrs login`, `bilrs
  test` (verifies the sandbox lifecycle), and `bilrs scaffold` (writes a typed client).
- MCP: `claude mcp add --transport http bilrs https://integration.bilrs.workers.dev/mcp`,
  then paste the sandbox key when prompted and use the bilrs_* tools.

When done, tell the user how to run a sandbox payment and how to go live
(pass the test cases, email support@bilrs.com, add server IPs to the whitelist).
