# Python SDK Integration

## Installation

```bash
pip install httpx eth-account
```

## Settlement Flow

```python
import httpx

BASE = "https://x402.asterpay.io"

async def check_and_settle(address: str, usdc_amount: float):
    async with httpx.AsyncClient() as client:
        # 1. Check trust score
        trust = await client.get(f"{BASE}/v1/agent/trust-score/{address}")
        trust_data = trust.json()["data"]

        if trust_data["blocked"]:
            raise Exception(f"Agent {address} is blocked")

        print(f"Trust: {trust_data['score']}/100 ({trust_data['tier']})")

        # 2. Get settlement estimate
        estimate = await client.get(
            f"{BASE}/v1/settlement/estimate",
            params={"amount": str(usdc_amount), "currency": "USDC"}
        )
        est_data = estimate.json()["data"]

        print(f"{usdc_amount} USDC → {est_data['netEurAmount']} EUR")
        print(f"Rate: {est_data['eurRate']} | Fee: {est_data['asterpayFeeEur']} EUR")
        print(f"SEPA: {est_data['estimatedSepaTime']}")

        return est_data
```

## Batch Trust Screening

```python
async def screen_agents(addresses: list[str]):
    async with httpx.AsyncClient() as client:
        result = await client.post(
            f"{BASE}/v1/agent/trust-score/batch",
            json={"addresses": addresses[:10]}
        )
        data = result.json()["data"]

        for agent in data:
            status = "BLOCKED" if agent["blocked"] else f"{agent['score']}/100"
            print(f"  {agent['address'][:10]}... → {status} ({agent['tier']})")

        return data
```

## x402 Payment Handling

```python
from eth_account import Account
from eth_account.messages import encode_typed_data
import json

async def call_paid_endpoint(url: str, private_key: str):
    async with httpx.AsyncClient() as client:
        # First call — will return 402 with payment requirements
        res = await client.get(url)

        if res.status_code == 402:
            requirements = res.json()["paymentRequirements"]

            # Sign the payment (simplified — use x402 SDK in production)
            account = Account.from_key(private_key)
            # ... sign EIP-712 typed data per x402 spec ...

            # Retry with payment header
            paid_res = await client.get(
                url,
                headers={
                    "X-PAYMENT": json.dumps(payment_payload),
                    "X-PAYMENT-VERSION": "2",
                }
            )
            return paid_res.json()

        return res.json()
```
