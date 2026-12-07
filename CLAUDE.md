# SLO Spas website

Marketing and catalog site for SLO Spas, the Jacuzzi dealer in San Luis Obispo, CA (also Clearlight saunas
and Covana covers). Family business founded 1986 by Paul Hodgson, now led by his son Dane, who is the
client and sends change requests. Live at https://slospas.com.

Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4, lucide-react icons. Hosted on Netlify with
`@netlify/plugin-nextjs` (`netlify.toml`); pushes to `main` go live, PRs get deploy previews.
GitHub repo is `SLOSPAS/SLO-Spas`.

## Layout
- `src/app/` pages: home, about, catalog, catalog/[slug], contact, projects, reviews, shop, cart.
- `src/data/products.ts` holds all 21 products in 6 categories. Add or edit products there, not in pages.
- `src/components/`: Header, Footer, StructuredData (JSON-LD helper).
- `src/app/contact/page.tsx` is a client component, so its metadata lives in `src/app/contact/layout.tsx`.
- SEO: root metadata with `title.template` in `layout.tsx`; `sitemap.ts` and `robots.ts` are generated;
  `/shop` and `/cart` are disallowed in robots. Product pages carry Product and BreadcrumbList schema,
  the reviews page AggregateRating. Keep this when adding pages.
- Images in `public/images/`. Business facts (address 3035 Broad Street, phone, hours: Mon closed,
  Tue–Fri 10–5, Sat 10–4, Sun by appointment) appear in Header, Footer and StructuredData; change all three.

## Working here
- Check before committing: `npm run lint` and `npx tsc --noEmit`. `npm run build` may fail offline on the
  font download; that is not a code error.
- Next.js 16 differs from older versions. When unsure of an API, read `node_modules/next/dist/docs/`.
- Every page exports `metadata`. Server Components by default.
- No new npm dependencies without a clear need.
- Plain, friendly copy aimed at local hot-tub buyers. Keep the existing look.

## Unattended runs
Change requests may arrive by email and run without a human present. Keep to the request, commit on the
task branch, never push or deploy; a PR is opened for Rob to review.
