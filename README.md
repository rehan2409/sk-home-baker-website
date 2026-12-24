# SK Home Baker — Production Website

Full source code for the SK Home Baker production cake-shop website
(Malad East, Mumbai): 100% eggless, FSSAI-approved custom celebration
cakes, homemade chocolates, pistachio bomboloni, snack boxes and Nikah
favours.

- Instagram: [@sk_home_baker](https://www.instagram.com/sk_home_baker/)
- YouTube: [@skhomebaker](https://www.youtube.com/@skhomebaker)
- WhatsApp / phone: +91 99879 50426
- Address: Near Bharat Medical, Sanjay Nagar, MBH Colony, Pathan Wadi,
  Malad East, Mumbai, Maharashtra 400097
- Rated 4.9 on Google · Pre-order only, 48 hours prior

## Features

- **No payment option anywhere.** Every order and enquiry is saved to
  the database and handed off to the baker's WhatsApp with all details
  pre-filled.
- Customers pick a cake, **weight in kg** (0.5 / 1 / 1.5 / 2 / 3 kg or
  custom), flavour, message on the cake, needed date/time, occasion,
  pickup or delivery, their name and **mobile number**.
- **Custom thank-you screen** naming the exact cake ordered, how many
  kg, the customer's number and the order code.
- 48-hour pre-order rule: orders inside the window are flagged urgent
  (not blocked) so the baker can still accept them on WhatsApp.
- Prices are enquiry-based ("Price on enquiry") until the owner sets a
  price-per-kg / flat price in Admin; then estimates and coupon
  discounts show, always labelled indicative — final price is confirmed
  on WhatsApp.
- **Admin mode** (PIN-protected, no default PIN — the site owner sets
  it on first open): products with device photo upload, price-per-kg,
  kg options and flavours, percent/flat coupons, orders & enquiries
  with customer phone numbers and kg details, order status flow,
  analytics (orders, kg baked, estimates, views, top products) and
  store settings. Everything is saved in the database.

## Project structure

```
client/
  index.html            Page shell, title/meta
  build.mjs             Client bundle entry (SDK-owned bundling)
  tsconfig.json
  src/
    App.tsx             Storefront: menu, bag, checkout-to-WhatsApp,
                        enquiry form, thank-you screen
    Admin.tsx           Admin: PIN login/setup, products, coupons,
                        orders, analytics, settings
    api.ts              Typed RPC client for the server actions
    shared.ts           Image asset map, INR/kg formatting, wa.me links
    main.tsx            React root
    theme.css           Tailwind v4 theme tokens (light + dark)
    globals.d.ts        Asset module declarations
    assets/*.webp       Illustrative bakery imagery (replaceable with
                        the baker's own photos in Admin)
server/
  tsconfig.json
  src/
    actions.ts          All server actions: storefront, orders,
                        enquiries, coupons, PIN-protected admin,
                        analytics, catalogue/settings seed logic
    schema.ts           Drizzle schema: products, coupons, orders,
                        order_items, settings, events
drizzle/
  0001_initial.sql
  0002_bakery_store_tables.sql
  meta/_journal.json
package.json            Dependencies and build/typecheck scripts
bun.lock                Lockfile
bunfig.toml             Bun install config
tsconfig.base.json      Shared TypeScript config
space.json              Muse Space metadata (name, slug, entry)
icon.webp               App icon
```

The catalogue seed (14 products from the shop's Instagram themes, all
"Price on enquiry", plus store settings) lives in
`server/src/actions.ts` (`SEED_PRODUCTS`, `DEFAULT_SETTINGS`,
`seedStore` / `ensureSeed`) and runs once, only when the store is
empty. No customer data, orders, database files or credentials are in
this repository.

## Tech stack

- React 19 + TypeScript (strict), Tailwind CSS v4
- TanStack Query for server state, Recharts for admin analytics
- Zod-validated typed server actions (`server/src/actions.ts`)
- Drizzle ORM over SQLite (`server/src/schema.ts`, `drizzle/*.sql`)
- Bun as package manager / bundler

## Running / deploying

This project is a **Muse TypeScript Space**: the live production site
runs on the Muse runtime, which provides `@hatch/space-sdk` (typed
actions, `ctx.db`, `ctx.blobs` for photo uploads, viewer identity and
query invalidation), the SQLite database, and the build/audit pipeline.
`package.json` therefore references the SDK as
`file:/opt/hatch/skills/spaces/ts-runtime/dist/space-sdk.tgz`, a path
that only exists inside that runtime.

Inside the Muse runtime:

```bash
bun install
bun run typecheck   # client + server
bun run build       # server bundle + client bundle
```

To self-host outside Muse you would need to replace the SDK layer:
serve `client/` with any static host/bundler, re-implement the actions
in `server/src/actions.ts` behind your own HTTP API (the action
signatures and Zod schemas are the contract), provide a SQLite (or
other SQL) database using `drizzle/*.sql`, and blob/file storage for
Admin photo uploads. No environment variables are required by the
current code.

First-time setup on a fresh database: run the migrations, call the
`seedStore` action once to insert the catalogue and settings, then
open Admin as the site owner and set the admin PIN (there is no
default PIN).

## Notes

- Menu photos are illustrative of the shop's styles until the baker
  uploads her own cake photos in Admin.
- The business phone/WhatsApp number and address in the seed settings
  are the shop's public contact details, shown on the storefront.
