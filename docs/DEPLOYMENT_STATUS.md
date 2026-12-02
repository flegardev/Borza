# Deployment status

Verified 2 December 2026.

- Canonical production source: `flegardev/Borza` on `main`.
- Supabase project: `pbobrqtbimtfgifxwjgn` (Borza).
- Vercel project: `borza`.
- Public Supabase URL and publishable key are managed through Vercel environment variables for development, preview, and production.
- Production changes should pass the repository CI workflow before release.

The [public frontend](https://borza-pi.vercel.app/) loads. The [Render backend](https://dashboard.render.com/web/srv-d9k9hp3m8hqs73bvshb0) uses the Free service with repository-root build context and `./backend/Dockerfile`. Its latest recorded deployment exited during startup. Both API health requests timed out.

Render's environment list is missing `DATABASE_URL`. Deployed settings require this value before the application can start. The existing Supabase project is active, has row-level security enabled on all 37 public tables, and reports Alembic revision `0019`, which matches the repository.

Restore the existing PostgreSQL connection URL in the Render service's secret environment, then check `/live`, `/ready`, and an authenticated request from the canonical frontend. Inspect the Alembic revision and backup state before running any migration.

This file is intentionally free of credentials and private configuration values.
