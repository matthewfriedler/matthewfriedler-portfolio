Updated 2026-12-23

# Handoff

## Where things stand

The portfolio is live at https://matthewfriedler-portfolio.vercel.app with a final round of
polish. The four main projects now sit in an even two-by-two grid, the Home page no longer repeats
the same three results twice, and the About page ends with a short "Things I build" part instead of
a near-empty band. Nothing is half done. What's left needs Matthew's input: real numbers for two
Work stories, links or screenshots for the main projects, and his read of the copy.

## This session

- Audited all five live pages (copy, layout, screenshots at 1280px) and proposed 15 changes.
- Applied the ones that needed no input from Matthew, directly on `main` at his request
  (`7e4f615`):
  - Projects grid: four main projects 2×2, fun extras in two columns (new `.projects--two` class;
    `.project--large` removed).
  - Home story cards: they now describe the situation, so "seven-figure" appears 4 times, not 8.
  - Work: win-back wording; About: new top line, Projects band folded into the bio (`#projects`
    kept).
  - Projects closing banner matches the other pages; titles all use "—"; footer says "San
    Francisco Bay Area".
- Pushed `main` (this included the three notes-only commits from last session). Vercel deployed in ~20s.
- Verified locally and on the live URL: all pages and `og.png` return 200, the live HTML and CSS
  match the repo, axe-core finds 0 violations on all five pages, and no page scrolls sideways at
  320/375/768/1280px (Playwright + Chrome, reduced motion).
- Not verified: Tab-through focus ring (no focus-related CSS changed), LinkedIn share preview,
  a real contact form send.
- Another session's `node dev-server.js` (port 3000, started 16:24) was still running at the end;
  left alone.

## Not yet live

Nothing. Only this notes commit is unpushed.

Last line: Send me the real numbers for the "Won back" and "Data to decision" stories, and say which main projects have public GitHub repos (P-15, P-16).
