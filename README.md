# Parvathy K S — Data Analyst Portfolio

A single-page personal portfolio: hero, about, services, projects, experience, skills and contact, with dashboard-style charts built from the CV data. Plain HTML, CSS and JavaScript. No build step and no dependencies (only Google Fonts).

## Publish with GitHub Pages

1. Create a new repository on GitHub, for example `portfolio`.
2. Upload every file in this folder (`index.html`, the `images/` folder, `Parvathy_K_S_CV.pdf`, `.nojekyll`, `README.md`), or push them with git:
   ```bash
   git init
   git add .
   git commit -m "Add portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/portfolio.git
   git push -u origin main
   ```
3. In the repository go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/portfolio/`.

Name the repository `<your-username>.github.io` to publish at `https://<your-username>.github.io/` instead.

## Run locally

Open `index.html` in a browser.

## Edit

- Text and data live in `index.html`; the project, experience and skills lists are arrays in the `<script>` at the bottom.
- The hero photo and card photo are embedded in the file. To use a separate image for the two red photo panels (About and Skills), add `me-red.jpg` next to `index.html`.
- The **Download CV** buttons (hero and footer) link to `Parvathy_K_S_CV.pdf`. To update the CV, replace that file and keep the same name.
- Project images live in `images/` (`safesense.jpg`, `virtual-vogue.jpg`, `medicare.jpg`, `heavenliness.jpg`). Replace a file, keeping its name, to change an image.
