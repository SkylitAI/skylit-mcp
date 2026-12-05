# Skylit MCP

<!-- MCP Registry badge: add after ai.skylit/mcp is published to the official MCP Registry. -->

Skylit is the data intelligence platform for AI trading: options flow,
volatility, dealer positioning and dark pool data for US markets.
The Skylit MCP server gives any MCP client (Claude, ChatGPT, Cursor, VS Code,
Gemini CLI, Codex and others) read-only tools over that data. A separate,
opt-in tool list lets your assistant trade your [Nexus paper accounts](#nexus-paper-trading).

This repository holds setup guides for each client, the Claude Code plugin, a
Gemini CLI extension, an agent skill, and runnable examples. It contains no
server code; the server is hosted by Skylit.

> **Status: beta.** The API and MCP server are open to Skylit members with API
> access. Check yours on the [Developer page](https://app.skylit.ai/developer?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme).

## Quick connect

| | |
| --- | --- |
| **URL** | `https://mcp.skylit.ai/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | Sign in with Skylit (OAuth): add the URL and approve on the Skylit page. Or send `Authorization: Bearer <API key>` with a key from the [Developer page](https://app.skylit.ai/developer?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme). |

Claude Code:

```bash
claude mcp add --transport http skylit https://mcp.skylit.ai/mcp
# then /mcp -> skylit -> Authenticate
```

Cursor, LM Studio, Warp and other clients that use an `mcpServers` JSON file:

```json
{
  "mcpServers": {
    "skylit": {
      "url": "https://mcp.skylit.ai/mcp",
      "headers": { "Authorization": "Bearer YOUR_SKYLIT_API_KEY" }
    }
  }
}
```

Leave out `headers` to sign in with Skylit instead. Field names differ between
clients (`url`, `httpUrl`, `serverUrl`, `servers`), so check your client below.

Then ask: *"What are the key gamma levels and today's flow tone for SPY?"*

## Python

```bash
pip install skylit
```

```python
from skylit import Skylit
Skylit().gex_levels("SPY")   # reads SKYLIT_API_KEY
```

Source and docs: [packages/python](packages/python).

## TypeScript

```bash
npm install @skylitai/sdk
```

```ts
import { Skylit } from "@skylitai/sdk";
await new Skylit().gexLevels("SPY");   // reads SKYLIT_API_KEY
```

Source and docs: [packages/typescript](packages/typescript).

## Staying current

This repo is checked against the live API every 6 hours (`scripts/sync.py`, [sync workflow](.github/workflows/sync.yml)): the tool catalog and REST specs in [reference/](reference/) are refreshed from Skylit's published docs, and any guide, skill, example or SDK that names a tool or endpoint that no longer exists fails the check and opens an issue. The Nexus Trades API spec and its tool definitions are kept by hand; the same check fails when a tool and the spec disagree, or when a production route has no tool.

## Clients

| Client | Sign in with Skylit | API key | Guide |
| --- | :-: | :-: | --- |
| Claude (claude.ai, Desktop, mobile) | Yes | Desktop, via `mcp-remote` | [clients/claude.md](clients/claude.md) |
| Claude Code | Yes | Yes | [clients/claude-code.md](clients/claude-code.md) |
| Cursor | Yes | Yes | [clients/cursor.md](clients/cursor.md) |
| VS Code / GitHub Copilot | Yes | Yes | [clients/vscode.md](clients/vscode.md) |
| Windsurf | Yes | Yes | [clients/windsurf.md](clients/windsurf.md) |
| Cline | Not documented | Yes | [clients/cline.md](clients/cline.md) |
| Zed | Yes | Yes | [clients/zed.md](clients/zed.md) |
| Gemini CLI | Yes | Yes | [clients/gemini-cli.md](clients/gemini-cli.md) |
| Codex CLI | Yes | Yes | [clients/codex-cli.md](clients/codex-cli.md) |
| ChatGPT (developer mode) | Yes | No | [clients/chatgpt.md](clients/chatgpt.md) |
| Goose | Yes | Yes | [clients/goose.md](clients/goose.md) |
| LM Studio | Yes | Yes | [clients/lm-studio.md](clients/lm-studio.md) |
| Raycast | Yes (untested) | Yes (untested) | [clients/raycast.md](clients/raycast.md) |
| Continue | Not documented | Yes | [clients/continue.md](clients/continue.md) |
| Warp | Yes | Yes | [clients/warp.md](clients/warp.md) |
| Perplexity | Yes (unverified) | Yes (unverified) | [clients/perplexity.md](clients/perplexity.md) |
| Any other MCP client, `mcp-remote`, MCP Inspector, raw HTTP | Yes | Yes | [clients/generic.md](clients/generic.md) |

"Sign in with Skylit" and "API key" reflect each client's own documentation as
of 2026-09-30. Guides mark anything we could not confirm.

## Intelligence toolset

One-call answers for agents, each with a short factual `summary`, compact `data` and `meta` (cost, balance, `asOf`, `partial`). They have their own tool list, so an agent loads only these:

```
https://mcp.skylit.ai/mcp?toolset=intelligence
```

| Tool | Answers | Credits |
| --- | --- | --: |
| `explain_levels` | Key dealer-positioning levels for a symbol | 1 |
| `vol_context` | Implied volatility, IV rank, expected moves, scheduled events | 2 |
| `whats_changed` | How the positioning board moved since a given time | 6 |
| `market_brief` | VIX complex, market-wide options flow, SPX and QQQ levels | 5 |
| `flow_context` | Today's options flow read for a ticker | 9 |

Details: [Intelligence tools](https://www.skylit.ai/docs/mcp/intelligence?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme).

## Nexus paper trading

Let your AI assistant or agent trade your Nexus paper accounts: options and
stocks in your paper wallet, futures in your practice account or an evaluation
or funded account. It runs on the Nexus Trades API with the same Skylit key, so
every order gets the same checks, live prices and account rules as one you
place by hand in Nexus. Nothing is ever sent to a broker.

The trading tools have their own list, so an assistant only sees them when you
add this URL:

```
https://mcp.skylit.ai/mcp?toolset=trading
```

| Tool | What it does |
| --- | --- |
| `nexus_capabilities` | What your key can trade right now. Call it first |
| `nexus_wallet` | Your paper wallet's cash and buying power, or your bot's (`agent`) |
| `nexus_trades`, `nexus_trade` | Read your options and stock trades |
| `nexus_open_trade` | Open a paper trade: options, stocks, or futures (market, limit, stop and brackets) |
| `nexus_exit_trade` | Trim or close an options or stock trade |
| `nexus_futures_account`, `nexus_futures_orders` | A futures account and its order history |
| `nexus_futures_close` | Close one futures position or flatten the account |
| `nexus_futures_working_orders`, `nexus_futures_order` | What's resting, or one order |
| `nexus_futures_cancel_order`, `nexus_futures_cancel_orders`, `nexus_futures_modify_order` | Cancel one or all resting orders, or move one's price |
| `nexus_add_to_trade` | Add to an open options or stock trade (coming soon) |
| `nexus_working_orders`, `nexus_order`, `nexus_modify_order`, `nexus_cancel_order`, `nexus_cancel_orders` | Options limits, stock limits and stops, and options stop-losses resting on your wallet (coming soon) |

Add `"account": "agent"` to any order to trade your bot's own practice account,
which never counts anywhere public. Options and stock limits and stops, options
stop-losses on the stock's price, futures stop-limit and size changes, and adds
are coming soon: `nexus_capabilities` lists them once your key has them.

The Trades API's live stream of your own fills, orders and accounts (Server-Sent Events, coming soon) isn't an MCP tool, since MCP calls are request and response: open it from your own bot with the same key, as the Nexus Trades API docs show.

Built so an AI can't fat-finger your account:

- **Test first.** `test: true` checks and prices an order like a real one, then
  keeps it in your test log. It never touches your wallet or account.
  `nexus_open_trade` makes the assistant pick `test` on every call.
- **Safe retries.** Opens, exits and closes need a `clientOrderId`. A retry with
  the same one gets the first order back, never a second fill.
- **Flagged as writes.** Only the read tools are marked read-only, so your
  client asks you before each order.
- **Real orders count.** A real order shows in your trades, stats and ranks like
  any other, and people who copy your trades get it unless the trade is private.

Tool definitions: [reference/nexus-trades-tools.json](reference/nexus-trades-tools.json).
API spec: [reference/openapi/nexus-trades.json](reference/openapi/nexus-trades.json).
The Python and TypeScript SDKs have the same calls (`open_trade` / `openTrade`
and so on).

## Tools

<!-- sync:tools:start -->
103 tools, all read-only. Most wrap one Skylit REST endpoint with the same credit cost; the intelligence tools combine several and are served on their own list (`/mcp?toolset=intelligence`). Full catalog with arguments and prices: [www.skylit.ai/docs/mcp/tools](https://www.skylit.ai/docs/mcp/tools?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme); machine-readable copy: [reference/tools.json](reference/tools.json).

| Group | Tools |
| --- | --- |
| Discovery | `flow_search`, `list_active_underlyings`, `expirations` |
| Scores & trades | `flow_feed`, `trade_score`, `aggregate_score`, `flow_aggregate` |
| Sweeps & momentum | `sweeps`, `flow_momentum`, `flow_baseline` |
| Strike & tide concentration | `flow_strikes`, `flow_tide`, `by_strike` |
| Screeners | `top_underlyings_daily`, `top_underlyings_weekly`, `top_contracts_daily`, `top_contracts_weekly`, `unusual_volume`, `unusual_oi` |
| Bull/bear & pressure ratios | `chain_bull_bear`, `contract_bull_bear`, `chain_ratio`, `contract_ratio` |
| Stats, Vol/OI & moneyness | `underlying_stats`, `underlying_bulk_stats`, `contract_bulk_stats`, `underlying_history`, `contract_history`, `flow_historical_compare`, `contract_stats`, `vol_oi`, `moneyness` |
| Chains, charts & RVOL | `option_chain`, `underlying_chart`, `contract_chart`, `underlying_rvol`, `contract_rvol`, `flux_field` |
| Market-wide & sector | `market_overview`, `market_tide`, `market_breadth`, `sector_flow` |
| Dark pool | `dark_pool_trades`, `dark_pool_top_prints` |
| Heatseeker — gamma/vanna heatmaps | `heat_heatmap`, `heat_levels`, `heat_historical_heatmap`, `heat_stats_daily`, `heat_symbols` |
| Tempest — volatility suite | `tempest_iv`, `tempest_term`, `tempest_cones`, `tempest_sigma`, `tempest_surface`, `tempest_tilt`, `tempest_events`, `tempest_snapshot`, `tempest_market`, `tempest_screener`, `tempest_history`, `tempest_derived`, `tempest_status`, `tempest_symbols` |
| Nexus: your own simulated trading journal | `nexus_journal_stats`, `nexus_journal_growth`, `nexus_journal_breakdown`, `nexus_journal_calendar`, `nexus_journal_daily`, `nexus_journal_behaviour`, `nexus_journal_recap`, `nexus_journal_execution`, `nexus_agent_edge`, `nexus_agent_rank`, `nexus_trades`, `nexus_spreads`, `nexus_spread_history`, `nexus_playbooks`, `nexus_trade_playbook`, `nexus_ports`, `nexus_journal_notes`, `nexus_journal_note`, `nexus_journal_passed`, `nexus_my_rank`, `nexus_my_rank_form`, `nexus_my_rank_chart`, `nexus_my_rank_events`, `nexus_my_agents`, `nexus_futures_trades`, `nexus_futures_stats`, `nexus_futures_behaviour`, `nexus_futures_recap`, `nexus_futures_events`, `nexus_futures_evaluations`, `nexus_futures_trip`, `nexus_trade`, `nexus_futures_account`, `nexus_capabilities` |
| Account | `account_usage` |
| Intelligence tools | `explain_levels`, `vol_context`, `whats_changed`, `market_brief`, `flow_context` |
<!-- sync:tools:end -->

Tempest tools depend on your plan; without access they return `not_entitled`
at no charge. OHLCV price bars (Atlas) are available over REST, not MCP.

## Pricing

- Calls spend API credits: **1 credit = $0.001**. A typical call costs 1 to 5 credits.
- **Failed calls are free**: any `4xx` or `5xx` is refunded.
- **`account_usage` is free** and returns your balance and limits. Each tool
  result's `meta` includes the remaining balance.
- Per-tool costs: [tool catalog](https://www.skylit.ai/docs/mcp/tools?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme).
  Plans and included credits: [www.skylit.ai/pricing](https://www.skylit.ai/pricing?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme).

## REST API

The same data is available over REST with the same key. Each host serves its
OpenAPI spec at `/v1/openapi.json`:

| Host | Data |
| --- | --- |
| `https://api.skylit.ai` | Dealer positioning (Heatseeker), volatility (Tempest), options flow and dark pool (Flowseeker), account |
| `https://flow-api.skylit.ai` | Options flow and dark pool (alias for the Flowseeker paths) |
| `https://atlas-api.skylit.ai` | OHLCV price bars (Atlas) |

See [examples/python/rest-quickstart](examples/python/rest-quickstart) and the
[API reference](https://www.skylit.ai/docs/api-reference/introduction?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme).

## What's in this repo

| Path | Purpose |
| --- | --- |
| [`clients/`](clients) | Setup guide per MCP client |
| [`plugins/claude-code/`](plugins/claude-code) and [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | Claude Code plugin: `/plugin marketplace add SkylitAI/skylit-mcp`, then `/plugin install skylit@skylit` |
| [`gemini-extension.json`](gemini-extension.json) and [`GEMINI.md`](GEMINI.md) | Gemini CLI extension: `gemini extensions install https://github.com/SkylitAI/skylit-mcp` |
| [`skills/skylit/`](skills/skylit/SKILL.md) | Agent skill on using the tools well: `npx skills add SkylitAI/skylit-mcp` |
| [`examples/`](examples) | Research agents: OpenAI Agents SDK, LangChain/LangGraph, Claude Agent SDK, Vercel AI SDK, plain REST |
| [`server.json`](server.json) | Official MCP Registry entry (`ai.skylit/mcp`) |
| [`llms-install.md`](llms-install.md) | Install steps for AI coding agents (Cline) |

The examples are research agents. They read data and never place orders; order
execution is left to your own broker.

## Data and licensing

- **This repository** (code and docs) is MIT licensed. See [LICENSE](LICENSE)
  and [NOTICE](NOTICE). The license does not cover Skylit data.
- **Skylit data** is governed by the [API Terms](https://www.skylit.ai/api-terms?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme).
  Keys are personal. Using data for your own trading, research and education,
  including private agents that act for you, is covered. Commercial use,
  redistribution and republishing bulk data need a written license: contact
  [support@skylit.ai](mailto:support@skylit.ai).
- Skylit data is market information, not investment advice.

## Links

- Docs: [www.skylit.ai/docs](https://www.skylit.ai/docs?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme)
  ([MCP overview](https://www.skylit.ai/docs/mcp/overview?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme),
  [quickstart](https://www.skylit.ai/docs/mcp/quickstart?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme),
  [example prompts](https://www.skylit.ai/docs/mcp/examples?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme))
- Full agent reference (REST, streams, MCP): [www.skylit.ai/docs/skill.md](https://www.skylit.ai/docs/skill.md)
- API keys: [app.skylit.ai/developer](https://app.skylit.ai/developer?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme)
- Support: [support@skylit.ai](mailto:support@skylit.ai)
- Security: [SECURITY.md](SECURITY.md)
- Legal: [Terms](https://www.skylit.ai/terms?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme), [Privacy](https://www.skylit.ai/privacy?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme), [API Terms](https://www.skylit.ai/api-terms?utm_source=github&utm_medium=developer&utm_campaign=api_distribution&utm_content=readme)
