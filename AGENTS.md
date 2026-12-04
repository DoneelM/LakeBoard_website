# LakeDash website

This is the static public showcase, separate from the LakeDash application repository.

- Source: `src/`. Build: `npm run build`. Preview: `npm run dev` after a build.
- No package dependencies. Node 22+. Keep assets local and project-relative (`./`, `../`); `404.html` alone uses root paths (`/assets/…`) because it is served at any depth.
- `src/vendor/scrollcraft.*` is upstream code; do not alter it for site-specific choreography. Use `app.js` and `styles.css`.
- Preserve actual screenshot evidence, privacy cropping and truthful claims. Never invent customer quotes, cost savings or native-mobile support.
- `src/features/` summarises the LakeDash repository. Check each claim, field name and command against its docs and `docs/decisions/` before changing it, and keep every feature card paired with its `how-it-works` section. Run `npm run sync:update` only after the pages reflect the listed decision records; never just to turn the LakeDash sync check green.
- Distinguish Genie One MCP authoring from optional runtime curated Genie Agents. The metric-view migration diagram is a pilot pattern, not an automatic semantic converter.
- Verify `npm run check`, rebuild, then inspect desktop, mobile and reduced-motion in a real browser. Test gallery, screenshot dialog, keyboard focus, copy action and anchor links.
- A Cloudflare Worker (static assets only, Workers Builds) builds and publishes `main` to https://lakedash.dev: build `npm run check && npm test && npm run build` (Node from `.nvmrc`), then `npx wrangler deploy`, which uploads `dist/` as `wrangler.jsonc` describes. GitHub Actions only checks. Use a feature branch and pull request for subsequent changes.
- Scroll story rationale and evidence live under `scrollcraft/builds/lakedash/`.
