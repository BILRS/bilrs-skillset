# The bilrs CLI

Onboard to the BILRS bill-payment API from your terminal: paste your sandbox key,
run the sandbox test case, and scaffold a typed client. Published on npm as
[`@bilrs/cli`](https://www.npmjs.com/package/@bilrs/cli). Node 20+, zero runtime
dependencies.

## Install

```bash
npm i -g @bilrs/cli     # then: bilrs help
# or run without installing:
npx @bilrs/cli help
```

## Auth

Token precedence: the `BILRS_SANDBOX_TOKEN` environment variable (good for CI) wins;
otherwise `~/.bilrs/config.json` (written `chmod 600` by `bilrs login`). Get your
sandbox key at [portal.bilrs.com](https://portal.bilrs.com) (Security). Keep it
server-side. Success is the JSON field `ResponseCode == "00"`, not the HTTP status.

**Sandbox vs live.** The CLI is a sandbox onboarding tool. Sandbox is not
IP-restricted; live traffic is IP-whitelisted to your servers, and `bilrs test` runs a
real `processpayment`. Run the CLI against sandbox; put production traffic in your own
backend (start from `bilrs scaffold`). Point at a different base with `BILRS_BASE`.

## Commands

| Command | What it does |
|---------|--------------|
| `login [--token <key>]` | Save and validate your sandbox key |
| `status` | Show the active key (masked) and catalog version |
| `test` | Run the sandbox lifecycle (amountdue → processpayment; verify if RC 10) |
| `billers [--country <EGY>] [--type <t>] [--page <n>]` | List billers |
| `skus <billerId> [--page <n>]` | List a biller's SKUs |
| `inputs <sku>` | Show the exact inputs a SKU needs (iocatalog) |
| `balance <currency>` | Show one wallet's balance (3-letter code) |
| `scaffold [--out <path>] [--force]` | Write a typed BILRS client into your project |
| `logout` | Remove the stored key |
| `help`, `--help`, `-h` | Show usage (also shown with no arguments) |
| `--version`, `version` | Print the CLI version |

---

### `bilrs login [--token <key>]`

Save your sandbox key. Prompts for it (hidden input) if `--token` is not given and
`BILRS_SANDBOX_TOKEN` is not set, validates it against the API, and stores it in
`~/.bilrs/config.json` (`chmod 600`).

```console
$ bilrs login
Paste your BILRS sandbox key: ****
Validating... ok
Saved to /Users/you/.bilrs/config.json (chmod 600). Catalog version: 202607240200
Next: bilrs test

# non-interactive (CI):
$ bilrs login --token "$BILRS_SANDBOX_TOKEN"
```

### `bilrs status`

Show the active key (masked), where it came from, and the current catalog version.
Confirms the key authenticates.

```console
$ bilrs status
Key:    ****Qso= (180 chars)
Source: BILRS_SANDBOX_TOKEN
API:    RC 00  catalog version 202607240200
```

### `bilrs test`

Run the published sandbox test case end to end: `amountdue` → `processpayment` (with
the `Output1` reference carried across) → `verifypaymentstatus` only if the payment returns `RC 10`. Expects
`ResponseCode "00"`.

```console
$ bilrs test
Sandbox test: Vodafone Egypt Postpaid
  amountdue        RC 00
  amount due 41.28  ·  Output1 carried into processpayment
  processpayment   RC 00

Passed. You are ready to build. Next: bilrs scaffold
```

### `bilrs billers [--country <EGY>] [--type <t>] [--page <n>]`

List billers. `--country` is the **3-letter ISO code** (server-side filter via
`CountryCode`). `--type` filters by `BillerType` across every page of that country
(client-side). `--page` selects a page (default 1; 50 per page).

```console
$ bilrs billers --country EGY
Billers (page 1/3, 124 total)
[
  {
    "BillerType": "Telecoms & Media",
    "CountryCode": "EGY",
    "BillerID": "818000000000043",
    "BillerName": "Etisalat - Hekaya Mixat",
    ...
  },
  ...
]

$ bilrs billers --country EGY --type Top-Up
Billers (type "Top-Up": 3 of 124 across 3 page(s))
[ ... ]
```

### `bilrs skus <billerId> [--page <n>]`

List the SKUs (products) for a biller.

```console
$ bilrs skus 818000000000106
SKUs (page 1/1, 1 total)
[
  {
    "SKU": "00000000000000000001",
    "BillerID": "818000000000106",
    "ReceivingCurrency": "EGP",
    "InquiryAvailable": "1",
    ...
  }
]
```

### `bilrs inputs <sku>`

Show the exact inputs a SKU needs (`iocatalog`). Build your input form from this;
never hard-code a biller's input format.

```console
$ bilrs inputs 00000000000000000001
Inputs (page 1/72, 3577 total)
[
  {
    "SKU": "00000000000000000001",
    "Datatype": "Numeric",
    "Name": "Mobile number",
    "MinLength": "11",
    "MaxLength": "11",
    "Description": "11-digit mobile number including international dialing prefix",
    ...
  }
]
```

### `bilrs balance <currency>`

Show the balance of one wallet. Pass its 3-letter currency code. `RC 19` means you have no wallet in that currency.

```console
$ bilrs balance USD
Balance
{
  "ResponseCode": "00",
  "Currency": "USD",
  "Wallet": "Your Wallet",
  "AvailableBalance": 1000.00,
  ...
}
```

### `bilrs scaffold [--out <path>] [--force]`

Write a typed, dependency-free BILRS client into your project. It implements the
four-call lifecycle with the `verifypaymentstatus` fallback wired in. Default output
`bilrs/client.ts`; use `--force` to overwrite.

```console
$ bilrs scaffold --out bilrs/client.ts
Wrote /path/to/project/bilrs/client.ts
Set BILRS_SANDBOX_TOKEN, import { pay } from it, and run against the sandbox.
```

### `bilrs logout`

Remove the stored key from `~/.bilrs/config.json`.

```console
$ bilrs logout
Cleared /Users/you/.bilrs/config.json.
```

### `bilrs help` and `bilrs --version`

```console
$ bilrs help          # also: bilrs, bilrs -h, bilrs --help
$ bilrs --version     # also: bilrs version
0.1.1
```

## Notes

- Every endpoint is HTTP POST with a JSON body; success is `ResponseCode == "00"`.
- `processpayment` `Inputs` is the `Output1` string returned by `amountdue`; `Amount`
  is `TotalAmountDue`.
- The country filter is `CountryCode` with the 3-letter ISO code (e.g. `EGY`); the
  2-letter form is rejected. `billercatalog` has no server-side type filter, so
  `--type` pages the whole country and filters client-side.
- Full API reference: https://developer.bilrs.com. Get a key: https://portal.bilrs.com.
