<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nitlix/NVT/main/assets/wordmark-white.svg">
    <img alt="NVT" src="https://raw.githubusercontent.com/nitlix/NVT/main/assets/wordmark-black.svg" height="48">
  </picture>
</h1>

The Nitlix Vinext Template. App Router DX, Vite speed, deployed to Cloudflare Workers.

<p>
  <img alt="vinext" src="https://img.shields.io/badge/vinext-1.4-0a0a0a.svg?style=for-the-badge&labelColor=000000" height="28">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-8-0a0a0a.svg?style=for-the-badge&labelColor=000000" height="28">
  <img alt="React" src="https://img.shields.io/badge/React-19-0a0a0a.svg?style=for-the-badge&labelColor=000000" height="28">
  <img alt="Tailwind" src="https://img.shields.io/badge/Tailwind-4-0a0a0a.svg?style=for-the-badge&labelColor=000000" height="28">
  <img alt="Cloudflare Workers" src="https://img.shields.io/badge/Cloudflare-Workers-0a0a0a.svg?style=for-the-badge&labelColor=000000" height="28">
</p>

NVT is a lean starter built on [vinext](https://github.com/cloudflare/vinext), Cloudflare's Vite reimplementation of the Next.js App Router. You write the `app/` directory, layouts, server components and `next/*` imports you already know, but it builds with Vite and runs natively on Workers. No Next.js, no webpack, no OpenNext adapter.

## Features

- **vinext + Vite 8**: App Router, RSC and SSR through `@vitejs/plugin-rsc`, built for `workerd` by `@cloudflare/vite-plugin`.
- **Cloudflare-native**: the site deploys as a Worker, with a second standalone Worker (`src/cloudflare/worker.ts`) for webhooks and edge APIs.
- **Tailwind v4 + SCSS**: utility-first, with SCSS modules for the hard parts.
- **Theming**: `next-themes` with CSS variables in `src/backbone/themes.scss`.
- **Smooth scroll + navigation**: Lenis and a `navigate()` helper in `src/backbone/Backbone.tsx`, plus a `<BetterA />` link.
- **Scroll animations**: `nitlix-aos`, re-initialised on route change.
- **Metadata**: sensible defaults via `nitlix-metagen`.
- **Database (optional)**: Drizzle ORM on Neon serverless Postgres.
- **i18n (optional)**: a `[locale]` segment, with locale redirects in `src/proxy.ts` (picked up automatically).
- **Env handling that's safe by default**: `.env` files load for both `dev` and `build`; only `NEXT_PUBLIC_*` reaches the browser.

## Getting started

Requires [Bun](https://bun.sh).

```bash
bunx create-napp@latest
```

Or clone it:

```bash
gh repo clone nitlix/NVT my-app
cd my-app
bun install
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) and start editing `src/app/[locale]/page.tsx`.

## Scripts

| Command                 | What it does                                       |
| ----------------------- | -------------------------------------------------- |
| `bun run dev`           | Vite dev server on `:3000`                         |
| `bun run build`         | Production build for Workers                       |
| `bun run start`         | Serve the production build locally                 |
| `bun run lint`          | Lint                                               |
| `bun run deploy:site`   | Deploy the site Worker (`wrangler.jsonc`)          |
| `bun run deploy:worker` | Deploy the standalone Worker (`wrangler-worker.jsonc`) |
| `bun run ws`            | Run the standalone Worker locally                  |
| `bun run wt`            | Generate Worker binding types                      |

## Project structure

```
src/
├── app/              App Router: layout, pages, global styles
├── backbone/         Navigation, smooth scroll, themes
├── components/       Shared components
├── cloudflare/       Standalone Worker entry
├── db/               Drizzle client and schema
├── fonts/            Local fonts (Geist, Neue Montreal, ...)
├── lib/              AOS wrapper
└── proxy.ts          Locale redirect (auto-wired by vinext)
```

## Environment variables

`vite.env.ts` loads `.env` files for both `vite dev` and `vite build`.

- **Load order** (highest first): shell/CI, `.env.<mode>.local`, `.env.local`, `.env.<mode>`, `.env`. `dev` is `development`, `build` is `production`.
- **`NEXT_PUBLIC_*`** is baked into server and client bundles. Everything else stays in server bundles only.
- Values are baked in at build time, since a deployed Worker never reads `.env`. Put server secrets you don't want in the bundle in the Worker's runtime *Variables and Secrets*; server code reads them through `process.env` (`nodejs_compat`).
- Override one build from the shell: `SOME_KEY=x bun run build`. Restart `dev` after editing `.env`.

| Variable       | Needed for                                      |
| -------------- | ----------------------------------------------- |
| `DATABASE_URL` | Drizzle/Neon (`src/db/db.ts`, `drizzle.config.ts`) |

## Deploy

```bash
bunx wrangler login
bun run deploy:site
```

Or connect the repo in the Cloudflare dashboard with `bun run build` as the build command. Pushes to `main` redeploy.

## For agents

[`FOR_AGENTS.md`](FOR_AGENTS.md) has a repo-wide overview for AI coding agents.
