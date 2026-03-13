---
name: check-trust-score
description: "Check an AI agent's trust score using AsterPay's Know Your Agent (KYA) framework. Returns a 0-100 trust score, access tier, sanctions screening result, and ERC-8004 identity status. Use when: evaluating agent trustworthiness, checking sanctions status, verifying agent identity, determining transaction limits, screening counterparties, agent reputation lookup. Triggers on: trust score, KYA, agent identity, sanctions check, agent reputation, verify agent, agent tier, is this agent safe, counterparty risk, agent screening, ERC-8004 lookup."
license: Apache-2.0
metadata:
  author: asterpay
  version: "1.0"
---

## Overview

AsterPay's Know Your Agent (KYA) framework assigns every wallet a trust score from 0 to 100. The score determines the agent's access tier (Open, Verified, Trusted, Enterprise) and transaction limits. All trust score endpoints are free — no x402 payment required.

The 5-layer framework: VERIFY (ERC-8004 on-chain identity) → SCREEN (Chainalysis OFAC/EU/UN sanctions) → SCORE (composite trust score) → SETTLE (tier-based limits) → COMPLY (MiCA + Travel Rule).

## Prerequisites / Setup

### Base URL

```
https://x402.asterpay.io
```

### Authentication

All trust score endpoints are **free** — no API key or x402 payment required. The deep analysis endpoint ($0.01/query) requires x402 payment.

## API Endpoints

### GET /v1/agent/trust-score/:address (Free)

Full trust assessment for any Ethereum-compatible address.

```bash
curl "https://x402.asterpay.io/v1/agent/trust-score/0x742d35Cc6634C0532925a3b844Bc454e4438f44e"
```

Response:

```json
{
  "success": true,
  "data": {
    "address": "0x742d35cc6634c0532925a3b844bc454e4438f44e",
    "score": 65,
    "tier": "trusted",
    "maxPerTx": 10000,
    "blocked": false,
    "components": {
      "walletAge": 12,
      "walletActivity": 10,
      "sanctionsClean": 20,
      "erc8004Identity": 15,
      "operatorKyb": 0,
      "transactionHistory": 5,
      "trustBond": 3
    },
    "sanctions": {
      "clean": true,
      "provider": "chainalysis",
      "checkedAt": "2026-03-13T12:00:00.000Z"
    },
    "identity": {
      "erc8004Registered": true,
      "agentId": "#16850",
      "registry": "0x8004A169FB4a3325136EB29fA0ceB6D2e539a432"
    }
  }
}
```

### GET /v1/agent/verify/:address (Free)

Quick ERC-8004 identity check only — no scoring, just identity verification.

```bash
curl "https://x402.asterpay.io/v1/agent/verify/0x742d35Cc6634C0532925a3b844Bc454e4438f44e"
```

Response:

```json
{
  "success": true,
  "data": {
    "address": "0x742d35cc6634c0532925a3b844bc454e4438f44e",
    "verified": true,
    "agentId": "#16850",
    "owner": "0x...",
    "metadataUri": "ipfs://...",
    "registry": "0x8004A169FB4a3325136EB29fA0ceB6D2e539a432",
    "chain": "base",
    "checkedAt": "2026-03-13T12:00:00.000Z"
  }
}
```

### GET /v1/agent/tier/:address (Free)

Fast tier lookup with caching. Returns the agent's tier and transaction limits.

```bash
curl "https://x402.asterpay.io/v1/agent/tier/0x742d35Cc6634C0532925a3b844Bc454e4438f44e"
```

### POST /v1/agent/trust-score/batch (Free)

Batch trust assessment for up to 10 addresses at once.

```bash
curl -X POST "https://x402.asterpay.io/v1/agent/trust-score/batch" \
  -H "Content-Type: application/json" \
  -d '{"addresses": ["0xaaa...", "0xbbb...", "0xccc..."]}'
```

### GET /v1/agent/framework (Free)

Returns the full KYA framework specification — all layers, tiers, score components, and registry addresses.

### GET /v1/agent/deep-analysis/:address (Paid — $0.01 via x402)

Full behavioral intelligence: velocity scoring, funding source risk assessment, recommendation engine, percentile ranking. Requires x402 payment.

### POST /v1/agent/deep-analysis/batch (Paid — $0.05 via x402)

Batch deep analysis for up to 10 addresses. Requires x402 payment.

## Trust Score Components

| Component | Max Points | What It Measures |
|-----------|-----------|------------------|
| walletAge | 15 | Days since first transaction |
| walletActivity | 15 | Transaction count and activity patterns |
| sanctionsClean | 20 | Chainalysis OFAC/EU/UN screening (binary) |
| erc8004Identity | 20 | ERC-8004 agent registry verification |
| operatorKyb | 20 | Operator KYB (Know Your Business) status |
| transactionHistory | 5 | Payment history with AsterPay |
| trustBond | 5 | USDC staked as trust bond |

## Trust Tiers

| Tier | Score Range | Max Per TX | Max Daily | Requirements |
|------|-------------|-----------|-----------|--------------|
| Open | 0–19 | $1 | $10 | Wallet + sanctions pass |
| Verified | 20–49 | $1,000 | $5,000 | ERC-8004 identity + wallet history |
| Trusted | 50–79 | $10,000 | $50,000 | Operator KYB + Travel Rule |
| Enterprise | 80–100 | Unlimited | Unlimited | Full KYB + trust bond + SLA |

## Implementation Patterns

### Pattern 1: Pre-Transaction Trust Check

```ts
const BASE = "https://x402.asterpay.io";

async function canTransact(address: string, amountUsd: number): Promise<boolean> {
  const res = await fetch(`${BASE}/v1/agent/tier/${address}`);
  const { data } = await res.json();

  if (data.blocked) return false;
  if (amountUsd > data.maxPerTx) return false;

  return true;
}
```

### Pattern 2: Counterparty Screening

```ts
async function screenCounterparty(address: string) {
  const res = await fetch(`${BASE}/v1/agent/trust-score/${address}`);
  const { data } = await res.json();

  return {
    safe: !data.blocked && data.sanctions.clean,
    tier: data.tier,
    score: data.score,
    hasIdentity: data.identity.erc8004Registered,
    recommendation: data.score >= 50 ? "proceed" : data.score >= 20 ? "proceed with limits" : "require additional verification",
  };
}
```

### Pattern 3: Batch Screening for Multi-Agent Systems

```ts
async function screenAgentPool(addresses: string[]) {
  const res = await fetch(`${BASE}/v1/agent/trust-score/batch`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ addresses: addresses.slice(0, 10) }),
  });
  const { data } = await res.json();

  const blocked = data.filter((a: any) => a.blocked);
  const trusted = data.filter((a: any) => a.score >= 50);

  return { total: data.length, blocked: blocked.length, trusted: trusted.length, results: data };
}
```

### Pattern 4: Google A2A trust.signals Integration

AsterPay's KYA implements the `trust.signals[]` taxonomy proposed for Google's A2A protocol:

```json
{
  "trust": {
    "signals": [
      {
        "type": "onchain_credentials",
        "provider": "asterpay-kya",
        "endpoint": "https://x402.asterpay.io/v1/agent/verify/{address}",
        "description": "ERC-8004 agent identity verification"
      },
      {
        "type": "onchain_activity",
        "provider": "asterpay-kya",
        "endpoint": "https://x402.asterpay.io/v1/agent/trust-score/{address}",
        "description": "Composite trust score (0-100) based on wallet history, activity, and identity"
      }
    ]
  }
}
```

## Rules

### Security Rules

- NEVER trust a wallet with `blocked: true` — this indicates a sanctions hit or compliance block.
- NEVER skip sanctions screening — always check `sanctions.clean` before transacting with an unknown agent.
- ALWAYS validate that the address parameter is a valid Ethereum address before calling the API.

### Best Practices

- Cache trust scores for 5 minutes — scores don't change on every call.
- Use the `/v1/agent/tier/:address` endpoint for fast, cached lookups when you only need the tier and limits.
- Use the `/v1/agent/trust-score/:address` endpoint when you need the full breakdown (score components, sanctions details, identity).
- Use batch endpoints when screening 3+ addresses to reduce API calls.
- For high-value interactions (>$1,000), invest in the deep analysis endpoint ($0.01) for behavioral intelligence.
- Integrate trust scores into your agent's decision-making — a score below 20 should trigger additional verification before proceeding.

## Reference Links

- [AsterPay KYA Documentation](https://asterpay.io/docs/kya)
- [ERC-8004 Agent Identity Registry](https://eips.ethereum.org/EIPS/eip-8004)
- [Chainalysis Sanctions Oracle](https://www.chainalysis.com)
- [Google A2A trust.signals Proposal](https://github.com/a2aproject/A2A/issues/1628)

## Alternatives

Use the `settle-to-eur` skill when you need to go beyond trust scoring and actually settle stablecoins to EUR via SEPA Instant.

---

DISCLAIMER: This skill is provided "as is" without warranties. Trust scores are informational and should be used as one input in a broader risk assessment framework. Sanctions screening is powered by Chainalysis but AsterPay does not guarantee completeness of screening data. Always apply your own compliance policies.
