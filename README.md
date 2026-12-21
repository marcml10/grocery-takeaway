# Grocery Takeaway

A full-stack grocery ordering application for customers and store staff. Customers browse a live catalog, place orders, and follow order progress. Staff sign in to a separate admin portal, manage products and stock, and process the incoming order queue. New orders are queued in placement order; customers do not choose pickup slots.

The workspace is split into four independently versioned Git repositories. The API and both web apps use shared TypeScript contracts so request and response shapes stay consistent.

## Features

### Customer storefront

- Customer registration and sign-in using Supabase email authentication.
- Product catalog with category browsing, availability, and stock-aware ordering.
- Cart with quantity editing and an order summary.
- Order placement and order history/detail views.
- Live order status updates over Socket.IO.
- Staff-recorded cash, UPI, or card payments at pickup.
- Confirmation before signing out.

### Store admin

- Staff login checked against staff records in the API database.
- Incoming order queue ordered by when orders were placed.
- Order processing and status updates, with live customer updates.
- Catalog and stock management backed by MongoDB.
- Confirmation before signing out.

### API and contracts

- Express API for auth, catalog, orders, and billing.
- MongoDB persistence through Mongoose; transactional flows require a replica set.
- Socket.IO for order status updates.
- Shared Zod schemas and TypeScript types for API boundaries.
- Seed scripts for initial catalog and staff setup.

## Technologies and architecture

| Area | Technologies |
| --- | --- |
| Customer and admin web | React 19, TypeScript, Vite 8, React Router, TanStack Query, Tailwind CSS 4 |
| API | Node.js 22, Express 5, TypeScript, Mongoose, MongoDB, Socket.IO |
| Customer identity | Supabase Auth |
| Payments | Counter payment recording in admin |
| Shared API contracts | TypeScript, Zod |
| Tests and quality | Vitest, Testing Library, ESLint, TypeScript compiler |
| CI | GitHub Actions in each repository |

```text
Customer browser ── REST/JSON ──┐
      │                          │
      └──── Socket.IO updates ───┤
                                 ▼
                         Grocery API (Express)
                         ├── MongoDB
                         ├── Supabase token verification
                         └── Counter payment records
                                 ▲
      ┌──── Socket.IO updates ───┤
      │                          │
Admin browser ───── REST/JSON ───┘

Shared contracts are imported by the API and both web apps.
```

The repositories currently use a local sibling dependency for shared contracts. Keep this folder layout when installing or building:

```text
workspace/
├── grocery-shared-contracts/
├── grocery-api/
├── grocery-customer-web/
└── grocery-store-admin/
```

## Requirements

- Node.js 22 and npm.
- MongoDB configured as a replica set for order and billing transactions.
- A Supabase project for customer authentication.
- GitHub Actions must be able to read the shared contracts repository when running CI for an app repository.

## Installation and execution

Clone the four repositories into sibling directories. Replace the organization or repository URLs if your remotes differ:

```sh
mkdir grocery-takeaway-workspace
cd grocery-takeaway-workspace
git clone https://github.com/marcml10/grocery-shared-contracts.git
git clone https://github.com/marcml10/grocery-api.git
git clone https://github.com/marcml10/grocery-customer-web.git
git clone https://github.com/marcml10/grocery-store-admin.git
```

Build the shared package before installing the other repositories, because its compiled `dist/` files are consumed through `file:../grocery-shared-contracts`:

```sh
cd grocery-shared-contracts
npm ci
npm run build
cd ..

cd grocery-api
npm ci
cp .env.example .env
cd ..

cd grocery-customer-web
npm ci
cp .env.example .env
cd ..

cd grocery-store-admin
npm ci
cp .env.example .env
cd ..
```

Fill in the environment files before starting the apps:

- `grocery-api/.env`: set `MONGO_URI`, two different random JWT secrets of at least 16 characters, and `CORS_ORIGINS`. Set `NODE_ENV=production` only in production. Add Supabase settings for customer auth.
- `grocery-customer-web/.env`: set the API URL ending in `/api`, the API socket origin, and the Supabase project URL and public anon key.
- `grocery-store-admin/.env`: set the API URL ending in `/api` and the API socket origin.

Never put a Supabase secret key or JWT secret in either frontend `.env` file. Values beginning with `VITE_` are embedded into browser assets.

Start each service in its own terminal from the workspace directory:

```sh
cd grocery-api && npm run dev
```

```sh
cd grocery-customer-web && npm run dev
```

```sh
cd grocery-store-admin && npm run dev
```

The API defaults to `http://localhost:5000`. Vite uses port `5173` by default; when both web apps are running, the second app normally takes `5174`. Check each dev server's startup output for its actual URL, and see `grocery-api/.env.example` and the app READMEs for the complete environment variable reference.

To create initial staff and sample catalog data, configure `MONGO_URI` plus unique `SEED_ADMIN_PASSWORD`, `SEED_ADMIN2_PASSWORD`, and `SEED_PACKER_PASSWORD` values of at least 16 characters in the API environment. Set the `SEED_*_EMAIL` values to the intended staff email addresses, then run `npm run seed` from `grocery-api`. Existing records are left unchanged on reruns. Use `npm run seed:catalog` only when intentionally initializing or updating catalog data.

## Short demonstration

1. Open the customer site, create a customer account, and complete any email confirmation requested by Supabase.
2. Sign in, browse products, add items to the cart, and submit an order.
3. Open the admin site and sign in with a provisioned staff account.
4. Process the new order from the queue. The customer order view receives status changes live.
5. Sign out from either portal and confirm the sign-out prompt.

Counter payment recording can be demonstrated from the admin order workspace after an order reaches READY. Customer authentication requires a configured Supabase project.

## Testing and checks

Each repository has its own scripts. Run these from each package directory:

```sh
npm run typecheck
npm run lint
npm test
npm run build
```

The API test suite uses an in-memory MongoDB replica set and needs permission to bind a local socket. Each repository has a GitHub Actions workflow that runs its typecheck, lint, build, and tests on pushes and pull requests. App workflows check out and build the shared contracts repo first.

The latest local check run passed: shared contracts 7 tests, API 12 tests, customer web 2 tests, and admin web 1 test. Typecheck, lint, and production builds also passed.

## Known limitations

- No hosting provider or deployment credentials are configured. See [DEPLOYMENT.md](DEPLOYMENT.md) for provider-neutral setup requirements.
- App repositories require the shared contracts repository beside them at install/build time. CI needs access to that repo; private repos need a suitable read-only credential.
- Customer authentication requires a configured Supabase project. Email confirmation and redirect URLs must be configured in Supabase for the deployed customer origin.
- Online payments are not supported; staff record cash, UPI, or card payments at pickup.
- The default notification provider writes to the API console; production email or SMS delivery needs a configured provider implementation.
- The current tests cover API behavior and a small number of frontend flows. They do not replace a full browser-based end-to-end pass against production-like Supabase and MongoDB configuration.
- Screenshots are not included in this repository yet. The demonstration steps above provide a reproducible walkthrough.

## Code0 usage experience

Code0 was used as a development assistant for implementation planning, code changes, and verification. Specific activities included:

1. Removing pickup slot concepts across shared contracts, API, customer checkout, and the admin queue so orders are processed in placement order.
2. Separating customer Supabase authentication from staff database login and improving duplicate-account feedback.
3. Polishing customer cart and storefront UI, removing the packing notes section, and adding sign-out confirmation in both web apps.
4. Reviewing stock persistence and seed behavior, then removing predictable default staff seed passwords and documenting safe provisioning.
5. Running typecheck, lint, tests, and production builds; adding repository CI workflows and deployment setup notes.

Generated changes were checked against the repository code and the available automated checks. The assistant did not publish or deploy the application.

## Repository guides

- [API](grocery-api/README.md)
- [Customer web](grocery-customer-web/README.md)
- [Store admin](grocery-store-admin/README.md)
- [Deployment preparation](DEPLOYMENT.md)
