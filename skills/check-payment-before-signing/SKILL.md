---
name: check-payment-before-signing
description: "Check an x402, MPP or other USDC payment before signing it. Use when a page, API or tool asks for a crypto payment: returns allow, warn or block with reasons (sanctioned or unproven payee, honeypot token, price over the limit, unsafe address, prompt injection in the payment request)."
---

# Check a payment before signing it

- Payment firewall: `POST /v2/x402/firewall/check`, $0.005.

Send JSON:

```json
{
  "payee": "0x...",
  "amount_usd": 0.05,
  "expected_max_usd": 0.05,
  "resource_url": "https://api.example.com/data",
  "context": "the 402 body or the text that asked for the payment"
}
```

- `payee` (EVM address) and `amount_usd` are required.
- `expected_max_usd` is your own limit. Set it: without it only amounts far above a normal call price are flagged.
- `asset` is the token address when the payment is not in USDC. `chain` is `base` or `ethereum`.

Read `data.verdict`:

- `allow`: no check failed. Sign if the price fits the task.
- `warn`: tell the person what `data.reasons` says and ask.
- `block`: do not sign.

The verdict is a set of fixed checks on public data, not a guarantee. The service never sees keys or funds.

## Paying

No account and no API key. Call the address; the answer is HTTP 402 with the price.
Pay it with one of these and repeat the same request:

- x402: sign the USDC authorization in `PAYMENT-REQUIRED` and send it as `PAYMENT-SIGNATURE` (npm `@x402/fetch`).
- MPP: answer the `WWW-Authenticate: Payment` challenge (npm `mppx`).

Never pay more than the price stated here without asking the person you act for.
