# Web Dev I — Lab Assignment 5 Capstone: Fashionista E-Commerce Storefront

**Theme:** E-commerce Store UI (`Fashionista`)  
**Student:** Anmol Trivedi  

A fully responsive, static HTML5 & CSS3 e-commerce storefront built without JavaScript, showcasing semantic HTML structure, Flexbox & CSS Grid layouts, CSS variables, keyframe animations, accessible form controls, and multi-breakpoint media queries.

## Sections Implemented
1. **Header & Primary Navigation (`<header>`, `<nav>`):** Brand logo, accessible search form, internal anchor links, cart badge, account icon, login CTA, and a keyboard-accessible `"Skip to main content"` link.
2. **Hero Banner:** Full-width promotional banner (`Summer Sale is Here!`) with dark gradient overlay, CTA button, and `@keyframes heroSlideUp` entrance animation.
3. **Flash Sale Banner:** High-contrast promo bar featuring countdown boxes.
4. **Shop by Category:** 3-column CSS Grid highlighting `Men`, `Women`, and `Accessories` with circular product previews and hover elevation.
5. **Product Catalog & Filter Sidebar (`<aside>` + `<section>`):**
   - Left `<aside>` filter controls for Category, Price, Color, and Customer Rating.
   - CSS Grid of 6 `<article>` product cards with discount/bestseller badges, ratings, prices, and `"Add to Cart"` controls.
6. **Customer Testimonials:** 3-column CSS Grid of `<article>` review cards with custom SVG portraits.
7. **Newsletter Sign-Up (`<form>`):** Accessible email subscription form with associated `<label>`, `required` attribute, and placeholder.
8. **Footer (`<footer>`):** 4-column link directory, inline SVG social media icons, and copyright notice.

## Breakpoints & Layout Techniques
- **Layout Techniques:** Flexbox for header alignment, product card footers, and newsletter form; CSS Grid for category cards, sidebar + catalog layout, product grid, testimonials, and footer columns; `:root` CSS variables and relative units (`rem`, `%`, `clamp()`, `vw`).
- **Desktop (`>= 1025px`):** Sidebar (`15.5rem`) beside 3-column product grid; 3-column categories & testimonials; 4-column footer.
- **Tablet (`<= 1024px` & `<= 768px`):** Product grid transitions to 2 columns at `<= 1024px`, then stacks header navigation and collapses all grids (`categories`, `catalog-layout`, `products`, `testimonials`) to 1 column at `<= 768px` (footer 2 columns).
- **Mobile (`<= 540px`):** Full-width stacked search bar, centered hero text & actions, and single-column footer.

## How to Open Locally
1. Download or clone the repository folder `capstone-anmol-trivedi-lab5`.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. Resize the browser window or toggle DevTools Device Mode (`Ctrl+Shift+M`) to inspect desktop, tablet, and mobile layouts.

## Files Included
- `index.html` — Semantic HTML5 storefront markup
- `style.css` — CSS3 stylesheet with Flexbox, Grid, variables, keyframes, and media queries
- `images/` — Local storefront product photography and customer avatar SVGs
- `screenshot-desktop.png` & `screenshot-mobile.png` — Rendered desktop and mobile viewport previews
- `README.md` — Project documentation
