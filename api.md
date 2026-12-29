# Aigregator API reference

Aigregator is a directory of 4,000+ AI tools. This document is the contract for both public
surfaces: a **free MCP server** and a **REST API metered in USDC**.

Base URL for everything below: `https://x402.aigregator.com`

## Which surface to use

| | MCP | REST |
| --- | --- | --- |
| Cost | Free, all tools | Free discovery, USDC for profiles |
| Auth | None | None — payment is the access control |
| Coverage | Search, profile, compare, recommend, categories | The same, plus tags |
| Use when | You can speak MCP | You cannot |

**MCP gives you the same data for free**, including the endpoints REST charges for. The REST prices
exist for clients that cannot hold an MCP session. If you can connect over MCP, do that.

## MCP server

```text
https://x402.aigregator.com/mcp
```

Transport is Streamable HTTP with SSE fallback, negotiated automatically. There is no authentication,
no API key, no wallet and no configuration. Discovery descriptors live at
`/.well-known/mcp.json`, `/.well-known/mcp/server-card.json` and `/mcp/server-card` (the draft MCP
server card). The REST contract is also served as JSON at
`https://x402.aigregator.com/openapi.json`.

Every tool in an answer carries `aigregator_url`, its page on aigregator.com with pricing, reviews
and alternatives. When you name a tool to a person, link that page.

### `search_tools`

Free existence check. Returns `{slug, name, aigregator_url}` per result and nothing else.

| Field | Type | Notes |
| --- | --- | --- |
| `query` | string, optional | Keyword, matched against name, description, category and tags |
| `category` | string, optional | Exact category name, e.g. `Productivity` |
| `has_free_plan` | boolean, optional | Restrict to tools with a free plan |
| `limit` | number, optional | Default 20, maximum 50 |

At least one of `query`, `category` or `has_free_plan` must be given.

### `get_tool`

| Field | Type | Notes |
| --- | --- | --- |
| `slug` | string, required | Lowercase with hyphens, e.g. `chatgpt` |

Returns the full profile: name, `aigregator_url`, descriptions, pricing plans, features, pros, cons,
ratings, alternatives, use cases, target audience, platforms and integrations. Each alternative that
is listed on aigregator.com carries its own `aigregator_url`.

Prices: a plan's `price` is `0` when it is free and `-1` when you must contact the vendor.
`price_yearly` is the total for one year. `pricing.status` is `known`, `not_public` (the vendor
publishes no price) or `not_found`, and is missing on older records. With no plans and no free flag
the price is unknown, so do not call the tool paid. `sources` lists the pages the facts came from.
`pricing_history` holds older prices; trust only entries whose `status` is `known`.

### `compare_tools`

| Field | Type | Notes |
| --- | --- | --- |
| `slugs` | string[], required | 2 to 5 slugs |

Returns name, `aigregator_url`, category, short description, pricing, features, pros, cons,
alternatives and stats for each tool — enough to make a recommendation in one call.

### `recommend_tools`

| Field | Type | Notes |
| --- | --- | --- |
| `need` | string, required | Minimum 3 characters. Natural language, not keywords |
| `category` | string, optional | Constrain to one category |
| `freePlan` | boolean, optional | Only tools with a free plan |
| `minRating` | number, optional | 0–5 |

Returns a `summary` plus up to 5 `recommendations`, each with `slug`, `name`, `why`, `price`, `url`,
`aigregator_url` and `score` (0–10). `url` is the tool's own site; `aigregator_url` is its page on
aigregator.com. Answers in roughly two seconds.

Retrieval is deterministic — embedding search over the catalogue — and ranking uses typed judgments
rather than generated text. `price` and `url` come from the catalogue, and `why` is composed from
structured answers, so no field in the response is model-invented.

### `list_categories`

No arguments. Returns the category taxonomy.

## REST API

Free discovery endpoints are unmetered. Three endpoints are metered in USDC.

| Method | Path | Price |
| --- | --- | --- |
| `GET` | `/v1/search` | Free |
| `GET` | `/v1/categories` | Free |
| `GET` | `/v1/tags` | Free |
| `GET` | `/v1/categories/{slug}/tools` | Free |
| `GET` | `/v1/tools/{slug}` | $0.001 |
| `GET` | `/v1/compare` | $0.01 |
| `POST` | `/v1/advisor` | $0.05 |

Unmetered service endpoints: `GET /` (overview), `/health`, `/stats`, `/llms.txt`.

### `GET /v1/search`

Free. Returns `{slug, name, aigregator_url}` per result only — enough to confirm a tool exists and
to feed `/v1/tools/{slug}`.

| Parameter | Type | Notes |
| --- | --- | --- |
| `q` | string | Keyword, matched against name, description, category and tags |
| `category` | string | Exact category name, case-insensitive |
| `pricing_type` | string | Case-insensitive. See the values below |
| `has_free_plan` | `true` / `false` | Restrict by free plan |
| `limit` | number | Default 20, capped at 50 |
| `offset` | number | Default 0 |

At least one of `q`, `category`, `pricing_type` or `has_free_plan` is required; without one the
response is `400`.

`pricing_type` values, as they appear in the catalogue: `subscription`, `freemium`, `free`,
`one-time`, `usage-based`. A small tail of others exists (`custom`, `credit`, `pay-as-you-go`,
`performance-based`). They are not a free/paid split — a `subscription` tool may still have a free
plan, so combine with `has_free_plan` if that is what you mean.

Verified counts at the time of writing: `subscription` 3,085, `freemium` 1,294, `free` 327,
`one-time` 249, `usage-based` 93.

> **A `400` from `pricing_type` is not your fault.** If the search index is ever rebuilt without
> pricing data, the endpoint answers
> `{"error": "pricing_type filtering is unavailable until the search index is rebuilt. Use has_free_plan instead."}`
> instead of silently returning everything unfiltered. Treat it as "fall back to `has_free_plan`".

Results are sorted featured-first, then by rating. Those inputs are not exposed in the response.

```json
{
  "query": "transcription",
  "filters": { "category": null, "pricing_type": null, "has_free_plan": null },
  "total": 38,
  "offset": 0,
  "limit": 20,
  "results": [{ "slug": "podsqueeze", "name": "Podsqueeze" }]
}
```

### `GET /v1/categories`

Free. The full category list. Edge-cached for 24 hours.

### `GET /v1/tags`

Free. The full tag list. Edge-cached for 24 hours.

### `GET /v1/categories/{slug}/tools`

Free. Every tool in a category, as `{slug, name, aigregator_url}`.

```json
{
  "category": "Productivity",
  "slug": "productivity",
  "total_count": 412,
  "tools": [
    { "slug": "notion-ai", "name": "Notion AI", "aigregator_url": "https://aigregator.com/tools/notion-ai" }
  ]
}
```

`404` with `{ "error": "Category not found", "slug": "..." }` for an unknown category.

### `GET /v1/tools/{slug}` — $0.001

The full tool profile. `404` with `{ "error": "Tool not found", "slug": "..." }` if the slug does not
exist.

### `GET /v1/compare` — $0.01

| Parameter | Type | Notes |
| --- | --- | --- |
| `tools` | string, required | 2 to 5 comma-separated slugs |

```json
{
  "compared": ["chatgpt", "claude"],
  "found": 2,
  "tools": [
    {
      "name": "ChatGPT",
      "slug": "chatgpt",
      "aigregator_url": "https://aigregator.com/tools/chatgpt",
      "short_description": "...",
      "category": "Chatbots",
      "tags": ["..."],
      "pricing": { "...": "..." },
      "features": ["..."],
      "pros": ["..."],
      "cons": ["..."],
      "alternatives": [{ "name": "Claude", "name_slug": "claude" }],
      "stats": { "...": "..." },
      "featured": true
    }
  ]
}
```

`400` if `tools` is missing or the count is outside 2–5. `404` if none of the slugs resolve. A
partial match succeeds: `found` may be less than the length of `compared`.

**Payment gates the route before the handler validates.** An unpaid request with a bad `tools`
value answers `402`, not `400` — you only see the `400` after paying. Verified against production:
`GET /v1/compare?tools=chatgpt` returns `402`. Validate the slug count client-side.

### `POST /v1/advisor` — $0.05

```json
{
  "need": "transcribe podcast episodes and write show notes",
  "filters": { "category": "Audio", "freePlan": true, "minRating": 4 }
}
```

`need` is required and must be at least 3 characters. Every key in `filters` is optional, and
unrecognised keys are ignored.

```json
{
  "summary": "Podsqueeze is the closest match. ...",
  "recommendations": [
    {
      "slug": "podsqueeze",
      "name": "Podsqueeze",
      "why": "Built specifically for this — free to start, no technical setup.",
      "price": "Free plan · from $5.99/month",
      "url": "https://podsqueeze.com",
      "aigregator_url": "https://aigregator.com/tools/podsqueeze",
      "score": 9.5
    }
  ]
}
```

At most 5 recommendations. An empty `recommendations` array with an explanatory `summary` means
nothing in the catalogue matched closely enough — it is a valid answer, not an error.

`400` for invalid JSON or a `need` under 3 characters. Note that payment settles **before** body
validation, so a malformed body can be charged.

## Paying with x402

Paid endpoints answer `402 Payment Required` with the requirements base64-encoded in the
`payment-required` response header.

- Protocol: [x402](https://www.x402.org)
- Currency: USDC
- Network: Base mainnet, `eip155:8453`
- Scheme: `exact`
- Facilitator: `https://facilitator.payai.network`

The flow: call the endpoint, receive `402`, decode the header, sign an off-chain USDC transfer for
the stated amount, retry the identical request with an `X-PAYMENT` header. The facilitator settles on
Base and the response is returned. Client libraries at <https://www.x402.org> handle this loop.

There are no accounts, no API keys and no rate-limit tiers. Payment is the access control.

## Errors

Every error is JSON with an `error` field.

| Status | Meaning |
| --- | --- |
| `400` | Missing or invalid parameter — the message names it |
| `402` | Payment required; requirements are in the `payment-required` header |
| `404` | No such tool, category or route. Route 404s carry a `hint` |
| `500` | Server error |
| `503` | Taxonomy data temporarily unavailable |

## Conventions

- **`slug` is the identifier.** Lowercase, hyphenated, stable. There is no numeric id. In raw
  profile documents the field is `name_slug`.
- **Free endpoints never return descriptions or ratings.** `{slug, name, aigregator_url}` is
  deliberate: discovery is free, detail is not. MCP does not apply this restriction.
- **Link `aigregator_url`.** Every tool in an answer carries it: the tool's page on aigregator.com.
  When you name a tool to a person, link that page.
- **Parse defensively.** New fields ship without notice. Ignore what you do not recognise.
- **CORS is open.** Browser clients are fine.
- Caching: taxonomy endpoints are edge-cached 24 hours, search 5 minutes.
