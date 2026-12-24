Updated 2026-12-23

# Handoff

## Where things stand

The redesigned portfolio is live at https://matthewfriedler-portfolio.vercel.app: black, white and
gray with a few forest green accents, five pages (Home, Work, Projects, About, Contact), a black
share image for link previews, and the BarPulse project removed and its GitHub repo deleted. Work
has five stories, Projects has four main projects plus a "Fun extras" area (Split the Tab, Russian
Flashcards). Nothing is half done.

## This session

- Built the redesign on branch `redesign` in five steps (`8394234`, `dd055db`, `df7deb9`,
  `ff0740d`, `8db53d4`), merged it into `main` and pushed to production (`e566920`).
- Verified locally: no sideways scroll at 320/375/768/1280px, axe-core 0 violations on all five
  pages, focus ring on every Tab stop, content visible with JavaScript off, 44px touch targets.
- Verified live after the push: all five pages and `assets/og.png` return 200; Projects shows the
  right title and the Fun extras section; the new stylesheet is served.
- A wrong Projects page title ("About") slipped through the local checks and was fixed in
  `e74a6f0` before the push finished.
- Deleted the BarPulse repo on GitHub. `gh` now has the `delete_repo` permission.
- Not verified: LinkedIn's share preview, and a human read of the page copy.

## Not yet live

- Three notes-only commits (`d3bf59f`, `3fc73de` from another session, and this one) are on local `main`,
  not pushed. They are notes only; the site is unaffected.

Last line: Push `main` from VS Code (Source Control → Sync Changes), then paste the site URL into a LinkedIn post draft to check the black share image.
