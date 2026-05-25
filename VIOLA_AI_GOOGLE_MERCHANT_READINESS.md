# VIOLA AI, Google Merchant, and Search Readiness Checklist

This checklist is for launch preparation after the SEO/GEO theme work and Shopify Admin content planning. It does not replace Shopify, Google Search Console, Google Merchant Center, or policy review.

## A) Completed Theme Foundations

The local theme branch now supports the following SEO/GEO and AI discovery foundations:

- Structured data added through reusable Liquid logic.
- Organization schema for VIOLA as a personalized handmade leather gift brand for men in Egypt.
- WebSite schema with search action.
- Product schema on product pages only, with Offer data from Shopify product/variant variables.
- BreadcrumbList schema for product, collection, page, blog, and article contexts where available.
- CollectionPage and ItemList schema on collection pages.
- FAQPage schema only when FAQ content is visibly rendered.
- Homepage positioning improved to clearly communicate personalized handmade leather gifts for men in Egypt.
- Product GEO metafield support for product-specific context.
- Collection GEO metafield support for collection-specific context.
- Gift landing page template support through `page.gift-landing`.
- Product and gift-page visible FAQ support.
- Content plans and Shopify Admin checklist created for products, collections, gift pages, FAQs, and CSV planning templates.

## B) Google Search Console Checklist

1. Verify domain ownership:
   - Use Google Search Console domain property if possible.
   - Add the DNS TXT record through the domain provider.
   - Keep the existing theme-level verification meta tag only as a backup for URL-prefix verification.

2. Submit sitemap:
   - Submit `https://violaleather.com/sitemap.xml`.
   - Shopify usually manages product, collection, page, and blog sitemap entries automatically.

3. Inspect first:
   - Homepage: `https://violaleather.com/`
   - Top product pages: Magic Wallet, Lines Wallet, Classic Wallet, Gift Box, Passport Cover.
   - Top collections: Men's Wallets, Personalized Gifts, Gift Boxes, Best Sellers.
   - First gift landing page after it is created, such as `/pages/personalized-leather-gifts-egypt`.

4. Use URL Inspection after publish:
   - Inspect the live URL.
   - Confirm Google can access the page.
   - Request indexing for priority pages after content is final.
   - Reinspect after major template or content changes.

5. Watch indexing issues:
   - Crawled but currently not indexed.
   - Duplicate without user-selected canonical.
   - Alternate page with proper canonical.
   - Soft 404 caused by thin or empty pages.
   - Blocked by robots.txt or noindex.
   - Redirect chains from old URLs.

6. Monitor queries:
   - gift for fiance Egypt
   - gift for husband Egypt
   - gift for boyfriend Egypt
   - personalized leather gifts Egypt
   - engraved wallet gift
   - premium leather wallet for men
   - leather wallet for men Egypt
   - handmade leather wallet Egypt
   - Arabic intent notes: `هدية لخطيبي`, `هدية لحبيبي`, `هدية للزوج`, `محفظة جلد رجالي`, `محفظة باسم`, `محفظة بصورة`, `هدايا رجالي فخمة`

7. Early signal expectations:
   - First crawl signals can appear within days after publishing and sitemap submission.
   - Useful query and position data may take 1-4 weeks.
   - Rich result and Merchant eligibility may take longer and depend on product data quality, policy compliance, and crawl frequency.

## C) Google Merchant Center Checklist

1. Shopify Google & YouTube app setup:
   - Connect only after the theme/content preview is reviewed.
   - Use the store's real business, domain, shipping, tax, contact, and policy information.
   - Do not install or connect apps from this local workflow.

2. Product feed checks:
   - Product titles are clear and product-specific.
   - Descriptions match real product features and options.
   - Product images are high quality and match the product.
   - Price and availability match Shopify storefront data.
   - Variants are configured correctly.

3. Product title quality:
   - Use readable titles like `Magic Wallet - Handmade Leather Wallet`.
   - Avoid stuffing every query into every title.
   - Include product type, material, and personalization only when accurate.

4. Product description quality:
   - Explain product type, material, use case, personalization, gift suitability, and included items.
   - Verify capacity, dimensions, included items, RFID, delivery, and return details before mentioning them.

5. Images:
   - Use clear product photos.
   - Avoid misleading lifestyle-only images as the main image.
   - Add meaningful alt text in Shopify image alt fields where possible.

6. Price and availability:
   - Confirm product prices, compare-at prices, sale status, stock, and variant availability.
   - Avoid mismatch between feed and storefront.

7. SKU, barcode, and GTIN:
   - Add SKU for internal product tracking where possible.
   - Add barcode/GTIN only when a real valid identifier exists.
   - Do not invent GTINs.

8. Shipping policy:
   - Publish a clear shipping policy page.
   - Match Merchant Center shipping settings to actual Shopify/store policy.
   - Avoid unverified delivery promises in product copy.

9. Return/refund policy:
   - Publish a clear return/refund policy page.
   - Explain customized/personalized product return limits accurately.

10. Contact and About pages:
   - Add real contact methods.
   - Add an About page that reinforces VIOLA's positioning and trust.

11. Common rejection risks:
   - Missing or unclear return policy.
   - Mismatched price or availability.
   - Poor image quality.
   - Unsupported or missing product identifiers.
   - Misleading claims.
   - Missing contact or business information.
   - Product pages with incomplete variant/options data.

12. Gemini and Google AI visibility:
   - Merchant Center helps Google understand product availability, price, images, and catalog structure.
   - Search Console helps confirm crawl and index status.
   - Product schema and high-quality product pages help Google connect catalog data to organic search and AI experiences.

## D) ChatGPT / OpenAI Product Discovery Readiness

1. Shopify catalog readiness:
   - Keep Shopify product titles, descriptions, images, prices, availability, options, and collections accurate.
   - Fill product metafields for product-specific context.
   - Avoid hidden-only information that users cannot see.

2. Product data quality:
   - Product type, material, personalization, gift use case, recipient, occasion, and included items should be clear.
   - Use consistent naming across products and collections.

3. Product feed readiness later:
   - Maintain clean product data now so future feed/export work is easier.
   - Keep CSV planning templates updated as a source of truth before any import/export process.

4. Fields needed for a possible future OpenAI/product feed workflow:
   - Product ID or handle.
   - Product title.
   - Product URL.
   - Description.
   - Price and currency.
   - Availability.
   - Image URLs.
   - Brand.
   - Product category/type.
   - Variants/options.
   - SKU and GTIN only when real.
   - Personalization availability.
   - Shipping/return policy URLs.

5. What not to do:
   - No pay-to-rank assumptions.
   - No fake product data.
   - No fake reviews or ratings.
   - No invented availability, GTINs, RFID claims, delivery promises, or guarantee language.

6. Manual tests after publishing:
   - Search for the brand and product names.
   - Ask AI tools what VIOLA sells and whether the answer matches the positioning.
   - Ask gift-intent questions like "gift for fiance in Egypt" and evaluate whether VIOLA pages are understandable and citeable.
   - Check whether AI summaries can identify product type, material, personalization, location, and audience.

## E) Gemini Readiness

1. Connect Google Merchant Center through the approved Shopify Google & YouTube workflow.
2. Verify Search Console indexing for priority pages.
3. Validate Product schema and Offer data on representative product pages.
4. Improve product and collection content with the planned metafields.
5. Use clear product images that match the actual product and variant.
6. Create gift landing pages for high-intent recipient and occasion queries.
7. Monitor Search Console queries and Merchant Center diagnostics regularly.

## F) Claude / Perplexity Citation Readiness

1. Crawlable pages:
   - Make sure key product, collection, gift, About, Contact, Shipping, and Return pages are accessible.
   - Avoid relying only on scripts or hidden content for critical copy.

2. Clear informational/gift pages:
   - Use `page.gift-landing` pages to answer specific recipient and occasion intent.
   - Keep pages useful and different, not duplicated.

3. Useful FAQs:
   - Add visible FAQs that answer real buyer questions.
   - Keep FAQ schema aligned with visible content.

4. Blog/guides needed later:
   - Best leather gift ideas for men in Egypt.
   - How to choose an engraved wallet gift.
   - Wallet vs card holder gift guide.
   - Personalized gift box ideas for fiance, husband, boyfriend, and father.
   - Leather care guide for handmade wallets and accessories.

5. External mentions, reviews, and PR opportunities:
   - Encourage real customer reviews through approved Shopify/app workflows.
   - Seek genuine mentions from gift guides, local publications, creators, and relevant directories.
   - Do not fake reviews or press mentions.

6. Citation-friendly pages:
   - Use clear headings.
   - Answer buyer questions directly.
   - Include product categories, materials, personalization options, audience, and location.
   - Keep policy pages clear and easy to cite.

## G) Manual Launch Sequence

1. Push theme as an unpublished preview.
2. Preview homepage, product pages, collection pages, and gift template pages.
3. Create one test gift page using `page.gift-landing`.
4. Create and fill one product's metafields.
5. Create and fill one collection's metafields.
6. Validate Product schema with Google Rich Results Test.
7. Validate FAQ schema only when visible FAQ exists.
8. Fix issues found in preview or structured data tests.
9. Publish only after manual approval.
10. Submit sitemap and inspect priority URLs in Search Console.
11. Set up Merchant Center / Google & YouTube.
12. Monitor Search Console and Merchant Center diagnostics.

## H) First 30 Days After Launch

Week 1:
- Confirm indexation for homepage, top products, top collections, and first gift page.
- Set up or verify Merchant Center and Google & YouTube.
- Fix urgent Merchant diagnostics and crawl/index issues.

Week 2:
- Fill top product metafields for best sellers and priority gift products.
- Fill top collection metafields for wallets, gift boxes, personalized gifts, and passport covers.
- Add visible FAQs to pages where the answers are verified.

Week 3:
- Create priority gift pages:
  - Personalized Leather Gifts in Egypt
  - Gift for Fiance
  - Gift for Husband
  - Gift for Boyfriend
  - Birthday Gifts for Men
  - Anniversary Gifts for Husband
  - Valentine Gifts for Men
  - Gifts for Father
- Add internal links between gift pages, collections, and products.

Week 4:
- Publish first blog/guides plan.
- Start external mention plan with real creators, local publications, and relevant gift guides.
- Review Search Console queries and adjust content priorities.

## I) Risk Checklist

- Duplicate content across gift pages.
- Fake claims, reviews, ratings, or guarantees.
- Empty metafields causing thin pages or missing context.
- Broken internal links.
- Unverified RFID, capacity, delivery, material, origin, or return claims.
- FAQ schema that does not match visible FAQ content.
- Product schema appearing on non-product pages.
- Publishing without preview.
- Merchant feed mismatch for price, availability, variants, shipping, or return policy.
- Pages created before related collections/products exist.
