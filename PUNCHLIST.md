# Punchlist

## Open

- P-6: Delete the BarPulse GitHub repo (`gh auth refresh -h github.com -s delete_repo`, then `gh repo delete matthewfriedler/barpulse --yes`). Claude's terminal login can't delete repos.
- P-7: Read the "What I took from it" lines on `/work`. They were drafted for Matthew; edit any he wouldn't say out loud.
- P-8: The footer email address is a gmail.com address and the Vercel analytics script is on every page. Neither is a visible company name in the copy, but they are the only other vendor names in the HTML. Decide whether that is fine.
- P-9: After pushing, check the LinkedIn share preview and that the live pages render (200).
- P-10: The Projects page ends with the Seven-Day Course card alone in a three-column row. Cosmetic; fine to leave.
- P-11: The linked GitHub repos' READMEs name some vendors and local businesses, which the site itself does not. Check they are fine as they are.
- P-4: Claude's terminal can't push to GitHub (no saved login). Optional fix: `gh auth login` and `gh auth setup-git`.

## Resolved

- ~~Replace the placeholder headshot~~: `02f942e`.
- ~~P-1 About copy vs role~~: About rewritten on `redesign` with the new copy.
- ~~P-2 axe-core and Tab-through on `/about`~~: run on all pages 2026-12-23, 0 violations.
- ~~P-3 Node not installed~~: Node 24 is installed; `node dev-server.js` works.
- ~~P-5 blank hero in iframe screenshots~~: it was the entrance animation; screenshots with reduced motion render fine.
