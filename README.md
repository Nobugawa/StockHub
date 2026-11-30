# Private Stock Research Database

Private single-user research dashboard for retaining stock candidates, dated fundamentals, news, insider/institutional activity, technical screen results and research notes.

## Design principles
- Persistent Postgres data; research is stored as dated snapshots, not overwritten.
- Private authentication via Supabase email/password.
- Password visibility toggle on login.
- Browser receives only the Supabase publishable key; never put a secret/service-role key in the frontend.
- Row Level Security enabled on every table; anonymous access revoked.
- `noindex, nofollow, noarchive, nosnippet` metadata for the site.
- Technical screen definitions are data, so new screens can be added without redesigning the database.
- Permanent universe floor is stored centrally: US stocks, NYSE/NASDAQ/AMEX, price >= $5, market cap >= $300M. Average daily dollar-volume threshold is left configurable because no exact floor is encoded here.

## Database
Production data lives in the shared Supabase project **PKprojects** (ref `vixnrugeiclzukzickmq`), in the Postgres schema `stockhub`. Table names are unchanged, and the `stock_dashboard` view is in `stockhub`. The Data API exposes `stockhub`.

`src/supabase.js` creates the client with `db: { schema: 'stockhub' }`, so every `.from()` read and write uses that schema. Auth calls stay on `supabase.auth`. Table and view access goes through `supabase.from()` on this client.

The project URL and key are not stored in the repo. After review, set Netlify `SUPABASE_DATABASE_URL` and `SUPABASE_ANON_KEY` to the PKprojects URL and publishable (or anon) key. `netlify.toml` already maps those names into the Vite build and should be left as-is.

## Included data model
In schema `stockhub`: `stocks`, `fundamental_snapshots`, `research_snapshots`, `screen_definitions`, `technical_snapshots`, `news_items`, `insider_activity`, `institutional_activity`, `screen_runs`, `screen_hits`, `app_settings`, plus later tables the UI already reads (`industry_themes`, `industry_memberships`, `industry_research_snapshots`, `research_scorecards`, `metric_observations`). `stock_dashboard` is a security-invoker view in the same schema.

## Setup
1. Use the existing PKprojects project (ref `vixnrugeiclzukzickmq`). Data is already in schema `stockhub`. Do not recreate it in `public`.
2. `supabase/schema.sql` documents the original bootstrap, now qualified to `stockhub`. Do not re-run it on PKprojects. The live `stock_dashboard` view has extra columns, and `create or replace view` in that file would replace it. Confirm `stockhub` stays in the project's exposed Data API schemas.
3. In Authentication on PKprojects, keep the one authorized user. Disable public sign-ups if this is to remain single-user.
4. Copy `.env.example` to `.env.local` and set the PKprojects URL plus the **publishable** key. The schema is selected in `src/supabase.js`, not by an environment variable.
5. Run `npm install`, then `npm run dev`.
6. Deploy to Netlify. Set `SUPABASE_DATABASE_URL` and `SUPABASE_ANON_KEY` in the Netlify environment, not in source control.

## Netlify
`netlify.toml` sets the Vite build command to `npm run build`, publishes `dist`, uses Node 20, and adds the SPA fallback so deep links do not return Netlify's generic 404.

## Important security note
The eye icon only shows/hides what is typed into the password field; it is not the security boundary. The real protection is Supabase Auth + database RLS + no anonymous grants. Search-engine `noindex` is an additional privacy convention, not authentication.

## Maintaining data with ChatGPT
The production database is the `stockhub` schema on PKprojects (ref `vixnrugeiclzukzickmq`), separate from this chat. ChatGPT can research candidates and produce/update structured records, but direct database writes require an authorized connection to that project (for example, a connected Supabase MCP/integration or a secure app-side ingestion mechanism). Until that is connected, the web UI can write directly after login, and ChatGPT can generate import-ready records/migrations without needing database secrets in chat. Writes from the app go to `stockhub` because the Supabase client sets that schema.

## Next build layer
- Structured “Add Research Update” form that writes fundamentals/news/technical/ownership in one transaction.
- Saved screen-run page showing every symbol that hit RSI7, MA, MACD, etc. on each run date.
- Compare snapshots over time.
- Automatic staleness flags.
- Import/export CSV/JSON.
- Source-link capture for every research fact.
