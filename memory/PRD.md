# Celesta Glow — PRD

## Problem Statement (verbatim)
1. Clone repo `veegalenterprises-sudo/Sd` and replicate `https://build-stage-42.preview.emergentagent.com`.
2. Restructure taxonomy: too many duplicate concerns; need Skincare & Cosmetics niches with clean concerns → categories → subcategories. Auto-link all ~9.7k products to taxonomy. Add filter tags (Bestsellers / Luxury / Trending / Most-bought). Dedupe duplicate items.

## Architecture
- Backend: FastAPI + Motor (MongoDB).
- Frontend: React 19 + CRA/Craco + Tailwind + Radix UI + lucide-react.
- Integrations dormant (Razorpay / Cloudinary / SendGrid / Delhivery / WhatsApp) — keys not yet provided.

## What's been implemented

### Jan 2026 — Initial clone
- Cloned repo into `/app`, installed deps, both services running via supervisor.
- DB contains 7,863 imported products.

### Jan 2026 — Canonical taxonomy (Skincare + Cosmetics)
- New service `/app/backend/services/taxonomy_canonical.py` owns the single-source-of-truth taxonomy.
- **Skincare:** 13 main Concerns (Acne & Breakouts, Pigmentation & Uneven Tone, Dryness & Dehydration, Oil & Sebum, Aging, Sensitivity & Barrier, Texture & Pores, Brightening & Glow, Under Eye, Hydration & Barrier Support, Skin Conditions, Sun Protection, Men's Skincare) — each with `subs` array as user spec'd. Plus Anti-Aging (Flagship) alias.
- **Skincare categories:** 16 (Cleansers · Exfoliators · Toners & Mists · Serums & Treatments · Moisturizers · Sunscreens · Masks & Packs · Spot Treatments · Eye Care · Lip Care · Face Oils · Essences & Ampoules · Skin Repair & Barrier Care · Brightening Products · Anti-Aging Products · Body Skincare) with full sub-categories.
- **Cosmetics categories:** 6 mains (Face · Lips · Eyes · Nails · Tools & Brushes · Makeup Kits & Combos) with 64 subcategories total. Will be refined when user shares her final cosmetics list.
- Total: **14 concerns, 22 categories, 139 subcategories** (down from previously 72/77/179 with duplicates).
- Sentinel `taxonomy_canonical_applied` blocks legacy seeders.

### Jan 2026 — Auto-classification
- `classify_product(name, description, brand)` does longest-keyword matching on the combined text.
- Re-classified all 7,863 products: skincare 3,907 / cosmetics 3,951 / anti-aging 5.
- Products get `niche`, `category`, `subcategory`, `concerns` (up to 3), `needs_review` flag.
- Improved keyword coverage: powder bullet, rouge, kohl, eyeconic, fixer spray, facial foam, etc.

### Jan 2026 — Filter tags
- Heuristic auto-tagger sets `tags`: `bestseller` (top 15% by reviews or badge), `luxury` (MRP ≥ ₹1500), `trending` (rating ≥ 4.5 + reviews ≥ 200), `most_bought` (top 5% by orders/reviews).
- Admin overrides preserved via `manual:` prefix.
- Currently: 1,184 bestsellers, 591 luxury, 5,029 trending.
- New `/api/products?tag=bestseller|luxury|trending|most_bought` filter + standard niche/category/concern/subcategory filters.

### Jan 2026 — Dedupe
- `dedupe_products(dry_run)` collapses by normalized name (lowercase + punctuation strip), keeps the one with most reviews + highest rating, marks losers `is_active=false` + `dedup_merged_into`.
- Currently 0 exact-name duplicates.

### New admin endpoints (all require X-Admin-Token)
- `POST /api/admin/taxonomy/reset-canonical` — full wipe + reseed + reclassify + tag
- `POST /api/admin/taxonomy/reclassify-products` — only reclassify
- `POST /api/admin/taxonomy/recompute-tags` — only recompute filter tags
- `POST /api/admin/products/dedupe?dry_run=true|false` — dedupe duplicates

## Backlog
- **P0:** User to share final Cosmetics taxonomy list — refine the 6 cosmetics categories accordingly.
- **P0:** User to share the ~9.7k product CSV/Excel — current DB has 7,863; new import will reclassify on insert.
- **P1:** Frontend tag-rail UI (Bestsellers / Luxury / Trending / Most-bought) on category pages.
- **P1:** Hook reclassifier into `bulk_import_service` so new imports auto-classify.
- **P1:** Admin UI to set `manual:tag` overrides.
- **P2:** Add API keys for Razorpay / Cloudinary / SendGrid / Delhivery / WhatsApp.
