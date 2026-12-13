# wardley-map-renderer

`@formicoidea/wardley-map-renderer` turns Wardley Map JSON into SVG, PNG or
self-contained HTML. Keep the rendering API usable directly from Node. The
local editor server belongs in `scripts/`, outside the published API.

## Where to make a change

- Start with `src/index.ts` for public exports and `src/schema.ts` for map
  validation. Preserve existing map inputs and return types.
- For a drawing issue, follow `src/render-orchestrator.ts` into `src/render/`.
  Fix the relevant layer or shared geometry and check the same map in the
  affected formats. Avoid a second rendering path for the browser.
- For editor changes, see `src/render-html.ts` and `src/interactive/`. Keep
  static HTML script-free. Validate untrusted edits with `DiffOpSchema`
  before applying them.

## Local checks and delivery

Use `pnpm install --frozen-lockfile`, then `pnpm typecheck`, `pnpm test`
and `pnpm build`. The build bundles the editor before compiling TypeScript.
For a rendering regression, add a small map that reproduces it and inspect
the output before accepting any new reference image.

Open a focused PR against `main`. Flag changes to the public API, map schema
or edit format for review. Follow `PUBLISHING.md` for a requested release.
