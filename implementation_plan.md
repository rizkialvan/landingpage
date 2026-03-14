# Implementation Plan

## Overview
Create a fully responsive, visually attractive single-page landing website for Metronet ISP featuring three internet packages (Home Start 20 Mbps, Home Advance 30 Mbps, Home Max 40 Mbps) with WhatsApp call-to-action buttons pre-filled with package-specific messages, a contact section linking to WhatsApp +6285156780107, hero section, features, and footer. The site will be built with pure HTML5, CSS3 (with modern gradients, animations, and responsive design using Flexbox/Grid), and minimal JavaScript for smooth interactions. No external dependencies for easy deployment and fast loading. Design emphasizes modern aesthetics: dark theme with neon accents, card-based pricing tables, hover effects, and mobile-first responsiveness.

This standalone project fits as a new directory 'metronet-landing' with index.html as entry point, supporting styles.css, script.js, and images folder. Users can open index.html directly in any browser.

## Types
No complex type system needed; this is a static HTML site. Key data structures are hardcoded in HTML:
- Packages array-like: [{name: 'Home Start', speed: '20 Mbps', ...}] embedded in pricing section.
- WhatsApp URLs: `https://wa.me/6285156780107?text=Halo%2C%20Saya%20tertarik%20untuk%20berlangganan%20paket%20${encodeURIComponent(packageName)}`
- Responsive breakpoints: 320px (mobile), 768px (tablet), 1200px (desktop).

## Files
Create new files only (no existing files to modify/delete):
- `index.html`: Main landing page structure (hero, packages, features, contact, footer).
- `styles.css`: All styling (reset, variables, components: hero, pricing cards with 3D hover, responsive grid).
- `script.js`: Smooth scrolling, mobile menu toggle, WhatsApp button animations.
- `images/`: Folder for icons (wifi, speed, shield for features; auto-created by tool).
- No config files needed (static site).

## Functions
No complex functions; minimal JS:
- New functions in script.js:
  - `initSmoothScroll()`: Attaches smooth scroll to nav links.
  - `toggleMobileMenu()`: Handles hamburger menu on mobile.
  - `animatePricingCards()`: Adds scroll-reveal animations to cards.
- No modifications/removals.

## Classes
CSS classes only (no JS classes):
- New utility/responsive classes: `.container`, `.hero`, `.pricing-card`, `.whatsapp-btn`, `.feature-icon`, `.responsive-grid`.
- Animations: `.fade-in`, `.hover-lift` (CSS keyframes for 3D card lift, neon glow).

## Dependencies
No external dependencies. Pure vanilla technologies:
- HTML5 semantic elements.
- CSS3 custom properties, Grid, Flexbox, animations.
- JS vanilla DOM manipulation.
No package.json, npm, etc.

## Testing
Manual browser testing:
- Chrome/Firefox/Safari latest: Layout, responsiveness, WhatsApp links (verify URL encoding).
- Mobile: iPhone/Android viewport emulation.
- Lighthouse audit for performance/accessibility (target 95+ scores).
- Cross-check WhatsApp messages open correctly with proper encoding.

## Implementation Order
1. Create project directory structure and index.html skeleton.
2. Add styles.css with full styling (reset, theme variables, components).
3. Implement script.js for interactions.
4. Add images/icons if needed (placeholder SVGs).
5. Test responsiveness and links.
6. Final polish and demo command: `start index.html` (Windows).


