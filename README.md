# zfb-example-json-api

## SSR Contract

This example is a compact SSR/API starter for zfb on Cloudflare Workers Static Assets.

- API routes must opt out of build-time rendering with the literal export `export const prerender = false;`. zfb detects that exact AST shape at build time.
- `getCloudflareContext<Env>()` returns `{ env, request, ctx }` inside the emitted Worker request. It throws outside a Worker request scope. The generic `Env` is still useful even when this example has no bindings.
- `zfb dev` routes `prerender = false` code through the SSR path, but it does not provision Worker bindings. This example's API handlers read `request` from the Cloudflare adapter context, so endpoint checks belong in `pnpm build` plus `pnpm preview` .
- `not_found_handling = "404-page"` keeps unresolved asset paths on the styled static 404 path while preserving deliberate API 404 responses when they use `application/json`. A bare `text/plain` 404 can look like the framework default and yield to the styled page.
- No Cloudflare resources need provisioning. The `cloudflare.config.ts` only declares the static assets binding used by the adapter wrapper.

## What It Shows

- `/api/items` filters the demo data with `q` and paginates with `page` and `per`.
- `/api/search` builds a module-scope MiniSearch index lazily and returns `indexBuiltAt` plus `indexBuildCount`, so repeated warm-isolate requests can observe index reuse.
- `/` is a static page with one [zudo-react](https://github.com/Takazudo/zudo-front-builder) island (`components/item-browser.tsx`) that fetches both JSON endpoints.

## Toolchain

Install Node.js 26.13.1 and pnpm 12.26.0 with [mise](https://mise.jdx.dev/) (`mise.toml`). `engines.node` is `>=26.13.1` and `packageManager` is `pnpm@12.26.0`.

```sh
mise install
pnpm install
```

## zfb 10 Notes

This example runs on zfb 10.0.1 (`@takazudo/zfb`, `@takazudo/zfb-runtime` and `@takazudo/zfb-adapter-cloudflare` pinned to the same exact version). zfb 10 writes static output under decoded UTF-8 paths; this demo's routes are ASCII, so `dist/` names stay the same as in zfb 9.

- JSX compiles against the owned runtime (`jsxImportSource: "@takazudo/zfb/zudo-react"`) with HTML attribute spellings (`class`, `charset`) and native `on:event` listeners.
- The island's setup runs once. State lives in signals; `computed` drives the metrics, page label, disabled buttons and `aria-busy`; `For` renders the keyed result lists, and each card reads its fields through the item signal so a same-key replacement updates in place. The load effect reads `query`, `page` and the refresh token before starting the two fetches, aborts the previous request when it reruns, and ignores late responses.
- All styling is authored CSS in `styles/global.css`. `wind` supplies only the `owned-v1` reset (the 2.x Tailwind import used to supply preflight); no utility classes are used. `wind.authoredClasses` reserves `item-card__meta` and `text-link`, which wind would otherwise validate as utilities.

## Run Locally

```sh
mise install
pnpm install
pnpm dev
pnpm build
pnpm preview
```

Use `pnpm dev` for the static shell and component iteration. Use `pnpm preview` after `pnpm build` for Worker-shaped API behavior.

## Endpoint Checks

After `pnpm build`, start the local Worker with `pnpm preview` (port 4321 by default).

```sh
curl 'http://localhost:4321/api/items?q=review&page=1&per=5'
curl 'http://localhost:4321/api/search?q=onboarding'
curl -i -X OPTIONS 'http://localhost:4321/api/items'
curl -i -X POST 'http://localhost:4321/api/items'
```

Run the search request twice against the same local Worker process. `indexBuiltAt` should stay stable while the isolate stays warm.

## Deploy

```sh
pnpm build
pnpm package:cloudflare
pnpm exec cf deploy --prebuilt --mode production
```

Production serves on the custom domain
<https://zfb-example-json-api.zudolab.dev>, declared as a
dashboard-managed custom domain — Cloudflare manages its
DNS record and TLS certificate. The worker also stays reachable on
<https://zfb-example-json-api.takazudo.workers.dev> (`workersDev: true`).

There are no D1, KV, R2, secret, or queue bindings to create.

Verify a deploy against the live domain with the committed smoke test, which
checks the static shell and both JSON endpoints:

```sh
pnpm smoke                                    # the custom domain
pnpm smoke https://zfb-example-json-api.takazudo.workers.dev   # any other host
```

## Continuous deployment (GitHub Actions)

Pull requests run build and Worker checks without production credentials.
On `main`, the Deploy workflow uses the existing repository credentials,
uploads the build artifact and smoke-tests the canonical hostname. See the
[Cloudflare setup guide](docs/cloudflare-setup.md).
