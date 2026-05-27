# Celesta Glow — Bulk-Import → Categorize Prompt Template

This is the **exact prompt to paste to E1 after you upload a new product CSV/Excel**.
It tells E1 the full taxonomy so it can route every product end-to-end (niche → category → subcategory → concerns → tags → dedupe → cleanup).

---

## STEP 1 — Reference: What the system has

### Niches (4)
- `skincare` — skin products (cleansers, serums, moisturizers, sunscreens, masks, etc.)
- `cosmetics` — makeup (face / lips / eyes / nails / tools / palettes / kits)
- `haircare` — auto-detected (shampoo, conditioner, hair oil, etc.) — excluded from skincare/cosmetics pages
- `anti-aging` — Celesta Glow flagship line (reserved; only Celesta-Glow-branded anti-aging products keep this niche)

### Skincare Concerns (13 main, each with sub-concerns)
1. **Acne & Breakouts** — Pimples · Cystic Acne · Whiteheads · Blackheads · Hormonal Acne · Acne Scars · Bacne
2. **Pigmentation & Uneven Tone** — Dark Spots · Hyperpigmentation · Melasma · Post-Acne Marks · Uneven Tone · Tanning · Sun Damage
3. **Dryness & Dehydration** — Dry Skin · Flaky Skin · Dehydrated Skin · Rough Texture · Tight Skin Barrier
4. **Oil & Sebum Issues** — Oily Skin · Excess Sebum · Greasy T-zone · Enlarged Pores
5. **Aging Concerns** — Fine Lines · Wrinkles · Sagging Skin · Loss of Elasticity · Crow's Feet · Neck Aging
6. **Sensitivity & Barrier Damage** — Sensitive Skin · Redness · Irritation · Burning · Damaged Barrier · Allergic Reactions
7. **Texture & Pores** — Open Pores · Bumpy Skin · Uneven Texture · Congested Skin
8. **Brightening & Glow** — Dull Skin · Lack of Glow · Tired-Looking Skin
9. **Under Eye Concerns** — Dark Circles · Puffy Eyes · Eye Bags · Fine Lines Under Eyes
10. **Hydration & Barrier Support** — Weak Barrier · Moisture Loss · Skin Repair
11. **Infection & Skin Conditions** — Eczema · Psoriasis · Rosacea · Fungal Acne · Dermatitis
12. **Sun Protection** — UV Damage · Photoaging · Sunburn · Tanning Prevention
13. **Men's Skincare** — Razor Bumps · Ingrown Hair · Post-Shave Irritation

### Skincare Categories (16 main, each with sub-categories)
- **Cleansers** — Face Wash · Gel Cleanser · Foam Cleanser · Cream Cleanser · Oil Cleanser · Micellar Water · Cleansing Balm
- **Exfoliators** — Face Scrub · Chemical Exfoliant · AHA / BHA Exfoliant · Peeling Solution · Enzyme Peel
- **Toners & Mists** — Toner · Face Mist · Hydrating Mist · Exfoliating Toner
- **Serums & Treatments** — Vitamin C / Hyaluronic / Niacinamide / Retinol / Salicylic / Peptide / Brightening / Anti-Acne Serum
- **Moisturizers** — Gel · Cream · Lotion · Night Cream · Barrier Repair Cream
- **Sunscreens** — Gel · Cream · Mineral · Tinted · Spray · Stick
- **Masks & Packs** — Clay · Sheet · Sleeping · Peel-Off · Mud · Hydrating
- **Spot Treatments** — Acne Patch · Spot Corrector · Pimple Gel · Scar Treatment
- **Eye Care** — Eye Cream · Eye Gel · Under-Eye Patch
- **Lip Care** — Lip Balm · Lip Mask · Lip Scrub · Lip Oil
- **Face Oils** — Facial Oil · Overnight Oil · Glow Oil
- **Essences & Ampoules** — Essence · Ampoule · Booster
- **Skin Repair & Barrier Care** — Cica Cream · Ceramide Cream · Recovery Balm
- **Brightening Products** — Pigmentation Cream · Dark Spot Corrector · Glow Cream
- **Anti-Aging Products** — Retinol Cream · Firming Cream · Wrinkle Treatment
- **Body Skincare** — Body Lotion · Body Butter · Body Wash · Body Scrub · Body Oil · Hand Cream · Foot Cream

### Cosmetics Categories (7 main — your final spec)
- **Face (14)** — Face Primer · Concealer · Foundation · Compact · Contour · Loose Powder · Blush · BB & CC Cream · Highlighters · Setting Spray · Makeup Remover · Sindoor · Tinted Moisturizer · Bronzer
- **Lips (8)** — Lipstick · Liquid Lipstick · Lip Crayon · Lip Gloss · Lip Liner · Lip Primer · Lip Plumper · Lip Tint
- **Eyes (10)** — Kajal · Eyeliner · Mascara · Eye Shadow · Eye Brow Enhancers · Eye Primer · False Eyelashes · Eye Makeup Remover · Under Eye Concealer · Contact Lenses
- **Nails (7)** — Nail Polish · Nail Enamel · Nail Art · Nail Care · Nail Strengthener · Cuticle Oil · Nail Polish Remover
- **Tools & Brushes (11)** — Face Brush · Eye Brush · Lip Brush · Brush Sets · Brush Cleaners · Sponges & Applicators · Eyelash Curlers · Tweezers · Sharpeners · Mirrors · Makeup Pouches
- **Multi-Functional Makeup Palettes (5)** — Eye Shadow / Face / Lip / Cheek / All-In-One Palette
- **Makeup Kits & Combos (5)** — Starter / Travel / Bridal / Gift Set / Combo Set

### Filter Tags (auto-applied)
- `bestseller` — top 15% by reviews
- `luxury` — MRP ≥ ₹1,500
- `trending` — rating ≥ 4.5 ★ AND ≥ 200 reviews
- `most_bought` — top 5% by orders (or reviews proxy)
- `new_launch` — top-100 newest OR badge contains "new"
- `manual:<anything>` — admin-pinned, survives reclassify

### Cosmetics Homepage Nav (12 chips, configurable)
Bestseller · New Launch · Bridal Store · Base Makeup Routine · Foundation · Concealer · Eye Shadow · Eyeliner & Kajals · Mascara · Lipstick · Nail Polish · Tools & Brushes

### Cosmetics Promo Sections (3, configurable)
Best Of Makeup · Brands You Will Love · Find Your Perfect Match

---

## STEP 2 — Copy-paste prompt for after bulk uploads

```
I just uploaded a new product file. Please run the full end-to-end taxonomy routing:

1. Import the products into the catalog (from the file I uploaded — confirm the file path / sheet / column mapping with me first if unclear).
2. Auto-classify every product (existing + newly imported) with classify_product:
   - Detect niche (skincare / cosmetics / haircare / anti-aging — flagship Celesta Glow only).
   - Match to a Skincare or Cosmetics category from the canonical taxonomy.
   - Match to a subcategory wherever possible.
   - Tag skincare products with up to 3 concerns.
3. Recompute filter tags (bestseller / luxury / trending / most_bought / new_launch) using the heuristic thresholds — keep any manual: overrides.
4. Run cleanup_empty_taxonomy to auto-deactivate (sub)categories with 0 products and reactivate any that now have products. Do not delete — only toggle is_active.
5. Run dedupe_products to deactivate exact-name duplicates (keep the one with most reviews + highest rating; mark losers with dedup_merged_into).
6. Print a summary table:
   - Niche breakdown (count per niche).
   - Top 20 categories with product counts.
   - List of newly-active subcategories.
   - List of products marked needs_review=true (couldn't classify) — top 30 names so I can spot keyword gaps.
   - Count of products tagged with each filter tag.
   - Dedupe report.
7. Take a screenshot of /cosmetics and /skincare so I can visually confirm the tile counts.

If any subcategory still has 0 products that I expect to be populated, suggest the keyword phrases I should add to taxonomy_canonical.py to catch those products in the next reclassify run.
```

---

## STEP 3 — What runs under the hood

The prompt triggers these endpoints (E1 will call them in order):

1. `POST /api/admin/taxonomy/reset-canonical` — only if the taxonomy version changed (sentinel-gated; safe to call always).
2. Your bulk-import flow (or `POST /api/master-import/...` if you tell me which one to use).
3. `POST /api/admin/taxonomy/reclassify-products` — re-runs classify_product on every product. Auto-cleans empty subcategories at the end.
4. `POST /api/admin/taxonomy/recompute-tags` — recomputes bestseller / luxury / trending / most_bought / new_launch.
5. `POST /api/admin/products/dedupe?dry_run=false` — deactivates exact-name duplicates.
6. Public verification: `GET /api/categories` (only `is_active=True` rows return — empty ones auto-hidden) and `GET /api/cosmetics/home-config`.

---

## STEP 4 — File format I expect

If you have flexibility, please use this CSV/Excel header (any of these column names work — case-insensitive):

| Required | Optional but recommended |
|----------|--------------------------|
| `name` | `description`, `brand` |
| `mrp` (or `price`) | `prepaid_price`, `cod_price`, `discount_percent` |
| | `image_url` (or `main_image`), `image_url_2`, `image_url_3` |
| | `niche` (if you want to force one), `category`, `subcategory` |
| | `concerns` (comma-separated), `tags` (comma-separated, use `manual:` prefix to lock) |
| | `sku`, `stock_qty`, `weight_grams`, `country_of_origin`, `ingredients` |
| | `rating`, `reviews_count`, `badge` |

The classifier reads `name` + `description` + `brand`, so accurate brand + clear product-type words in the name = best routing.

---

## STEP 5 — If a product won't classify

After the reclassify run, the report lists products with `needs_review=true`. You can:
- Add a keyword (e.g. a product-line name like "True Wear" or "Color Pops") to `services/taxonomy_canonical.py` and re-run.
- OR pin the product manually via admin: `PUT /api/admin/products/{slug}` with `{"niche": "cosmetics", "category": "lips", "subcategory": "lipstick"}` — this overrides any auto-classification.

---

## STEP 6 — Brand-aware niche detection (already wired)

These brands automatically lean **cosmetics** when the product name lacks obvious cosmetic keywords:

Lakme · LK · L'Oreal / Loreal · Maybelline · ML · Sugar · Faces Canada · Faces · MAC · Mars · Miss Claire · Huda · ColorBar · Nykaa Cosmetics · Elle 18 · Swiss Beauty · Insight · Blue Heaven · Kay Beauty · Rimmel · Revlon · Chambor · Mamaearth Makeup

Tell me if I should add more — just paste the brand list.
