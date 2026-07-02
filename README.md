# Build path — roadmap tracker

An interactive, single-file roadmap for going from zero programming experience to a **Machine Learning Engineer** or **Software Engineer** job. It's a static website — no backend, no database, no build step — just one HTML file you can open locally or host for free on GitHub Pages.

🔗 **Live site:** https://ram-466.github.io/ML-checkbox/

## What it is

The roadmap is organized into four stages:

1. **Foundations** (shared) — Python, Git & the command line, data structures & algorithms, math, and CS fundamentals. Both career paths need these.
2. **Choose a path, then go deeper** — the roadmap splits into two side-by-side tracks:
   - **Software Engineer** — web dev, backend dev, engineering practices, system design, interview prep
   - **Machine Learning Engineer** — Python for data science, ML fundamentals, deep learning, MLOps, interview prep
3. **Get hired** (shared) — building a portfolio and running the actual job search.

Each stage is made up of topic cards. Click a card to open a checklist of everything to learn within that topic.

## How it works

- **Click any topic card** on the main page to open a side panel with a detailed checklist of subtopics.
- **Check items off** as you learn them. Each card shows a live progress bar and a status dot (gray = not started, orange = in progress, green = done), and the header shows your overall percentage across the whole roadmap.
- **Progress saves automatically** in your browser (`localStorage`), so it's still there the next time you open the site.
- **Export backup** downloads your progress as a `roadmap-progress.json` file — useful before switching browsers or devices. **Import backup** loads it back in.
- **Reset progress** clears everything and starts over, with a confirmation prompt first.

Since it's a single HTML file with the roadmap content defined in plain JavaScript, it's easy to edit.
