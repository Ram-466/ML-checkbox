# Build path — roadmap tracker

A single-file roadmap for going from zero to a machine learning engineer or software engineer job. Progress checkboxes save automatically in your browser.

## Put it online with GitHub Pages (free, ~5 minutes)

1. Go to [github.com/new](https://github.com/new) and create a repository (e.g. `roadmap`). Public, no need to add a README/gitignore — you already have files.
2. On your computer, in the folder with `index.html`, run:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Add roadmap"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/roadmap.git
   git push -u origin main
   ```
   (No git installed? On GitHub, open your new repo → "Add file" → "Upload files" → drag in `index.html` → commit.)
3. On GitHub, open the repo → **Settings** → **Pages** (left sidebar).
4. Under "Build and deployment", set **Source** to `Deploy from a branch`, **Branch** to `main` / `root`, then **Save**.
5. Wait ~1 minute, refresh the page — GitHub shows your live URL, something like:
   `https://YOUR-USERNAME.github.io/roadmap/`

That's it — bookmark that URL and it's your live tracker.

## How progress storage works

Checkboxes save to your browser's `localStorage`, keyed to that specific site. That means:
- Progress persists across visits, as long as you use the same browser on the same device and don't clear site data.
- It does **not** sync across devices or browsers on its own.
- Use the **Export backup** button any time to download a `roadmap-progress.json` file, and **Import backup** to load it back in — on this device or a new one. Worth doing occasionally, and especially before switching machines.

## Updating the roadmap later

Edit `index.html` directly (all the topics live in the `TOPICS` array near the bottom, in plain JavaScript), then:
```bash
git add index.html
git commit -m "Update roadmap"
git push
```
GitHub Pages redeploys automatically within a minute or two.
