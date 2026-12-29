# Changelog

Every change to the public Aigregator API, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## How we version

The REST API is `v1`. A breaking change gets a new path prefix, not a silent edit — `/v1` will keep
behaving the way this repository describes for as long as anyone is calling it. Additive changes (a
new field on a profile, a new endpoint, a new filter) ship without notice, so parse defensively:
ignore fields you do not recognise rather than failing on them.

The MCP server is versioned with the service, not separately. Tools are only ever added; a tool that
existed keeps its name and its argument shape.

## [Unreleased]

### Added

- Tool profiles can carry `pricing.status`, `pricing.plans[].price_yearly`, `pricing_history` and
  `sources`. They appear when a tool is refreshed, so most profiles do not have them yet.
- The advisor's price line uses the tool's own currency and says when a price is not known.
- `aigregator_url` on every tool in search, category, profile, compare and advisor answers (REST
  and MCP): the tool's page on aigregator.com. Link it when you name the tool to a person.
- `GET /openapi.json` on `x402.aigregator.com`: this repository's `openapi.yaml`, served as JSON.
- `GET /mcp/server-card` on `x402.aigregator.com`: a draft MCP server card for discovery.
- MCP `initialize` now returns `instructions` that describe the tools and ask agents to link
  `aigregator_url`.
- Every MCP tool declares an `outputSchema` and returns `structuredContent`. The text content is
  unchanged. `list_categories` and `compare_tools` return arrays as text, so their structured
  content wraps the array: `{categories: [...]}` and `{tools: [...]}`.
- The OpenAPI spec states the versioning policy in `info.description`.
- The server card at `/.well-known/mcp/server-card.json` also carries the standard top-level
  fields (`name`, `title`, `description`, `version`, `icons`, `remotes`); `/.well-known/mcp.json`
  carries `icons`.

### Changed

- The tool count in every description now reads `4,000+` instead of `5,000+`. Dead tools are removed
  from the catalogue every week, so it is smaller than it was. No route or response shape changed.

## [1.0.0] - 2026-09-22

First public release of the integration surface. The API has been live at `x402.aigregator.com`
since 2026-05.

### Added

- `skills/aigregator` — a Claude Code skill covering the MCP server and the REST fallback
- `api.md` — the full contract: the five MCP tools, seven REST endpoints, the x402 payment flow,
  errors and conventions
- `openapi.yaml` — the REST contract as OpenAPI 3.1
- `.claude-plugin/` and `skills.sh.json`, so the skill installs from the plugin marketplace and
  groups correctly on skills.sh
- `SECURITY.md` and this changelog

### Fixed

Three problems found while writing this reference, all fixed in the API on the same day.

- **`GET /v1/search?pricing_type=...` silently returned everything.** The parameter counted toward
  the "at least one filter" requirement and was echoed back in `filters`, but was never applied — so
  `?pricing_type=free` returned all 5,053 tools instead of the 327 that are free. It now filters
  properly where the index carries pricing data, and answers `400` naming `has_free_plan` where it
  does not. It never returns an unfiltered result again.
- **The documented values were wrong.** The parameter was described in the source as
  `free` / `freemium` / `paid`. The catalogue actually stores `subscription`, `freemium`, `free`,
  `one-time` and `usage-based`, plus a small tail.
- **`recommend_tools` advertised "~24s".** It answers in about two seconds. A latency claim in an
  MCP tool description is what a calling model budgets against, so a 15x overstatement was
  discouraging the calls it describes.
- **A hard-coded `5,336+` tool count** appeared in ten places across the MCP descriptions, the
  server descriptors, `/health` and `llms.txt`. The real figure is 5,053, so those strings now read
  `5,000+` — a floor that stays true as the catalogue moves.
