# NVT — Agent Overview

This repository is **NVT (Nitlix Vinext Template)**, an App Router template built on **vinext** (Cloudflare's Vite reimplementation of Next.js). It ships with a small “app backbone” (navigation + smooth scrolling), basic **i18n routing**, theme switching, and optional **Cloudflare Workers** tooling.

## Rules (read first)

- **Never** install `next`, add `next.config.*`, or use `next dev` / `next build` / `next start`. Every script goes through Vite (`vite dev`, `vite build`) or the vinext CLIs (`vinext start`, `vinext lint`, `vinext-cloudflare deploy`).
- **`next/*` imports are fine.** `next/navigation`, `next/font/local`, `next/server`, etc. resolve to vinext's own versions. Before reaching for a less common `next/*` API, check that vinext supports it (`node_modules/vinext/README.md`, the compatibility table).
- **Config lives in `vite.config.ts`**, not a Next config. Plugins: `@tailwindcss/vite`, `vinext()`, and `@cloudflare/vite-plugin` (build only, RSC environment with SSR as a child). Add Vite plugins, never webpack loaders or Turbopack options.
- **Vite 8 uses Rolldown + Oxc.** Use `build.rolldownOptions`, `optimizeDeps.rolldownOptions` and `oxc` rather than the old `rollupOptions` / `esbuild` settings.
- **The site runs on Workers (`workerd`).** No native Node addons (`sharp`, `@resvg/resvg-js`, `@napi-rs/canvas`) in server code. Node built-ins work through `nodejs_compat`.
- **Bindings:** in app code, use `import { env } from "cloudflare:workers"`. Don't build a custom fetch entry for the site. The site Worker's entry is `vinext/server/app-router-entry` (`wrangler.jsonc`).
- **Every page renders on each request.** vinext doesn't pre-render at build time the way Next.js does. Use caching or ISR on purpose, where you need it.
- **Generated files:** vinext writes `next-env.d.ts` and `.next/types/` (typed routes) during dev and build. Both are gitignored; don't edit or delete them in code.
- **Not available:** Vercel-only features (`@vercel/og`, Vercel KV/Blob/Analytics), AMP, `next/jest` (use Vitest), webpack/Turbopack config.

## What this project is

- **Framework**: vinext (App Router API on Vite 8) + React 19, deployed to Cloudflare Workers
- **Styling**: Tailwind (v4), SCSS (`.scss`) alongside Tailwind
- **Theming**: `next-themes` + CSS variables in `src/backbone/themes.scss`
- **Meta**: `nitlix-metagen` used in `src/app/layout.tsx`
- **Scroll + navigation backbone**:
    - `src/backbone/Backbone.tsx` provides:
        - `NavigationContext` with a `navigate(url, scroll?)` helper
        - `SPContext` with Lenis smooth scrolling that is enabled on wide screens
    - `src/components/BetterA.tsx` is a client `<a>` wrapper that uses `NavigationContext.navigate`
- **Animation on scroll (AOS)**: `nitlix-aos` initialized in `src/lib/Aos/Aos.tsx` and mounted in `src/app/layout.tsx`
- **Database (optional)**: Drizzle ORM + Neon serverless Postgres
    - `src/db/createDb.ts` creates a Drizzle client using `@neondatabase/serverless` + `drizzle-orm/neon-http`
    - `src/db/db.ts` exports a singleton `db` using `process.env.DATABASE_URL`
    - `src/db/schema.ts` contains the sample schema (`users` table)
    - `drizzle.config.ts` points drizzle-kit to `src/db/schema.ts` and uses `DATABASE_URL`

## i18n routing (current state)

- There is an App Router locale segment: `src/app/[locale]/page.tsx`.
- Locale redirects live in `src/proxy.ts`. vinext picks this up automatically (the Next.js 16 `proxy.ts` rule, which replaced `middleware.ts`) and bundles it into the site Worker. Delete it if you don't want locale redirects.

## Cloudflare Workers (optional)

A standalone Worker lives alongside the site Worker.

- **Entrypoint**: `src/cloudflare/worker.ts`
- **Wrangler config**: `wrangler-worker.jsonc` (the site Worker itself is `wrangler.jsonc`)
    - uses `compatibility_flags: ["nodejs_compat"]`
    - observability enabled
    - templates for bindings (Durable Objects / KV / D1 / R2) are included as commented blocks
- **Type bindings**: `worker-configuration.d.ts` (large generated typings file)

Useful scripts from `package.json`:

- `bun run ws` → `wrangler dev`
- `bun run wt` → `wrangler types`

## Key files & directories

- **App layout**: `src/app/layout.tsx`
    - imports global CSS and theme CSS
    - mounts `Backbone`, `Aos`, and `ThemeProvider`
    - sets default metadata via `nitlix-metagen`
- **Global styles**: `src/app/globals.css`, `src/app/animations.scss`
- **Backbone**: `src/backbone/*`
- **Components**: `src/components/*`
- **DB**: `src/db/*`
- **Workers**: `src/cloudflare/*` (standalone), `wrangler.jsonc` (site)
- **Build config**: `vite.config.ts`, `vite.env.ts`
- **Proxy (locale redirects)**: `src/proxy.ts`

## Environment variables

`.env` files are loaded by `vite.env.ts`, wired up in `vite.config.ts`, so this works with plain `vite dev` / `vite build` (vinext 1.x no longer preloads them for you).

- **Load order** (highest first): shell/CI → `.env.<mode>.local` → `.env.local` → `.env.<mode>` → `.env`. `vite dev` is `development`, `vite build` is `production`.
- **`NEXT_PUBLIC_*`**: baked into **both** server and client bundles.
- **Everything else**: baked into **server bundles only** (server components, route handlers, actions), never into browser bundles.
- Values are baked in at build time because a deployed Worker never reads `.env`.
- **Cloudflare dashboard**: *Build variables* behave like the shell: `NEXT_PUBLIC_*` gets baked into server + client, other build variables do **not** reach server code. Put server-only values in the Worker's runtime *Variables and Secrets*; server code reads them via `process.env` at runtime (`nodejs_compat`).
- To override a value for one build, set it in the shell: `SOME_KEY=x bun run build`.
- Restart `bun run dev` after editing `.env`.

- **`DATABASE_URL`**: required if you use Drizzle/Neon (`src/db/db.ts`) or run drizzle tooling (`drizzle.config.ts`).

## Common commands (bun)

- **Install**: `bun install`
- **Dev**: `bun run dev`
- **Build**: `bun run build`
- **Lint**: `bun run lint`
- **Deploy site**: `bun run deploy:site`
- **Deploy standalone Worker**: `bun run deploy:worker`
- **Worker dev**: `bun run ws`
- **Worker types**: `bun run wt`

## Branding

`assets/wordmark-{black,white}.svg` is the README wordmark (star + "NVT" in Neue Montreal Medium, -0.025em tracking).
