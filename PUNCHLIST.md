# Punchlist

## Open

- P-7: Read the "What I took from it" lines on `/work`. They were drafted for Matthew; edit any he wouldn't say out loud.
- P-8: The footer email address is a gmail.com address and the Vercel analytics script is on every page. Neither is a visible company name in the copy, but they are the only other vendor names in the HTML. Decide whether that is fine.
- P-9: Check the LinkedIn share preview shows the black image (live pages and `og.png` return 200, checked 2026-12-23).
- P-14: Revoke the `delete_repo` permission on the GitHub CLI (GitHub → Settings → Applications → Authorized OAuth Apps), and delete the merged `redesign` branch on GitHub and locally.
- P-11: The linked GitHub repos' READMEs name some vendors and local businesses, which the site itself does not. Check they are fine as they are.
- P-12: `black-white-redesign-plan.md` and `styles-bw.css` sit untracked in the repo folder and aren't gitignored; the plan says never commit them (public repo). Move them back to ~/Downloads. (`website-update-plan.md` is excluded locally via `.git/info/exclude`.)
- P-13: Run one Claude session per repo folder at a time. Two at once on 2026-12-23 shared one working tree and one commit took the other's staged change (`e74a6f0`).
- P-15: Work stories "Won back" and "Data to decision" end weakly ("They renewed.", "value cases customers could look at"). Add a real number from Matthew if he has one.
- P-16: Main projects on `/projects` and the Home project cards link nowhere. Add Home "Read more" links to `/projects#id`, GitHub links for any public repos, and a screenshot per main project if Matthew supplies them.
- P-17: Bug Triage Agent's tags list ideas (AI agent, Human approval, Workflow design), not tools like the other cards. Needs Matthew to say what it was built with; the project isn't on this Mac.
- P-18: Footer says "© 2026" in all five pages. Update the year in January or drop it.

## Resolved

- ~~P-10 Seven-Day Course card alone in its row~~: even 2×2 grid, `7e4f615` (D-11).
- ~~P-4 terminal can't push~~: `gh` is logged in; pushes worked 2026-12-23 (D-10).
- ~~P-6 Delete the BarPulse GitHub repo~~: deleted 2026-12-23.
- ~~Replace the placeholder headshot~~: `02f942e`.
- ~~P-1 About copy vs role~~: About rewritten on `redesign` with the new copy.
- ~~P-2 axe-core and Tab-through on `/about`~~: run on all pages 2026-12-23, 0 violations.
- ~~P-3 Node not installed~~: Node 24 is installed; `node dev-server.js` works.
- ~~P-5 blank hero in iframe screenshots~~: it was the entrance animation; screenshots with reduced motion render fine.
