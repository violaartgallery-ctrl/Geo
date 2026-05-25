# VIOLA Shopify Admin Content Checklist

Use this checklist after the theme changes are available in an unpublished preview or live theme. Do not publish pages or product copy until product specs and policies are verified.

## 1. Create Product Metafields

1. Go to `Settings` > `Custom data` > `Products`.
2. Create the product GEO metafields:
   - `custom.short_intro`
   - `custom.gift_positioning`
   - `custom.personalization_options`
   - `custom.material_craftsmanship`
   - `custom.everyday_use_benefits`
   - `custom.box_contents`
   - `custom.target_audience`
   - `custom.occasion`
3. Use rich text for paragraph-style fields.
4. Create FAQ metafields:
   - `custom.faq_1_question` through `custom.faq_6_question` as single line text.
   - `custom.faq_1_answer` through `custom.faq_6_answer` as rich text.

## 2. Fill Product Metafields

1. Open each product.
2. Fill only fields that are true for that product.
3. Verify material, capacity, included items, engraving, photo card, gift box, RFID, shipping, and returns before mentioning them.
4. Keep each product page specific.
5. Leave irrelevant fields empty so they do not render.

## 3. Create Collection Metafields

1. Go to `Settings` > `Custom data` > `Collections`.
2. Create:
   - `custom.seo_intro`
   - `custom.buying_guide`
   - `custom.gift_use_cases`
   - `custom.material_notes`
   - `custom.personalization_notes`
   - `custom.related_gift_pages`
   - `custom.bottom_seo_content`
3. Use rich text for all collection fields.

## 4. Fill Collection Metafields

1. Open each priority collection.
2. Add a concise collection description.
3. Fill only relevant metafields.
4. Link to related collections and gift pages when those URLs exist.
5. Avoid using the same paragraph across all collections.

## 5. Create Gift Pages

1. Go to `Online Store` > `Pages`.
2. Create the page title.
3. Set the URL slug from `VIOLA_GIFT_PAGE_CONTENT_PLAN.md`.
4. Assign the `page.gift-landing` template.
5. Save the page.
6. Open the page in Theme Editor.
7. Fill hero, intro, featured blocks, internal links, visible questions, and CTAs.

## 6. Fill Visible FAQs

1. Product FAQs: fill question and answer metafields in pairs.
2. Gift page FAQs: fill visible question blocks in the Theme Editor.
3. FAQ schema appears only when FAQs are visible.
4. Do not add hidden FAQ-only schema.

## 7. Set Shopify SEO Title And Meta Description

1. On each product, collection, and page, open `Search engine listing`.
2. Add SEO title and meta description from the relevant content plan.
3. Keep titles readable and specific.
4. Keep descriptions truthful and conversion-focused.

## 8. Add Internal Links

1. Link gift pages to relevant collections.
2. Link collections to relevant gift pages.
3. Link products to relevant collections where Shopify allows content links.
4. Avoid linking to pages that do not exist yet.

## 9. Check FAQ Schema

1. Preview the page.
2. Confirm FAQ content is visible.
3. View source or use a structured data testing tool.
4. Confirm FAQPage schema appears only on pages with visible FAQs.

## 10. Rich Results And Merchant Checks

1. After an unpublished preview is available, test representative product pages with Google Rich Results Test.
2. Confirm Product schema, Offer data, BreadcrumbList, and FAQPage if FAQs are visible.
3. Review Google Merchant Center feed fields through the Google and YouTube app.
4. Confirm product title, description, price, availability, images, SKU, barcode/GTIN when available, shipping, and return policy.

## Final Review Before Publishing

- No duplicate doorway pages.
- No fake reviews or ratings.
- No unverified delivery, RFID, capacity, material, or guarantee claims.
- All URLs exist.
- Internal links work.
- Product specs are accurate.
