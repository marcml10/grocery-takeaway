# Deployment preparation

This workspace contains four independent Git repositories. The current dependency layout requires this sibling-folder structure at install and build time:

```text
workspace/
├── grocery-shared-contracts/
├── grocery-api/
├── grocery-customer-web/
└── grocery-store-admin/
```

The API and both web apps depend on `@marcml10/shared-contracts` via `file:../grocery-shared-contracts`. Build the shared package before running `npm ci` in a dependent repo, because the package exports compiled files under `dist/`:

```sh
cd grocery-shared-contracts && npm ci && npm run build
cd ../grocery-api && npm ci && npm run typecheck && npm run lint && npm test && npm run build
cd ../grocery-customer-web && npm ci && npm run typecheck && npm run lint && npm test && npm run build
cd ../grocery-store-admin && npm ci && npm run typecheck && npm run lint && npm test && npm run build
```

Each repository has a GitHub Actions workflow that runs its checks on pushes and pull requests. App workflows also check out the shared contracts repo and build it first. The sibling repo must be publicly readable to GitHub Actions, or the workflows need a read-only credential that can access all four repos.

## Runtime and web configuration

- Run the API on a Node.js 22 runtime with a persistent MongoDB replica set. Set `NODE_ENV=production`, the required server variables from `grocery-api/.env.example`, and all private values through the hosting secret store. Use exact production web origins in `CORS_ORIGINS`.
- Configure Supabase customer email auth, and set the matching project URL and public anon key in the API and customer web build. Set Supabase redirect URLs to the customer web origin.
- Serve each frontend's `dist/` output as a static site and route unknown paths to `/index.html`. Set `VITE_API_URL` to the API URL ending in `/api` and `VITE_SOCKET_URL` to the API origin before building.
- Keep customer web and admin web on separate production origins if that suits the deployment; both origins must appear in API `CORS_ORIGINS`.
- Payments are recorded by staff at pickup using cash, UPI, or card. No online payment provider is configured.
- Run `npm run seed` only when staff accounts are intentionally being provisioned. Set real `SEED_*_EMAIL` values and unique `SEED_*_PASSWORD` values (minimum 16 characters) first; the script has no default passwords. Existing records are left unchanged by rerunning it. Run `npm run seed:catalog` only when initializing or deliberately updating catalog records.

The project is prepared for CI and provider-neutral builds. A deployment workflow needs a hosting target and its credentials; no target or deployment credentials are configured here.
