# Decisions

Append only. Never edit or renumber earlier entries.

D-1 (2026-11-28): Matthew's title is "Solutions Expert" at Contentsquare everywhere on the site. Why: his current role.
D-2 (2026-11-28): Strip all EXIF metadata from every photo before it goes on the site. Why: iPhone photos carry GPS location and anyone can download them.
D-3 (2026-11-28): On narrow screens the About photo is centred and shifted left by half the decorative frame's offset (`--space-2`); side-by-side from 48em up. Why: a left-aligned photo looked offset with empty space beside it.
D-4 (2026-11-28): Claude commits but does not push; Matthew pushes from VS Code. Why: this Mac has no GitHub login the terminal can use, and a push to main deploys to production.
D-5 (2026-12-23): Matthew's title is "Solutions Consultant" at Contentsquare everywhere. Replaces D-1. Why: that is his current title.
D-6 (2026-12-23): Contentsquare is the only company named on the site (text, titles, meta tags, alt text, comments). No customers, past employers, interviewers or software vendors, and no dollar amounts ("seven-figure" instead). LinkedIn and GitHub appear only as link labels. Why: the repo and site are public and the stories must not identify anyone.
D-7 (2026-12-23): Site map is Home, Work, Projects, About, Contact. Work holds five stories. Projects holds four main projects plus a "Fun extras" section (Split the Tab, Russian Flashcards). About keeps a short `#projects` section so old links work. Why: lead with results and business use, not hobby projects.
D-8 (2026-12-23): Palette is black, white and grays, with a short list of forest green accents (headline box, small lines above headings, current nav page, card top edges, icons, arrow links, headshot frame, large result numbers, "Live" label), plus red and green for form messages only. No mint, no glows. Why: a plain magazine look where contrast does the work and green marks the few things worth noticing.
D-9 (2026-12-23): BarPulse is removed from the site; the GitHub repo is to be deleted by Matthew. Why: it was unfinished and no longer part of the story.
D-10 (2026-12-23): Claude pushes only when Matthew explicitly asks (a push to `main` deploys). Replaces the "never push" part of D-4 now that `gh` is logged in. Why: pushes work from the terminal, and a deploy should still be a deliberate request.
D-11 (2026-12-23): Projects page shows the four main projects as equal cards in a 2×2 grid and the fun extras in two columns; About's projects band became a short "Things I build" part at the end of the bio (still `id="projects"`); "seven-figure" stays in the Home result cards and the Work stories, not in teaser summaries. Refines D-7. Why: the old layout left one card stranded and an empty band, and repeating the same results made them weaker.
