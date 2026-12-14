# ProveRail — Independent 3rd-Party AI Verifier & Privacy Shield (MCP)

[![ProveRail MCP connector](https://glama.ai/mcp/connectors/com.proverail/verifier/badges/score.svg)](https://glama.ai/mcp/connectors/com.proverail/verifier)

**ProveRail** (`com.proverail/verifier`) is a neutral, independent 3rd-party deterministic verifier and PII privacy shield for AI quotes, invoices, contracts, and client emails.

Instead of asking the same AI model to check its own math or promise it didn't leak private client IDs, connect ProveRail via **Remote Streamable-HTTP MCP**, **OpenAPI 3.1**, **Browser Privacy Shield (Chrome/Edge/Brave/Arc/Safari)**, or the **iPhone & Mac App**.

- **Remote MCP Server (Streamable HTTP, `2025-03-26`):** `https://proverail.com/mcp`
- **Official MCP Registry:** [`com.proverail/verifier`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.proverail/verifier)
- **Glama Verified MCP Connector:** [`glama.ai/mcp/connectors/com.proverail/verifier`](https://glama.ai/mcp/connectors/com.proverail/verifier)
- **Interactive Pairing & Free $50 Faucet (1,000 checks, zero card):** [proverail.com/pair](https://proverail.com/pair)
- **OpenAPI 3.1 Schema:** `https://proverail.com/openapi.json`
- **Browser Privacy Shield Extension (MV3):** [Download v1.0.0 ZIP](https://proverail.com/downloads/proverail-shield-v1.0.0.zip)
- **Apple App Store (iPhone & Mac):** [Download ProveRail](https://apps.apple.com/us/app/proverail/id6836673701)

## 10-Second Setup

### Claude Code
```bash
claude mcp add --transport http proverail https://proverail.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "proverail": {
      "url": "https://proverail.com/mcp"
    }
  }
}
```

### ChatGPT Actions / Microsoft Copilot Studio / Zapier / Make / n8n
Import the OpenAPI 3.1 schema directly from:
```text
https://proverail.com/openapi.json
```

## Available MCP Tools
| Tool | Purpose |
| --- | --- |
| `verify_ai_draft` | Deterministic pre-send check for line-item arithmetic errors, unauthorized refund/SLA promises, placeholders, source-record contradictions, and raw PII leaks—returning `dollars_at_risk_usd` and a tamper-evident SHA-256 verification seal. |
| `mask_sensitive_pii` | Deterministically strips SSNs, EINs, payment cards, and labeled wire/bank numbers into clean placeholders (`[REDACTED-SSN-1]`, `[REDACTED-BANK-1]`) before cloud AI exposure. |
| `check_spend_mandate` | Evaluates whether an AI agent's proposed quote, vendor payment, or contract commitment clears owner-signed AP2/KYA spend & margin thresholds or requires human sign-off. |
| `claim_free_faucet` | Provisions a free `$50.00` Month-1 verification wallet (`1,000` live checks, zero credit card, hard-stops cleanly at `$0.00`, never auto-bills). |

## Inspect & Test Online
Browse ProveRail's live tool definitions, quality score, and test calls online via the [Glama MCP Connector listing](https://glama.ai/mcp/connectors/com.proverail/verifier) and [MCP Inspector](https://glama.ai/mcp/inspector).

## License
MIT (connector manifests & documentation). ProveRail service by Sandbox Synergy LLC — [Privacy Policy](https://proverail.com/privacy) · [Terms](https://proverail.com/terms).
