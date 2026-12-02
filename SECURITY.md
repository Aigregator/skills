# Security policy

## Reporting a vulnerability

Email **[admin@aigregator.com](mailto:admin@aigregator.com)** with `SECURITY` in the subject, or open
a private report through GitHub's **Report a vulnerability** button on this repository's Security
tab.

Please do not open a public issue for a security problem.

Tell us what you found, how to reproduce it, and what an attacker could do with it. A proof of
concept helps. If you need to send something sensitive, say so and we will arrange an encrypted
channel.

We aim to acknowledge a report within 3 working days and to tell you our assessment within 10.
Aigregator is a small service run by one person, so we will be honest about timelines rather than
optimistic.

There is no bug bounty. We will credit you in [CHANGELOG.md](CHANGELOG.md) when a fix ships, unless
you ask us not to.

## Scope

In scope:

- `x402.aigregator.com` and everything under it, including the MCP server and the `/v1` REST API
- `aigregator.com` and everything under it
- The x402 payment flow: requirement generation, settlement handling, and anything that would let a
  caller reach a paid endpoint without paying, or be charged twice for one call
- This repository's contents

Out of scope:

- The AI tools listed in the directory, and their websites. They belong to other people — report
  problems to them
- Anything about a listed tool's own security posture. A listing is not an endorsement
- Reports produced only by an automated scanner, with no demonstrated impact
- Missing security headers, missing SPF or DMARC, or TLS configuration with no working attack behind
  it
- Denial of service, volumetric testing, and anything that degrades the service for other callers
- Social engineering of anyone involved with Aigregator

## Testing rules

The MCP server and the free REST endpoints are open, so test them freely within the rules above. For
the paid endpoints, test with your own funds on your own wallet. Do not attempt to reach paid data
without paying except as a deliberate, minimal proof of concept — and if one works, stop, do not
bulk-extract, and tell us.

If you gain access to data that is not yours, stop, do not save it, and tell us what you saw.

Research that follows this policy is welcome and we will not pursue you for it.

## What we already do

- No accounts, no API keys and no stored credentials on the public API. There is no key to leak,
  because payment is the access control
- The paid REST routes are gated by middleware mounted before the handlers; the free advisor route
  lives on a separate router outside `/v1/*` precisely so it cannot bypass that gate by ordering
- Payments settle through an external facilitator on Base mainnet. We never take custody of a
  caller's funds and never ask for a private key
- Free discovery endpoints return `{slug, name, aigregator_url}` only, so an unpaid caller cannot
  enumerate profile data through search
- CORS is open by design on a read-only public API. There is no cookie, session or bearer token for
  a cross-origin request to steal
