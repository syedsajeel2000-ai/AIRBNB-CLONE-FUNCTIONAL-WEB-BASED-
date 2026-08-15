# Nestly — Airbnb-Inspired Rental Property Platform

**CWI Task 37** — a complete, fully functional web application for searching, viewing and booking
rental properties, inspired by Airbnb. Search homes → view results → filter & sort → view property
details → pick dates & guests → book → save to the database → get an instant confirmation.

## ✨ Features

- **Homepage** — hero search bar, property categories, featured stays, top-rated stays, popular
  destinations, trust bar and a professional footer.
- **Search** — destination, check-in, check-out and guest count with full validation (non-empty
  location, dates not in the past, check-out after check-in, valid guests). Every search is stored.
- **Results page** — search summary, live filters (price range, property type, rating, rooms,
  amenities), sorting (recommended, price low→high, price high→low, best rated) and a friendly
  _No properties found_ state with _Clear Filters_ / _Modify Search_ actions.
- **Property details** — image gallery with a working lightbox (click, enlarge, prev/next, keyboard
  arrows), full description, amenities, house rules, check-in/out info, cancellation policy and
  real reviews with ratings.
- **Booking flow** — pick dates & guests, enter guest details (validated), review a live price
  breakdown (`price × nights + taxes + service fee = total`), confirm, persist to the database,
  and receive a **"Booking Confirmed! 🎉"** popup with a **unique confirmation number** (e.g.
  `AIR-2026-839201`). Database failures show a **"Booking Failed"** popup with a _Try Again_ button.
- **My Bookings** — every reservation made on the device, with confirmation number, dates, guests,
  price, status and cancellation.
- **Categories** — apartments, houses, villas, cabins, beachfront and luxury stays, all clickable
  into filtered search results.
- **Support** — real FAQ and contact information.
- **Responsive** — desktop (filter sidebar, large search bar), tablet and mobile (hamburger menu,
  stacked search fields, filter drawer, single-column cards). No horizontal overflow from 320px up.
- **Animations** — scroll-reveal sections, parallax hero, 3D card tilt, smooth transitions and a
  confetti confirmation popup (all disabled automatically for reduced-motion users).

## 🛠️ Tech stack

- **React 19 + TanStack Start (SSR) + TanStack Router + TanStack Query**
- **Vite 8 + TypeScript (strict) + Tailwind CSS v4 + shadcn/ui** component library
- **Supabase (Postgres)** — properties, property reviews, bookings and search history
- **Server functions** (`createServerFn`) for all data access — no separate backend process
- **Local fallback data layer** — when no Supabase credentials are configured the app runs on an
  in-memory + on-disk store seeded with the exact same 42 properties, so the whole flow (including
  booking persistence and My Bookings) works in a bare checkout.

## 📁 Project structure

```
src/
  components/
    layout/          Header, Footer
    property/        SearchForm, PropertyCard, PropertyFilters, PropertySort, PropertyGallery,
                     PropertyAmenities, GuestSelector, DateRangePicker, ReserveCard, BookingForm,
                     BookingSummary, BookingConfirmationModal, ListingSections, LoadingState, ErrorState
    ui/              shadcn/ui primitives (dialog, calendar, slider, select, sheet, …)
  data/              properties.seed.ts — the 42-property seed dataset (mirrors the SQL seed)
  hooks/             use-reveal, use-parallax, use-tilt animation hooks
  integrations/      Supabase clients (anon + service-role), auth middleware
  lib/               properties.functions.ts (server functions), property-utils, search-schema,
                     property-types, my-bookings, img, format, utils
  routes/            index (/), properties (/properties), property.$id (/property/:id),
                     booking.$propertyId (/booking/:id), booking.confirmation.$reference,
                     bookings (/bookings), categories (/categories), support (/support)
supabase/migrations/ SQL schema + seed data + hardening migration
```

## 🚀 Getting started

```bash
npm install
npm run dev        # http://localhost:8080
```

> Node 20+ is required. The project ships both `bun.lock` and `package-lock.json`.

## 🔐 Environment variables

Copy `.env.example` to `.env`:

```
SUPABASE_URL=your-supabase-url
SUPABASE_PUBLISHABLE_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

**Supabase is optional.** Without these variables the app automatically uses the local fallback
data layer (seeded with the same 42 properties; bookings persist to `.data/local-store.json`).
With them, all property, review, search and booking data lives in Supabase.

## 🗄️ Database setup

The schema lives in `supabase/migrations/` and is applied in order:

1. `…_ff173b3d…sql` — initial hotel tables (replaced by later migrations)
2. `…_593d1707…sql` — car tables (replaced by later migrations)
3. `…_74f6f415…sql` — **the property platform**: `properties`, `property_reviews`, `bookings`,
   `searches` tables + RLS policies + grants + seed data (42 properties, 168 reviews)
4. `…_nestly_hardening.sql` — idempotent `set_updated_at` trigger function + performance indexes

Apply them with the Supabase CLI from the project root:

```bash
supabase link --project-ref <your-project-ref>
supabase db push
```

### Database tables

| Table              | Purpose         | Key columns                                                                                                                                                                                                                                                                  |
| ------------------ | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `properties`       | Rental listings | name, type, city, country, address, description, images[], amenities[], tags[], price_per_night, rating, review_count, max_guests, bedrooms, beds, bathrooms, house_rules[], check_in_time, check_out_time, cancellation_policy, latitude, longitude, featured, available    |
| `property_reviews` | Guest reviews   | property_id, author, author_location, rating, comment                                                                                                                                                                                                                        |
| `bookings`         | Reservations    | confirmation_number (unique), property_id, property_name, property_image, property_location, check_in, check_out, nights, adults, children, guests, price_per_night, subtotal, taxes, fees, total, first_name, last_name, email, phone, special_requests, status, created_at |
| `searches`         | Search history  | location, check_in, check_out, guests, created_at                                                                                                                                                                                                                            |

`properties` and `property_reviews` are publicly readable (RLS `SELECT` for `anon`); all writes go
through server functions using the service-role client, keeping secrets out of the browser.

## 🔍 How search works

The search form validates location / check-in / check-out / guests, then navigates to
`/properties?location=…&checkIn=…&checkOut=…&guests=…`. The results route calls the
`searchProperties` server function, which:

1. loads properties from the data layer (Supabase or local store),
2. matches them against the destination (city / country / address), guest capacity and availability,
3. records the search in the `searches` table,
4. returns the matches, which are filtered and sorted client-side for instant interaction.

## 🎚️ How filters & sorting work

- **Price** — dual-thumb range slider + min/max inputs, backed by the dataset's real price bounds.
- **Property type** — checkboxes for Apartment, House, Villa, Cabin, Condo, Guesthouse, Loft, Studio.
- **Rating** — any / 3+ / 4+ / 4.5+ / 5 stars.
- **Rooms & amenities** — minimum bedrooms/bathrooms and amenity checkboxes (WiFi, pool, parking…).
- **Sorting** — Recommended, Price: Low to High, Price: High to Low, Best Rated.

All of them recompute the visible results instantly from the dynamic property data — nothing is
visual-only.

## 🛏️ How booking works

1. On the property details page, pick dates and guests and press **Reserve** (or use the Reserve
   button on any card).
2. On the booking page, review the live price breakdown — `price per night × nights = base`,
   plus taxes (12%) and service fee (10%) — and complete the validated guest form.
3. Press **Confirm Booking**: the `createBooking` server function re-validates everything, computes
   the total, generates a unique `AIR-YYYY-######` confirmation number and persists the booking.
4. Success → **"Booking Confirmed! 🎉"** popup with the confirmation number and full summary.
   Failure → **"Booking Failed"** popup with a _Try Again_ button.
5. The booking appears under **My Bookings** and on the receipt page
   (`/booking/confirmation/:reference`), and can be cancelled.

## 🧪 Testing the full flow

```
HOME → enter destination → pick check-in → pick check-out → set guests → Search
→ results → apply price filter → apply type filter → apply rating filter
→ sort price low→high → sort best rated → open a property
→ view gallery → description → amenities → reviews
→ pick dates & guests → Reserve → enter guest details → verify nights & total
→ Confirm Booking → confirmation popup with unique number → My Bookings shows it
```

## 📦 How to build

```bash
npm run build      # production build (SSR + client) into .output/
npm run preview    # preview the production build
npm run lint       # eslint + prettier checks
npx tsc --noEmit   # strict typecheck
```

## ☁️ How to deploy

The project builds a Nitro server bundle (`.output/`) that deploys to Cloudflare Workers (the
default target — `nodejs_compat` is already enabled) or any Nitro-compatible host.

**Cloudflare Workers (free):**

```bash
npm run deploy      # builds, then: cd .output && npx wrangler deploy
```

The first run opens your browser to log in to Cloudflare (`npx wrangler login`). You get a
public HTTPS URL like `https://tanstack-start-ts.<your-subdomain>.workers.dev` — share that
link anywhere (Facebook, WhatsApp, email). OG images/tags are already configured for rich link
previews. The free plan covers ~100k requests/day.

> Tip: if the deploy asks for a name/route, accept the defaults — the Worker name is
> `tanstack-start-ts` and the `workers.dev` subdomain must be enabled in your Cloudflare
> dashboard → Workers & Pages → your worker → Settings.

**Database on the host:**

- **With Supabase configured** (recommended): set `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` and
  `SUPABASE_SERVICE_ROLE_KEY` on the host — Cloudflare dashboard → your Worker → Settings →
  Variables, or `npx wrangler secret put SUPABASE_SERVICE_ROLE_KEY`. Bookings persist in
  Postgres for everyone.
- **Without Supabase:** the app falls back to its local demo store, which is seeded per-request
  and does **not** persist across requests on serverless hosts — fine for a demo of the UI and
  flow, but bookings will not survive page refreshes. Use Supabase for real persistence.

## 📄 License

MIT — see [LICENSE](./LICENSE).

> Demo project: no real payment is taken and no real reservation is made.
