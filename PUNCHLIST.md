# Punchlist

## Open

- P-7: Read the "What I took from it" lines on `/work`. They were drafted for Matthew; edit any he wouldn't say out loud.
- P-8: The footer email address is a gmail.com address and the Vercel analytics script is on every page. Neither is a visible company name in the copy, but they are the only other vendor names in the HTML. Decide whether that is fine.
- P-9: Check the LinkedIn share preview shows the black image (live pages and `og.png` return 200, checked 2026-12-23).
- P-14: Revoke the `delete_repo` permission on the GitHub CLI (GitHub → Settings → Applications → Authorized OAuth Apps), and delete the merged `redesign` branch on GitHub and locally.
- P-10: The Projects page ends with the Seven-Day Course card alone in a three-column row. Cosmetic; fine to leave.
- P-11: The linked GitHub repos' READMEs name some vendors and local businesses, which the site itself does not. Check they are fine as they are.
- P-12: `black-white-redesign-plan.md` and `styles-bw.css` sit untracked in the repo folder and aren't gitignored; the plan says never commit them (public repo). Move them back to ~/Downloads. (`website-update-plan.md` is excluded locally via `.git/info/exclude`.)
- P-13: Run one Claude session per repo folder at a time. Two at once on 2026-12-23 shared one working tree and one commit took the other's staged change (`e74a6f0`).

## Resolved

- ~~P-4 terminal can't push~~: `gh` is logged in; pushes worked 2026-12-23 (D-10).
- ~~P-6 Delete the BarPulse GitHub repo~~: deleted 2026-12-23.
- ~~Replace the placeholder headshot~~: `02f942e`.
- ~~P-1 About copy vs role~~: About rewritten on `redesign` with the new copy.
- ~~P-2 axe-core and Tab-through on `/about`~~: run on all pages 2026-12-23, 0 violations.
- ~~P-3 Node not installed~~: Node 24 is installed; `node dev-server.js` works.
- ~~P-5 blank hero in iframe screenshots~~: it was the entrance animation; screenshots with reduced motion render fine.
