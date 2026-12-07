# AGENTS.md: SolvaPay docs

A Mintlify site: MDX pages with YAML frontmatter, navigation in `docs.json`. Preview with
`mint dev` (`npm i -g mint`, or prefix with `npx`). Before a PR, run `mint validate` and
`mint broken-links`; CI fails on either. `.mintignore` keeps `internal/`, `migration/` and
drafts unpublished.

## Synced content: never edit by hand

- `sdks/typescript/**`, `sdks/python/**`, `sdks/go/**` come from the `solvapay-sdk` repo
  (`docs/`, `python/docs/`, `go/docs/`). Fix them there, then run
  `npx --yes tsx scripts/sync-sdk-docs.ts` here (`--dry-run` first; `SDK_REPO_DIR` if the
  checkout isn't `../solvapay-sdk`).
- `api-reference/openapi.json` comes from the platform's `/v1/sdk/*` routes. Fix the platform,
  then run `npx --yes tsx scripts/sync-backend-openapi.ts` with the platform running locally
  (`npm run dev` there): there is no public spec URL. Its default sources are the local
  services; `BACKEND_OPENAPI_URLS` overrides them. See `API_REFERENCE_OWNERSHIP.md`.
- After a sync, run the two `mint` checks and list what changed in the PR.

## Terminology

These terms are in use across the site, and older pages still carry the words they replace.

- **SolvaPay Console** for the web app, not "admin panel" or "dashboard".
- **product** for the monetized offering, **plan** for a pricing tier, **purchase** for a
  completed checkout, **checkout** for one in progress.
- **Managed MCP** for the no-code MCP path (body shorthand: "the managed path"). Never "MCP Pay"
  or "Hosted MCP": retired names (platform ADR 0007).
- **MCP Server**, capitalized, is SolvaPay's own MCP server product (`mcp-server/`). A
  merchant's server is an "MCP server".
- **TypeScript SDK** (`@solvapay/*`), **Python SDK** (`solvapay` on PyPI), **Go SDK**
  (`github.com/solvapay/solvapay-sdk/go`).
- **agent payments** for paid calls by SolvaPay agents; mark those pages preview.
- **sandbox** and **production**, not "test mode" / "live mode".
- **usage** is the umbrella noun. Count in the meter's noun ("1,000 requests included"; the
  default meter is `requests`), not "units", "quota", "consumption", or "calls" unless the
  meter's unit is calls. Wire identifiers stay as they are.
- **included**: the per-cycle plan cap (`LimitOption.cap`). **free allowance**: the
  code-declared cap on `registerFree`. **overage**: usage beyond included.
- **credits**: the prepaid wallet only (100 credits = 1 USD cent). **top up** / **top-up**: a
  one-off add. **auto-recharge**: the automatic setting, not "automatic top-up".
- **usage event**: one recorded data point (the path stays `POST /v1/sdk/meter-events`).
- `LimitResponse.remaining` is what is left of included (`-1` = unlimited), or of the free
  allowance when the request named a `free-*` meter. `remainingUnits` is how many metered
  items the credit balance still covers. Don't conflate them.

## Style

- Second person, sentence-case headings, task-oriented headings ("Create a product").
- Internal links are root-relative with no file extension.
- API and SDK pages open with one minimal working example.
- No marketing words ("powerful", "seamless", "robust").

## Scope

Don't document internal admin tooling, support runbooks, private or undocumented endpoints,
unapproved experimental features, or security-sensitive internals (secrets, infrastructure,
tokens).

## Commits and PRs

Branch off `dev`, PRs into `dev`; `dev` goes to `main` in release PRs. Link Linear with
`Ref: DEV-NNN`, never `Closes`. No agent or tool attribution (`Co-Authored-By`, "Generated
with …" or other footers) in commits or PR bodies.
