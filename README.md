# americankingdoms-projectsite

Shared KCC newsletter drafting and [signup handler source](https://github.com/VincentDN/kcc-internal/tree/main/tools/newsletter/shopify-signup) now live in KCC Internal. This repository deploys its own Cloudflare Pages site and local function copy using `source:ak_projectsite`. Sync shared handler updates here as part of a reviewed deployment.
The project website for https://american-kingdoms.com/

## Roadmap notes (raise these next time we pick up site work)

- **Full interactive map, for both the AK site and the TDS site.** The
  current `/medieval-america-map/` atlas (this repo) is still alpha —
  see the dated entries in `medieval-america-map/README.md` for its
  current feature set and known follow-ups (panning bounds, label
  density, etc). TDS (The Divided States) is a separate sister site, not
  in this repo (`VincentDN/dividedstates-projectsite`); it now has a
  first alpha of its own, live (linked from nav/footer/a homepage promo,
  no longer orphaned) at `/world-map/` (three-faction 1940 civil-war
  map per its "Declassified" faction lore, see that repo's
  `world-map/README.md`), with a provisional/unconfirmed state-to-faction
  border split. Worth
  scoping what "full interactive" means for each site long-term (zoom
  depth, submap coverage, mobile parity) rather than assuming either
  atlas's approach transfers directly to the other.
- **Every flag should be purchasable via a direct link to its Flagmaker
  product page**, not just the generic collection link. Right now every
  "Purchase a flag on Flagmaker & Print" link (main site, world atlas
  details panel, Massachusetts submap panel) points at the same
  `https://flagmaker-print.com/collections/alt-history-flags` collection
  URL regardless of which territory/flag is showing. Territories already
  carry a `flag` image path in `medieval-america-map/data/territories.geojson`;
  they'd need a matching Flagmaker product URL (new property, e.g.
  `flagShopUrl`) to link each territory's own flag straight to checkout
  instead of the collection page.

## Newsletter signup

The email box in the Connect section posts to `/api/subscribe`, a Cloudflare
Pages Function (`functions/api/subscribe.js`) that subscribes the address to
Shopify Mail by setting marketing consent on the matching Shopify customer via
the Shopify Admin GraphQL API. No email addresses are stored in this repo or
on Cloudflare; Shopify remains the only list.

The `#newsletterModal` popup (opened after 40s, or by clicking the footer
eagle) uses the same inline form. The hero and dev-diaries "Join the
Newsletter" links still point to `kaisercatcinema.com/newsletter`; they were
left as-is and can be pointed at the inline form later if wanted.

This requires four variables set on the Cloudflare Pages project (Settings →
Environment variables), never committed to the repo:

- `SHOPIFY_STORE_DOMAIN` (Text) — e.g. `kaisercatcinema.myshopify.com`
- `SHOPIFY_CLIENT_ID` and `SHOPIFY_CLIENT_SECRET` (Secret) — from the custom
  app's API credentials page in the Shopify Dev Dashboard, with the
  `read_customers` and `write_customers` Admin API scopes configured.
- `SHOPIFY_SOURCE_TAG` (Text) — `source:ak_projectsite` on this project. Every
  subscriber who signs up here gets tagged with this in Shopify, so you can
  filter/segment customers by which site brought them in.

Since January 1, 2026 Shopify custom apps no longer hand out a permanent
`shpat_` token — instead the Function exchanges the Client ID/Secret for a
short-lived (~24h) access token on every request via the `client_credentials`
OAuth grant.

See `.dev.vars.example` for local development with `wrangler pages dev`.

## Conversion tracking

Two Cloudflare dashboard features, no build step or extra script tags needed:

- **Cloudflare Web Analytics** — pageviews, referrers and Core Web Vitals.
  Enable it on the Pages project: **Workers & Pages → this project → Metrics
  → Web Analytics → Enable**. Cloudflare injects the beacon on the next
  deployment; nothing to add here.
- **Cloudflare Zaraz** — the actual conversion events (newsletter signups,
  video plays, outbound clicks to the Shopify-backed merch/flag stores).
  Enable it on the zone that fronts this site (american-kingdoms.com →
  **Zaraz → Enable**), add a destination tool there (e.g. Google Analytics
  4), then create an **Event** trigger for each name below and point it at
  that tool. The page already calls `zaraz.track(name, props)` at every
  conversion point via the `track()` helper in the inline `<script>`; the
  calls no-op safely until Zaraz is turned on, so no further code changes
  are needed:
  - `newsletter_signup` — `{ form }`, fired on a successful `/api/subscribe` response.
  - `video_play` — `{ title, embed }`, fired when a video facade is activated.
  - `outbound_click` — `{ url, label, section }`, fired on any click through
    to `kaisercatcinema.com` or `flagmaker-print.com` (the purchase funnel,
    which completes off-site on Shopify).
