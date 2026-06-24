# Dhrubajyoti Bormahalia — Portfolio Website

A dark-themed, single-page portfolio site for **Dhrubajyoti Bormahalia** — Graphic Designer, Brand Identity Designer & Presentation Designer based in Assam, India.

Live sections: **Home · About · Experience · Work · Skills · Clients · Contact**

## Tech stack

Plain **HTML / CSS / JavaScript** — no build step, no dependencies. Works straight out of the box on GitHub Pages, Netlify, Vercel, or any static host.

## Project structure

```
.
├── index.html              # All page sections (single-page site with anchor nav)
├── css/
│   └── style.css           # All styling — colors, type, layout, responsiveness
├── js/
│   └── script.js           # Nav toggle, scroll effects, active-link highlighting, contact form
└── assets/
    ├── hero.jpg                          # Hero portrait
    ├── logo_pw.png                       # Physics Wallah
    ├── logo_unacademy.png                # Unacademy
    ├── logo_relevel.png                  # Relevel by Unacademy
    ├── logo_chaipaat.png                 # Chaipaat
    ├── logo_assamica.png                 # Assamica Agro
    └── Dhrubajyoti_Bormahalia_Resume.pdf # Downloadable resume (linked from the "Download Resume" button)
```

## Editing content

- **Resume / CV data** — all copy (experience, skills, education) lives directly in `index.html`, pulled from the uploaded resume. Update the relevant `<section>` to change wording.
- **Resume PDF** — replace `assets/Dhrubajyoti_Bormahalia_Resume.pdf` with a new file of the same name any time the CV is updated, or update the `href` on the "Download Resume" button in `index.html` if you rename it.
- **Colors / fonts** — all design tokens are defined as CSS variables at the top of `css/style.css` (`:root { ... }`), so you can re-theme the whole site by editing a handful of values.
- **Contact form** — currently opens the visitor's email client via a `mailto:` link (no backend). To collect submissions instead, wire `js/script.js`'s submit handler up to a form service such as Formspree, Web3Forms, or your own backend endpoint.

## Deploying on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Save — your site will be live at `https://<username>.github.io/<repo-name>/` within a minute or two.

## Links

- Portfolio (Behance): https://www.behance.net/mahaliadesign
- LinkedIn: https://www.linkedin.com/in/dhrubajyoti-bormahalia-a2a5021a6/
