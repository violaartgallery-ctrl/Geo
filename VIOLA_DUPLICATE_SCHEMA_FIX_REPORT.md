# VIOLA Duplicate Product Schema Fix Report

Date: 2026-05-25
Branch: geo-seo-viola-v1
Preview theme ID: 189119201572

## Duplicate Schema Source

The duplicate Product JSON-LD on the Magic Wallet product page came from two sources:

1. `snippets/structured-data.liquid`
   - Location in rendered HTML: `<head>`
   - Schema type: `Product`
   - Includes: product name, description, images, SKU, brand, item condition, and variant `Offer` data.
   - Does not include: `aggregateRating` or reviews.

2. Judge.me Reviews app embed/runtime
   - Local theme references:
     - `templates/product.json` contains a Judge.me review widget app block.
     - `config/settings_data.json` contains the Judge.me core app embed.
   - Location in rendered HTML: `<body>`, near Judge.me app assets.
   - Schema type: `Product`
   - Includes: `aggregateRating` for the visible Judge.me review widget.
   - Does not include: product `Offer` price/availability data.
   - The rating data appears app-provided from real visible Judge.me reviews, not hardcoded theme data.

## Schema Kept

For the unpublished preview fix, the Judge.me app-provided Product schema remains active because it is tied to the existing review widget/app embed and appears to represent visible review data.

## Schema Suppressed

The VIOLA Product schema from `snippets/structured-data.liquid` is now behind a theme setting:

- Setting: `viola_enable_product_schema`
- Label: `Output VIOLA Product schema`
- Default: `false`

When this setting is off, product pages still output Organization, WebSite, BreadcrumbList, and FAQPage when visible product FAQs exist, but they do not output the VIOLA Product schema.

## Why This Fix Is Safest

The duplicate schema source is Judge.me, an app embed/runtime rather than old local theme Product schema. Disabling or removing Judge.me from local theme code could affect the visible review widget, real reviews, or app behavior. The safer local fix is to suppress the VIOLA Product schema while leaving the reviews app untouched.

This avoids two Product JSON-LD blocks on product pages without removing visible reviews or editing app settings.

## Tradeoff

The remaining Judge.me Product schema includes aggregate rating data but does not include Offer price/availability data. If Judge.me provides a setting to disable only its Product schema while keeping the visible review widget, the better long-term setup would be:

1. Disable Judge.me Product schema output in app settings or app embed settings.
2. Re-enable `Output VIOLA Product schema` in the theme.
3. Retest to confirm only the VIOLA Product schema remains with Product + Offer data.

Do not change Judge.me settings without manual approval.

## Tests Run

- `shopify theme check --fail-level crash`
  - Passed with no crash-level Liquid errors.
  - Existing non-crash Theme Check issues remain: image width/height warnings/errors, hardcoded route warnings, remote asset warnings, and one parser-blocking script warning.
- `shopify theme package`
  - Passed.
  - The generated package archive was removed and not committed.
- `git diff --check`
  - Passed.
- JSON validation
  - Passed for all `templates/*.json`, `config/settings_schema.json`, and `config/settings_data.json`.
- Product page preview check
  - Magic Wallet product page outputs exactly one Product JSON-LD block.
  - Remaining Product JSON-LD is Judge.me app-provided and includes `aggregateRating`.
  - FAQPage schema count was zero because no visible product FAQ content exists.
  - Organization, WebSite, and BreadcrumbList still render.
- Collection page preview check
  - Best Sellers collection page outputs Organization, WebSite, BreadcrumbList, and CollectionPage with ItemList content.
  - Product schema count on collection page was zero.
  - FAQPage schema count was zero.
- Visual smoke check
  - Product and collection pages still rendered with no broken images detected.

## Preview Theme Updated

Yes. The fix was pushed to the existing unpublished preview theme:

- Theme name: VIOLA GEO SEO Preview
- Theme ID: 189119201572
- Role: unpublished

The live theme was not published or replaced.

## Remaining Manual Checks

- Recheck one product page in the unpublished preview.
- Confirm only one Product JSON-LD block remains.
- Confirm reviews still appear visually.
- Confirm Organization, WebSite, BreadcrumbList, CollectionPage/ItemList, and visible-only FAQPage behavior still works.
- Google Rich Results URL testing may fail for unpublished preview URLs because Google may not crawl preview themes.
