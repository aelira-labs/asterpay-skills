---
name: settle-to-eur
description: "Settle stablecoins to EUR via SEPA Instant using AsterPay. Converts USDC, EURC, or EURCV to EUR in a European bank account through AsterPay's x402-native settlement API. Use when: converting stablecoins to fiat, EUR off-ramp, SEPA settlement, agent cashout, USDC to EUR, stablecoin off-ramp, fiat settlement, x402 facilitator, agent payment settlement, Bridge integration, MiCA-compliant settlement. Triggers on: settle to EUR, cash out USDC, off-ramp, SEPA Instant, fiat conversion, EUR bank transfer, stablecoin to bank, agent earnings withdrawal."
license: Apache-2.0
metadata:
  author: asterpay
  version: "1.0"
---

## Overview

AsterPay is the EUR settlement layer for AI agent payments. It converts stablecoins (USDC, EURC, EURCV) to EUR via SEPA Instant, with built-in agent identity verification (KYA) and MiCA compliance. AsterPay implements the x402 protocol — HTTP 402 Payment Required becomes a native payment flow where agents pay for API calls with stablecoins automatically.

The settlement flow: Agent earns USDC → AsterPay verifies identity (KYA) → sanctions screening → USDC settles on-chain → EUR arrives in bank account via SEPA Instant.

## Prerequisites / Setup

### Base URL

```
https://x402.asterpay.io
```

### Authentication

AsterPay uses a hybrid model:

- **Free endpoints** require no authentication (trust score, settlement estimates, framework info)
- **Paid endpoints** use the x402 protocol — the agent pays USDC per request automatically via HTTP 402
- **Facilitator endpoints** use the x402 v2 facilitator protocol (verify + settle)

### Required for Settlement

1. An Ethereum-compatible wallet with USDC (Base network recommended)
2. A registered ERC-8004 agent identity (optional but increases trust tier)
3. An x402-compatible HTTP client (e.g., `@anthropic/x402-axios`, `x402-fetch`, or manual 402 handling)

### Supported Chains and Assets

| Chain | Chain ID | USDC Contract |
|-------|----------|---------------|
| Base | 8453 | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| Base Sepolia | 84532 | `0x036CbD53842c5426634e7929541eC2318f3dCF7e` |
| Polygon | 137 | `0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174` |
| Ethereum | 1 | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |

### Environment Variables

```
WALLET_PRIVATE_KEY=        # Agent wallet private key (hex, 0x-prefixed)
ASTERPAY_BASE_URL=         # Default: https://x402.asterpay.io
```

## Core Concepts

- **x402 protocol**: When an agent calls a paid endpoint, the server responds with HTTP 402 containing payment requirements (amount, asset, payTo address). The agent signs a USDC payment and resends the request with the payment proof in the header. The facilitator verifies and settles the payment on-chain.
- **KYA (Know Your Agent)**: AsterPay's 5-layer trust framework that determines what an agent can do: VERIFY (ERC-8004 identity) → SCREEN (Chainalysis sanctions) → SCORE (trust score 0–100) → SETTLE (EUR off-ramp) → COMPLY (MiCA + Travel Rule).
- **Trust Tiers**: The trust score maps to access tiers — Open ($1/tx), Verified ($1,000/tx), Trusted ($10,000/tx), Enterprise (unlimited). Higher tiers require stronger identity verification.
- **SEPA Instant**: EUR settlement via the Single Euro Payments Area instant transfer scheme. Funds arrive in the destination bank account within seconds.
- **Facilitator model**: AsterPay acts as an x402 facilitator — it verifies payment signatures and submits settlement transactions on-chain, then triggers EUR conversion via SEPA Instant.

## API Endpoints

### Free Endpoints (No Payment Required)

#### GET /v1/settlement/estimate

Get a settlement estimate before committing. Shows EUR amount, fees, and exchange rate.

```bash
curl "https://x402.asterpay.io/v1/settlement/estimate?amount=100.0&currency=USDC"
```

Response:

```json
{
  "success": true,
  "data": {
    "usdcAmount": "100000000",
    "usdcAmountFormatted": "100.000000",
    "eurRate": 0.92,
    "asterpayFeeBps": 50,
    "asterpayFeeUsdc": "0.500000",
    "asterpayFeeEur": "0.46",
    "netEurAmount": "91.54",
    "estimatedSepaTime": "Instant (SEPA Instant)",
    "rateLockValidUntil": "2026-03-13T14:30:00.000Z",
    "simulated": true
  }
}
```

The `amount` parameter accepts both human-readable format (`100.0`) and raw 6-decimal format (`100000000`).

#### GET /v1/agent/trust-score/:address

Check any wallet's trust score before transacting. Returns the full KYA assessment.

```bash
curl "https://x402.asterpay.io/v1/agent/trust-score/0x742d35Cc6634C0532925a3b844Bc454e4438f44e"
```

#### GET /v1/agent/tier/:address

Quick tier lookup — returns the agent's access tier and transaction limits.

```bash
curl "https://x402.asterpay.io/v1/agent/tier/0x742d35Cc6634C0532925a3b844Bc454e4438f44e"
```

Response:

```json
{
  "success": true,
  "data": {
    "address": "0x742d35cc6634c0532925a3b844bc454e4438f44e",
    "tier": "verified",
    "maxPerTx": 1000,
    "blocked": false,
    "checkedAt": "2026-03-13T12:00:00.000Z"
  }
}
```

#### GET /v1/agent/framework

Returns the full KYA framework specification — layers, tiers, score components, and the ERC-8004 registry address.

### x402 Facilitator Endpoints

#### POST /v2/x402/verify

Verify a payment payload before settlement.

```json
{
  "x402Version": 2,
  "paymentPayload": {
    "scheme": "exact",
    "network": "eip155:8453",
    "payload": {
      "signature": "0x...",
      "authorization": { ... }
    }
  },
  "paymentRequirements": {
    "scheme": "exact",
    "network": "eip155:8453",
    "amount": "5000",
    "payTo": "0x...",
    "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
  }
}
```

#### POST /v2/x402/settle

Submit a verified payment for on-chain settlement + EUR off-ramp. Returns the transaction hash and, when applicable, the EUR settlement details including SEPA reference.

```json
{
  "success": true,
  "payer": "0x...",
  "transaction": "0xabc123...",
  "network": "base",
  "eurSettlement": {
    "eurAmount": "4.58",
    "sepaReference": "ASTER-20260313-001",
    "transferId": "tfr_...",
    "provider": "bridge"
  }
}
```

#### GET /v2/x402/supported

Returns supported payment schemes, networks, and asset contracts.

### Paid Endpoints (x402 — Agent Pays USDC)

#### GET /v1/agent/deep-analysis/:address — $0.01/query

Full behavioral intelligence report: trust score breakdown, velocity scoring, funding source risk, recommendation engine, and comparative percentile ranking.

#### GET /v1/market/price/:symbol — $0.005/query

Real-time cryptocurrency price data.

## Implementation Patterns

### Pattern 1: Check Trust Score → Estimate → Settle (TypeScript)

```ts
const BASE = "https://x402.asterpay.io";

const trustRes = await fetch(`${BASE}/v1/agent/trust-score/${agentAddress}`);
const { data: trust } = await trustRes.json();

if (trust.blocked) {
  throw new Error(`Agent blocked: sanctions or compliance issue`);
}

console.log(`Trust tier: ${trust.tier}, score: ${trust.score}/100`);

const estRes = await fetch(`${BASE}/v1/settlement/estimate?amount=${usdcAmount}`);
const { data: estimate } = await estRes.json();

console.log(`${usdcAmount} USDC → ${estimate.netEurAmount} EUR (fee: ${estimate.asterpayFeeEur} EUR)`);
```

### Pattern 2: x402 Payment Flow (Manual)

When calling a paid endpoint, handle the 402 response:

```ts
const res = await fetch(`${BASE}/v1/market/price/bitcoin`);

if (res.status === 402) {
  const requirements = await res.json();

  const paymentPayload = await signX402Payment(
    wallet,
    requirements.paymentRequirements
  );

  const paidRes = await fetch(`${BASE}/v1/market/price/bitcoin`, {
    headers: {
      "X-PAYMENT": JSON.stringify(paymentPayload),
      "X-PAYMENT-VERSION": "2",
    },
  });

  return await paidRes.json();
}
```

### Pattern 3: Using x402-fetch (Recommended)

```ts
import { createX402Fetch } from "x402-fetch";

const x402Fetch = createX402Fetch(walletPrivateKey);

const res = await x402Fetch("https://x402.asterpay.io/v1/market/price/bitcoin");
const data = await res.json();
```

### Pattern 4: Batch Trust Score Check

```ts
const res = await fetch(`${BASE}/v1/agent/trust-score/batch`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    addresses: [
      "0xaaa...",
      "0xbbb...",
      "0xccc...",
    ],
  }),
});

const { data: scores } = await res.json();
scores.forEach((s) => console.log(`${s.address}: ${s.score}/100 (${s.tier})`));
```

## Error Handling

### HTTP Status Codes

| Status | Meaning | Action |
|--------|---------|--------|
| 200 | Success | Process response |
| 400 | Bad request | Check parameters (invalid address, missing amount) |
| 402 | Payment required | Sign and attach x402 payment |
| 404 | Not found | Check endpoint path |
| 429 | Rate limited | Back off and retry |
| 500 | Server error | Retry with exponential backoff |
| 503 | Facilitator disabled | Facilitator mode not active on this instance |

### Common Errors

**"Invalid Ethereum address"** — All address parameters must be valid checksummed or lowercased Ethereum addresses (0x-prefixed, 40 hex chars).

**"Missing required parameter"** — The `amount` query parameter is required for settlement estimates.

**"Agent blocked"** — The wallet failed sanctions screening. Do not retry — this is a compliance block.

**Settlement estimate shows `simulated: true`** — This is expected behavior. The estimate endpoint always returns simulated results. Actual settlement happens through the facilitator endpoints.

## Rules

### Security Rules

- NEVER hardcode wallet private keys. ALWAYS use environment variables or a secrets manager.
- NEVER auto-settle to EUR without explicit confirmation of amount, destination, and exchange rate.
- ALWAYS check the agent's trust score before initiating settlement — blocked agents must not proceed.
- ALWAYS verify the `eurRate` and `netEurAmount` in the settlement estimate before proceeding. Rates can change.
- ALWAYS use HTTPS. Never send payment payloads over unencrypted connections.
- NEVER log or expose payment signatures, private keys, or authorization payloads.

### Best Practices

- ALWAYS call `/v1/settlement/estimate` first to show the user/agent the expected EUR amount and fees before settling.
- ALWAYS check `/v1/agent/tier/:address` to confirm the agent's transaction limits before attempting large settlements.
- ALWAYS default to Base network (chain ID 8453) for lowest fees and fastest settlement.
- Use exponential backoff for retries on 429 and 500 errors.
- Cache trust scores for 5 minutes — they don't change frequently.
- For high-value settlements (>$1,000 equivalent), use the deep analysis endpoint first to get a full risk assessment.
- Register an ERC-8004 agent identity to unlock higher trust tiers and larger transaction limits.

## Reference Links

- [AsterPay Website](https://asterpay.io)
- [AsterPay API](https://x402.asterpay.io)
- [AsterPay Documentation](https://asterpay.io/docs)
- [x402 Protocol Specification](https://www.x402.org)
- [ERC-8004 Agent Identity](https://eips.ethereum.org/EIPS/eip-8004)
- [ERC-8183 Agentic Commerce](https://eips.ethereum.org/EIPS/eip-8183)
- [Google A2A Protocol](https://github.com/a2aproject/A2A)

## Alternatives

Use the `check-trust-score` skill instead when you only need to assess an agent's trustworthiness without performing settlement. The trust score endpoints are free and don't require x402 payments.

For bridging USDC between chains before settling, use Circle's `bridge-stablecoin` skill with Bridge Kit / CCTP. Bridge USDC to Base first, then settle to EUR through AsterPay.

---

DISCLAIMER: This skill is provided "as is" without warranties. Settlement estimates are indicative and actual EUR amounts depend on real-time exchange rates at the time of settlement. AsterPay is MiCA-ready but regulatory status may vary by jurisdiction. Always verify settlement details before proceeding with fiat conversion.
