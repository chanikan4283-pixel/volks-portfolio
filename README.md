# Dr. Volks — Pediatrician Portfolio 🩺

A warm, single-page portfolio website for **Dr. Wongsathon “Volks” Seehiranwong, M.D.** — a Thai pediatrician applying for a pediatric endocrinology fellowship. Built as a self-contained HTML page with a custom animated mascot, his real photos, published research, and his growth-calculator app.

## What's inside
```
volks-portfolio/
├── index.html      ← the whole website (HTML + CSS + JS + mascot, all in one file)
├── assets/         ← real photos (portrait, graduation, research, workshops)
└── README.md       ← you are here
```

## Open it locally (no setup)
Just **double-click `index.html`** — it opens in any browser, online or offline. Keep the `assets/` folder next to it so the photos load.

## Put it online with GitHub Pages (free)

You'll get a public link like `https://<your-username>.github.io/volks-portfolio/`.

### Option A — GitHub CLI (fastest)
Run these from inside the `volks-portfolio` folder:
```bash
git init
git add .
git commit -m "Add Dr. Volks pediatric portfolio"
gh repo create volks-portfolio --public --source . --push
```
Then enable Pages:
```bash
gh api -X POST repos/{owner}/volks-portfolio/pages -f "source[branch]=main" -f "source[path]=/"
```
(or: repo **Settings → Pages → Build from branch → `main` / root**).

### Option B — Manual (github.com)
1. Create a new **public** repo named `volks-portfolio` at https://github.com/new (don't add a README).
2. From inside the `volks-portfolio` folder:
   ```bash
   git init
   git add .
   git commit -m "Add Dr. Volks pediatric portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/volks-portfolio.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save.**
4. Wait ~1 minute, then visit the link GitHub shows.

> Tip: to serve it at the root URL `https://<your-username>.github.io/`, name the repo `<your-username>.github.io` instead.

## Editing the content
All text lives directly in `index.html` — search for a heading (e.g. `About me`, `Research`) and edit the words. To swap a photo, replace the matching file in `assets/` (keep the same filename), or update the `src="assets/..."` path.

## Links used
- **Research:** *Timing of Newborn Hearing Screening Effects on Passing Rates: A Prospective Cohort Study*, American Journal of Perinatology (2025) — https://pmc.ncbi.nlm.nih.gov/articles/PMC12995438/
- **Growth app:** Pediatric Growth Calculator (Google Sheets) — https://docs.google.com/spreadsheets/d/1ItY7BSavZIJ6L9iUYl_OpVpw3GwNXGvB/edit
- **Contact:** wong.volks85@gmail.com

## Credits
Layout adapted from the *Designer Portfolio Website Template (Community)* on Figma. Fonts: Fraunces & Nunito (Google Fonts). Mascot hand-drawn as inline SVG. Photos from Dr. Volks's own CV.
