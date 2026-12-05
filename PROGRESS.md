# Karibu Pombe — Progress Log

## Stack decided
- Buyer app + Seller app: separate Flutter apps (Bolt-style, not one app with a toggle)
- Backend: Node.js / NestJS
- Web dashboards (seller-dashboard, admin-panel): React
- Database: PostgreSQL + PostGIS
- Shared Dart package planned: packages/kp_core (not yet created)

## Done
- [x] Root monorepo folder structure (apps/, services/, packages/, infra/, docs/, .github/)
- [x] Git initialized, proper root .gitignore in place
- [x] apps/buyer_app created via `flutter create .` (org: com.karibupombe)
- [x] First commit made (134 files)
- [x] GitHub remote created and pushed: github.com/melchisedeck-coder/karibu-pombe
- [x] docker-compose.yml written (Postgres+PostGIS + Redis)
- [x] Verified: containers running, PostGIS 3.4 confirmed active via psql
- [x] services/api scaffolded via `nest new` (CommonJS + Jest)
- [x] Verified: default NestJS app runs, http://localhost:3000 returns "Hello World!"
- [x] NestJS connected to Postgres via TypeORM, config in .env
- [x] stores module: POST /stores and GET /stores/nearby tested (PostGIS radius search)
- [x] Input validation with class-validator (global ValidationPipe)
- [x] products module: Product entity with ManyToOne relation to Store (foreign key + ON DELETE CASCADE)
- [x] Nested routes POST/GET /stores/:storeId/products, tested incl. 404 and 400 cases
- [x] Cascade delete verified in psql; foreign key rejects orphan inserts

## Next up
- [ ] Scaffold services/api (NestJS backend)
- [ ] First backend module: stores (with the real PostGIS geo-search query)
- [ ] Open and understand app.module.ts, app.controller.ts, app.service.ts (default files)
- [ ] Connect NestJS to Postgres (TypeORM)
- [ ] First real module: stores (PostGIS geo-search)
- [ ] Auth step 1: users table + POST /auth/register (bcrypt hashing)
- [ ] Auth step 2: login + JWT + guard
- [ ] Auth step 3: store ownership (only the owner can add products)

## Notes
- Original untouched "project" Flutter folder was deleted — no loss, was never modified
- Copilot's monorepo restructuring prompt only completed Stage 1 (empty folders) — rest done manually with coaching
- [x] NestJS connected to Postgres via TypeORM, config in .env
- [x] stores entity created; table verified in psql (geography point + spatial index)
- [ ] stores endpoints written, awaiting test
- [x] stores module: POST /stores and GET /stores/nearby tested (PostGIS radius search)
- [x] Input validation with class-validator (global ValidationPipe)
- [ ] products module (entity linked to stores via a TypeORM relation)
- [ ] auth with JWT

## Open items (parked, with trigger)
- [ ] Filter nearby search to "isLicenseVerified" = true — when admin verification exists
- [ ] Replace synchronize: true with migrations — before first deployment
- [ ] Run npm audit --omit=dev and review — before first deployment
- [ ] Refactor ProductsModule to use a StoresService, not the Store repository — after auth
- [ ] Optional: ValidationPipe stopAtFirstError (check it works with installed versions)
- [ ] Phone + OTP login (needs an SMS gateway) — after email/password auth works