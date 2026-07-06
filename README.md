# Wakulima tool farm — GitHub Pages deployment

This repository contains a single static HTML page: `Wakulima tool farm.html`.

To publish on GitHub Pages (serve from repository root):

1. Create a GitHub repository and push this folder as the repository root.

```bash
cd c:/assignments
git init
git add .
git commit -m "Initial site"
# Create a repo on GitHub (use web or gh CLI). Then add remote:
git remote add origin git@github.com:USERNAME/REPO.git
git branch -M main
git push -u origin main
```

2. Enable GitHub Pages in the repository settings:
- In GitHub, go to Settings → Pages → Source → Branch: `main` (folder: `/ (root)`). Save.

3. The site will be available at `https://USERNAME.github.io/REPO/` after a short delay.

Notes:
- `index.html` was added to redirect to `Wakulima tool farm.html`, so the existing file is served.
- If you prefer the file named `index.html`, rename `Wakulima tool farm.html` to `index.html` and remove the redirect.

Vercel
------

This folder is ready to deploy to Vercel as a static site. Two simple options:

- Using the Vercel CLI:

```bash
npm i -g vercel
cd c:/assignments
vercel login
vercel --prod
```

- Using the Vercel web dashboard:
	- Create a new project, import the GitHub repository, and deploy. Vercel will detect `vercel.json` and serve `Wakulima tool farm.html` at the root.
