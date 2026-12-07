# Smart Campus Dashboard — Lab Experiment 4

A responsive front-end dashboard demonstrating modern CSS theming, motion, container queries and accessibility.

## Files
- `index.html` — semantic page structure and four information cards
- `styles.css` — design tokens, light/dark themes, responsive layout and modern CSS
- `script.js` — accessible theme toggle with saved preference

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Use the theme button in the header to switch themes.
4. Resize the browser to check responsive layouts.

No build tools or external libraries are required.

## Features mapped to the experiment
- CSS custom properties: `:root` and `:root[data-theme="dark"]`
- Theme switching: JavaScript updates `data-theme` on the root element
- `:has()`: styles cards based on their child elements
- Container queries: `@container dashboard (...)`
- Motion: card entrance animation and hover transitions
- Accessibility: skip link, semantic landmarks, focus indicators, button state and `prefers-reduced-motion`
- Responsive design: CSS Grid and media queries

## Performance optimization note
The page uses system fonts, no external JavaScript or CSS libraries, and a small amount of vanilla JavaScript. The layout uses CSS Grid and design tokens to avoid duplicated theme styles. Animations are limited to opacity and transform, which are generally efficient properties for browsers to animate. Reduced-motion preferences are respected. For production, compress and cache static assets and avoid adding large images or unnecessary scripts.

## GitHub Pull Request
Suggested PR title: **Build responsive Smart Campus Dashboard with modern CSS themes**

Suggested PR description:
- Added four campus information cards and responsive navigation.
- Added reusable CSS design tokens and light/dark theme switching.
- Added `:has()`, container queries, hover states and entrance motion.
- Added keyboard focus support and reduced-motion handling.

## Customization note
The KLU name/mark and card counts are illustrative UI content for the lab exercise. Replace them with official university-approved branding and verified campus information before publishing.
