# Dhaba Dash – Food Delivery App UI

**Course:** Web Dev I, Lab Assignment 5 (Capstone – Responsive Website Project)
**Theme:** Food Delivery App
**Built with:** HTML5 and CSS3 only (no JavaScript)

## Sections implemented
- **Header / Nav:** logo, primary navigation, "Skip to main content" link, Sign up button
- **Hero:** headline, tagline, location and cuisine search form, animated thali illustration
- **Categories:** food categories as a list of links
- **Restaurants:** 4 restaurant cards in a CSS Grid
- **Menu:** filter sidebar (`<aside>`, visual only) plus 6 dish cards with "Add to cart" buttons
- **Offers:** 3 promo offers
- **Reviews:** 3 customer testimonials
- **FAQ:** accordion built with `<details>` and `<summary>`
- **Contact form:** labels, `required`, placeholders
- **Footer:** contact links, SVG social icons, copyright

## Layout techniques
- Flexbox: header, hero, footer, chips
- CSS Grid: restaurant, dish, offer and review cards, search form, menu layout
- CSS variables in `:root` for colours, fonts, spacing; relative units (`rem`, `%`, `vw`)
- Semantic tags: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `address`
- Hover transitions (`all 0.25s ease`) and keyframe animations (hero slide-in and thali spin-in)

## Breakpoints
| Range | Behaviour |
|---|---|
| 1600px and above | Larger root font size |
| 1024px and below (tablet landscape) | 4-column grid becomes 2 columns |
| 768px and below (tablet portrait) | Single-column grids, header and hero stacked, sidebar above menu |
| 480px and below (mobile) | Full-width buttons, tighter spacing |

## Accessibility
Meaningful `alt` text on all images, `aria-label` on navs and icon links, labels on every form field, visible focus outlines, `prefers-reduced-motion` respected.

## How to run
1. Download or clone the repository.
2. Open `index.html` in any browser (internet needed only for Google Fonts).

## Screenshots
Add `screenshot-desktop.png` and `screenshot-mobile.png` to this folder.
