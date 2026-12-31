<div align="center">

# `>_` Crawlers — AI Tools Directory

**A high-performance, human-curated directory of AI tools, API endpoints, and developer resources.**

Built with a terminal-inspired dark navy & lime aesthetic using Next.js 16 App Router, React 19, Tailwind CSS v4, and Supabase PostgreSQL.

[![Next.js](https://img.shields.io/badge/Next.js-16.3-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-149ECA?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%2B_RLS-3FCF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![Cloudflare Pages](https://img.shields.io/badge/Target-Cloudflare_Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://pages.cloudflare.com/)

</div>

---

## ✨ Key Features

- **Structured AI Taxonomy** — Organized into 8 core sections and granular subcategories (Text & Writing, Audio/Video/Media, Design & 3D, Productivity, Developer & Tech Tools, Data & Security, Marketing & SEO, Search & AI Agents).
- **Instant Client-Side Search** — Powered by [MiniSearch](https://lucaong.github.io/minisearch/) with a pre-generated static search index (`scripts/build-search-index.mjs` → `public/search-index.json`) and live API fallback.
- **Tool Discovery & Workflows** — Browse by `/tools`, `/trending`, `/stacks`, `/random`, or inspect individual tool pages (`/tool/[slug]`) with pricing models (`free`, `freemium`, `paid`, `open-source`) and API availability flags.
- **Side-by-Side Comparison** — Compare tools across pricing, capabilities, and API support via `/compare`.
- **Community Submissions & Admin Panel** — Public tool submission workflow (`/submit`) backed by Supabase RLS and an authenticated moderation dashboard (`/admin`).
- **AI & SEO Ready** — Built-in `robots.ts`, `sitemap.ts`, `public/llms.txt`, and `public/llms-full.txt` with edge-friendly cache headers.
- **Hardened Security Headers** — Enforces `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, and `HSTS` out of the box.

---

## 🛠️ Tech Stack

| Layer                 | Technology                                                      |
| :-------------------- | :-------------------------------------------------------------- |
| **Framework**         | Next.js 16 (App Router)                                         |
| **UI & Styling**      | React 19 + Tailwind CSS v4                                      |
| **Database & Auth**   | Supabase (PostgreSQL with Row-Level Security & `@supabase/ssr`) |
| **Search**            | MiniSearch (`minisearch`) with build-time index generation      |
| **Icons**             | Lucide React (`lucide-react`)                                   |
| **Language**          | TypeScript 5 (Strict Mode)                                      |
| **Deployment Target** | Cloudflare Pages / Edge Runtime                                 |

---

## 📁 Project Structure

```text
crawlers/
├── public/
│   ├── _headers                  # Edge/CDN response headers
│   ├── llms.txt & llms-full.txt  # Machine-readable directory summaries for LLMs
│   └── search-index.json         # Generated static search payload
├── scripts/
│   ├── build-search-index.mjs    # Build-time MiniSearch index generator
│   └── ...                       # Data import, seeding, and verification scripts
├── src/
│   ├── app/
│   │   ├── [section]/[category]/ # Dynamic taxonomy & category routes
│   │   ├── admin/                # Admin login & moderation dashboard
│   │   ├── api/                  # Route handlers (/api/tools, /api/search-index, /api/revalidate)
│   │   ├── compare/              # Side-by-side tool comparison
│   │   ├── stacks/               # Curated AI tool stacks
│   │   ├── submit/               # Community tool submission form
│   │   ├── tool/[slug]/          # Individual tool detail pages
│   │   ├── tools/                # Full directory & category views
│   │   ├── trending/ & random/   # Discovery routes
│   │   ├── changelog/            # Directory changelog
│   │   ├── layout.tsx & page.tsx # Root shell & landing page
│   │   └── robots.ts & sitemap.ts# Dynamic SEO metadata
│   ├── components/               # Modular UI (home, layout, search, terminal, tool, compare, seo, ui)
│   ├── context/                  # React context providers (CompareContext)
│   ├── lib/                      # Supabase clients, cached queries, taxonomy, search client
│   ├── types/                    # Strict TypeScript database & domain types
│   └── middleware.ts             # Request/session middleware
├── supabase/
│   ├── migrations/               # PostgreSQL schema & RLS security migrations
│   └── seed.sql                  # Initial taxonomy & seed data
├── .env.example                  # Environment variable template
├── next.config.ts                # Next.js config, image patterns & security headers
└── package.json                  # Scripts & dependencies
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** `20+`
- **npm** `10+`
- A **Supabase** project (for PostgreSQL + Auth + RLS)

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Copy the example environment file and populate your Supabase credentials:

```bash
cp .env.example .env.local
```

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

> **Note:** Never commit `.env.local` or real service role keys to version control.

### 3. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

### 4. Production Build

`npm run build` automatically runs `prebuild` (`node scripts/build-search-index.mjs`) to generate `public/search-index.json` before compiling the Next.js app:

```bash
npm run build
npm run start
```

---

## 📜 Available Scripts

| Command                | Description                                                       |
| :--------------------- | :---------------------------------------------------------------- |
| `npm run dev`          | Start the Next.js development server                              |
| `npm run build:index`  | Generate the static MiniSearch index (`public/search-index.json`) |
| `npm run build`        | Build search index (`prebuild`) and compile production bundle     |
| `npm run start`        | Start the production Next.js server                               |
| `npm run lint`         | Run ESLint across the codebase                                    |
| `npm run typecheck`    | Run TypeScript type checking (`tsc --noEmit`)                     |
| `npm run format:check` | Check code formatting with Prettier                               |
| `npm run format`       | Auto-format all project files with Prettier                       |

---

## 🔒 Database & Security Architecture

All core tables (`sections`, `categories`, `tags`, `tools`, `tool_tags`, `submissions`, `view_logs`) are defined in `supabase/migrations/` with **Row-Level Security (RLS)** enabled:

- **Public Read:** Active `tools`, `categories`, `sections`, `tags`, and `tool_tags`.
- **Public Insert:** `submissions` (pending review) and `view_logs` (anonymous view tracking).
- **Restricted Write:** Core catalog mutations and moderation actions require authenticated admin/service-role privileges.
