# pumpfun-trade-skills

Agent skills for the pumpapi at <https://pumpfun.dulyhired.com> — a pump.fun /
PumpSwap trading and market-data API.

Each skill is a self-contained `SKILL.md` with a YAML front matter header and a
`references/` folder for detail. Drop them into whatever directory your agent
loads skills from; nothing here is code, so there is nothing to build.

## Skills

| Skill | Use it for |
|---|---|
| [`pumpfun-trade`](skills/pumpfun-trade/SKILL.md) | checking status and fees, reading balance, simulating, buying and selling |
| [`pumpfun-market-data`](skills/pumpfun-market-data/SKILL.md) | live new-token, migration and trade streams; per-token snapshots; market cap |

## Install

Copy the skill folder into your agent's skills directory:

```bash
git clone https://github.com/pumpfun-drivevalia/pumpfun-trade-skills
cp -r pumpfun-trade-skills/skills/pumpfun-trade   ~/.claude/skills/
cp -r pumpfun-trade-skills/skills/pumpfun-market-data ~/.claude/skills/
```

Or point the agent at the file directly — the front matter carries the trigger
description, the body carries the procedure.

## The safety contract these skills encode

Every skill in this repo follows the same rules, because the API can spend real
money:

- **Dry run first, always.** `POST /api/trade` with `"simulate": true` builds and
  simulates without submitting. A non-null `err` means the trade would fail.
- **No send without explicit, specific approval.** "Set up a bot" is not
  permission to buy a token.
- **`clientOrderId` on every send.** The server deduplicates it for 15 minutes;
  reuse the same id when retrying. A new id can trade twice.
- **Read fees from `/api/status`.** Never hardcode 0.5% and 1%.
- **Never echo credentials.** The API key is trading authority over a funded
  wallet; the private key is withdrawal authority.

`pumpfun-trade/references/safety.md` covers this in detail, including what to do
when a key leaks.

## Three official clients — Python, Node and Rust

All three are supported and kept in lockstep: same commands, same JSON fields,
same error envelope. Use whichever matches the project you are already in — do
not hand-roll HTTP when one of these is available.

| Language | Install | Import | Version |
|---|---|---|---|
| **Python** 3.9+ | `pip install Pumpfun-Trade` | `from pumpfun_trade import Client` | 1.0.1 |
| **Node** 18+ (ESM + CJS + types) | `npm i -g pumpfun-trade` | `import { Client } from "pumpfun-trade"` | 1.0.1 |
| **Rust** 1.70+ | `cargo install pumpfun-trade` | `use pumpfun_trade::Client;` | 1.0.0 |

Side-by-side snippets for each: [`skills/pumpfun-trade/references/clients.md`](skills/pumpfun-trade/references/clients.md).

There is also an MCP server — [`pumpfun-trade-mcp`](https://github.com/pumpfun-drivevalia/pumpfun-trade-mcp) — which exposes the same
operations as MCP tools, with two-layer spend limits: base ceilings that a call may
raise, and absolute ceilings only the operator can set. It is distributed from
GitHub, not from a package registry:

```bash
pip install git+https://github.com/pumpfun-drivevalia/pumpfun-trade-mcp
```

## Common traps

- **`Authorization: Bearer` is not read.** The API wants `x-api-key`.
- **Sells take a percentage string** (`"25%"`), not a token count. `100` means
  100 base units, which is dust.
- **There is no `/api/health`.** Use `/api/status` (needs a key) and
  `/api/version` (keyless).
- **Market cap is price × the token's own supply**, and post-graduation pricing
  adds the pool's virtual quote reserve. Details in
  `pumpfun-market-data/references/streams.md`.

## Links

- API docs: <https://pumpfun.dulyhired.com/docs/start>
- Local (unsigned) signing: <https://pumpfun.dulyhired.com/docs/local>
- Realtime data: <https://pumpfun.dulyhired.com/docs/data>
- Reference bot: <https://github.com/ahsanzahid3/Pump.Fun-Automated-Trading-Bot>

## License

MIT
