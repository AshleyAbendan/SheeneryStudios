# Sheenery Studios

Personal portfolio site for **Sheenery Abendan** — a Computer Science student (Software Technology) at De La Salle University, Manila.

It is a single-page, static site: no build step, no dependencies, no JavaScript. Open `index.html` and it runs.

---

## Contents

- [Sections](#sections)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Running locally](#running-locally)
- [Deploying to GitHub Pages](#deploying-to-github-pages)
- [Editing the site](#editing-the-site)
- [Design tokens](#design-tokens)

---

## Sections

| Anchor | Section | What it holds |
| --- | --- | --- |
| `#home` | Hero | Headline, call-to-action buttons, portrait |
| `#about` | About | Short written introduction, styled as a note-paper card |
| `#projects` | Projects | Four featured project cards + three data science / modeling entries |
| `#skills` | Skills | Scrollable strip of technology icons and a coursework pill list |
| `#education` | Education | Degree, timeline, and focus areas |
| `#contact` | Contact | Email and GitHub links |

## Tech stack

- **HTML5** — semantic sectioning (`header`, `main`, `section`, `article`, `footer`)
- **CSS3** — custom properties, Flexbox, and CSS Grid; two responsive breakpoints (1100px and 720px)
- **Google Fonts** — Poppins (headings), DM Sans (body), Caveat (script accents)
- **No JavaScript, no frameworks, no package manager**

## Project structure

```
SheeneryStudios/
├── index.html              # The entire page — all markup lives here
├── README.md
├── .gitignore
└── assets/
    ├── css/
    │   └── style.css       # All styling, organized by section
    ├── icons/              # Technology logos (SVG) for the skills strip
    │   ├── androidstudio.svg
    │   ├── cpp.svg
    │   └── ...             # 15 icons total
    └── images/             # Portrait and project screenshots
        ├── Portrait.JPG
        ├── Project_AlianeTan.png
        ├── Project_Budgety.png
        ├── Project_CCAPDEV.png
        └── Project_DeFlorence.png
```

`style.css` is grouped with comment headers in the same order the page renders: header → hero → about → shared containers → projects → skills → education → contact → footer → responsive.

## Running locally

Because every path is relative, you can simply double-click `index.html`.

To serve it over HTTP instead (closer to how it behaves when deployed):

```bash
python3 -m http.server 4173
```

Then open <http://localhost:4173>.

## Deploying to GitHub Pages

The site is deployable as-is — `index.html` sits at the repository root, which is what Pages expects.

1. Push to the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Choose branch `main` and folder `/ (root)`, then **Save**.

The site publishes at `https://<username>.github.io/SheeneryStudios/`.

## Editing the site

**Add a featured project** — copy an existing `.project-card` block in the `#projects` grid and swap the link, image, title, description, and tags:

```html
<article class="project-card">
  <a href="PROJECT_URL" target="_blank" rel="noopener noreferrer" class="project-link">
    <div class="project-media">
      <img loading="lazy" decoding="async" src="assets/images/YOUR_IMAGE.png" alt="Project preview">
    </div>
    <div class="project-info">
      <h3>Project name</h3>
      <p>One or two sentences describing the project.</p>
      <ul class="project-tags">
        <li>Tech</li>
      </ul>
    </div>
  </a>
</article>
```

Project screenshots are cropped to a fixed 220px-tall frame with `object-fit: cover`, so roughly landscape images work best.

**Add a skill** — drop an SVG into `assets/icons/`, then add one line to the `.skills-strip`:

```html
<div class="skill-card"><img loading="lazy" decoding="async" src="assets/icons/NAME.svg" alt="Name"><span>Name</span></div>
```

**Add coursework** — append an `<li>` to the `.pill-list`.

## Design tokens

Colors, shadows, and fonts are defined once as custom properties at the top of `assets/css/style.css`. Change them there and the whole page follows.

| Token | Value | Used for |
| --- | --- | --- |
| `--accent-deep` | `#d9789f` | Primary pink — buttons, links, eyebrows |
| `--accent-soft` | `#f8d8e5` | Tag and pill backgrounds |
| `--accent-warm` | `#f5a16c` | Warm orange accents — tape, section labels |
| `--espresso` | `#2a2023` | Headings |
| `--text-soft` | `#6f6467` | Body copy |
| `--text-faint` | `#a5959c` | Footer text |
| `--radius-xl` | `34px` | Section container corners |
| `--font-heading` | Poppins | Headings and buttons |
| `--font-body` | DM Sans | Body copy |
| `--font-script` | Caveat | Handwritten accents |

---

© 2026 Sheenery Studios
