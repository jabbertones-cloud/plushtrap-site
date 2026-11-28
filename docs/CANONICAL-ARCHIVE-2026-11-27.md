# Legacy Pages canonical boundary

Review-only candidate. No merge, deployment, or reindexing.

Cloudflare Pages project list confirms plushtrap-site has only its pages.dev domain. The live storefront is the separate Next/OpenNext Worker (plushtrap repository, deployed main 8c63aa70e643d34f29d377fba18cf2bf75876652). The Pages deployment 792a0e46-6413-4d62-8abb-4900fef260ed was still on source c51d8bc; live guide and sitemap requests incorrectly returned the old homepage with HTTP 200. Main b45605fd7250e0da0ae2b0b9056cf766c4d10485 contains the actual legacy guide content and a stale apex sitemap.

The archive is not intended to compete with the actual store for search visibility. Use the Cloudflare-documented host-scoped noindex headers; keep crawl access and preserve historical content. Extensionless guide canonicals reflect the actual Pages archive host, not nonexistent apex URLs. The broad balaclava collection has a direct current equivalent at /shop/c/balaclavas, so it receives an exact permanent redirect. The standalone factual guide and bunny-ear placeholder are preserved, not redirected to unrelated content. The sitemap endpoint points to the sole authoritative live sitemap. The former XML inventory is preserved in docs as a historical snapshot with its invalid apex guide entries removed; the existing authority guard still checks its product evidence. Do not bind this archive to plushtrap.com; it would invalidate these routing assumptions.

Fourteen old product links in index.html have direct replacements in the live apex sitemap. Three previously broken preorder aliases were verified by matching current product IDs to historical Stripe catalog records in the active repository; the remaining product links already have direct canonical paths. No price, checkout, inventory or product identity changes.

Native documentation:
- https://developers.cloudflare.com/pages/configuration/headers/
- https://developers.cloudflare.com/pages/configuration/redirects/
- https://developers.cloudflare.com/pages/configuration/serving-pages/
- https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls

Source regression: python3 scripts/audit-seo-authority.py. Runtime acceptance: local wrangler pages dev, test genuine archive guide status and extensionless redirects, noindex on pages.dev/preview hosts, exact redirects to live collection and sitemap, unknown URL true 404. No provider configuration changes.
