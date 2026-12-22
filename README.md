# Roshan & Priyanka — Wedding Planner (Next.js + Supabase)

## What's wired up right now
- Full Postgres schema for every module in the brief (events, tasks, shopping,
  budget, guests, vendors, bookings, checklist items, comments, activity log) —
  `supabase/migrations/0001_init.sql`
- Row Level Security matching your rule: **Admin has full access; Family/Volunteer
  members can only edit tasks assigned to them**; everyone can view all shared data.
  Every other module (shopping, budget, guests, vendors, bookings, events) is
  admin-write / everyone-read, matching "Admin has full access."
- Realtime enabled on the core tables — every page subscribes to
  `postgres_changes` so edits from one family member appear live for everyone.
- Seed data — `supabase/migrations/0002_seed.sql`.
- **All seven pages are built and wired to real Supabase data:**
  - **Dashboard** — live countdown ring, overall/booking/budget/RSVP progress,
    event progress cards, red overdue-booking alert banner, urgent tasks feed.
  - **Events** — add new events, archive existing ones, per-event progress.
  - **Tasks** — Kanban board, drag-and-drop, add/edit, role-based edit
    permission enforced both in the UI and by RLS on the server.
  - **Shopping** — categorized list, purchased toggle, budget vs actual, filters.
  - **Budget** — metrics, bar chart (budget vs actual by event) and pie chart
    (spend by category) via Recharts, expense history CRUD.
  - **Guests** — RSVP tracking, side/group/food filters, CRUD.
  - **Vendors** — contact cards with WhatsApp deep links, advance/total tracking.
  - **Bookings** — the full critical booking tracker: urgency engine per
    category lead time, overdue red-flagging, upcoming trials & fittings,
    per-category progress, full CRUD.

## Smaller extras from the brief not yet built
To keep this shippable and testable, these are schema-ready but not wired
into the UI yet: Table/List/Calendar task views (only Kanban is built),
per-task checklist items and comments, file/receipt/contract uploads (needs
Supabase Storage buckets + upload UI), dark mode toggle, global search,
notification center, and activity log. All of their tables/columns already
exist in the migration, so adding them is incremental work on top of what's
here rather than new schema design.

## Setup (do this in order)

### 1. Run the SQL migrations
In your Supabase project dashboard → **SQL Editor**:
1. Paste and run all of `supabase/migrations/0001_init.sql`.
2. Paste and run all of `supabase/migrations/0002_seed.sql`.

### 2. Install dependencies
```bash
npm install
```

### 3. Environment variables
`.env.local` is already filled in with your project URL and publishable key.
Nothing to edit here unless you rotate keys later.

### 4. Run locally
```bash
npm run dev
```
Open http://localhost:3000 — you'll be redirected to `/login`.

### 5. Create your account and make yourself Admin
1. On `/login`, click "New family member? Create an account" and sign up
   with your real email (Supabase will send a confirmation email by default).
2. Confirm the email, then sign in.
3. Back in the Supabase SQL Editor, run:
   ```sql
   update public.profiles set role = 'admin'
   where id = (select id from auth.users where email = 'YOUR_EMAIL_HERE');
   ```
4. Refresh the app — you now have full Admin access.

### 6. Invite family/volunteers
Have them sign up the same way through `/login`. They default to the
"Family" role automatically; change `role` to `'volunteer'` the same way
via SQL if needed.

### 7. Deploy to Vercel
```bash
npm i -g vercel   # if you don't have it
vercel
```
When prompted, add the two env vars from `.env.local`
(`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`) in the Vercel
project settings → Environment Variables, then redeploy.

Also add your Vercel URL to Supabase → Authentication → URL Configuration →
Redirect URLs (e.g. `https://your-app.vercel.app/auth/callback`), or email
confirmation links won't redirect correctly in production.

## Notes
- I did not vendor shadcn/ui components (its CLI needs network access I
  don't have in this sandbox to verify); the UI instead uses plain Tailwind
  classes styled to the same emerald/gold aesthetic. You can layer shadcn in
  later with `npx shadcn@latest init` if you want its exact primitives.
- `SUPABASE_SERVICE_ROLE_KEY` is not required for the app to function — auth
  + RLS handle everything. Only add it if you build server-only admin scripts,
  and never prefix it with `NEXT_PUBLIC_`.

## Seeing "Your project's URL and API key are required" during Vercel build?
This is caused by a **variable name mismatch**, not a missing value: the code
now checks for `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` first, falling back to
`NEXT_PUBLIC_SUPABASE_ANON_KEY` if that's not set — so either name works.
Go to Vercel project → **Settings → Environment Variables** and confirm you
have `NEXT_PUBLIC_SUPABASE_URL` plus at least one of those two key names,
applied to Production/Preview/Development, then redeploy (push a new commit
or use Redeploy — either works once the vars are actually saved).

If you're still stuck, run `vercel env ls` locally (after `vercel link`) to
see the exact variable names Vercel has stored for this project — a typo or
extra space in the name is invisible in the dashboard UI but breaks this.

## Seeing duplicate tasks (e.g. "Book Nikah venue hall" twice)?
That means `0002_seed.sql` was run more than once against your database —
each run inserts the sample rows again since they don't have a uniqueness
constraint on name. To clean it up, run this in the SQL Editor (it keeps the
oldest copy of each duplicate task and deletes the rest):
```sql
delete from public.tasks a using public.tasks b
where a.id > b.id
  and a.name = b.name
  and a.event_id = b.event_id;
```
Same pattern works for `shopping_items`, `budget_expenses`, `guests`,
`vendors`, and `bookings` if those ended up duplicated too — just swap the
table name. Going forward, only run `0002_seed.sql` once per project.
