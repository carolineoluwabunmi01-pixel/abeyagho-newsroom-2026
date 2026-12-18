# Abeyagho Multimedia — Newsroom CMS upgrade

This package contains a custom public news website plus a Cloudflare Worker API, D1 database schema, R2 image storage and a multi-user admin dashboard.

## Important before deployment
- This is a replacement build, not a direct edit of your live Cloudflare project. Download/keep a copy of your current site before replacing it.
- Your free `*.pages.dev` address can remain. A custom domain is not required.
- The package is source code; it is not live until you configure and deploy it in your Cloudflare account.
- Do not share Cloudflare passwords, API tokens, setup tokens or admin passwords in chat.
- The admin dashboard has roles: `admin`, `editor`, `reporter`. Admins can manage accounts; editors/admins can publish/edit/delete; reporters can sign in and view the dashboard but cannot publish/edit in this starter release. Adjust permissions before giving staff access.
- Configure HTTPS and keep all secrets private. Use strong unique passwords and enable Cloudflare account MFA.

## Cloudflare resources to create
1. Create a D1 database named `abeyagho-newsroom`.
2. Create an R2 bucket named `abeyagho-media`.
3. Install Node.js on a computer, then install Wrangler: `npm install -g wrangler`. Sign in with `wrangler login`.
4. Create the D1 database and R2 bucket from the Cloudflare dashboard.
5. Put the D1 database ID into `wrangler.toml` in place of `REPLACE_WITH_YOUR_D1_DATABASE_ID`.
6. Run `wrangler d1 execute abeyagho-newsroom --remote --file=src/schema.sql` to create the tables.
7. Add the D1 and R2 bindings to the Pages project settings (or keep the matching bindings in `wrangler.toml`). The binding names must be `DB` and `MEDIA`.
8. Set Pages Functions secrets `SESSION_SECRET` and `ADMIN_SETUP_TOKEN` in Cloudflare Dashboard → Workers & Pages → your Pages project → Settings → Variables and Secrets. Use long random values; do not put them in public files.
9. Deploy the project with `wrangler pages deploy public --project-name abeyagho-multimedia`. Keep the `functions/` and `src/` folders alongside `public/` when running the deploy command so Wrangler includes the Pages Functions. This deploys the new site to a Pages project and gives it a `pages.dev` address. You can attach your existing custom Pages domain later if you have one.

## First administrator setup
After the Pages Functions and bindings are live, send a POST request to `/api/setup` with JSON:
`{"name":"Your name","email":"your-admin-email","password":"a-long-unique-password-of-at-least-14-characters","token":"YOUR_ADMIN_SETUP_TOKEN"}`

This is a one-time endpoint: it refuses to create another first admin once a user exists. Use a private API client or Cloudflare's authenticated testing interface; never put the setup token in public website code. After setup, sign in at `/admin/`.

## Publishing
- Sign in at `/admin/`.
- Choose **Write article**, enter headline, category, byline, summary and story.
- Choose **Save article** to publish or **Save draft** to keep it unpublished.
- Upload a featured image (maximum 8 MB; R2 must be connected).
- Use **Team management** to create additional staff accounts.

## Current implementation notes / limitations
- Public articles are fetched from the API. Search UI is a starter placeholder and needs a search endpoint before launch.
- Article body is plain text with line breaks, not a rich-text editor; do not paste untrusted HTML.
- This starter includes account creation but not account deactivation, password reset, audit logs, scheduled publishing, multi-factor login or rich media galleries. Add these before operating at scale.
- Image URLs are served through the Worker `/media/` route.
- For production use, configure rate limiting/WAF rules for login and setup endpoints, backups for D1 and R2, and test all permissions before inviting staff.
- The first admin setup token should be rotated/removed after initial account creation if you add a dedicated setup-disable control; until then keep it secret.
