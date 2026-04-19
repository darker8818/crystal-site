# Crystal Next SEO Starter

A production-ready **Next.js App Router** starter for a crystal jewelry brand site.

## What is included

- Brand-first homepage
- About and contact pages
- Dynamic guide pages for informational SEO
- Dynamic collection pages for commercial SEO
- Author profile pages for trust signals
- Programmatic `robots.txt`
- Programmatic `sitemap.xml`
- JSON-LD schema for organization, website, breadcrumb, article, FAQ, and collection pages
- Sample content files in JSON
- Vercel-ready project structure

## Why this stack

- **Next.js App Router** gives you native metadata support, dynamic page metadata, and metadata files like `robots` and `sitemap`.
- **Vercel** is the easiest deployment target for Next.js.
- **Cloudflare** should be used for DNS and security, not as a reverse proxy in front of Vercel for the main site.

## Quick start

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Environment variables

Copy `.env.example` to `.env.local` and update the values:

```bash
cp .env.example .env.local
```

Set:

- `NEXT_PUBLIC_SITE_URL`
- `NEXT_PUBLIC_BRAND_NAME`

## Content editing

Replace the sample JSON files in:

- `content/brand/brand.json`
- `content/authors/*.json`
- `content/guides/*.json`
- `content/collections/*.json`

## Launch on Vercel

1. Push this project to GitHub.
2. Import the repo into Vercel.
3. Add environment variables in the Vercel project settings.
4. Add your domain in Vercel Domains.
5. Point Cloudflare DNS to Vercel using the records Vercel shows for your domain.
6. Keep Cloudflare proxying **off** at first for the main site DNS records.

## Recommended Cloudflare setup

Use Cloudflare for:

- DNS
- SSL mode management
- WAF and bot protection
- Optional rate limiting

Avoid putting Cloudflare as a full reverse proxy in front of Vercel unless you have a very specific reason and know the tradeoffs.

## SEO checklist before launch

- Replace all sample copy with real brand content
- Add original product photography
- Add product data to collection pages
- Add policy pages: shipping, returns, privacy, terms
- Connect Google Search Console
- Submit your sitemap URL
- Add Pinterest-ready vertical images to guide pages

## Suggested next upgrades

- CMS integration
- product data source
- automated content workflow
- email capture / quiz funnel
- analytics and event tracking
