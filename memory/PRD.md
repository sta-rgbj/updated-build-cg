# Celesta Glow — PRD

## Problem Statement (verbatim)
1. Clone repo `veegalenterprises-sudo/Sd` and replicate `https://build-stage-42.preview.emergentagent.com`.
2. Restructure taxonomy: clean Skincare & Cosmetics niches with concerns → categories → subcategories. Auto-link ~9.7k products. Add filter tags (Bestsellers / Luxury / Trending / Most-bought / New Launch). Dedupe duplicates. Differentiate products properly.

## Architecture
- Backend: FastAPI + Motor (MongoDB).
- Frontend: React 19 + CRA/Craco + Tailwind + Radix UI.
- Integrations dormant (Razorpay / Cloudinary / SendGrid / Delhivery / WhatsApp).

## What's been implemented

### Jan 2026 — Repo clone
- Cloned `veegalenterprises-sudo/Sd`, installed deps, both services running.
- DB contains 7,863 imported products.

### Jan 2026 — Canonical taxonomy (v3 = final Cosmetics spec)
- New service `services/taxonomy_canonical.py` = single source of truth.
- **Skincare:** 13 main Concerns (Acne · Pigmentation · Dryness · Oil & Sebum · Aging · Sensitivity · Texture & Pores · Brightening · Under Eye · Barrier · Skin Conditions · Sun Protection · Men's) — each with `subs` array. Plus Anti-Aging (Flagship) alias.
- **Skincare categories:** 16 (Cleansers · Exfoliators · Toners & Mists · Serums & Treatments · Moisturizers · Sunscreens · Masks & Packs · Spot Treatments · Eye Care · Lip Care · Face Oils · Essences & Ampoules · Skin Repair & Barrier Care · Brightening Products · Anti-Aging Products · Body Skincare).
- **Cosmetics categories (USER'S FINAL SPEC):** 7 mains — Face (14 subs) · Lips (8 subs) · Eyes (10 subs) · Nails (7 subs) · Tools & Brushes (11 subs) · Multi-Functional Makeup Palettes (5 subs) · Makeup Kits & Combos (5 subs).
- Total: 14 concerns, 158 categories (parents+children for frontend hub), 135 subcategories.
- Sentinel `taxonomy_canonical_version=2026-01-cosmetics-v3` gates re-seeding.

### Jan 2026 — Auto-classification
- `classify_product(name, description, brand)` does longest-keyword matching with composite-name handling (e.g. "BB & CC Cream" → matches "bb cream", "cc cream", "bb", "cc").
- Brand-aware niche hint (Lakme/Maybelline/Sugar/Faces/MAC/etc. → cosmetics).
- All 7,863 products re-classified: skincare 2,817 / cosmetics 5,041 / anti-aging 5.
- Subcategory population: 25+ subcats with real product counts (Lipstick 682, Nail Polish 460, Foundation 350, Eye Shadow 176, Eye Shadow Palette 62, Setting Spray 22, etc.).
- `needs_review=true` flag on unmatched products for admin curation.

### Jan 2026 — Filter tags
- Heuristic auto-tagger: `bestseller`, `luxury` (₹1500+), `trending`, `most_bought`, `new_launch` (top-100 newest + badge contains "new").
- Admin overrides preserved via `manual:` prefix.
- Currently: 1,184 bestsellers · 591 luxury · 5,029 trending · 394 most_bought · 108 new_launch.
- `/api/products?tag={tag}` for filtering.

### Jan 2026 — Cosmetics homepage config
- `COSMETICS_FEATURED_NAV` (12 chips: Bestseller · New Launch · Bridal Store · Base Makeup Routine · Foundation · Concealer · Eye Shadow · Eyeliner & Kajals · Mascara · Lipstick · Nail Polish · Tools & Brushes).
- `COSMETICS_PROMO_SECTIONS` (Best Of Makeup · Brands You Will Love · Find Your Perfect Match).
- Public `GET /api/cosmetics/home-config` · Admin `PUT /api/admin/cosmetics/home-config` for edits.

### Jan 2026 — Dedupe
- `dedupe_products(dry_run)` collapses by normalized name. Currently 0 exact-name duplicates.

### Backend filter improvement
- `/api/products?category={slug}` now matches the parent category OR child subcategory slug, so the Cosmetics hub tile counts (e.g. `?category=foundation`) work even though products are stored as `category=face-makeup, subcategory=foundation`.

## New endpoints (require X-Admin-Token unless noted)
- Public `GET /api/cosmetics/home-config`
- `PUT /api/admin/cosmetics/home-config`
- `POST /api/admin/taxonomy/reset-canonical`
- `POST /api/admin/taxonomy/reclassify-products`
- `POST /api/admin/taxonomy/recompute-tags`
- `POST /api/admin/products/dedupe?dry_run=true|false`

## Backlog
- **P0:** Send the ~9.7k product CSV/Excel — current DB has 7,863; new import will auto-classify on the way in.
- **P1:** Frontend — render the Featured Nav strip (12 chips) and the 3 Promo Sections on `/cosmetics`. Backend ready; UI not yet wired.
- **P1:** Hook the reclassifier into `bulk_import_service` so future imports auto-classify on insert.
- **P1:** Admin UI to flip `manual:tag` overrides + view `needs_review=true` products.
- **P2:** Razorpay / Cloudinary / SendGrid / Delhivery / WhatsApp API keys.
- **P2:** Shade-finder backend for "Find Your Perfect Match" section.
