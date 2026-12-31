<div align="center">

<img src="docs/banner.svg" alt="Crawlers: a human-curated directory of AI tools, API endpoints and developer resources" width="100%">

[**Live site**](https://crawlers.dpdns.org) · [Quick start](#quick-start) · [Structure](#project-structure) · [Security](#security)

![Next.js](https://img.shields.io/badge/Next.js-16.3-0a0e14?style=flat-square&logo=nextdotjs&logoColor=39FF14)
![React](https://img.shields.io/badge/React-19.2-0a0e14?style=flat-square&logo=react&logoColor=39FF14)
![TypeScript](https://img.shields.io/badge/TypeScript-5-0a0e14?style=flat-square&logo=typescript&logoColor=39FF14)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-0a0e14?style=flat-square&logo=tailwindcss&logoColor=39FF14)
![Supabase](https://img.shields.io/badge/Supabase-Postgres_+_RLS-0a0e14?style=flat-square&logo=supabase&logoColor=39FF14)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-0a0e14?style=flat-square&logo=cloudflare&logoColor=39FF14)

</div>

## `$ ls features/`

| | What you get |
| :-- | :-- |
| **Search** | Instant client-side search with [MiniSearch](https://lucaong.github.io/minisearch/), a prebuilt index and a live API fallback |
| **Discover** | `/tools`, `/trending`, `/stacks`, `/random` and a page for every tool at `/tool/[slug]` |
| **Compare** | Pricing, capabilities and API support side by side at `/compare` |
| **Filter** | `free`, `freemium`, `paid` or `open-source`, plus API availability |
| **Submit** | Public submissions at `/submit`, moderated from `/admin` |
| **SEO and LLMs** | `sitemap.ts`, `robots.ts`, `llms.txt` and `llms-full.txt` |

**Eight sections:** Text & Writing · Audio, Video & Media · Design & 3D · Productivity · Developer & Tech Tools · Data & Security · Marketing & SEO · Search & AI Agents

## How search works

```mermaid
flowchart LR
    A[(Supabase)] --> B[build-search-index.mjs]
    B --> C[search-index.json]
    C --> D[MiniSearch in browser]
    E["/api/search-index"] -. fallback .-> D
```

## Quick start

You need **Node.js 20+**, **npm 10+** and a **Supabase** project.

```bash
npm install
cp .env.example .env.local   # then add your Supabase keys
npm run dev                  # http://localhost:3000
```

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

> [!WARNING]
> Never commit `.env.local` or your service role key.

## Scripts

| Command | Does |
| :-- | :-- |
| `npm run dev` | Start the development server |
| `npm run build` | Generate the search index (`prebuild`), then build for production |
| `npm run build:index` | Generate `public/search-index.json` only |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run `tsc --noEmit` |
| `npm run format` | Format with Prettier |
| `npm run format:check` | Check formatting |

## Project structure

<details>
<summary><b>Expand the file tree</b></summary>

```text
crawlers/
├── public/            # _headers, llms.txt, llms-full.txt, search-index.json
├── scripts/           # search index, import, seed and verification scripts
├── src/
│   ├── app/
│   │   ├── [section]/[category]/   # taxonomy routes
│   │   ├── admin/                  # login and moderation
│   │   ├── api/                    # tools, search-index, revalidate
│   │   ├── tool/[slug]/  tools/    # detail and directory pages
│   │   ├── compare/  stacks/  submit/  changelog/
│   │   ├── trending/  random/
│   │   └── layout.tsx  page.tsx  robots.ts  sitemap.ts
│   ├── components/    # home, layout, search, terminal, tool, compare, seo, ui
│   ├── context/       # CompareContext
│   ├── lib/           # Supabase clients, queries, taxonomy, search
│   ├── types/         # database and domain types
│   └── middleware.ts  # request and session handling
├── supabase/          # migrations/ (schema + RLS), seed.sql
├── .env.example
└── next.config.ts     # images and security headers
```

</details>

## Security

Row-Level Security is enabled on all core tables (`sections`, `categories`, `tags`, `tools`, `tool_tags`, `submissions`, `view_logs`).

| Access | Scope |
| :-- | :-- |
| Public read | Active `tools`, `categories`, `sections`, `tags`, `tool_tags` |
| Public insert | `submissions` (pending review), `view_logs` (anonymous) |
| Admin / service role | Catalog changes and moderation |

Responses also send `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` and `HSTS`.
