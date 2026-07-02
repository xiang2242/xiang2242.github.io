# 🌐 Foo Sek Xiang — Personal Portfolio

My personal portfolio website, live at **[xiang2242.github.io](https://xiang2242.github.io)**.

Built from scratch with plain **HTML, CSS, and JavaScript** — no frameworks, no build tools —
and deployed free on **GitHub Pages**.

## ✨ Features

- Responsive design (desktop, tablet, and mobile with hamburger menu)
- Custom blue color theme built on CSS variables
- Smooth scroll-reveal animations using the Intersection Observer API
- Fixed navbar with active-section highlighting
- Sections: About · Skills · Experience · Projects · Education & Awards · Contact

## 📁 Project Structure

```
Portfolio/
├── index.html        # All page content — text, sections, links
├── css/
│   └── style.css     # Theme colors, layout, animations
├── js/
│   └── main.js       # Mobile menu, scroll reveal, nav highlighting
└── README.md         # This guide
```

## 🖥️ Viewing the Site Locally

No installation needed — just double-click `index.html` and it opens in your browser.

While editing, keep the browser tab open and press **F5** (refresh) after each save to see changes.

---

# 🛠️ Maintenance Guide (How to Update the Site)

## Step 1 — Open the project

Open the `Portfolio` folder in **VS Code** (File → Open Folder), or open a terminal directly:

```powershell
cd "C:\Users\user\OneDrive - Southern University College\Desktop\Portfolio"
```

> 💡 The quotes are required because the folder path contains spaces.
> In VS Code, press **Ctrl + `** to open a terminal that is already inside the project folder.

## Step 2 — Edit the files

| I want to change... | Edit this file | Where |
|---|---|---|
| My intro / tagline | `index.html` | Hero section (top) |
| About Me text | `index.html` | `<section id="about">` |
| Skills chips | `index.html` | `<section id="skills">` |
| Work experience | `index.html` | `<section id="experience">` |
| Add / edit a project | `index.html` | `<section id="projects">` — copy an existing `<article class="project-card">` block |
| Contact info | `index.html` | `<section id="contact">` and footer |
| Theme colors | `css/style.css` | CSS variables in `:root` at the top |
| Animations / menu | `js/main.js` | — |

### Current color palette

| Variable | Color | Used for |
|---|---|---|
| `--bg` | `#011C40` | Main background |
| `--bg-alt` | `#023859` | Alternate section background |
| `--border` | `#26658C` | Card borders & dividers |
| `--accent` | `#54ACBF` | Links, highlights, timeline |
| `--accent-2` | `#A7EBF2` | Chips, badges, button gradient |

Change any of these in `css/style.css` → `:root` and the whole site updates automatically.

## Step 3 — Preview before publishing

Open `index.html` in your browser and check your change looks right
(especially on a narrow window to test the mobile layout).

## Step 4 — Publish to the live site

Run these three commands in the terminal:

```bash
git add .
git commit -m "describe what you changed"
git push
```

What each one does:

| Command | Meaning |
|---|---|
| `git add .` | Stage all changed files (the `.` = everything in this folder) |
| `git commit -m "..."` | Save a snapshot with a short description |
| `git push` | Upload to GitHub → site redeploys automatically |

## Step 5 — Verify it's live

1. **Wait 1–5 minutes.** GitHub Pages needs time to rebuild.
   You can watch progress at [github.com/xiang2242/xiang2242.github.io/actions](https://github.com/xiang2242/xiang2242.github.io/actions) — a green ✅ means deployed.
2. Open [xiang2242.github.io](https://xiang2242.github.io) and press **Ctrl + Shift + R** (hard refresh).
   A normal refresh often shows the old cached version — the hard refresh forces the browser to download the latest files.

## ⚠️ Troubleshooting

| Problem | Cause & Fix |
|---|---|
| Site shows plain text, no styling | `css/` or `js/` folders missing on GitHub — check the repo has the same folder structure as this project (don't upload files one by one through the website; use `git push`) |
| Pushed but no change on live site | Wait a few minutes, then hard refresh (**Ctrl + Shift + R**) |
| `cd : Cannot find path` | Wrap the folder path in quotes — it contains spaces |
| `git : command not found` | Install [Git for Windows](https://git-scm.com/download/win) |
| Content hidden behind the navbar | The navbar is fixed; sections need top padding/`scroll-padding-top` (already handled in `style.css`) |

---

## 📬 Contact

- **Email:** [foosekxiang3923@gmail.com](mailto:foosekxiang3923@gmail.com)
- **GitHub:** [github.com/xiang2242](https://github.com/xiang2242)
- **LinkedIn:** [linkedin.com/in/foosekxiang1224](https://www.linkedin.com/in/foosekxiang1224)
