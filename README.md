# Al Hasan Molla — Research & Engineering Portfolio

A fast, zero-server static GitHub Pages (`username.github.io`) portfolio for an AI Researcher, Quantitative Researcher, and Strategic Data Scientist.

## Structure

- `index.html` — Responsive editorial portfolio (Dark/Light mode, 6 top-level tabs, interactive Research & Projects filters, case-study modals, BibTeX copy, Google Scholar meta tags).
- `data/portfolio.json` — Single Source of Truth for profile, links, tech stack, research papers, projects, impact/talks, notes, and news.
- `admin.html` — Local no-code dashboard to edit `portfolio.json`, promote/move paper statuses (`preprints` -> `workshops` -> `main_track` or `rejected` -> `main_track`), manage links/tags, and download the updated JSON.
- `.github/workflows/deploy.yml` — Automatic GitHub Pages deployment on push to `main`.
- `assets/` — Place your `avatar.jpg`, `cv-academic.pdf`, and `cv-industry.pdf` here.

## GitHub Pages Setup

1. Create a repository named `<username>.github.io` on GitHub.
2. Push this project to the `main` branch.
3. In your GitHub repository, go to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**.
4. Every push to `main` will automatically deploy via `.github/workflows/deploy.yml`.

## Updating Content (No-Code)

1. Open `admin.html` locally in your browser.
2. Load your existing `data/portfolio.json` (or start from defaults).
3. Add/edit/promote papers, projects, links, or skills.
4. Click **Download `portfolio.json`** and replace `data/portfolio.json`, then commit & push to `main`.
