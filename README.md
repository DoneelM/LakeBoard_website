# LakeDash showcase

A scroll-driven product tour for [LakeDash](https://github.com/DoneelM/LakeDash): many dashboard folders sharing a Databricks App, with separate department portals when useful.

**[Visit the website](https://lakedash.dev/)**

The showcase uses actual dashboard screenshots, an assembly interaction explaining the shared host, a six-view gallery, a sourced 50-dashboard cost model with 24/7 and business-hours comparisons, query-identity and cache governance detail, refresh and mobile evidence, and an inspectable authoring contract. It is a static site; it does not connect to a Databricks workspace or expose account details.

## Features pages

`/features/` lists every LakeDash feature in plain language, grouped
into Build, Govern, Serve data and Run and deliver, with a status (built in, opt-in,
you set it up, in progress) and a list of what LakeDash doesn't do. Each card drills
through to its section on `/features/how-it-works/`: the mechanism,
the configuration and commands, the limits and the decision record behind it. Both
pages are static HTML. `npm run check` fails if a card and a technical section stop
matching one to one.

### Keeping them in sync with LakeDash

The **LakeDash sync** workflow (`.github/workflows/lakedash-sync.yml`) runs on
every pull request, on pushes to `main` and once a day. It compares a fingerprint
of every LakeDash decision record with `docs/lakedash-decisions.json`, the set
the features pages were last checked against. A new, edited or removed record turns
it red and lists the records, so stale claims surface even when nobody edits this
site. It never blocks a deploy.

When it goes red: read the listed records, update `src/features/`, then run
`npm run sync:update` and commit `docs/lakedash-decisions.json` with the changes.
`npm run sync:check` runs the same comparison locally.

## Agent mode

Use the Human / Agent control in the site header to open the Markdown brief. The
Agent page can be shared directly at `/agent/`, and its raw
Markdown is available as `agent/lakedash.md`. Both outputs are generated from
`scripts/agent-context.mjs` during the build. Its example costs come from the
same model as the calculator.

## Local development

Node 22 or later. No dependencies or API keys.

```sh
npm run check
npm test
npm run build
npm run dev
```

Open the printed URL (the site is served from the root, as on lakedash.dev). After editing `src/`, rebuild and refresh.

### Lighthouse CI

Pull requests run Lighthouse (mobile and desktop, median of 3 runs) against the built home, agent, features and how-it-works pages. It fails below 0.8 performance, 0.95 accessibility, best practices or SEO, or above 0.1 cumulative layout shift, and warns when largest contentful paint passes 4.5 s. The budgets sit just under local measurements (Lighthouse 13.6): mobile performance 89–91 on the home page and 99–100 elsewhere, desktop 100, accessibility 97–100, best practices and SEO 100, layout shift ≤0.001, mobile home LCP 3.5 s. On pull requests, the workflow uploads the `.lighthouseci` reports as the `lighthouse-mobile` and `lighthouse-desktop` artifacts and keeps them for 7 days. To run it locally (needs Chrome), run `npm run build` then `npx @lhci/cli@0.16.1 autorun`; add `--collect.settings.preset=desktop` for desktop.

## Publication

The site is published at **https://lakedash.dev** by a Cloudflare Worker that serves static assets only (Workers Builds, connected to this repository). On each push to `main` it runs `npm run check && npm test && npm run build` (Node 22 from `.nvmrc`), so a commit that fails the checks never goes live, then `npx wrangler deploy`, which uploads `dist/` as `wrangler.jsonc` describes (unknown paths get `404.html` with a 404 status). Pushes to other branches (pull requests) run the same build, then `npx wrangler preview`, which publishes a preview URL instead of the live site. `.github/workflows/checks.yml` checks, tests and builds every pull request and push; it does not deploy. `src/_headers` makes Cloudflare send the security headers (CSP, `frame-ancestors 'none'`, `X-Content-Type-Options`, `Referrer-Policy`) as real HTTP headers. Subsequent updates should use a feature branch and pull request.

All asset paths are relative, except `404.html`, which uses root paths (`/assets/…`) because it is served at any depth. Every page carries a strict meta Content-Security-Policy (no inline script or style), so the no-JavaScript fallback styles live in `src/noscript.css`. There is no framework, dependency install, external font service, analytics or backend. Fonts are self-hosted. The dark/cyan visual identity follows the creator’s [aiagents.nz](https://aiagents.nz/) portfolio. The public site publishes `dist/`, built from `src/` and the generated Agent brief.

## Design and verification

Built with the [Scroll Craft](https://github.com/nateherkai/scroll-craft) runtime, copied unchanged into `src/vendor/`. Page-specific choreography lives in `src/app.js` and `src/styles.css`.

- [Creative brief and scroll score](scrollcraft/builds/lakedash/BRIEF.md)
- [Verification notes](scrollcraft/builds/lakedash/VERIFICATION.md)
- [Cost model, pricing sources and governance detail](docs/COSTS_AND_GOVERNANCE.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

Mobile and reduced-motion layouts show the same content in normal flow. A footer control also lets visitors reduce motion. Without JavaScript, the site keeps its reading order, direct image links and GitHub links.

License: Apache 2.0, except the separately licensed MIT Scroll Craft runtime.
