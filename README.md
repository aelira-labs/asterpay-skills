# AsterPay Skills

Best-practice guidance for AI agent EUR settlement, trust scoring, and stablecoin off-ramp via [AsterPay](https://asterpay.io).

[![X](https://img.shields.io/badge/follow-%40Asterpayment-black?logo=x&logoColor=white)](https://x.com/Asterpayment)

## Installation

### Vercel Skills CLI

```bash
npx skills add asterpay/asterpay-skills
```

### Claude Code

```
/plugin marketplace add asterpay/asterpay-skills
/plugin install asterpay-skills@asterpay
```

## Skills

| Skill | Description |
|-------|-------------|
| [`settle-to-eur`](plugins/asterpay/skills/settle-to-eur/SKILL.md) | Convert USDC, EURC, or EURCV to EUR via SEPA Instant. Covers settlement estimates, x402 facilitator flow, trust tier checks, and error handling. |
| [`check-trust-score`](plugins/asterpay/skills/check-trust-score/SKILL.md) | Evaluate any wallet's trustworthiness using the KYA (Know Your Agent) framework. Returns trust score (0–100), access tier, sanctions screening, and ERC-8004 identity status. All endpoints free. |

## AsterPay MCP

For real-time API access alongside skills, add the AsterPay MCP server:

```json
{
  "mcpServers": {
    "asterpay": {
      "command": "npx",
      "args": ["-y", "asterpay-mcp-server"],
      "env": {
        "ASTERPAY_BASE_URL": "https://x402.asterpay.io"
      }
    }
  }
}
```

## Works with Circle Skills

AsterPay skills complement [Circle Skills](https://github.com/circlefin/skills). Use Circle's skills for USDC wallet management, crosschain bridging (CCTP), and smart contracts. Use AsterPay's skills for EUR settlement and agent trust scoring.

Typical flow: **Create wallet** (Circle) → **Bridge USDC to Base** (Circle) → **Check trust score** (AsterPay) → **Settle to EUR** (AsterPay)

## How Skills Work

Skills provide context that helps AI agents perform specific tasks accurately:

- **Decision frameworks**: when to check trust scores, which tier allows which transaction size
- **Correct patterns**: x402 payment flow, settlement estimate before commit, batch screening
- **Common mistakes**: skipping sanctions checks, hardcoding keys, ignoring rate locks

Your agent reads the relevant `SKILL.md` while planning and generating code. You stay in control.

## Resources

- [AsterPay Website](https://asterpay.io)
- [AsterPay API](https://x402.asterpay.io)
- [AsterPay Documentation](https://asterpay.io/docs)
- [x402 Protocol](https://www.x402.org)
- [ERC-8004 Agent Identity](https://eips.ethereum.org/EIPS/eip-8004)
- [Google A2A Protocol](https://github.com/a2aproject/A2A)

## License

Apache 2.0 — see [LICENSE](LICENSE) for details.
