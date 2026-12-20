# Cloudflare setup

Canonical production URL: <https://zfb-example-json-api.zudolab.dev/>. The old
`zfb-example-json-api.takazudomodular.com` hostname remains a compatibility alias.
The Cloudflare dashboard attaches both to the **existing** `zfb-example-json-api` Worker. The CLI configuration deliberately leaves the domain list unset, so production and preview builds do not reconcile dashboard-managed custom domains. The existing workers.dev endpoint and version previews remain
enabled.

No additional Cloudflare resources or Worker secrets are required. The generated Worker handles the JSON endpoints and ASSETS serves the static shell.

## Credentials and deployment

The existing GitHub Actions deployment uses `CLOUDFLARE_API_TOKEN` and
`CLOUDFLARE_ACCOUNT_ID`. Use an account-scoped deploy token with Workers
Scripts edit access and Account Settings read access. Alias changes are made separately in the dashboard.
These GitHub Actions secrets are separate from any Worker runtime secret.

```sh
mise install
pnpm install --frozen-lockfile
pnpm build
pnpm package:cloudflare
pnpm check:worker
```

`check:worker` validates the resulting Build Output without credentials or
writes to Cloudflare. After a reviewed main update, the Deploy workflow uses
`cf deploy --prebuilt --mode production` and verifies the canonical hostname.
For authorized manual operations, the equivalent uses the same built artifact
and mode. Keep the old host during rollout; do not create a second Worker.

## Verify

DNS and certificates can lag a fresh custom-domain attachment. A green build
does not prove either hostname is live: check Deploy and the strict smoke step
and verify the canonical and legacy URLs separately.

```sh
pnpm smoke https://zfb-example-json-api.zudolab.dev
```
