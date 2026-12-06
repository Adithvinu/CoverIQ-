# CoverIQ

A single-file auto-insurance explainer app. No build step, no server, no accounts.

Open `index.html` in a browser. Policies are read and redacted locally and saved only in the visitor's browser (localStorage).

## Brand
- Light, professional "Trust Blue" look: soft blue-white surfaces, deep slate text, blue-to-teal accent.
- Logo: a shield (protection) with an "i" (insight/IQ) whose dot is teal. Files: `logo.svg` (mark, also the favicon) and `logo-full.svg` (mark + wordmark).
- Colors are CSS variables at the top of `index.html` (`--accent`, `--teal`, `--hero-bg`, `--orange`). Dark mode is still supported automatically.

## Hosting
Static site: GitHub Pages (Settings > Pages > main branch), Netlify Drop, Vercel or Cloudflare Pages.

## Notes
"Ask about my policy" appears only inside Claude. Have an agent or lawyer review quest answers and the Texas 30/60/25 rule before real users.
