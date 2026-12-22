---
name: eu-tenders-watch
description: "Find and follow open EU public tenders from TED by country and CPV code. Use to list current government contract notices with deadline, buyer and value, or to check once a day for new ones only."
---

# Watch EU public tenders

- Open notices by country and CPV prefix: `GET /v1/data/tenders/eu/{country}/{cpv}`, $0.02.
  Example: https://x402.asterpay.io/v1/data/tenders/eu?country=FI&cpv=72

- `country`: two-letter code, or `eu` for all EU and EEA countries.
- `cpv`: the first 2 to 8 digits of a CPV code. `72` is IT services, `45` construction work.
- `since` (optional): YYYY-MM-DD, only notices published on or after that day.

Daily loop:

1. First call without `since`. Show `data.notices`: buyer, title, value, `days_to_deadline`, link.
2. Store `data.next_since`.
3. Once a day call again with `since` set to the stored value. The day itself is included, so skip a
   `publication_number` you have already shown.

Limits: at most the 50 newest notices per call, from the last 90 days. Only notices above the EU thresholds are
on TED; smaller national tenders are not. Confirm the deadline on the notice itself.

## Paying

No account and no API key. Call the address; the answer is HTTP 402 with the price.
Pay it with one of these and repeat the same request:

- x402: sign the USDC authorization in `PAYMENT-REQUIRED` and send it as `PAYMENT-SIGNATURE` (npm `@x402/fetch`).
- MPP: answer the `WWW-Authenticate: Payment` challenge (npm `mppx`).

Never pay more than the price stated here without asking the person you act for.
