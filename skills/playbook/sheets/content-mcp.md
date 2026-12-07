---
title: A content MCP for every product
group: ai-ops
reviewed: 2026-12-07
---

# A content MCP for every product

Pages, interface texts, e-mail templates and media change far more often than code. If only a
commit changes them, every wording fix costs a branch, a review and a deploy. An MCP server (Model Context Protocol, the
standard through which an assistant calls a product's tools) lets the owner edit content from
an assistant. Left open by default, the same server can publish, overwrite or delete anything.

## When it matters

- At kickoff, when choosing where content lives.
- When a text change starts to need a migration or a pull request.
- Before any MCP tool can write to production.

## Decide

1. **What is exposed.** A closed list, declared next to each entity (its purpose, `none`,
   `read` or `write`, and which write operations). Users, keys and grants are never exposed.
2. **What a write does.** Reads everywhere. Writes land as drafts; publishing is a separate,
   explicit act. A collection without versions may take live writes if the journal keeps
   before and after, in the write's own transaction.
3. **How deletion works.** A tool moves a document to the trash or files a request; a person
   confirms it in the admin, within a time limit. Never a direct delete tool.
4. **How keys are scoped.** One role per key, `read` or `write`; an unknown role reads. No
   per-entity checkboxes: the closed list already says what each entity allows.
5. **How clients authenticate.** API keys suffice for local tools such as Claude Code. Hosted
   assistant apps need OAuth 2.1.
6. **What is recorded, and how it is switched off.** An append-only journal of every call; a
   kill switch for the endpoint.

## Options

| Option | Gives | Costs | Choose it when |
| --- | --- | --- | --- |
| No MCP; content in the repository | Nothing to secure | Every edit is a commit; texts creep into migrations | A product with no editable content |
| Framework plugin, API key | Little code; works from local tools | No hosted apps; the plugin's defaults must be overridden | Content is edited only from a terminal |
| Framework plugin + own OAuth 2.1 server | Every assistant surface, with consent and revocation | Of the order of 1,500 lines of security code and tests (a review's estimate, not a count) | The owner edits from hosted assistant apps |
| Fully custom server | Narrow tools that carry domain guards | Every tool written and tested by hand | The plugin cannot express a needed guard |

## Default

On Payload, reuse the MCP plugin and OAuth setup of the reference site (see Sources): the
plugin for the tools, an authorization callback that checks the token and filters tools by
the closed list, and a pure OAuth module. It holds clients registered in code, PKCE S256 only,
a 60-second code stored hashed and single-use by a unique constraint, signed one-hour access
tokens, refresh tokens rotated so reusing one revokes its lineage, a consent screen that
checks the session itself, and a grant re-read on every call, so deleting a connection in the
admin cuts it at once. The issuer comes from configuration, never from the
`Host` header. On another stack, start with API keys; the OAuth server is an option to add when
hosted assistant apps need it. On any stack, deletion is possible only as a request that a
person confirms outside the MCP; there is never a direct delete tool.

Behind the closed list, a second lock in the access rules: the user and grant collections
refuse any MCP caller. Write guards live on the collections and act only on MCP requests.
Journal refused and failed calls too, input cut to 2 KB, no secret. A write that changes a
price needs the owner's quoted confirmation.

The limit: the reference setup is single-tenant and leans on internal imports of a beta
plugin (Payload 4). On Payload 3, the plugin's tools are generic (update by `where`, delete)
and it needs an API-key collection: keep the OAuth module and write a few narrow tools on the
local API. A multi-tenant product adds tenant checks to every tool.

## Traps

- **The plugin exposes everything.** Payload's MCP plugin builds tools for every collection,
  its own included, unless each is turned off; its `draft` flag defaults to `false`, so an edit
  went straight to the published row. Filter by the closed list and force drafts.
- **A partial write erased content.** The page tool took the block list it received as the
  whole list: an update sending one block erased the other seven in production. Give blocks
  their own tool that changes one block and writes the rest back.
- **The journal missed failures.** The plugin's after-call hook runs only for a handler that
  returns, so thrown and refused calls escaped the journal until a hostile review found it.
  Wrap each tool so every outcome is written.
- **Content arrived through migrations.** On one production project 96 of 195 migrations only
  seeded text and 3,048 keys could not be edited in the admin. A key is born in code, in a
  catalogue synced idempotently; its value is data.
- **A missing tool becomes a workaround.** Add it, with its test, in its own change.
- **A held request is not a saturated pooler.** With `tools.listChanged: true` (the SDK's
  default), `subscriptions/listen` ran to the 300-second limit and reopened: 5,524 timeouts in
  seven days, with no database connection held. Announce `false`. The pooler's 200-client
  limit, hit the same weeks, came from a crawler, one `pg` pool per instance and uncached
  public pages.
- **A key the server refused looked like a 404.** A signing key exported by WebCrypto
  carries `key_ops: ["sign"]` and `ext`; dropping only `d` left them on the public half, whose
  import for `verify` failed. The endpoint stayed closed (503); the hosted app, finding no
  discovery document, fell back to `/authorize`: a 404. Import only `kty`, `crv`,
  `x`, `y` (and `d`), and log why the endpoint is closed, never a value.
- **Two refreshes at once.** Read-then-write rotation let two exchanges of one token both
  win. Compare-and-set on the presented hash; the loser is a reuse.
- **An append-only journal anyone can fill.** Journaling a guessed code or refresh token lets
  an anonymous caller grow the table. Journal only refusals that name something issued.
- **A strict cookie asks for a sign-in.** With `SameSite=Strict`, a user coming from the
  assistant app signs in again before consenting.
- **Writes without a prompt grow unnoticed.** One owner let sessions fix wording in
  production without asking; no test read that list. Pin it.

## Hold it with a check

- At config build: every entity declares its MCP intent, or the build fails with a block to
  copy and fill.
- A test that lists the exposed tools and compares them with the declared intents.
- Database tests: an MCP write stays a draft; a deletion request cannot be confirmed through
  the MCP; confirmation deletes only a document still in the trash; a refused call is
  journaled; the endpoint answers 503 when switched off and 401 without a token.
- OAuth tests: code replay, refresh reuse, two refreshes at once, revocation in flight,
  invalid request shown without a redirect, and a signing key as WebCrypto exports it.
- A test that pins the list of MCP tools an agent may call without a prompt: adding one is a
  reviewed change.

## Sources

- Experience: a production multi-tenant SaaS with its own MCP and OAuth server, a consumer
  platform with plugin write guards and API keys, a public single-app site on the Payload
  plugin with OAuth, and a demonstration platform with its own tools on Payload 3 (2026).
- The reference site is public; its `src/mcp/`, `src/domain/mcp-oauth/` and `docs/adr/` hold
  the setup described above. <https://github.com/ycoumesgau/yoann-coumes-gauchet>
- OAuth 2.1 with PKCE; RFC 8414 (authorization server metadata); RFC 9728 (protected resource
  metadata and the `WWW-Authenticate` challenge); RFC 9700 (refresh token rotation).
