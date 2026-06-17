<div align="center">

<img src="og-image.png" alt="Speed Tracker" width="800">

# Speed Tracker

**PageSpeed audits built for agency teams.**

Free, no-login, no-tracking PageSpeed Insights tracker. Plain-English fix steps, full score history, AI-powered analysis, and one-click client-ready PDF reports.

[**Live Demo**](https://speed-tracker.adnanshawkat.me) · [Report Bug](https://github.com/ashawkat/pagespeed-tracker/issues) · [Request Feature](https://github.com/ashawkat/pagespeed-tracker/issues)

</div>

---

## The problem

You run a Lighthouse audit. You get a score. You share it with the client. They ask: *"okay, so what do we actually do?"*

And you're back to manually translating technical jargon into a Google Doc. Then next month — same thing. No record. No way to show progress.

## The solution

Speed Tracker is what you should hand the client *after* the audit:

- **Mobile + Desktop tested in one click** — both strategies run in parallel
- **Every issue comes with plain-English fix steps** — numbered, copy-pasteable, not audit-speak
- **Full score history with date filtering** — show the client "you were at 34 in January, you're at 71 now"
- **One-click PDF report** — branded, client-ready, mobile + desktop sections included
- **AI-powered analysis** — strategic insights on top of Lighthouse findings

No login. No cost. Built for agency teams who run these audits every week.

---

## Features

### 🎯 Core
- **Single-file app** — the entire tool is one `index.html` (~120KB, no build step)
- **Runs entirely in the browser** — your data stays in your localStorage
- **Mobile + Desktop audits in parallel** — ~30 seconds total
- **Uses Google PageSpeed Insights API** — bring your own free API key to skip shared quota

### 📊 Reporting
- **Score cards** — Performance, Accessibility, Best Practices, SEO with badges
- **Core Web Vitals breakdown** — FCP, LCP, TBT, CLS, SI, TTI
- **Fix list with savings estimates** — sorted by impact
- **Numbered step-by-step fix instructions** — for every opportunity
- **Trend chart** — see score progression over time
- **Date filtering** — last 7 days, 30 days, this month, last month, quarter, year, custom range

### 🤖 AI Analysis (heuristic)
- **Smart summary** — adapts based on the actual score
- **Top 3 priorities** — with reasoning for each
- **Projected score** — if all top fixes are applied
- **Est. dev time** — rough effort estimate
- **"Why this matters" inline** — in every fix card

### 📄 PDF export
- **Letter-size, print-ready** — uses browser print, no extra library
- **Stacked mobile + desktop** — easy to read
- **AI analysis included** — by section
- **Custom page breaks** — clean output every time

---

## Quick start

### Run locally

```bash
# Just open the file
open index.html

# Or serve it
python3 -m http.server 8000
# Then visit http://localhost:8000
```

No dependencies, no build step, no install. The whole app is one HTML file.

### Deploy to Cloudflare Pages

```bash
# Login (opens browser)
wrangler login

# Deploy
wrangler pages deploy . --project-name=speed-tracker
```

You'll get `https://speed-tracker.pages.dev` immediately. To attach a custom domain:

```bash
wrangler pages domain add speed-tracker.adnanshawkat.me --project-name=speed-tracker
```

### Deploy anywhere

It's a static HTML file. Drop it on:
- Cloudflare Pages
- Netlify
- Vercel
- GitHub Pages
- AWS S3 + CloudFront
- Any static host

---

## Project structure

```
.
├── index.html          # The entire app (HTML + CSS + JS)
├── og-image.png        # Social preview image (1200×630, 2x retina)
├── README.md           # You are here
├── robots.txt          # SEO crawler rules
├── sitemap.xml         # SEO sitemap
└── .gitignore          # Excludes dev artifacts
```

That's it. The whole product is `index.html`. No framework, no build, no dependencies.

---

## Tech stack

- **HTML5** + **CSS3** + **Vanilla JS** — no framework
- **[Chart.js 4.4](https://www.chartjs.org/)** — for the trend chart
- **[Fraunces](https://fonts.google.com/specimen/Fraunces)** — Google Font
- **[Google PageSpeed Insights API](https://developers.google.com/speed/docs/insights/v5/get-started)** — the actual audit engine

Zero build tools. Zero npm dependencies. Opens directly in any modern browser.

---

## Customization

### Change the brand
Edit the `:root` CSS variables in `index.html`:
```css
--accent: #D60025;      /* primary red */
--bg: #f5f4f1;          /* page background */
--text: #18181b;        /* main text */
--font: 'Fraunces';     /* typography */
```

### Change the footer / author
Find the `<footer class="footer">` block near the bottom of the body and update:
- "Made with ♥ by [Your Name]"
- "Built by [Brand]"
- The disclaimer text

### Add your own pre-seeded demo data
The `seedDemoData()` function in the script block populates 11 sample reports across 3 fictional client URLs on first load. Tweak the `seeds` array to match your own client examples (or remove the function entirely to start clean).

### Add a custom domain
Already configured for `speed-tracker.adnanshawkat.me`. Change the canonical URL and OG meta tags in the `<head>` to match your own domain.

---

## Privacy

- **No login** — no account, no password, no email
- **No tracking** — no analytics, no telemetry, no third-party scripts beyond Google Fonts, Chart.js CDN, and the Google PSI API
- **No server** — the app runs entirely in your browser; reports are stored in `localStorage` and never leave your device
- **No cookies** — just localStorage for your report history

The **only** network requests are:
1. `fonts.googleapis.com` — Fraunces font
2. `cdnjs.cloudflare.com` — Chart.js library
3. `googleapis.com/pagespeedonline` — the actual PageSpeed audit

---

## ⚠️ Experimental project

The AI analysis is **heuristic** — it pulls from a small knowledge base of common Lighthouse issues and applies simple rules to estimate priorities and effort. **Verify before acting on it.** It's meant to give you a starting point for the conversation with a client, not replace actual expertise.

---

## License

MIT — do whatever you want with it. If you build something cool on top, I'd love to hear about it.

## Author

Made with ♥ by [**Adnan Shawkat**](https://adnanshawkat.me)

- Website: [adnanshawkat.me](https://adnanshawkat.me)
- Project: [github.com/ashawkat/pagespeed-tracker](https://github.com/ashawkat/pagespeed-tracker)
- Live: [speed-tracker.adnanshawkat.me](https://speed-tracker.adnanshawkat.me)

---

<div align="center">

If this saved you an hour per audit, a star on GitHub is appreciated ⭐

</div>
