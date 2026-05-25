# VIOLA Preview QA Report

Date: 2026-05-25
Branch: geo-seo-viola-v1
Store: violaleather.myshopify.com

## Summary

The VIOLA SEO/GEO theme work was tested locally and pushed to Shopify as an unpublished preview theme only.

No Shopify Admin products, collections, pages, apps, or settings were edited.

## Preview Theme

- Theme pushed as unpublished: Yes
- Preview theme name: VIOLA GEO SEO Preview
- Preview theme ID: 189119201572
- Preview URL: https://violaleather.myshopify.com?preview_theme_id=189119201572
- Theme editor URL: https://violaleather.myshopify.com/admin/themes/189119201572/editor
- Published live theme replaced: No

## Tests Run

1. `git status --short`
   - Result: Clean before QA push.

2. `shopify theme check --fail-level crash`
   - Result: Passed with no crash-level Liquid errors.
   - Notes: Theme Check still reports pre-existing non-blocking image dimension, hardcoded route, parser-blocking script, and remote asset warnings/errors.

3. `shopify theme package`
   - Result: Passed. The generated package archive was removed after testing and was not committed.

4. `git diff --check`
   - Result: Passed.

5. JSON template validation
   - Result: Passed for all JSON templates, including `templates/page.gift-landing.json`.

6. Static structured data checks
   - Product schema is guarded for product pages only.
   - CollectionPage and ItemList schema are guarded for collection pages only.
   - FAQPage schema is guarded by visible FAQ content checks.
   - No `aggregateRating`, fake review, or fake rating schema was found.

7. Required theme file checks
   - Homepage copy updates are present.
   - Product page GEO metafield support exists.
   - Collection page GEO metafield support exists.
   - Gift landing page template exists.
   - FAQ support exists.
   - Phase documentation files exist.

## Upload Validation Fix

The first unpublished push created a preview theme record but Shopify rejected three assets during upload:

- `snippets/structured-data.liquid`: Shopify's remote parser rejected the literal `{search_term_string}` inside an inline Liquid append expression.
- `sections/gift-landing-page.liquid`: A block name exceeded Shopify's 25-character schema limit.
- `templates/page.gift-landing.json`: Failed because the related section asset was rejected.

Fix committed separately:

- Commit: `eb53036`
- Message: `Fix unpublished theme upload validation errors`
- Scope: Liquid parser-safe SearchAction URL construction and a shorter gift landing block label.

The unpublished preview push was then retried successfully.

## Known Pre-Existing Theme Check Issues

Theme Check still reports existing non-crash issues in the original theme, including:

- Missing `width` and `height` attributes on some image tags.
- Hardcoded route warnings where Shopify route objects are preferred.
- Remote asset warnings for external font/script usage.
- One parser-blocking external script warning.

These were not changed in this phase because the task scope was SEO/GEO QA and unpublished preview deployment.

## Manual Checks Needed

Before publishing, manually preview:

1. Homepage
2. One product page
3. One collection page
4. A test page using the `page.gift-landing` template
5. Cart visual state
6. Mobile view
7. Product schema in Google Rich Results Test
8. FAQ schema only on pages where visible FAQs are filled
9. Collection structured data on collection pages

## Do Not Publish Warning

Do not publish this theme until the preview has been manually reviewed and approved.

Find it in Shopify Admin:

Online Store > Themes > Theme library > VIOLA GEO SEO Preview
