# Punchlist

## Open

- P-1: About page copy still describes running training (meta description "training at Contentsquare", and two bio paragraphs). Confirm with Matthew whether that still fits the Solutions Expert role.
- P-2: Run the axe-core check and the keyboard Tab-through on `/about` after the headshot change (not run on 2026-11-28).
- P-3: Node is not installed on this Mac, so `node dev-server.js` and the local contact-form test don't work. Install Node 18+ (`brew install node` or nodejs.org).
- P-4: Claude's terminal can't push to GitHub (no saved login). Optional fix: push once from a terminal with a token, or `brew install gh` then `gh auth login` and `gh auth setup-git`.
- P-5: The hero heading sometimes rendered blank in headless-Chrome iframe screenshots. Most likely the animation hadn't finished; not checked in a real browser.

## Resolved

- ~~Replace the placeholder headshot~~: `02f942e`.
