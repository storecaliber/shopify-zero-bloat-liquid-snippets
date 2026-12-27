# Shopify Zero-Bloat Liquid Snippets (Online Store 2.0)

[![StoreCaliber](https://img.shields.io/badge/Maintained%20by-StoreCaliber-10b981)](https://storecaliber.com/)
[![Shopify OS 2.0](https://img.shields.io/badge/Shopify-OS%202.0%20%7C%20Dawn%20%26%20Horizon-0f172a)](https://storecaliber.com/free-tools/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Zero-bloat, dependency-free Liquid and CSS snippets for **Shopify Dawn v16.2+**, **Horizon**, and **Online Store 2.0** themes. Built to replace recurring UI app scripts while protecting Core Web Vitals (**LCP <= 2.5s**, **INP < 150ms**, **CLS <= 0.1**).

> **Need instant diagnostics?** Use our **52 free, zero-signup Shopify engineering tools** at [storecaliber.com/free-tools/](https://storecaliber.com/free-tools/) — including the Theme & App Detector, [Shopify 2027 ScriptTag Readiness Auditor](https://storecaliber.com/shopify-2027-readiness/), and [International Hreflang Generator](https://storecaliber.com/hreflang-generator/).

---

## Included Snippets (`snippets/`)

| File | Purpose | Core Web Vitals Benefit | Full Engineering Guide |
| :--- | :--- | :--- | :--- |
| [`snippets/sc-lcp-hero-image.liquid`](snippets/sc-lcp-hero-image.liquid) | Automatic `section.index` eager hero (`fetchpriority="high"`, `preload: true`) vs. lazy below-the-fold | Protects Mobile LCP (`<= 2.5s`) when merchants reorder blocks | [Shopify `section.index` LCP Pattern](https://storecaliber.com/shopify-liquid-section-index-eager-hero-lazy-loading/) |
| [`snippets/sc-cart-free-shipping-bar.liquid`](snippets/sc-cart-free-shipping-bar.liquid) | Zero-JS cart drawer free-shipping progress bar (Section Rendering API compatible) | Zero external JS, zero CLS, server-side localized subtotal | [Zero-JS Free Shipping Bar for Dawn](https://storecaliber.com/zero-js-free-shipping-bar-dawn-cart-drawer/) |
| [`snippets/sc-metafield-product-badge.liquid`](snippets/sc-metafield-product-badge.liquid) | Null-safe metafield product badge for cards & PDPs (`custom.badge`) | Zero JS, WCAG 2.2 AA contrast-ready, no broken empty DOM | [Shopify Liquid Error Handling Guide](https://storecaliber.com/shopify-liquid-error-handling-null-safe-metafields/) |
| [`snippets/sc-native-faq-accordion.liquid`](snippets/sc-native-faq-accordion.liquid) | Pure HTML `<details>` / `<summary>` FAQ accordion with CSS animation | Zero JS, native keyboard navigation, `0ms` INP overhead | [Zero-JS Shopify Product Accordions](https://storecaliber.com/zero-js-shopify-product-accordions-details-summary/) |

---

## Safe Installation Workflow

1. **Always duplicate your live theme first** (`Online Store -> Themes -> Duplicate`) or work in a Git branch with Shopify CLI (`shopify theme dev`).
2. Copy any `.liquid` file from `snippets/` into your theme's `snippets/` directory.
3. Render it in your target section using `{% render 'sc-...' %}` (see the comment header inside each snippet for exact parameters).
4. Verify on throttled mobile 4G in Chrome DevTools (Network waterfall, Performance INP trace, and Layout Shift Regions) before publishing.

---

## Quick Usage Examples

### 1. LCP Hero Image (`section.index`)
```liquid
{% render 'sc-lcp-hero-image',
  image: section.settings.image,
  section_index: section.index,
  sizes: '100vw',
  class: 'banner__media-image'
%}
```

### 2. Zero-JS Cart Drawer Free-Shipping Bar
```liquid
{% render 'sc-cart-free-shipping-bar', threshold_cents: 7500 %}
```

### 3. Null-Safe Metafield Product Badge
```liquid
{% render 'sc-metafield-product-badge', product: card_product %}
```

### 4. Native `<details>` / `<summary>` FAQ Accordion
```liquid
{% render 'sc-native-faq-accordion',
  heading: 'Frequently Asked Questions',
  items: product.metafields.custom.faq_items.value
%}
```

---

## More StoreCaliber Resources
- [52 Free Self-Hosted Shopify Engineering Tools](https://storecaliber.com/free-tools/)
- [Shopify Mobile LCP & CLS Optimization Guide](https://storecaliber.com/shopify-mobile-lcp-cls-optimization-liquid/)
- [Shopify INP Optimization Under 150ms on Mobile](https://storecaliber.com/shopify-inp-optimization-under-150ms-mobile/)
- [Shopify March 2027 ScriptTag Removal Migration Guide](https://storecaliber.com/shopify-march-2027-update-scripttag-migration-guide/)
- [Shopify Product Page CRO: 2027 US Playbook](https://storecaliber.com/shopify-product-page-conversion-rate-optimization/)

## License
MIT License — Copyright (c) 2026 StoreCaliber / Bilal Ahmed. See [LICENSE](LICENSE).
