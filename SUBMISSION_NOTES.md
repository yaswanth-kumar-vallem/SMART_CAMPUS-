# Lab Experiment 4 — Submission Notes

## Aim
Build a responsive Smart Campus Dashboard and demonstrate modern CSS theming, motion and dark mode.

## Requirements implemented
1. Header with university label, navigation and theme control.
2. Four information cards: Campus Events, Student Clubs, Announcements and Campus Services.
3. Reusable CSS variables for primary, background, card, text, border, spacing, radius, shadow and transition values.
4. Light/dark themes controlled by the root `data-theme` attribute.
5. `:has()` selector for styling cards based on descendants.
6. Named container and `@container` queries for card adaptation.
7. Hover transitions and entrance animation using `transform` and `opacity`.
8. `prefers-reduced-motion` support.
9. Responsive CSS Grid, semantic landmarks, skip link and keyboard focus indicators.

## Performance optimization note
The implementation uses vanilla HTML, CSS and JavaScript with no external libraries, remote fonts or image dependencies. CSS Grid handles the layout, design tokens reduce duplicated declarations, and motion uses opacity and transform. The reduced-motion media query minimizes animation for users who request it. Production deployment should additionally use appropriate caching and compression.

## Manual test checklist
- [ ] Open `index.html` in a current browser.
- [ ] Confirm all four cards appear at desktop width.
- [ ] Resize to tablet and mobile widths and confirm the grid adapts.
- [ ] Toggle light and dark themes and confirm the selection persists after refresh.
- [ ] Use keyboard Tab navigation and confirm focus is visible.
- [ ] Enable reduced motion in the operating system and reload to confirm animations are minimized.
- [ ] Check that the announcements link opens the university LMS destination.

## Important content note
The KLU monogram and sample counts (such as 12 events and 25+ communities) are illustrative placeholder content, not verified official university data. Replace them with approved branding and confirmed details if the dashboard will be published as an official campus service.

## Pull request
Suggested title: **Build responsive Smart Campus Dashboard with modern CSS themes**

This repository branch is intended for review through a pull request into `main`.
