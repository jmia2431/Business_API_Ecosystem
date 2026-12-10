# Business API Repository

This Next.js 16 project is ready to deploy to Vercel. It recreates the original API Repository catalog and fixes an issue where submissions disappeared after a refresh. New records appear as published once Supabase saves them successfully.

## Features

- A bundled catalog of 56 APIs that remains available when Supabase is disconnected
- Search and filters for category, status, and company
- API details, one-click endpoint copying, official documentation links, and CSV export
- Public API submissions that publish as soon as they are saved
- Separate fields for English display names and official names in their original languages
- Nine standard authentication categories and a separate authentication details field
- Supabase persistence, a field allowlist, URL and length validation, duplicate checks, a honeypot field, and basic in-process rate limiting
- Responsive layout, keyboard controls, focus management, and a social sharing preview image

## Project structure

```text
app/
  api/apis/route.ts    # Server endpoints for reading and adding APIs
  data/apis.json       # 56 bundled API records
  globals.css          # Sitewide styles
  layout.tsx           # Page metadata and root layout
  page.tsx             # Home page
components/
  api-repository.tsx   # Catalog, record details, and submission form
lib/
  types.ts             # Types, enums, and legacy data normalization
public/
  og.png               # Social sharing preview image
schema.sql             # Supabase schema and row-level security
```

## 1. Set up the Supabase tables

1. Open your Supabase project.
2. Go to **SQL Editor** and create a query.
3. Paste and run the contents of [`schema.sql`](./schema.sql).
4. Go to **Project Settings → API Keys** and create a new server-side secret key.

Keep the secret key out of GitHub and use a server-only variable name without the `NEXT_PUBLIC_` prefix. Replace any key that was exposed or revoked.

## 2. Run locally

Copy `.env.example` to `.env.local` and fill in the values on your own machine.

```env
SUPABASE_URL=https://lkkbaljosnmtswpohrkv.supabase.co
SUPABASE_SECRET_KEY=sb_secret_your_new_server_only_key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

Install the dependencies and start the development server.

```bash
pnpm install
pnpm dev
```

Open `http://localhost:3000` in your browser.

## 3. Push to an empty GitHub repository

Run these commands from the project directory and replace the example URL with your own GitHub repository URL.

```bash
git init
git add .
git commit -m "Create Business API Repository"
git branch -M main
git remote add origin https://github.com/YOUR-NAME/YOUR-REPOSITORY.git
git push -u origin main
```

You can also choose **uploading an existing file** on GitHub. Upload only `app`, `components`, `lib`, `public`, and the source and configuration files at the project root. Exclude `node_modules`, `.next`, and `.env.local`.

## 4. Deploy to Vercel

1. In Vercel, choose **Add New → Project**.
2. Import your GitHub repository. Vercel automatically detects Next.js as the framework preset.
3. Add the following variables under **Environment Variables**.
   - `SUPABASE_URL`
   - `SUPABASE_SECRET_KEY`
   - `NEXT_PUBLIC_SITE_URL` (optional for the initial deployment, then set it to the deployed site URL)
4. Select **Deploy**.
5. Redeploy from Vercel after changing any environment variables.

After deployment, any visitor can submit APIs. Successful submissions are saved to Supabase as `Published`, appear immediately in the public catalog, and remain visible after a refresh. The catalog merges the 56 bundled records with the database records and deduplicates them by company and API name. A submission with the same company and API name cannot overwrite a bundled record.

## Security notes

- Only the server-side route at `app/api/apis/route.ts` uses `SUPABASE_SECRET_KEY`.
- Send newer `sb_secret_*` keys only in the `apikey` header. They are not bearer JWTs.
- Browsers have no Supabase write permissions. The server validates submission fields before saving.
- The current `Map`-based rate limiter applies to a single running instance. Before promoting the site publicly, configure Vercel WAF or Cloudflare Turnstile and use a persistent, shared rate limiter with atomic updates.
- Anyone with the Vercel link can submit and publish immediately because the app has no sign-in or manual review. For internal use, limit who receives the link. Restore moderation or add authentication before opening the site to the public.
