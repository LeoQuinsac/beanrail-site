# Beanrail landing site

Static marketing site (roadmap 3.3): `index.html` (pitch, pricing, comparison,
quickstart), `status.html` (3.6), `privacy.html` (required for the Shopify App
Store listing, 3.2 — have it reviewed by counsel before submission), `blog/`
(content channel, plan §7: comparison article + agency automation playbook).

## Live preview (no deploy needed)

The app serves a copy of these files at `/site` (canonical copies in
`code/public/`). After editing a file here, refresh the copy with
`npm run sync:landing` (run in `code/`). Preview: `https://<app-host>/site`.

## Deploy

Any static host works (Cloudflare Pages, Netlify, Vercel, or Fly static):

- `index.html` → `https://beanrail.com`
- API docs stay on the app host at `/docs` (linked from the landing).
- DNS: CNAME `beanrail.com` → your static host; the app keeps its own host.

One-command path (Cloudflare Pages, after `npx wrangler login`):

    npx wrangler pages deploy landing --project-name beanrail

⚠️ Blocked until the beanrail.com domain is attached to a Cloudflare/Netlify/
Vercel account with the right DNS access.

## App-only routes (`_redirects`)

`_redirects` (Cloudflare Pages / Netlify) forwards app-only paths linked from
the landing — `/docs`, `/docs/quickstart`, `/openapi.json`, `/support`,
`/portal` — to the API app host (`https://api.beanrail.dev` by default).
Before going live, replace `api.beanrail.dev` with the real app host in
`_redirects` **and** in the quickstart snippet of `index.html`.

## Content checklist before launch

- [ ] Replace `api.beanrail.dev` in the quickstart with the real API host.
- [x] Wire the "Get your API key" CTA → `/docs` → `_redirects` → app host.
- [x] Blog index at `blog/index.html` (links are relative, so they work both
  under `/site` on the app host and at the root of the static host).
- [ ] Add real testimonials from the first pilots.
- [x] Blog index live — add a changelog when shipping major releases.

## Live now: GitHub Pages mirror

`https://leoquinsac.github.io/beanrail-site/` mirrors the same files (repo
`LeoQuinsac/beanrail-site`). A `404.html` bridges app-only paths (`/docs`,
`/portal`, `/support`, `/openapi.json`) to the app host — update `APP_HOST`
there when the tunnel URL changes, and remove the bridge once beanrail.com is
deployed with `_redirects`.
