Updated 2026-12-23

# Handoff

## Where things stand

The black-and-white redesign and the new content are merged into `main` and pushed to production.
The BarPulse repo is deleted.

The site now has five pages: Home, Work (five stories), Projects (four main projects plus a "Fun
extras" section), About and Contact. The palette is black, white and grays with a short list of
forest green accents (see CLAUDE.md). Every page has Open Graph tags and `assets/og.png` as the
share image.

## Checks run (all on the local dev server)

- No sideways scroll at 320, 375, 768 and 1280px on all five pages.
- axe-core (WCAG 2.2 AA + best practice): 0 violations on all five pages at 1280 and 375px.
- Every Tab stop shows a focus ring (black on light areas, white on dark).
- With JavaScript off, no content is hidden.
- Nav fits one row at 320px; the headline box does not cover the line above at 320px.
- Touch targets: nav, footer, arrow links and the skip link are at least 44px tall.
- Proper-noun list: Contentsquare is the only company; LinkedIn and GitHub appear only as link
  labels. No dollar amounts. Every number on the site matches the plan.

## Next

1. Check a LinkedIn post preview of the site shows the black share image (the image URL is
   `https://matthewfriedler-portfolio.vercel.app/assets/og.png`, so this only works once live).
2. Check the live pages return 200 and render.
