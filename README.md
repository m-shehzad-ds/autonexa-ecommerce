# AutoNexa | Automotive E-commerce Case Study

[Live storefront](https://autonexa.space/) · WordPress and WooCommerce · responsive commerce experience

![AutoNexa homepage, captured December 26, 2026](assets/portfolio/01-homepage.jpg)

## Project overview

AutoNexa evolved from a demonstration storefront into a commercial Cash on Delivery (COD) store. The current release uses a custom WordPress theme, WooCommerce catalogue and checkout, a structured product taxonomy, search by product name or SKU, and an integrated customer-support experience.

## Technical implementation

- **Catalogue:** 70 published listings and 350 assigned product images at the verified release checkpoint; five image assignments per listing. Representative imagery and model limitations are disclosed where applicable.
- **Shopping experience:** responsive home, shop, product pages, cart, customer accounts and secure order tracking.
- **Commerce:** native WooCommerce classic checkout with COD, PKR pricing, coupon support, and configured Pakistan-wide shipping. The verified configuration offered Rs. 200 delivery below Rs. 5,000 and free delivery at or above that threshold after applied discounts.
- **Inventory:** revised commercial checkout validation supports requested quantities within available inventory. Isolated native WooCommerce tests accepted quantities 1, 3 and 10, rejected quantity 11, and prevented overselling in a concurrent-order test. Live signed-out checkout totals and controls were checked without submitting a genuine order.
- **Search and SEO:** taxonomy, descriptive product metadata, canonicals and XML sitemaps; Google Analytics and Search Console integration. Private analytics are not included.
- **Accessibility and responsive QA:** native homepage Accessibility Checker scan recorded 100% passed tests, zero errors, contrast errors and warnings on December 26. Separate rendered desktop/mobile checks covered key commerce routes. These checks are not an assertion of full WCAG conformance.
- **Support:** rule-based NexaDrive product and store-policy assistant plus WhatsApp support links.

## Screenshots

Captured from the actual storefront on December 26, 2026. Earlier-in-the-day product and shop captures show stock and styling at their respective times and are not a current stock guarantee.

| View | Evidence |
| --- | --- |
| Shop and categories | ![Shop and product filters](assets/portfolio/02-shop.jpg) |
| Product detail | ![Product detail and gallery](assets/portfolio/03-product.jpg) |
| Mobile cart | ![Mobile cart and estimated delivery](assets/portfolio/04-mobile-cart.jpg) |
| Native COD checkout | ![Ten-unit example with coupon and free delivery, no order submitted](assets/portfolio/05-cod-checkout.jpg) |
| Secure order tracking | ![Blank order tracking form](assets/portfolio/06-order-tracking.jpg) |

Earlier implementation evidence: [cropped WooCommerce catalogue](assets/portfolio/07-historical-admin-catalogue.jpg) and [Yoast sitemap](assets/portfolio/08-historical-seo-sitemap.jpg). These captures document the earlier demonstration stage, not current stock or commercial sales. A sitemap is not evidence of search indexing, rankings or traffic.

## Scope and limitations

This repository is a technical case study, not a deployable copy of the live platform. Private source configuration, customer data, credentials, analytics and third-party assets are excluded. Product availability, prices and policies can change. No revenue, traffic or conversion claims are made. Genuine captured screenshots are retained; product visual disclosures remain on the site.

The work was developed with AI assistance. Any collaborative contributions are acknowledged without disclosing personal academic information.
