# Aigregator

A directory of 5,000+ AI tools — pricing, features, pros and cons, ratings, alternatives and use
cases — built for agents to query.

This repository is the public integration surface. The service runs at
[aigregator.com](https://aigregator.com) and its API at `x402.aigregator.com`; the source is private.

| File | What it is |
| --- | --- |
| [skills/aigregator](skills/aigregator/SKILL.md) | A Claude Code skill, so a coding agent knows when to call us |
| [api.md](api.md) | The API reference. The only document an integration should rely on |
| [openapi.yaml](openapi.yaml) | The REST contract as OpenAPI 3.1, for tooling and generated clients |
| [CHANGELOG.md](CHANGELOG.md) | Every change to the public API, newest first |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability |

## Install the skill

```bash
claude plugin marketplace add Aigregator/skills
```

Then `/plugin install aigregator`. Or, without Claude Code:

```bash
npx skills add Aigregator/skills
```

## Connect the MCP server

```bash
claude mcp add --transport http aigregator https://x402.aigregator.com/mcp
```

No API key, no account, no wallet. Every MCP tool is free.

## The five tools

- **`search_tools`** — find candidate slugs. Returns `{slug, name, aigregator_url}` only, so it is a
  cheap existence check rather than an answer.
- **`get_tool`** — the full profile for one slug.
- **`compare_tools`** — 2 to 5 tools side by side in one call.
- **`recommend_tools`** — describe a job in plain language, get a ranked and explained shortlist.
- **`list_categories`** — the taxonomy.

## Free where it matters

Everything on MCP is free. The REST API under `/v1/*` charges USDC per call via
[x402](https://www.x402.org) for full profiles ($0.001), comparisons ($0.01) and recommendations
($0.05), with search and the taxonomy free. That exists for clients that cannot speak MCP — not as
the preferred path.

There are no accounts and no API keys on either surface. Payment, where it applies, is the access
control.

## Nothing in a recommendation is invented

`recommend_tools` retrieves candidates with deterministic embedding search, then ranks them with
typed judgments rather than generated text. `price` and `url` are copied from the catalogue and the
`why` line is composed from structured answers. There is no step where a model writes a fact, so
there is nothing to hallucinate and nothing to parse.

## Licence

Code and examples: [MIT](LICENSE). Documentation: [CC BY 4.0](LICENSE-DOCS). The catalogue data
itself is served under the API's own terms, not this repository's.
