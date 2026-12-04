---
title: Errors
description: HTTP status codes and the error envelope returned by HPP Router.
---

# Errors

HPP Router returns standard HTTP status codes and a JSON error envelope. Handle these in your client to distinguish auth, payment, quota, and upstream failures.

## Status codes

| Code | Meaning | Typical cause |
| --- | --- | --- |
| `400` | Bad Request | Malformed body, or an unroutable/unsupported model. |
| `401` | Unauthorized | Missing or invalid API key; or Agent (keyless) called a free/zero-price model (`keyless_free_model_not_allowed`). See [Authentication](../authentication) and [x402 Agent](./x402-agent). |
| `402` | Payment Required | Wallet rail (`X-Payment-Rail: wallet`) or **Agent (keyless)** needs an x402 signature. Response includes `PAYMENT-REQUIRED` (and aliases) plus a JSON body with `accepts`. Sign and retry with `PAYMENT-SIGNATURE` (or `X-PAYMENT`). See [Authentication — x402 Wallet](../authentication#x402-wallet) and [x402 Agent](./x402-agent). |
| `429` | Too Many Requests / Quota exhausted | Rate limit hit, or prepaid **quota** insufficient. This is not the normal wallet-rail payment challenge (that is `402`). Upstream/provider 429 errors are normalized to stable `error.code` values (`rate_limit_exceeded` or `insufficient_quota`). |
| `500` | Internal Server Error | Unexpected gateway or upstream error. |
| `503` | Service Unavailable | Wallet rail / facilitator not configured, or settlement could not proceed (fail-closed). |

## Error envelope

Errors are returned as JSON. Two shapes are possible.

### Simple form

```json showLineNumbers
{
  "error": "unauthorized",
  "message": "Invalid API key"
}
```

### Structured form (upstream/provider errors)

```json showLineNumbers
{
  "error": {
    "message": "The model is overloaded.",
    "type": "upstream_error",
    "code": "overloaded",
    "provider": "openai",
    "upstream_status": 503,
    "retryable": true
  }
}
```

| Field | Meaning |
| --- | --- |
| `error.message` | Human-readable description. |
| `error.type` | Error category. |
| `error.code` | Machine-readable code. |
| `error.provider` | Upstream provider, when the error originated there. |
| `error.upstream_status` | The provider's HTTP status, when applicable. |
| `error.retryable` | Whether the request can be safely retried. |

### Wallet / Agent `402` challenge

On the keyed wallet rail or the [Agent (keyless)](./x402-agent) path, a missing or unsigned payment typically returns **`402`** with:

- Headers: `PAYMENT-REQUIRED` (primary), plus `payment-required` / `x-payment-required` / `WWW-Authenticate` aliases
- Body: `{ "x402Version": 2, "accepts": [ { "scheme": "upto", "asset", "amount", "payTo", "network", ... } ], ... }`

Retry the **same** request once with:

- Keyed wallet: `X-Payment-Rail: wallet` and your API key
- Agent: **no** API key (still omit `Authorization` / `apikey`)
- Either path: `PAYMENT-SIGNATURE: <base64 payload>` (the gateway also accepts `X-PAYMENT`)

[`@hpprouter/sdk`](../client-sdk/typescript#wallet-x402-payment-rail) runs the keyed loop automatically when you pass `paymentRail: 'wallet'` and a `paymentSigner`. For keyless Agent calls, use raw HTTP or [hpp-x402](/x402/agents) (see also [x402 Agent](./x402-agent)).

## Smart-routing errors

When using [`hpprouter/auto`](../smart-routing), you may encounter:

| Error | Cause |
| --- | --- |
| `400 smart_routing_failed` | Baskets/tiers/streaming-fallback not configured, or the provider is not allowed. |
| `400 unsupported_model` | The resolved model has no registered pricing. |

## Handling guidance

- **`401`** — fix your API key; do not retry blindly.
- **`402`** — sign the x402 challenge and retry once; ensure the paying wallet holds USDC.e or CHIP on the challenged network (see [Networks & token](/x402/networks-and-token) and [Choose CHIP from accepts](./x402-agent#choose-chip-from-accepts)). Prefer `@hpprouter/sdk` over hand-rolling the loop in the OpenAI SDK.
- **`402`** (asset mismatch) — if your flow requires CHIP but the challenge does not offer CHIP, treat that deployment as CHIP-unavailable and fail clearly instead of signing a different asset by fallback.
- **`429`** — back off and retry for rate limits; for quota exhaustion, top up prepaid credit or switch to the wallet rail.
- **`429`** (browser clients) — inspect `Retry-After` and `X-RateLimit-*` headers from `/llm/v1/chat/completions` to decide retry timing and UI hints.
- **`5xx`** with `retryable: true` — retry with exponential backoff.
- **`5xx`** with `retryable: false` — surface the error; retrying will not help.
