# Client onboarding

What a client does to go from zero to a working BILRS integration.

## 1. Get a BILRS account
Contact BILRS (support@bilrs.com) to have a client account created. You will be able
to log in to the developer portal at https://portal.bilrs.com.

## 2. Get your sandbox key
Log in to https://portal.bilrs.com, go to **Security**, and copy your **Sandbox API
key**. This is the token your integration uses for all sandbox calls. (Live keys are
issued later, after you pass the test cases.)

## 3. Integrate, three ways

### Option A, the MCP (fastest, AI-agent driven)
Connect the hosted MCP server to your coding agent and let it build and test the
integration for you:
```
claude mcp add --transport http bilrs https://integration.bilrs.workers.dev/mcp
```
When the agent connects, a page opens asking for your **sandbox key**, paste the key
from step 2. Your agent can now call the BILRS tools (list billers, inquire a bill,
run a sandbox payment) using your own token. The key stays server-side; the agent
never sees it.

Then just tell your agent what you want, e.g. "let a user pay an Egypt Vodafone bill
in sandbox," and it will use the tools and the test cases below.

### Option B, the bilrs CLI (terminal, no agent needed)
Install the CLI and onboard in three commands:
```
npm i -g @bilrs/cli          # or run ad hoc: npx @bilrs/cli <command>
bilrs login                  # paste your sandbox key from step 2 (stored locally, chmod 600)
bilrs test                   # runs the sandbox lifecycle, expects ResponseCode "00"
bilrs scaffold               # writes a typed four-call client into your project
```
More commands: `bilrs billers --country EGY`, `bilrs skus <billerId>`,
`bilrs inputs <sku>`, `bilrs balance <currency>`, `bilrs status`. The key is read from
`BILRS_SANDBOX_TOKEN` or `~/.bilrs/config.json` and stays on your machine.

### Option C, code it directly (any language)
Point your coding agent at the docs and integrate against the REST API:
> Read https://bilrs.com/llms-full.txt and integrate BILRS in sandbox.

Or drop `bilrs.md` into your repo as `AGENTS.md`. Set your sandbox key as
`BILRS_SANDBOX_TOKEN` (server-side only). Base URL: https://api.bilrs.com.

## 4. Test in sandbox
Run the full lifecycle (billercatalog -> amountdue -> processpayment ->
verifypaymentstatus) against a known-good case. See "Sandbox test cases" in
`llms-full.txt`, e.g. Vodafone Egypt Postpaid, BillerID `818000000000106`, SKU
`00000000000000000001`, Inputs `201003649211` (amount due 41.28). The full set is at
https://developer.bilrs.com/testcases

## 5. Go live
Complete the test cases and email them to support@bilrs.com for review. Once approved
you receive a **live key**, and you add your server IPs to the whitelist in the portal
(Security). Live traffic is IP-restricted; sandbox is not.

## Key rules (do not skip)
- Success is `ResponseCode == "00"`, not the HTTP status.
- Keep your key server-side. In a mobile app, route calls through your own backend.
- Always call `verifypaymentstatus` on a timeout or `ResponseCode "10"`.
- Verify webhooks with HMAC-SHA256 and a 5-minute replay window.
