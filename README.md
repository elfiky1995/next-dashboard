# Next.js Dashboard

A full-stack invoicing dashboard built with the Next.js App Router — completed from the [Next.js Foundations course](https://nextjs.org/learn/dashboard-app), with notes on the problems I hit along the way.

## 🔑 Try it out

**Live demo:** https://next-dashboard-fiky.vercel.app/

|              |                     |
| ------------ | ------------------- |
| **Email**    | `user@nextmail.com` |
| **Password** | `123456`            |

> These are shared demo credentials for a throwaway database — please don't rely on the data staying put. Anyone signed in can create, edit, and delete invoices.

**Repo:** <https://github.com/elfiky1995/next-dashboard>

## Features

- **Auth** — credentials login via NextAuth v5 (beta), with `proxy.ts` guarding every `/dashboard` route
- **Invoices CRUD** — create, edit, and delete via Server Actions, with Zod validation server-side
- **Search & pagination** — driven entirely by URL search params, debounced with `use-debounce`
- **Streaming** — per-section `<Suspense>` boundaries and a route-group-scoped `loading.tsx`
- **Error handling** — `error.tsx` for uncaught errors, `not-found.tsx` for missing invoices
- **Accessibility** — `useActionState` for server-side validation surfaced with `aria-describedby`
- **SEO** — metadata title templates and an Open Graph image

## Stack

Next.js (App Router) · React 19 · TypeScript · Tailwind CSS 3 · Postgres via [`postgres`](https://github.com/porsager/postgres) · NextAuth v5 · Zod · pnpm

## Getting started

Requires Node.js 20.9+ and pnpm.

```bash
pnpm install
cp .env.example .env    # then fill in the values
pnpm dev
```

Then seed the database once by visiting <http://localhost:3000/seed>. You should get `{"message":"Database seeded successfully"}`.

### Environment variables

**Next.js only reads `.env`, `.env.local`, `.env.development`, and `.env.production` — never `.env.example`.** `.env` is gitignored; `.env.example` is committed and must only ever hold empty placeholders.

| Variable       | Purpose                                                                        |
| -------------- | ------------------------------------------------------------------------------ |
| `POSTGRES_URL` | Postgres connection string. Used by `app/seed/route.ts` and `app/lib/data.ts`. |
| `AUTH_SECRET`  | NextAuth signing secret. Generate with `openssl rand -base64 32`.              |
| `AUTH_URL`     | `http://localhost:3000/api/auth` locally.                                      |

## Project structure

```
app/
├── dashboard/
│   ├── (overview)/          # route group — scopes loading.tsx to the overview only
│   │   ├── loading.tsx
│   │   └── page.tsx
│   ├── customers/
│   ├── invoices/
│   │   ├── [id]/edit/       # + not-found.tsx
│   │   ├── create/
│   │   ├── error.tsx
│   │   └── page.tsx
│   └── layout.tsx
├── lib/
│   ├── actions.ts           # Server Actions + Zod schemas
│   ├── data.ts              # SQL queries
│   ├── definitions.ts       # hand-written types
│   └── placeholder-data.ts
├── login/
├── seed/route.ts            # one-off DB seeder
└── ui/                      # presentational components
auth.ts                      # NextAuth setup + credentials provider
auth.config.ts               # shared config + authorized() callback
proxy.ts                     # route protection (Next 16's middleware entry point)
```

Two conventions worth noting: `dashboard/(overview)/` is a **route group** — the parentheses keep it out of the URL, so the folder exists purely to scope `loading.tsx` to the overview page instead of all of `/dashboard`. And `proxy.ts` is what older Next.js versions called `middleware.ts`; Next 16 renamed it.

## Things that bit me

### `ECONNREFUSED` on `/seed`

`POSTGRES_URL` wasn't reaching the process — the value was in `.env.example`, which Next.js never loads. With the variable undefined, `postgres(process.env.POSTGRES_URL!)` silently falls back to `localhost:5432`.

The `!` non-null assertion is what hides this: it tells TypeScript the value exists without checking anything at runtime. Env files are also read at boot, so restart the dev server after editing them.

### `PostgresError 23505` — `Key (extname)=(uuid-ossp) already exists`

The starter's seed handler was:

```ts
await sql.begin((sql) => [
  seedUsers(),
  seedCustomers(),
  seedInvoices(),
  seedRevenue(),
]);
```

Building that array _calls_ all four functions immediately, so they start concurrently instead of in sequence. And the seed functions ignore the transaction-scoped `sql` the callback provides — they close over the module-level `sql`, which the parameter merely shadows. So nothing ran inside the transaction; every query took its own pooled connection.

Three of those functions then ran `CREATE EXTENSION IF NOT EXISTS "uuid-ossp"` simultaneously. `IF NOT EXISTS` is check-then-act, not atomic: all three passed the check, all three tried to create it, and the losers hit the unique index on `pg_extension.extname`.

Fixed by hoisting a single `CREATE EXTENSION` to the top of `GET` and awaiting each seed step in order.

### Re-seeding duplicates invoices

`users`, `customers`, and `revenue` have working `ON CONFLICT` clauses and are safe to re-run. **`invoices` is not** — it inserts without an `id`, so `ON CONFLICT (id) DO NOTHING` can never match a freshly generated UUID. Every `/seed` hit appends another full copy. To reseed cleanly, `DROP TABLE IF EXISTS invoices;` first.

## Known issues

- **`/seed` is publicly reachable.** The `proxy.ts` matcher excludes `api`, `_next/*`, and `.png`, and `authorized()` only gates paths under `/dashboard` — so anyone can hit `/seed` on the deployed app and append another 15 invoices, repeatedly. Should be deleted after seeding, gated behind an env check, or moved to a script.
- **`app/query/route.ts` is leftover scaffolding** from chapter 7 and is safe to delete.
- **Types are hand-written** in `app/lib/definitions.ts` rather than generated from the schema, so they can silently drift from the actual tables.

## Next steps

- Replace the sequential `await`s in `dashboard/(overview)/page.tsx` with `Promise.all` — the course leaves that waterfall in place deliberately
- Add tests (the course has none)
- Generate types from the schema instead of maintaining them by hand
