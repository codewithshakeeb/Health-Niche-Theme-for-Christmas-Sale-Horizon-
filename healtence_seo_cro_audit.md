# Healtence.com — Comprehensive Ecommerce SEO, Technical, CRO/UX, AEO/GEO & YMYL Audit

**Store:** `https://healtence.com/` (Shopify Online Store 2.0)  
**Operator:** Kinwood LLC, Daniels, West Virginia, USA  
**Audit Date:** December 2, 2026  
**Primary Market:** United States | **Secondary Markets:** CA, UK, AU, DE, FR, NL, NZ  

---

## Missing Inputs & Verification Status

The following requested inputs were **not provided** in the audit brief. All findings that depend on live runtime metrics, private account data, or uninspected theme files are explicitly marked **`[Needs verification]`** rather than guessed:

1. **Google PageSpeed Insights (Mobile & Desktop)** for Homepage, 1 Collection page, and 1 Product page *(no live CWV numbers, TBT, FCP, TTFB, or third-party script payload sizes)*.
2. **Shopify Theme Source Code** (`theme.liquid`, `sections/`, `snippets/`, `assets/`) *(exact Liquid render loops, app-block injections, and existing schema implementation)*.
3. **Google Search Console (GSC) Data** *(index coverage, crawl stats, CWV field data, manual actions, and query impressions)*.

*Note: A live web index check (`site:healtence.com`) returned **0 indexed URLs** in Google Search as of December 2, 2026. Confirm indexation status immediately in GSC.*

---

## Executive Summary & Scorecard

**Overall Audit Score: 35 / 100** *(Critical Intervention Required)*

Healtence.com has a clear commercial niche (at-home pain relief and mobility) and solid baseline policies (30-day returns, $50 free US shipping threshold, $4.90 flat rate). However, the storefront currently suffers from **severe YMYL/FTC compliance exposure, broken trust signals, and structural SEO/UX debt** that collectively prevent organic rankings, block Google Merchant Center (GMC) approval, and suppress conversion rate.

| Section | Score / 100 | Status |
|---|---:|---|
| 1. Technical SEO | 42 | Critical issues (`http://` og:image, 0 indexed pages, slug bloat, Markets) |
| 2. On-Page SEO & Content | 35 | Keyword-stuffed titles, thin/duplicate SKU copy, missing guides/blog |
| 3. Keyword Research & Market Targeting | 45 | High cannibalization risk across collections; no symptom-based targeting |
| 4. Schema / Structured Data | 30 | Missing/incomplete Merchant Listing schema; review count mismatch risk |
| 5. AEO (Answer Engine Optimization) | 25 | No structured PAA/direct-answer blocks on collections or PDPs |
| 6. GEO (Generative Engine Optimization) | 20 | No `llms.txt`, weak entity footprint, no citable testing/expert data |
| 7. E-E-A-T, Trust & YMYL Compliance | 28 | Unsubstantiated medical claims + perpetual "50% off" & stale BFCM banner |
| 8. Page Speed & Core Web Vitals | 38 | Oversized 1500–3840px images, `removebg` PNGs `[PSI Needs verification]` |
| 9. Mobile UX & UI Audit | 44 | Stacked bars, literal `[placeholder]` copy, duplicate labels, card clutter |
| 10. Styling / Design System / Brand | 40 | AI-generated leaf logo + discount-heavy UI reads as generic dropshipping |
| 11. CRO & Analytics | 48 | Good $50 shipping threshold; lacks bundles, honest urgency, Consent v2 check |
| 12. Local / Off-Page & Authority | 22 | Zero organic authority, no third-party review footprint or PR links |
| **Overall Weighted Average** | **35 / 100** | **High-priority remediation required before scaling paid or organic** |

### Top 5 Critical Issues
1. **FDA/FTC & Google Merchant Center Suspension Risk (YMYL & Deceptive Pricing):** Medical disease claims (`"arthritis"`, `"osteoarthritis"`, `"migraine relief"`, `"spinal traction"`, `"slimming"`, blood glucose/EMS devices) combined with perpetual `"SAVE 50%"` on nearly every SKU and a live `"Up to 70% off" Black Friday` banner in December 2026 violate [FTC Deceptive Pricing Guides (16 CFR Part 233)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-B/part-233) and [Google Merchant Center Misrepresentation](https://support.google.com/merchants/answer/6150127?hl=en) / [Healthcare & Medicines policies](https://support.google.com/merchants/answer/6150151?hl=en).
2. **Homepage vs. Product Review Count Mismatch (`4.87 ★ (14,870)` vs. `1–100`):** Displaying 14,870 aggregate reviews on the homepage while individual PDPs show 1–100 reviews creates a severe discrepancy under [Google Review Snippet Policies](https://developers.google.com/search/docs/appearance/structured-data/review-snippet) and FTC endorsement rules.
3. **Zero Organic Indexation & Technical Leaks:** `site:healtence.com` returns 0 indexed pages, `og:image` uses insecure `http://`, product handles are keyword-stuffed, and Shopify Markets shows `"Norway USD $"` currency/locale mismatches.
4. **Visible Broken Copy & Dropship Trust Killers:** Literal square-bracket placeholders (`[foot massagers and compression tools]`, `[massagers, heating pads, and support braces]`), duplicated UI labels (`"Shop Shop"`, `"Our Policies Our Policies"`), and an AI-generated filename logo (`Gemini_Generated_Image…`) destroy buyer trust on mobile.
5. **No Editorial Authority or Symptom-Based Content Funnel:** Across 400+ SKUs, there is no blog/guide hub, no sizing/fit guides, no medical/PT reviewer attribution, and severe keyword cannibalization between overlapping collections.

---

## Section 1: Technical SEO (Score: 42 / 100)

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| Sitewide (`google:search`) | `site:healtence.com` returns 0 indexed URLs | Store is invisible in Google Search; could be password-locked, `noindex`, or unsubmitted | Critical | Verify store is not password-protected; remove any `noindex` meta in `theme.liquid`; submit `https://healtence.com/sitemap.xml` in Google Search Console `[Needs verification]` | S | Enables organic crawling and indexation |
| Sitewide (`<head>`) | `og:image` uses `http://` instead of `https://` | Mixed content warning; social platforms and AI crawlers may reject or fail to render insecure OG images | High | Update `social-meta-tags.liquid` to enforce `https:` protocol (`{{ page_image \| image_url: width: 1200 \| prepend: 'https:' }}`) | S | Fixes mixed content; improves social/AI preview rendering |
| Sitewide (`robots.txt`) | Default Shopify `robots.txt` may allow crawling of `/search`, `?sort_by=`, `?filter.*`, and `?variant=` | Crawl budget waste on 400+ SKUs; faceted filter combinations create thin/duplicate index bloat | High | Create `templates/robots.txt.liquid` to disallow `/*?sort_by=*`, `/*?grid=*`, `/*?filter.*`, `/search`, and `/cart` while preserving AI search bots (see Section 6) | S | Eliminates parameter bloat and focuses crawl budget on canonical PDPs/collections |
| Collection & Product URLs | Duplicate product paths (`/collections/knee-supports/products/x` vs `/products/x`) | Splits internal link equity if theme links to collection-scoped URLs | Medium | In `card-product.liquid`, change `{{ card_product.url \| within: collection }}` to `{{ card_product.url }}` and verify `<link rel="canonical" href="{{ canonical_url }}">` | S | Consolidates internal PageRank to canonical `/products/` URLs |
| Product URLs (`/products/*`) | Extremely long, keyword-stuffed URL handles | Truncated in SERPs, spammy signal, harder to share, brittle if titles change | Medium | Enforce clean 3–5 word handles for new SKUs (e.g., `/products/copper-knee-compression-sleeve`). For existing indexed URLs, only shorten if 301 redirects are mapped in Shopify URL Redirects | M | Cleaner SERP appearance and stronger topical focus |
| Shopify Markets / International | Sells in 8+ currencies (AUD, CAD, GBP, EUR, DKK, SEK, CHF, NZD) with `"Norway USD $"` bug | Incorrect currency/country pairing confuses users & Google; missing or misconfigured `hreflang` causes cross-market cannibalization | High | Audit Shopify Markets: use subfolder routing (`/en-ca`, `/en-gb`, `/en-au`) for English variants with distinct `hreflang`, remove or fix `"Norway USD $"` (use NOK or disable Norway), and add `x-default` pointing to US `/` | M | Prevents US/CA/UK/AU duplicate content and fixes checkout currency trust |
| Navigation & Architecture | 5 parent menus, 19 children; missing breadcrumbs on PDPs/collections | Users and crawlers lack hierarchical context; click depth to some of 400+ SKUs may exceed 3–4 clicks `[Needs verification]` | Medium | Add semantic BreadcrumbList HTML + JSON-LD on collections and PDPs; flatten deep SKUs into sub-collections and add collection-to-collection cross-links | M | Improves crawlability, UX orientation, and SERP breadcrumb rich results |
| Headings (`H1`–`H3`) | Hidden or duplicate `H1` tags (common in Shopify announcement/logo wrappers) `[Needs verification]` | Dilutes primary keyword signal for crawlers and breaks screen-reader hierarchy | Medium | Ensure logo uses `<span>` or `<div>` (not `<h1>`), and each template renders exactly one visible `<h1>` | S | Clarifies primary page topic for Google and assistive tech |
| `/search` & `/cart` | Internal search and cart pages may lack `noindex` `[Needs verification]` | Thin utility pages waste crawl budget and can appear in index | Medium | Add `{% if template.name == 'search' or template.name == 'cart' %}<meta name="robots" content="noindex, follow">{% endif %}` in `theme.liquid` | S | Keeps low-value utility pages out of Google's index |
| `<head>` metadata | Empty `<meta name="theme-color" content="">` | Minor HTML hygiene defect affecting mobile browser chrome | Low | Populate with primary brand hex (e.g., `#0F4C5C`) in `theme.liquid` | S | Cleaner mobile browser UI |

---

## Section 2: On-Page SEO & Content (Score: 35 / 100)

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| Product Pages (400+ SKUs) | Extremely long, keyword-stuffed product titles repeated in H1, alt text, and link text | Triggers spam/over-optimization signals, truncates in SERPs at ~60 chars, hurts mobile readability | Critical | Separate **Product H1** (clean, 4–7 words) from **SEO Title** (via Shopify Search Engine Listing or metafield formula) | M | +15–25% organic CTR and cleaner UX |
| Collection Pages (`/collections/*`) | Missing intro copy above grid, buying guide below grid, and collection FAQs | Pure product-grid collections rarely rank for competitive commercial terms ("best knee sleeve") | High | Add 60–90 word intro above grid + 400–600 word buying guide & 6-question FAQ accordion below grid (via collection metafields) | M | Unlocks rankings for category-level commercial keywords |
| Product Pages | Likely supplier/AliExpress-style thin or duplicate descriptions; missing sizing, materials, who-it's-for, care | Fails E-E-A-T and causes high bounce/return rates | Critical | Standardize PDP template sections: Overview, Key Specs & Materials, Interactive Size Chart, Who It's For / Who Should Avoid, How to Use & Care | L | Higher conversion rate, fewer sizing returns, unique indexable copy |
| Catalog (400+ SKUs) | Near-duplicate listings (e.g., two cervical pillow listings) | Causes internal keyword cannibalization and dilutes link/review signals | High | Merge near-identical variants into one canonical product with color/style swatches, or differentiate clearly (e.g., "Contour Memory Foam" vs. "Inflatable Traction") and 301-redirect retired URLs | M | Consolidates authority and reviews onto winning SKUs |
| Missing Hub Pages | No `/blogs/guides` hub, no `/pages/size-guide`, no "How to Choose" guides | Zero informational top-of-funnel traffic; no internal linking engine to support commercial collections | High | Launch `/blogs/guides` with 20-article content cluster (see Deliverable 6) and dedicated `/pages/size-guide` | L | Builds topical authority and internal link equity |
| Homepage & Sitewide | Literal bracket placeholders (`[foot massagers and compression tools]`, `[massagers, heating pads, and support braces]`) & `"Shop Shop"` / `"Our Policies Our Policies"` | Immediate credibility loss; signals unfinished template | Critical | Remove brackets, convert into clean internal links to `/collections/massagers` and `/collections/heating-pads`, and fix duplicate nav/footer labels | S | Immediate trust and UX improvement |

### Product Title Formula
- **H1 / Storefront Product Name (4–7 words):** `[Brand/Line Optional] + [Core Material/Feature] + [Product Type]`  
  *Example:* `Copper-Infused Knee Compression Sleeve`
- **SEO `<title>` Tag (50–60 chars):** `[Product Type + Key Benefit/Use Case] | Healtence`  
  *Example:* `Copper Knee Compression Sleeve for Joint Support | Healtence`

### Rewritten Title Tags & Meta Descriptions (Deliverable 3)

| Page Type / URL | Current Title (Observed/Pattern) | Recommended SEO Title (≤60 chars) | Recommended Meta Description (140–155 chars) |
|---|---|---|---|
| **Homepage** `/` | Healtence — Clinical-grade therapeutic essentials *(approx.)* | `Healtence | At-Home Pain Relief Braces, Sleeves & Recovery` | `Shop breathable back braces, knee sleeves, cervical pillows & heat therapy. Free US shipping over $50 and 30-day returns from Kinwood LLC.` |
| **Collection 1** `/collections/knee-supports` | Knee Supports \| Healtence | `Knee Braces & Compression Sleeves for Support | Healtence` | `Find breathable knee compression sleeves, patella straps, and hinged supports for daily comfort and active recovery. Free US shipping $50+.` |
| **Collection 2** `/collections/back-spine-supports` | Back & Spine Supports \| Healtence | `Lumbar Back Braces & Posture Correctors | Healtence` | `Support your lower back and posture at work or home with adjustable lumbar belts, posture correctors, and ergonomic cushions. 30-day returns.` |
| **Collection 3** `/collections/neck-cervical-care` *(or Neck/Pillow collection)* | Cervical & Neck Care \| Healtence | `Cervical Pillows & Neck Support Cushions | Healtence` | `Align your neck while sleeping or working with contoured memory foam cervical pillows and gentle neck support cushions. Free US shipping $50+.` |
| **Collection 4** `/collections/heat-cold-therapy` | Heat & Cold Therapy \| Healtence | `Electric Heating Pads & Cold Therapy Packs | Healtence` | `Soothe stiff muscles and sore joints with fast-heating pads, wearable wraps, and reusable gel cold packs. 30-day returns, US support.` |
| **Collection 5** `/collections/massagers-recovery` *(or Joint & Muscle Care)* | Massagers & Recovery \| Healtence | `Percussion Massage Guns & Muscle Rollers | Healtence` | `Target tight knots and post-workout soreness with quiet percussion massagers, fascia tools, and foot massagers. Free US shipping over $50.` |
| **Product 1** `/products/copper-knee-compression-sleeve` | Copper-Infused Knee Compression Sleeve – Joint Support for Arthritis, Fitness & Running | `Copper Knee Compression Sleeve – Breathable Fit | Healtence` | `4-way stretch copper-infused nylon knee sleeve with non-slip silicone grip for walking, gym, and daily comfort. 30-day returns.` |
| **Product 2** `/products/lumbar-support-back-brace` | Adjustable Lumbar Support Back Brace Belt for Lower Back Pain Sciatica... | `Adjustable Lumbar Back Brace with Dual Straps | Healtence` | `Breathable mesh lower back belt with dual compression straps and flexible stays for lifting, desk work, and daily lumbar support.` |
| **Product 3** `/products/ergonomic-cervical-pillow` | Ergonomic Contour Memory Foam Cervical Neck Pillow for Pain Relief... | `Contoured Memory Foam Cervical Neck Pillow | Healtence` | `Dual-height ergonomic memory foam pillow designed to support neutral neck alignment for back and side sleepers. Washable cover.` |
| **Product 4** `/products/weighted-heating-pad-back` | Electric Weighted Heating Pad for Back Neck Shoulder Cramps Relief... | `Weighted Electric Heating Pad with Auto Shut-Off | Healtence` | `Fast-warming plush heating pad with 6 heat settings and 2-hour auto shut-off for soothing lower back, neck, and shoulder tension.` |
| **Product 5** `/products/upper-back-posture-corrector` | Adjustable Clavicle Posture Corrector Back Brace for Men Women... | `Adjustable Upper Back Posture Corrector Brace | Healtence` | `Lightweight, under-shirt posture brace with padded shoulder straps to cue upright alignment at your desk. Fits chest sizes 28"–46".` |

---

## Section 3: Keyword Research & Market Targeting — US-First (Score: 45 / 100)

*Important: Live search volume and Keyword Difficulty (KD) scores are not available without an API export; tiers below (`Low / Medium / High`) are strategic estimates. Verify exact US/CA/UK/AU volumes in **Google Keyword Planner**, **Ahrefs**, **Semrush**, and **Google Search Console** before finalizing prioritization.*

### US-First Keyword Map (Deliverable 5)

| Target Keyword (US) | Intent | Est. Difficulty Tier | Suggested Target URL | Primary Placement |
|---|---|---|---|---|
| `copper knee compression sleeve` | Transactional | Medium | `/products/copper-knee-compression-sleeve` | Title, H1, URL, first 100 words, alt |
| `best knee sleeve for walking` | Commercial | Low–Medium | `/collections/knee-supports` | H2 buying guide, meta, blog link |
| `lumbar support back brace` | Transactional | High | `/collections/back-spine-supports` | Title, H1, intro copy |
| `best back brace for lower back pain at work` | Commercial | Low–Medium | `/blogs/guides/best-back-brace-for-desk-and-lifting` | Article Title, H1, comparison table |
| `adjustable posture corrector for desk` | Commercial | Low | `/products/upper-back-posture-corrector` | Title, H1, bullet specs |
| `contoured cervical pillow for side sleepers` | Commercial | Low–Medium | `/products/ergonomic-cervical-pillow` | Title, H1, sleep-position section |
| `weighted heating pad for lower back` | Transactional | Medium | `/products/weighted-heating-pad-back` | Title, H1, specs table |
| `quiet percussion massage gun` | Commercial | Medium | `/collections/massagers-recovery` | Collection H2, product card |
| `knee sleeve vs hinged knee brace` | Informational | Low | `/blogs/guides/knee-sleeve-vs-hinged-brace` | Article Title, H1, comparison table |
| `how tight should a knee compression sleeve be` | Informational (PAA) | Low | `/collections/knee-supports` (FAQ) & `/pages/size-guide` | FAQ H3 + 40-word direct answer |
| `how long should you wear a posture corrector per day` | Informational (PAA) | Low | `/products/upper-back-posture-corrector` (FAQ) | FAQ H3 + schema |
| `reusable gel ice pack for knee` | Transactional | Low–Medium | `/collections/heat-cold-therapy` | Sub-collection / product title |

### Cannibalization & Regional Adaptation
- **Cannibalization Risk:** `"Joint & Muscle Care"` overlaps directly with `"Knee Supports"` and `"Back & Spine Supports"`. **Fix:** Make `"Joint & Muscle Care"` an editorial/bundle hub or narrow it to topical/compression accessories (wrist, ankle, elbow, kinesiology tape) while keeping Knee and Back strictly separated.
- **CA / UK / AU Localization:**
  - **US:** `back brace`, `knee sleeve`, `heating pad`, `physical therapist`
  - **UK / AU:** `back support` / `lumbar support belt`, `knee support` / `knee guard`, `heat pad`, `physio` / `physiotherapist` (e.g., target `"lumbar support belt UK"` on `/en-gb/`).
  - **Seasonality:** **Jan–Feb** (New Year fitness/posture), **Aug–Sep** (Back-to-school backpacks/desk posture), **Nov–Dec** (Holiday gifting for massage guns/heating pads).

### 10 Real Ranking Competitors & Gap Analysis
Verified ranking competitors across US pain-relief SERPs:
1. [Bauerfeind USA](https://www.bauerfeind.us/) — German medical-grade knit braces; strong FSA/HSA eligibility & condition guides.
2. [Mueller Sports Medicine](https://www.muellersportsmed.com/) — Legacy US sports medicine; ranks for budget/everyday braces & blog guides.
3. [BraceAbility](https://www.braceability.com/) — Direct Shopify/D2C orthopedic competitor; wins with a 2-minute Brace Finder Quiz, plus-size sizing, and high review counts.
4. [DonJoy Store (Enovis)](https://www.donjoystore.com/) — Clinical/pro sports bracing with clear regular vs. sale pricing.
5. [Aspen Medical Products](https://www.aspenmp.com/) — Medical-grade spinal orthotics; strong clinical E-E-A-T.
6. [Coop Sleep Goods](https://coopsleepgoods.com/) — Dominates cervical/adjustable pillows via CertiPUR-US certifications, 100-night trials, and 17k+ reviews.
7. [Hyperice](https://hyperice.com/) — High-authority recovery tech (Hypervolt, Venom heat/vibration); wins on HSA/FSA badges and bundle packs.
8. [Healthline](https://www.healthline.com/health/best-knee-compression-sleeves) / [Medical News Today](https://www.medicalnewstoday.com/articles/back-braces) / [Sleep Foundation](https://www.sleepfoundation.org/best-pillows/best-knee-pillow) — Editorial publishers dominating "best X for Y" SERPs & AI Overviews with medically reviewed bylines.
9. **Amazon / Walmart / Target** — Dominate head terms (`"back brace"`, `"knee sleeve"`) via Shopping carousels and review volume.
10. **Copper Fit / Therabody** — Branded search giants owning video and comparison SERPs.

**Low-Authority Ranking Strategy (Months 1–6):** Do not fight Amazon or Bauerfeind for `"back brace"` or `"knee sleeve"` yet. Target **low-difficulty, long-tail symptom + context queries** (`"best back brace for warehouse lifting"`, `"knee sleeve for walking on concrete"`, `"how to measure for a lumbar belt"`) paired with PAA FAQs and clean Merchant Center free listings. Expect initial long-tail impressions in **60–90 days** and first page-1 rankings in **4–6 months** once indexation and E-E-A-T fixes ship.

---

## Section 4: Schema / Structured Data (Score: 30 / 100)

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| Homepage & PDPs | **Homepage shows `4.87 ★ (14,870)` while PDPs show `1–100` reviews** | Severe mismatch violates [Google Review Snippet Guidelines](https://developers.google.com/search/docs/appearance/structured-data/review-snippet) (self-serving/unverifiable aggregate ratings) and risks FTC action | Critical | Remove unverified sitewide `14,870` claim or tie it strictly to a verifiable third-party profile (e.g., Trustpilot/Judge.me verified store badge). Output `AggregateRating` JSON-LD **only** on PDPs with real, visible, product-specific reviews | S | Prevents manual structured-data penalties and builds compliance |
| Product Pages | Missing `MerchantReturnPolicy`, `OfferShippingDetails`, `brand`, `gtin`/`mpn`, and variant `@id`s `[Needs verification]` | Required for full [Google Merchant Listing rich results](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing) (free shipping & 30-day return badges in SERPs) | High | Deploy unified `schema-product.liquid` snippet (code in Deliverable 4) and remove duplicate theme/app product schema | M | Unlocks price, stock, shipping, and return badges in Google Search |
| Sitewide | Missing `Organization` (Kinwood LLC) & `WebSite` (`SearchAction`) schema `[Needs verification]` | Weakens brand entity resolution for Google Knowledge Graph and LLMs | High | Add `Organization` + `WebSite` JSON-LD to `theme.liquid` (homepage only for `WebSite`) | S | Strengthens brand entity and sitelinks search box eligibility |
| Collections & FAQs | Missing `BreadcrumbList`, `CollectionPage`/`ItemList`, and `FAQPage` schema `[Needs verification]` | Misses FAQ rich-result/AEO extraction and breadcrumb display | Medium | Add `BreadcrumbList` globally and `FAQPage` on `/pages/faq` and collection FAQ blocks | S | Better SERP real estate and AI answer extraction |

### Complete Ready-to-Paste JSON-LD Pack (Deliverable 4)

*(Paste into a dedicated `snippets/seo-schema.liquid` and render in `theme.liquid`. Validate in [Google Rich Results Test](https://search.google.com/test/rich-results).)*

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://healtence.com/#organization",
      "name": "Healtence",
      "legalName": "Kinwood LLC",
      "url": "https://healtence.com/",
      "logo": {
        "@type": "ImageObject",
        "url": "https://healtence.com/cdn/shop/files/healtence-logo.png"
      },
      "address": {
        "@type": "PostalAddress",
        "addressLocality": "Daniels",
        "addressRegion": "WV",
        "addressCountry": "US"
      },
      "contactPoint": {
        "@type": "ContactPoint",
        "contactType": "customer support",
        "email": "support@healtence.com",
        "availableLanguage": ["English"]
      },
      "sameAs": [
        "https://www.instagram.com/healtence",
        "https://www.facebook.com/healtence"
      ]
    },
    {
      "@type": "WebSite",
      "@id": "https://healtence.com/#website",
      "url": "https://healtence.com/",
      "name": "Healtence",
      "publisher": { "@id": "https://healtence.com/#organization" },
      "potentialAction": {
        "@type": "SearchAction",
        "target": {
          "@type": "EntryPoint",
          "urlTemplate": "https://healtence.com/search?q={search_term_string}"
        },
        "query-input": "required name=search_term_string"
      }
    }
  ]
}
</script>
```

**Product + Offer + Shipping + Return Policy (Liquid-ready for `sections/main-product.liquid`):**
```liquid
<script type="application/ld+json">
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "@id": "{{ shop.url }}{{ product.url }}#product",
  "name": {{ product.title | json }},
  "url": "{{ shop.url }}{{ product.url }}",
  "image": [{% for image in product.images limit: 5 %}"https:{{ image | image_url: width: 1200 }}"{% unless forloop.last %},{% endunless %}{% endfor %}],
  "description": {{ product.description | strip_html | truncatewords: 60 | json }},
  "sku": {{ product.selected_or_first_available_variant.sku | json }},
  "brand": {
    "@type": "Brand",
    "name": "Healtence"
  },
  "offers": {
    "@type": "Offer",
    "url": "{{ shop.url }}{{ product.selected_or_first_available_variant.url }}",
    "priceCurrency": "{{ cart.currency.iso_code }}",
    "price": "{{ product.selected_or_first_available_variant.price | money_without_currency | remove: ',' }}",
    "availability": "https://schema.org/{% if product.selected_or_first_available_variant.available %}InStock{% else %}OutOfStock{% endif %}",
    "itemCondition": "https://schema.org/NewCondition",
    "seller": { "@id": "https://healtence.com/#organization" },
    "shippingDetails": {
      "@type": "OfferShippingDetails",
      "shippingRate": {
        "@type": "MonetaryAmount",
        "value": "{% if product.selected_or_first_available_variant.price >= 5000 %}0.00{% else %}4.90{% endif %}",
        "currency": "USD"
      },
      "shippingDestination": {
        "@type": "DefinedRegion",
        "addressCountry": "US"
      },
      "deliveryTime": {
        "@type": "ShippingDeliveryTime",
        "handlingTime": { "@type": "QuantitativeValue", "minValue": 1, "maxValue": 2, "unitCode": "DAY" },
        "transitTime": { "@type": "QuantitativeValue", "minValue": 5, "maxValue": 10, "unitCode": "DAY" }
      }
    },
    "hasMerchantReturnPolicy": {
      "@type": "MerchantReturnPolicy",
      "applicableCountry": "US",
      "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
      "merchantReturnDays": 30,
      "returnMethod": "https://schema.org/ReturnByMail",
      "returnFees": "https://schema.org/ReturnShippingFees"
    }
  }
}
</script>
```
*(Only append `"aggregateRating"` if `product.metafields.reviews.rating_count > 0` and reviews are visibly rendered on the page.)*

**BreadcrumbList & FAQPage (for `/pages/faq` and Collections):**
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://healtence.com/" },
    { "@type": "ListItem", "position": 2, "name": "Knee Supports", "item": "https://healtence.com/collections/knee-supports" }
  ]
}
</script>
```
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How long does US shipping take at Healtence?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Standard US orders ship within 1–2 business days and arrive in 5–10 business days. Shipping is free on orders over $50, or a $4.90 flat rate under $50."
      }
    }
  ]
}
</script>
```

---

## Section 5: AEO — Answer Engine Optimization (Score: 25 / 100)

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| Collections & PDPs | Zero PAA-style question H2/H3 headings with 40–60 word direct answers | Misses Featured Snippets, People Also Ask, and voice-search extraction | High | Add 6–8 question-style H3s per collection & top PDPs using a 40–60 word answer-first paragraph + `FAQPage` schema | M | Captures PAA boxes and voice answers for long-tail queries |
| Product Guides | No comparison tables or step-by-step "How to Wear / Size" lists | Google AI Overviews and Featured Snippets heavily prefer HTML `<table>` and `<ol>` lists | Medium | Add a 3-row comparison table ("Sleeve vs. Strap vs. Hinged Brace") on each collection page | S | Increases snippet win rate on commercial comparison queries |

### 10 Ready-to-Paste Sample Q&As (40–60 Word Direct Answers)

**Knee Supports:**
1. **How tight should a knee compression sleeve be?**  
   A knee compression sleeve should feel snug and supportive without pinching, numbness, or tingling below the knee. You should be able to slide two fingers under the top cuff. Always measure 4 inches above your kneecap while standing, and size up if you are between measurements.
2. **Can I wear a knee compression sleeve all day?**  
   Yes, most breathable knit knee sleeves can be worn for 6–8 hours during daily walking or work. Remove the sleeve before sleeping unless a healthcare provider advises otherwise, and wash it every 2–3 wears to maintain elastic compression and skin comfort.
3. **What is the difference between a knee sleeve and a hinged knee brace?**  
   A knee compression sleeve provides light-to-moderate warmth and proprioceptive support for mild stiffness or daily activity. A hinged knee brace adds rigid side stabilizers to limit sideways knee movement during higher-impact sports or instability.
4. **Should I wear a knee sleeve over or under pants?**  
   Wear a knee compression sleeve directly against clean, dry skin under loose pants. Direct skin contact prevents the sleeve from sliding down and allows the silicone grip strip to hold position during movement.
5. **How do I measure my knee for a compression sleeve?**  
   Stand with your leg slightly bent at 30 degrees and wrap a soft tape measure around your thigh 4 inches above the center of your kneecap. Match that circumference in inches to the product's sizing chart rather than guessing by clothing size.

**Back & Spine Supports:**
6. **How long should you wear a lower back brace each day?**  
   Wear a lumbar support brace for 2–4 hours at a time during activities that strain your back, such as heavy lifting, standing shifts, or long drives. Avoid wearing a rigid belt continuously all day so your core muscles stay active.
7. **Should a back brace sit over or under a shirt?**  
   Wear a lumbar brace or posture corrector over a thin, breathable cotton undershirt. Placing fabric between the brace and your skin prevents chafing from Velcro edges and keeps the straps cleaner between washes.
8. **What is the best sleeping position with a cervical pillow?**  
   Back and side sleepers benefit most from a contoured cervical pillow. Back sleepers should rest their head in the lower central cradle with the raised roll under the neck, while side sleepers should use the higher outer wing to keep the spine level.
9. **How hot should a heating pad be for sore muscles?**  
   Use a low-to-medium heat setting (roughly 104°F–113°F) for 15–20 minutes per session. Place a thin cloth barrier between the pad and bare skin, and choose a model with a 2-hour auto shut-off for safety.
10. **Are percussion massage guns safe to use on the neck and spine?**  
    Never apply a percussion massage gun directly onto your spine, vertebrae, or the front of your neck. Use the softest foam attachment on low speed only on the surrounding muscle bellies—such as the upper traps, glutes, and calves—for 30–60 seconds per area.

---

## Section 6: GEO — Generative Engine Optimization / AI Visibility (Score: 20 / 100)

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| `/llms.txt` | Missing `/llms.txt` file | AI crawlers (ChatGPT, Perplexity, Claude) increasingly use `llms.txt` as a structured store index | Medium | Create `/pages/llms-txt` or host `llms.txt` via Shopify URL redirect / Cloudflare worker listing top collections, policies, and Kinwood LLC entity details | S | Faster, cleaner brand & catalog ingestion by LLMs |
| `/robots.txt` | Unclear AI bot policy `[Needs verification]` | Blocking `OAI-SearchBot` or `PerplexityBot` kills AI search citations | High | Explicitly **Allow** `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Google-Extended`, `ClaudeBot` in `robots.txt.liquid`; optionally block pure bulk scrapers (`CCBot`) | S | Maximizes eligibility for ChatGPT, Gemini, and Perplexity citations |
| `/pages/about-us` & Entity | Thin About page; no physical Daniels, WV details, no team/expert bios, no third-party profiles (Trustpilot, Reddit, YouTube) | LLMs rely on corroborated third-party entity consensus to recommend a brand | Critical | Expand `/pages/about-us` with Kinwood LLC story, Daniels WV operations, product-testing methodology, medical-advisor review process, and launch verified Trustpilot + YouTube demo channel | L | Builds entity trust required for AI recommendations |

### Ready-to-Paste `llms.txt`
```markdown
# Healtence
> At-home ergonomic support, compression, and hot/cold recovery gear operated by Kinwood LLC (Daniels, WV, USA).

## Core Collections
- [Knee Supports](https://healtence.com/collections/knee-supports): Copper compression sleeves, patella straps, and hinged knee supports.
- [Back & Spine Supports](https://healtence.com/collections/back-spine-supports): Lumbar belts, posture correctors, and ergonomic cushions.
- [Heat & Cold Therapy](https://healtence.com/collections/heat-cold-therapy): Weighted heating pads and reusable gel packs.

## Policies & Support
- Shipping: Free US shipping on orders $50+; $4.90 flat rate under $50 (5–10 business day delivery).
- Returns: 30-day return window ([Return Policy](https://healtence.com/policies/refund-policy)).
- Operator: Kinwood LLC, Daniels, West Virginia, USA ([About Us](https://healtence.com/pages/about-us)).
```

### 20 Weekly GEO Test Prompts & Tracking Template
Run these 20 prompts weekly across **ChatGPT Search, Gemini, Perplexity, and Google AI Overviews**:
1. `best back brace for lower back pain under $50`
2. `best copper knee compression sleeve for walking`
3. `ergonomic cervical pillow for side sleepers under $60`
4. `best posture corrector for desk workers`
5. `weighted heating pad with auto shut off`
6. `knee sleeve vs hinged knee brace for daily support`
7. `affordable lumbar support belt for warehouse work`
8. `best at home recovery tools for sore muscles`
9. `healtence reviews`
10. `is healtence legit`
11. `best knee pillow for side sleepers with hip pain`
12. `reusable gel ice pack wrap for knee`
13. `quiet mini massage gun for travel`
14. `how to choose a lumbar back brace`
15. `posture corrector for rounded shoulders`
16. `best heating pad for menstrual cramps and lower back`
17. `breathable knee sleeve that doesn't roll down`
18. `cervical neck traction pillow pros and cons`
19. `compression socks vs knee sleeve for standing all day`
20. `best gifts for someone with back stiffness`

**Tracking Columns:** `Date | Engine | Prompt | Healtence Cited? (Y/N) | Citation URL | Position (1–5) | Top Competitors Cited | Sentiment (Pos/Neu/Neg) | Action Taken`

---

## Section 7: E-E-A-T, Trust & YMYL Compliance (Score: 28 / 100)

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| Sitewide & PDPs | **Unverified disease/medical claims:** `"arthritis"`, `"osteoarthritis"`, `"Clinical-grade therapeutic essentials"`, `"migraine relief"`, `"spinal traction"`, `"slimming/sweat-enhancing waist trimmer"`, blood glucose monitor, EMS | Violates FDA/FTC health-claim rules and triggers immediate [Google Merchant Center Healthcare/Misrepresentation](https://support.google.com/merchants/answer/6150127?hl=en) bans | Critical | Replace all disease/cure claims with structure/function & comfort phrasing (see rewrite table below); remove or restrict uncertified diagnostic devices (blood glucose monitor) | M | Protects GMC & Google Ads accounts from permanent suspension |
| Sitewide & Grids | **Deceptive pricing:** `"SAVE 50%"` on nearly every SKU + `"Up to 70% off" Black Friday` banner still live in Dec 2026 | Perpetual "50% off" anchors violate [FTC 16 CFR Part 233](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-B/part-233) and GMC dishonest pricing rules | Critical | Remove stale Black Friday banner immediately; limit `compare_at_price` discounts to genuine, time-bound promotions (≤30% of catalog) | S | Eliminates FTC/GMC misrepresentation risk |
| `/pages/about-us` & Footer | Missing medical disclaimer, real team/advisor credentials, and physical/contact clarity | YMYL health-adjacent sites require clear accountability, disclaimers, and editorial review | High | Add visible `"Educational & Comfort Support Only — Not Medical Advice"` disclaimer in footer & PDPs; add Kinwood LLC details and PT/OT content reviewer bio on guides | M | Raises E-E-A-T trust for users, Google, and AI engines |
| `/policies/*` | CCPA ("Do Not Sell or Share"), GDPR/UK cookie banner, and policy link duplication (`"Our Policies Our Policies"`) `[Needs verification]` | Legal requirement for selling into CA, UK, and EU markets | High | Enable Shopify Customer Privacy / Consent Mode v2 banner for EU/UK/CA visitors and fix duplicated policy menu labels | S | Legal compliance across all 8 target markets |

### Safe YMYL Claim Rewrites (Copy-Paste Ready)
- ❌ `"Copper Knee Sleeve for Arthritis & Osteoarthritis Pain Relief"` → ✅ `"Copper-Infused Knee Compression Sleeve for Daily Joint Support & Comfort"`
- ❌ `"Clinical-grade therapeutic essentials"` → ✅ `"Ergonomic Support & At-Home Recovery Essentials"`
- ❌ `"Migraine Relief Cap"` → ✅ `"Cooling & Light-Blocking Tension Head Wrap"`
- ❌ `"Spinal Traction Device"` → ✅ `"Contoured Lumbar & Neck Stretching Cushion"`
- ❌ `"Slimming / Sweat-Enhancing Waist Trimmer"` → ✅ `"Thermal Neoprene Core Support Belt for Workouts"`

---

## Section 8: Page Speed & Core Web Vitals (Score: 38 / 100)

*Note: Exact LCP, INP, CLS, TBT, FCP, TTFB, Speed Index, and total KB/request counts **`[Needs verification]`** because PSI results and theme code were not provided.*

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| Homepage (Hero) | Hero image likely lazy-loaded or un-preloaded `[Needs verification]` | Delays Largest Contentful Paint (LCP) past 2.5s on mobile | Critical | Remove `loading="lazy"` on hero `<img>`, add `fetchpriority="high"`, and preload hero image in `theme.liquid` | S | -0.8s to -1.5s mobile LCP |
| Sitewide Images | Oversized 1500px–3840px images; non-optimized `removebg` PNGs for logo & `og:image` | Bloats page weight and slows mobile rendering | High | Constrain Shopify `image_url` filter (`width: 800` for cards, `1400` for hero), add `srcset`/`sizes` + explicit `width`/`height`, convert logo/OG to compressed WebP/PNG | M | Cuts image payload by 40–65% and prevents CLS |
| Product Cards | Product link text/alt repeats the title multiple times | Bloats DOM size and harms accessibility/SEO | Medium | Set clean single `alt="{{ product.featured_image.alt \| default: product.title \| escape }}"` and remove duplicate hidden link text | S | Cleaner DOM and screen-reader UX |
| Third-Party Apps | Review, popup, upsell, chat, and pixel scripts `[Needs verification]` | Third-party JS drives high TBT/INP on mobile | High | Audit `theme.liquid` & App Embeds: remove unused apps, defer chat/review widgets until interaction/scroll, load pixels via Shopify Web Pixels | M | Improves INP (<200ms) and TBT |

### Core Web Vitals Target Table
| Metric | Current (Mobile) | Target |
|---|---:|---:|
| **Mobile PSI Score** | `[Needs verification]` | **≥ 85** |
| **LCP** | `[Needs verification]` | **< 2.5s** |
| **INP** | `[Needs verification]` | **< 200ms** |
| **CLS** | `[Needs verification]` | **< 0.10** |

---

## Section 9: Mobile UX & UI Audit (Score: 44 / 100)

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| Header (Mobile) | Two stacked announcement bars + header eat ~25–30% of above-the-fold mobile screen | Pushes hero value prop and CTA below the fold | High | Consolidate into **one** slim 36px announcement bar (`"Free US Shipping Over $50 • 30-Day Returns"`) | S | Restores hero visibility above the fold |
| Homepage Copy | Literal brackets (`[foot massagers and compression tools]`, `[massagers, heating pads, and support braces]`) & `"Shop Shop"` / `"Our Policies Our Policies"` | Looks broken and unedited on mobile | Critical | Replace bracketed text with real internal links and remove duplicate menu/footer labels | S | Fixes immediate trust leaks |
| Collection Grid | Badge clutter (`"SAVE 50%"`, `"Choose/Add"`, `"Quick Add"`) + repeated sale/regular/save price lines | Creates visual noise and "cheap dropship" feel on 2-column mobile grids | High | Keep max 1 clean badge per card (`Best Seller`), show single clean price (or strikethrough only on real promos), and use 1 crisp `"Quick Add"` button | M | Cleaner scanability and higher collection-to-PDP CTR |
| Newsletter Popup | `"Extra 10% off"` popup timing `[Needs verification]` | Immediate mobile popups risk Google's Intrusive Interstitial penalty | Medium | Delay popup to **15+ seconds or 50% scroll / exit intent** on desktop; use a slim floating/footer trigger on mobile | S | Protects mobile SEO and reduces bounce |
| Country Selector | `"Norway USD $"` listed in country selector | Currency/country mismatch breaks international checkout trust | Medium | Fix Norway currency to NOK in Shopify Markets or disable Norway if unsupported | S | Prevents international cart abandonment |
| Accessibility | Contrast, 48px tap targets, `16px` body font, focus states `[Needs verification]` | WCAG 2.2 AA compliance prevents exclusion and legal risk | Medium | Enforce `min-height: 48px` on buttons/swatches, `16px` base body, `:focus-visible` outlines, and `prefers-reduced-motion` | M | Full WCAG 2.2 AA compliance |

---

## Section 10: Styling, Design System & Brand (Score: 40 / 100)

**Blunt Assessment:** Today, Healtence reads like a **generic dropshipping store**, not a trustworthy US health-and-wellness brand. The `Gemini_Generated_Image…` logo filename, `removebg` PNGs, perpetual `SAVE 50%` badges, stale Black Friday banner, and literal `[bracket]` placeholders undermine credibility in a YMYL-adjacent category where buyers are literally putting these products on injured knees and backs.

### Proposed Design System Tokens
- **Spacing Scale:** `4, 8, 12, 16, 24, 32, 48, 64px`
- **Radius:** `8px` cards/inputs, `999px` pills/badges, `6px` primary buttons
- **Typography:** `16px` body (line-height `1.6`), `14px` UI/buttons, `32–44px` H1, `24–28px` H2
- **Buttons:** Min `48px` height, `600` weight, zero uppercase screaming; single primary CTA color per screen.

### 2 Concrete Theme Directions (Deliverable 7)

1. **Direction A — Clinical Calm (Recommended for Medical Trust)**
   - **Palette:** Background `#FFFFFF` | Surface `#F4F7F6` | Primary `#0F4C5C` (Deep Clinical Teal) | Accent `#1B7F79` | Text `#111827` | Muted `#4B5563`
   - **Fonts:** `Plus Jakarta Sans` (Headings & UI) + `Inter` (Body)
   - **Vibe:** Clean, breathable, pharmacy/PT-clinic authority (similar to Bauerfeind/Coop).

2. **Direction B — Warm Recovery (Active Lifestyle & Comfort)**
   - **Palette:** Background `#FAF9F6` | Surface `#F0EFEA` | Primary `#1F2937` (Charcoal) | Accent `#C2593F` (Warm Terracotta) | Secondary `#2E6F5E` (Sage) | Text `#111827`
   - **Fonts:** `Fraunces` (Editorial Headings) + `DM Sans` (UI & Body)
   - **Vibe:** Approachable, modern home-wellness & sleep comfort.

---

## Section 11: CRO & Analytics (Score: 48 / 100)

| Page/URL | Issue | Why it matters | Severity | Exact fix | Effort | Expected impact |
|---|---|---|---|---|---|---|
| Tracking Stack | GA4, Meta Pixel, Google Ads, Consent Mode v2, Clarity `[Needs verification]` | Without verified `view_item`, `add_to_cart`, `begin_checkout`, `purchase` + Consent v2, ad bidding and EU tracking break | High | Audit via Google Tag Assistant; migrate pixels to Shopify Customer Events (Web Pixels) and enable Consent Mode v2 | M | Accurate ROAS attribution and compliant EU/UK tracking |
| PDP & Cart | Missing "Shop by Pain Point" entry, size-guide modal near variant selector, and smart bundles | Leaves AOV on the table (especially around the $50 free-shipping threshold) | High | Add "Complete Your Relief" 2-item bundles (e.g., Knee Sleeve + Gel Ice Pack = $52) and a dynamic `$50 Free Shipping` progress bar in slide-out cart | M | +12–20% AOV lift |

### 10 Prioritized A/B Tests
1. **PDP Trust Strip:** Add `"30-Day Fit Guarantee • Free Shipping $50+"` directly below Add to Cart *(Metric: ATC Rate)*.
2. **Size Chart Placement:** Inline `"Find Your Size"` trigger next to size pills *(Metric: Conversion Rate & Return Rate)*.
3. **Cart Progress Bar:** Dynamic `"You're $X away from Free Shipping"` + 1-click $12–$18 add-ons *(Metric: AOV)*.
4. **Homepage Hero:** `"Shop by Pain Area"` (Knee / Back / Neck / Recovery) vs. generic sale banner *(Metric: Collection CTR)*.
5. **Clean Pricing:** Single honest price vs. `"SAVE 50%"` badge clutter *(Metric: Checkout Completion)*.
6. **Sticky Mobile ATC:** Sticky bottom bar on PDPs after scrolling past main CTA *(Metric: Mobile ATC Rate)*.
7. **Bundle Upsell:** `"Buy 2 Sleeves, Save 15%"` on Knee & Compression PDPs *(Metric: Units per Transaction)*.
8. **Popup Timing:** 50% scroll trigger vs. immediate load *(Metric: Bounce Rate & Email Capture)*.
9. **Social Proof:** Real customer fit/sizing reviews near top of PDP vs. buried at bottom *(Metric: PDP Conversion)*.
10. **Express Checkout:** Shop Pay / Apple Pay prominence in slide-out cart *(Metric: Checkout Initiation)*.

---

## Section 12: Local / Off-Page & Authority (Score: 22 / 100)

- **Backlink Profile:** Virtually zero authority (`site:healtence.com` = 0 indexed). **Plan:** Launch digital PR around workplace ergonomics/remote-work posture stats, pitch physical therapist/chiropractor blogs for product roundups, and answer journalist queries (Connectively/Featured/Qwoted).
- **Google Merchant Center (GMC):** Fix YMYL claims and perpetual 50% off pricing **first**, then submit clean US feed with `gtin`/`mpn`, `google_product_category`, and `shipping`/`return` rules to capture **Free Listings** in the Google Shopping tab.
- **Social & Community Angles:** Short-form fit/how-to-measure videos on **YouTube Shorts, TikTok, and Pinterest** (huge for ergonomic home/sleep). Engage transparently in **Reddit** (`r/backpain`, `r/kneeinjury`) with educational guides—never spam links.
- **Google Business Profile (GBP):** Online-only ecommerce stores without an in-person storefront are **not eligible** for a standard GBP; instead, maintain strict NAP consistency (`Kinwood LLC, Daniels, WV`) across your site, BBB, Trustpilot, and Merchant Center.

---

## Content Cluster / Blog Plan — 20 Titles (Deliverable 6)

| # | Article Title | Target Keyword | Intent |
|---|---|---|---|
| 1 | Knee Compression Sleeve vs. Hinged Knee Brace: Which Do You Need? | `knee sleeve vs hinged knee brace` | Commercial |
| 2 | How Tight Should a Knee Compression Sleeve Be? (Sizing & Fit Guide) | `how tight should a knee compression sleeve be` | Informational |
| 3 | Best Back Braces for Lower Back Pain at Work (Desk vs. Lifting) | `best back brace for lower back pain at work` | Commercial |
| 4 | How Long Should You Wear a Lumbar Back Brace Each Day? | `how long to wear a back brace` | Informational |
| 5 | Contour Cervical Pillow vs. Traditional Pillow for Side Sleepers | `cervical pillow for side sleepers` | Commercial |
| 6 | How to Sleep with Neck Stiffness: Pillow Loft & Alignment Guide | `how to sleep with neck stiffness` | Informational |
| 7 | Heat vs. Ice for Lower Back and Knee Soreness: When to Use Each | `heat vs ice for lower back` | Informational |
| 8 | Weighted vs. Standard Electric Heating Pads: Pros, Cons & Safety | `weighted heating pad benefits` | Commercial |
| 9 | How to Use a Percussion Massage Gun Safely on Sore Muscles | `how to use a massage gun safely` | Informational |
| 10 | Best Posture Correctors for Desk Workers in 2026 | `best posture corrector for desk workers` | Commercial |
| 11 | Do Copper-Infused Compression Sleeves Actually Work? | `do copper knee sleeves work` | Informational |
| 12 | How to Prevent a Knee Sleeve from Rolling Down While Walking | `keep knee sleeve from rolling down` | Informational |
| 13 | Side Sleeper Knee Pillows: Why Hip & Spine Alignment Matters | `knee pillow for side sleepers` | Commercial |
| 14 | 5 Desk Ergonomics Fixes for Upper Back and Shoulder Tension | `desk ergonomics upper back tension` | Informational |
| 15 | Compression Socks vs. Knee Sleeves for Standing All Day | `compression socks vs knee sleeve` | Commercial |
| 16 | How to Wash and Care for Neoprene & Knit Support Braces | `how to wash knee compression sleeve` | Informational |
| 17 | Best At-Home Recovery Tools for Runners and Walkers Under $50 | `at home recovery tools for runners` | Commercial |
| 18 | Cervical Traction Cushions: Safe Home Use & What to Avoid | `cervical traction pillow safety` | Informational |
| 19 | Foot Massagers vs. Fascia Rollers for Plantar & Arch Tension | `foot massager vs roller` | Commercial |
| 20 | Buyer's Guide: Choosing Breathable Braces for Summer & Workouts | `breathable knee brace for summer` | Commercial |

---

## 30 / 60 / 90-Day Roadmap & Top 15 Quick Wins (Deliverable 8)

### 30 / 60 / 90-Day Roadmap
- **Days 1–30 (Stabilize, Comply & Index):** Fix GSC indexation, `http://` `og:image`, stale Black Friday banner, perpetual 50% off pricing, YMYL medical claims, literal `[bracket]` copy, `"Shop Shop"`/`"Norway USD $"`, `robots.txt.liquid`, `llms.txt`, and deploy clean Organization/Product/FAQ JSON-LD.
- **Days 31–60 (Speed, Mobile UX & Category Depth):** Compress/resize images, remove stacked announcement bar, declutter collection cards, add 400–600 word buying guides + 6–8 AEO FAQs to top 5 collections, launch interactive size guides & $50 free-shipping cart bar, and submit clean GMC feed.
- **Days 61–90 (Authority, Clusters & CRO):** Publish first 10–12 cluster articles, launch Trustpilot + YouTube how-to-fit shorts, run first 5 A/B tests, and start weekly 20-prompt GEO citation tracking.

### Top 15 Quick Wins (High Impact, Low Effort)
1. Verify indexation in GSC and submit `sitemap.xml`.
2. Remove `"Up to 70% off" Black Friday` banner.
3. Fix literal `[foot massagers and compression tools]` and `[massagers, heating pads, and support braces]` copy.
4. Fix `"Shop Shop"` and `"Our Policies Our Policies"` duplicate labels.
5. Fix `http://` `og:image` to `https://` in `social-meta-tags.liquid`.
6. Fix `"Norway USD $"` in Shopify Markets.
7. Remove/audit unverified `"4.87 ★ (14,870)"` homepage claim.
8. Scrub disease claims (`arthritis`, `migraine`, `spinal traction`, `slimming`) from titles/descriptions.
9. Consolidate 2 stacked announcement bars into 1 slim bar.
10. Remove `loading="lazy"` and add `fetchpriority="high"` on hero LCP image.
11. Replace `Gemini_Generated_Image` logo file with a clean SVG/WebP `healtence-logo`.
12. Add `Organization` + `WebSite` JSON-LD to `theme.liquid`.
13. Add `templates/robots.txt.liquid` allowing AI search bots and blocking `?sort_by=`/`?filter.` bloat.
14. Change `card-product.liquid` links from `| within: collection` to canonical `{{ card_product.url }}`.
15. Populate empty `<meta name="theme-color" content="#0F4C5C">`.

---

## ANTIGRAVITY IMPLEMENTATION BRIEF (Deliverable 9)

*Hand this numbered, developer-ready task list directly to your Shopify Online Store 2.0 coding agent.*

1. **`layout/theme.liquid` (`<head>`)**:
   - Populate `<meta name="theme-color" content="#0F4C5C">`.
   - Add `<meta name="robots" content="noindex, follow">` wrapped in `{% if template.name == 'search' or template.name == 'cart' %}`.
   - Preload the hero image on `template.name == 'index'` (`<link rel="preload" as="image" href="..." fetchpriority="high">`).
   - Render `{% render 'seo-schema' %}` before `</head>`.
2. **`snippets/social-meta-tags.liquid`**:
   - Ensure `og:image` and `og:image:secure_url` always output `https:` URLs (never `http://`).
   - Replace any `removebg` PNG logo/OG fallback with compressed `healtence-logo.webp` / `.png` (`1200x630`).
3. **`templates/robots.txt.liquid`** *(Create new)*:
   - Extend `{{ robots.default_groups }}` to add `Disallow: /*?sort_by=*`, `Disallow: /*?grid=*`, `Disallow: /*?filter.*`, `Disallow: /search`, and explicitly `Allow: /` for `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Google-Extended`, `ClaudeBot`.
4. **`snippets/seo-schema.liquid`** *(Create new)*:
   - Implement `Organization` (`Kinwood LLC`, Daniels, WV), `WebSite` (`SearchAction`), and `BreadcrumbList` JSON-LD.
   - Audit `sections/main-product.liquid` and app embeds to remove duplicate `Product` JSON-LD; deploy unified `Product` + `Offer` + `OfferShippingDetails` ($50 free / $4.90 flat, 5–10d) + `MerchantReturnPolicy` (30d), outputting `AggregateRating` **only** when visible product reviews > 0.
5. **`snippets/card-product.liquid`**:
   - Change `{{ card_product.url | within: collection }}` to `{{ card_product.url }}`.
   - Fix repeated title/alt text: set single `alt="{{ card_product.featured_image.alt | default: card_product.title | escape }}"`.
   - Constrain image width (`image_url: width: 720`), add `sizes` and `width`/`height` attributes.
   - Strip `"SAVE 50%"` badge clutter and repeated sale/regular/save price lines; show max 1 clean badge + single clean price.
6. **`sections/header.liquid` & `sections/announcement-bar.liquid`**:
   - Merge the two stacked announcement bars into a single `36px` bar (`"Free US Shipping Over $50 • 30-Day Returns"`).
   - Remove stale Black Friday `"Up to 70% off"` banner.
   - Ensure brand logo uses `<span>` (not `<h1>`) so each page has one unique `<h1>`.
   - Fix duplicated `"Shop Shop"` nav label and `"Our Policies Our Policies"` footer label.
7. **`sections/hero` / `sections/image-banner.liquid`**:
   - Remove `loading="lazy"` on the first/above-the-fold hero image and add `fetchpriority="high"`.
8. **Homepage & Template Copy (`templates/index.json` / `sections/*.liquid`)**:
   - Remove literal square-bracket placeholders (`[foot massagers and compression tools]`, `[massagers, heating pads, and support braces]`) and replace with clean `<a href="/collections/...">` links.
   - Remove or replace the unverified `"4.87 ★ (14,870)"` homepage banner until backed by a verifiable third-party review widget.
9. **`sections/main-collection-product-grid.liquid` & `sections/main-collection-banner.liquid`**:
   - Add a 60–90 word collection intro block above the grid and a metafield-driven Buying Guide + 6–8 item FAQ accordion (`FAQPage` schema) below the product grid.
10. **`sections/main-product.liquid`**:
    - Enforce `<h1>` product title (shortened) vs. `<title>` SEO tag; add collapsible/tabbed sections for **Specs & Materials**, **Size Guide**, **Who It's For / Who Should Avoid**, **How to Use & Care**, and **Shipping & 30-Day Returns** near the Add to Cart button.
11. **`assets/base.css` (Mobile UX & WCAG 2.2 AA)**:
    - Enforce `font-size: 16px` body floor, `min-height: 48px` on all buttons/variant pills/nav links, `:focus-visible` outlines, and `@media (prefers-reduced-motion: reduce)`.
12. **Shopify Admin / Markets / Redirects**:
    - Fix `"Norway USD $"` in Shopify Markets (switch to NOK or disable).
    - Configure `/llms.txt` via URL redirect or Cloudflare Worker.
    - Delay newsletter `"Extra 10% off"` popup to 15s / 50% scroll on desktop and floating trigger on mobile.
