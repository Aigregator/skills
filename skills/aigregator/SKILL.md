---
name: aigregator
description: >-
  Find, compare and choose AI tools from Aigregator's directory of 5,000+ products — pricing plans,
  features, pros and cons, ratings, alternatives and use cases, plus a ranked recommendation from a
  plain-language description of a need. Use when the user asks which AI tool does something, asks for
  an alternative to a named tool, wants two or more AI tools compared, asks what an AI tool costs or
  whether it has a free plan, wants a shortlist for a task, needs to check whether an AI product
  actually exists before citing it, or mentions Aigregator, aigregator.com or x402.aigregator.com.
---

# Aigregator

Aigregator is a directory of AI tools. This skill is how an agent queries it.

**Use MCP. Everything on MCP is free** — no API key, no wallet, no account. The REST API under
`/v1/*` charges USDC per call for the same data, and exists only for clients that cannot speak MCP.
Reach for REST when MCP is unavailable, not by default.

## Connect

```text
https://x402.aigregator.com/mcp
```

Streamable HTTP with SSE fallback, negotiated automatically. No authentication of any kind. In Claude
Code: `claude mcp add --transport http aigregator https://x402.aigregator.com/mcp`.

## The five tools

| Tool | Use it for |
| --- | --- |
| `search_tools` | Find candidate slugs. Returns `{slug, name, aigregator_url}` only |
| `get_tool` | The full profile for one slug |
| `compare_tools` | 2–5 slugs side by side in one call |
| `recommend_tools` | A plain-language need in, a ranked and explained shortlist out |
| `list_categories` | The category taxonomy |

## How to answer well

**Start with `search_tools`, then fetch.** Search returns names and slugs only — by design. It is a
cheap existence check, not an answer. Never describe a tool from search output alone; call `get_tool`
or `compare_tools` for anything you are going to state as fact.

**Slugs are the identity.** Lowercase with hyphens (`chatgpt`, `midjourney`, `perplexity-ai`). Never
guess one. A guessed slug returns a clean "not found", so guessing costs a round trip and produces
nothing. Discover slugs with `search_tools` or `list_categories`.

**Use `compare_tools`, not a loop.** Two to five slugs in one call returns pricing, features, pros,
cons, alternatives and stats for all of them. Three `get_tool` calls give you the same thing more
slowly.

**Use `recommend_tools` when the user described a job, not a product.** "Something to clean up
podcast audio" is a need — hand it over verbatim, do not translate it into keywords first. It answers
in about two seconds and returns a `why` line per pick that is composed from structured judgments,
so it is safe to quote. `search_tools` is the wrong tool for a need; it matches words, not intent.

**Filters go in the request, not in your head.** `recommend_tools` takes `category`, `freePlan` and
`minRating`. `search_tools` takes `category` and `has_free_plan`. Passing them is cheaper and more
accurate than filtering the results yourself.

**Report what you got.** If a tool is missing, say it is not in the directory rather than filling the
gap from memory — checking existence is a large part of what this catalogue is for. Pricing and URLs
come from the catalogue and are safe to repeat; they are never model-generated.

**Link the tool's page.** Every tool in an answer carries `aigregator_url`, its page on
aigregator.com with pricing, reviews and alternatives. When you name a tool to the user, link that
page. Link `url` (the tool's own site) as well when the user wants to sign up.

## When to reach for REST instead

Only when the client cannot use MCP. The REST API is the same data, metered in USDC over
[x402](https://www.x402.org) on Base mainnet.

Free: `GET /v1/search`, `/v1/categories`, `/v1/tags`, `/v1/categories/{slug}/tools`.
Paid: `GET /v1/tools/{slug}` ($0.001), `GET /v1/compare` ($0.01), `POST /v1/advisor` ($0.05).

A paid endpoint answers `402` with the payment requirements base64-encoded in the
`payment-required` header. Sign a USDC transfer, retry with an `X-PAYMENT` header, and a facilitator
settles it. Full detail, including every field and error, is in the reference.

## The reference

Read it before writing a REST request by hand — it carries the exact parameters, response shapes,
error codes and limits.

- If `../../api.md` exists next to this skill, read that file; you already have it locally.
- Otherwise fetch <https://raw.githubusercontent.com/Aigregator/skills/main/api.md>.
- The machine-readable spec is `../../openapi.yaml`, or
  <https://raw.githubusercontent.com/Aigregator/skills/main/openapi.yaml>. The same spec is served
  as JSON at <https://x402.aigregator.com/openapi.json>.
