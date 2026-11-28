# Foodie — Responsive Food Delivery App

> **Web Dev I — Lab Assignment 5 (Capstone Responsive Website Project)**  
> A fully responsive, semantically structured Food Delivery web application featuring neighborhood kitchen discovery, interactive cuisine filtering, live menu ordering, promo code calculation, and an accessible catering/partner inquiry workflow.

---

## Student & Submission Details

| Field | Details |
| :--- | :--- |
| **Project Title** | Foodie — Responsive Food Delivery App |
| **Selected Theme** | Food Delivery App |
| **Student Name** | Bablu Kumar |
| **Roll Number** | `2601730322` |
| **University** | K.R. Mangalam University |
| **GitHub Profile** | [github.com/erby079](https://github.com/erby079) |
| **GitHub Repository** | [github.com/erby079/food-delivery-app-](https://github.com/erby079/food-delivery-app-) |
| **Live Pages URL** | [erby079.github.io/food-delivery-app-](https://erby079.github.io/food-delivery-app-/) |

---

## Project Overview

**Foodie** demonstrates real-world front-end layout engineering, semantic HTML5 architecture, modern CSS3 Flexbox & Grid systems, responsive media queries, visual polish, and interactive client-side workflows for a neighborhood food delivery platform.

### Key Capabilities
- **Location, Search & Category Discovery**: Filter restaurants and menu items simultaneously by neighborhood, search keywords, cuisine category, dietary preference (Vegetarian Only), and sort order (Top Rated, Fastest Prep, Price Low to High).
- **Kitchen-Scoped Menus**: Click **View Kitchen Menu** on any Featured Restaurant card to filter the Signature Menu grid to that specific kitchen.
- **Interactive Order Bag (`<aside>`)**: Slide-over bag drawer with live item counter, `+` / `-` quantity steppers, item removal, a `$20.00` free-delivery threshold progress bar, promo code validation, and a Cash / UPI on Delivery checkout form that generates a live order confirmation receipt (`#FD-XXXX`).
- **One-Click Promo Offers**: Apply promo codes directly from the Offers section or manually inside the Order Bag drawer.
- **Catering & Partnership Inquiry Form**: Validated inquiry form with associated `<label>` elements, required fields, placeholders, and instant confirmation feedback.

---

## Sections Implemented

1. **Sticky Header & Navigation (`<header>`, `<nav>`)**
   - Accessible **Skip to main content** link (visible on keyboard focus).
   - Clean three-zone top bar: `Foodie` wordmark, 5 single-line section links (`Categories`, `Restaurants`, `Menu`, `Offers`, `Contact`), and the primary `Order Bag` action button with a live tabular item badge.
   - Collapsible, stacked mobile navigation drawer (`<= 768px`) with `aria-expanded` and `aria-controls`.

2. **Hero Banner & Integrated Search Filter Bar (`<section>`)**
   - Two-column desktop split combining a balanced display headline (`clamp(2.25rem, 4.2vw, 3.65rem)`), value proposition, primary `Order Now` and secondary `Browse Kitchens` actions, delivery proof metrics (`22 min avg. delivery`, `4.8 / 5 from 1,800+ orders`, `$0 fee above $20`), and a `4:3` editorial food feast photograph.
   - Full-width 4-column search and cuisine filter bar directly beneath the hero split (`Delivery Area`, `Search Dishes or Kitchens`, `Cuisine Category`, and `Find Food`).

3. **Browse by Category & Featured Restaurants (`<section>`, `<article>`)**
   - Interactive category tab bar (`All Cuisines`, `Pizza`, `Burgers`, `Sushi`, `Indian`, `Chinese`, `Desserts`).
   - Responsive 3-column CSS Grid of 6 curated partner restaurants (`Pizza Palace`, `Burger Hub`, `Sushi World`, `Spice Route`, `Jade Wok Kitchen`, `Sweet Atelier`) displaying ratings, delivery windows, delivery fees, neighborhood, signature dish, and kitchen menu filtering.

4. **Featured Menu Items (`<section>`, `<article>`)**
   - Responsive 3-column dish grid featuring 9 signature items across all 6 cuisines with prep times, vegetarian indicators, portion info, tabular prices, and inline `Add to Bag` / `- qty +` stepper controls.
   - Includes a graceful empty-state panel with a one-click **Reset All Filters** button when no items match a search query.

5. **Promo Offers & Customer Testimonials (`<section>`, `<article>`)**
   - Three promotional offer cards with one-click **Apply Code** integration into the Order Bag.
   - Three attributable neighborhood customer testimonials with 5-star ratings, customer names, neighborhoods, and ordered dishes.

6. **Group Catering, Partner & Delivery Inquiry Form (`<section>`, `<form>`)**
   - Two-column layout pairing operating hours, support desk details, and active service zones with a validated form (`Full Name`, `Email Address`, `Phone Number`, `Inquiry Type`, `Neighborhood / City`, and `Order or Partnership Details`).

7. **Order Bag & Checkout Drawer (`<aside>`)**
   - Accessible slide-over dialog (`role="dialog"`, `aria-modal="true"`) featuring itemized cart management, free-delivery progress tracking, promo discount calculation, and instant post-order confirmation receipt.

8. **Semantic Footer (`<footer>`)**
   - Structured multi-column Flexbox layout with brand summary, quick anchor links, support shortcuts, inline accessible SVG social icons (GitHub, Instagram, X), and Capstone copyright notice.

---

## Menu Catalog & Active Promo Codes

### Partner Kitchens (6)
| Restaurant | Cuisine | Delivery Window | Rating | Signature Dish |
| :--- | :--- | :---: | :---: | :--- |
| **Pizza Palace** | Neapolitan Pizza · Italian | 20–25 min | 4.8 | Wood-Fired Margherita DOP |
| **Burger Hub** | Smash Burgers · American | 15–20 min | 4.6 | Double Aged Cheddar Smash |
| **Sushi World** | Sushi · Japanese Omakase | 25–30 min | 4.9 | Salmon & Tuna Chef Platter |
| **Spice Route** | North Indian · Tandoor | 25–30 min | 4.7 | Smoked Butter Chicken & Naan |
| **Jade Wok Kitchen** | Sichuan · Dim Sum | 20–25 min | 4.7 | Chili Garlic Dan Dan & Dumplings |
| **Sweet Atelier** | Patisserie · Artisan Desserts | 18–22 min | 4.9 | Espresso Tiramisu & Dark Chocolate Tart |

### Working Promo Codes
| Promo Code | Benefit | Minimum Subtotal |
| :--- | :--- | :---: |
| `FIRST30` | 30% off your first order | `$15.00` |
| `FREEDEL` | Free neighborhood delivery (`$0` delivery fee) | `$20.00` |
| `BURGER5` | `$5.00` flat discount on qualifying orders | `$18.00` |

*(Orders of `$20.00` or more also unlock free delivery automatically.)*

---

## Semantic HTML5 Architecture

| Element | Implementation Role |
| :--- | :--- |
| `<header>` | Sticky top bar housing the skip link, brand wordmark, primary nav, and bag CTA |
| `<nav>` | Desktop primary navigation (`aria-label="Primary navigation"`) and collapsible mobile menu |
| `<main id="main-content">` | Primary landmark target for the skip link, containing all core storefront sections |
| `<section>` | Distinct thematic bands (`Hero`, `Categories & Restaurants`, `Menu`, `Offers & Reviews`, `Contact`) with `aria-labelledby` |
| `<article>` | Self-contained restaurant cards, menu dish cards, promo offer cards, and customer review cards |
| `<aside>` | Slide-over Order Bag & Checkout drawer (`src/components/CartDrawer.tsx`) |
| `<figure>` | Editorial hero food feast visual framing |
| `<dl>`, `<dt>`, `<dd>` | Hero proof metrics, contact metadata, and itemized checkout price summaries |
| `<form>`, `<label>` | Search filter strip, promo code input, checkout delivery form, and catering/partner inquiry form |
| `<footer>` | Site-wide navigation links, inline SVG social icons, and project attribution |

---

## Design System & CSS3 Architecture

### Color Palette (`:root` Custom Properties in `src/index.css`)
| Token | Value | Role |
| :--- | :--- | :--- |
| `--color-bg` | `#faf9f6` | Warm alabaster neutral page canvas (60% budget) |
| `--color-surface` | `#ffffff` | Crisp card & drawer backgrounds |
| `--color-surface-muted` | `#f4f2ed` | Subtle secondary surfaces & segmented tab tracks |
| `--color-border` | `#e7e4dc` | Hairline structural card & section dividers |
| `--color-ink` | `#181715` | Primary espresso-charcoal typography (high contrast) |
| `--color-ink-muted` | `#57534e` | Secondary prose & metadata labels |
| `--color-accent` | `#d9381e` | Culinary crimson primary CTAs & active states (10% budget) |
| `--color-accent-hover` | `#b82d16` | Interactive hover state for primary CTAs |
| `--color-success` | `#157a49` | Vegetarian tag, free-delivery progress, and confirmation states |

### Typography
- **Display & Headings**: `Bricolage Grotesque` (600, 700) — warm geometric display face.
- **Body & Controls**: `Plus Jakarta Sans` (400, 500, 600, 700) — crisp UI readability with `1.6` line-height.
- **Codes & Tabular Metrics**: `JetBrains Mono` (500) paired with `font-variant-numeric: tabular-nums` for aligned prices, ratings, and order totals.

### Layout, Breakpoints & Motion
- **Flexbox**: Header bar, navigation menus, action button rows, card footer alignment, cart item rows, and footer columns.
- **CSS Grid**: `.capstone-grid-3` (cards), `.capstone-grid-2` (hero & contact splits), and `.capstone-search-bar` (filter strip).
- **Relative Units**: `rem`, `em`, `%`, `vw`, and fluid `clamp()` typography anchored to a `16px` root font-size (`15px` on `<= 480px`).
- **Transitions & Keyframes**: `0.25s cubic-bezier(0.16, 1, 0.3, 1)` hover lifts on `.foodie-card`, animated nav underlines, and `@keyframes heroFadeSlide` entrance animation (automatically disabled under `@media (prefers-reduced-motion: reduce)`).

| Breakpoint | Viewport Target | Layout Behavior |
| :--- | :--- | :--- |
| **Desktop** | `>= 1024px` | 3-column restaurant/menu/offer/review grids, 2-column hero & contact splits, 4-column search bar, horizontal header navigation |
| **Tablet** | `<= 1023px` | 2-column card grids, single-column stacked hero & contact splits, 2-column search bar |
| **Mobile** | `<= 768px` | Single-column card grids, single-column search bar, stacked collapsible mobile navigation menu |
| **Small Mobile** | `<= 480px` | Compact `15px` root font-size and `1rem` horizontal container padding |

---

## Accessibility & Performance

- **Keyboard & Screen Reader Navigation**: Working **Skip to main content** link, visible focus rings, `role="tablist"` / `aria-selected` on category tabs, `aria-pressed` on the Vegetarian toggle, and `aria-label` on icon-only controls (`+`, `-`, remove, mobile menu toggle, social SVG links).
- **Form Accessibility**: Every `<input>`, `<select>`, and `<textarea>` is bound to an explicit `<label htmlFor="...">` with descriptive placeholders and native `required` validation.
- **Resilient Media Loading**: All imagery uses local generated assets served with `loading="lazy"`, `referrerPolicy="no-referrer"`, descriptive `alt` text, and a styled fallback container (`ResilientImage.tsx`) so broken image frames never appear.
- **Motion Safety**: Full `@media (prefers-reduced-motion: reduce)` compliance.

---

## Project Folder Structure

```text
.
├── index.html                           # Document metadata, OpenGraph tags & Google Fonts
├── package.json                         # Project scripts and dependencies
├── README.md                            # Capstone project documentation
├── vite.config.ts                       # Vite + Tailwind v4 build configuration
└── src/
    ├── main.tsx                         # Application entry point
    ├── index.css                        # :root variables, keyframes, Flexbox/Grid & media queries
    ├── App.tsx                          # Semantic full-page layout & interactive storefront logic
    ├── data/
    │   └── foodData.ts                  # Restaurants, menu items, categories, promos & reviews
    ├── components/
    │   ├── Header.tsx                   # Semantic <header>, <nav>, skip link & mobile menu
    │   ├── CartDrawer.tsx               # Semantic <aside> order bag, promo & checkout drawer
    │   └── ResilientImage.tsx           # Lazy-loaded image component with visual fallback
    └── assets/
        └── images/
            ├── hero_food_spread_1795715281541.jpg
            ├── restaurant_pizza_palace_1795715283023.jpg
            ├── restaurant_burger_hub_1795715284120.jpg
            ├── restaurant_sushi_world_1795715284602.jpg
            ├── restaurant_spice_route_1795715285239.jpg
            ├── restaurant_jade_wok_1795715285981.jpg
            └── restaurant_sweet_atelier_1795715285933.jpg
