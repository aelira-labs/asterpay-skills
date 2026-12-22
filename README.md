# AsterPay skills

Four skills that teach an AI agent to use the [AsterPay API](https://asterpay.io/apis/). The API has no accounts and no API keys. A paid call answers HTTP 402 with its price, and the agent pays that price in USDC over [x402](https://docs.cdp.coinbase.com/x402/welcome) or [MPP](https://mpp.dev).

| Skill | What the agent can do with it | Price per call |
|---|---|---|
| [check-payment-before-signing](skills/check-payment-before-signing/SKILL.md) | Check a payee, the amount and the payment request before signing a USDC payment | $0.005 |
| [crypto-prices-and-checks](skills/crypto-prices-and-checks/SKILL.md) | Get prices, candles and funding rates, and check a token or a wallet | $0.005 to $0.02 |
| [verify-eu-company](skills/verify-eu-company/SKILL.md) | Check an EU company by VAT number before paying it | $0.0075 to $0.05 |
| [eu-tenders-watch](skills/eu-tenders-watch/SKILL.md) | List EU public tenders by country and CPV code, and ask later only for new ones | $0.02 |

## Install

```bash
npx skills add aelira-labs/asterpay-skills
```

In Claude Code you can also add the repository as a plugin:

```
/plugin marketplace add aelira-labs/asterpay-skills
/plugin install asterpay-skills@asterpay
```

## MCP server

All paid operations are also tools on a hosted MCP server. It needs no key.

```bash
claude mcp add --transport http asterpay https://x402.asterpay.io/mcp
```

## Before your agent pays

- The skills never ask for a private key. Your agent's own x402 or MPP client signs the payment.
- Set a spending limit in that client.
- Calling an address without paying is free and shows the current price.

## Links

- [Every operation and price](https://asterpay.io/api/)
- [OpenAPI](https://x402.asterpay.io/openapi.json)
- [llms.txt](https://x402.asterpay.io/llms.txt)

AsterPay is operated by AELIRA LTD, Cyprus. The skills are licensed under [Apache 2.0](LICENSE).
