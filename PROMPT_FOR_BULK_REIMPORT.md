# Celesta Glow — FINAL Bulk-Import Prompt Template

This is the **exact prompt to paste to E1 after every product upload**. It contains:
- The complete taxonomy reference (every niche · concern · category · subcategory · tag).
- The 7-step routing instructions.
- The deletion / cleanup rules (what gets auto-hidden vs. kept).
- The dedup rules.
- What to do with products that don't fit.

---

## ⚠ Deletion / cleanup rules — READ THIS FIRST

Nothing in the taxonomy is ever **deleted from the database**. Instead, we use `is_active=true/false`:

- After every classify run, `cleanup_empty_taxonomy` walks every (sub)category and:
  - **Sets `is_active=false`** on any (sub)category with **0 products** → it disappears from the cosmetics/skincare hub UI and shop nav.
  - **Sets `is_active=true`** on any (sub)category that previously had 0 and now has ≥1 product → it reappears automatically.
- **Parent categories** stay active if EITHER the parent itself OR any of its children has products.
- **Products are never deleted** by the cleanup. Dedup deactivates exact-name duplicates (keeps the row with most reviews+rating) — losers get `dedup_merged_into=<keeper_slug>`.
- The category page also auto-shows "No products yet" instead of returning 404 if a product manually pins to a deactivated subcategory.

---

## 📚 Complete taxonomy reference

### Niches (4)
| Slug | Description |
|------|-------------|
| `skincare` | Cleansers, serums, moisturizers, sunscreens, masks, body skincare |
| `cosmetics` | Makeup (face / lips / eyes / nails / tools / palettes / kits) |
| `haircare` | Auto-detected (shampoo / conditioner / hair oil / serum / spray / mask / gel / color / pack / scalp) — excluded from the skincare/cosmetics pages |
| `anti-aging` | Celesta Glow flagship line — preserved only for Celesta-Glow-branded anti-aging products |

### Skincare Concerns (13 main, each with sub-concerns nested as `subs` array)

| # | Main concern (slug) | Sub-concerns |
|---|---------------------|--------------|
| 1 | `acne-breakouts` | Pimples · Cystic Acne · Whiteheads · Blackheads · Hormonal Acne · Acne Scars · Bacne |
| 2 | `pigmentation` | Dark Spots · Hyperpigmentation · Melasma · Post-Acne Marks · Uneven Tone · Tanning · Sun Damage |
| 3 | `dryness` | Dry Skin · Flaky Skin · Dehydrated Skin · Rough Texture · Tight Skin Barrier |
| 4 | `oil-sebum` | Oily Skin · Excess Sebum · Greasy T-zone · Enlarged Pores |
| 5 | `aging` | Fine Lines · Wrinkles · Sagging Skin · Loss of Elasticity · Crow's Feet · Neck Aging |
| 6 | `sensitivity` | Sensitive Skin · Redness · Irritation · Burning · Damaged Barrier · Allergic Reactions |
| 7 | `texture-pores` | Open Pores · Bumpy Skin · Uneven Texture · Congested Skin |
| 8 | `brightening-glow` | Dull Skin · Lack of Glow · Tired-Looking Skin |
| 9 | `under-eye` | Dark Circles · Puffy Eyes · Eye Bags · Fine Lines Under Eyes |
| 10 | `barrier-support` | Weak Barrier · Moisture Loss · Skin Repair |
| 11 | `skin-conditions` | Eczema · Psoriasis · Rosacea · Fungal Acne · Dermatitis |
| 12 | `sun-protection` | UV Damage · Photoaging · Sunburn · Tanning Prevention |
| 13 | `mens-skincare` | Razor Bumps · Ingrown Hair · Post-Shave Irritation |

Plus alias `anti-aging` (flagship Celesta Glow line).

### Skincare Categories (16 main, 75 sub-categories total)

| Category (slug) | Sub-categories |
|-----------------|----------------|
| `cleansers` | face-wash · gel-cleanser · foam-cleanser · cream-cleanser · oil-cleanser · micellar-water · cleansing-balm |
| `exfoliators` | face-scrub · chemical-exfoliant · aha-exfoliant · bha-exfoliant · peeling-solution · enzyme-peel |
| `toners-mists` | toner · face-mist · hydrating-mist · exfoliating-toner |
| `serums-treatments` | vitamin-c-serum · hyaluronic-acid-serum · niacinamide-serum · retinol-serum · salicylic-acid-serum · peptide-serum · brightening-serum · anti-acne-serum |
| `moisturizers` | gel-moisturizer · cream-moisturizer · lotion · night-cream · barrier-repair-cream |
| `sunscreens` | gel-sunscreen · cream-sunscreen · mineral-sunscreen · tinted-sunscreen · spray-sunscreen · stick-sunscreen |
| `masks-packs` | clay-mask · sheet-mask · sleeping-mask · peel-off-mask · mud-mask · hydrating-mask |
| `spot-treatments` | acne-patch · spot-corrector · pimple-gel · scar-treatment |
| `eye-care` | eye-cream · eye-gel · under-eye-patch |
| `lip-care` | lip-balm · lip-mask · lip-scrub · lip-oil |
| `face-oils` | facial-oil · overnight-oil · glow-oil |
| `essences-ampoules` | essence · ampoule · booster |
| `barrier-care` | cica-cream · ceramide-cream · recovery-balm |
| `brightening-products` | pigmentation-cream · dark-spot-corrector · glow-cream |
| `anti-aging-products` | retinol-cream · firming-cream · wrinkle-treatment |
| `body-skincare` | body-lotion · body-butter · body-wash · body-scrub · body-oil · hand-cream · foot-cream |

### Cosmetics Categories (7 main, 60 sub-categories total) — final user spec

| Category (slug) | Sub-categories |
|-----------------|----------------|
| `face-makeup` (Face — 14) | face-primer · concealer · foundation · compact · contour · loose-powder · blush · bb-cc-cream · highlighters · setting-spray · makeup-remover · sindoor · tinted-moisturizer · bronzer |
| `lips` (Lips — 8) | lipstick · liquid-lipstick · lip-crayon · lip-gloss · lip-liner · lip-primer · lip-plumper · lip-tint |
| `eyes` (Eyes — 10) | kajal · eyeliner · mascara · eye-shadow · eyebrow-enhancers · eye-primer · false-eyelashes · eye-makeup-remover · under-eye-concealer · contact-lenses |
| `nails` (Nails — 7) | nail-polish · nail-enamel · nail-art · nail-care · nail-strengthener · cuticle-oil · nail-remover |
| `tools-brushes` (Tools & Brushes — 11) | face-brush · eye-brush · lip-brush · brush-sets · brush-cleaners · sponges-applicators · eyelash-curlers · tweezers · sharpeners · mirrors · makeup-pouches |
| `multi-palettes` (Multi-Functional Makeup Palettes — 5) | eye-shadow-palette · face-palette · lip-palette · cheek-palette · all-in-one-palette |
| `makeup-kits` (Makeup Kits & Combos — 5) | starter-kit · travel-kit · bridal-kit · gift-set · combo-set |

### Filter Tags (auto-applied)

| Tag | Rule |
|-----|------|
| `bestseller` | Top 15% by reviews_count OR badge="Bestseller" |
| `luxury` | MRP ≥ ₹1,500 |
| `trending` | rating ≥ 4.5★ AND reviews_count ≥ 200 AND not bestseller |
| `most_bought` | Top 5% by orders_count (or reviews if no orders) |
| `new_launch` | Top-100 newest by created_at OR badge contains "new" |
| `manual:*` | Admin-pinned, survives every reclassify |

### Cosmetics Homepage Featured Nav (12 chips)
`Bestseller` · `New Launch` · `Bridal Store` · `Base Makeup Routine` · `Foundation` · `Concealer` · `Eye Shadow` · `Eyeliner & Kajals` · `Mascara` · `Lipstick` · `Nail Polish` · `Tools & Brushes`

### Cosmetics Promo Sections (3)
`Best Of Makeup` · `Brands You Will Love` · `Find Your Perfect Match`

### Brands that auto-lean cosmetics
Lakme · LK · L'Oreal / Loreal · Maybelline · ML · Sugar · Faces Canada / Faces · MAC · Mars · Miss Claire · Huda · ColorBar · Nykaa Cosmetics · Elle 18 / Elle18 · Swiss Beauty · Insight · Blue Heaven · Kay Beauty · Rimmel · Revlon · Chambor · Mamaearth Makeup

---

## 🎯 FINAL PROMPT — copy-paste this after every bulk upload

```
I uploaded a new product file at <path-or-attachment> (sheet: <sheet-name-or-blank>).
Run the FULL Celesta Glow taxonomy routing end-to-end:

1) IMPORT — Read the file, map columns to product fields
   (name, description, brand, mrp, prepaid_price, image_url, sku, stock_qty,
   rating, reviews_count, badge, optional niche/category/subcategory/concerns/tags).
   Confirm only if a required column is ambiguous. Insert via the existing
   bulk-import route. Do not import obvious duplicates by name.

2) CLASSIFY — Run POST /api/admin/taxonomy/reclassify-products on the entire
   catalog (existing + newly imported). The classifier:
   - Detects niche: skincare / cosmetics / haircare / anti-aging (flagship only).
     Definitive cosmetics keywords (concealer/foundation/lipstick/mascara/kajal/
     blush/bronzer/highlighter/contour/nail polish/sindoor/BB-CC/9to5/setting-
     spray/eye-shadow/etc.) ALWAYS beat soft skincare ingredient words (Vit C /
     Niacinamide / Hyaluronic). Hair products go to niche=haircare.
   - Routes to one of the 16 skincare or 7 cosmetics categories (full list above).
   - Picks a subcategory wherever a keyword matches; leaves null + sets
     needs_review=true if nothing matches.
   - Tags skincare products with up to 3 concerns from the 13 main concerns.
   - Brand-aware niche hint (Lakme/Maybelline/Sugar/Elle18/Faces/MAC/Swiss
     Beauty/etc. lean cosmetics).

3) RECOMPUTE TAGS — Run POST /api/admin/taxonomy/recompute-tags.
   Keeps manual: overrides. Sets bestseller / luxury / trending /
   most_bought / new_launch per the heuristics above.

4) CLEANUP — Run POST /api/admin/taxonomy/cleanup-empty.
   - Sets is_active=false on every subcategory with 0 products → hidden from
     /cosmetics, /skincare, the hub UI, and category nav menus.
   - Sets is_active=true on subs that now have ≥1 product → re-shown.
   - Parents stay active if at least one child OR the parent itself has products.
   - NEVER deletes rows. Only toggles is_active. Idempotent.

5) DEDUPE — Run POST /api/admin/products/dedupe?dry_run=false.
   - Collapses products with identical normalized names.
   - Keeps the row with most reviews + highest rating.
   - Sets is_active=false on losers and stamps dedup_merged_into=<keeper_slug>.
   - NEVER deletes rows.

6) REPORT — Print:
   - Imported count, total products now, niche breakdown.
   - Top 20 categories with product counts.
   - Newly-activated subcategories (with counts) and newly-deactivated subs.
   - Top 30 products with needs_review=true so I can spot keyword gaps.
   - Counts per filter tag.
   - Dedupe summary: groups found, products deactivated.

7) SCREENSHOTS — Take a screenshot of /cosmetics, /skincare, and a couple of
   category pages (/category/foundation, /category/lipstick) so I can visually
   confirm tile counts updated and empty tiles are hidden.

If a subcategory I expect to be populated is still at 0 products, suggest the
exact keyword phrases I should add to services/taxonomy_canonical.py so the
next reclassify catches those products.
```

---

## 🛠 If you want a quick variant

For just **re-routing existing products** (no new file):

```
Re-route my entire catalog: reclassify-products → recompute-tags → cleanup-empty → dedupe (live).
Then print the report and screenshot /cosmetics and /skincare.
```

For just **fixing a specific subcategory** that's still empty:

```
Subcategory "<slug>" is still at 0 products but I expect ~X products to be there.
Show me the top 30 products with needs_review=true whose names look like they
should fit there, suggest keyword phrases to add to taxonomy_canonical.py,
add them, and re-run reclassify-products + cleanup-empty.
```

For **manual pinning of a single product**:

```
PUT /api/admin/products/<slug> with {"niche":"cosmetics","category":"lips","subcategory":"lipstick","tags":["manual:bestseller","manual:bridal-pick"]}
```

---

## 📂 File-format recommendations

| Required | Recommended |
|----------|-------------|
| `name` | `description`, `brand` (drives classifier accuracy) |
| `mrp` | `prepaid_price`, `cod_price`, `discount_percent` |
| | `image_url`, `image_url_2`, `image_url_3` |
| | `niche`, `category`, `subcategory` (force override if you want) |
| | `concerns` (comma-separated), `tags` (comma-separated; `manual:` prefix to lock) |
| | `sku`, `stock_qty`, `weight_grams`, `country_of_origin`, `ingredients` |
| | `rating`, `reviews_count`, `badge` |

Column names are case-insensitive. The classifier reads `name` + `description` + `brand` so accurate product-type words in the name = best routing.

---

## 🔧 Brand-cleanup endpoint (extra)

`POST /api/admin/products/cleanup-bad-brands?dry_run=true|false`

Repairs any brand value that's:
- A sheet/tab/page/column/row name (e.g. `Sheet27`, `Sheet 2`, `Tab1`, `Page3`)
- An empty / "nan" / "null" / "unknown" / "n/a" / "-" / "tbd" string
- A purely numeric string (`123`)
- A short letter+number code (`a1`, `b2`)

For each match it tries to extract the real brand from the product name's first word(s) using the known-brand list (Too Faced, Fenty Beauty, Charlotte Tilbury, Huda Beauty, Lakme, Maybelline, Sugar, Colorbar, Nykaa, Swiss Beauty, MAC, Mars, etc.). If no known brand matches the prefix → sets brand=None so the product card hides the brand row cleanly instead of showing garbage.

Already runs automatically at the end of every `POST /api/admin/taxonomy/reclassify-products`. You only need to call it directly if you want to inspect what would change (`dry_run=true`) or re-run after adding a new brand name to `_KNOWN_BRAND_PREFIXES`.
