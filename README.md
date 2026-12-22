[README.md](https://github.com/user-attachments/files/36700716/README.md)
# Suxnix — Power Supplement Website

A responsive static e-commerce and product landing page for **Suxnix**, a sports nutrition and health supplement brand. The project includes a full-featured landing page (`index.html`), a dedicated product detail page (`product.html`), custom styling (`style.css`), and local media assets (`assets/`).

## Features

- **Landing Page (`index.html`)**
  - **Loading Screen & Scroll Progress:** Initial loading overlay (`#loading-screen`) and a fixed top scroll-progress indicator (`.scroll-progress-bar`).
  - **Responsive Navigation:** Sticky header with desktop navigation links, an interactive shopping cart dropdown (`#cartToggle` / `#cartDropdown`), and a Bootstrap offcanvas drawer (`#mobileMenu`) for smaller screens.
  - **Rich Content Sections:**
    - Hero banner (`.hero-section`) and partner brands strip (`.brands-section`)
    - Product features (`.features-product-section`), product showcase (`.product-showcase-section`), and top-selling items (`.top-selling-section`)
    - Animated statistics with circular SVG progress indicators and percentage counters (`.stats-section`)
    - Ingredients breakdown (`.ingredients-section`) and formula highlights (`.formula-section`)
    - Pricing tiers (`#pricing`) and customer testimonials (`.testimonial-section`)
    - News & FAQ accordion (`.news-faq-section`) and interactive Instagram gallery (`.instagram-gallery-section`)
  - **Scroll-Triggered Animations & Parallax:** Intersection Observer-driven `.scroll-animate` transitions, optional `[data-parallax]` scroll effects, and a smooth scroll-to-top button (`.scroll-to-top`).

- **Product Detail Page (`product.html`)**
  - Breadcrumb page header (`.page-title-area`)
  - Product gallery with an interactive leaf hover effect (`.leaf-hover-container`)
  - Quantity selector and product purchase controls
  - Tabbed product details (`.product-tabs`) powered by Bootstrap pills

## Project Structure

```text
SUNIX/
├── index.html      # Main landing page
├── product.html    # Product detail page
├── style.css       # Custom styles, CSS variables, animations, and responsive overrides
└── assets/         # Product, ingredient, brand, and UI images (.webp, .jpg, .png, .avif)
```

## Tech Stack & Dependencies

This project uses vanilla HTML, CSS, and JavaScript alongside external libraries loaded via CDN (an active internet connection is required for CDN assets):

- **Tailwind CSS** (via `https://cdn.tailwindcss.com`) — configured inline with custom brand colors (`brandGreen: #10A150`, `brandOrange: #F59A3D`, `brandNav: #616872`, `brandText: #1e293b`) and `Oswald` / `Inter` fonts
- **Bootstrap 5.3.0** (CSS & JS Bundle via jsDelivr CDN) — grid, offcanvas menu, accordion, and tab pills
- **Font Awesome 6.4.0** (via cdnjs CDN) — UI icons
- **Google Fonts** — `Oswald` (headings) and `Inter` (body)

## Getting Started

1. Clone or download the repository.
2. Open `index.html` directly in your browser, or serve the folder with any local static server:

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .
```

3. Visit `http://localhost:8000` in your browser and navigate between `index.html` and `product.html`.
