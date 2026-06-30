# Build a crypto-compliance agent in 5 minutes

Give any MCP-capable AI agent the ability to screen wallets, check token safety,
and produce KYT risk verdicts — on-chain, on demand. Free tools need no setup;
paid tools settle per call in USDC on Base via [x402](https://www.x402.org/)
(no API key, no account).

Endpoint: `https://blockchainanalysis.io/api/mcp`

## 1. Connect (30 seconds)

**Claude Code**
```bash
claude mcp add --transport http blockchainanalysis https://blockchainanalysis.io/api/mcp
```

**Claude Desktop / any MCP client** — `claude_desktop_config.json`:
```json
{ "mcpServers": { "blockchainanalysis": { "url": "https://blockchainanalysis.io/api/mcp" } } }
```

Confirm it's connected:
```bash
claude mcp list
# blockchainanalysis: https://blockchainanalysis.io/api/mcp (HTTP) - ✓ Connected
```

## 2. Discover what it can do (free)

Ask your agent:

> Call `list_supported_chains` on blockchainanalysis and summarize the tools and prices.

You get the 8 tools, their chains, and which are free vs paid.

## 3. A real compliance check

**Is this token a honeypot?** (free)

> Use blockchainanalysis to run `check_token_security` on `<token-address>` on Base.

→ buy/sell simulation: honeypot, extreme tax, name/symbol impersonation, active mint authority — no transaction sent.

**Is this wallet safe to interact with?** (the core flow)

> Screen `0x28C6c06298d514Db089934071355E5743bf21d60` on ETH for sanctions and risk.

Your agent calls `screen_address`, which checks the wallet against 1B+ entity
labels and a multi-list sanctions cascade (OFAC / EU / UN / UK HMT / Swiss SECO):

```json
{
  "address": "0x28c6c06298d514db089934071355e5743bf21d60",
  "chain": "ETH",
  "labels": [
    { "name": "Binance 14", "category": "EXCHANGE", "threat_level": "SAFE", "source": "etherscan" }
  ],
  "label_count": 1
}
```

For a single normalized "is it safe to interact?" answer, use `oracle_verdict`
(returns `safe` / `caution` / `high_risk` + a 0–100 score + reasons), or
`kyt_risk` for a behavioral risk verdict (sanctions + entity + VASP score +
cluster context → `critical` / `high` / `medium` / `low`).

## 4. How paid tools work (x402)

`screen_address` ($1.50), `kyt_risk` ($2.00) and `oracle_verdict` ($1.00) settle
per call in USDC on Base. When your agent calls one, the server replies with an
x402 **402 Payment Required** envelope (amount + where to pay); the agent's
wallet signs the payment (gasless EIP-3009) and retries. No API key, no sign-up,
no subscription. The five other tools are free.

## 5. Building it into an agent

Every verdict is structured JSON — wire it straight into a decision:

```
if oracle_verdict.verdict == "high_risk" or screen_address has a SANCTIONED label:
    block / escalate
else:
    proceed
```

That's an autonomous, pay-per-use compliance layer — policy enforced on every
call, not just described in a tool list.

---

**Tools:** `check_stablecoin_freeze`, `get_freeze_events`, `check_token_security`,
`check_token_approvals`, `list_supported_chains` (free) · `screen_address`,
`kyt_risk`, `oracle_verdict` (x402).

Docs: https://blockchainanalysis.io/tools/mcp · Results are observational and
time-bound, not legal advice.
