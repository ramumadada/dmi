# Deploy to GitHub Pages

## Files
- `index.html` — 8-week overview roadmap
- `days.html` — All 60 daily tasks (expandable)

## Steps

### 1. Create a GitHub repository
Go to github.com → New repository → name it `dmi-roadmap` (or anything you like) → Public → Create.

### 2. Upload the files
In the new repo, click **Add file → Upload files** and drag both `index.html` and `days.html`.
Commit directly to `main`.

### 3. Enable GitHub Pages
Go to **Settings → Pages → Source → Deploy from a branch → Branch: main → Folder: / (root) → Save**.

### 4. Your site is live
After ~1 minute your site will be at:
```
https://<your-github-username>.github.io/<repo-name>/
```
Share `index.html` as the overview and `days.html` as the daily task tracker.
Both pages link to each other via the top navigation bar.

## Optional: custom domain
In Settings → Pages → Custom domain, enter your domain and add a CNAME DNS record pointing to `<username>.github.io`.
