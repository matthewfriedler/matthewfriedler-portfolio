# CLAUDE.md — matthewfriedler-portfolio

Personal portfolio for Matthew Friedler (Solutions Consultant at Contentsquare, SF).
Clean, credible, legible, with some life to it. These decisions are settled —
don't re-litigate them.

## Tone (decided)
- Describe what Matthew does **now**. Do NOT say he is job searching, "looking
  for" roles, or "open to opportunities". Contact copy is "open to connect /
  happy to talk", not "hire me".
- First person, plain, no buzzwords.

## Stack (decided)
- Plain HTML + one shared stylesheet (`styles.css`). No framework, no React,
  no Tailwind, no build step. Vercel serves the files as-is.
- Vanilla JS only where genuinely needed: `contact.js` (the form) and `site.js`
  (sticky-header shadow + scroll reveal). The site must work with JS off;
  `.reveal` only hides content when `<html class="js">` is set.
- One serverless function: `api/contact.js` (Node, CommonJS) → Resend REST API
  via `fetch`. No `resend` SDK.
- **Zero npm dependencies.** No `package.json`. Ask Matthew before adding any.
- Fonts are self-hosted woff2 in `assets/fonts/` (SIL OFL), not Google Fonts.
- Clean URLs (`/about`, `/contact`) via `vercel.json`. Link with `/about`,
  not `about.html`.

## Pages
- `index.html` — Home (hero, three results, work story teasers, featured projects)
- `work.html` — Five work stories, each with an `id` for `/work#id` links
- `projects.html` — Four main projects with status and business use, plus a
  "Fun extras" section (Split the Tab, Russian Flashcards)
- `about.html` — Bio, headshot (`assets/headshot.jpg`); the bio ends with a
  short "Things I build" part (`id="projects"`) linking to `/projects` (keeps
  old `/about#projects` links working)
- `contact.html` — Contact form

Navigation: Home, Work, Projects, About, Contact.

**Company names:** Contentsquare is the only company named anywhere on the site
(text, titles, meta, alt text, comments). Never name customers, past employers,
interviewers or software vendors; LinkedIn and GitHub appear only as link labels.
No dollar amounts: say "seven-figure". Every project shows one status: Live,
Runs locally, Demo on sample data or In progress.

Share image: `assets/og.png` (1200×630, black, name in white serif); every page
has Open Graph tags pointing at it.

Header and footer are **copied by hand** into each page (no JS includes, to
avoid a flash of missing nav). When you change one, change all five. Only
`aria-current="page"` differs between pages.

## Design tokens (all in `:root` in styles.css)
Type pairing: **Source Serif 4** (headings, 600) + **Source Sans 3** (body/UI).

Palette: **black, white and grays**, with a short list of forest green accents
(plus red and green for form messages). Dark bands (header, hero, CTA, footer)
alternate with a light gray page.

| Token | Value | Use | Contrast |
|---|---|---|---|
| `--black` | `#0a0a0a` | header, hero, banner, footer | white text 19.8:1 |
| `--gray-950` | `#171717` | links, main buttons, borders | |
| `--ink` | `#111111` | body text | 17.6:1 on `--bg` |
| `--gray-800` | `#3d3d3d` | hover and pressed | |
| `--muted` | `#525252` | secondary text | 7.3:1 on `--bg` |
| `--field-border` | `#7a7a7a` | form field borders | 4.3:1 on white |
| `--on-dark-muted` | `#b8b8b8` | secondary text on black | 10:1 on black |
| `--line` | `#d9d9d9` | thin dividers | decoration only |
| `--gray-100` | `#ededed` | tags, icon tiles | |
| `--bg` | `#f7f7f7` | page background | |
| `--green` | `#1a4d3a` | accents on light areas | 9:1 on `--bg` |
| `--green-bright` | `#24694f` | accents on black | white text 6.5:1, 3:1 against black |
| `--white` | `#ffffff` | cards, buttons on black | |
| `--error` / `--success` | `#b42318` / `#1e7a4c` | form messages only | |

**Green is only for:** the headline box around "actually" (used once, nowhere
else), small lines above headings, the current page in the nav, the top edge of
cards, icons, arrow links, the headshot frame, large result numbers and the
"Live" label. Never a whole section or a main button. No mint anywhere, no
glows, no gradients except the faint hero dot texture.
Focus ring is black on light areas and white inside `.on-dark` (via `--focus`).
Links in body text are always underlined; status labels differ by fill and
border and always include their words (colour is never the only signal).
Corners are nearly square (`--radius` 4px); buttons stay rounded.

Type scale: `--text-sm` … `--text-3xl` (fluid `clamp()`, ~1.25 ratio).
Spacing scale (4px base): `--space-1` 4 · `-2` 8 · `-3` 12 · `-4` 16 · `-5` 24 ·
`-6` 32 · `-7` 48 · `-8` 64 · `-9` 96. **Use only these** for margin/padding/gap.

Motion (all disabled under `prefers-reduced-motion`): hero text entrance,
scroll reveal (`.reveal`, stagger with `style="--i:N"`), card lift + top-bar
sweep on hover/focus, nav underline slide, button arrow nudge.

Accessibility rules: visible `:focus-visible` ring everywhere; skip link;
44px min touch targets; `overflow-wrap` so long URLs/emails never cause
horizontal scroll at 320px; decorative SVGs `aria-hidden`.

## Contact form
- `contact.html` + `contact.js` (client validation, inline errors, success panel,
  failure message with mailto fallback — never fail silently).
- `api/contact.js` re-validates, checks a honeypot field (`website`), then POSTs
  to `https://api.resend.com/emails`. Delivers to matthewfriedler@gmail.com,
  `reply_to` = the visitor. Validation rules are duplicated in both files —
  keep them in sync.
- Sender defaults to `onboarding@resend.dev` (Resend test sender: only delivers
  to the Resend account's own email). Set `CONTACT_FROM` after verifying a domain.
- Responses: 200 ok · 400 invalid (+fields) · 405 wrong method ·
  500 not_configured (no key) · 502 send_failed.

## Testing checklist (what "verified" means here)
- `node dev-server.js`, load `/`, `/about`, `/contact`.
- curl `/api/contact` with: GET, `{}`, bad email, honeypot filled, valid payload.
- Browser at 375 / 768 / 1280 (and 320 for reflow): no horizontal scroll.
- axe-core (WCAG 2.2 AA + best-practice): 0 violations; every Tab stop shows
  the focus ring. Run axe AFTER reveal animations finish (mid-fade colours
  are semi-transparent and produce false contrast failures).

## Run locally
```
node dev-server.js          # http://localhost:3000  (Node 18+, no install)
```
`dev-server.js` serves static files with clean URLs and runs `api/*.js` the
way Vercel does (parsed `req.body`, `res.status().json()`). It loads `.env`.
It is excluded from deploys by `.vercelignore`.

## Deploy
- GitHub (`matthewfriedler/matthewfriedler-portfolio`) is the source of truth.
  Vercel is connected to the GitHub repo (Git integration), **not** direct
  uploads. Push to `main` → production deploy; PRs get preview URLs.
- Framework preset: "Other". No build command, no output directory.
- Env var `RESEND_API_KEY` set in Vercel → Project → Settings → Environment
  Variables. Never commit it; `.env` is gitignored, `.env.example` is the template.
- Nothing is "done" until it's pushed and a live URL is verified (200 + renders).

## Connectors: Vercel
