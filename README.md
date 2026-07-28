# Next.js App Router Course — Dashboard

My working repo for the [Next.js Foundations course](https://nextjs.org/learn/dashboard-app). Financial dashboard app: invoices, customers, revenue chart, and (later) auth.

## Setup

Requires Node.js 20.9+ and pnpm.

```bash
pnpm install
cp .env.example .env   # then fill in the values
pnpm dev
```

### Environment

Copy `.env.example` to `.env` and fill in real values. **Next.js only reads `.env`, `.env.local`, `.env.development`, and `.env.production` — it never loads `.env.example`.** `.env` is gitignored; `.env.example` is committed, so it must only ever contain empty placeholders.

| Variable | Purpose |
| --- | --- |
| `POSTGRES_URL` | Postgres connection string. Used by `postgres()` in `app/seed/route.ts` and `app/lib/data.ts`. |
| `AUTH_SECRET` | NextAuth signing secret. Generate with `openssl rand -base64 32`. Needed from chapter 15. |
| `AUTH_URL` | `http://localhost:3000/api/auth` for local dev. |

### Seeding the database

Start the dev server and visit <http://localhost:3000/seed> once. You should get:

```json
{ "message": "Database seeded successfully" }
```

`users`, `customers`, and `revenue` are idempotent — they have working `ON CONFLICT` clauses, so re-running is safe. **`invoices` is not.** It inserts without an `id`, so `ON CONFLICT (id) DO NOTHING` can never match a freshly generated UUID, and every `/seed` hit appends another full copy of the invoice set. To reseed cleanly:

```sql
DROP TABLE IF EXISTS invoices;
```

## Troubleshooting

### `{"error":{"code":"ECONNREFUSED"}}` on `/seed`

`POSTGRES_URL` isn't reaching the process. Almost always because the value is in `.env.example` instead of `.env`. When the variable is undefined, `postgres(process.env.POSTGRES_URL!)` falls back to `localhost:5432` and gets refused.

The `!` non-null assertion is what hides this — it tells TypeScript the value exists without checking anything at runtime. Env files are also read at boot, so **restart the dev server** after editing them.

### `PostgresError 23505` — `Key (extname)=(uuid-ossp) already exists`

Fixed in this repo. The starter's `GET` handler was:

```ts
await sql.begin((sql) => [seedUsers(), seedCustomers(), seedInvoices(), seedRevenue()]);
```

Two problems. Building that array *calls* all four functions immediately, so they start concurrently rather than in sequence. And the seed functions ignore the transaction-scoped `sql` the callback provides — they close over the module-level `sql` from line 5, which the parameter merely shadows. So nothing actually ran inside the transaction; every query took its own pooled connection.

Three of those functions then ran `CREATE EXTENSION IF NOT EXISTS "uuid-ossp"` at the same time. `IF NOT EXISTS` is check-then-act, not atomic: all three passed the check, all three tried to create it, and the losers hit the unique index on `pg_extension.extname`.

The fix hoists a single `CREATE EXTENSION` to the top of `GET` and awaits each seed step in order.

## Progress

- [x] **1. Getting Started** — project setup, folder structure, dev server
- [x] **2. CSS Styling** — global styles, Tailwind, CSS Modules, `clsx`
- [x] **3. Optimizing Fonts and Images** — `next/font`, `next/image`, layout shift
- [x] **4. Creating Layouts and Pages** — file-system routing, nested layouts, partial rendering
- [x] **5. Navigating Between Pages** — `<Link>`, client-side nav, `usePathname` for active states
- [x] **6. Setting Up Your Database** — Postgres provisioning, `/seed` route
- [x] **7. Fetching Data** — Server Components querying Postgres directly, request waterfalls
- [ ] **8. Static and Dynamic Rendering**
- [ ] **9. Streaming** — `loading.tsx`, `<Suspense>`, route groups
- [ ] **10. Partial Prerendering**
- [ ] **11. Adding Search and Pagination** — URL search params, debouncing
- [ ] **12. Mutating Data** — Server Actions, cache revalidation
- [ ] **13. Handling Errors** — `error.tsx`, `not-found.tsx`
- [ ] **14. Improving Accessibility** — server-side validation, `useActionState`
- [ ] **15. Adding Authentication** — NextAuth.js, proxy/middleware protection
- [ ] **16. Adding Metadata** — title templates, Open Graph

### Notes on chapter 7

`app/dashboard/page.tsx` awaits `fetchRevenue()`, `fetchLatestInvoices()`, and `fetchCardData()` one after another. That's a deliberate request waterfall — each call waits for the previous one even though none depend on each other. The course fixes this later with `Promise.all` and streaming.
