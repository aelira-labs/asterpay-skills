# AsterPay MCP Server

AsterPay provides an MCP (Model Context Protocol) server that gives AI agents direct access to settlement estimates, trust scores, and market data through tool calls.

## Setup

### Cursor

Add to `~/.cursor/mcp.json`:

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

### Claude Code

```bash
claude mcp add asterpay -- npx -y asterpay-mcp-server
```

## Available Tools

| Tool | Description | Cost |
|------|-------------|------|
| `get_trust_score` | Get KYA trust score for a wallet address | Free |
| `get_agent_tier` | Quick tier and limit lookup | Free |
| `get_settlement_estimate` | EUR settlement estimate for USDC amount | Free |
| `verify_agent_identity` | Check ERC-8004 registration | Free |
| `get_kya_framework` | Full KYA framework specification | Free |
| `get_price` | Real-time crypto price | $0.005 (x402) |
| `get_deep_analysis` | Behavioral intelligence report | $0.01 (x402) |

## Example Usage

Once configured, the AI agent can use these tools directly:

"Check the trust score for wallet 0x742d35Cc6634C0532925a3b844Bc454e4438f44e"

The MCP server translates this into the appropriate API call and returns structured results.

## Combining with Circle MCP

AsterPay MCP works alongside Circle's MCP server. Use Circle MCP for USDC operations (wallets, bridging, smart contracts) and AsterPay MCP for EUR settlement and trust scoring:

```json
{
  "mcpServers": {
    "circle": {
      "url": "https://api.circle.com/v1/codegen/mcp"
    },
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

This gives an agent full-stack capabilities: create wallets → bridge USDC → check trust → settle to EUR.
