Updated 2026-12-23

# Handoff

## Where things stand

The redesigned site is live at https://matthewfriedler-portfolio.vercel.app. It is black, white
and grey with a few forest green accents, and shows Matthew as a Solutions Consultant at
Contentsquare. It has five pages: Home, Work (five stories from his job, with no customer names
and no dollar amounts), Projects (four main projects with their business uses, plus a "Fun
extras" section), About and Contact. Shared links show a black preview image with his name.
BarPulse is gone from the site, and its GitHub repo is deleted.

## This session (two Claude sessions worked in this folder at once)

- Session A (content): `42101d5` changed the title to Solutions Consultant and fixed the wrong
  project claims. `91afc59` added the first Work page and the 5-link navigation (since rebuilt).
- Session B (redesign): `8394234` black-and-white palette, `dd055db` Work page rebuilt,
  `df7deb9` Projects page, `ff0740d` Home/About/Contact copy and share image, BarPulse dropped,
  `8db53d4` final checks and project notes, `e566920` handoff.
- `e74a6f0` holds only the fix for the Projects page tab and share title (it had said "About").
  Its message talks about BarPulse because the two sessions committed at the same moment.
- Checks on the local dev server (session B): no sideways scroll at 320/375/768/1280 on all
  five pages; axe-core 0 violations at 1280 and 375; focus ring on every Tab stop; works with
  JS off; touch targets ≥ 44px; Contentsquare is the only company named; every number matches
  the plan.
- Checked live (session A, after the push): all five pages return 200, the theme is black, the
  title says Solutions Consultant, /projects is titled "Projects", and the share image returns
  200. **Not checked:** a real LinkedIn share preview.
- Node 24 is installed now; `node dev-server.js` works.

## Not yet live

The two session-end notes commits (handoff and punchlist) are local only. Nothing else: the
site itself is pushed and live.

Paste a link to https://matthewfriedler-portfolio.vercel.app into a LinkedIn post draft and check the preview shows the black share image, then delete the draft.
