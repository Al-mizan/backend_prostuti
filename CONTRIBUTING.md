# Contributing to Prostuti Backend

Thanks for contributing to `backend_prostuti`! For changes to the Android/KMP client app, see [Al-mizan/Prostuti](https://github.com/Al-mizan/Prostuti).

## Local Setup

1. Ensure you have **Node.js 22+**, **pnpm 9+**, and a running **PostgreSQL** database (Redis/Upstash is optional; caching and rate limiting fall back to an in-memory `Map`).
2. Copy `.env.example` to `.env` in the repository root and fill in `DATABASE_URL`, `JWT_SECRET`, and `BOOTSTRAP_TOKEN`.
3. Install dependencies and push the Prisma schema:
   ```bash
   pnpm install
   pnpm run generate
   pnpm exec prisma db push
   ```
4. Start the dev server:
   ```bash
   pnpm run dev
   ```

## Conventions

- **Domain modules** live under `src/app/module/<module>/` using `<module>.{controller,interface,route,service,validation}.ts` plus an optional `<module>.constant.ts`.
- **Response envelope**: Keep all endpoints returning `{ success, message, data, meta? }` and errors flowing through `AppError` + `globalErrorHandler`.
- **Validation**: Validate request payloads with Zod schemas via `validateRequest`.
- **Secrets**: Never commit `.env` files, API keys, database URLs, or credentials.

## Verification Before Opening a PR

Run the same checks enforced by `.github/workflows/ci.yml`:

```bash
pnpm run generate
pnpm run typecheck
pnpm test
pnpm run build
```

## Commits & Pull Requests

- Keep PRs focused and small, with tests covering new endpoints or behavior changes.
- Use clear Conventional Commit prefixes (e.g., `feat:`, `fix:`, `docs:`, `test:`, `refactor:`).
- Update `README.md` if you add routes, environment variables, modules, or scripts.
