# ASO and keyword evidence

## Understand the measures

- **Rank** is an app's observed position for an exact query in a specified storefront, language, device/OS and result window at a particular time. Absence from the sampled window means not observed there, not rank zero or absence everywhere.
- **Difficulty** is usually an ASO provider's estimate of competitive ranking difficulty. It is not a standardized Apple metric and does not measure demand by itself. Keep provider and methodology attached to comparisons.
- **Popularity/demand** is a separate measure. Preserve the source's units, period, genre scope, suppression and coverage limits. Do not convert a popularity score into invented searches or downloads.
- **Relevance and conversion** determine whether a term is useful for this product. High popularity alone is not a reason to target a query.

Apple describes search relevance and user behavior signals, but does not disclose a complete ranking formula or exact weights. Avoid guarantees about placement, stemming, screenshot OCR, paid-install effects, or a particular token's weight unless evidence supports that specific claim.

## Research a term in its actual market

Capture the exact query and locale, storefront, timestamp, rank/result limit, relevant competitors, source URLs/raw responses, available demand signal and the product feature that satisfies the intent. Keep raw observations separate from a derived opportunity score.

Combine complementary evidence:

1. Public App Store search results show current ordering and competing propositions.
2. Public competitor listings show positioning and creative. Verify the requested language was actually returned: a secondary line can be a category label, and a localized URL can return an English shell.
3. Official Apple Ads insights can provide supported keyword suggestions and term-popularity data. Inspect the current CLI/API and account access; do not assume an old asc version lacks Ads support.
4. The app's own Ads search-term reports describe its paid campaign traffic. They are not competitor organic-query reports.
5. Third-party ASO tools can add estimated difficulty, demand and historical rankings. Label estimates and avoid treating different vendors' scores as interchangeable.

No matching row in Apple's weekly popularity data means **unknown in that dataset**, not zero demand. Sparse native-language results do not establish that English is preferable. A keyword-suggestion endpoint failing for an app/account also does not imply that every other insights endpoint is unavailable.

Public rankings and listings do not reveal which organic queries installed a competitor's app. Report that limit directly. Do not fabricate competitor search volume, conversion, or keyword-attributed installs.

## Make metadata decisions explicit

For iOS, prioritize the app name, subtitle and keyword field for query relevance; promotional text is a conversion/release message and does not directly affect search ranking. Verify current Apple field limits and indexing guidance. Description copy should explain the product and access clearly; do not transplant Google Play indexing assumptions.

For each keyword revision, show the current and proposed text, character budget, added/removed terms, evidence for retained intent, and the opportunity cost of removals. Do not assume a removed term was worthless because it was absent from a shallow rank sample. Keep unmeasured demand and unverified stemming explicit. Avoid competitor brands and unsupported product claims.

Separate two choices when useful: release copy that tells the new product story, and an optional indexed-keyword experiment. A complete release bundle can preserve approved English indexed fields while updating its description, promotional text and release notes. Do not let an older English translation control overwrite newer release copy.

Use one canonical combined upload candidate, not several ambiguous directories. Preserve current remote values that are outside the intended change. Retain input/output provenance and a field-level plan; validate the actual final bundle. Changed content invalidates an older plan or approval artifact.

## Localize intent, then verify the product

Choose languages using the intended market, audience evidence, installs/support data where available, and the owner’s product strategy. Ethnicity, language and product participation are not interchangeable; general population size does not establish demand for this app.

Research natural search language per storefront/locale instead of translating English keywords literally. Use natural product-category vocabulary, local conventions, and fluent review where available. Keep unknown demand visible.

App Store listing language, app UI language, storefront availability and spoken dialect are different dimensions. Simplified/Traditional Chinese are script choices; they are not Mandarin/Cantonese toggles. Vietnamese and Filipino/Tagalog are different languages. Check Apple's current supported listing locales and secondary-language table rather than inferring support from audience size.

Translate claims consistently with the shipping product: supported courses/data, optional companion devices, access tiers, estimated metrics and renewal/family terms. A model editorial review does not certify native fluency. Resource compilation does not prove native layout, VoiceOver, RTL, or shipping-build behavior.

## Sources

- [Apple App Store search](https://developer.apple.com/app-store/search/)
- [Apple product-page guidance](https://developer.apple.com/app-store/product-page/)
- [App Store localizations](https://developer.apple.com/help/app-store-connect/reference/app-information/app-store-localizations/)
- [Apple Ads insights endpoints](https://developer.apple.com/documentation/apple-ads-platform-api/insights-endpoints)
- [App search-term popularity data](https://developer.apple.com/documentation/apple-ads-platform-api/query-app-search-term-popularity-data)
