---
title: OAuth for an MCP server
group: ai-ops
reviewed: 2026-12-07
---

# OAuth for an MCP server

A hosted assistant app reaches a product's MCP server only through OAuth 2.1, and the server
is then also an authorization server. Its failures are quiet: a refused key closes the endpoint
behind a misleading error, a token issued twice keeps a cut connection alive, and an anonymous
caller can fill the journal.

## When it matters

- When content must be edited from a hosted assistant app, not only from a terminal.
- Before the first production token is issued.

## Decide

1. **Which clients.** Registered in code, or dynamic registration open to anyone.
2. **What a token proves.** An identity only, with rights re-read on every call, or a scope.
3. **How a connection is cut.** Deleting a grant in the admin, at once or at token expiry.
4. **What is journaled.** Consent, issue, refresh, refusal, revocation: and which refusals.

## Options

| Option | Gives | Costs | Choose it when |
| --- | --- | --- | --- |
| API keys only | No authorization server | No hosted apps | Only local tools connect |
| Own OAuth module, clients in code | Consent, revocation, no third party | Of the order of 1,500 lines with tests | Hosted apps, one owner or a small team |
| External identity provider | Less security code | A vendor, its claims mapped to rights | The product already signs in through one |

## Default

An own module, pure and tested without a database, as on the reference site (see Sources):

- Clients registered in code (no dynamic registration).
- PKCE S256 only: the client proves it started the flow.
- A 60-second code, stored hashed, single-use by a unique constraint.
- Signed one-hour access tokens, `typ`, issuer, audience and algorithm checked. The issuer
  comes from configuration, never from the `Host` header.
- Refresh tokens rotated so that reusing one revokes its whole lineage.
- A consent screen that checks the session itself.
- A grant re-read on every call, so deleting a connection in the admin cuts it at once.
- Every variable valid, or the endpoint answers 503 and the app starts as before.

A strict admin cookie (`SameSite=Strict`) keeps the consent screen out of a foreign frame; its
cost is a sign-in for a user arriving from the assistant app. Loosening it to `Lax` needs
`frame-ancestors 'none'` on the consent screen.

## Traps

- **A key the server refused looked like a 404.** A signing key exported by WebCrypto carries
  `key_ops: ["sign"]`; the public half, made by dropping `d` alone, kept it, and its import for
  `verify` failed. The endpoint stayed closed (503) in production, and the hosted app, finding
  no discovery document, fell back to `/authorize` and showed a 404. Import only `kty`, `crv`,
  `x`, `y` (and `d`), and log why the endpoint is closed, never a value.
- **Two refreshes at once.** A review found that a read-then-write rotation let two exchanges
  of one refresh token both win, leaving a lineage alive after a reuse. Rotate by a
  compare-and-set on the presented hash; the loser counts as a reuse. The cost: a client that
  retries after a lost answer loses its connection.
- **An append-only journal anyone can fill.** At the token endpoint, journaling a guessed code
  or refresh token lets an anonymous caller grow the table. Journal there only refusals that
  name something issued; refused tool calls, made with a valid token, are still journaled.

## Hold it with a check

- OAuth tests: code replay, refresh reuse, two refreshes at once, revocation in flight, an
  invalid request shown without a redirect, a signing key as WebCrypto exports it.
- Each token check (`typ`, issuer, audience, clock, algorithm) removed in turn turns a test red.
- The endpoint answers 503 when switched off and 401 without a token, with the
  `WWW-Authenticate` challenge.

## Sources

- Experience: a public single-app site on the Payload plugin with OAuth, and a demonstration
  platform with its own MCP server on Payload 3 (2026).
- The reference site is public; its `src/domain/mcp-oauth/` and `docs/adr/` hold the module
  described above. <https://github.com/ycoumesgau/yoann-coumes-gauchet>
- OAuth 2.1 with PKCE; RFC 8414 (authorization server metadata); RFC 9728 (protected resource
  metadata and the `WWW-Authenticate` challenge); RFC 9700 (refresh token rotation).
