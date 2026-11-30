# Black Hot Academy

React/Vite admin dashboard scaffold.

## Run locally
1. Install Node.js.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and configure Supabase values.
4. Run `npm run dev`.

## Supabase setup
- Create a Supabase project and an administrator user in Authentication. Disable public signup.
- Set `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, and `VITE_ADMIN_EMAIL` in environment variables.
- Run `supabase/schema.sql` in the SQL Editor after replacing `ADMIN_EMAIL` with the administrator email in all policies.
- Configure Auth redirect URLs.

The login scaffold checks the configured administrator email. Database RLS policies are the data security boundary. The dashboard data is still prototype localStorage data and has not yet been migrated to Supabase; do not use for live student data until that migration is completed.
