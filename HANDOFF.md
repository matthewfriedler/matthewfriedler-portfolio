Updated 2026-11-28

# Handoff

## Where things stand

The portfolio is live at https://matthewfriedler-portfolio.vercel.app with three pages: Home,
About and Contact. It now lists Matthew's role as Solutions Expert everywhere, and that change is
live. The About page has a real photo of Matthew in place of the grey placeholder, cropped to head
and shoulders, and on phones the photo sits centred above the text. The photo is finished on this
computer but not live yet: it still needs to be pushed to GitHub.

## This session

- `e50ad70`: title changed from Training Specialist to Solutions Expert on Home (eyebrow, facts,
  page title, meta description), on About (lede, bio) and in CLAUDE.md. Pushed by Matthew from
  VS Code. Verified live: Home shows it 4 times and About 2 times, with no "Training Specialist" left.
- `02f942e`: new `assets/headshot.jpg` from `~/Downloads/IMG_4509.JPG`. Rotated upright, cropped
  4:5 to head and shoulders, resized to 800×1000 (~240 KB), and **all EXIF stripped (includes
  GPS)**. In `styles.css`, `.about__photo-wrap` is centred below 48em and shifted left by
  `--space-2` to offset the frame; both are reset at 48em and above.
  Verified in headless Chrome at 320, 375, 600 and 1280px: centred on mobile, desktop unchanged.
  **Not run:** the axe-core check or the keyboard Tab-through from the CLAUDE.md checklist.
- Local preview: Node is not installed on this Mac, so `node dev-server.js` fails. A Python
  static server (outside the repo, in the session scratchpad) served pages for preview. The
  contact form cannot be tested locally until Node is installed.
- Outside this repo: built global `~/.claude/skills/session-start` and `session-end`, and
  `~/.claude/settings.json` (auto-compact at 50%).

## Not yet live

- `02f942e` (headshot + mobile centring) is committed but **not pushed**. After pushing, check
  the live `/about` page shows the photo.

Push from VS Code (Source Control → Sync Changes), then check https://matthewfriedler-portfolio.vercel.app/about shows the new headshot centred on a phone-width window.
