# SvelteKit Stack Scaffold

A production-ready starting point for building fullstack applications on SvelteKit 5, wired with Remult for typed data access, Better Auth for email/password authentication, and Cloudflare D1 as the database. The scaffold demonstrates how the four pieces fit together: Remult entities back both the REST API and Better Auth's session tables, D1 is injected through a single data-provider hook, and Svelte 5 reactivity is bridged into Remult's auth state so the UI reacts to sign-in changes without polling.

## Features

- SvelteKit 5 with TypeScript and Vite
- Remult API layer (`/api/[...remult]`) with entity-based CRUD and per-entity permissions
- Better Auth email/password authentication with User, Session, Account, and Verification entities stored through Remult
- Cloudflare D1 support via the Remult D1 data provider, with an in-memory fallback so `npm run dev` works without a D1 binding
- Svelte 5 reactivity bridge for Remult authentication state
- Example SvelteKit Remote Function (`src/routes/data.remote.ts`) showing typed server calls from the client
- Deploy-ready Cloudflare configuration via `@sveltejs/adapter-cloudflare` and Wrangler

## Tech Stack

- [SvelteKit](https://svelte.dev/docs/kit) 5 / Svelte 5
- [Remult](https://remult.dev) (entities, REST API, D1 data provider)
- [Better Auth](https://better-auth.com) (email/password, Remult adapter)
- [Cloudflare D1](https://developers.cloudflare.com/d1/) + [Wrangler](https://developers.cloudflare.com/workers/wrangler/)
- TypeScript, Vite

## Quickstart

```sh
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Without a D1 binding, Remult falls back to an in-memory data provider, so the scaffold runs out of the box.

To use Cloudflare D1:

1. Create a database: `npx wrangler d1 create <database-name>`
2. Copy the returned `database_id` into `wrangler.toml`
3. Add your migration files to `migrations/` and apply them: `npx wrangler d1 migrations apply <database-name>`

## Links

- [Repository](https://github.com/ciokyyy/sveltekit-stack-scaffold)
