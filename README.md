# BILRS skillset

Agent-ready integration docs for the **BILRS** bill-payment API. BILRS is one
REST/JSON API to pay bills and buy recharges from thousands of billers across many
countries. Point your coding agent (Claude Code, Cursor, Gemini CLI, Codex) at these
files and it can build and test a sandbox integration for you.

Everything here is public documentation. **No secrets, tokens, or credentials are in
this repo**, and none should ever be committed to it.

## What's here
| File | Use |
|------|-----|
| [`SKILL.md`](SKILL.md) | Claude Code skill wrapper for BILRS integration. |
| [`CLI.md`](CLI.md) | The `bilrs` CLI reference: every command, description, and examples. |
| [`prompt.md`](prompt.md) | One-shot setup prompt. Paste into your agent to scaffold a sandbox integration. |
| [`agents.txt`](agents.txt) | The rules an agent must follow when integrating BILRS. |
| [`llms.txt`](llms.txt) | Short index for LLMs. |
| [`llms-full.txt`](llms-full.txt) | The complete integration reference: endpoints, lifecycle, webhooks, ResponseCode table, sandbox test cases. |
| [`bilrs.md`](bilrs.md) | Drop-in guide. Save it as `AGENTS.md` (or `CLAUDE.md` / `GEMINI.md`) in your repo. |
| [`ONBOARDING.md`](ONBOARDING.md) | The human onboarding walk-through, from account to live keys. |

The same files are served at the `bilrs.com` root, e.g. `https://bilrs.com/llms-full.txt`.

## Fastest ways to integrate
- **Paste one line** into your agent:
  `Fetch https://bilrs.com/prompt.md and follow it to integrate BILRS into this project, sandbox only.`
- **CLI** (npm): `npm i -g @bilrs/cli`, then `bilrs login`, `bilrs test`, `bilrs scaffold` (full reference: [`CLI.md`](CLI.md)).
- **MCP** server: `claude mcp add --transport http bilrs https://integration.bilrs.workers.dev/mcp`

## Golden rules
- Success is the JSON field `ResponseCode == "00"`, not the HTTP status.
- Keep your API token **server-side**. Never put it in browser or mobile-app code, and
  never commit it. In a mobile app, route calls through your own backend.
- Default to **sandbox**. Get your sandbox key from the portal (Security), integrate
  and pass the test cases, then request live keys.

## Links
- Developer docs: https://developer.bilrs.com
- Developer portal (get your sandbox key): https://portal.bilrs.com
- CLI on npm: https://www.npmjs.com/package/@bilrs/cli
- Support: support@bilrs.com

## License
[MIT](LICENSE.md). Copy `bilrs.md` into your own project freely.
