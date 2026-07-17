# Seattle Solvers Website — Deployment & Editing Guide

## What's in this folder
- `index.html` — the entire website (all pages, styles, and logic in one file)
- `support.js` — the runtime that powers the page (don't edit)
- `image-slot.js` — small helper for drag-and-drop image placeholders (don't edit)
- `assets/` — every image: robots, team photos, CAD renders, logos, class photos

## Deploy (first time, ~15 minutes)
1. Create a GitHub account/org for the team → create a repository (e.g. `seattlesolvers/website`) → upload everything in this folder.
2. Go to Cloudflare Pages (pages.cloudflare.com) or Netlify (netlify.com), sign in with GitHub, choose "New project" → select the repo → deploy. No build settings needed — it's a static site.
3. Add your custom domain (seattlesolvers.org) in the host's dashboard and follow its DNS instructions at your registrar. HTTPS is automatic.

## Updating the site (after setup)
Edit files → commit/push to GitHub → the live site updates automatically in about a minute.
Small text fixes can be done directly on github.com: open `index.html` → pencil icon → edit → commit.

## Where to edit things in index.html
- **Any visible text**: Ctrl+F for the words you see on screen and edit them in place.
- **Team roster, awards, seasons, classes, sponsors, robots**: near the bottom of the file inside `renderVals()` there are clearly named lists — `students`, `mentors`, `coaches`, `alumni`, `awards`, `seasonDetails`, `classes`, `sponsorSlots`. Each entry is one `{ ... }` block; copy an existing one to add a new item.
- **Images**: drop new files into `assets/` and reference them, e.g. `assets/team/newperson.png`.
- **Team colors**: the palette is #FFE75C, #F8F2B4, #F2CE00, #B99D00, #FCF9DE, #B96900, plus black.

## Notes
- The check-in terminal (#checkin) stores data in the browser of the device that uses it. Google Sheets sync requires the one-time Apps Script setup described on that page.
- Class sign-up/payments run through JotForm (embedded on the sign-up page).
- Keep `index.html`, `support.js`, `image-slot.js`, and `assets/` together — the site loads assets by relative path.
