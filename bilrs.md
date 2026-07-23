# Integrating BILRS (agent guide)

Drop this file into your repository so your coding agent (Claude Code, Gemini CLI,
Codex, Cursor) has the rules in context. See "How to install" at the bottom.

BILRS is one REST/JSON API that pays bills and buys recharges from thousands of
billers across many countries. Full reference: https://bilrs.com/llms-full.txt

## Rules the agent must follow
- Default to SANDBOX. Do not call processpayment on live without explicit human
  confirmation.
- Keep the BILRS token server-side. Read it from BILRS_SANDBOX_TOKEN. Never put it in
  frontend or mobile code, and never commit it.
- Every endpoint is HTTP POST with a JSON body. Success is `ResponseCode == "00"`,
  not the HTTP status (HTTP is almost always 200).
- Pagination (Page, PageSize) goes in the body. Default 50, max 1000, loop over
  TotalPages.

## The four-call payment lifecycle
1. billercatalog -> skucatalog -> iocatalog. iocatalog gives the exact Inputs a SKU
   needs. Do not hard-code a biller's input format.
2. amountdue: inquire the bill. Send a unique EntityTransactionID (UUID).
3. processpayment: pay with the reference returned by amountdue and a fresh
   EntityTransactionID. Send Amount.
4. verifypaymentstatus: MANDATORY on timeout (over 60s), ResponseCode "10", or lost
   connectivity. Never mark a payment failed without verifying.

## Identifiers
- You generate EntityTransactionID. Store it with the TransactionID that BILRS returns.

## Catalogs
- Cache Biller, SKU, IO catalogs. Check CatalogVersion daily (echo or billercatalog);
  refresh only when it changes.

## Webhooks
- Verify HMAC-SHA256 over `${X-Bilrs-Timestamp}.${rawBody}`, hex, constant-time compare
  against X-Bilrs-Signature. Reject if the timestamp is older than 5 minutes.

## Mobile (Flutter, React Native)
- The app never holds a BILRS token. app -> your backend (BFF) -> BILRS. The backend
  holds the token, calls BILRS, and verifies webhooks. Push status via FCM / APNs.

## Endpoints (all POST, JSON body)
- /v2.1/billercatalog, /v2.1/skucatalog, /v2.1/iocatalog, /v2.1/countrycatalog
- /v2/amountdue, /v2/processpayment, /v2/verifypaymentstatus, /v2/balance
- /v2/dailyfxrate, /v2/mobilecarrierlookup, /v2/echo, /v2/ping
- Base URL: https://api.bilrs.com  ·  Auth: `Authorization: Bearer <token>`

## Minimal example (server-side)
    // POST any endpoint; check ResponseCode, not HTTP status
    const res  = await fetch("https://api.bilrs.com/v2/amountdue", {
      method: "POST",
      headers: { Authorization: `Bearer ${process.env.BILRS_SANDBOX_TOKEN}`,
                 "Content-Type": "application/json" },
      body: JSON.stringify({
        BillerID, SKU, Inputs, EntityTransactionID: crypto.randomUUID(),
      }),
    });
    const data = await res.json();
    if (data.ResponseCode !== "00") { /* handle per the code table in llms-full.txt */ }

## Sandbox test cases (return ResponseCode "00")
SKU is `00000000000000000001` for all. Send EntityCustomerID + a unique EntityTransactionID.
| Biller | BillerID | Inputs (account) | AmountDue |
|--------|----------|------------------|-----------|
| Vodafone Egypt Postpaid | 818000000000106 | 201003649211 | 41.28 |
| Orange Egypt Postpaid | 818000000000107 | 201274749126 | 128.98 |
| Etisalat Egypt Postpaid | 818000000000108 | 201110047240 | 551.70 |

`processpayment` Inputs = the `Output1` string returned by `amountdue`. Full set at
https://developer.bilrs.com/testcases

## Faster path: the bilrs CLI or the MCP
The bilrs CLI (npm `@bilrs/cli`) onboards from the terminal:
```
npm i -g @bilrs/cli          # or: npx @bilrs/cli <command>
bilrs login                  # paste your sandbox key (stored locally, chmod 600)
bilrs test                   # runs the sandbox lifecycle, expects ResponseCode "00"
bilrs scaffold               # writes a typed four-call client into your project
```
Or connect the hosted MCP and let your agent drive the tools:
```
claude mcp add --transport http bilrs https://integration.bilrs.workers.dev/mcp
```
Paste your sandbox key from https://portal.bilrs.com when prompted.

## When unsure
- Read https://bilrs.com/llms-full.txt and iocatalog for exact fields.
- Ask support@bilrs.com. Do not guess biller-specific formats.

--------------------------------------------------------------------------------
## How to install (per agent)
Save this file so your agent reads it automatically:
- Universal: rename it to `AGENTS.md` at your repo root. Codex, Gemini CLI, Cursor and
  Claude Code all read `AGENTS.md`.
- Claude Code: it also reads `CLAUDE.md`. Either use AGENTS.md, or add this line to
  CLAUDE.md:  `@bilrs.md`
- Gemini CLI: reads `GEMINI.md` too. You can rename this to `GEMINI.md` or keep
  AGENTS.md.
Then tell your agent: "Integrate BILRS in sandbox following bilrs guidance."
Agents with web access can also just fetch https://bilrs.com/llms-full.txt.
