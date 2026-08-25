# RedStore — Ecommerce Website Design

A fully responsive, modern ecommerce frontend for a sportswear and fitness fashion store. Built with pure HTML, CSS, and vanilla JavaScript — no frameworks, no dependencies.

## Live Demo

**[[bilalecommerce.vercel.app](https://redstore-bybilal.vercel.app/)])**

## Tech Stack

| Layer    | Technology                         |
| -------- | ---------------------------------- |
| Markup   | HTML5                              |
| Styling  | Custom CSS3 (Flexbox, Grid, Media Queries) |
| Logic    | Vanilla JavaScript (ES6)           |
| Fonts    | Google Fonts — Poppins             |
| Icons    | Font Awesome 6.1                   |

## Features

- Responsive mobile-first design (breakpoints at 800px and 600px)
- Sticky navigation with hamburger menu on mobile
- Hero section with call-to-action
- Shop by Category — filter-style visual blocks
- Featured Products grid with hover animations
- Exclusive Offer banner section
- Customer Testimonials with card hover effects
- Partner Brands showcase (grayscale-to-color on hover)
- Single Product page with image gallery switcher, size selector, and quantity input
- Shopping Cart page with item list, quantity controls, and order summary (subtotal, tax, total)
- Account page with animated Login/Register form toggle
- Footer with app download links, quick links, and social media
- Lazy loading on images for performance
- SEO meta tags, Open Graph, and Twitter Card support

## Project Structure

```
RedStore---Ecommerce-Website-Design/
├── index.html            # Homepage — hero, categories, featured products, offer, testimonials, brands
├── products.html         # All Products — full catalog grid with sorting dropdown and pagination
├── product_detail.html   # Single Product — gallery, details, size/qty selector, related products
├── cart.html             # Shopping Cart — item table, quantity inputs, order total summary
├── account.html          # Account — Login/Register form with animated toggle
├── css/
│   └── style.css         # All styles — layout, components, responsive breakpoints
└── images/
    ├── logo.png          # Brand logo
    ├── image1.png        # Hero illustration
    ├── product-1.jpg … product-12.jpg   # Product catalog images
    ├── gallery-1.jpg … gallery-4.jpg    # Product detail gallery thumbnails
    ├── buy-1.jpg … buy-3.jpg            # Cart item images
    ├── category-1.jpg … category-3.jpg  # Category block images
    ├── user-1.png … user-3.png          # Testimonial avatars
    ├── exclusive.png                    # Offer section image
    ├── logo-*.png                       # Partner brand logos
    ├── app-store.png, play-store.png    # App download badges
    └── favicon.ico, favicon-*.png       # Favicons and PWA manifest
```

## Pages

| Page             | File                   | Description                                      |
| ---------------- | ---------------------- | ------------------------------------------------ |
| **Home**         | `index.html`           | Landing page with hero, categories, featured products, offer, testimonials, and brands |
| **Products**     | `products.html`        | Full product catalog with sorting and pagination  |
| **Product Detail** | `product_detail.html` | Individual product view with image gallery and add-to-cart |
| **Cart**         | `cart.html`            | Shopping cart with item list and order summary    |
| **Account**      | `account.html`         | Login and Registration form with animated toggle  |

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/RedStore---Ecommerce-Website-Design.git
   ```

2. **Open in browser**

   ```bash
   # Simply open index.html in any modern browser
   start index.html        # Windows
   open index.html         # macOS
   xdg-open index.html     # Linux
   ```

   No build step, no server required. It's a static site.

## Design Details

- **Primary Color:** `#ff523b` (Red) — used across buttons, ratings, borders, accents
- **Typography:** Poppins — weights 400, 600, 700
- **Layout:** Flexbox-based responsive grid system (`.row`, `.col-2`, `.col-3`, `.col-4`, `.col-5`)
- **Container widths:** `.container` (1300px), `.small_container` (1080px)
- **Animations:** CSS `transform` and `transition` on hover states for cards, buttons, and brand logos

## Author

**Muhammad Bilal Hussain**

---

Built with ❤️ and `</>` — 2025
