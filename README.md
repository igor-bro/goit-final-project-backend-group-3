# Foodies Recipe API

REST API for a food recipes social app: authentication, user profiles, recipes with favorites, reference data (categories, areas, ingredients), and testimonials.

Interactive OpenAPI docs: [`/api-docs`](http://localhost:3000/api-docs) (Swagger UI).

> **Team project.** Originally built as a collaborative backend. Maintained here as a portfolio piece by [Igor Kushneruk](https://github.com/igor-bro). See [My contribution](#my-contribution).

## Features

- JWT auth (register / login / logout) with bcrypt password hashing
- User profiles, followers/following, avatar upload, session listing/revocation
- Recipes: create, list/filter, popular, own recipes, favorites, image upload
- Reference data: categories, areas, ingredients
- Testimonials CRUD
- Request validation with Joi
- Security middleware: Helmet, CORS, rate limiting (stricter on `/auth`)
- Sequelize migrations and seeders for PostgreSQL
- Jest + Supertest test suite
- Docker image with migration-on-start entrypoint

## Tech stack

| Layer | Choice |
| --- | --- |
| Runtime | Node.js (Dockerfile: `node:24-alpine`) |
| Language | TypeScript (run via `--experimental-strip-types`) |
| HTTP | Express |
| Database | PostgreSQL + Sequelize (+ sequelize-cli) |
| Auth | JWT (`jsonwebtoken`) + bcrypt (`bcryptjs`) |
| Uploads | Multer (images under a configurable data directory) |
| Validation | Joi |
| Docs | swagger-jsdoc + swagger-ui-express at `/api-docs` |
| Security | Helmet, `express-rate-limit` |
| Tests | Jest, Supertest, ts-jest |
| Containers | Docker |

## API overview

Base URL defaults to `http://localhost:3000`. Authenticated routes expect `Authorization: Bearer <token>`.

| Prefix | Purpose |
| --- | --- |
| `GET /` | Health / welcome |
| `/auth` | `POST /register`, `POST /login`, `POST /logout` |
| `/users` | Profiles, followers, following, avatar, sessions, follow/unfollow |
| `/recipes` | CRUD-ish recipe flows, popular, favorites, own recipes, filters |
| `/categories` | List categories |
| `/areas` | List areas |
| `/ingredients` | List ingredients |
| `/testimonials` | List / create / update / delete testimonials |
| `/api-docs` | Swagger UI |
| `/public` | Static uploaded files |

Full request/response shapes live in Swagger UI.

## Quick start (local)

**Prerequisites:** Node.js 24+, npm, a running PostgreSQL instance, and a database created for `DB_DATABASE`.

```bash
git clone https://github.com/igor-bro/foodies-recipe-api.git
cd foodies-recipe-api
cp .env.example .env   # fill in real values
npm install
npm run migrate:up
npm run seed           # optional demo data
npm run dev            # nodemon; or npm start for production-style start
```

Server listens on `PORT` (default `3000`).

## Quick start (Docker)

Build and run against an external Postgres (or a linked container). Pass the same env vars as local:

```bash
docker build -t foodies-recipe-api .
docker run --rm -p 3000:3000 \
  -e DB_HOST=host.docker.internal \
  -e DB_PORT=5432 \
  -e DB_USERNAME=postgres \
  -e DB_PASSWORD=change-me \
  -e DB_DATABASE=foodies \
  -e JWT_SECRET=change-me \
  foodies-recipe-api
```

The image entrypoint runs `npm run migrate:up` before starting the app.

## Environment configuration

Copy `.env.example` and set values. Do not commit real secrets.

| Variable | Required | Default | Notes |
| --- | --- | --- | --- |
| `DB_HOST` | yes | — | Postgres host |
| `DB_PORT` | no | `5432` | Postgres port |
| `DB_USERNAME` | yes | — | Postgres user |
| `DB_PASSWORD` | yes | — | Postgres password |
| `DB_DATABASE` | yes | — | Database name |
| `JWT_SECRET` | yes | — | Secret for signing JWTs |
| `JWT_EXPIRES_IN` | no | `7d` | `ms` package syntax (`1d`, `12h`, …) |
| `BCRYPT_SALT_ROUNDS` | no | `10` | bcrypt cost factor |
| `DATA_DIRECTORY` | no | `./data` | Runtime files; `tmp/` and `public/` are created under it |
| `PORT` | no | `3000` | HTTP port |
| `NODE_ENV` | no | `development` | `production` enables Postgres SSL in Sequelize config |

## Migrations and seeders

```bash
npm run migrate:up   # apply pending Sequelize migrations
npm run seed         # run all seeders (demo users, recipes, reference data, …)
```

Migration and seeder files live under `migrations/` and `seeders/`. Ensure Postgres is up and `DB_*` / `JWT_*` env vars are set before running these scripts.

## Tests

```bash
npm test             # Jest once
npm run test:watch   # watch mode
```

The test script sets placeholder `DB_*` and `JWT_SECRET` values for the process. Suites under `__tests__/` mock models/services and exercise routes with Supertest.

## Project layout

| Path | Role |
| --- | --- |
| `bin/www` | HTTP server entry |
| `app.ts` | Express app, middleware, route mounting |
| `routes/` | HTTP routers + OpenAPI annotations |
| `services/` | Business logic |
| `models/` | Sequelize models |
| `middlewares/` | Auth + Multer upload helpers |
| `migrations/` / `seeders/` | Schema and seed data |
| `__tests__/` | Jest + Supertest tests |
| `Dockerfile` / `docker-entrypoint.sh` | Container build and migrate-then-start |

## My contribution

Derived from git history for authors **Igor OK** / **IgorOK** (`igor-bro` / `kushneruk.igor@gmail.com`):

- Introduced Jest tooling (`jest.config.js`, test scripts / related `package.json` and `tsconfig` updates).
- Added route tests for `GET /categories` (later reorganized under `__tests__/routes/referenceData.test.ts`).
- Sorted categories alphabetically by name in `ReferenceDataService.getCategories()`.
- Extended categories-related router/service test coverage (see commit history for the original files).

Further portfolio notes for Igor (optional): _add any non-commit collaboration (reviews, planning, pairing) here if you want them listed._
