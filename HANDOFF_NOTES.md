# What Changed — Handoff Notes

This is a targeted upgrade of your existing site, not a rebuild. Everything you had
(multi-currency, multi-language, cart/wishlist, the AI concierge chat) is untouched and
still works. Below is what was added, what was deliberately left out and why, and where to
look when you're ready to continue.

## Added this pass

**Navigation & search**
- Mega menu on desktop (hover "All Collections" in the header)
- Breadcrumbs on shop, product, and compare pages
- Rebuilt search: autocomplete dropdown with product image/price/quick-add, recent search
  history (localStorage), and a natural-language "Ask our AI stylist" fallback that calls a
  real AI endpoint (see below) when a typed query doesn't match anything directly
- Rotating announcement bar at the very top — edit the array in `src/data/site-config.ts`

**Shopping**
- Quick View modal on every product card (eye icon)
- Compare Products (scale icon, up to 4) — floating bar + full `/compare` page
- Advanced filters on `/shop`: fabric, occasion, quick chips for New/Best Sellers, in
  addition to the existing category/price/size/color filters
- "Complete the Look," "You May Also Like" recommendation rails on the product page and
  homepage — all computed client-side from category/occasion/fabric overlap, no backend
  needed
- Recently Viewed tracking, shown on the homepage for returning visitors
- Toast confirmations on Add to Cart with "View Bag" action, everywhere a product can be added

**Product pages**
- Full spec sheet per product: occasion, pattern, sleeve style, fit, care instructions,
  country of origin (in an accordion, so the page doesn't get bloated)
- Out-of-stock / unavailable-variant handling: sizes and colors marked unavailable are
  grayed out and disabled rather than hidden, with a "Notify Me" capture form
- Structured data (JSON-LD) on the product page and site-wide for SEO

**Business accuracy fixes**
- The site was showing a Mumbai, India address and a placeholder Indian phone number on
  the Contact page, and "free shipping in India" copy throughout — all replaced with your
  real details (Flushing NY, 646-579-5142, ambreen@anqargroup.com, 8am–10pm EST), pulled
  from one file: `src/data/site-config.ts`
- Default currency switched to USD (still fully switchable — 9 currencies were already
  supported, they just weren't defaulted to USD)
- The AI concierge's system prompt referenced India-only shipping/returns; corrected

## Deliberately NOT built, and why

I did not fabricate:
- **Customer reviews, star ratings, or review counts.** Fake social proof is a real
  liability, not just a nice-to-have you're missing.
- **"Only 2 left!" urgency messaging with made-up numbers.** The UI for this is fully
  wired up (`stock` field on each product in `src/data/products.ts`) — it's just left
  blank. Fill in real counts per SKU and "Only X left" / "Selling Fast" badges appear
  automatically, everywhere in the app, with no other code changes.
- **A real admin dashboard, real order tracking with carriers, real customer accounts,
  abandoned-cart emails, back-in-stock emails/SMS, live payment or shipping integration.**
  These all need a real database, auth, and an email/SMS provider — none of which exist in
  this codebase yet. Building a fake version of any of these would look like a working
  feature and not be one, which is worse than not having it.

## The one genuinely new piece of infrastructure: AI search

Your AI concierge chat was already wired to a real model via the Lovable AI Gateway. I used
that same connection to add natural-language product search
(`src/routes/api/smart-search.ts`) — type something like "red wedding saree under $500" in
the search bar and, when there's no direct text match, it asks the model to pick from your
actual catalog (it's hard-constrained to only return real SKUs, never invented ones) and
shows you why. This is real and working today, not a mockup.

## Picking this up later

- **Product photography**: every product still has one photo. The gallery UI
  (`getProductImages` in `src/data/products.ts`, used on the product page) already
  supports an `images: string[]` array per product — add more angles/colors there and the
  page will show them automatically.
- **Real inventory**: set `stock` on any product in `src/data/products.ts`.
- **Admin dashboard / real backend**: this is the real next phase, and it's a genuinely
  different scope of project (database, auth, an actual admin UI). Worth doing as its own
  focused effort rather than bolted on.
