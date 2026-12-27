# Shopify Zero-Bloat Liquid Snippets (Online Store 2.0)

[![StoreCaliber](https://img.shields.io/badge/Maintained%20by-StoreCaliber-10b981)](https://storecaliber.com/)
[![Shopify OS 2.0](https://img.shields.io/badge/Shopify-OS%202.0%20%7C%20Dawn%20%26%20Horizon-0f172a)](https://storecaliber.com/free-tools/)
[![Release v1.0.0](https://img.shields.io/badge/Release-v1.0.0-2563eb)](https://github.com/storecaliber/shopify-zero-bloat-liquid-snippets/releases/tag/v1.0.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**8 production-ready, zero-bloat Liquid, CSS, and minimal vanilla JS snippets** for **Shopify Dawn v16.2+**, **Horizon**, and **Online Store 2.0** themes. Built to replace recurring UI apps while protecting Core Web Vitals (**LCP <= 2.5s**, **INP < 150ms**, **CLS <= 0.1**).

> **Need instant storefront diagnostics?** Use our **52 free, zero-signup Shopify engineering tools** at [storecaliber.com/free-tools/](https://storecaliber.com/free-tools/), generate international alternate tags with the [StoreCaliber Hreflang Generator](https://storecaliber.com/hreflang-generator/), or browse our full library of [Shopify Engineering Guides](https://storecaliber.com/guides/).

---

## Included Snippets (`snippets/`)

| # | File | Purpose | Core Web Vitals Benefit | Related StoreCaliber Resource |
| :-: | :--- | :--- | :--- | :--- |
| 1 | [`sc-lcp-hero-image.liquid`](snippets/sc-lcp-hero-image.liquid) | Automatic `section.index` eager hero (`fetchpriority="high"`, `preload: true`) vs. lazy below-the-fold | Protects Mobile LCP (`<= 2.5s`) when blocks are reordered | [Shopify `section.index` LCP Pattern](https://storecaliber.com/shopify-liquid-section-index-eager-hero-lazy-loading/) |
| 2 | [`sc-cart-free-shipping-bar.liquid`](snippets/sc-cart-free-shipping-bar.liquid) | Zero-JS cart drawer free-shipping progress bar (Section Rendering API compatible) | Zero external JS, zero CLS, server-side localized subtotal | [Zero-JS Free Shipping Bar for Dawn](https://storecaliber.com/zero-js-free-shipping-bar-dawn-cart-drawer/) |
| 3 | [`sc-metafield-product-badge.liquid`](snippets/sc-metafield-product-badge.liquid) | Null-safe metafield product badge (`custom.badge`) with WCAG 2.2 AA tones | Zero JS, no broken empty DOM nodes | [Shopify Liquid Error Handling Guide](https://storecaliber.com/shopify-liquid-error-handling-null-safe-metafields/) |
| 4 | [`sc-native-faq-accordion.liquid`](snippets/sc-native-faq-accordion.liquid) | Pure HTML `<details>` / `<summary>` FAQ accordion with CSS animation | Zero JS, native keyboard navigation, `0ms` INP overhead | [Zero-JS Shopify Product Accordions](https://storecaliber.com/zero-js-shopify-product-accordions-details-summary/) |
| 5 | [`sc-sticky-add-to-cart.liquid`](snippets/sc-sticky-add-to-cart.liquid) | Lightweight mobile/desktop sticky ATC bar using `IntersectionObserver` | Zero CLS, minimal vanilla JS, syncs with native Dawn form | [Shopify Sticky Add to Cart Without App](https://storecaliber.com/shopify-sticky-add-to-cart-without-app/) |
| 6 | [`sc-hreflang-markets.liquid`](snippets/sc-hreflang-markets.liquid) | Clean Shopify Markets international `hreflang` + `x-default` snippet | Clean ISO language-region routing, avoids crawl traps | [StoreCaliber Hreflang Generator](https://storecaliber.com/hreflang-generator/) |
| 7 | [`sc-product-jsonld-clean.liquid`](snippets/sc-product-jsonld-clean.liquid) | Conflict-free Product JSON-LD respecting Shopify native schema fields | Valid `OfferShippingDetails` & `MerchantReturnPolicy` | [Shopify Product Schema Liquid Guide](https://storecaliber.com/shopify-product-schema-offershippingdetails-merchantreturnpolicy/) |
| 8 | [`sc-lazy-youtube-facade.liquid`](snippets/sc-lazy-youtube-facade.liquid) | Zero-LCP 16:9 YouTube click-to-load facade (`maxresdefault.jpg`) | Saves ~500KB+ third-party JS on load, `CLS = 0` | [52 Free Shopify Engineering Tools](https://storecaliber.com/free-tools/) |

---

## Safe Installation Workflow

1. **Duplicate your live theme first** (`Online Store -> Themes -> Duplicate`) or work in a Git branch with Shopify CLI (`shopify theme dev`).
2. Copy any `.liquid` file from `snippets/` into your theme's `snippets/` directory.
3. Render it inside your target section using `{% render 'sc-...' %}` (each file includes parameter documentation in its header comment).
4. Verify on throttled mobile 4G in Chrome DevTools (Network waterfall, Performance INP trace, and Layout Shift Regions) before publishing.

---

## More StoreCaliber Resources
- [52 Free Self-Hosted Shopify Engineering Tools](https://storecaliber.com/free-tools/)
- [International Shopify Hreflang Generator](https://storecaliber.com/hreflang-generator/)
- [Shopify Engineering Guides & Theme Benchmarks](https://storecaliber.com/guides/)
- [Shopify March 2027 ScriptTag Removal Migration Guide](https://storecaliber.com/shopify-march-2027-update-scripttag-migration-guide/)

## License
MIT License — Copyright (c) 2026 StoreCaliber / Bilal Ahmed. See [LICENSE](LICENSE).
