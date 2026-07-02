# Foo Sek Xiang — Portfolio Website

Personal portfolio website built with plain HTML, CSS, and JavaScript — no frameworks or build tools required.

## Structure

```
Portfolio/
├── index.html      # All page content (edit text here)
├── css/style.css   # Styling & theme (colors are CSS variables at the top)
├── js/main.js      # Mobile menu, scroll animations, active nav highlighting
└── README.md
```

## Run locally

Just open `index.html` in a browser, or serve it:

```
npx serve .
```

## Deploy free on GitHub Pages

1. Create a new repository on GitHub named `xiang2242.github.io` (using your exact username makes the site live at the root URL).
2. In this folder, run:
   ```
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/xiang2242/xiang2242.github.io.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch → main → / (root)** → Save.
4. Your portfolio will be live at **https://xiang2242.github.io** within a minute or two.

Then add the link to your resume and LinkedIn profile.

## Customizing

- **Colors:** edit the CSS variables in `:root` at the top of `css/style.css` (`--accent` is the main highlight color).
- **Content:** everything is in `index.html`, organized by section (`About`, `Skills`, `Experience`, `Projects`, `Education`, `Contact`).
- **Add a project:** copy one of the `<article class="project-card">` blocks in the Projects section and edit it.
- **Profile photo / project screenshots:** create an `images/` folder and reference them with `<img src="images/yourfile.png">`.
