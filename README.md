# Backend Template

A reusable `pnpm` workspace with `NestJS`, `TypeScript`, `PostgreSQL`, `Drizzle`, `Docker Compose`, `Vitest`, `Supertest`, `Oxlint`, and `Prettier`.

## Local setup

Prerequisites: `Node.js` 24, `pnpm` 8.5.1, and Docker with Compose.

Run from the repository root:

```bash
pnpm install --frozen-lockfile
cp .env.example .env
cp apps/backend/.env.example apps/backend/.env
```

Choose a local password in `.env` and update `DATABASE_URL` in `apps/backend/.env` to match the database name, username, password, and port. URL-encode special characters in the password. If port 5432 is occupied, change `POSTGRES_PORT` and the URL port together. Use a unique Compose project name for each project (the directory name is the default).

```bash
docker compose up -d
docker compose ps
pnpm --filter backend start:dev
```

Open <http://localhost:3000> to see `Hello World!`. Change `PORT` in the backend `.env` if needed.

Stop the database with `docker compose stop`. PostgreSQL data persists in a named volume. The initialization credentials apply when the volume is first created.

## Database schema and migrations

Define tables in `apps/backend/src/database/schema.ts`, then run:

```bash
pnpm --filter backend db:generate
pnpm --filter backend db:migrate
```

Review the generated SQL before applying it and commit migration files. The initial schema is empty. `DatabaseService` provides the shared connection pool and Drizzle instance; import `DatabaseModule` into feature modules that need it. When defining relational queries, pass the schema to `drizzle()` and update its inferred database type.

## Quality checks

```bash
pnpm --filter backend build
pnpm --filter backend lint
pnpm --filter backend test
pnpm --filter backend test:e2e
```

## Optional monitoring

`NestJS Observe` is disabled until both `OBSERVE_APP_KEY` and `OBSERVE_APP_SECRET` are configured. Use your own monitoring account if needed.

## Start a new project

Create a repository from this template, update the root package name and local environment settings, and define your own database schema and feature modules. Keep `.env` files out of Git.
