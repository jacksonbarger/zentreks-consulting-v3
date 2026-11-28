# Moving zentreks.ai from Vercel to Cloudflare Workers

The site now builds for Cloudflare Workers with the OpenNext adapter
(`@opennextjs/cloudflare`). Verified locally with `wrangler dev`: every page,
the case-study/insight routes, sitemap, robots, the OG image, the security
headers/CSP from `proxy.ts`, and the `/api/contact` + `/api/subscribe` routes
(including the same-origin 403 check).

## Code changes
- `wrangler.jsonc` and `open-next.config.ts`: Worker config (`zentreks-consulting`).
- `package.json`: `preview`, `deploy`, `upload`, `cf-typegen` scripts.
- `app/opengraph-image.tsx`: dropped `runtime = "edge"` (OpenNext runs everything on the Workers runtime; edge-flagged routes fail).
- `next.config.ts`: `images.unoptimized = true`. Unsplash URLs already carry `w`/`q` params, so there's no need for the Next image optimizer or a paid Cloudflare Images binding.

## Cutover steps (about 15 minutes)
1. **Connect the repo.** Cloudflare dashboard → Workers & Pages → Create → Import a repository → `zentreks-consulting-v3`.
   - Build command: `npx opennextjs-cloudflare build`
   - Deploy command: `npx opennextjs-cloudflare deploy`
   - Production branch: `main` (or this branch while testing)
2. **Secrets** (Worker → Settings → Variables and Secrets), copied from Vercel → Project → Settings → Environment Variables:
   `RESEND_API_KEY`, `CONVERTKIT_API_KEY`, `CONVERTKIT_FORM_ID`, `NOTIFICATION_EMAIL`, `NOTIFICATION_FROM`.
   Also add `NEXT_PUBLIC_CAL_LINK` under **Build** variables, because `NEXT_PUBLIC_*` values are baked in at build time.
3. **Test** on the `*.workers.dev` URL: submit the contact form and the newsletter signup, and confirm both founders get the email.
4. **Point the domain.** zentreks.ai's DNS is already on Cloudflare. In DNS, delete the `A`/`CNAME` records for `zentreks.ai` and `www` that point at Vercel (`76.76.21.21` / `cname.vercel-dns.com`). Leave the MX/TXT/DKIM email records alone. Then Worker → Settings → Domains & Routes → add the custom domains `zentreks.ai` and `www.zentreks.ai`. Expect a minute or two of downtime.
5. **www → apex redirect.** Rules → Redirect Rules → `www.zentreks.ai/*` → `https://zentreks.ai/${1}`, 301.
6. **zentreksconsulting.com** (currently GoDaddy DNS): Cloudflare → Add a domain → import the existing records → switch the nameservers at GoDaddy to the two Cloudflare gives you. Then add a Redirect Rule: all of `zentreksconsulting.com` and `www` → `https://zentreks.ai/${1}`, 301. Keep any Resend/email records the import brings over.
7. **Retire Vercel.** Once both domains serve from Cloudflare, remove the domains from the Vercel project, disconnect its Git integration so `main` pushes stop deploying there, then delete the project.
