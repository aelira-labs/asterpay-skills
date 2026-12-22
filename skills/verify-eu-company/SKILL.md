---
name: verify-eu-company
description: "Verify an EU company before paying it or signing a contract. Use with a VAT number such as FI01120389: checks the VAT register (VIES), the national business register where available and the LEI record, and returns verified, partial or failed with risk flags."
---

# Verify an EU company before paying it

- Full check, one verdict: `GET /v1/data/company/verify/{vatId}`, $0.05.
  Example: https://x402.asterpay.io/v1/data/company/verify?vatId=FI01120389
- VAT number only: `GET /v1/data/company/vat/{vatId}`, $0.0075.
  Example: https://x402.asterpay.io/v1/data/company/vat?vatId=FI01120389
- Changes in the last 365 days (country `fi` with a business ID, or `lei` with an LEI): `GET /v1/data/company/signals/{country}/{id}`, $0.03.
  Example: https://x402.asterpay.io/v1/data/company/signals?country=fi&id=0112038-9

Steps:

1. Take the VAT number with its country code, for example `FI01120389`. It is on the invoice.
2. Call the full check. Compare `data.vies.name` and `data.registry.name` with the name on the invoice.
3. `data.verdict` is `verified`, `partial` or `failed`. `data.risk_flags` says why.
4. On `partial` or `failed`, or if the name differs, stop and ask the person before paying.

Limits: the national register is read live for Finland. For other member states the registry part answers
`not_available` and the verdict rests on VIES and the LEI record. Some countries do not publish the name in VIES.
The check does not confirm a bank account number.

## Paying

No account and no API key. Call the address; the answer is HTTP 402 with the price.
Pay it with one of these and repeat the same request:

- x402: sign the USDC authorization in `PAYMENT-REQUIRED` and send it as `PAYMENT-SIGNATURE` (npm `@x402/fetch`).
- MPP: answer the `WWW-Authenticate: Payment` challenge (npm `mppx`).

Never pay more than the price stated here without asking the person you act for.
