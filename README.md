# AgriMart — Farm Supplies Store

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-390px%20to%20desktop-2E3A24?style=flat-square)

A mobile-friendly e-commerce website for an agricultural supplies business. Farmers can browse seeds, fertilizer, crop protection, tools, irrigation and animal care products, see clear prices with bulk rates, place an order, pay online or by cash on delivery, order through WhatsApp, and track delivery. The shop owner manages products, stock and orders from a seller admin area.

**Live demo:** [View the live site](https://muse.ai/s/agrimart-farm-supplies-store-dxc6xyxflxwmxx4z/CrohM9n0GFEbQZ8S-T5ohZyBAACeTUQnhUpHkIlS_lY) | **Live Site:** [View on GitHub Pages](https://kinzaliaqat80.github.io/agrimart-farm-supplies-store/)

> AgriMart is sample portfolio content built from a real client requirement: a professional, mobile-friendly agricultural e-commerce website with online ordering and payments, WhatsApp integration and an easy product management system. Product names, prices, reviews and orders are demo data. Checkout and WhatsApp use demo numbers, so no real payment is taken and no real message is sent. Cart, orders and admin changes live in the browser session and reset on reload, because this demo has no database or backend.

## Screenshots

| Home | Shop |
| --- | --- |
| ![AgriMart home page with catalogue headline and farmer photo](screenshots/01-home.png) | ![AgriMart shop with filters and 20 products](screenshots/02-shop.png) |

| Product | Checkout |
| --- | --- |
| ![AgriMart product page with pack sizes and bulk pricing table](screenshots/03-product.png) | ![AgriMart checkout with delivery details and order summary](screenshots/04-checkout.png) |

| Seller Admin | Mobile Home |
| --- | --- |
| ![AgriMart seller admin product management dashboard](screenshots/05-admin.png) | ![AgriMart mobile home page with sticky cart and WhatsApp bar](screenshots/06-mobile-home.png) |

## Key Features

- **Product catalogue** — 20 products across Seeds, Fertilizer, Tools & Machinery, Crop Protection, Irrigation and Animal Care, with search suggestions, category/crop/brand filters, price range, in-stock and deals filters, sorting, grid/list view and wishlist.
- **Clear pricing** — every product shows its pack size, stock count, rating and discount. Product pages add pack-size options and a bulk pricing table (for example Hybrid Maize Seeds DK-720 at $24.99, $23.74 per bag for 10–24 bags, $22.49 for 25+), and bulk savings are applied in the cart.
- **WhatsApp ordering** — product and cart WhatsApp buttons open a panel with the order message already written, plus Copy Message and Open WhatsApp actions, so a farmer who prefers chatting can order without filling a long form. A bulk-orders contact panel covers phone, WhatsApp quote and message options.
- **Cart and checkout** — cart drawer with quantity controls, promo code (`FARM10`), delivery-area fees with free-delivery thresholds, and payment by card, mobile wallet or cash on delivery, with form validation and an order confirmation number.
- **Order tracking** — customers enter their order number and see a status timeline from placed to delivered.
- **Seller admin** — revenue and order summary, 7-day sales chart, low-stock alerts, product search, add/edit/delete products, stock and price control, and order status updates. Changes made in admin appear in the shop straight away.
- **Mobile-first layout** — full-width search, category menu and a sticky Cart / WhatsApp Order bar on phones, with no sideways scrolling at 390px.

## Pages

| Page | What it does |
| --- | --- |
| Home | Catalogue headline, category index, bestsellers, how ordering works, WhatsApp banner, delivery areas and farmer reviews |
| Shop | Full catalogue with search, filters, sorting, grid/list view, load more and wishlist |
| Product | Photo gallery, pack sizes, bulk pricing table, usage/specification/review tabs, WhatsApp order |
| Cart & Checkout | Cart drawer, promo code, delivery areas, card/wallet/cash-on-delivery payment, order confirmation |
| Track Order | Order-number lookup with delivery status timeline |
| Seller Admin | Product management, stock alerts, sales chart and order handling |
| Help | Delivery information, returns, FAQs and contact form |

## How Ordering Works

1. The farmer finds a product by search, category or crop, and checks the pack price and bulk rate.
2. They add it to the cart, or tap WhatsApp Order to send the ready-made order message instead.
3. At checkout they choose a delivery area, apply a promo code if they have one, and pay by card, mobile wallet or cash on delivery.
4. They receive an order number and can follow the order on the Track Order page.

## Seller Admin Guide

Open **Seller Admin** in the top bar. From there the owner can:

- See revenue for the last 7 days, orders to fulfil, products live and low-stock alerts.
- Add a new product with name, category, price, pack size and stock; it appears in the shop and search immediately.
- Edit prices and stock, or delete a product, with the shop updating at the same time.
- Change an order status (for example to Out for delivery), which the customer then sees when tracking.

## Design System

The design is styled as a printed farm catalogue rather than a generic online template: sharp corners, fine rules, numbered sections, ruled price tables and mono type for SKUs, stock and prices.

| Element | Value |
| --- | --- |
| Background | Warm bone `#F4F0E6`, paper `#FBF8F0` |
| Primary | Deep olive-ink `#2E3A24` |
| Accent | Rust `#B4552D`, harvest sand `#D9B36A` used sparingly |
| Text | Charcoal ink `#23261E` |
| Headlines | Source Serif 4 |
| Body and labels | Archivo |
| Prices, SKUs, stock | IBM Plex Mono |
| Logo | Geometric "A" mark with a furrow bar, used in header, footer, admin and favicon |
| Corners | Sharp, 0–2px |

## Tech Stack

| Layer | Choice |
| --- | --- |
| Markup | HTML5, single self-contained `index.html` |
| Styling | CSS3 with custom properties, responsive layout |
| Behaviour | Vanilla JavaScript, one central `data-action` click system |
| Images | 22 photographic images embedded in the file, so the page works offline |
| Fonts | Source Serif 4, Archivo and IBM Plex Mono from Google Fonts |

## Run Locally

No build step or dependencies. Either open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/kinzaliaqat80/agrimart-farm-supplies-store.git
cd agrimart-farm-supplies-store
python3 -m http.server 8000
# then open http://localhost:8000
```

## Project Structure

```text
agrimart-farm-supplies-store/
├── index.html        # Complete store: markup, styles, scripts and embedded photos
├── README.md
├── LICENSE
├── .gitignore
└── screenshots/      # Home, shop, product, checkout, admin and mobile captures
```

The store is intentionally one self-contained file (about 8.2 MB, mostly embedded photography) so it can be opened anywhere, shared as a single file, or dropped onto any static host. In a production build for a real client, the same screens would sit on WordPress/WooCommerce or Shopify with a real payment gateway, a live WhatsApp number and a database behind the admin area.

## Author

**Kinza L.** — WordPress Developer specialising in Elementor, WooCommerce and SEO. Top Rated on Upwork with 100% Job Success.

Services: WordPress and WooCommerce websites, Elementor design, landing pages, website migration, speed work and bug fixes.
 · **Live 
