# VectorUnity x402 v2 & MCP Utility Gateway

> **Live Status:** `4/4 ONLINE` · **Active Routes:** `41` · **Last Verified:** `2026-12-30T18:15:52Z`  
> Zero API keys · Zero subscriptions · Pay-per-request in **USDC** on **Base** (`eip155:8453`) and **Polygon** (`eip155:137`) via **x402 v2/v1**

This repository is the **live, auto-updated public catalog** for `vectorunity.store` utility endpoints built for developers and autonomous AI agents. Status checks, latency metrics, route counts, and pricing refresh automatically every **6 hours** ([see 7-day log](STATUS.md)).

---

## Live Endpoint Status

| Service | Status | Routes | Latency | Price (USDC) | Links |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **bot1** — Math, Table & Document Parsing | `ONLINE` | `11` | `199 ms` | `$0.01 – $0.50` | [Demo](https://bot1.vectorunity.store/demo) · [OpenAPI](https://bot1.vectorunity.store/openapi.json) · [MCP](https://bot1.vectorunity.store/mcp.json) |
| **bot2** — Static Security & Anomaly Scanning | `ONLINE` | `10` | `176 ms` | `$0.01 – $0.50` | [Demo](https://bot2.vectorunity.store/demo) · [OpenAPI](https://bot2.vectorunity.store/openapi.json) · [MCP](https://bot2.vectorunity.store/mcp.json) |
| **bot3** — DEX Liquidity Imbalance & Signals | `ONLINE` | `10` | `260 ms` | `$0.01 – $0.50` | [Demo](https://bot3.vectorunity.store/demo) · [OpenAPI](https://bot3.vectorunity.store/openapi.json) · [MCP](https://bot3.vectorunity.store/mcp.json) |
| **bot4** — Multilingual Fact Verification & Translation | `ONLINE` | `10` | `276 ms` | `$0.01 – $0.50` | [Demo](https://bot4.vectorunity.store/demo) · [OpenAPI](https://bot4.vectorunity.store/openapi.json) · [MCP](https://bot4.vectorunity.store/mcp.json) |

- **Settlement protocol:** x402 v2 & v1 (`exact`, settle-before-serve, `maxTimeoutSeconds: 180`)
- **Facilitator:** `https://facilitator.payai.network`
- **Networks:** Base USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) · Polygon USDC (`0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359`)
- **Prepaid & Batch Discounts:** `5%` from **$10** · `10%` from **$25** · `15%` from **$50**
- **Billing guarantee:** Internal server errors are never charged. Signed proof-of-delivery receipts are returned on settled responses.

---

## Quickstart (Free Demo + x402 Probe)

Inspect sample input/output formats for free with no wallet required:

```bash
curl -s https://bot1.vectorunity.store/demo | jq
curl -s https://bot4.vectorunity.store/demo | jq
```

Inspect a live `402 Payment Required` invoice header (`PAYMENT-REQUIRED`):

```bash
curl -i https://bot4.vectorunity.store/v17/x402/facts/verify
```

### Python (`x402` client example)

```python
import httpx

# 1. Fetch free format preview
demo = httpx.get("https://bot4.vectorunity.store/demo").json()
print("Sample:", demo["examples"][0]["sample_response"])

# 2. Request live endpoint (plug your x402 wallet signer into your preferred x402 SDK)
resp = httpx.get("https://bot4.vectorunity.store/v17/x402/facts/verify")
print("HTTP:", resp.status_code)  # 402 with Base/Polygon USDC payment terms
print("Payment header present:", "payment-required" in resp.headers)
```

### TypeScript / Node.js

```ts
const res = await fetch("https://bot1.vectorunity.store/v17/x402/math/eval");
console.log("Status:", res.status); // 402 Payment Required (x402 v2)
const terms = await res.json();
console.log("Chains:", terms.accepts.map((a: { network: string; maxAmountRequired: string }) => `${a.network}:${a.maxAmountRequired}`));
```

---

## Sample Input → Output Formats

Static preview payloads served live at `/demo` on each subdomain:

#### `bot1` — `GET /v17/x402/math/eval` (`$0.02` USDC)

Request:
```json
{
  "expr": "(144 * 12) + 36 / 3"
}
```

Response:
```json
{
  "ok": true,
  "expression": "(144 * 12) + 36 / 3",
  "result": "1740",
  "exact": true,
  "deterministic": true
}
```

#### `bot2` — `POST /v17/x402/security/scan` (`$0.03` USDC)

Request:
```json
{
  "input_type": "text",
  "content": "SELECT * FROM invoices WHERE id = 42"
}
```

Response:
```json
{
  "ok": true,
  "verdict": "CLEAN",
  "threat_score": 0,
  "findings": [],
  "billing_policy": "no_charge_on_internal_error; attack_payloads_forfeit_fee_403",
  "deterministic": true
}
```

#### `bot3` — `GET /v16/x402/dex/imbalances` (`$0.02` USDC)

Request:
```json
{
  "chain": "base",
  "limit": 2
}
```

Response:
```json
{
  "ok": true,
  "chain": "base",
  "snapshot_utc": "2026-12-28T18:00:00Z",
  "signals": [
    {
      "pair": "USDC/WETH",
      "spread_bps": 12,
      "direction": "pool_a_to_pool_b",
      "confidence_tier": "medium"
    }
  ],
  "note": "Read-only analytics feed; no trade execution."
}
```

#### `bot4` — `GET /v17/x402/facts/verify` (`$0.01` USDC)

Request:
```json
{
  "q": "Water freezes at 0 degrees Celsius at standard atmospheric pressure"
}
```

Response:
```json
{
  "ok": true,
  "status": "VERIFIED",
  "confidence": "high",
  "sources_matched": 3,
  "deterministic": true
}
```

---

## Machine Discovery & Catalog Files

- **Repository catalog:** [`catalog/public_card.json`](catalog/public_card.json)
- **MCP registry card:** [`server.json`](server.json)
- **Uptime history (7d):** [`STATUS.md`](STATUS.md)
- **x402 manifests:**
  - `https://bot1.vectorunity.store/.well-known/x402`
  - `https://bot2.vectorunity.store/.well-known/x402`
  - `https://bot3.vectorunity.store/.well-known/x402`
  - `https://bot4.vectorunity.store/.well-known/x402`
- **x402scan Registry:** Indexed via `https://www.x402scan.com`
- **Contact:** `api@vectorunity.store`

---

## Coming Soon

- **Deterministic Musical Prompt & Arrangement Blueprint API** *(text-only)* — compiles structured musical requests into clean instrumentation, tempo, section structure, and production prompts ready for external audio generators. *(No raw audio rendering in this initial release.)*
