# Python Zero to Hero

An interactive, browser-based Python course. Learners write and run **real Python in the browser** (via Pyodide), work through 13 Core modules, study an Algorithm Core library, and build portfolio projects across 7 Hero Paths. No install, no server account, no backend.

## What's inside

```
index.html                      ← the whole app (engine: HTML + CSS + JS)
content/
  python_core/
    00_onboarding/lessons.json
    01_first_programs/lessons.json
    ... (13 modules, 60 lessons total)
  algorithm_core/
    algorithms.json             ← 25 algorithms, each with code + tests + exercises
  hero_paths/
    hero_paths.json             ← 7 paths, 3 skill layers each, 154 projects total
```

The engine is **content-agnostic**: it reads the JSON files and renders the UI. To add or edit a lesson, edit the JSON — no code changes needed.

## Two ways to run it

**A. Single-file build (`Python-Zero-to-Hero.html`)** — all content is embedded. Double-click it; it runs from `file://` with no server. Best for sharing one file.

**B. Multi-file build (this folder)** — `index.html` *fetches* the JSON at runtime. Because browsers block `fetch()` over `file://`, this version needs to be served over HTTP. That's exactly what GitHub Pages provides. Run it locally with:

```bash
cd python-zero-to-hero
python3 -m http.server 8000
# open http://localhost:8000
```

---

## Packaging it on GitHub (multi-file + GitHub Pages)

This hosts the editable, multi-file version for free at a public URL.

### 1. Create the repo and add the files

```bash
cd python-zero-to-hero          # the folder containing index.html and content/
git init
git add .
git commit -m "Python Zero to Hero: course engine + content"
```

### 2. Push to GitHub

Create an empty repo on github.com (e.g. `python-zero-to-hero`), then:

```bash
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/python-zero-to-hero.git
git push -u origin main
```

### 3. Turn on GitHub Pages

In the repo: **Settings → Pages**. Under *Build and deployment*, set **Source = Deploy from a branch**, **Branch = main**, **Folder = / (root)**, then **Save**.

After about a minute your course is live at:

```
https://YOUR_USERNAME.github.io/python-zero-to-hero/
```

That URL serves `index.html`, which fetches the JSON over HTTPS — so Pyodide, lessons, algorithms, and Hero Paths all work.

### 4. Updating content later

Edit any `lessons.json` (or `algorithms.json` / `hero_paths.json`), then:

```bash
git add .
git commit -m "Update lessons"
git push
```

Pages redeploys automatically in under a minute.

---

## Notes & gotchas

- **Keep the folder structure.** `index.html` expects `content/python_core/<NN_name>/lessons.json` exactly as listed in its `MODULES` array. If you add a module folder, add its path to that array in `index.html`.
- **JSON must be valid.** A trailing comma or unescaped quote will stop a module loading. Validate with `python3 -m json.tool content/.../lessons.json`.
- **Pyodide loads from a CDN** (`cdn.jsdelivr.net`) the first time a learner runs code. The page works offline for reading/quizzes; running Python needs that first download.
- **Progress is saved in the browser** (localStorage), per device. There's no server, so nothing to host or secure.
- **Custom domain / private hosting:** GitHub Pages supports custom domains (Settings → Pages → Custom domain). For private access, the same files work behind Cloudflare Pages + Zero Trust, or any static host (Netlify, Vercel, S3) — it's all static files.

## Single-file distribution

If you'd rather hand someone one file, use `Python-Zero-to-Hero.html` (everything embedded). To regenerate it after editing content, the engine's packer inlines every JSON into `EMBEDDED_MODULES`, `EMBEDDED_ALGOS`, and `EMBEDDED_HEROES`, so the same `index.html` runs with no fetches.
