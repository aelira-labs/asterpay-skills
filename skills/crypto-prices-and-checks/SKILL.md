---
name: crypto-prices-and-checks
description: "Get live crypto prices, candles and perpetual funding, and check a token or wallet before trading. Use for the price of BTC, ETH or another coin, a honeypot or rug pull check of a token address, or what a wallet holds."
---

# Crypto prices and token or wallet checks

Prices:

- Several coins in one call: `GET /v2/x402/crypto/prices`, $0.0075.
  Example: https://x402.asterpay.io/v2/x402/crypto/prices?symbols=BTC%2CETH%2CSOL
- One coin: `GET /v1/market/price/{symbol}`, $0.0075.
  Example: https://x402.asterpay.io/v1/market/price?symbol=BTC
- Candles: `GET /v1/market/ohlcv/{symbol}`, $0.015.
  Example: https://x402.asterpay.io/v1/market/ohlcv?symbol=ETH&days=30
- Perpetual funding, open interest and liquidations: `GET /v2/x402/crypto/perps`, $0.005.
  Example: https://x402.asterpay.io/v2/x402/crypto/perps?coin=BTC&top=25

Checks:

- Token safety: can it be sold, taxes, owner powers, liquidity: `GET /v2/x402/crypto/token-safety/{token}`, $0.02.
  Example: https://x402.asterpay.io/v2/x402/crypto/token-safety?token=0x532f27101965dd16442E59d40670FaF5eBB142E4&chain=base
- Wallet holdings in USD: `GET /v2/x402/wallet/portfolio/{wallet}`, $0.01.
  Example: https://x402.asterpay.io/v2/x402/wallet/portfolio?wallet=0xd5f8481D8F25d3966d2010DBf9B47fFbdf745A9E&chain=base

Values in the addresses are examples: replace them. Use the several-coins call when you need more than one price.
A token that passes the safety check can still lose its value. Report what the check found, not advice to buy.

## Paying

No account and no API key. Call the address; the answer is HTTP 402 with the price.
Pay it with one of these and repeat the same request:

- x402: sign the USDC authorization in `PAYMENT-REQUIRED` and send it as `PAYMENT-SIGNATURE` (npm `@x402/fetch`).
- MPP: answer the `WWW-Authenticate: Payment` challenge (npm `mppx`).

Never pay more than the price stated here without asking the person you act for.
